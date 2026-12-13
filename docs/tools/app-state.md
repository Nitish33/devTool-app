# App state

State viewer for React Native apps: Zustand, Jotai, MobX and React Context.

See what your app is holding in **Zustand**, **Jotai**, **MobX** and **React Context**, and watch it change as you use the app. There's nothing to add to your code.

<p align="center"><a href="../features/images/app-state.mp4"><img src="../features/images/app-state-poster.webp" alt="Play the video: tapping in the app while App state updates beside it" width="720"></a></p>

<p align="center"><sub>Tap around in the app and the values update beside it. <a href="../features/images/app-state.mp4">Watch the video</a></sub></p>

---

## 1. Find your store

Open **Sidekito → App → App state** with your app running. Every store, atom and observable is listed with its file, and the one that just changed moves to the top.

<p align="center"><img src="../features/images/app-state.webp" alt="The App state tool, with the sidebar entry, the library filters and the Value and Changes switch highlighted" width="900"></p>

- Filter by name, file or value
- Show one library at a time with **Zustand**, **Jotai** or **MobX**
- For contexts, the list starts with only your app's own, and only those on screen now

## 2. Read its value

Click a store to open it. **Value** shows what's inside as a tree, and it updates while you use the app. Use **Find a key or a value** when the store is big.

## 3. See what changed

Switch to **Changes** to see each update in order. Click one to see the value before and after, and where in your code it came from.

For a context, **Read by** shows the components that use it.

> [!TIP]
> Looking for Redux or React Query? They have their own tools: [Redux](redux.md) and [React Query](react-query.md).

[← All tools](../../README.md#nb-all)
