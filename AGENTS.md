# AGENTS.md

Monody is a C# Discord bot: slash commands for weather (`/weather now|hourly|week`)
and an LLM bridge (`/slop ask|memories`) built on Semantic Kernel and OpenAI.

## Commands

```bash
dotnet build                     # Debug by default: warnings are errors, style enforced in build
dotnet test  -c Release          # xunit; CI builds and tests in Release
dotnet publish src/Monody.App/Monody.App.csproj -c Release -o ./out
```

CI runs `restore` → `dotnet format --verify-no-changes --severity error` → `build` →
`test` in Release. Release does not treat warnings as errors, so build Debug locally too
(`Directory.Build.props` sets `TreatWarningsAsErrors` and `EnforceCodeStyleInBuild` for Debug
only) — that is where analyzer warnings from new code surface. Run
`dotnet format Monody.slnx --verify-no-changes --severity error` locally too; the lint
step fails the build on formatting errors. A separate CI job also builds the Docker
image without pushing it, so `docker build .` should pass locally too.

Targets **net10.0**. If the SDK is missing on a Linux box, the Microsoft download
CDN is often blocked but Ubuntu 24.04 ships it: `apt-get install -y dotnet-sdk-10.0`.

## Layout

```
src/Monody.Domain              Shared DI/options helpers. No project dependencies.
src/Monody.Services            External APIs: geocoding (HERE), weather (Pirate Weather),
                               web search (Google CSE), Bluesky, Graylog. Caching lives here.
src/Monody.Data                SQLite via EF Core: conversations, user memories and reminders,
                               plus their stores and migrations.
src/Monody.Discord             Discord host wiring (AddDiscord): module loading and command
                               registration, the interaction handler, bot status, log enrichers.
                               No project dependencies.
src/Monody.AI/Monody.AI.Tools  Semantic Kernel plugins (the tools the model can call) and
                               ToolCallRecoveryFilter.
src/Monody.AI/Monody.AI        Kernel/OpenAI wiring, system prompts, the research agent,
                               and the structured-output JSON Schema generator.
src/Monody.App                 Host, interaction modules, AIChatService, hosted services
                               (reminder delivery, AI warm-up). The entrypoint.
test/Monody.AI.Tools.Tests     Plugin behaviour: HTML extraction, current time, memory,
                               Graylog, ToolCallRecoveryFilter, the expression evaluator.
test/Monody.App.Tests          Embed construction, slop reply formatting and the
                               interaction-command tree. Sees Monody.App internals via
                               InternalsVisibleTo.
test/Monody.Data.Tests         Store behaviour against a real in-memory SQLite database.
```

Dependencies flow one way: `App → AI → AI.Tools → {Services, Data} → Domain`, plus `App → Discord`.
`Monody.Discord` knows nothing about Monody; `Monody.App` hands it the module assembly.

`Monody.AI.Tools` must not reference `Monody.AI`. `ResearchAssistantPlugin` needs
the research agent, which needs the `Kernel` the plugin is being registered on —
so `IResearchAgent` is declared in `AI.Tools/Abstractions` and implemented in
`Monody.AI`, and the plugin resolves it from `IServiceProvider` at call time.
Do not "clean this up" into constructor injection; it reintroduces the cycle.

## Running locally

Config is `appsettings.json` → `appsettings.{Environment}.json` (gitignored) →
environment variables. Env keys use `__` for nesting: `Services__Geocode__HereApiKey`.

`appsettings.json` ships every secret as `""`, so you must override all of these
to start the bot — **verified by running the published bot**:

| Setting | Required to start? |
| --- | --- |
| `Discord:Token` | Yes |
| `Services:Geocode:HereApiKey` | Yes |
| `Services:Weather:PirateWeatherApiKey` | Yes |
| `Services:WebSearch:GoogleApiKey` / `GoogleSearchEngineId` | Yes |
| `AIOptions:Providers:OpenAI:ApiKey` | Yes |
| `Cache:RedisConfiguration` | No — optional; set it to enable the FusionCache backplane |
| `Services:Graylog:BaseUrl` / `ApiKey` | No — optional; without them the Graylog tools tell the model Graylog isn't configured |
| `Discord:GuildId` | No — set it to register commands to one guild (instant) instead of globally |
| `Data:ConnectionString` | No — defaults to `Data Source=/data/monody.db` |

