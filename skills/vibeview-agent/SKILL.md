---
name: vibeview-agent
description: Build, run, drive and test a mobile or TV app on live cloud devices with VibeView - iOS, Android, Apple TV, Android TV, Roku, and Samsung, LG, Philips and Hisense TVs. Use when asked to verify a change on a device, run the app on a simulator or emulator, build it in the cloud (including iOS without a Mac), check a React Native, Expo, Flutter or native app, a Roku channel or a smart TV web app, or create and run tests for it.
---

# VibeView agent control

VibeView runs your app on cloud iOS, Android, Apple TV and Android TV devices
(simulators and emulators), and on Roku, Samsung, LG, Philips and Hisense TVs. From the `vibeview` CLI, or its MCP server,
you can build the app in the cloud, start a session, drive the UI, read logs,
and run saved tests, so you can check that a change actually works, not just
that it compiles. Requires the `vibeview` CLI installed and
signed in (`vibeview login`, or `VIBEVIEW_API_TOKEN` set); `vibeview whoami`
tells you which account and organization you are using.

## 1. Get the app onto a device

Pick the first row that fits, then start a session (section 2).

| Situation | Do this |
|-----------|---------|
| The newest build on VibeView already contains your change, or it is a React Native/Expo debug build and you changed only JS or assets | Nothing to build. A debug build loads your JS from local Metro and hot-reloads it. Find the app with `vibeview list-apps` (MCP: `list_apps`) and its builds with `vibeview list-builds <app>` (MCP: `list_builds`). |
| You have a build file that contains your change (simulator `.app` zipped, `.apk`, Roku channel `.zip`, Samsung TV `.wgt`, LG TV `.ipk`) | `vibeview upload-app <file>` (MCP: `upload_app`). |
| A native change in a React Native/Expo app, or any code change in a Flutter, Capacitor, Kotlin Multiplatform or native app, and this machine can build it (Xcode for iOS/Apple TV) | `vibeview dev --build`. It runs the `development` profile's command from `vibeview.json` here, uploads the result, then starts the session. `vibeview build` builds and uploads without a session. |
| The same kind of change, but no Mac or no toolchain here | Cloud build: `vibeview build --cloud` (section 1.1). This is the iOS path from Linux or Windows. |
| Samsung, LG, Philips or Hisense TV app | No live dev: the session runs an uploaded build as it is. Samsung and LG: cloud-build the app folder (`vibeview build --cloud --platform tizen` / `--platform webos`; section 1.1) or upload a finished `.wgt` / `.ipk` with `vibeview upload-app` (MCP: `upload_app`). Philips and Hisense: zip the built web app (`index.html` at the top, relative paths) and upload it from the CLI, `vibeview upload-app <site.zip> --platform titanos` (Philips) or `--platform vidaa` (Hisense); for another build of the same app pass `--app <app_id>` instead. Then start a session: `vibeview dev --platform <tizen\|webos\|titanos\|vidaa> --app <app_id> --detach --json` (MCP: `dev_start`), and drive it with `press` and `focus` (section 3). To run a new build in the session: `vibeview install <file>` or `--build <id>` (MCP: `install_build`). These TVs need the Team plan or higher. |
| Web app (a site or web app at an `http://` or `https://` address) | No build and no Metro. Add it once with `vibeview add-web-app <address>` (MCP: `add_web_app`), then start a browser session with `vibeview dev --platform web --app <id> --detach --json` (`--size phone` for Phone size; MCP: `dev_start` with platform `web` and `size`). The session opens the app's address in Chrome at Desktop or Phone size; a change shows only once it is deployed there and the page reloaded (`press reload`). From CI, `vibeview deploy mark --app <id> --label <version>` (MCP: `mark_deploy`) attaches later runs to that deploy, or `run-test` / `run-checks --deploy <version>` (MCP: `deploy` on `run_test` / `run_group`) names it in the run itself. |
| Roku channel | Not cloud-built. Required: a `platforms.roku.build.profiles.development` entry in `vibeview.json` (`command` packages the zip, `artifact` is its path). Without it `vibeview dev --platform roku` refuses to start. With it, `vibeview dev --platform roku --build --detach --json` packages and uploads the channel itself, and `dev-reload` reinstalls it after an edit (section 3). |

Build rules — a build that breaks these installs and then crashes or is
refused:

- **iOS and Apple TV**: a **simulator** build (`-sdk iphonesimulator` or
  `-sdk appletvsimulator`, `CODE_SIGN_IDENTITY=-`) with the `arm64` slice,
  never a device `.ipa` or archive. `CODE_SIGN_IDENTITY=-` signs it to run
  locally (no certificate needed); an unsigned build
  (`CODE_SIGNING_ALLOWED=NO`) can't use the Keychain, so `expo-secure-store`
  fails.
- **Android and Android TV**: an `.apk` (an `.aab` can't be installed) that
  keeps the `x86_64` slice (and `x86` for Android TV) if the app has native
  code. Standard `./gradlew assembleDebug` output has it.

Upload warnings and the build page say when a build can't run (wrong
architecture, a device build), so read them. Details:
https://vibeview.io/docs/preparing-your-build.

**Debug or standalone.** A React Native or Expo *debug* build loads its JS
from Metro on this machine: that's the dev loop with hot reload, and it needs
Metro running. Every other build (a release or `preview` build,
a Flutter, Capacitor, Kotlin Multiplatform or native app) runs **standalone**:
start it with `vibeview dev --standalone` (MCP: `dev_start` with
`standalone: true`). Code changes don't hot-reload there; rebuild instead.
`list-builds` shows each build's kind (`debug`, `release`, `unknown`).

### 1.1 Cloud builds

`vibeview build --cloud` uploads the project source and runs a build
profile's command on a clean cloud builder. The result lands in the app's
build history, ready to run. The upload is every git-tracked file plus every
untracked file `.gitignore` doesn't exclude, so a stray local `.env` goes
too. `node_modules`, `ios/Pods` and `.git` never do. Add paths to a
`.vvignore` file (same syntax as `.gitignore`) to keep more out.
Builds are billed by the minute: ask the developer before starting one.
There is no MCP tool for builds: an agent with only MCP asks the developer to
run `vibeview build --cloud`, then finds the result with `list_builds`.

```bash
vibeview build --cloud --json                      # defaultPlatform, development profile
vibeview build --cloud --platform ios --json
vibeview build --cloud --platform ios --profile preview --json   # runs without Metro
```

Build only the platform you will run. `--platform all` builds, and bills,
every configured platform.

- **Profiles** live in `vibeview.json` under
  `platforms.<platform>.build.profiles.<name>`, each with a `command` and an
  `artifact` (a project-relative path; `*` is allowed in the file name).
  Three names are conventional. `development` is the default and what
  `vibeview dev` runs (a debug build for React Native/Expo). `preview` is
  the same build in Release with the JS inside, so it runs standalone.
  `production` is a signed store build that VibeView devices can't run.
  Other names work too.
