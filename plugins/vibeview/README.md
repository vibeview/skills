# VibeView for Claude

Start a cloud phone, TV or browser with your app on it, and let Claude use it, test it and check the result. VibeView has iPhones, iPads, Android phones and tablets, Apple TV, Android TV, Fire TV, Roku, Samsung, LG, Philips and Hisense TVs, and Chrome and Firefox. Samsung, LG, Philips and Hisense TVs need the Team plan or higher.

## Set up

1. Create an account at [vibeview.io](https://vibeview.io) and add your app: upload a build of it. A web app needs only its address.
2. Install this plugin and sign in to VibeView when Claude asks. There is nothing else to install.
3. Ask: "Start my app on an iPhone with VibeView and check that the login screen opens."

Claude acts as you, in one VibeView organization, and uses your plan. It can't change billing, members, API tokens or signing keys, or submit to app stores. Disconnect it at any time in **Settings > Connected agents**.

## What it can do

- Start a device, read the screen, tap, type, swipe and press TV remote buttons
- Upload a build it made, or send the source and start a cloud build, to check its own change. Cloud builds count toward your plan and can use your app's build secrets
- Show code changes of a React Native or Expo app without a build, when Claude works in a cloud sandbox with your code
- Take screenshots, record clips, and read logs and network requests
- Find and run your saved tests, and say which step failed and why
- Explore an app to find what is broken

## Working on code on your own computer?

Live reload from your computer and a site on `localhost` need the VibeView CLI and its local server. See [vibeview/skills](https://github.com/vibeview/skills).

Docs: https://vibeview.io/docs/agent-control/hosted-mcp/ · Privacy: https://vibeview.io/privacy-policy/ · Support: support@vibeview.io