A missing value fails fast and names the exact configuration path, e.g.
`OptionsValidationException: Services:Geocode:HereApiKey - The HereApiKey field is required.`
If you see that, it is a missing config value, not a DI bug.

That comes from `ApplyValidatedOptions`, which validates data annotations twice on
purpose. The eager pass covers the instance it returns, which callers hand straight
to SDK registration — without it, those SDKs reject the empty key first and say only
`The API key cannot be null or empty`, naming nothing. The `.ValidateDataAnnotations()`
pass covers instances resolved later through `IOptions<T>`. If you add an options
type, register it through this helper so it inherits both.

**The SQLite file must be on a mounted volume.** Migrations run at startup, so a fresh
container starts with an empty database — every saved memory, pending reminder and live
conversation gone — if the path is not persisted. The image creates `/data` and declares it
as a volume so a plain `docker run` works; mount it to keep anything across deploys.

A well-formed but fake token gets you through the whole DI graph to
`Gateway: Connecting` before failing on Discord auth — a useful smoke test that
startup wiring is intact.

## Adding things

**A slash command.** Add an `InteractionModule : InteractionModuleBase<SocketInteractionContext>`
under `src/Monody.App/Modules/<Area>/`. It must live in `Monody.App`:
`ModuleLoaderService` (in `Monody.Discord`) only scans the assemblies handed to
`AddDiscord(...)`, and `Program.cs` passes just `Monody.App`. It once used
`Assembly.GetExecutingAssembly()`, which silently became `Monody.Discord` when the loader moved
there - zero modules, and global registration then deleted every command from Discord. The
loader now refuses to register an empty command set, but don't rely on that. Modules are
constructed from the main container, so register anything a module needs in `Program.cs` or
the relevant `AddServices`/`AddMonodyAI` extension. There is no registry or manifest to update.

**A tool the model can call.** Add the plugin plus its request/response types under
`src/Monody.AI.Tools/Capabilities/<Name>/`, then register it in
`Monody.AI/ServiceCollectionExtensions.AddMonodyAI` (`Plugins.AddFromType<T>()`).
Its dependencies must be resolvable from the container, and it must have **exactly one
constructor**: Semantic Kernel activates plugins through `ActivatorUtilities`, which throws
`Multiple constructors accepting all given argument types` when two overloads can both be
satisfied — taking the Kernel, and the whole bot, down at startup.

**A config-backed service.** Use `services.ApplyValidatedOptions<T>(configuration, "Section:Path")`,
which binds the options and hands back an instance for use during registration.

**A test project.** Add it to `Monody.slnx` (`dotnet sln add`, or just edit the XML —
the solution is in the newer `.slnx` format). The `Dockerfile` copies `src/**/*.csproj`
with a glob and restores only `Monody.App`, so test projects need no Dockerfile change.

## Conventions

Enforced by `.editorconfig` (several rules are warnings or errors — read it before
fighting the analyzer):

- Private fields are `_camelCase` — including `private static readonly`.
- Unused usings (IDE0005), dead assignments (IDE0052/0059), namespace/folder
  mismatch (IDE0130) and "can be static" (CA1822) are warnings; CA2000 (dispose)
  is an error.
- `ImplicitUsings` and nullable reference types are **on** (`Directory.Build.props`). Don't
  add `using System;` and friends; do annotate nullability, since Debug builds fail on the
  warnings.
- File-scoped namespaces, 4-space indent, `System` usings sorted first.

Package versions are managed centrally: add a `<PackageVersion>` to
`Directory.Packages.props` and a bare `<PackageReference Include="..." />` (no
`Version`) to the csproj. A `Version` in a csproj is an error under central
management.

