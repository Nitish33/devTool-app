# Sidekito window: your app

See inside a running React Native app. Each tool appears only when the project uses the library it reads.

[← All features](../../README.md#nb-all)

**On this page:** [Navigation](#navigation) · [App state](#app-state) · [Redux](#redux) · [React Query](#react-query) · [Storage](#storage) · [File browser](#file-browser) · [Database browser](#database-browser) · [Remote Config](#remote-config) · [Analytics](#analytics) · [State snapshots](#state-snapshots) · [Images](#images)

## Navigation

React Navigation 6 and later.

- **Route tree:** every navigator and route as the app has them, with the focused one marked
- **Params** of any route, ready to copy
- **History:** every navigation change, with the action that caused it and the state before and after
- **Go to:** open any screen with params you write as JSON
- **Go back, pop to top, or replace everything** with a single screen
- **Save screens** with their params under a name, and fill the form from them later
- **Open again…** from any route in the tree to retry it with different params

![The Navigation tool with the route tree](images/navigation.webp)

![The Go to form with saved screens](images/navigation-goto.webp)

## App state

Everything outside Redux and React Query.

- **Zustand stores, Jotai atoms, MobX observables and React contexts** in one list
- **Value** of each, as a tree
- **Change history** with before, after, and where in the code it was called from
- **Counters:** how often it changed, and how many components read a context
- **Context filters:** hide library contexts, or show only the ones on screen now

![The App state tool with a store open and its changes](images/app-state.webp)

## Redux

Redux Toolkit, as in the Redux DevTools.

- **Action list** in order, with time since the one before and how long the reducers took
- **Diff** of what each action changed, with before and after
- **State tree** after or before any action, read a level at a time so huge states stay fast
- **Finder** for a key or value anywhere in the state
- **Filter** actions, clear the list, and follow the latest
- **Copy as JSON** for any value
- **Jump from a diff** to the place in the state
- **Resize** the action list; **reload the app** if its store wasn't picked up

![The Redux tool with an action selected and its diff](images/redux.webp)

## React Query

TanStack Query's cache, live.

- **Queries:** every query with its state (fetching, stale, inactive, error), filters by key, and sort by most recent activity
- **Query detail:** data, history, the components that use it, and its settings (stale time, retries, refetch rules, network mode)
- **Activity:** fetches with how long they took and why, cache updates with before, after and a diff, queries added and removed
- **Who called it:** the place in your code, opened in your editor
- **Mutations:** variables, result, error, retries and where they were started
- **Copy** a key or a query's data as JSON

![The React Query tool with a query's data](images/react-query.webp)

![The Activity tab with a data diff](images/react-query-activity.webp)

## Storage

MMKV and AsyncStorage, live.

- **All keys and values** across every MMKV instance and AsyncStorage
- **Edit, add and delete** keys, with the value type kept (string, number, boolean, JSON)
- **Change log:** each change with before, after and where it came from
- **Filter** by key or value
- **Live:** values refresh as the app changes them

![The Storage tool with a key being edited](images/storage.webp)

## File browser

The files of the app you are developing, on the simulator. It opens the app running in a development build first (Metro tells it which one). Metro is not needed to browse: without it, the app you looked at last opens, or you pick one from the installed apps. The files are read directly from the simulator.

- **Not running in dev mode:** the files stay browsable. The page shows an app picker with a note that the app isn't running in dev mode, and opens the running app by itself once it starts. With no app opened before, it asks you to pick one or to start Metro and the app. **Look again** checks right away, and it checks every few seconds anyway
- **Browse** the app's data and its app groups
- **Thumbnails** of image files in the list, including cached images with no file extension
- **Sort** by name, date modified or size. A folder shows the total size of its files and the date the newest one changed
- **Preview** text, JSON and images, the tables of a database and the keys of a preference file
- **Pull, push or drop** files, make folders, rename and delete
- **Changes are final:** nothing is kept of what was there before. Pull a file first to keep a copy

## Database browser

The SQLite databases of the app you are developing, on the simulator, and any SQLite file on your Mac. It opens the app running in a development build first (Metro tells it which one). Without Metro, the app you looked at last opens, or you pick one from the installed apps.

- **SQLite:** tables, views and their structure, rows with sort and filter, and cells you can edit, add and delete
- **Long values:** a text too long to edit opens to be read from its start, and the whole of it saves to a file
- **Table:** the size of every row, sort by size or any column, and columns you can resize, hide and pin
- **Row details:** one row with all its columns listed, JSON laid out and timestamps shown as dates
- **Right-click a value:** copy it or its row (JSON or `INSERT`), show the rows that share it, set it to NULL or delete the row
- **Watch:** the table is read again as the app writes, with changed and new values marked (iOS simulator)
- **Query help:** table and column names offered as you type, and queries saved by name
- **Keyboard:** move between cells with the arrows, copy with ⌘C, and pick a range of rows with Shift to copy, export or delete
- **Related rows:** follow a foreign key or a WatermelonDB `_id` to its row, see the tables that point back, and return
- **Explain:** how SQLite would run a query, with a warning when it reads a whole table
- **Files on your Mac:** open any SQLite file from **Open database**, or drop it on the window. No simulator is needed
- **Export:** a database as one SQLite file or all its tables as JSON, from its **⋯** or a right click, and a single table as CSV or JSON
- **Large tables:** go to the first, last or any row by its number
- **WebView storage:** `localStorage` listed by website, with its values shown as text
- **Queries:** read only until you turn on **Allow writes**, with history and export to CSV or JSON
- **WatermelonDB:** an edit can mark the record, so the next sync sends it
- **Replace with file:** put any SQLite file in the place of an app’s database, from its **⋯**. The app is restarted
- **Changes are final:** no backup is made. **Export database…** first to keep a copy
- **Not opened:** encrypted databases, Realm and the keychain

## Remote Config

Firebase Remote Config values you can override.

- **See** what Firebase gave the app, and what changed on the last fetch
- **Override** any value to test, with a one-click on/off switch for booleans
- **Format** JSON values
- **Fetch** new values, **reload the app** to read them from the start, and **put all back**

![The Remote Config tool with an override set](images/remote-config.webp)

## Analytics

Everything the app sends to analytics SDKs.

- **Firebase, Mixpanel, AppsFlyer, MoEngage and CleverTap**
- **Events** with their data, and **user properties and settings**
- **Called from:** the place in your code that sent it
- **Filter** by name or data, and **copy** what it carried as JSON

![The Analytics tool with an event expanded](images/analytics.webp)

## State snapshots

What changed in the whole app between two moments.

- **Take a snapshot**, use the app, take another, and compare
- **Covers** Redux, React Query, navigation, storage and more
- **Name** and keep snapshots, then pick which two to compare

![The State snapshots tool showing a diff](images/state-snapshots.webp)

## Images

The images the app uses.

- **Browse** the app's images, newest first; sort by date, size or name
- **See each size** (1x, 2x, 3x) at its real pixels to judge sharpness
- **Make missing sizes** from the 3x file for lower-end devices
- **Compress in place:** a before and after comparison with a draggable divider, a quality slider, and one click to replace the file; **undo** is there

![The Images tool with the sizes of an image](images/images.webp)

![The compress view with the before and after divider](images/images-compress.webp)