- **Samsung TV and LG TV** (`tizen`, `webos`; CLI 0.79.0 or later): the
  `artifact` is the app folder (`config.xml` or `appinfo.json` at its top),
  which the cloud packages into a `.wgt` or `.ipk` (hidden files,
  `node_modules` and a top-level `vibeview.json` are left out; no symbolic
  links), or a finished `.wgt` / `.ipk`. LG TV has production builds (the
  `.ipk`, no signing credential). Samsung TV production builds (CLI 0.80.0 or
  later) are signed with the person's own Samsung certificates: they add them
  once, from a terminal, with `vibeview credentials add --platform tizen
  --author <author.p12> --distributor <distributor.p12> --name <name>` (both
  passwords are hidden prompts, so an agent can't run it for them), or on the
  dashboard's Signing tab. `autoIncrement` is refused for both.
- **Run it from the project root.** The command runs in a clean
  environment, so it must install dependencies itself (`npm ci`,
  `yarn install --immutable` for Yarn 2+, `yarn install --frozen-lockfile`
  for Yarn 1 with `"packageManager": "yarn@1.x"` in package.json (without
  it, `npx --yes yarn@1 install --frozen-lockfile`: the builders' default
  Yarn is 2+), `pnpm install --frozen-lockfile` or `bun install`, plus
  `pod install` for a bare iOS build).
- **Under `--json` nothing prompts.** A missing profile is an `error` event
  with `code: "config_required"` whose message names the key to add (e.g.
  `platforms.ios.build.profiles.preview {command, artifact}`): add it to
  `vibeview.json` and rerun. A project with no app yet gets one created from
  the build, and its `appId` is written to `vibeview.json`. Never link a
  project to a sample app (`is_sample: true` in `list-apps --output json`):
  every account starts with sample apps (Atlas; older accounts also TV
  Catalog and JetStream), and none of them is the developer's app. Show
  the developer any `vibeview.json` change you make.
- **Expo**: a managed project (no `ios/` or `android/` folder) builds with
  `npx expo prebuild --platform <p>` followed by `xcodebuild` or Gradle in the
  same command. Never use `npx expo run:ios` / `run:android` as a cloud build
  command: they need a local device and fail. Metro for the dev loop is
  `npx expo start`. Ready-made commands per framework:
  https://vibeview.io/docs/cloud-builds/frameworks.
- **Xcode and Node** can be chosen per run with `--xcode <version>` (iOS,
  Apple TV) and `--node <major>`; a version that isn't available is refused
  before anything is charged and the error lists the choices.

**Waiting and reading the result.** With `--json`, stdout is NDJSON. You
get `build_created` (the cloud build `id`), `status` (`queued`, then
`running`), `build_log` and `warning` events. While a build is queued, the
`queued` status event carries `queue` (`reason`: `builders_busy`,
`org_limit`, `builders_offline` or `starting`; `position` in line, 1 when
none is ahead; `limit`, the plan's builds at once), and a `queue` event
(`id`, `queue`) follows whenever that changes. `vibeview builds logs <id>
--follow --json` emits the same `status` and `queue` events. Each build ends with one
`build_finished` event. It carries `status`, `error_summary`,
`app_public_id`, `app_build_id` (the uploaded build it produced) and
`launch_warning`. A non-null `launch_warning` means the build won't launch
(for example an iOS 27 SDK build without the scene life cycle): fix that
before running it. A build that failed on VibeView's side (`infra_failed`,
not charged) is retried once automatically: its `build_finished` carries
`retried_as`, the new build's id; follow that one with `vibeview builds logs
<id> --follow` (which follows a retry by itself) instead of starting another. Exit code 0 means every build succeeded. On failure, read
the log before changing anything:

```bash
vibeview builds list --json              # recent cloud builds, with status
vibeview builds logs <id>                # a build's log
vibeview builds logs <id> --follow       # stream until done; exit 1 if it failed
```

With `--no-wait` it prints the ids and exits; follow up with
`builds logs <id> --follow`. A build can succeed and still be unable to run
on VibeView devices (for example a device build); its result says why.

**Running it.** Pass `app_build_id` from `build_finished` (or an id from
`list-builds`):

```bash
vibeview dev --platform ios --build <app_build_id> --detach --json               # development (debug) build, with Metro
vibeview dev --platform ios --standalone --build <app_build_id> --detach --json  # preview or any other non-debug build
```

Pass the `--platform` the build was made for. Without it `dev` uses
`defaultPlatform`, and a build of another platform's app is refused.

MCP: `dev_start` with `build_id` (plus `standalone: true` for a non-debug
build). Plain `vibeview dev` with no `--build` already picks the app's newest
debug build, cloud-built ones included.

A signed store build is made with `--production` and sent to the stores with
`vibeview submit`; that is a release task for the developer, not part of
verifying a change.

## 2. Start a session

1. For a React Native/Expo dev session, start Metro in the project
   (`yarn start`, `npx expo start` or equivalent) and leave it running. Not
   needed with `--standalone`, on Roku, or on Samsung, LG, Philips and Hisense
   TVs.
2. Start a dev session in the background and get structured output. No
   `vibeview.json` yet in this project (first run here)? Pass `--platform`
   (`ios`, `android`, `tvos`, `androidtv`, `roku`, `tizen` for Samsung, `webos`
   for LG, `titanos` for Philips or `vidaa` for Hisense) and `--app` explicitly —
   non-interactive runs never prompt, so both must be given up front (`--app`
   is the `app_id` from `upload-app` or `list-apps`):
   ```bash
   vibeview dev --platform ios --app <app_id> --detach --json
   ```
   Once `vibeview.json` exists (this run or an earlier one), a bare
   `vibeview dev --detach --json` reruns the same platform/app. A
   `{"event":"error","code":"config_required",...}` line names exactly what's
   still missing (usually `--platform` or `--app`) — pass it and retry. In an
   account whose only apps are samples, a bare `vibeview dev --json` with a
   build command in `vibeview.json` builds and uploads the app itself (this
   can take minutes; under `--detach` it logs to `.vibeview/dev-detach.log`),
   and without one it ends with `code: "no_apps"`: build or upload the app
   first. Add
   `--model "<name>"` for an exact device model (`vibeview list-devices
   --models`), `--os-version "<version>"` (e.g. `"iOS 26.4"`, `26.4`, `"Android 16"` or `"API 36"`, from
   the same list) for an OS version, or `--device-category tablet` for a
   tablet.
3. Parse the `session_ready` line from stdout:
   ```json
   {"event":"session_ready","session_id":"...","url":"...","pid":1234,"build":{...},"device":{...}}
   ```
   Use `session_id` as `--session <id>` on every verb below. The event
   fires once the session accepts commands (device up, app installed) —
   no need to poll `dev-status` first. If every device is busy, it waits in
   the queue first (`queued` events) rather than failing. `device` says what
   it runs on (`model`, `os_version`); record it with your results. `build`
   says which build was installed (`build.build`: id, version, build number),
   on a dev loop with Metro also why (`build.reason`: it prefers a
   debug build of the project's own app version over a newer one of another
   version), and the newest debug build of each other version
   (`build.other_debug_builds`). If the app shows a red error screen right
   after start ("React Native version mismatch", or "undefined is not a
   function" in a native module), the build may be from other native code —
   rerun with `--build <id>` of one of those.
4. **Immediately tell the developer the session `url`** — "watch or take
   over at any time: `<url>`". The page is a live, fully interactive view
   of the device; the developer watching along is a feature, not a risk.
   (For a session you attached to with `--session` instead of starting,
   the page is `https://vibeview.io/sandbox/<session_id>`.)

**Handed one session (`VIBEVIEW_SESSION_ID` is set).** You are in a sandbox
that was given one session and a token for it alone. Run a bare
`vibeview dev --detach --json` (no `--platform`, `--app`, `--build`,
`--model` or `--standalone`: the session has them already, and they are
refused): it attaches to that session instead of starting one, starts Metro
when the session uses it, and keeps the session running. Every verb below
then acts on it with no `--session`. That token reads, holds, drives and
stops this session, and installs builds of this session's own app into it
(`vibeview install <file>` or `--build <id>`, MCP `install_build`), nothing
wider: `list-apps`, `upload-app`, `build`, `run-test` and the rest answer that the token has the `session` scope, which is not an
error to retry; `dev-reload` of a Roku channel is refused too, since it
uploads a build (a React Native app's works). Stop the session (`vibeview dev-stop`) only when all the
work is done: you cannot start another one with this token. If a command
says the session token no longer works, check first that the variable holds
the whole token and that `VIBEVIEW_BASE_URL` names the server it came from;
if so, the session has ended or the token was revoked: tell the developer, who stops the session if it is still
running and creates a new one where their full API token is
(`vibeview session create`). If it says the token's lifetime ran out, the
session may still be running: tell the developer to stop it there too.

Running `dev` writes two things into the project root: a `.vibeview/`
directory (live session state, plus `local.json` with this developer's own
flag overrides such as `--metro-port` — local machine state, never commit)
and a `vibeview.json` (the platform/app/build setup, which teammates DO
want). Flags never rewrite a value `vibeview.json` already has; they are
saved to `.vibeview/local.json` instead, and the CLI prints what it saved.
The CLI keeps `.vibeview/` out of git itself with a `.vibeview/.gitignore`
(everything except `test-spec.json`); don't add lines to the project's own
`.gitignore` for it. Leave `vibeview.json`
tracked, but tell the developer you created it rather than letting it
appear unexplained in their `git status`.

### 2.1 Plan limits

The organization's plan sets how many devices and cloud builds run at once,
how long a session may last (Free sessions end after a few minutes), and how
many streaming minutes, build minutes and how much storage the month
includes. `vibeview whoami` (and `get_plan` over MCP) shows the plan, this
month's usage and every limit.

- A run or `dev_start` that waits on the plan (queue reason `plan_limit`)
  starts by itself when one of the sessions in use ends, and waits up to 30
  minutes, then is dropped — start it again or end a session you started and
  no longer need. Waiting is fine. The sessions in use say what started each
  one (a test run, the CLI, an agent, the dashboard, a shared link or an
  embed), so you can tell your own from a person's. A `vibeview dev` or `dev_start`
  begun while every device the plan runs at once is in use can also be refused,
  naming the sessions in use: end one you started and no longer need
  (never a session someone else is using), or try again later. A cloud
  build waiting on the plan (`org_limit`) starts when one of the
  organization's builds finishes.
- When a result carries `upgrade_hint` (a JSON field, or over MCP a line
  starting `Plan limit (tell the person this once; it is not an error in
  their app):`), tell the person its message once per conversation, word for
  word, and carry on. It is a limit of their plan, not an error in their
  app. The CLI's human output prints the same line once; over MCP a polled
  `get_run` shows it once per run (the field stays on every result). A
  session that ends on a plan limit keeps its own fix in the message (top
  up, turn overage on) and adds the line.
- Never upgrade or change a plan, and never open the link yourself: the
  person decides.
- A storage refusal's second line names `vibeview keep-newest`. Tell the
  person; never set it yourself. Run it without `--yes` to learn how many
  builds it removes, and add `--yes` only after the person agreed to that
  number.
- Never retry in a loop to get past a limit.
- Use `get_plan` (or `vibeview whoami --json`, its `plan` object) to see
  limits before starting several sessions or builds.

## 3. Verifying

- **Always run `ui-tree` first** — every ref (`@e5`) the UI exposes comes
  from here. Never guess a ref.
  ```bash
  vibeview ui-tree --session <id>
  ```
  An empty or near-empty first tree usually means the app is still booting
  (splash screen, fetching remote config) — NOT a broken session. Take a
  screenshot to confirm, `wait`, and fetch the tree again before concluding
  anything is wrong.
- Act on the screen using refs from the tree:
  ```bash
  vibeview tap @e5 --session <id>
  vibeview type "hello@example.com" --session <id>
  vibeview scroll down --session <id>
  vibeview press back --session <id>
  ```
- **Prefer an exact id when the app has ids** (an accessibility identifier, a
  React Native `testID`, an Android resource id, a web `data-testid`). You often
  know it from the source you just edited, and unlike a text it can't match a
  second element that merely contains the word, or break when the copy changes:
  ```bash
  vibeview tap --id save --session <id>
  vibeview type "sam@example.com" --into-id email --session <id>
  ```
  `find`, `wait-for`, `scroll-to` and `long-press` take `--id` too, and the
  steps of a `run-actions` list take `"id"`.
  - See the ids on screen with `vibeview ui-tree --ids` (`id="save"` after the
    element's name).
  - The whole id must match, **case included**: `Save` does not find `save`.
    `find`, `tap`, `long-press` and `type` then name ids on screen that
    contain it; use one of those. `wait-for` and `scroll-to` don't, so check
    the id with `find --id` first.
  - "id 'row' is on 2 elements" means nothing was sent: several elements (often
    the rows of a list) share the id. Don't repeat the call. Use the ref of the
    one you mean from the answer, or add an anchor: `--near` with a text
    level with it (same row), `--below` with a text higher up in the same card.
    The distance is between vertical middles, so before anything destructive
    run `find --id <id>` with the same anchor and check what it answers.
    Two that are equally near are refused again. `find --id` without an
    anchor lists them all, and picks none.
  - Not found on a long list: `scroll-to --id <id>` first (phones and tablets).
  - `focus`, `tap-focused`, `drag`, `hover` and `select` take refs only: get
    one with `find --id <id>`, on a TV too.
  - On Android the content description counts as an id, but it changes with the
    language: prefer the resource id or `testID`.
  - The MCP tools take the same `id` (section 8).
- **Send the steps you already know as one list**, not one command each:
  ```bash
  vibeview run-actions '[
    {"tool": "tap", "args": {"text": "Search"}},
    {"tool": "type", "args": {"text": "salt"}},
    {"tool": "tap", "args": {"text": "The Salt Line"}}
  ]' --session <id>
  ```
  The steps run in order, the first that fails ends the list, and one answer
  says what each did and what the screen shows at the end. Name elements by
  their text or exact id, so each step waits for its own element. Use single commands
  when you must see the screen before you can choose the next step.
  **Controls that hide by themselves need a list**: a video player shows its
  Back and Pause for a few seconds after a tap, so `tap` the screen and `tap`
  the control in one list. Sent as two commands, the control has often
  hidden again before the second one arrives ("No element matching").
- **TV: a known route in one list.** On a TV a list waits for the screen and
  reads it before every press after the first (about two seconds a press on
  a screen that animates). When you know the route, add `--key-gap-ms`:
  ```bash
  vibeview run-actions --key-gap-ms 300 '[
    {"tool": "press", "args": {"button": "dpad_down"}},
    {"tool": "press", "args": {"button": "dpad_down"}},
    {"tool": "press", "args": {"button": "dpad_center"}},
    {"tool": "wait", "args": {"seconds": 3}},
    {"tool": "press", "args": {"button": "dpad_right"}}
  ]' --session <id>
  ```
  The arrows, OK and Back that follow one another go out that many
  milliseconds apart (50 to 2000) with no screen read in between; a `wait`
  only waits and the press after it goes out at once; any other action keeps
  the usual rule. The answer still shows the screen at the end, starting
  with the focused element, so **check that focus**: keys sent quickly can
  land elsewhere while a row scrolls or a page loads. Put a `wait` after an
  OK or a Back that changes the page, and use a longer gap where a row
  scrolls. Without the flag nothing changes.
- **Read the observation in every response before deciding the next
  action.** Every mutating verb returns one of: screen unchanged, a
  `+`/`~`/`-` diff with fresh `@e` refs, a full tree, or an "unavailable"
  warning. On a TV app whose tree reports no focus, a d-pad press can instead
  say the screen changed but the tree does not show how: take a `screenshot`. Refs go stale the moment the screen changes — a stale ref is
  refused. **The refusal does NOT include the current screen**: because the
  action never ran, the observation comes back as "screen unchanged" with no
  tree, so run `ui-tree` again to get live refs before retrying. Never reuse
  a ref from a previous observation.
- **A failed action says whether you may repeat it.** `reached_device: "no"`
  (in words, "Nothing was sent."): nothing happened on the device, so fix the
  cause and send it again. `"maybe"` ("It may still have happened."): read
  `ui-tree` first and repeat it only if the screen shows it didn't happen. In
  a `run-actions` list the `no` is about the failed action only: never send
  the whole list again from the start.
- **Take a screenshot whenever you changed how something LOOKS.** The UI
  tree proves an element exists, has the right text, and occupies the right
  rect — it says nothing about colour, contrast, or whether something is
  hidden behind another view, so a screen can pass every check the tree can
  express and still be visibly broken (text the same colour as its
  background, a view drawn on top of another). Tree for structure and refs;
  screenshot for appearance. On Samsung and LG TVs a screenshot shows video as
  black: read playback from `Media now` or the player's own line in the UI tree,
  or wait for a player state with `wait-for --media <state>` (CLI 0.118.0 or later).

  **Actually look at the image** — confirming the file was written proves
  nothing about how it renders.
  ```bash
  vibeview screenshot --out ./check.png --session <id>   # then open it
  ```
  Over MCP, `screenshot` only writes the file and returns its path unless
  you pass `inline: true`, which returns the image itself (under 1 MB — a
  JPEG when the PNG is large). If you cannot
  open files on the machine running the server, `inline: true` is the only
  way you will ever see the screen. It costs a lot of context, so use it
  when appearance matters — not to confirm a tap landed, which the
  response's observation already tells you.

  Spend less on it (CLI 0.129.0 or later): `--crop @e5` or `--crop x,y,w,h`
  when only a part matters, `--max-size 800` for the whole screen, `--refs` to
  see each element's ref on the picture. The pixels of such a picture are not
  tap coordinates: tap the ref, or convert the point as the answer says.
- **Check a state instead of reading it off the tree** (CLI 0.129.0 or later):
  `vibeview wait-for "Wi-Fi" --state checked`, `wait-for @e5 --state disabled`,
  `wait-for --id email --value "ann@example.com"`. Exit code 0 only when it is
  so; otherwise the real value. Give the whole name of the control. `check: unknown` means the device does not
  report it (checked on web and most TVs, enabled on Roku, unchecked on an Android checkbox): not a pass and not
  a fail, so take a screenshot. A state is what the app reports, not how it looks.
- **An answer that says "The app crashed" or "The app is no longer running"
  is about your app, also when the action itself is `ok`** (the tap landed;
  the app went down). With `--json` it is `result.app_state`: `crashed` or
  `closed`. "Crashed before this action" means an earlier step did it, so
  report it against that one. Each crash is told once. Read `logs` for the
  whole record, then `relaunch-app` before going on.
- **When something breaks — a crash, a frozen screen, an unexpectedly empty
  tree — read the app logs before guessing.** `logs` returns the app's own
  output from the device: JS console lines, native errors, and crash
  messages (not full system logs, and not Metro's terminal — native crashes
  never appear there). The response ends with a `cursor`; pass it back as
  `--since` to see only lines that arrived after your last read, which is
  the natural loop for "did my action log what I expected". One read
  returns at most 500 lines, newest kept: read with `--since` after each
  step rather than once at the end, or older lines are cut.
  ```bash
  vibeview logs --session <id>                 # recent lines (default 100, --tail up to 500)
  vibeview logs --since 42 --session <id>      # only lines after cursor 42
  ```
- **What the app sent and got back** (Android phone and tablet emulators,
  iPhone, iPad and Apple TV simulators, Samsung, LG and Fire TV web apps): `network`
  lists the app's captured HTTP requests, newest last: method, URL, status,
  type, time and size, with whether capture is on for the app. Use it after
  an action to see whether a request went out and what came back (a 401 on
  login, a 500, a request that never happened). Like `logs`, it ends with a
  `cursor`: pass it as `--since` for only the requests since your last read.
  `--failed` keeps 4xx/5xx and errors, `--filter <text>` matches the URL,
  `--type api|doc|ws|other` the kind. `network --id <n>` reads one request
  in full: headers, bodies (long ones cut short, binary ones by size only),
  timing and a WebSocket's messages. Secret test data values,
  credential-like headers (Authorization, cookies, API keys and tokens, also
  where a body echoes them) and token or password fields in bodies and URLs
  are masked; the agent-control doc lists exactly what. An answer that is `error` says why nothing is
  recorded (capture off for the app, not available on this device): it
  never means "no traffic". A connection that was open at one read and
  closed by the next comes again under a new number with its original time:
  the same connection, now complete.
  ```bash
  vibeview network --session <id>                   # newest 50 requests
  vibeview network --since 118 --failed --session <id>
  vibeview network --id 121 --session <id>          # one request in full
  ```
  Capture is **off by default** for phone, tablet and Apple TV simulator
  apps (it decrypts their traffic, so an app that pins its certificates
  can't reach those hosts while it's on) and on for Samsung, LG and Fire TV
  web apps. `network-settings` changes it for the app the session runs (your
  own session, developer or admin role): `--capture on|off`, and
  `--add-host` / `--remove-host` for a host it never decrypts. It applies at
  once to every session of yours running the app, relaunching it there when
  the change needs it (a TV page applies it live); other people's sessions of
  the app get it without a relaunch. It says what happened on this session.
  It counts as use.
  ```bash
  vibeview network-settings --capture on --session <id>
  vibeview network-settings --add-host pay.example.com --session <id>   # a pinned host
  ```
- **Off-screen elements**: use `scroll-to <text>` rather than repeating
  `scroll down`. It scrolls until an element whose label, value, or
  accessibility id contains that text is visible, and stops early when the
  content stops changing (end of list). Omit `--direction` for vertical
  lists (it auto-detects); pass it explicitly for horizontal strips
  (on Android it goes through the strips on screen one after another).
  ```bash
  vibeview scroll-to "Delete account" --session <id>
  ```
  A `scroll-to` that never finds its text, or a `type` whose field does not
  end up holding the text, prints `error` and exits 1 — check the reason
  line and the screen before retrying.
- **Precise two-point gestures** (sliders, drag-and-drop reorder, map
  panning) need `drag` — `swipe`/`scroll` are direction-only and can't
  express them. Each end is independently a ref or `x,y`:
  ```bash
  vibeview drag @e5 @e9 --session <id>
  vibeview drag 100,400 300,400 --session <id>
  vibeview drag @e5 300,400 --press-ms 500 --session <id>
  ```
  Use `--press-ms 500` or more for long-press-to-reorder lists, and
  `--velocity 150` for slow, precise slider adjustments.
- **System alerts** (permission prompts and similar) sit above the app
  and block it. Call `alert get` first to read the message and the exact
  button labels, then act on one:
  ```bash
  vibeview alert get --session <id>
  vibeview alert accept --button "Allow" --session <id>
  ```
  On Apple TV this also covers the "Open in …?" prompt a deep link raises;
  the button is answered with the remote.
- Use `set-location --lat 51.5074 --lon -0.1278` to place the device before
  a location-based flow (maps, store finders, region-gated screens); the app
  reads it like a GPS fix. Not on TV.
- For a drive, a walk or a delivery on its way, use `move-location --points
  "51.5074,-0.1278 51.5033,-0.1195" --speed 14` (meters per second; walking is
  1.4). It answers at once and the location keeps moving: check the app on the
  way, for example with `wait-for`. `--wait` answers on arrival, for a route of
  up to 30 seconds. A new `set-location` or `move-location` ends the route.
- Use `set-camera ./ticket.png` before a flow that opens the camera (a code
  scanner, a document or profile photo): the app's camera sees that picture or
  video until you change it or the session ends. `set-camera off` goes
  back to no picture: the camera shows a card that says "No picture set for
  this camera". Over MCP the path is one on the machine running the server.
- When a flow has a Face ID, Touch ID or Android fingerprint step (phones and
  tablets), you choose the outcome. In this order: `biometric enroll` (then `relaunch-app`
  only if the app does not offer it), start the sign-in in the app, look at the
  screen, `biometric match` or `biometric nonmatch`, look again. The waiting
  Face ID prompt is not in `ui-tree` (Android's is), so the tap that raised it may say the
  screen is unchanged: take a `screenshot`. A match sent before the prompt is
  up is lost, and "sent" does not mean the sign-in worked. After `nonmatch`,
  "Not Recognized" or "Try Again" is the failure you asked for. On Android
  read the prompt with `ui-tree` (a screenshot can't show it), `enroll` also
  sets the PIN 1234, and several failures in a row block
  fingerprints for a short time (Android 17 then asks for that PIN).
- To check what the app does without a permission, use `permissions deny camera`
  (or `microphone`, `photos`, `location`, …) before the app asks; `reset` makes
  it ask again. Use it only when the task is about a permission. A prompt that
  is already on screen is `alert accept` or `alert dismiss`. The app may start
  again: the answer says so, and old refs are stale. After "may have been made"
  look at the screen before you send it again.
- To see the app as a new user does (onboarding, first sign-in), use
  `reset-app`: it closes the app, clears its data and opens it again. Its
  permissions stay. On an iPhone or iPad the app may still be signed in from
  the keychain: `reset-app --keychain` clears that, for every app on the
  simulator. The data does not come back, so reset only when the task needs a
  fresh start; for a plain restart use `relaunch-app`. On Android a
  language chosen with `set-language` goes with the data: set it again. After
  "may have been cleared" look at the screen before you send it again: the app
  may be closed.
- To zoom a map or a photo, use `pinch @e5 --scale 2` (`0.5` zooms out);
  `twist @e5 --degrees 90` turns it. The app decides how far it follows: look
  at a `screenshot` after it. When a scale does not fit, nothing was sent and
  the answer names the largest that does, if any: pinch a larger element, or
  the whole screen, or ask for less. After an error that it may have happened, look
  before you send it again: a second pinch zooms again.
- To see dates and times as someone elsewhere does, use
  `set-timezone Asia/Tokyo` (an IANA name; `default` puts the device's own
  back). On an iPhone or iPad the app starts again, old refs are stale, and
  the clock in the status bar does not change: check the app, not the clock.
- Use `add-to-gallery ./receipt.jpg` before the app opens its photo picker, to
  pick your own picture or video there. One file a call, with `set-camera`'s
  formats and limits, or a library picture's name. An iPhone or iPad already
  holds six sample pictures, Android none, and a picker sorted by date may show
  yours below them. After a "took too long" or "did not answer" error look at
  the gallery before you send it again: a second send can leave two copies.
  Everything added is gone when the session ends.
- Use `set-language <tag>` (`de`, `ja`, `pt-BR`, … or `default`) to restart the
  app in another language — for checking translations or localized
  screenshots. Only the app changes; old refs are stale after it. iPhone, iPad,
  Apple TV and Android 13+; not Roku or embed sessions.
- Use `set-status-bar clean` before App Store screenshots: 9:41, a full
  battery and full Wi-Fi and cellular signal, kept for the rest of the session
  (`set-status-bar default` puts the real one back). iOS phones and tablets
  only.
- Use `set-text-size largest` to check that the app's screens hold up at the
  biggest text a person can choose (`smallest`, `default`, or `--step <n>`
  counted from 1: 12 steps on iOS, 8 on Android). Kept for the rest of the
  session. Phones, tablets and foldables; not on TV.
- Use `open-url` to jump straight to a deep link instead of navigating by
  hand:
  ```bash
  vibeview open-url "myapp://settings" --session <id>
  ```
- **TV apps**: start the session with `--platform tvos` (Apple TV) or
  `--platform androidtv` (Android TV). Navigate with the d-pad via `press`
  (`dpad_up`/`dpad_down`/`dpad_left`/`dpad_right`/`dpad_center`), or move
  focus directly with `tap-focused` (moves focus AND activates) / `focus`
  (moves focus only, no activation).
- **Foldables**: any model `vibeview list-devices --models` (MCP:
  `list_device_models`) marks form factor `foldable` — the iPhone Duo,
  Android foldables such as the Pixel 9 Pro Fold. Start on one by its exact
  model name from that list, e.g.
  `vibeview dev --detach --json --model "iPhone Duo"` or
  `vibeview dev --platform android --detach --json --model "Pixel 9 Pro Fold"`
  (MCP: `dev_start` with `model`). It starts closed, on the cover screen. Fold with a preset
  or an exact hinge angle, and rotate:
  ```bash
  vibeview set-posture open --session <id>        # closed | partial | open
  vibeview set-posture --angle 75 --session <id>  # 0 (shut) to 180 (flat)
  vibeview rotate --session <id>                  # Duo: quarter turn clockwise
  vibeview rotate --degrees 270 --session <id>    # Duo: quarter turn back (180: half)
  ```
  Each response says where the device ended up — posture, angle and which
  screen is lit (`cover` or `inner`; the device decides — on the Duo a small
  angle can keep the inner screen lit on the way down), or the new
  orientation. The posture names come from each device's own angle ranges,
  so trust the reported `posture` over the angle you asked for: the Duo
  reads 0 as `closed` and 170 up as `open`; in between it depends on how the
  hinge got there (moved in one go it switches at about 85 degrees, moved in
  small steps it keeps the screen it had); an Android foldable uses its own
  ranges (the Pixel 9 Pro Fold: 0-30 `closed`, 31-149 `partial`, 150 up
  `open`) and its inner screen whenever it is not closed. An Android foldable rotates like a phone. Folding
  switches screens of different sizes and rotating turns the picture, so run
  `ui-tree` afterwards — old refs are stale. On other phones and tablets
  `rotate` toggles portrait/landscape (only 90 is accepted); TV devices don't
  rotate.
- **A new build into the running session**: to try a fix without starting a
  new session, `vibeview install <file> --json` uploads the file as a new
  build of the session's app and installs it into the session (`--build <id>`
  installs an uploaded build instead; `--no-launch` skips opening it). MCP:
  `install_build` with `file` or `build_id`. It acts on `--session`, else the
  handed session, else the detached dev session; one install runs at a time
  per session: the command waits for one already running, while `install_build`
  waits up to about 30 s, then says another install is still running (try
  again). Run `ui-tree` afterwards. With a
  session token it installs only builds of the session's own app; ids come
  from a file install's answer or the "Build not found" answer's list.
- **JavaScript that did not hot-reload**: run `vibeview dev-reload` (MCP:
  `dev_reload`). A React Native app loads its JavaScript again from Metro, on
  this session's device only, and the command answers once the new code runs,
  with the screen and the errors the app logged. JavaScript state is lost, the
  app's data stays. On `Metro could not build`, fix the error it prints: the
  app still runs the old code. Never take a save for running code without
  looking at the screen.
- **Roku channels**: start the session with
  `vibeview dev --platform roku --detach --json` (or `dev_start` with platform
  `roku` over MCP); after an edit run `vibeview dev-reload` (MCP:
  `dev_reload`) to re-package, upload and restart the channel in the same
  session — about five seconds. `vibeview dev --roku-debug` is for a person
  debugging in VS Code, not for you: use plain `dev --platform roku --detach`
  plus `dev-reload` (which refuses a debug session). Use `dev-reload` after
  your edits rather than `--watch`: `--watch` reloads on every save, which
  suits a person, not an agent that edits several files. The remote's
  names are `press up/down/left/right/select/back`
  (`dpad_*` also works), plus `enter`, `backspace` and the media keys `play/rewind/forward/replay/info`; `home` is refused (the session stays in your channel); `relaunch-app` restarts the channel with its launch parameters (or the ones `--params` gives); `clear-text` is unavailable. `type` lands in a focused
  on-screen keyboard; the typed text shows up in the tree as the text box's
  child label, which is what the response verifies against. `logs` returns
  the channel's console output (its `print` lines, why it exited, and the
  error plus backtrace after a runtime error); `open-url` is unavailable. A
  Back on the channel's root
  screen exits it; the session relaunches it within seconds, so a fresh
  first screen after `press back` is not a crash.

## 4. When only a human can act — stop and hand off

Some screens need things you must never guess or invent: **login
credentials, 2FA/OTP codes, CAPTCHAs, destructive confirmations
("Delete account?"), anything payment- or real-account-shaped.** When you
hit one:

1. **Stop driving.** Do not type guessed credentials, do not tap through a
   destructive confirmation to "see what happens".
2. **Ask the developer, naming exactly what you need and where**: "I'm at
   the login screen — please sign in at `<session url>` and tell me when
   you're done." The session page is fully interactive; the developer can
   drive the device directly while you wait.
3. **On resume, run `ui-tree` FIRST** — the human just changed the screen,
   so every ref you held is stale — and **verify the blocker is actually
   gone from the tree** (e.g. the login form is absent) instead of trusting
   the confirmation alone. If it's still there, say what you still see and
   ask again.

### When VibeView itself gets in your way

If VibeView — not the user's app — gets in your way (an error you can't
explain, a missing capability, confusing output), offer to tell the VibeView
team. Show the user what you will send and send it only with their OK:

    vibeview feedback bug "dev_start says build not found for a build I just uploaded" \
      --details "upload-app returned build 123; dev --build 123 failed" --session <id>

`kind` is `bug`, `friction` (worked, but confusing, slow or awkward) or `idea`.
Never include passwords, tokens, test data values or personal data. Over MCP
the same tool is `send_feedback`.

## 5. Tests

A test is a list of plain-language steps; a step starting with "Verify" is a
check. Write one when the developer asks for a repeatable check, not to
verify a one-off change (driving the session does that). Before writing one,
read "Writing tests that pass" at the end of this section.

- **AI runs use usage credit.** The first run of a new test is
  driven by the AI agent; once it passes, later runs replay the saved path
  and use AI only where the screen changed. Ask before starting AI runs.
- **Never put real credentials in steps.** Use `{{key}}` placeholders whose
  values the developer stores as test data in the dashboard.
- **A run on a new device needs a build that runs without Metro.** A React
  Native debug build without its JS inside stops at its error screen there.
  Run such tests against a `preview` (or other release) build. Without
  `--build`, a run prefers a build that runs on its own, and falls back to a
  debug build with a warning. A run on a session you hold (`run_test` with
  `session_id`) uses that session's app, Metro included.

From a shell:

```bash
vibeview create-test "Sign in" --app <app_id> \
  --steps '["Tap Sign in", "Type {{email}} into Email", "Verify the home screen shows"]' --output json
vibeview run-test <test-id> --output json            # new device, waits for the result
vibeview run-test <test-id> --build <id> --mode ai
vibeview list-groups --app <app_id>                  # the app's groups: id, name, platform, tests
vibeview run-checks --app <app_id> --output json     # all the app's tests, one device
vibeview run-checks --app <app_id> --group Smoke --group Checkout
vibeview run-checks --app <app_id> --platform ios --platform android   # one device each
```

`run-checks` and `list-groups` need CLI 0.80.0 or later
(`npm install -g vibeview@latest`). They replace `run-suite`, `run-suites` and
`list-suites`, which are deprecated.

`create-test` reuses an identical test and refuses a different one with the
same name; pass `--if-exists update` (or `new`, `fail`) to choose, and
`--group <id>` to add it to a group. `run-test` and `run-checks` always start
their own device and stop it afterwards; exit code 0 = every test passed, 1 =
a test failed, 2 = the run couldn't run or finish. `run-checks --app` also
runs the tests of the apps linked to it, `--tests <id,id>` only those tests,
and its `--timeout` (3600 s) is for the whole run. `--mode` is `hybrid`
(Smart, the default) or `ai` (AI only). `--platform android` runs an iOS
test's app on Android (same form factor), and `--retry` retries a failure
once.

**Performance limits** (CLI 0.115.0 or later). A test can fail, or only
warn, when a step's UI FPS, memory or JS heap goes past a limit: `--min-ui-fps`,
`--min-avg-ui-fps`, `--max-memory-android`, `--max-memory-ios` (MB) and
`--performance-outcome fail|warn` on `create-test`; `none` clears one with
`--if-exists update`. Set them only when the developer asks, with numbers from
a few runs of the app on one device model (`run-test --output json` lists each
step's figures under `performance`). One reading under `--min-ui-fps` breaks
it. On Android, screen changes and runs in parallel can dip, so prefer the
average there, or leave the lowest about 20 FPS of room. A step's own limits go
in the steps JSON: `{"text": "...", "performance_limits": {"mode": "custom",
"min_avg_ui_fps": 40}}`, or `{"mode": "disabled"}` for none. A figure that was
not measured never fails a run. `--max-js-heap` (MB; `max_js_heap_mb` in JSON
and over MCP) limits a React Native app's JS heap. It is checked only when the
test runs on a live dev session (`run-test <id> --session <session-id>`, or
`run_test` with `session_id`); in any other run it is not measured.

**Accessibility check.** A run on an iPhone, iPad, Android phone or tablet can
check each screen it stops on for the problems `audit` finds. `--accessibility`
on `create-test` turns it on for the test; on `run-test` and `run-checks`,
`--accessibility` or `--no-accessibility` decides for that run only, and with
neither each test's own setting applies (MCP: `accessibility_check` on
`create_test`, `run_test` and `run_group`). A run of one test lists the
problems after its result, each with its step numbers, and has them in
`accessibility` in JSON, where `step_indexes` count from 0. A run of several
tests gives one line per test (`accessibility_summary` in JSON); for a test's
list, call `get_run` with its `run_id`, or open its page. They never change a test's result or the exit
code. No findings means no problems found by the checks that ran, not that the
app is accessible: read what was not checked too.

Over MCP: `list_tests` or `create_test`, then `run_test` (or `run_group`), then `get_run`.
`get_run` answers at once, and a run takes minutes. While it says the run
is still in progress, space the calls out (for example, about 30 seconds
apart) rather than calling it back to back. With a shell, prefer
`vibeview run-test`, which waits for the result itself. `run_test` with
`session_id` runs on a session you hold, the device you are driving; without it, it starts and stops its own device.
`run_group` always starts and stops its own device. See section 8.

After a change, ask VibeView to look at the app: `explore` (optionally with a
`goal`) or `map_app`, then `get_explore`. A run takes its minutes plus any
wait for a device, so call `get_explore` a few minutes apart. From a shell,
`vibeview explore --app <id>` (add `--map` for Map the app) waits for the
result and exits 1 on new findings. Judging findings (Bug, Not a bug) stays on
the run page.

### Writing tests that pass

A short flow can be one step ("Search for Kyoto, save it, then check it is
listed under Saved"): VibeView runs a one-step test as a goal, with three
times the AI turn limit, and the AI confirms the result on every run.
Anything longer is a list of steps:

- **One action per step.** "Tap Sign in", then "Type {{email}} into Email",
  not "Tap Sign in, type the email, then tap Next". Each check is its own
  step starting with "Verify". On VibeView, a step that chains actions fails
  about three times as often as other action steps.
- **One flow per test, under about 20 steps.** Split a long journey into
  tests that each check one thing. A test starts from clean app data by
  default, so repeat a short setup, such as signing in, in each.
- **Say what to find, not how to move.** "Scroll down until 'Order #1042' is
  visible", not "Swipe up with short swipes three times"; "Go to the next
  intro page", not a swipe direction. In a test, "scroll down" names the
  content you want to see and "swipe left" names the finger's direction.
  With the CLI, `swipe`'s direction names the content instead: `swipe right`
  brings in the next page, the move a test step calls "swipe left".
- **Wait with a check.** "Verify the order list has loaded", not "Wait 20
  seconds".
- **Use test data that does not go stale**: no codes that expire, dates that
  pass, or amounts and stock that change between runs.
- **"This step needed more than N AI turns"**: split that step into smaller
  ones (or ask the developer to raise the turn limit in AI settings).
  Rewording it rarely helps.

`create-test` (`create_test`) still saves a test of more than 25 steps, or
one with a step that does several things, but answers with a warning: split
what it names.

When a run fails, read why before you edit anything. `run-test --output json`
gives each step's `status`, `error`, `error_kind` and a screenshot link;
for a single test, `get_run` over MCP names the failed step and why. Then
decide what failed:

- **The test**: the AI misread a step, or a step asks for several things.
  Change that step only.
- **The app**: the steps were right and the app went wrong. Tell the
  developer; never rewrite a test around a bug.
- **VibeView**: the device or VibeView's AI got in the way. Offer to send
  `vibeview feedback` (see "When VibeView itself gets in your way").

When the error points at none of these, ask the developer before running the
test once more, unchanged, rather than rewriting it: a failed test often
passes on its next run, and edits made on a guess do no better.

### Recording a clip for a pull request

To show a change, record a clip of the part worth showing and attach it.
Needs CLI 0.109.0 or later (`npm install -g vibeview@latest`):
```bash
vibeview record start
# ... drive the app through the change ...
dir=$(mktemp -d)
vibeview record stop -o "$dir/clip.mp4" &&
  gh pr comment --attach "$dir/clip.mp4" --body "What the change does"
```
`record stop` waits while the clip is saved, then prints the file's path,
size and length. If it says the clip is still being saved, run it again.
Keep clips short: GitHub takes 10 MB a video on a free account. Attaching
needs `gh` 2.99.0+ signed in as a person (the Actions `GITHUB_TOKEN` is
refused). `vibeview stop`/`dev-stop` save a clip started from this project
before ending the session. A clip whose picture changed size (the device was
turned) has one file per part (`clip-part2.mp4`, ...): attach every part. Over MCP:
`record_start`, then `record_stop` (call it again while it answers `saving` or
`downloading`); `record_get` fetches a clip again.

Before you attach a clip, check `end_missing` (in `--json`, the MCP result
and the `clip` of `stop_session`/`dev_stop`; CLI 0.112.0 or later), or the
line "Part of this recording may be missing." under the saved file. When it
is `true`, part of the clip may be missing: watch it, and record again if
the moment you need is not in it. Never judge this by `ended_reason`.

A whole session is recorded too once an admin has turned session recording
on (it is off by default). Once it has ended,
`vibeview session recording get <session-id> -o <path>` saves it as
one MP4 (CLI 0.111.0 or later); a clip of the moment is smaller to attach.

## 6. Cleanup

**Always** stop the session when done verifying — a running session bills
streaming minutes even when idle:
```bash
vibeview dev-stop
```
If the `dev --detach` process is killed or the computer sleeps, its session
ends on its own within about 90 seconds (unless a browser tab is watching
it) — but don't rely on that; stop it.
A session nobody uses also ends on its own after the organization's idle
timeout (30 minutes by default). Only device actions (tap, type, swipe,
press, …) and app reloads count as use; `ui-tree`, `screenshot`, `logs`,
`network`, `find`, `wait` and `wait-for` do not, and neither does keeping `dev --detach` running.
A session you did not start with `dev` (one created through the API, the
sandbox, or a collaboration link) is stopped by id:
```bash
vibeview stop <session-id>
```

## 7. Command reference

### Performance diagnostics

When investigating a slowdown, call `vibeview performance --session <id>` (MCP
`performance`) first. It reads existing CPU, memory, UI FPS and frames drawn
samples without starting collection or extending idle time. UI FPS is how often
the app kept up with the screen's refresh: about 60 when healthy, even on a still
screen; it drops when the app stutters and reads 0 when it hangs. Frames drawn is
how many new frames the app put on screen: 0 on a still screen is normal, not a
problem. Use `--window-seconds` (1–600, default 60) and `--samples --json` when
individual samples help. Summaries describe the returned page for the currently
measured app (`avg_ui_fps`, `min_ui_fps`, `avg_frames_drawn`). Do not treat
unavailable readings as zero, mix different apps, or claim a native crash/hang or
leaking allocation from these counters alone. Keep each `--after` cursor with its
originating session.

For an interaction window, bookmark `window_end_ms` from JSON reads before and
after the actions, then request `--start-ms <start> --end-ms <end>` (MCP
`start_ms`/`end_ms`) without `--window-seconds`. Bounds must increase, end no later
than server time and span at most 600 seconds. Keep them fixed when paging.
This selects existing one-second samples; it cannot measure every animation frame.
Use the returned `measurement` definitions for units and aggregation.
`reported_supported` is session-reported support, which may be tentative or historical; null means unknown. It does not confirm current availability.
Unverified fixed-window timing makes affected values unavailable and the response
partial. JS-thread collectors are not provided.

The device, its display, how each figure is measured and whether the measured
app is a debug build come from a separate call: `vibeview performance context
--session <id>` (MCP `get_performance_context`). The debug build answer follows
the measured app (`target`), so ask again after installing or opening one.
`debug_build` is `null` when unknown; on iPhone, iPad and Apple TV simulators it
is never `false`. A figure the device cannot measure says
"Not measured on this device", with the reason when there is one. Display details
are reported as unknown when they are: Android display mode, logical
dimensions/density and compositor identity can be cached up to 60 seconds; mode
refresh is its rating rather than measured instantaneous adaptive cadence;
iOS/Apple TV report cached panel geometry/scale, with refresh/DPI/renderer unknown.
Inspect display sources, observation time and scope: compositor rendering is not
app rendering, and current context does not prove a historical window's conditions.

For a manual iOS/Apple TV simulator UI responsiveness window, use `vibeview
ui-profile start --session <id>` (MCP `ui_profile_start`), perform the interaction,
then `vibeview ui-profile stop --capture <capture_id> --session <id>` (MCP
`ui_profile_stop` with `capture_id`). The UUID comes from start or `ui-profile
status` (`ui_profile_status`). Start/Stop never relaunches the app; the window has
no duration cutoff. Always stop it explicitly. Read status after an unconfirmed
request; never retry start blindly. If `stop_confirmed` is false, stop that same
capture before starting another. Results measure main-loop UI callback intervals
(p50/p95/worst, slow callback count and worst intervals), not frames drawn, GPU
frames or JS-thread work. Preserve gaps, source labels and unknown context in any
conclusion. This source is specific to iOS/Apple TV simulators; it does not add
Android frame-time support.

To go from what is on the screen to the code behind it in a React Native
development app connected through live dev, run `vibeview react-tree` (MCP
`react_tree`, CLI 0.130.0 or later): it lists the app's own components with the file and line that made
each, and a ref. Narrow it with `--find <name>`; `--all` adds the packages'. With a
ref, `vibeview react-tree <ref>` (`react_tree` with `ref`) gives that component's
props, state and place on the screen. Read the tree again after a reload: old refs
are refused. Values can be the app user's real data, so don't copy them elsewhere.

For React Native render work in a development build (React Native 0.75 or newer; 0.74
only with `react-devtools-core` 5.1 or newer), read `vibeview react-profile
status --session <id>` (MCP `react_profile_status`) first: it reports whether the
app can be profiled and the latest React render profile, and never attaches a
debugger. Start with `vibeview react-profile start --session <id>` (MCP
`react_profile_start`); it never relaunches the app, and an open React Native
DevTools stays connected. If start answers that DevTools is using React profiling,
or that the app is paused at a breakpoint, tell the user and try again after they
close DevTools or resume the app. Perform the interaction, then
`vibeview react-profile stop --capture <capture_id> --session <id>` (MCP
`react_profile_stop` with the `capture_id` from start or status). The result is
React commit counts and durations and component work; UI FPS, frames drawn, GPU
frames and JS-thread work are separate measurements.

To watch the JavaScript heap of a React Native development build, run `vibeview
js-memory start --session <id>` (MCP `js_memory_start`), use the app, read
`vibeview js-memory status --session <id>` (`js_memory_status`), then `vibeview
js-memory stop --recording <recording_id> --session <id>` (`js_memory_stop` with
`recording_id`). You get the heap now and at Start, the lowest and the highest. A missed
reading is a gap, not 0. The figures come from a development build; the released app's
memory use will differ.
`vibeview js-memory snapshot --out <file>.heapsnapshot --session <id>` (MCP
`js_memory_snapshot` with an absolute `path`) saves a JS heap snapshot, which opens in
Chrome DevTools (Memory tab, Load); it needs React Native 0.76 or newer. VibeView does
not read the file. The app freezes while the snapshot is taken: a few seconds for a
small app, over a minute for a large one, so say so first. The file can contain
tokens and personal data: never read it into the conversation or share it without
asking. The file name must end in `.heapsnapshot`. An existing file is kept unless you
pass `--force` (`overwrite: true`); a symbolic link is never replaced.

For retained session history, use `vibeview performance-trace --session <id> --out
<new-file>` or MCP `performance_trace` with an absolute `destination` on the server
computer. Use a private directory you own (Unix mode `0700`); existing files are
refused and downloads are capped at 64 MiB. The result is a Perfetto file path,
not an inline payload. It exports existing counters across measured apps, not a
native system trace or video. Do not poll these tools continuously.

### Using an existing session

Use an explicit session ID before granting access or running a test on a device you did not start. `vibeview session list --mine --status active` finds your active sessions. A borrowed-session test may apply its saved start state, including resetting the app. Use `--start-from-current-screen` (MCP `start_from_current_screen: true`) to keep the state already on the screen. A CLI interruption or timeout requests run cancellation once the run ID is known. Keep the borrowed session open and check run status after requesting cancellation.

Use manual permissions to exercise first-launch permission prompts. It skips automatic grants and leaves any permissions the app already holds. A reinstall alone may keep those permissions. On iPhone and iPad the prompts then stay on screen: answer them with `alert`. `permissions reset <name>` makes the app ask again without a reinstall.

Collaboration status does not return the existing link, its role or its lifetime. Showing status or enabling without overrides when already enabled only reads status. First enable defaults to `view` and the service’s default lifetime. Supply `view` or `control` and the TTL when issuing, updating or regenerating a link for already-enabled sharing. Regenerate or disable to invalidate old links and disconnect their guests. Pass the link back only to the person who requested it. Avoid putting tokens in chat or logs.

For CLI `--out` and MCP `destination`, choose a new filename in a private directory you own. On Unix, the directory must have permissions `0700` and the tool creates the file with permissions `0600`. Both refuse an existing destination. For MCP, the path must be absolute on the server’s computer.

Personal sessions follow organization and service deadlines. Token TTL only limits the credential. Labels and reuse belong to Platforms account sessions (`partner_account_create_session` with `labels` and `reuse` in its body). The organization event webhook settings have `session.created` (the session has begun starting) and `session.ended`. Wait for active status before driving a device. `vibeview webhooks` manages build webhooks.

### Device controls

Use a fresh UI tree before `select`. HTML options use an exact label, including an empty label, with a zero-based index for repeated labels. Missing, disabled or ambiguous options are refused. Native wheel pickers on supported iOS and Android devices use bounded moves and confirm the resulting value. If a picker moved or changed, read the current tree. A shortcut sends one sequence to the focused app or page. A device, page or app confinement can refuse it.

`set-appearance` accepts a partial set of device settings and reports which applied, were skipped or failed. Check those results before using a screenshot as evidence. iPhone and iPad settings depend on OS and device support, including Liquid Glass and device color filters. A filter available in the dashboard preview alone is skipped. Android supports dark/light mode, font size, contrast, reduced motion and color filters, with borders on some devices. Android TV skips the font size. Other TVs and web sessions offer no device appearance settings.

App logs are the default. System logs contain recent session action and test-execution messages, with up to 500 entries and 512 KiB retained and up to 64 KiB in one reply. Use the cursor only in the same source and session. A refusal means start again without a cursor. Log reads leave the idle deadline in place. CLI and MCP network output keep credentials masked regardless of the dashboard’s **Show credential headers** preference.

Every verb accepts `--session <id>` to target a specific session (falls
back to the current project's `vibeview dev --detach` session if omitted)
and `--json` to print the raw response envelope as one JSON line instead of
human-readable text.

| Verb | Args | Purpose |
|------|------|---------|
| `ui-tree` | `[--ids]` | Fetch the ref-annotated UI tree for the current screen. `--ids` shows each element's id. |
| `audit` | — | Accessibility problems on the current screen (MCP: `accessibility_audit`): unnamed controls, unreported toggle states, small targets, repeated names. iOS and Android phones and tablets. After UI changes, run it, fix what it names, run it again. |
| `logs` | `[--source app\|system] [--tail <n>] [--since <cursor>]` | Read App or System logs. App cursors are numbers and System cursors are strings. |
| `network` | `[--since <cursor>] [--tail <n>] [--failed] [--filter <text>] [--type <api\|doc\|ws\|other>]` or `--id <n>` | The app's captured HTTP requests (Android phone and tablet emulators; iPhone, iPad and Apple TV simulators; Samsung, LG and Fire TV web apps), newest last, with whether capture is on. The response's `cursor` feeds the next call's `--since`; `--id` reads one request in full (headers, bodies, timing, WebSocket messages). |
| `network-settings` | `--allow-offline <on\|off>` | Change offline permission for the saved app installed last. Applies to new iPhone and iPad sessions. Send separately from capture changes. |
| `network-settings` | `[--capture <on\|off>] [--add-host <host>] [--remove-host <host>]` (at least one) | Change the session's app's capture settings: capture on or off (off by default on phones, tablets and Apple TV simulators), and the hosts it never decrypts. Applies to the session at once, relaunching the app when needed. Your own session; developer or admin role. |
| `screenshot` | `[--out <path>] [--max-size <px>] [--crop <ref\|x,y,w,h>] [--refs]` | Capture a screenshot of the current screen and save it to disk. Without options, on a phone or tablet its pixels are tap coordinates: a point read off it can be tapped as is — never rescale. With `--max-size` or `--crop` they are not: use the ref, or the conversion the answer gives. |
| `tap` | `<target>`, `--text <text>` or `--id <id>` `[--double] [--below <text>] [--above <text>] [--near <text>] [--timeout <s>]` | Tap (`--double`: double tap, iOS and Android phones and tablets; never two `tap` calls) an element by ref (e.g. `@e5`), or coordinates (e.g. `100,200`) in the space of the tree's rects and the screenshot's pixels, or by its text: `--text "Sign in"` taps the element with that text, found as `find` finds it except that a button wins over a plain label outside it with the same words, waiting up to 5 seconds for it to appear, with no `ui-tree` read first (phones, tablets and web apps). `--id save` does the same for the element whose id is exactly that. |
| `hover` | `<target>` or `--x <n> --y <n>` | Desktop web only: move the mouse over an element by ref or a point and leave it there, without clicking, for menus and tooltips that open on hover. Read the screen again before clicking what it opened. |
| `long-press` | `<ref>`, `--text <text>` or `--id <id>` `[--ms <n>]` | Long-press (touch and hold) an element by its ref, or by its text or exact id as `tap` does. |
| `pinch` | `--scale <n>` with `<ref>`, `<x,y>`, `--text <text>` or `--id <id>` | Zoom a map, a photo or a page with two fingers: above 1 in, below 1 out (0.1 to 10). Without a target, in the middle of the screen. iOS 18 and later, Android phones and tablets; not on embed sessions. |
| `twist` | `--degrees <n>` with `<ref>`, `<x,y>`, `--text <text>` or `--id <id>` | Turn a map or a photo inside the app with two fingers, clockwise (below 0 the other way, up to 360). To turn the device, use `rotate`. Where `pinch` works. |
| `swipe` | `<direction>` `[--distance <short\|medium\|long>]` | Swipe; the direction names the content to reveal. To scroll, use scroll. |
| `scroll` | `<direction>` | Scroll the view up, down, left or right: the command for scrolling. Sends wheel input in a desktop browser or on an LG TV. |
| `scroll-to` | `<text>` or `--id <id>` `[--direction <up\|down\|left\|right>] [--max-scrolls <n>] [--element-type <type>]` | Scroll until an element matching the text, or with exactly that id, is visible. Stops at end of list. `--element-type` goes only with a text; `--id` is for phones and tablets. |
| `drag` | `<from>` `<to>` `[--velocity <n>] [--press-ms <n>] [--hold-ms <n>]` | Drag between two points, each an `@ref` or `x,y`. The only precise two-point gesture. |
| `alert` | `<get\|accept\|dismiss>` `[--button <label>]` | Inspect or respond to a system alert on iOS, Apple TV or Android. |
| `biometric` | `<enroll\|unenroll\|match\|nonmatch>` | Enroll Face ID, Touch ID or an Android fingerprint, or make a check succeed or fail; the device decides which it has, and the answer names it. Order: `enroll` (then `relaunch-app` only if the app does not see it), start the sign-in, look at the screen, `match` or `nonmatch`, look again. "Sent" is not "signed in": one sent before the prompt is up is lost, so if the prompt has not changed send it again (after `nonmatch` a prompt that says "Face Not Recognized" or "Try Again" is the failure you asked for). Refused when nothing is enrolled; every session starts that way. After "Face Not Recognized" or "Try Again" a `match` still succeeds; on Touch ID the third failure closes the prompt. On Android `enroll` also sets the PIN 1234 (`unenroll` removes both), and several failures in a row block fingerprints for a short time. iPhones, iPads, Android phones and tablets; not on TV, web, embed, share-link or test-run sessions. |
| `type` | `<text>` [`--into <ref>` or `--into-id <id>` [`--clear`]] | Type text into the currently focused input field. With `--into @e5` (phones, tablets and web apps), tap that text field and type into it in one call, `--clear` emptying it first: prefer it to `tap` then `type`, since, when the screen shows its text fields, a ref that is not one is refused (naming them) instead of the text landing in whatever field had focus. `--into-id email` names the field by its exact id. On a phone or tablet a line break presses Enter and submits the field (`$'query\n'`), like `press enter`. |
| `keys` | `<sequence>` | Shortcut such as `cmd+a` on iOS or `ctrl+a` in Android or desktop web. |
| `select` | `<ref> <value> [--index <n>] [--order <next\|previous>] [--max-attempts <n>]` | On web use the label and, when needed, index. On native wheels use direction (default next) and attempt limit (1 to 30, default 15). |
| `set-appearance` | `--mode`, `--text-size`, `--increase-contrast`, `--reduce-motion`, `--reduce-transparency`, `--show-borders`, `--liquid-glass-opacity`, `--look-and-feel`, `--color-filter`, `--color-filter-type` | Set at least one device setting. Mode is dark/light, look and feel clear/tinted, opacity 0–1, text index 0–11 on iOS or 0–7 on Android, and switches on/off. A filter type requires the filter on. |
| `clear-text` | — | Clear the text in the currently focused input field. |
| `hide-keyboard` | none | Close the on-screen keyboard (iOS and Android phones and tablets; MCP: `press` with `hide_keyboard`). It never presses Return, and the field keeps its text. An error says it is still up: tap something outside the field. |
| `press` | `<button>` | Press a device button or perform a system gesture (home, back, d-pad, etc). In a web session: `back`, `forward` or `reload`. |
| `crown` | `<up\|down>` `[--turns <n>]` | Turn the Apple Watch's Digital Crown (see "Apple Watch" below). `down` shows later rows; about half a turn moves a list. `--turns` 0.1 to 10, default 1. Always the watch: the iPhone has no Crown. |
| `open-url` | `<url>` | Open a deep link in the app under test, never a browser. Android: a link the app has no screen for fails. iOS/Apple TV: only the app's own URL scheme (`myapp://...`); a web or system link is refused. In a web session: a web address (`https://...`) opened in place of the page on screen. |
| `relaunch-app` | `[--params <json>] [--app-clip-url <url>]` | Close the app and start it again (cold start, data kept) — for "does it persist after a restart" checks. The app log keeps streaming. Not on embed sessions. `--params '{"skipOnboarding":true}'` starts it with those launch params instead of the last launch's (`'{}'` clears them). `--app-clip-url <https url>` starts it with that App Clip URL on an iPhone or iPad simulator (`''` clears it). |
| `reset-app` | `[--keychain]` | Close the app, clear its data and open it again, as it was last opened; permissions stay. `--keychain` (iPhone and iPad) also clears the saved sign-ins of every app on the simulator. iPhone, iPad, Android phones and tablets; not on embed sessions. |
| `set-timezone` | `<Area/City\|default>` | Set the device's time zone; `default` is the one the session started with. iPhone, iPad (the app starts again), Android phones and tablets; not on embed sessions. |
| `set-posture` | `<closed\|partial\|open>` or `--angle <0-180>` | Fold or unfold a foldable device (form factor `foldable`: the iPhone Duo, Android foldables) to a preset or an exact hinge angle — exactly one. Reports posture, angle and lit screen. Errors on a device without a hinge. |
| `rotate` | `[--to <portrait\|landscape>]` or `[--degrees <90\|180\|270>]` | Rotate the device and report the new orientation. Prefer `--to`: it turns only when needed (not on the iPhone Duo). Phones/tablets and Android foldables toggle portrait/landscape (90 only); the iPhone Duo turns a quarter clockwise by default. Not on TV. |
| `shake` | — | Shake the device once, like the dashboard's Shake button, to open an app's shake-triggered menus (a bug-report screen, the React Native developer menu in a debug build). Phones, tablets and foldables; not on TV or embed sessions. |
| `set-network-condition` | `<normal\|offline\|2g\|3g\|4g\|high-latency>` | Switch the device's network: `offline` to check how the app handles no connection, `2g`, `3g`, `4g` or `high-latency` to check it on a slow one (CLI 0.126.0 or later), `normal` to put it back. It applies to the whole device and stays until you change it or the session ends. Phones and tablets (iOS and Android). |
| `permissions` | `<grant\|deny\|reset> <name>` | Grant, deny or reset one app permission before the app asks: `camera`, `microphone`, `photos`, `location`, `location-always`, `contacts`, `calendar`, `motion`, `reminders` (iOS) or `notifications` (Android). Done only once the device was read back. A prompt on screen is `alert`'s. MCP: `app_permissions`. iOS simulators, and phone and tablet emulators with Android 13 or later. |
| `push` | `[--title <text>] [--body <text>] [--data <key=value>]... [--ios-payload <file>] [--android-data <file>] [--open]` | Send the app a push notification, with at least a title, a body or data. `press home` first: many apps show no notification while they are open, and then `--open` has nothing to open. `--data` is a value the app reads; repeat it for more. `--open` opens the notification too: on iOS always use it when you need the tap, because a later tap comes too late. A message without a title and body is refused on iOS. The two file flags take a JSON file with everything the app gets on that platform (for push services with their own fields). After a timeout or a "may have been delivered" answer, check the screen (`ui-tree`) before sending it again: a second send is a second notification. iPhone and iPad simulators, Android phone and tablet emulators; not on TV, web apps or embed sessions. |
| `background-app` | `[--seconds <1-30>]` | Send the app to the background, as a person pressing Home does. With `--seconds` it comes back by itself; without, it stays there until `foreground-app`, so a longer wait is yours. An app that crashed meanwhile is an error that says so; one that was no longer running starts again, and the answer says that. iOS, Apple TV, Android and Android TV simulators and emulators; not on embed sessions. |
| `foreground-app` | — | Bring the app back from the background as it was left, without restarting it. |
| `set-camera` | `<file\|name\|off>` `[--name] [--no-loop]` | Show the app a picture or video as the device's camera: a local PNG, JPEG, MP4 or MOV file (uploaded for this session only), the name of a picture in the library, or `off` for no picture. `--name` reads the value as a library name even when a file has it; `--no-loop` plays a video once and keeps its last frame on. iPhone, iPad, and phones and tablets on Android 14 to 17; not on embed sessions. |
| `add-to-gallery` | `<file\|name>` `[--name]` | Add a picture or video to the device's gallery (Photos on iPhone and iPad), for the app's photo picker: a local PNG, JPEG, MP4 or MOV file (uploaded for this session only), or the name of a picture in the library. `--name` reads the value as a library name even when a file has it. The answer names the file as the device has it. iPhone and iPad simulators, Android phone and tablet emulators; not on TV, web, embed, share-link or test-run sessions. |
| `set-language` | `<tag\|default>` | Restart the app in another language (`de`, `pt-BR`, …) or the device's (`default`). Only the app changes. iPhone, iPad, Apple TV, Android 13+; not Roku or embed sessions. |
| `move-location` | `--points "<lat,lon> <lat,lon> ..." --speed <n> [--wait]` | Move the simulated location in straight lines through 2 to 200 points at one speed (0.1 to 300 meters per second), for at most an hour. Where `set-timezone` works. |
| `set-status-bar` | `<clean\|default>` | Show the clean screenshot status bar (9:41, full battery and signal) or the device's own. iOS phones and tablets only. |
| `set-text-size` | `<smallest\|default\|largest>` or `--step <n>` | Set the device's text size: a named size or an exact step from 1 (12 on iOS, 8 on Android) — pass exactly one. Reports the step it set. Phones, tablets and foldables; not on TV. |
| `get-clipboard` | — | Print the text on the device's clipboard and nothing else, to check that the app's Copy worked. The text can be a secret (a one-time code, a token): do not echo it. Phones and tablets; not on TV, web, embed, share-link or test-run sessions. |
| `set-clipboard` | `<text>` | Put text on the device's clipboard (up to 8,000 characters; `""` clears it), then paste it with the field's Paste menu (`long-press` the field, then tap Paste). On iOS a keyboard paste (`keys cmd+v`), or an app that reads the clipboard by itself, shows the Allow Paste prompt first: `alert accept` answers it. Text that begins with a dash can follow `--`. The text can be a secret: do not echo it. Phones and tablets; not on TV, web, embed, share-link or test-run sessions. |
| `set-location` | `--lat <n> --lon <n>` | Set the device's simulated GPS position (decimal degrees; west and south are negative) for location-based flows; `--default` alone goes back to where the session started. Phones, tablets and foldables; not on TV. |
| `wait` | `[--ms <n>]` | Wait for a specified number of seconds before continuing (default: 2s). |
| `run-actions` | `'<json>'` or `--file <path>` `[--key-gap-ms <n>]` | Run a list of 1 to 20 actions in one call, e.g. `'[{"tool":"tap","args":{"text":"Search"}},{"tool":"type","args":{"text":"salt"}}]'`. Each action is one of `tap`, `long-press`, `pinch`, `twist`, `swipe`, `scroll`, `scroll-to`, `drag`, `type`, `clear-text`, `press`, `crown`, `alert`, `biometric`, `wait`, `wait-for`, `tap-focused`, `focus` with its arguments by name (below). They run in order; the first that fails ends the call and the rest are not run; one answer says what each did and what the screen shows at the end. Use it when you already know the next few steps. An action that names its element does not wait for the rest of the screen: after one that brings up a banner, wait for the banner (`{"tool":"wait-for","args":{"text":"..."}}`) and then for it to go (the same with `"gone":true`) before tapping under it; a `gone` wait alone can pass before the banner appears, and a banner that never appears stops the list at its wait. Close a dialog that stays with a tap. The waits in one call add up to 30 seconds at most (a `wait-for` counts its `timeout`, 10 unless given). On a TV, `--key-gap-ms <50-2000>` sends the arrows, OK and Back that follow one another that many milliseconds apart with no screen read in between (see "TV: a known route in one list"). |
| `wait-for` | `<text>` or `--id <id>` `[--gone] [--timeout <s>] [--below <text>] [--above <text>] [--near <text>]`, or `--log <text>` `[--timeout <s>]`, or `--media <state>` `[--timeout <s>]`, or `<ref\|text>` or `--id <id>` `--state <state>` and/or `--value <text>` `[--timeout <s>]` | Wait until an element is on screen, or with `--gone` until it is not (default 10 seconds, at most 30), then answer with what changed. Use it after an action that loads something, in place of a fixed `wait`. With `--log`, wait until the app logs a line containing the text since your last action, and answer with that line only (no screen: read it with `ui-tree`, or put the wait after the action in a `run-actions` list, whose answer ends with the screen). Pick a line only the expected event writes, not one every key press writes. With `--media <state>` (Samsung and LG TVs; CLI 0.118.0 or later), wait until a video player is `playing`, `paused`, `buffering`, `ended` or `error`, now or since your last action, and answer with the player's line (no screen). With `--state` (`checked`, `unchecked`, `enabled`, `disabled`, `selected`, `unselected`, `focused`, `unfocused`) or `--value` (exact text; `""` = empty field) it checks one element instead (default 5 seconds) and exits 1 unless that is so: see "Check a state". |
| `find` | `<text>` or `--id <id>` `[--below <text>] [--above <text>] [--near <text>]` | Find an element by text, or by its exact id, with optional spatial constraints, and get its ref. When several have the id it lists them all and picks none. |
| `tap-focused` | `<ref>` | TV: move focus to an element and press SELECT in one step. |
| `focus` | `<ref>` | TV: move focus to an element without activating it. |

Dev-loop lifecycle commands (not registry verbs, but needed for every run):

| Command | Purpose |
|---------|---------|
| `dev --detach --json` | Start a device + Metro-tunnel session in the background, emitting `session_ready`/`warning`/`error` JSON events on stdout. Add `--model "<name>"` to pick an exact device model, `--os-version "<version>"` an OS version. |
| `dev --build <id>` | Run that uploaded build instead of the app's newest debug build (combine with `--app`, `--platform`, `--model`, `--detach --json`). Only a debug build (kind `debug` in `list-builds`) is accepted, including a debug build with its JS bundle embedded; a release build is refused (run it with `--standalone`); on Samsung, LG, Philips and Hisense TVs any build runs. Not on Roku. |
| `dev --build` | With no id: run the `development` profile's build command on this machine, upload the result, then start the session. Needs the local toolchain (Xcode for iOS); use `build --cloud` otherwise. |
| `dev --standalone` | Run a build as it is, with no Metro and no tunnel: a release or preview build, or any non-React Native app. With `--build <id>` that build; without, the app's newest release build. Samsung, LG, Philips and Hisense TV sessions always run this way, without the flag. Not on Roku. |
| `build --cloud` | Build a `vibeview.json` profile on a cloud builder and add the result to the app's builds: `--platform <p>\|all`, `--profile <name>`, `--json` (NDJSON; `build_finished` carries `app_build_id`), `--no-wait`, `--download`, `--xcode`, `--node`. Without `--cloud`, `build` runs the command locally and uploads. |
| `builds list` / `builds logs <id>` | Recent cloud builds and their status; a build's log (`--follow` streams until it ends and exits 1 if it failed). Also `builds download <id>` and `builds cancel <id>`. |
| `upload-app <file>` | Upload a zipped simulator `.app`, an `.apk`, a Roku channel `.zip`, a Samsung TV `.wgt`, an LG TV `.ipk`, or a Philips or Hisense TV site `.zip` with `--platform titanos` / `vidaa`; prints the `app_id`. For an `.apk` that is both a phone and a TV app, `--platform android` / `androidtv` picks which app it becomes. `--note` labels the build, `--output json` for structured output. |
| `list-apps` | List the organization's apps: id, name, platform, bundle id / package; sample apps are marked (`is_sample` in `--output json`). |
| `list-builds <app>` | List an app's uploaded builds, newest first: id, version (build number), platform, kind (`debug`/`release`/`unknown`), upload time, expiry (the **Expires on** date, `expired`, or `—` when it has no **Expires on** date yet: not due, **Keep** on, or the app's newest build), note. `--json` prints an array. |
| `add-web-app <address>` | Add a web app by its address (`--name`, `--json`); prints its app id and host. |
| `deploy mark --app <id> --label <label>` | Mark a new deploy of a web app (`--commit <sha>`, `--json`): runs started afterwards are attached to it; until then they are Unversioned. With `--address <url>` (label optional) it marks a preview instead, such as a pull request's copy: the app's own address does not change, and only a run given the same `--address` tests it. |
| `dev --platform web` | A browser session on a web app (`--size desktop\|phone`, default desktop; `--app`, `--detach --json`). No Metro, no live reload, no `--build`. |
| `list-devices --models` | List the device models you can start (the names `--model` takes); foldables are marked `foldable`. With CLI 0.120.0 or later the table also shows each iPhone with an Apple Watch, `<model> + Apple Watch`: start it with `--companion apple_watch`, and `--model`, if you give it, takes the iPhone's own name (`<model>`), not the row's. `--companion apple_watch` lists only those, in JSON too; `--output json` without it lists none (see "Apple Watch" below). |
| `dev-status` | Check on the current project's detached dev session. |
| `dev-stop` | End the current project's detached dev session. |
| `vibeview stop <session-id>` | End any session by id — one created through the API, the sandbox, or a collaboration link. |
| `camera-media add <file>` / `list` / `remove <name>` | The organization's library of camera pictures and videos, shown by name with `set-camera`. `add` takes a PNG or JPEG up to 10 MB or an MP4 or MOV up to 50 MB and 60 seconds; `--name` names it, `--replace` swaps the file of a name that exists. Needs a full API token, not a session token. |
| `session list` | List a page, newest first. Filter with `--status`, `--platform` (both repeatable), `--source`, `--app`, `--mine`, `--search`. Use `--limit`, `--offset`, `--json`. |
| `session share <id>` | Show status, `--enable`, `--disable`, or `--regenerate`. Issue a link with `--role <view\|control>` and `--ttl <seconds>` (60–86400). |
| `session token <id>` | Mint for an existing owned session using full-access credentials. Use `--out <path>` for a new private file, and `--ttl <seconds>` (60–86400) for a shorter lifetime. Without `--out` it prints the credential. |
| `run-test <test-id> --session <id>` | Use an existing session. Optionally add `--start-from-current-screen`. Omit new-device, tunnel, per-run data and CI metadata flags. |
| `cancel-run <run-id>` | Request cancellation of a test, group, batch or Explore run and return the status link. |
| `install [file]` | Install a build into the running session without a new session: `<file>` is uploaded as a new build of the session's app first, or `--build <id>` installs an uploaded build. `--session <id>`, `--no-launch`, `--permissions <automatic\|manual>`, `--json`. |
| `dev-reload` | Reload the app in the detached session. React Native: load the JavaScript again from Metro and answer once it runs. Roku: re-package, upload and restart the channel. |
| `vibeview feedback <bug\|friction\|idea> "<summary>"` | Send the VibeView team a report about VibeView itself (not your app), only after the user OKs it: `--details`, `--session` (defaults to the detached session, if any), `--quote` (the user's own words). Works with no session. |
| `create-test` / `run-test` / `list-groups` / `run-checks` | Tests from a shell (section 5). |
| `whoami` | Show the signed-in account and organization. |

The actions of a `run-actions` list take their arguments by these names
(numbers as numbers, `gone` as `true`; `vibeview run-actions --help` prints
the same list):

| Action | `args` |
| --- | --- |
| `tap` | `target` (`"@e5"` or `"120,340"`), `text` or `id`; with `text` or `id` also `below`, `above`, `near`, `timeout`; `double` (`true` for a double tap); `screen` |
| `long-press` | `ref`, `text` or `id` (`text` and `id` with `below`, `above`, `near`, `timeout`); `duration_ms`; `screen` |
| `pinch` | `scale`; `target` (`"@e5"` or `"120,340"`), `text` or `id` |
| `twist` | `degrees`; `target`, `text` or `id` |
| `swipe` | `direction`, `distance`, `screen` |
| `scroll` | `name` (`up`, `down`, `left` or `right`), `screen` |
| `scroll-to` | `text` or `id`, `direction`, `max_scrolls`, `screen`; with `text` also `element_type` |
| `drag` | `from`, `to`, `velocity`, `press_duration`, `hold_duration`, `screen` |
| `type` | `text`; the field as `ref` or `id`, with `clear_first`; `screen` |
| `clear-text` | `screen` |
| `press` | `button`, `screen` |
| `crown` | `direction` (`up` or `down`), `turns`, `screen` |
| `alert` | `action`, `button` |
| `biometric` | `action` (`match` or `nonmatch`) |
| `wait` | `seconds`, `screen` |
| `wait-for` | `text` or `id`, `gone`, `timeout`, `below`, `above`, `near`, or `log` and `timeout`, or `media` (`playing`, `paused`, `buffering`, `ended` or `error`) and `timeout`; or `ref`, `text` or `id` with `state` and/or `value`, `timeout`; `screen` |
| `tap-focused`, `focus` | `ref` |

`screen` is `"watch"` for an action on the paired Apple Watch (leave it out for
the iPhone; `crown` always goes to the watch). Put it in each action's `args`,
never on the call. A list that used both screens answers with
`observations.main` and `observations.watch`, each with that screen's
`app_state`.

The CLI also has store-submission commands (`submit`, `submissions`,
`testflight`) for shipping a signed production build. Leave those to the
developer unless they ask; run `vibeview submit --help` for the current
options.

### Apple Watch

An iPhone can start with a paired Apple Watch (paid plans, CLI 0.116.0 or
later): `vibeview dev --platform ios --companion apple_watch` or
`vibeview session create --platform ios --companion apple_watch`; over MCP,
`dev_start` with `companion: "apple_watch"`. Start one only for an app with a
watch app (it comes from the iPhone build). The start prints the watch's line
(`Apple Watch: ready, its app is installed.`, `Apple Watch: not running: ...`);
a start that says `Apple Watch: still starting.` is fine: the first command
for the watch waits for it. With CLI 0.120.0 or later the watch's line is
preceded by the build's watch-app line (`This build has no watch app.`,
`watch_notice` in JSON), `dev_start` may answer before the watch is up, and
`list-devices --models` (the table, or with `--companion apple_watch` only
these, JSON too) and `list_device_models` list each iPhone with an Apple
Watch. Its row's name (`iPhone 17 + Apple Watch`) is not a model: start it
with the companion and, to pick one, the iPhone's own name
(`--model "iPhone 17"`; MCP: `model: "iPhone 17"`).

- Every command acts on the iPhone unless it has `--screen watch` (MCP:
  `"screen": "watch"` in the tool's args). These take it: `ui-tree`, `logs`,
  `screenshot`, `find`, `tap`, `long-press`, `swipe`, `scroll`, `scroll-to`,
  `drag`, `type`, `clear-text`, `press`, `crown`, `relaunch-app`, `wait`,
  `wait-for`. Any other with `--screen watch` is refused, nothing sent.
- The watch's refs start with `w`: `ui-tree --screen watch`, then
  `tap @w5 --screen watch`. An `@e` ref is the iPhone's; a ref of the other
  screen is refused, naming its screen.
- `press home` presses the Crown, `press side` the side button; no other
  button. `crown down` shows later rows (`--turns`, default 1).
- The watch refuses `alert` (read its screen and tap the button by its full
  name), `select` (turn the wheel with `crown`), `keys` (use `type`),
  `tap --double`, `logs --source system`, `wait-for --log`/`--media` and
  `relaunch-app --params`/`--app-clip-url`.
- A system prompt on the watch stands in front of its app; a tree read shows
  only the prompt. Tap a button by its full name, and bring one below the
  edge up with `scroll`, `swipe` or `crown` first. `press home` on a prompt
  answers "Don't Allow".
- For about the first two minutes after the watch starts, data the iPhone app
  sends to its watch app (WatchConnectivity) can arrive 5 to 15 seconds late;
  after that, within a second or two. It is late, not lost: after an action
  on the iPhone, run `wait-for <text> --screen watch --timeout 30` (MCP:
  `"screen": "watch"` and `"timeout": 30` in the tool's args) rather than one
  read, and do not report those seconds as the app's bug.
- `The Apple Watch is still starting.`: nothing was sent, try again shortly.
  `The Apple Watch is not running.` plus a reason: tell the person, who can
  press **Try again** under the watch on the session's page.

## 8. If you're calling VibeView over MCP

The device controls are exposed as MCP tools by `vibeview mcp`, so an agent
with no shell can run the whole loop. Their tool names are the CLI verbs with
hyphens replaced by underscores (`audit` is `accessibility_audit`; `ui_tree`, `tap`, `scroll_to`, `long_press`,
`clear_text`, `open_url`, `tap_focused`, ...), each taking its args by name
(`tap {target: "@e5"}` or `tap {target: "100,200"}`, `scroll_to {text: "..."}`,
`drag {from: "@e5", to: "300,400"}`, `alert {action: "get"}`) plus an
optional `session_id`. `run_actions {actions: [{tool, args}, ...]}` takes the
same tool names and arguments as a list, and on a TV an optional
`key_gap_ms` (the `--key-gap-ms` above). `tap`, `long_press`,
`type`, `find`, `wait_for` and `scroll_to` take `id`, an element's exact id (on
`type` it is the field: `type {id: "email", text: "..."}`), and
`ui_tree {ids: true}` shows the ids. `biometric`, `add-to-gallery`,
`get-clipboard` and `set-clipboard` are CLI commands (or `biometric`,
`add_to_gallery`, `get_clipboard` and `set_clipboard` over the REST API), not
MCP tools.

Use these arguments on the device tools, along with an optional `session_id`:

| MCP tool | Args |
| --- | --- |
| `keys` | `sequence` |
| `select` | `ref`, `value`, `index`, `order`, `max_attempts` |
| `set_appearance` | `mode`, `text_size`, `increase_contrast`, `reduce_motion`, `reduce_transparency`, `show_borders`, `liquid_glass_opacity`, `look_and_feel`, `color_filter`, `color_filter_type` |
| `app_permissions` | `change` (`grant`, `deny` or `reset`), `permission` |
| `reset_app` | `keychain` (true or false) |
| `set_timezone` | `timezone` |
| `move_location` | `points` (a list of `{latitude, longitude}`), `speed`, `wait` (true or false) |
| `logs` | `source`, `since`, `tail` |
| `network_settings` | `allow_offline` (on/off) in a separate call from capture options `capture`, `add_host` and `remove_host` |

Call `keys`, `select` and `set_appearance` individually. Embed and VibeView for Platforms agent tools do not support those three tools or the System source of `logs`. Collaboration guests use the viewing or control role granted by their link.

To save offline permission for an app, use the session owner’s full-access credentials with a Developer or Admin role. A session-scoped token cannot save app settings.

Other tools cover session, app and run management:

| MCP tool | Args | Purpose |
|----------|------|---------|
| `upload_app` | `file` (required path), `name`, `keep` | Upload a build (zipped iOS/tvOS simulator `.app`, Android/Android TV `.apk`, Roku channel `.zip`, Samsung TV `.wgt`, LG TV `.ipk`). The MCP equivalent of `vibeview upload-app`, so getting the app onto a device needs no shell. Returns the `app_id` to pass to `dev_start`. `keep: true` turns Keep on for the build (works with a CI-only token). For an `.apk` that is both a phone and a TV app, `platform` (`android` or `androidtv`) picks which app it becomes. For an app that keeps its newest builds, also returns `keep_newest` and the `removed_builds` the upload removed. |
| `list_apps` | `platform` | List the org's apps (app id, name, platform, bundle id, `is_sample`). The MCP equivalent of `vibeview list-apps` — use it to find an app someone else uploaded. |
| `add_web_app` | `address` (required), `name` | Add a web app by its address; returns the `app_id` to pass to `dev_start` with platform `web`. The MCP equivalent of `vibeview add-web-app`. |
| `mark_deploy` | `app_id`, `label` (required without `address`), `commit`, `address` | Mark a new deploy of a web app: later runs are attached to it. With `address` it marks a preview (a pull request's copy), tested only by a run given the same `address`. The MCP equivalent of `vibeview deploy mark`. |
| `dev_start` | `platform` (required: `ios`/`android`/`tvos`/`androidtv`/`roku`/`tizen` (Samsung)/`webos` (LG)/`titanos` (Philips)/`vidaa` (Hisense)/`web`), `app`, `metro_port`, `model`, `companion`, `os_version`, `build_id`, `standalone`, `size` | Start a session held open by the MCP server. With platform `web` it is a browser session on a web app (`size`: `desktop` or `phone`), with no Metro and no `build_id`. The MCP equivalent of `vibeview dev --detach`; `model` picks an exact device model (e.g. `"iPhone Duo"`); `companion: "apple_watch"` starts an iPhone with its Apple Watch (paid plans; see "Apple Watch"); `os_version` an OS version (e.g. `"iOS 26.4"`, `"26.4"`, `"Android 16"` or `"API 36"`, from `list_device_models`); `build_id` runs that build instead of the newest debug one (from `list_builds`, or a cloud build's id). `standalone: true` runs any build as it is with no Metro — a release or preview build, or a non-React Native app (without `build_id`: the newest release build); Samsung, LG, Philips and Hisense TVs always run that way. An app for another platform is refused before a device is taken. Returns `page_url` — relay it to the developer immediately, same as step 4 of section 2 — the device it got (model, OS, category; posture and lit screen on a foldable), and the build it installed (id, version, upload time) with the app's other debug builds. It chooses the build the way `vibeview dev` does (a debug build of the project's own version over a newer one of another version) and says when it can't read the project's version. A red error screen right after start ("React Native version mismatch", or "undefined is not a function" in a native module) may mean the build was made from other native code: try one of the listed other builds with `build_id`. While every device is busy it waits in the queue, sending progress. |
| `list_device_models` | `device_type` | List the device models you can start (model, OS, platform, category, `foldable` marker, and how many are free/busy). The MCP equivalent of `vibeview list-devices --models`. |
| `list_builds` | `app` (required) | List an app's uploaded builds with their kind (`debug`/`release`/`unknown`) and retention (`expired_reason` is `keep_newest` for a build the app's keep-newest setting removed). The MCP equivalent of `vibeview list-builds`. |
| `keep_newest_builds` | `app` (required), `count`, `confirm_removing` | Show (no `count`; any token) or set how many of its newest builds an app keeps: `count` 1 to 500, or 0 to keep every build. Use it when the developer asks to limit an app's builds, or after an upload or build is refused for build storage; never set it on your own. A count that removes builds changes nothing and returns `confirmation_required` with how many builds and bytes: tell the developer, and only if they agree call again with `confirm_removing` set to that number of builds. If the number changed meanwhile, nothing is removed and the new numbers come back. Builds with Keep on, and builds in use, stay. Setting it needs a Developer or Admin and a full-access token. The MCP equivalent of `vibeview keep-newest`. |
| `dev_stop` | — | Stop the session `dev_start` started. The MCP equivalent of `vibeview dev-stop`. Says "no dev session was running" when there was none. Saves a clip started from this project first, as `stop_session` does. |
| `list_sessions` | `status`, `platform`, `source`, `app`, `mine`, `search`, `limit`, `offset` | List organization sessions, newest first. |
| `session_share` | `session_id` (required), `action`, `role`, `ttl` | Show status (default), enable, update, regenerate or disable. |
| `create_session_token` | `session_id` and `destination` (required), `ttl` | Save a token for an existing owned session to a new file in a private directory. The result gives the path and expiry. |
| `stop_session` | `session_id` (required) | Stop any session by id. The MCP equivalent of `vibeview stop <session-id>`. Says so when the session had already ended. Saves a clip started from this project first (within 25 s): its `clip` has `clip_id`, `path`, `status` and `end_missing`; with `downloading: true`, call `record_get` with that `clip_id`. |
| `record_start` | `session_id`, `name`, `path` (ends in .mp4) | Start a clip of the session. One at a time; a clip already started by you is reported, not an error. |
| `record_stop` | `session_id`, `clip_id`, `path`, `overwrite` | Stop the clip and save the MP4; answers within 25 s. On `status: saving`, or `downloading: true` (ready, still downloading here, no path yet), call it again: it picks up the same download. Never replaces an existing file unless `overwrite` is true. `end_missing: true`: part of the clip may be missing. |
| `record_get` | `session_id`, `clip_id` (default `current`), `path`, `overwrite` | Save a clip that is ready; answers within 25 s, and on `downloading: true` call it again with that `clip_id`. `stop_session` and `dev_stop` save a clip started from this project first. |
| `list_tests` | `app` (required), `search` | An app's saved tests and groups: the ids for `run_test` and `run_group`, and each test's last result per platform. |
| `create_test` | `app`, `name`, `steps` (required), `group`, `if_exists`, `launch_params`, `app_clip_url`, `performance_limits`, `step_performance_limits`, `accessibility_check` | Create a test from plain-language steps, one per line (a check is a step starting with "Verify"). Returns the test id for `run_test`. An identical existing test is reused and a different one with the same name refused, unless `if_exists` is `update`, `new` or `fail`. `performance_limits` and `step_performance_limits`: UI FPS and memory limits; `accessibility_check`: check each screen for accessibility problems (section 5). |
| `run_test` | `test` (required), `session_id`, `device_model`, `ai_use`, `start_from_current_screen`, `test_data`, `secret_env`, `launch_params`, `app_clip_url`, `accessibility_check`, `deploy`, `local`, `local_ports` | Run a saved test and get a run ID for `get_run`. With `session_id`, use the existing session and leave it open when the run ends. Without it, VibeView starts a new device and stops it when done. `device_model`, `test_data`, `secret_env`, `deploy`, `local` and `local_ports` require a new device. `launch_params` and `app_clip_url` work on either path and apply when the test opens the app. Use `secret_env` to name environment variables for secret test data. `ai_use` accepts `smart` (default) or `ai_only`. |
| `run_group` | `group` (required), `app`, `device_model`, `ai_use`, `test_data`, `secret_env`, `accessibility_check`, `deploy` | Run every test of a group, or of several groups, in one run. `test_data` and `secret_env` as for `run_test`. It always starts its own device and stops it afterwards (never a session you hold; to run on that, use `run_test` with `session_id`, one test at a time). With `app`, `group` is a group's id or name, or a list of up to 20. Returns a run id for `get_run`. |
| `cancel_run` | `run_id` (required) | Request cancellation. Use `get_run` or `get_explore` to check the outcome. |
| `list_runs` | `app` (required), `status`, `group`, `limit`, `before` | An app's test and Explore runs, newest first; `read_with` names the tool that reads each. |
| `get_run` | `run_id` (required) | A run's status, each step's UI FPS, memory and JS heap (a single test) and, when a test failed, which step and why, broken limits included. Also the accessibility problems found, when the run checked: the list for one test, a line per test for several, whose lists come from `get_run` with the test's `run_id`. |
| `explore` | `app` (required), `build`, `device_model`, `minutes`, `goal`, `model` | Start an Explore run: VibeView's AI uses the app on a device of its own for `minutes` (5, 10, 20, 30, 40 or 60) and reports what looks broken; `goal` says what to look at. `model`: `default` or `stronger`. Returns the run id and page at once. The MCP equivalent of `vibeview explore`. |
| `map_app` | `app` (required), `build`, `device_model`, `minutes`, `model` | Start a Map the app run: walks every screen to build the app's screen map (no goal; 30 minutes by default). The MCP equivalent of `vibeview explore --map`. |
| `get_explore` | `run_id` (required) | An Explore or Map the app run's status or why it stopped, each finding with its label (new, came back, known) and link, and for Map the app the screens it reached. |
| `get_plan` | — | Your plan, this month's usage and its limits (devices and cloud builds at once with how many are in use or running, session length, streaming and build minutes, storage). The MCP equivalent of the plan lines of `vibeview whoami` (`structuredContent` is its `--json` `plan` object). A read: it starts nothing and doesn't keep a session alive. Read it before starting several sessions or builds; see section 2.1. |
| `install_build` | `build_id` or `file`, `launch`, `permissions`, `session_id` | Set `permissions: "manual"` to skip automatic grants. Install a build into the running session without a new session: `build_id` (from `list_builds`, or a cloud build's id) or `file` (uploaded first as a new build of the session's app). Returns once installed and, unless `launch` is false, opened; call `ui_tree` next. One install at a time per session: it waits up to about 30 s for one already running, then says another install is still running (try again). The MCP equivalent of `vibeview install`. |
| `dev_reload` | — | Reload the app in the held session (or this project's `vibeview dev --detach` session). React Native: load the JavaScript again from Metro and answer once it runs. Roku: re-package, upload and restart the channel. The MCP equivalent of `vibeview dev-reload`. |

If the held session ends elsewhere (dashboard, idle timeout, failure), the
next tool call answers "session … has ended (…) — call dev_start"; the
server has already let it go, so `dev_start` starts a fresh one.
A tool result that ends with `Session … ends in N s for inactivity` means
the held session is about to time out: act on the device to keep it, or call
`dev_stop` if you are done. A session another VibeView dev connection took
over is reported as taken over; it keeps running there, so don't stop it.

**`dev_start` is stateful — it changes the default session for every later
call.** Once it succeeds, any tool called without an explicit `session_id`
targets that session instead of whatever `vibeview dev --detach` state exists
in the project directory. Only one such session can be held at a time
(`dev_start` fails if one is already running), and it stays live — billing
streaming minutes — until `dev_stop` or the MCP connection ends (the server
stops it when the client quits or closes the connection; if the server is
killed or the computer sleeps, the session ends within about 90 seconds
unless a browser tab is watching it). Always call `dev_stop` when you
finish verifying.