Line endings are LF throughout, enforced by `.gitattributes` (`* text=auto eol=lf`)
and matched by `.editorconfig`. CI, the Docker build and the runtime image are all
Linux.

UTF-8 BOMs are still inconsistent across files (about 60% have one). That one is an
accident rather than a convention, but leave it alone — normalising in passing turns
a small diff into a whole-file one.

All Monody services that are registered for dependency injection should have corresponding interfaces for testability.

Code comments should only be added to address quirks or unclear reasoning. When comments are needed, keep them brief and accurate.

Any build warnings from style or formatting messages should be resolved if they're a result of new contributions.

## Things that have bitten before

**One module per top-level command group.** Registration sends one payload per module and
Discord keys top-level commands by name, so two modules sharing a `[Group("slop")]` means the
second silently replaces the first — `/slop memories` simply never appeared. The interaction
tree merges them and looks correct, so this has to be checked on the grouping; a test asserts
no group is declared twice.

**`current_time` takes a time zone, never a place.** Resolution is just
`TimeZoneInfo.FindSystemTimeZoneById`, so "Raleigh, NC" is rejected — the model is expected to
know that is `America/New_York` and send the zone. That only works because the refusal says what
to send instead; a bare failure leaves the model apologising to the user rather than retrying.
Keep that message specific if you touch it.

**This app is installed on users, not only on guilds.** Every command module carries
`[IntegrationType(UserInstall, GuildInstall)]` as well as `[CommandContextType(...)]`.
Discord defaults `integration_types` to guild-install when it is omitted, which quietly
makes every command unavailable to a user-installed app — nothing fails at build or
startup, the commands simply are not there. A test asserts both on every command.

Assume no guild and no bot presence: `Context.Guild` and `InteractionChannel` can be null,
the user is usually not in the gateway cache (resolve through `Client.Rest` when a DM
matters), and `Client.GetChannel` returns null for channels the bot cannot see. Use
`IUserMessage.InteractionMetadata`, never the deprecated `IMessage.Interaction`, which is
null for user-installed interactions.

**Conversations are persisted, deliberately.** `/slop ask` follow-ups look the conversation
up by the originating interaction id, so an in-memory store meant every redeploy or crash
produced "Sorry, I lost this conversation's context". Only the spoken user and assistant
turns are stored — tool calls and their results finish a round rather than carry the thread,
and keeping them would mean serialising Semantic Kernel's polymorphic content.

**A failing background service used to take the whole bot down.** `HostOptions`
`BackgroundServiceExceptionBehavior` defaults to `StopHost`, and a gateway hiccup inside any
`DiscordClientService` is enough. `Program.cs` sets it to `Ignore`; leave it that way.

**Discord's 3-second acknowledgement window.** An interaction must be acknowledged
within 3s or it dies with `Unknown interaction (10062)`. Every command calls
`DeferAsync()` first and then `ModifyOriginalResponseAsync` / `FollowupAsync`.
Do not do slow work before the defer — and that includes the module's constructor:
Discord.Net resolves a module's dependencies before the command method runs, so the first
`/slop ask` after a start once missed the window just building the Kernel and its plugins
(`Cannot defer an interaction after 3 seconds!`). `AIWarmupService` resolves `AIChatService`
at startup, registered ahead of `AddDiscord` so it finishes before the gateway connects; give
any other expensive singleton a module depends on the same treatment. `Program.cs` raises
`ThreadPool.SetMinThreads` for the same reason, and `UseInteractionSnowflakeDate = false`
stops Discord.Net from measuring that window against its own clock. Don't remove any of these.

