# Sidekito: a React Native debugger for macOS

Sidekito is a menu bar app for debugging React Native apps on iOS simulators, Android emulators and real devices. It connects to Metro in your development build. The built-in React Native DevTools can't mock or throttle network requests; Sidekito can. Looking for a Flipper or React Native Debugger alternative? Sidekito has network, Redux, element inspection and database tools in one app.

**Your React Native sidekick.**

<!-- Demo GIF goes here: about 15 seconds of mocking a request in the Network tool. -->

**[⬇ Download the latest .dmg](../../releases/latest)** for Apple Silicon Macs. The build is not notarized yet, so read the [first launch note](#nb-start) before opening it.

<p align="center"><img src="docs/readme/hero.svg" alt="Sidekito, a React Native debugger for macOS: network inspector with mocking, Redux and React Query, inspect elements" width="100%"></p>

- **Network inspector:** your app's JavaScript requests, including GraphQL and, on React Native 0.83 or later, WebSocket, with mocks and throttling
- **Redux and React Query:** every Redux action with a diff of what changed, and your React Query cache as it changes
- **Inspect elements:** click any element on the device screen, see its props and styles, and edit them live
- **Image audit:** the images each screen loads and which are larger than they need to be
- **Simulator camera:** use a photo or video as the iOS simulator camera
- **Share a device screen:** a link that lets someone watch or control your simulator or emulator from a browser
- **AI agents over MCP:** Claude Code, Cursor and other agents can find elements by testID, tap them and check the screen on simulators and emulators

<p align="center"><a href="../../releases/latest"><img src="docs/readme/st-release.svg" alt="Latest Sidekito release" height="40"></a> <img src="docs/readme/st-macos.svg" alt="Requires macOS 11+" height="40"> <img src="docs/readme/st-tauri.svg" alt="Built with Tauri v2" height="40"> <img src="docs/readme/st-agents.svg" alt="Works with AI agents over MCP" height="40"></p>

<p align="center"><a href="#nb-start"><b>⬇ Install</b></a> &nbsp;·&nbsp; <a href="#nb-day"><b>🗓 A day with it</b></a> &nbsp;·&nbsp; <a href="#nb-tools"><b>✎ Tools I reach for</b></a> &nbsp;·&nbsp; <a href="#nb-all"><b>🧰 The whole toolbox</b></a></p>


<p align="center"><sub>This repository is the <b>download and support home</b> for Sidekito. It does not contain the application's source code.</sub></p>

<p align="center"><img src="docs/features/images/app-overview.webp" alt="Sidekito React Native debugging tools next to a running simulator" width="820"></p>

## Why use Sidekito for React Native debugging

<p align="center"><img src="docs/readme/s1.svg" alt="Why use Sidekito: a menu bar debugger for React Native developers" width="100%"></p>

<table>
<tr>
<td width="33%" valign="top"><img src="docs/readme/r1.svg" alt="Always at hand: one shortcut opens Sidekito, another puts it away. It lives in the macOS menu bar."></td>
<td width="33%" valign="top"><img src="docs/readme/r2.svg" alt="Stays on your Mac: a native app, not a browser tab. Your tokens and credentials never leave it."></td>
<td width="33%" valign="top"><img src="docs/readme/r3.svg" alt="Plays well with others: Jira, GitHub and AI agents that can drive the same device."></td>
</tr>
</table>

<a id="nb-day"></a>

## A day of React Native development, hour by hour

<p align="center"><img src="docs/readme/s2.svg" alt="A day of React Native development with Sidekito, hour by hour" width="100%"></p>

<p align="center"><img src="docs/readme/timeline.svg" alt="A day with Sidekito: 9:00 pick up a task (worktrees, IDE, Jira). 11:00 see it run (device, state, storage). 14:00 find the culprit (network, Redux, profiler). 16:30 show, don’t tell (record, compare, share). 18:00 hand it off (stability, builds, flows)." width="100%"></p>

<a id="nb-tools"></a>

## React Native network inspector, Redux, profiler and more

<p align="center"><img src="docs/readme/s3.svg" alt="The most used React Native debugging tools in Sidekito" width="100%"></p>

<table>
<tr><td width="25%" valign="top"><a href="docs/tools/network.md"><img src="docs/readme/t-network.svg" alt="Network inspector: see, throttle and mock React Native requests"></a></td><td width="25%" valign="top"><a href="docs/tools/redux.md"><img src="docs/readme/t-redux.svg" alt="Redux debugger: every action with a diff of the change"></a></td><td width="25%" valign="top"><a href="docs/tools/react-profiling.md"><img src="docs/readme/t-profiler.svg" alt="React profiler: what re-rendered in your React Native app, and why"></a></td><td width="25%" valign="top"><a href="docs/tools/worktree-list.md"><img src="docs/readme/t-worktrees.svg" alt="Git worktrees: open every branch in your IDE with one click"></a></td></tr>
<tr><td width="25%" valign="top"><a href="docs/tools/screenshot.md"><img src="docs/readme/t-screenshot.svg" alt="Simulator and emulator screenshot in one click"></a></td><td width="25%" valign="top"><a href="docs/tools/stability.md"><img src="docs/readme/t-stability.svg" alt="Stability: follow Crashlytics crashes and handled errors"></a></td><td width="25%" valign="top"><a href="docs/tools/screen-sharing.md"><img src="docs/readme/t-share.svg" alt="Screen sharing: send a link to your simulator or emulator"></a></td><td width="25%" valign="top"><a href="docs/tools/ui-tree.md"><img src="docs/readme/t-uitree.svg" alt="UI tree: every React Native view and its test ID"></a></td></tr>
<tr><td width="25%" valign="top"><a href="docs/tools/mac-storage.md"><img src="docs/readme/t-storage.svg" alt="Mac storage: find what fills your disk"></a></td><td width="25%" valign="top"><a href="docs/tools/camera.md"><img src="docs/readme/t-camera.svg" alt="Simulator camera: use a photo or video as the camera feed"></a></td><td width="25%" valign="top"><a href="docs/tools/design-overlay.md"><img src="docs/readme/t-overlay.svg" alt="Design overlay: lay a design over the real app screen"></a></td><td width="25%" valign="top"><a href="docs/features/agent.md#connect-an-agent"><img src="docs/readme/t-agents.svg" alt="AI agents over MCP: let an agent drive the iOS simulator or Android emulator"></a></td></tr>
</table>

## AI agent testing, screen sharing and simulator camera

<p align="center"><img src="docs/readme/s4.svg" alt="Sidekito in action: AI agents, screen sharing and simulator camera" width="100%"></p>

<table>
<tr>
<td colspan="2" width="66%" valign="top"><a href="docs/features/agent.md#connect-an-agent"><img src="docs/features/images/ai-agent.webp" alt="An AI agent's steps beside the iOS simulator it is driving over MCP"></a><br><img src="docs/readme/m-agent.svg" alt="An AI agent builds a React Native screen from a design, then tests loading, error and retry on mocked APIs"></td>
<td width="33%" valign="top"><a href="docs/tools/screen-sharing.md"><img src="docs/features/images/screen-sharing.webp" alt="Sharing an iOS simulator screen to a web browser"></a><br><img src="docs/readme/m-share.svg" alt="Share a simulator or emulator screen: send a link and approve who steers"></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="docs/tools/camera.md"><img src="docs/features/images/camera-injection.webp" alt="A picture used as the camera feed in the iOS Simulator"></a><br><img src="docs/readme/m-camera.svg" alt="Camera in the iOS simulator: a photo or video as the feed"></td>
<td width="33%" valign="top"><a href="docs/tools/mac-storage.md"><img src="docs/features/images/mac-storage-cleanup.webp" alt="Mac storage scan showing what fills the disk"></a><br><img src="docs/readme/m-storage.svg" alt="Free up Mac disk space: one scan found 197 GB to clear"></td>
<td width="33%" valign="top"><a href="docs/tools/design-overlay.md"><img src="docs/features/images/design-overlay-demo.webp" alt="A design laid over a React Native app screen"></a><br><img src="docs/readme/m-overlay.svg" alt="Design overlay: a design over the real app screen"></td>
</tr>
</table>

<a id="nb-all"></a>

## All React Native debugging tools

<p align="center"><img src="docs/readme/s5.svg" alt="All Sidekito tools for React Native, iOS simulators and Android emulators" width="100%"></p>

Click the Sidekito icon in the menu bar → **Open Sidekito**, then press <kbd>⌘</kbd><kbd>K</kbd> to search any tool by name. Here is everything, filed by area. Every name links to that tool's page.

<details>
<summary><b>Show the tools as cards</b></summary>
<br>

<table>
<tr><td width="50%" valign="top"><img src="docs/readme/idx-head-01.svg" alt="Git worktree tools" width="100%" align="top"><br><a href="docs/tools/worktree-list.md"><img src="docs/readme/c-worktree-list.svg" alt="Git worktree list: every branch of your projects" width="100%" align="top"></a><br><a href="docs/tools/worktree-list.md#3-act-on-a-worktree"><img src="docs/readme/c-quick-actions.svg" alt="Quick actions on a git worktree" width="100%" align="top"></a><br><a href="docs/tools/worktree-list.md#4-create-a-worktree"><img src="docs/readme/c-create-worktree.svg" alt="Create a git worktree" width="100%" align="top"></a><br><a href="docs/tools/worktree-list.md#5-launch-settings"><img src="docs/readme/c-launch-settings.svg" alt="Launch settings for a worktree" width="100%" align="top"></a><br><img src="docs/readme/idx-foot-01.svg" alt="" width="100%" align="top"></td><td width="50%" valign="top"><img src="docs/readme/idx-head-02.svg" alt="Developer notes, tasks and quick links" width="100%" align="top"><br><a href="docs/features/notes-tasks-links.md#notes"><img src="docs/readme/c-notes.svg" alt="Developer notes" width="100%" align="top"></a><br><a href="docs/features/notes-tasks-links.md#tasks"><img src="docs/readme/c-tasks.svg" alt="Developer tasks" width="100%" align="top"></a><br><a href="docs/features/notes-tasks-links.md#quick-links"><img src="docs/readme/c-quick-links.svg" alt="Quick links" width="100%" align="top"></a><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/idx-foot-02.svg" alt="" width="100%" align="top"></td></tr>
<tr><td width="50%" valign="top"><img src="docs/readme/idx-head-03.svg" alt="iOS simulators, Android emulators and real devices" width="100%" align="top"><br><a href="docs/tools/device-list.md"><img src="docs/readme/c-device-list.svg" alt="Device list: iOS simulators, Android emulators and phones" width="100%" align="top"></a><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/idx-foot-03.svg" alt="" width="100%" align="top"></td><td width="50%" valign="top"><img src="docs/readme/idx-head-04.svg" alt="AI agent tools over MCP" width="100%" align="top"><br><a href="docs/features/agent.md#connect-an-agent"><img src="docs/readme/c-agent-connect.svg" alt="Connect an AI agent over MCP" width="100%" align="top"></a><br><a href="docs/features/agent.md#ask-it-to-do-something"><img src="docs/readme/c-agent-test.svg" alt="Test your React Native app with an AI agent" width="100%" align="top"></a><br><a href="docs/features/agent.md#sessions"><img src="docs/readme/c-agent-sessions.svg" alt="Watch every step an AI agent takes" width="100%" align="top"></a><br><a href="docs/features/agent.md#demo-videos"><img src="docs/readme/c-agent-demo.svg" alt="Demo videos recorded by an AI agent" width="100%" align="top"></a><br><a href="docs/features/agent.md#control-and-safety"><img src="docs/readme/c-agent-safety.svg" alt="Stay in control of what an AI agent may do" width="100%" align="top"></a><br><a href="docs/features/agent.md#what-the-mcp-can-do"><img src="docs/readme/c-agent-tools.svg" alt="All 89 MCP tools" width="100%" align="top"></a><br><img src="docs/readme/idx-foot-04.svg" alt="" width="100%" align="top"></td></tr>
<tr><td width="50%" valign="top"><img src="docs/readme/idx-head-05.svg" alt="Screenshot, screen recording and screen sharing tools" width="100%" align="top"><br><a href="docs/tools/screenshot.md"><img src="docs/readme/c-screenshot.svg" alt="Simulator and emulator screenshots" width="100%" align="top"></a><br><a href="docs/tools/screen-recording.md"><img src="docs/readme/c-screen-recording.svg" alt="Simulator and emulator screen recording" width="100%" align="top"></a><br><a href="docs/tools/screen-sharing.md"><img src="docs/readme/c-screen-sharing.svg" alt="Simulator and emulator screen sharing" width="100%" align="top"></a><br><img src="docs/readme/idx-foot-05.svg" alt="" width="100%" align="top"></td><td width="50%" valign="top"><img src="docs/readme/idx-head-06.svg" alt="App release tools" width="100%" align="top"><br><a href="docs/tools/store-pulse.md"><img src="docs/readme/c-store-pulse.svg" alt="Store Pulse: App Store and Google Play ratings and reviews" width="100%" align="top"></a><br><a href="docs/tools/stability.md"><img src="docs/readme/c-stability.svg" alt="Stability: Crashlytics crashes and handled errors" width="100%" align="top"></a><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/idx-foot-06.svg" alt="" width="100%" align="top"></td></tr>
<tr><td width="50%" valign="top"><img src="docs/readme/idx-head-07.svg" alt="React Native app state and data tools" width="100%" align="top"><br><a href="docs/tools/navigation.md"><img src="docs/readme/c-navigation.svg" alt="React Navigation inspector" width="100%" align="top"></a><br><a href="docs/tools/app-state.md"><img src="docs/readme/c-app-state.svg" alt="App state viewer for Zustand, Jotai, MobX and React Context" width="100%" align="top"></a><br><a href="docs/tools/redux.md"><img src="docs/readme/c-redux.svg" alt="Redux action and state debugger" width="100%" align="top"></a><br><a href="docs/tools/react-query.md"><img src="docs/readme/c-react-query.svg" alt="React Query cache inspector" width="100%" align="top"></a><br><a href="docs/features/devtools-app.md#storage"><img src="docs/readme/c-storage.svg" alt="AsyncStorage and MMKV viewer" width="100%" align="top"></a><br><a href="docs/tools/file-browser.md"><img src="docs/readme/c-file-browser.svg" alt="File browser for your app" width="100%" align="top"></a><br><a href="docs/tools/database-browser.md"><img src="docs/readme/c-database-browser.svg" alt="SQLite database browser" width="100%" align="top"></a><br><a href="docs/tools/remote-config.md"><img src="docs/readme/c-remote-config.svg" alt="Firebase Remote Config overrides" width="100%" align="top"></a><br><a href="docs/tools/analytics.md"><img src="docs/readme/c-analytics.svg" alt="Analytics event log" width="100%" align="top"></a><br><a href="docs/tools/state-snapshots.md"><img src="docs/readme/c-state-snapshots.svg" alt="App state snapshots" width="100%" align="top"></a><br><a href="docs/tools/images.md"><img src="docs/readme/c-images.svg" alt="Images in your React Native app" width="100%" align="top"></a><br><img src="docs/readme/idx-foot-07.svg" alt="" width="100%" align="top"></td><td width="50%" valign="top"><img src="docs/readme/idx-head-08.svg" alt="React Native debugging and performance tools" width="100%" align="top"><br><a href="docs/tools/network.md"><img src="docs/readme/c-network.svg" alt="React Native network inspector with request mocking" width="100%" align="top"></a><br><a href="docs/tools/webview.md"><img src="docs/readme/c-webview.svg" alt="WebView debugger" width="100%" align="top"></a><br><a href="docs/tools/ui-tree.md"><img src="docs/readme/c-ui-tree.svg" alt="React Native UI tree with test IDs" width="100%" align="top"></a><br><a href="docs/tools/logs.md"><img src="docs/readme/c-logs.svg" alt="Native logs and JavaScript console" width="100%" align="top"></a><br><a href="docs/tools/timers.md"><img src="docs/readme/c-timers.svg" alt="Timer and listener leak finder" width="100%" align="top"></a><br><a href="docs/tools/react-profiling.md"><img src="docs/readme/c-react-profiling.svg" alt="React render profiler" width="100%" align="top"></a><br><a href="docs/tools/performance.md"><img src="docs/readme/c-performance.svg" alt="JavaScript performance and memory" width="100%" align="top"></a><br><a href="docs/tools/image-audit.md"><img src="docs/readme/c-image-audit.svg" alt="Image audit: find oversized images" width="100%" align="top"></a><br><a href="docs/tools/inspect.md"><img src="docs/readme/c-inspect.svg" alt="Inspect React Native elements, props and styles" width="100%" align="top"></a><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/idx-foot-08.svg" alt="" width="100%" align="top"></td></tr>
<tr><td width="50%" valign="top"><img src="docs/readme/idx-head-09.svg" alt="Simulator and emulator device tools" width="100%" align="top"><br><a href="docs/tools/device-settings.md"><img src="docs/readme/c-device-settings.svg" alt="Simulator and emulator device settings" width="100%" align="top"></a><br><a href="docs/tools/location.md"><img src="docs/readme/c-location.svg" alt="Fake GPS location" width="100%" align="top"></a><br><a href="docs/tools/permissions.md"><img src="docs/readme/c-permissions.svg" alt="Grant and revoke app permissions" width="100%" align="top"></a><br><a href="docs/tools/app-data.md"><img src="docs/readme/c-app-data.svg" alt="Reset app data" width="100%" align="top"></a><br><a href="docs/tools/cookies.md"><img src="docs/readme/c-cookies.svg" alt="App cookies" width="100%" align="top"></a><br><a href="docs/tools/device-deep-links.md"><img src="docs/readme/c-device-deep-links.svg" alt="Test deep links" width="100%" align="top"></a><br><a href="docs/tools/push.md"><img src="docs/readme/c-push.svg" alt="Test push notifications" width="100%" align="top"></a><br><a href="docs/tools/design-overlay.md"><img src="docs/readme/c-design-overlay.svg" alt="Design overlay on the device screen" width="100%" align="top"></a><br><a href="docs/tools/builds.md"><img src="docs/readme/c-builds.svg" alt="Install app builds without rebuilding" width="100%" align="top"></a><br><a href="docs/tools/camera.md"><img src="docs/readme/c-camera.svg" alt="Simulator camera from a photo or video" width="100%" align="top"></a><br><a href="docs/tools/data-snapshots.md"><img src="docs/readme/c-data-snapshots.svg" alt="App data snapshots" width="100%" align="top"></a><br><a href="docs/tools/device-recording.md"><img src="docs/readme/c-device-recording.svg" alt="Recordings and screenshots library" width="100%" align="top"></a><br><img src="docs/readme/idx-foot-09.svg" alt="" width="100%" align="top"></td><td width="50%" valign="top"><img src="docs/readme/idx-head-10.svg" alt="Mac tools and small developer utilities" width="100%" align="top"><br><a href="docs/tools/mac-storage.md"><img src="docs/readme/c-mac-storage.svg" alt="Mac storage cleanup" width="100%" align="top"></a><br><a href="docs/tools/mac-permissions.md"><img src="docs/readme/c-mac-permissions.svg" alt="macOS permissions" width="100%" align="top"></a><br><a href="docs/tools/json-viewer.md"><img src="docs/readme/c-json-viewer.svg" alt="JSON viewer" width="100%" align="top"></a><br><a href="docs/tools/json-compare.md"><img src="docs/readme/c-json-compare.svg" alt="JSON compare" width="100%" align="top"></a><br><a href="docs/tools/base64.md"><img src="docs/readme/c-base64.svg" alt="Base64 encoder and decoder" width="100%" align="top"></a><br><a href="docs/tools/jwt.md"><img src="docs/readme/c-jwt.svg" alt="JWT decoder" width="100%" align="top"></a><br><a href="docs/tools/opacity-to-hex.md"><img src="docs/readme/c-opacity-to-hex.svg" alt="Opacity to hex converter" width="100%" align="top"></a><br><a href="docs/tools/color-converter.md"><img src="docs/readme/c-color-converter.svg" alt="Hex and RGB color converter" width="100%" align="top"></a><br><a href="docs/tools/lorem-ipsum.md"><img src="docs/readme/c-lorem-ipsum.svg" alt="Lorem ipsum generator" width="100%" align="top"></a><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/c-blank.svg" alt="" width="100%" align="top"><br><img src="docs/readme/idx-foot-10.svg" alt="" width="100%" align="top"></td></tr>
</table>

</details>

### All tools as a list

**Git worktrees**

- [Worktree list](docs/tools/worktree-list.md): every worktree in one window, grouped by project
- [Quick actions](docs/tools/worktree-list.md#3-act-on-a-worktree): open, run and clean up from the row
- [Create worktree](docs/tools/worktree-list.md#4-create-a-worktree): start a new branch in its own folder
- [Launch settings](docs/tools/worktree-list.md#5-launch-settings): choose how a project starts

**Notes and quick links**

- [Notes](docs/features/notes-tasks-links.md#notes): keep notes in the app
- [Tasks](docs/features/notes-tasks-links.md#tasks): keep a to-do list
- [Quick links](docs/features/notes-tasks-links.md#quick-links): links you open often

**Devices**

- [Device list](docs/tools/device-list.md): iOS simulators, Android emulators and phones in one list

**AI agents (MCP)**

- [Connect an agent](docs/features/agent.md#connect-an-agent): add Sidekito to Claude Code, Cursor and others over MCP
- [Test your app](docs/features/agent.md#ask-it-to-do-something): ask an agent to check your React Native app
- [Sessions](docs/features/agent.md#sessions): replay every call the agent made
- [Demo videos](docs/features/agent.md#demo-videos): have the agent record a feature
- [Control and safety](docs/features/agent.md#control-and-safety): read-only mode and pause
- [All 89 MCP tools](docs/features/agent.md#what-the-mcp-can-do): what the agent can do

**Capture and share**

- [Screenshot](docs/tools/screenshot.md): one click, ready to paste
- [Screen recording](docs/tools/screen-recording.md): record the device screen
- [Screen sharing](docs/tools/screen-sharing.md): watch or control a device from a browser

**Release**

- [Store Pulse](docs/tools/store-pulse.md): App Store and Google Play ratings and reviews
- [Stability](docs/tools/stability.md): Crashlytics crashes and handled errors

**Your React Native app**

- [Navigation](docs/tools/navigation.md): see and open React Navigation screens
- [App state](docs/tools/app-state.md): Zustand, Jotai, MobX and React Context
- [Redux](docs/tools/redux.md): every action and what it changed
- [React Query](docs/tools/react-query.md): the TanStack Query cache as it changes
- [Storage](docs/features/devtools-app.md#storage): AsyncStorage and MMKV
- [File browser](docs/tools/file-browser.md): your app's files on the simulator
- [Database browser](docs/tools/database-browser.md): your app's SQLite data
- [Remote Config](docs/tools/remote-config.md): override Firebase Remote Config values
- [Analytics](docs/tools/analytics.md): events sent to analytics SDKs
- [State snapshots](docs/tools/state-snapshots.md): what changed between two moments
- [Images](docs/tools/images.md): shrink heavy images and add missing sizes

**Debugging and performance**

- [Network](docs/tools/network.md): inspect, mock and throttle requests
- [WebView](docs/tools/webview.md): debug a WebView inside the app
- [UI tree](docs/tools/ui-tree.md): views by test ID, label and text
- [Logs](docs/tools/logs.md): native logs and the JavaScript console
- [Timers](docs/tools/timers.md): leaks and runaway timers
- [React profiling](docs/tools/react-profiling.md): what rendered, how often and why
- [Performance](docs/tools/performance.md): JavaScript time and memory
- [Image audit](docs/tools/image-audit.md): images that waste memory and data
- [Inspect](docs/tools/inspect.md): element props and styles, editable live

**On the device**

- [Device settings](docs/tools/device-settings.md): set up a device for a test
- [Location](docs/tools/location.md): fake the GPS location
- [Permissions](docs/tools/permissions.md): grant and revoke
- [App data](docs/tools/app-data.md): start from a clean slate
- [Cookies](docs/tools/cookies.md): view and change them
- [Deep links](docs/tools/device-deep-links.md): open your app's links
- [Push](docs/tools/push.md): send a test push notification
- [Design overlay](docs/tools/design-overlay.md): compare a design with the real screen
- [Builds](docs/tools/builds.md): install a build on another device
- [Camera](docs/tools/camera.md): photo or video as the simulator camera
- [Data snapshots](docs/tools/data-snapshots.md): save an app's data and restore it
- [Recordings](docs/tools/device-recording.md): everything you captured, in one place

**Mac and small tools**

- [Mac storage](docs/tools/mac-storage.md): find and clear what fills your disk
- [Mac permissions](docs/tools/mac-permissions.md): the macOS permissions Sidekito needs
- [JSON viewer](docs/tools/json-viewer.md): format, search and keep JSON
- [JSON compare](docs/tools/json-compare.md): differences between two documents
- [Base64](docs/tools/base64.md): encode and decode
- [JWT](docs/tools/jwt.md): decode, verify and sign tokens
- [Opacity to hex](docs/tools/opacity-to-hex.md): alpha values from 0 to 1
- [Color converter](docs/tools/color-converter.md): hex and RGB
- [Lorem ipsum](docs/tools/lorem-ipsum.md): placeholder text

<a id="nb-start"></a>

## Install Sidekito on your Mac

<p align="center"><img src="docs/readme/s6.svg" alt="Getting started: install Sidekito" width="100%"></p>

The download is for Apple Silicon Macs for now.

<p align="center"><img src="docs/readme/install.svg" alt="Install Sidekito on an Apple Silicon Mac: get the .dmg from Releases, drag Sidekito into Applications, then click its menu bar icon and Open Sidekito. Needs macOS 11+ and Git." width="100%"></p>

<p align="center"><a href="../../releases/latest"><b>⬇ Download the latest .dmg</b></a></p>

<details>
<summary><b>First launch: macOS says it "could not verify Sidekito is free of malware"? Click here.</b></summary>

This build isn't notarized by Apple yet, so macOS will refuse to open it and say it "could not verify Sidekito is free of malware" — and **the usual fixes (double-click, right-click → Open, or Settings → Privacy & Security → Open Anyway) will not work for this particular warning.** That only works for a different, less strict category of unsigned app.

To open it anyway, once Sidekito is in your Applications folder, run this once in Terminal:

```bash
xattr -cr /Applications/Sidekito.app
```

(The app is always named `Sidekito.app` there, with no version number, even though the `.dmg` you downloaded has one.)

**Haven't dragged it to Applications yet?** Clear it on the `.dmg` itself first, before opening it:

```bash
xattr -d com.apple.quarantine <path to the downloaded .dmg>
```

If you'd rather not type a path, type `xattr -d com.apple.quarantine ` (or `xattr -cr `) with a trailing space, then drag the `.dmg` or the app's icon from Finder into the Terminal window — it fills in the exact path for you — and press Return.

We know this is a rough first step and are working on a properly notarized build, which won't need this.

</details>

### Requirements

- A Mac with Apple Silicon, macOS 11 or later
- Git
- Xcode (for iOS simulators) and/or Android Studio (for emulators), if you plan to use the device tools

> [!TIP]
> Not sure where something lives? Press <kbd>⌘</kbd><kbd>K</kbd> inside Sidekito and type what you want to do.

<p align="center"><img src="docs/readme/end.svg" alt="More Sidekito tools for React Native are coming" width="100%"></p>

---

## Reporting issues

Found a bug or have a feature request? Please [open an issue](../../issues/new/choose) — use the bug report or feature request template so we have what we need to help.

Before filing, please check [existing issues](../../issues) first.

## What's collected

Sidekito sends anonymous, aggregate usage statistics (which features are used, app and OS version) and crash reports, to help us fix problems and prioritize what to build next. No file paths, repository names, branch names, credentials, or file contents are ever collected. See [NOTICE.md](NOTICE.md) for details.

## License

Sidekito is proprietary, closed-source software. See [LICENSE.md](LICENSE.md) for the terms under which it is distributed. The source code is not published, and reverse engineering is prohibited except where applicable law gives you that right despite this restriction.

## Support

For a security issue, please use GitHub's private [report a vulnerability](../../security/advisories/new) form rather than a public issue.
