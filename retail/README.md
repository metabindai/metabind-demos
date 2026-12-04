# Metabind Retail demo

Oak&Ivory, a furniture store's shopping assistant where the conversation
itself is the product. You ask about a chair and the assistant answers in
prose, rendering product cards, comparisons, and room designs inline as native
UI.

https://github.com/user-attachments/assets/cb965ec7-c675-41d2-9ffc-22c1635efb12

*The Retail demo, running in the iOS app.*

## What is Metabind

Metabind builds agents that answer in your product's own UI, not in a chat
window: interactive interfaces that take customers straight to what they came
for, in the brand they already know. It's built from the UI, design system,
and APIs the app already has. No rewrite. It's governed, rendering only
components you've approved, enforced on every render. And it's hosted: you
define the tools, we run the server. The same agent runs inside your own iOS,
Android, and web apps, and across Claude, ChatGPT, and every MCP host, on the
open [MCP](https://modelcontextprotocol.io) standard.

This demo shows the inside-your-own-app half, rendered as real native SwiftUI
and Jetpack Compose through the Assistant SDK.

**[Start free at metabind.ai](https://metabind.ai)** ·
**[Read the docs](https://docs.metabind.ai)**

## What this demo is

Retail is a transcript. The conversation is the surface: answers stream in as
prose, and the assistant's tool results — product cards, colour and product
pickers, spec sheets, room designs — render inline as native SwiftUI through
BindJS.

It's the opposite shape to [the Finance demo](../finance), which has no
transcript at all and routes each turn onto a purpose-built surface. Same
SDKs, two shapes — read both before deciding which one your product is.

Working through this README end to end, you get:

- The Retail MCP project — catalogue search and lookup, comparison, pickers,
  room design, and image generation — installed as a project in your own
  Metabind organization.
- The iOS app running against that project.
- The Android app running against the same project.

Oak&Ivory is a fictional store, but unlike Finance this project is not
self-contained: its tools read a hosted, public demo catalogue and need
secrets bound before they work. Part 1 covers both, and
[the MCP project's README](mcp/README.md#it-is-not-self-contained) explains
exactly what it reaches and how to point it at your own catalogue instead.

## What's in this folder

| Directory | Contents |
|---|---|
| [`apple/`](apple) | iOS app on `MetabindAI` (`MetabindAssistant`), SDK pinned by release tag |
| [`android/`](android) | Android app on `metabindai-android` (`MetabindAssistant`), SDK pinned in the version catalog |
| [`mcp/`](mcp) | The Retail MCP project: BindJS components, tools, and the catalogue bindings |

## Before you start

- A Metabind account and organization — sign up at
  [metabind.ai/signup](https://www.metabind.ai/signup).
- The `metabind` CLI, 0.10.17 or newer:

  ```sh
  brew install metabindai/tap/metabind
  metabind --version
  ```

- An LLM provider API key (Anthropic, OpenAI, or Google). The Metabind Agent
  proxy holds it server-side and runs the conversation with it — the apps
  never ship a provider key.
- For iOS: Xcode 26+ (the app targets iOS 17+).
- For Android: Android Studio, JDK 17+, and GitHub Packages credentials —
  GitHub requires authentication even to read a public package.
- Optional: a [Gemini API key](https://ai.google.dev/) for image generation.
  It's a paid API — see the secrets step for what works without it.

## Part 1 — install the MCP project

Run these from this directory (`retail/`). Seven `metabind` commands
install the project, bind its secrets, and mint the key the apps use.

1. Sign up at [metabind.ai](https://www.metabind.ai/signup) if you haven't
   already — that creates your account and organization. Then sign in to the
   CLI and look up your organization's id:

   ```sh
   metabind auth login
   metabind org list
   ```

2. Install the project into that organization:

   ```sh
   metabind install --dir mcp --org <org-id>
   ```

   Unlike Finance, Retail declares secrets and outbound calls — it reads a
   hosted catalogue. Before it creates anything, `install` lists exactly
   what the tree asks for and asks you to approve it; answer `y`. (Scripts and
   agents have no one to ask: read the same list offline with
   `metabind inspect --dir mcp`, then pass `--yes`.)

   `install` always creates a new project, whatever the CLI was pointed at
   before. It mints fresh ids for everything it creates, applies the project
   settings and thumbnail from the tree, records where the tree came from,
   turns `mcp/` into a checkout of the new project, and points the CLI at the
   new organization and project, so the commands below need no flags. It
   creates drafts only — nothing serves traffic until you publish.
   `metabind status` shows the organization and project ids that Part 2 asks
   for. `install` also rewrites some files under `mcp/` to match what the
   server stored, so `git status` lists them as modified; that's expected.

3. Bind the secrets the tree declares, taking the values from your
   environment. `METABIND_API_KEY` is the shared, read-only key committed in
   [the MCP project's secrets table](mcp/README.md#secrets-this-project-needs).
   It's published on purpose: the same for everyone, granting nothing beyond
   reading the public demo catalogue. Copy the value from there:

   ```sh
   export METABIND_API_KEY=<shared-catalogue-key>
   export GEMINI_API_KEY=<your-gemini-key>   # optional
   metabind env set --from-env --dir mcp
   ```

   `GEMINI_API_KEY` is your own paid key, for image generation. Room designs
   are what make the demo feel alive, but every one is a paid image
   generation. Leave it unset and `env set` reports it as skipped; the rest of
   the assistant still works — product search, comparison, specs, and
   selection are all catalogue-driven.

4. Set the agent's LLM key:

   ```sh
   echo $ANTHROPIC_API_KEY | metabind agent set --provider anthropic --api-key-stdin
   ```

5. Publish:

   ```sh
   metabind publish
   ```

6. Mint the API key the app signs in with:

   ```sh
   metabind api-key create --name "Oak & Ivory"
   ```

   Copy the value now — it is shown once, at creation. One Metabind API key
   authenticates both the Agent proxy and the MCP server.

> [!NOTE]
> Configure the client with the org and project ids that `metabind status`
> prints — the stable internal ids, not the organization slug.

## Part 2 — run the iOS app

1. Create the gitignored local configuration from its template:

   ```sh
   cd apple
   cp Config/Local.xcconfig.example Config/Local.xcconfig
   ```

2. Fill in the ids from Part 1:

   ```xcconfig
   RETAIL_DEMO_ORG_ID = your_stable_internal_org_id
   RETAIL_DEMO_PROJECT_ID = your_project_id
   ```

   Leave `RETAIL_DEMO_API_KEY` empty — you'll enter the key on first launch.
   `RETAIL_DEMO_BUNDLE_ID` and `DEVELOPMENT_TEAM` matter only for signed
   device builds.

3. Open the project and run it (⌘R) on an iOS 17+ simulator:

   ```sh
   open MetabindRetailDemo.xcodeproj
   ```

4. Enter your Metabind API key on the launch screen and tap **Start**. Pick a
   starter prompt or ask about a chair, and watch the answer arrive as prose
   with product cards inline.

For signing, Xcode Cloud, TestFlight, and how the integration works, see
[the iOS app's README](apple/README.md).

## Part 3 — run the Android app

1. Give Gradle credentials for GitHub Packages, either as environment
   variables (`GITHUB_ACTOR` / `GITHUB_TOKEN`) or in
   `~/.gradle/gradle.properties`:

   ```properties
   gpr.user=your-github-username
   gpr.key=your-github-token
   ```

2. Create the gitignored local configuration from its template, and fill in
   the same ids from Part 1:

   ```sh
   cd android
   cp local.properties.example local.properties
   ```

3. Build, install, and launch on a device or emulator (API 26+, with the
   WebView JavaScript Sandbox available — BindJS runs component code in
   `androidx.javascriptengine`):

   ```sh
   ./gradlew :app:installDebug
   adb shell am start -n ai.metabind.retail.demo/.MainActivity
   ```

4. Enter your Metabind API key and tap **Start** — the same first-launch flow
   as iOS.

For the Compose architecture and the deliberate divergences from the iOS app,
see [the Android app's README](android/README.md).

## Where to next

- [Sell your own catalogue](mcp/README.md#it-is-not-self-contained) — replace
  the demo catalogue's ids with your own content project and assets.
- [Edit the MCP project](mcp/README.md#edit-and-push) — change a component,
  validate, push, and publish.
- [The Finance demo](../finance) — the same SDKs with the opposite shape: no
  transcript, purpose-built surfaces.
- [Metabind for Apple](https://github.com/metabindai/metabind-apple) and
  [Metabind for Android](https://github.com/metabindai/metabind-android) —
  SDK installation and API reference.
- [docs.metabind.ai](https://docs.metabind.ai) — the full guides.

## License

Apache 2.0. See [`LICENSE`](../LICENSE) and [`NOTICE`](../NOTICE) at the
repository root; `apple/`, `android/`, and `mcp/` carry their own copies
because they are meant to be copied out as starters.
