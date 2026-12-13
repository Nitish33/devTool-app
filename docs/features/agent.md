# AI agents (MCP)

AI agents for React Native testing, over MCP.

Ask your coding agent to test your app. It taps through screens, checks what happened and tells you the result.

[← All features](../../README.md#nb-all)

<p align="center"><img src="images/agent-demo.webp" alt="An agent checking a coffee app: its steps on the left, the app on the right" width="900"></p>

<p align="center"><sub>A session's recording: an agent checks that a basket and a favourite survive a reload. <a href="images/agent-demo.mp4">Watch it as a video</a>.</sub></p>

**Use it to:**

- [Connect your agent](#connect-an-agent), such as Claude Code or Cursor
- [Ask it to do a task](#ask-it-to-do-something) in your running app
- [Watch every step](#sessions) it takes
- [Stay in control](#control-and-safety) of what it may do
- [Make a demo video](#demo-videos) of a feature
- [See everything it can do](#what-the-mcp-can-do)

<a id="connect-an-agent"></a>

## 1. Connect an agent

1. Open **Sidekito → Debug → Agent** and turn on **MCP server**.
2. Copy the command shown and run it, or add the JSON to your agent's settings.
3. Keep Sidekito running.

<p align="center"><img src="images/agent-connect-server.webp" alt="The MCP server switch and the command that adds Sidekito to Claude Code" width="900"></p>

The server is off until you turn it on. It only works on your Mac: nothing goes over the network.

<a id="ask-it-to-do-something"></a>

## 2. Ask it to do something

Ask in your agent's chat. Start with **Use Sidekito MCP**, so the agent knows to use it:

> Use Sidekito MCP to make the movie API return a 500, then check that Retry works.

> Use Sidekito MCP to find out why the home screen fetches twice.

> Use Sidekito MCP to add three todos, complete one and delete one.

<a id="sessions"></a>

## 3. Watch what it does

Each task shows in the **Agent** tool as a session: what it set out to do, how it went and every call it made.

<p align="center"><img src="images/agent-session.webp" alt="A session with its reason, its summary and the calls the agent made" width="900"></p>

- Click a call to see what the agent asked and what it was told
- **Recording** plays the device's screen beside the agent's steps
- **Save flow** keeps the steps, to [run again without the agent](flows.md)
- **tok** is about how much of the agent's context the answers used

Sessions and their videos are kept for one day, up to 50 sessions.

<details>
<summary>How a session starts and ends</summary>

- An agent must open a session with a reason before any other tool works
- It closes the session with a line on how it went
- A session with no call for a minute shows as **idle**. After 5 minutes Sidekito ends it
- Calls made outside a session are refused and listed under **Calls outside a session**

</details>

<a id="control-and-safety"></a>

## 4. Stay in control

<p align="center"><img src="images/agent-control.webp" alt="The Read and act menu and the Pause agent button" width="720"></p>

- **Read and act** is the default. **Read only** lets the agent look but not change anything
- **Pause agent** stops every call until you resume
- Mocks and throttles the agent sets end after 10 minutes and never replace yours

> [!WARNING]
> The agent sees what you see. Logs and captures are written as they are, so keep secrets out of your app and its responses. These files are removed after a day.

<details>
<summary>Other limits</summary>

- At most 40 calls in 5 seconds, one action at a time, and 90 seconds for a call
- A mock or throttle can be set to last up to 60 minutes
- `device_reboot`, `snapshot_restore` and `db_write` are marked destructive, so your agent can ask you first

</details>

<a id="demo-videos"></a>

## 5. Make a demo video

The agent can record a feature as a short video that explains itself, ready to send to your team or client.

> Use Sidekito MCP to create a demo of the Ember app.

This is the video it made:

<p align="center"><a href="images/agent-demo-video.mp4"><img src="images/agent-demo-video.webp" alt="Play the demo video: ordering a coffee in the Ember app" width="900"></a></p>

**How it works:**

1. The agent plans a few scenes, each proving one thing
2. It sets up the data and practises. None of this is recorded
3. It records, then checks each scene and retakes what doesn't look right
4. You get the video

**What's in the video:**

- A title for each scene and a caption saying what to notice
- The part that matters highlighted on screen
- A tick for each thing the agent checked and found true
- A closing card with the scenes, what was mocked and what isn't shown

**Good to know:**

- Say where to save it. Otherwise it goes to a temporary folder that's cleared after a day
- Not happy with one scene? Ask the agent to record only that one again
- To hide warning banners or debug buttons, the agent may edit your code for the recording. It's told to undo those edits afterwards, so check your changes before you commit
- Videos are best under a minute. An Android emulator stops recording at 3 minutes

<a id="what-the-mcp-can-do"></a>

## What the MCP can do

89 tools. You don't need to know their names: ask for what you want and the agent picks. Open a group to see its tools.

<details>
<summary><b>Sessions and help</b> (4)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `session_start` | Opens a task, with the reason for it. Nothing else works until it has. | You see "Reproduce the checkout crash" above every step that follows. |
| `session_end` | Closes the task with a line on how it went. | Read "Retry works, mock removed" without going through each call. |
| `guide` | Gives the agent Sidekito's own tips and examples. | It is unsure how to handle a permission popup. |
| `devices_list` | Lists simulators, emulators and phones, and which are running. | Run the same check on iOS and then Android. |

</details>

<details>
<summary><b>See the screen</b> (10)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `ui_tree` | Reads the screen as a list of elements. | Check that the empty cart message is showing. |
| `ui_find` | Finds text on the screen and what is around it. | Find the price next to "Cappuccino". |
| `ui_get` | Reads one field, or counts matches. | Read the total after adding two items. |
| `ui_is` | Says if something is visible, enabled or selected. | Is the Pay button disabled while the form is empty? |
| `ui_wait_for` | Waits for something to appear, disappear or become enabled. | Wait for the spinner to go before reading the list. |
| `screenshot` | Saves a picture of the screen. | Compare a screen with its design. |
| `recording_start` | Starts a video of the screen. | Record a bug as it happens. |
| `recording_stop` | Ends the video, with a sheet of its frames. | Attach the clip to a bug report. |
| `a11y_audit` | Finds controls with no test ID or name, and ones too small to tap. | Check a new screen before release. |
| `inspect_element` | Shows the component, props, style and source behind an element. | Find the file that draws a misaligned button. |

</details>

<details>
<summary><b>Act on the screen</b> (10)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `ui_tap` | Scrolls to an element, checks nothing covers it, then taps. | Press "Add to basket". |
| `ui_type` | Types into a field. | Enter an email address on the sign-in screen. |
| `ui_fill` | Fills several fields in one go. | Fill a long address form. |
| `ui_toggle` | Turns a switch or checkbox on or off. | Turn on notifications in Settings. |
| `ui_swipe` | Swipes on the screen or an element. | Swipe a row to show Delete. |
| `ui_scroll` | Scrolls a list to the top, bottom or by a page. | Load the next page of results. |
| `ui_locate` | Scrolls until an element can be seen and tapped. | Find the 40th item in a long list. |
| `ui_batch` | Runs several steps in one call. | Log in: type, type, tap, wait. |
| `ui_tap_native` | Answers a system alert or permission prompt. | Allow location access. |
| `ui_press_button` | Presses home, lock or back. | Check what happens when the app comes back. |

</details>

<details>
<summary><b>Move around the app</b> (5)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `navigation_routes` | Lists the screens the app has. | Find the name of the payment screen. |
| `navigate_to` | Opens a screen directly, with params. | Jump to an order's details without tapping there. |
| `navigate_back` | Goes back one screen, or to the first. | Return home before the next check. |
| `app_open_link` | Opens a deep link or web address. | Test that a product link opens the right product. |
| `app_reload` | Reloads the app's JavaScript. | Check that data survives a reload. |

</details>

<details>
<summary><b>App state and data</b> (9)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `app_state` | Exports navigation, Redux and other stores, with what changed. | See what a tap changed in the app. |
| `redux_actions` | Lists recent Redux actions and what each changed. | Find which action emptied the cart. |
| `query_state` | Reads React Query queries and mutations, failures first. | See why a screen shows old data. |
| `query_action` | Refetches, invalidates, resets or removes a query, or forces loading or error. | Check the loading screen without slowing the network. |
| `state_snapshot_take` | Remembers the app state at this moment. | Take one before pressing Checkout. |
| `state_snapshot_compare` | Shows what differs between two snapshots. | See everything Checkout changed. |
| `analytics_events` | Lists events sent by Firebase, Mixpanel and other SDKs. | Check that "purchase" fired once. |
| `remote_config_read` | Reads Firebase Remote Config values. | See which variant of a flag the app has. |
| `remote_config_override` | Changes a config value on this device only. | Turn on a hidden feature to test it. |

</details>

<details>
<summary><b>Storage, databases and files</b> (9)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `storage_read` | Reads AsyncStorage and MMKV. | Check that a token was saved after login. |
| `storage_write` | Writes a stored value. | Set "onboarding seen" to skip the intro. |
| `storage_remove` | Deletes a stored key. | Clear it to see onboarding again. |
| `db_list` | Lists the app's databases, tables and columns. | Find where orders are kept. |
| `db_query` | Runs one read-only SQL statement. | Count the rows that are not synced. |
| `db_write` | Runs one SQL statement that changes data. Can't be undone. | Set an order to "failed" to test that screen. |
| `files_list` | Lists or searches the app's files. | Find a downloaded invoice. |
| `files_read` | Reads one file. | Check the contents of a saved export. |
| `files_changes` | Shows what the app wrote since watching started. | See which files a download creates. |

</details>

<details>
<summary><b>Network</b> (4)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `network_mock` | Answers requests with your own response, delay or status. | Return a 500 to test the error screen. |
| `network_throttle` | Adds a delay before matching requests. | Check loading states on a slow connection. |
| `network_rules_list` | Lists the agent's mocks and throttles. | See what is still faked. |
| `network_rules_clear` | Removes them. | Go back to the real server. |

</details>

<details>
<summary><b>Capture what happens</b> (7)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `capture_start` | Starts recording requests, WebSocket messages and console logs. | Record everything during checkout. |
| `capture_mark` | Adds a label to the timeline. | Mark "pressed Pay". |
| `capture_wait_for` | Waits for a request, log line or message. | Wait for the order request to finish. |
| `capture_summary` | Counts requests, failures and errors so far. | Check for errors without stopping. |
| `capture_status` | Shows the captures running now. | Find a capture that was left on. |
| `capture_stop` | Ends it and writes a folder with a summary. | Find the failed request and the slowest one. |
| `logs_read` | Reads the console output so far. | Look for warnings after a screen opens. |

</details>

<details>
<summary><b>Tests you can run again</b> (6)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `cassette_record_start` | Records the app's API answers and the steps. | Capture a working login once. |
| `cassette_record_stop` | Saves the recording and its flow. | Keep it as a test. |
| `cassette_replay` | Answers requests from the recording. | Test the app while the server is down. |
| `cassette_replay_stop` | Goes back to the real server. | Finish testing with recorded data. |
| `flow_save` | Saves the agent's steps as a flow. | Turn "add to basket" into a repeatable check. |
| `flow_run` | Runs a saved flow and reports each step. | Run it again after changing the code. |

</details>

<details>
<summary><b>Performance</b> (6)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `profile_start` | Starts recording React renders. | Start before scrolling a slow list. |
| `profile_stop` | Reports slow and repeated renders. | Find the component that renders for nothing. |
| `perf_status` | Reads memory, startup time and JS frame rate. | Compare startup before and after a change. |
| `perf_gc` | Runs garbage collection. | Measure memory that is really being held. |
| `timers_report` | Lists live timers and listeners, and likely leaks. | Find an interval left running after leaving a screen. |
| `image_audit` | Finds oversized, blurry and duplicate images. | Find a huge image shown as a thumbnail. |

</details>

<details>
<summary><b>The device</b> (8)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `device_location` | Sets a fake location. | Test a store finder in another city. |
| `device_setting` | Changes dark mode, font size or permissions. | Check a screen with large text. |
| `push_send` | Sends a test push notification. | Check that tapping it opens the order. |
| `camera_inject` | Uses your image or video as the camera. | Scan a QR code on a simulator. |
| `camera_stop` | Gives back the normal camera. | Finish the scan test. |
| `device_reboot` | Restarts the device and closes its apps. | Recover a stuck simulator. |
| `snapshot_list` | Lists saved copies of the app's data. | Pick the "logged in, full cart" one. |
| `snapshot_restore` | Replaces the app's data with a saved copy. Can't be undone. | Start a test from the same state each time. |

</details>

<details>
<summary><b>WebViews</b> (2)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `webview_pages` | Lists the WebViews in the app. | Find the checkout page inside the app. |
| `webview_eval` | Runs JavaScript inside one. | Read an error shown by a web payment form. |

</details>

<details>
<summary><b>Demo videos</b> (4)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `demo_start` | Begins a demo: the agent gets the steps to follow. | Ask for a video of a new feature. |
| `demo_record` | Records the take. | Redo one scene that went wrong. |
| `demo_mark` | Adds a title or a pause to the video. | Label each step for the viewer. |
| `demo_end` | Finishes and returns the video. | Share it with your team. |

</details>

<details>
<summary><b>Share and reported issues</b> (5)</summary>

| Tool | What it does | Useful when |
| --- | --- | --- |
| `share_start` | Shares the screen as a link with a PIN. | Watch the app from your phone. |
| `share_stop` | Ends the share. | Close the link when done. |
| `share_status` | Lists open shares and time left. | Check nothing is still shared. |
| `issue_list` | Lists issues reported from a shared screen. | See what a tester sent in. |
| `issue_get` | Reads one issue with its screenshot. | Fix the bug from issue 3. |

</details>

## Captures

A capture records the app's network and console while the agent works, so it can read what happened afterwards. The agent gets a short summary and a folder, and opens only the files it needs.

A capture ends after 10 minutes unless the agent asks for longer (up to 30).

<details>
<summary>What's in the capture folder</summary>

- **`README.md`**: the summary, and what to read first
- **`timeline.md`**: everything in order: the agent's actions, requests, console errors and warnings, and markers, with request numbers
- **`network/index.tsv`**: every request on a line, with the failed, slowest, largest and repeated ones listed first
- **`network/endpoints.tsv`**: calls, errors and timing per endpoint, with ids in paths shown as `:id`
- **`network/sockets.tsv`** and **`network/sockets/N.jsonl`**: every WebSocket with its state, how many messages went each way, and its messages in order (direction, time, text), when the app opened any
- **`network/requests/N.json`**, **`network/bodies/N.*`** and **`network/shapes/N.json`**: the details of one request, its response, and the structure of a JSON response without its values
- **`console/summary.tsv`** and **`console/full.log`**: errors and warnings grouped with counts, and every message
- **`agent-log.jsonl`**: every call the agent made, with what it was told
- **`recipe.maestro.yaml`**: the agent's steps as a flow you can run again

</details>

## Taps that cannot go wrong

Before the agent taps something, Sidekito finds it, scrolls it into view and checks that nothing covers it. If the tap can't reach it, nothing is tapped and the agent is told why. See [adding test IDs](test-ids.md).

## Limits

- Taps work on **simulators and emulators**, not real phones
- Screen tools need a **development build** with Metro running, on React Native's **new architecture**
- Mocks and throttles apply to requests made from JavaScript (`fetch`, axios)
- Typing covers letters, digits and US keyboard punctuation
- Inside a **WebView** the agent can read and script a page, but not touch it
- On iOS, only one inspector can use a WebView at a time. **Take control** gets it back from the agent
