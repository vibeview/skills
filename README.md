# VibeView: MCP server and skills for cloud devices your coding agent can use

[![npm](https://img.shields.io/npm/v/vibeview?label=vibeview%20CLI)](https://www.npmjs.com/package/vibeview)
[![GitHub MCP registry](https://img.shields.io/badge/GitHub-MCP%20registry-24292f?logo=github)](https://github.com/mcp/vibeview/vibeview)
[![vibeview/skills MCP server](https://glama.ai/mcp/servers/vibeview/skills/badges/score.svg)](https://glama.ai/mcp/servers/vibeview/skills)

An MCP server and agent skills that give Claude Code, Cursor, Codex and other coding agents **cloud iOS simulators, Android emulators, Apple TV and Android TV simulators, real Roku devices, real Samsung, LG, Philips and Hisense TVs, and cloud Chrome**. The agent installs a build, taps through the app by UI-tree refs, reads logs and network calls, takes screenshots and runs tests. Nothing runs on your machine: no Mac, no Xcode, no Android Studio, no TV on the desk.

[VibeView](https://vibeview.io) streams these devices to people and to agents, and you can watch every agent session live. Docs: [AI agent control](https://vibeview.io/docs/agent-control/).

<p align="center">
  <img src="assets/agent-session.png" alt="Claude Code using the VibeView MCP server: it starts an iPhone session, reads the UI tree, taps a card by its ref, takes a screenshot and stops the session" width="800">
</p>

## Use it when you want to

- **Let Claude Code, Cursor or Codex test an iOS app on a simulator without a Mac.** The agent builds the app in the cloud (`vibeview build --cloud`) and runs it on a cloud iPhone or iPad simulator.
- **Give an AI agent a real Android emulator in the cloud**, from Linux, Windows or a CI runner.
- **Use an MCP server for iOS simulators and Android emulators** that needs nothing installed but the `vibeview` CLI.
- **Check a React Native or Expo change on a device from your editor.** `vibeview dev` connects the cloud device to your local Metro, so every edit hot-reloads.
- **Have an AI agent test a Roku channel on a real Roku**: sideload the channel, press remote buttons, read the screen as a UI tree.
- **Test a Samsung Tizen or LG webOS app without owning the TV**: upload a `.wgt` or `.ipk`, or build it in the cloud, and drive a real TV.
- **Run Apple TV, Android TV, iOS and Android UI tests in GitHub Actions** on a plain `ubuntu-latest` runner: no macOS runner, no emulator in CI.
- **Give each agent its own device**, so several agents work in parallel without sharing a simulator.

## What your agent can do

- **Check its own change in your React Native app.** It starts `vibeview dev` against your local Metro, so every edit hot-reloads on the cloud device, then it looks at the screen and the logs to see whether the change works.
- **Check a web app, including the one running on your computer.** It opens your site in a cloud Chrome, at desktop or phone size, even at a `localhost` address: no deploy between a code change and the check.
- **Build the app in the cloud and run that build.** React Native, Expo, Flutter, Capacitor, Kotlin Multiplatform or native iOS and Android: with a shell, it runs `vibeview build --cloud` (no Mac needed for iOS), then starts a device on the finished build. It can pick the OS version, and install a new or earlier build into a session that is already running.
- **Drive the app like a person.** It reads the screen as a UI tree with short refs (`@e7`), taps, types and swipes by ref or by visible text, sends several actions in one call, waits for an element instead of sleeping, presses TV remote buttons, opens deep links, cuts the network, and takes screenshots.
- **Write and run tests.** It writes a test from plain-language steps, or from a sentence that VibeView turns into steps and checks, then runs one test or whole groups and reads which step failed and why. Runs replay the recorded steps and use AI only where the screen changed; each run can take its own test data and secrets. On iOS, Android and Apple TV, runs also record the app's CPU, memory and FPS.
- **Let VibeView look for itself.** `explore` (with an optional goal) has VibeView's AI use the app on its own device and report what it found; `map_app` walks every screen it can reach and builds the app's screen map.
- **Run the same tests in CI and on pull requests.** `vibeview run-checks` runs an app's tests or chosen groups from any CI, and the VibeView GitHub App verifies a pull request on its own or when someone comments `@vibeview verify`.
- **Hand off to you** when a step needs a person, such as a login or a payment, with a link to the live session.

<p align="center">
  <img src="assets/device-iphone-duo.png" alt="An iPhone Duo session in the VibeView dashboard, half folded, with the UI tree panel listing elements by ref (@e0, @e1, …)" width="800">
</p>

<p align="center">
  <img src="assets/device-appletv.png" alt="An Apple TV session in the VibeView dashboard" width="49%">
  <img src="assets/device-roku.png" alt="A Roku session in the VibeView dashboard" width="49%">
</p>

## Supported devices

| Device | What runs | Plans |
| --- | --- | --- |
| iPhone and iPad | iOS simulators, including foldable iPhone Duo | Every plan |
| Android phones and tablets | Android emulators, including foldables | Every plan |
| Apple TV | tvOS simulators | Every plan |
| Android TV and Fire TV apps | Android TV emulators | Every plan |
| Roku | Physical Roku devices | Every plan |
| Samsung and LG TVs | Physical TVs (Tizen, webOS) | Team and higher |
| Philips and Hisense TVs | Physical TVs (Titan OS, VIDAA) | Team and higher |
| Web apps | Cloud Chrome at desktop or phone size, including your `localhost` | Every plan |

Models and OS versions depend on what is online; `vibeview list-devices --models` shows them.

## How it differs from local device MCP servers

Local MCP servers such as [mobile-mcp](https://github.com/mobile-next/mobile-mcp) and [Appium MCP](https://github.com/appium/appium-mcp) drive simulators, emulators and phones on your own machine. They are free and fast, and they need that machine: a Mac with Xcode for iOS, the Android SDK for Android, a device on your desk or network for TV.

| | Local device MCP servers | VibeView |
| --- | --- | --- |
| Where the device runs | Your machine | The cloud |
| iOS without a Mac | No | Yes, including cloud builds |
| Works from Linux, Windows, a container or CI | Android only | Yes |
| Real Rokus and smart TVs | Only ones you own | Yes |
| Several agents at once | As many as your machine runs | One device each, up to your plan |
| Watch the agent, hand off to a person | On your own screen | In the browser, with a link you can share |

## Run it in CI

The same tests the agent writes run from any CI with `vibeview run-checks`. In GitHub Actions:

```yaml
- run: npm install --global vibeview
- run: vibeview run-checks --app "$VIBEVIEW_APP_ID"
  env:
    VIBEVIEW_API_TOKEN: ${{ secrets.VIBEVIEW_API_TOKEN }}
    VIBEVIEW_APP_ID: ${{ vars.VIBEVIEW_APP_ID }}
```

It exits 1 when a test fails. The [VibeView GitHub App](https://vibeview.io/docs/github-checks/) can also verify a pull request on its own or when someone comments `@vibeview verify`. Full setup: [CI testing](https://vibeview.io/docs/ci-testing/).

## Install

You need the `vibeview` CLI, logged in:

```bash
npm install -g vibeview
vibeview login
```

Then pick whichever fits your agent.

**Any agent that reads skills** (Claude Code, Cursor, Codex, and others via the `skills` CLI):

```bash
npx skills add vibeview/skills
```

**Claude Code, as a plugin** (installs the skill and registers the MCP server in one step):

```text
/plugin marketplace add vibeview/skills
/plugin install vibeview@vibeview
```

**Claude Code, from the CLI you already installed** (copies the skill into `~/.claude/skills/` and offers to register the MCP server):

```bash
vibeview agent-setup
```

**Any MCP client**: run `vibeview mcp` over stdio.

```json
{
  "mcpServers": {
    "vibeview": { "command": "vibeview", "args": ["mcp"] }
  }
}
```

With Claude Code specifically: `claude mcp add vibeview -- vibeview mcp`.

**Hosted server, nothing to install.** Agents in the cloud, or anywhere you don't want to install the CLI, can use `https://mcp.vibeview.io/mcp`. Add the address and sign in:

```bash
claude mcp add --transport http vibeview https://mcp.vibeview.io/mcp
codex mcp add vibeview --url https://mcp.vibeview.io/mcp
```

It installs builds that are already in VibeView. Uploading from your computer, live reload and profiling need the CLI. Docs: [Hosted MCP server](https://vibeview.io/docs/agent-control/hosted-mcp/).

**Cursor, as a plugin.** The plugin in `.cursor-plugin/` brings the skill and the hosted server. After you install it, sign in to VibeView when Cursor asks. To use the skill's `vibeview` commands too, install the CLI as above.

## What's here

| Path | What it is |
| --- | --- |
| `skills/vibeview-agent/SKILL.md` | The agent workflow: build requirements, the dev loop, verifying with `ui-tree`, screenshots and logs, TV d-pad navigation, the human hand-off rule, cleanup, and the full command reference for both the CLI and MCP. |
| `.claude-plugin/` | Claude Code plugin manifest: the skill plus the `vibeview mcp` server. |
| `.cursor-plugin/` | Cursor plugin manifest: the skill plus the hosted server at `https://mcp.vibeview.io/mcp`. |
| `.mcp.json` | The same MCP server in the standard root-level form that plugin and MCP directories scan for. |

## Where this comes from

The canonical copy of the skill ships inside the `vibeview` npm package (`vibeview agent-setup` copies it from there). This repository mirrors it so agents and registries can discover it on GitHub. Versions track the CLI.

Issues and questions: support@vibeview.io.
