# Redux

Redux debugger for React Native apps.

See every action your app sends, and exactly what each one changed. It works with Redux Toolkit, and there's nothing to add to your code.

<p align="center"><a href="../features/images/redux.mp4"><img src="../features/images/redux-poster.webp" alt="Play the video: tapping in the app while actions arrive in the Redux tool" width="720"></a></p>

<p align="center"><sub>Tap around in the app and the actions arrive beside it. <a href="../features/images/redux.mp4">Watch the video</a></sub></p>

---

## 1. Watch the actions

Open **Sidekito → App → Redux** with your app running. Actions are listed in order, with the time since the one before.

- **Filter actions** to find one by name
- Hide the actions that changed nothing, pause, or clear the list with the buttons beside the filter

## 2. See what an action changed

Click an action and open **Diff**. You get only what changed, with the value before and after.

<p align="center"><img src="../features/images/redux.webp" alt="The Redux tool showing the diff of an action, with the sidebar entry and the Action, State and Diff switch highlighted" width="900"></p>

**Action** shows what was sent: its type and payload.

## 3. Look at the whole state

**State** shows the store as a tree. Switch between **Before** and **After** to see it on either side of the action. Use **Find a key or a value** when the store is big, and the copy button to take it as JSON.

<p align="center"><img src="../features/images/redux-state.webp" alt="The state tree before an action, with Before and After and Reload the app highlighted" width="820"></p>

> [!TIP]
> Seeing **action not captured**? The tool joined after your app had started. Click **Reload the app** to record every action from the first.

Using Zustand, Jotai or MobX? Those are in [App state](app-state.md).

[← All tools](../../README.md#nb-all)