**Structured outputs are strict.** `StructuredOutputSchema` generates the schema
OpenAI receives, and strict mode means: every object gets `additionalProperties: false`,
*every* property must appear in `required` (optionality is expressed through the
property's type, not by omission), and `$ref` may not have sibling keywords — so
descriptions and constraints are only applied to inline schemas. If you change
this generator, diff the generated JSON before and after; it is easy to produce
something the API rejects at request time rather than at build time.

**`System.Text.Json` ignores public fields.** Tool response types must use
properties. A `public List<T> Messages = [];` field silently serialised to nothing
and the model never saw the data.

**SmartReader's `Reader.Dispose()` tears down the document it was given.** Anything
that needs the document after the reader is disposed must parse its own copy;
`HtmlContentExtractor` does this deliberately.

**Weather is always fetched from the API in US units** and converted on the way out
(`WeatherService.ConvertTempUnit`). Pirate Weather also returns some
DarkSkyCore-integer fields as fractional numbers, which
`DarkSkyJsonSerializerService` truncates before deserialisation.

**A malformed tool call must not crash the whole completion.** `ToolCallRecoveryFilter`
(an `IFunctionInvocationFilter`, registered on the kernel) is the only thing standing between
a bad model tool call and `GetChatMessageContentsAsync` throwing out of `AIChatService`,
failing the entire `/slop ask` with a generic "the prompt request failed" - discarding a
message that was written for exactly this: every `ArgumentException` a plugin throws for bad
input is worded to tell the model what to send instead, and the filter is what lets it reach
the model to actually retry. It does three things:

- **Self-deserializing the `request` argument**, whenever it arrives as a string and the
  function's real parameter type (read off `context.Function.Metadata.Parameters`, not guessed)
  isn't `string`. **Semantic Kernel's own fallback string-to-object conversion is not reliable
  for anything beyond the simplest shapes** - confirmed broken for a request type with an `enum`
  property: even with a perfectly well-formed JSON argument, it threw
  `ArgumentException: Object of type 'System.String' cannot
  be converted to type '...'`, which the filter's own catch (below) then turned into a
  plausible-looking string result - and the model read that as success ("I've saved that you
  live in Raleigh NC") while nothing was actually written. Do not trust Semantic Kernel to bind
  a JSON string argument into a complex type on its own; this filter now always does it itself
  via `JsonSerializer.Deserialize(text, parameterType, options)` with
  `PropertyNameCaseInsensitive = true` and a `JsonStringEnumConverter` (the default
  `JsonSerializer` only accepts integer ordinals for enums, and the model sends string values).
  If self-deserialization fails - the string isn't valid JSON at all, e.g. a bare value - it
  falls through to bare-value coercion.
- **Bare-value coercion**, for tools with one field that matters: the model sometimes sends
  `{"request": "London"}` instead of `{"request": {"timeZone": "London"}}`. Fixed up from a
  hardcoded map - add a new single-field request type there, never a multi-field one, since
  there is no safe way to guess which field a bare string belongs to.
- **Catching `ArgumentException`** (which covers `ArgumentNullException` and
  `ArgumentOutOfRangeException` too, and also Semantic Kernel's own `KernelException` when it
  wraps one - see below) around the call and returning its message as the tool's result instead
  of letting it propagate. This is what actually recovers a multi-field request sent as a bare
  string, and every plugin's own validation guard.

A request type with **no required fields** - `current_time`'s `CurrentTimeToolRequest.TimeZone`
has no `[Required]` - hits a separate failure the `ArgumentException` catch
alone didn't cover: the model can legally omit the `request` argument entirely, since nothing in
the object is required, but Semantic Kernel still treats the *parameter* as non-optional and
throws `KernelException("Missing argument for function parameter 'request'")` - which wraps an
`ArgumentException` rather than being one. The catch clause matches `ex.InnerException is
ArgumentException` too, for exactly this. If you add a tool whose request has nothing required,
this is why a call with no arguments at all still needs to work, not just one with an empty
`{}`.

Bare-value coercion only runs when self-deserialization fails, i.e. the string is **not valid
JSON at all**. It used to be the first and only check, keyed off "is this string already valid
JSON" - which corrupted `current_time` before self-deserialization existed: the model sent
`{"request": "{\"TimeZone\":\"...\"}"}` - the argument itself an already-correct, already
JSON-encoded object - and the old filter stuffed that whole string into the `TimeZone` field
because it never checked whether the string was already the right shape. Self-deserialization
now handles that case directly (it parses into the real object), so bare-value coercion only
ever sees genuinely bare, non-JSON strings.

**The sub-agent must not be handed the whole toolbox.** `ResearchAgent` shares the
global `Kernel`, so without restriction it can call `research_assistant` — itself —
and nothing in Semantic Kernel bounds that: `FunctionChoiceBehaviorOptions` has no
max-iterations knob. It passes an explicit allow-list to
`FunctionChoiceBehavior.Auto(functions)` and runs under its own timeout. Adding a tool
to that list is a deliberate act; adding `research_assistant` to it is a bug.

**Per-user tools must not take the user id as a parameter.** `remember`, `recall_index`,
`recall_topic`, `forget`, `set_reminder`, and `list_reminders` read the caller from
`IInvocationContext`, which `AIChatService` scopes
around the completion. A parameter would be chosen by the model, whose context contains
untrusted text — channel history and fetched pages — so it could be talked into reading
or overwriting someone else's data. The stores filter by user id on every query too, so
a wrong id fails closed rather than leaking.

**SQLite cannot order or compare `DateTimeOffset`.** EF throws
`NotSupportedException: SQLite does not support expressions of type 'DateTimeOffset' in
ORDER BY clauses`, which would have taken out the reminder sweep in production. Instants
are stored through a value converter as unix milliseconds; keep using it for new
date columns.

**The model has no clock.** It cannot answer "what time is it in London" or even "what
is today's date" from its own knowledge, so the `current_time` tool exists and both
system prompts tell it never to guess. Deliberately *not* solved by stamping the time
into the conversation context: that history persists in `ConversationStore` across
follow-ups, so the stamp would silently go stale.

**Never hand the model's embed straight to Discord.** `/slop ask` can answer with an
embed, and Discord.Net throws on an over-long title, an empty field name, more than 25
fields, a non-http url, or a total payload over 6000 characters. The schema's
`[MaxLength]` hints are advisory — OpenAI does not guarantee enforcing them — so
`DiscordEmbedFactory` clamps everything and drops what does not fit. Strict structured
outputs also force every property to be present, so "unused" arrives as an empty string
or an empty object, not null; those are treated as absent. Note `EmbedBuilder.Length`
counts text but *not* image urls, so an image-only embed measures zero and must not be
mistaken for an empty one.

**Every `/slop` reply opens with a quote of the prompt that triggered it** — the original
prompt or the follow-up text — built by `SlopReplyFormatter`, which clips the quote and then the
answer so the message stays inside Discord's 2000-character limit. The quote echoes user text
verbatim, so replies go out with `AllowedMentions.None`; without it a prompt containing
`@everyone` would have the bot ping on the user's behalf.

**Component custom IDs carry state.** Buttons encode their arguments in the ID
(e.g. `forecast_hourly_{page}_({location})_{unit}`) and are matched by the wildcard
pattern on `[ComponentInteraction]`. Changing the format on one side without the
other breaks paging silently.

## CI and release

- `build-test.yml` on pull requests and pushes to `main`: a `build` job (restore, lint,
  build, test) and a `docker` job that builds the image with `push: false` to validate
  the Dockerfile.
- `release.yml` on pushing a `v*.*.*` tag: restore, build, test, then build and push the
  image to `ghcr.io/<repo>` (tags `x.y.z`, `x.y`, `latest`) and create a GitHub release
  with generated notes.
- `dependabot-auto-merge.yml` runs when Build & Test is requested for a Dependabot PR: it
  turns on auto-merge (squash) and approves the PR, so it merges once `build` and `docker`
  pass. It triggers on `workflow_run`, so it runs from the copy on `main` and isn't listed as a
  check on PRs; renaming the Build & Test workflow means updating its trigger.
