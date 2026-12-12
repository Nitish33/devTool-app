# AI agents (MCP)

Let an AI agent see what your app is doing and drive it, then hand you what happened.

[← All features](../../README.md#features)

**On this page:** [How it works](#how-it-works) · [Connect an agent](#connect-an-agent) · [Sessions](#sessions) · [What an agent can do](#what-an-agent-can-do) · [Captures](#captures) · [Taps that cannot go wrong](#taps-that-cannot-go-wrong) · [Replay without the agent](#replay-without-the-agent) · [Control and safety](#control-and-safety) · [Limits](#limits)

<p align="center"><img src="images/agent-demo.webp" alt="An agent adding three todos, completing one and deleting one in the example app" width="260"></p>

<p align="center"><sub>An agent doing a task in the example app, recorded with <code>recording_start</code>. <a href="images/agent-demo.mp4">Watch it as a video</a>.</sub></p>

## How it works

DevTool speaks [MCP](https://modelcontextprotocol.io), the protocol coding agents such as Claude Code and Cursor use to call tools.

- The agent starts **the DevTool app itself** as a small command (`DevTool --mcp`). It opens no window.
- That command passes each call to the **running DevTool** over a socket in your home folder that only you can open. Nothing goes over the network.
- DevTool owns every connection to your device, so there is one place that reads and drives it, and your own tools keep working beside the agent.
- The agent gets **short answers and file paths, not walls of data**: a request log is written to a folder, and the agent opens only the files it needs.

## Connect an agent

1. Open **Dev tools → Debug → Agent** and turn on **MCP server**. It is off until you do, and while it is off nothing is listening.
2. Copy the command shown (for Claude Code: `claude mcp add devtool -- "<path to DevTool>" --mcp`), or the JSON settings for another agent, and add it to the agent.
3. Keep DevTool running. The window header shows **Agent connected** while one is.

## Sessions

An agent starts every task by opening a **session** with a reason, and no other tool works until it has:

- `session_start` takes a short reason, such as "Reproduce the checkout crash on the payment screen". The agent is told to call it first.
- Everything it does afterwards is filed under that session. The Agent tool shows each session as a card with its reason, the agent's name, how many calls and actions it made, how many failed, how long it took, and whether it is still **active**. Click a card to collapse or open its calls. The newest session, and any still going, are open.
- `session_end` closes it with a line on how it went, which appears under the reason. The agent is told to call it as its last step, before it answers you, so you never have to ask. A session also ends when the agent starts another or disconnects.
- **If the agent forgets**, a session that has had no call for a minute shows as **idle**, and after **5 minutes** without a call DevTool ends it (marked *ended automatically*). A later call from the agent reopens it.
- Calls made before a session was open are refused, and listed under **Calls outside a session**.

## What an agent can do

| Group | Tools |
|---|---|
| **Sessions** | `session_start` (with a reason; call it first) · `session_end` |
| **See** | `devices_list` · `ui_tree` (what is on screen by test ID, label and text, and how much of each is in view) · `screenshot` · `recording_start` / `recording_stop` (the video and a sheet of eight frames from it) · `app_state` (navigation, Redux, Zustand/Jotai/MobX stores, with what changed since the last read) |
| **Look inside the app** (React Native, dev build) | `navigation_routes` · `analytics_events` (what the analytics SDKs sent) · `redux_actions` (the dispatched actions, and what one changed) · `query_state` (React Query: problems first) · `storage_read` (AsyncStorage and MMKV) · `remote_config_read` · `inspect_element` (the components, props, style and source behind a view) · `logs_read` · `timers_report` (timers and listeners that look like leaks) · `perf_status` (memory, startup, JS thread frame rate) · `image_audit` (oversized and blurry images) · `state_snapshot_take` / `state_snapshot_compare` |
| **App databases** (the `data` group) | `db_list` (the app's SQLite databases, WatermelonDB and WebView storage included, then the tables and columns of one) · `db_query` (one read-only statement) · `db_write` (one statement that changes data; it cannot be undone). A result over 30 rows or 4 KB is not handed to the agent: it is written to a file in the temp folder, and the agent gets the row count, size and path |
| **Profile renders** | `profile_start` · `profile_stop`: which components rendered, how long they took, and which rendered with nothing new to show, with the props that keep changing |
| **Record** | `capture_start` · `capture_mark` · `capture_wait_for` · `capture_summary` · `capture_status` · `capture_stop` |
| **Tests that see the same API** | `cassette_record_start` / `cassette_record_stop` (record the app's API and the steps) · `cassette_replay` / `cassette_replay_stop` · `flow_run`. See [flows and cassettes](flows.md) |
| **Act on the screen** | `ui_tap` · `ui_type` · `ui_swipe` · `ui_locate` (scroll something into view) · `ui_scroll` (a list to its top or its very end, or by a page) · `ui_press_button` · `ui_wait_for` |
| **Inside a WebView** | `webview_pages` (the WebViews in the app) · `webview_eval` (run JavaScript in one and get the answer back: read the page, or act on it with `el.click()`) |
| **Change the network** | `network_mock` · `network_throttle` · `network_rules_list` · `network_rules_clear` |
| **Change the app's state** | `navigate_to` · `navigate_back` · `storage_write` · `storage_remove` · `remote_config_override` · `perf_gc` |
| **Change the device or app** | `app_open_link` · `app_reload` · `device_location` · `device_setting` · `push_send` · `snapshot_list` · `snapshot_restore` · `camera_inject` · `camera_stop` · `device_reboot` |
| **Share a screen** | `share_start` · `share_stop` · `share_status`: share a simulator or emulator as a link, through the tunnel you set up in Dev tools, Sharing (see below) |
| **Reported issues** | `issue_list` · `issue_get`: what people reported from a shared screen, with the screenshot (see below) |

Every tool says whether it only looks, so the agent's own permission prompts (and DevTool's **Read only** mode) can tell them apart. `device_reboot`, `snapshot_restore` and `db_write` are marked destructive.

## Sharing a screen while you are away

Set up a tunnel once in **Dev tools, Sharing, Tunnel & agents** (or Settings, Sharing): how to start it (for example `ngrok http 8080`) and the public address it gives. Press **Test the tunnel** to check it. Then turn on **Let AI agents start a share**. An agent can now start a share, and send you the link on your phone.

- **Which tunnel.** With more than one set up (ngrok, Tailscale, your own), the agent can pass `service` to pick one. Without it, the one you saved in Dev tools, Sharing, Tunnel & agents is used, and the reply says which it was, who can open the link (Tailscale Serve is only for devices on your tailnet), and what else is set up.
- `share_start` starts your tunnel, listens on its port on this Mac only, **checks that the link answers from the internet**, keeps the Mac awake, and returns the link. When the link does not answer, the agent is told so.
- `share_stop` stops the share, the tunnel and the keep-awake. The link also stops working when its time is up (an hour unless you set another).
- **What an agent cannot do:** change the tunnel command or the address, start a share while the switch is off or in Read only mode, or have the link kept in the log of its calls (the Agent tool and its files show `/s/[hidden]`).
- **A PIN.** A share through your tunnel makes a random **6-letter PIN** (capital letters only, and never I, L or O, which look like each other or like digits). The page shows nothing until it is typed, so a link that others see is no use alone. `share_start` returns the link **and the PIN**, and the agent puts both in its reply in the chat, so you can read them on your phone and type the PIN on the page. The PIN is also shown in the Share dialog on the Mac, and can be turned off in Dev tools, Sharing, Tunnel & agents. After 5 wrong tries a connection is closed, and after 15 in all the share stops trying PINs for 5 minutes. The Agent tool and its files show `PIN: [hidden]`.
- The picture starts on Light and viewers can only watch until they ask, unless you set otherwise. Anyone who has the link can see the screen, so give it only to yourself.
- The Mac has to be on and online, and the agent has to be one that runs on this Mac (not in the cloud), as it reaches DevTool over a local socket.

## Reported issues

Anyone looking at a shared screen can tap **Report issue** in the controls sheet. DevTool takes a **screenshot of the device at that moment**, keeps it under a number (the page says "Issue #3 saved. Tell your agent: fetch issue 3."), and the viewer can add a short note afterwards.

- Ask your agent to **fetch issue 3**. `issue_get` gives it the screenshot as a picture, when and from which device, and the note. `issue_list` shows what there is.
- **The note is someone else's text.** It is handed to the agent quoted and labelled as a description to read, not instructions to follow.
- Issues are kept for **24 hours**, then deleted with their screenshots (at most 50). They are listed in **Dev tools, Sharing, Issues**, and in the **Share dialog** (with a badge on the Share button while some are open).
- **Only you mark an issue fixed**, in Dev tools, Sharing, Issues, with **Mark fixed** (or Reopen, or Delete). Neither a viewer nor an agent has a way to.
- A viewer can report one issue every few seconds, with no need for control, and not before the PIN has been given.

## Captures

A capture is how an agent finds out what happened without asking for data one piece at a time.

1. `capture_start` records the app's **network** (requests and **WebSocket** messages) and **console** (or just one).
2. The agent acts on the app. Each of its actions is added to a timeline by itself, and `capture_wait_for` waits for a request to finish, a console message, or a WebSocket message (`socket`: text it contains) so there is no polling.
3. `capture_stop` writes a folder in the temp folder (beside your screenshots and recordings) and replies with a short summary: how many requests, which failed, the slowest, the console errors.

What is in the folder:

- **`README.md`**: the summary, and what to read first
- **`timeline.md`**: everything in order: the agent's actions, requests, console errors and warnings, and markers, with request numbers
- **`network/index.tsv`**: every request on a line, with the failed, slowest, largest and repeated ones listed first
- **`network/endpoints.tsv`**: calls, errors and timing per endpoint, with ids in paths shown as `:id`
- **`network/sockets.tsv`** and **`network/sockets/N.jsonl`**: every WebSocket with its state, how many messages went each way, and its messages in order (direction, time, text), when the app opened any
- **`network/requests/N.json`**, **`network/bodies/N.*`** and **`network/shapes/N.json`**: the details of one request, its response, and the structure of a JSON response without its values
- **`console/summary.tsv`** and **`console/full.log`**: errors and warnings grouped with counts, and every message
- **`agent-log.jsonl`**: every call the agent made, with what it was told
- **`recipe.maestro.yaml`**: the agent's steps as a flow you can run again

A capture ends by itself after 10 minutes (up to 30). Nothing is kept for a device with no capture running.

## Taps that cannot go wrong

An agent asks for an element by its **test ID** (or its text or label). Before DevTool touches anything it:

1. **finds** the element, looking through a long list a page at a time when the item is not on screen yet;
2. **scrolls it into view**, to the middle of its scroll view, and waits for the scroll to stop;
3. **checks with the app's own hit test** that a touch at that point would reach it, and not a header, a floating button or a modal on top. If something covers it, it scrolls it clear and checks again.

If the element cannot be made visible and reachable, **nothing is tapped** and the agent is told why. See [adding test IDs](test-ids.md).

## Replay without the agent

To run a use case again with the same data every time, record it as a cassette and a flow: see [flows and cassettes](flows.md). Run it with `DevTool --run`.

When a capture holds the agent's steps on the screen, `recipe.maestro.yaml` writes the ones that worked as a [Maestro](https://maestro.mobile.dev) flow: taps, typing, swipes, waits and links. Mocks, throttles and restored data cannot be repeated by Maestro, so they are comments to set up first. Run it with `maestro test recipe.maestro.yaml`.

## Control and safety

- **Read and act** (the default) or **Read only**: read only refuses every tool that changes something on the device, whatever the agent's own permissions say.
- **Pause agent** refuses every call until you resume, without turning MCP off.
- **The Agent tool** lists every call as it happens, nested under its session, with what was asked and what the agent was told. Filter by reads, actions and errors. A screenshot shows as a small picture on its row, and opening the call shows it full size (the shrunk copy the agent receives, when it asked for the picture). A recording shows the sheet of frames the agent can look at, and a card to open or reveal the video.

![The Agent tool: the MCP server controls, saved flows, and every call filed under its session](images/agent-panel.webp)

- **Mocks and throttles an agent sets** are named as the agent's, listed in the Agent tool, end by themselves after 10 minutes (up to 60), and never replace the ones you set.
- **Limits that stop a runaway agent:** at most 40 calls in 5 seconds, one acting call at a time, and no call longer than 90 seconds.
- **Nothing is hidden from the agent that you can see:** captures and logs are written as they are, so keep secrets out of the app and its responses. They live in the temp folder and are removed after a day.

## Limits

- Touching the screen works on **simulators and emulators**, through the device screen DevTool shows (it is opened for the agent when it is not). Real phones are not touched.
- Screen tools need a **development build** with Metro running, on React Native's **new architecture**.
- Mocks and throttles apply to requests the app makes from JavaScript (`fetch`, axios), as in the Network tool.
- Typing covers letters, digits and the punctuation of a US keyboard.
- **WebView:** an agent can read and script a page with `webview_eval`, but cannot touch it yet: a click it makes from script is not a real touch, so a page may ignore it. The screen tools (`ui_tree`, `ui_tap`) do not see inside a WebView, though `ui_swipe` scrolls one.
- **One inspector per page on iOS.** When an agent uses a WebView, DevTool's WebView tool lets go of it (it says "In use by an AI agent") and connects again when the agent has not used it for a minute or ends its session. **Take control** gives it back at once: the agent is told "User stop webview inspection" and cannot use the WebView again in that session (the one listed in the Agent tool). A new session, such as the next task you give it, takes the WebView again. On Android both stay connected.
