# React Query

React Query inspector for React Native apps: see your TanStack Query cache as it changes.

<p align="center"><img src="../features/images/react-query.webp" alt="The app on the left and its React Query cache on the right" width="900"></p>

**Use it to:**

- [Find a query](#1-find-a-query) and check if it's fresh or stale
- [Look inside it](#2-look-inside-a-query) to see the data your screen is using
- [Test loading and error screens](#3-test-your-screens) without touching your API
- [Find out why something fetched](#4-find-out-why-something-fetched)

**To open it,** click **React Query** under **App** in the sidebar. There's nothing to add to your code. Recording starts when you open it.

## 1. Find a query

Every query in the cache is listed. Type a key to filter, or click a state such as **Stale**.

<p align="center"><img src="../features/images/react-query-list.webp" alt="The list of queries, with the state filters highlighted" width="420"></p>

The number on the right is how many components use the query. The dot is its state:

| 🟢 Green | 🟠 Orange | 🔵 Blue | ⚪ Grey | 🔴 Red |
| :---: | :---: | :---: | :---: | :---: |
| Fresh | Stale | Fetching | Inactive | Error |

## 2. Look inside a query

Click a query to open it. It has four tabs:

| Tab | What it answers |
| --- | --- |
| **Data** | What's in the cache right now? |
| **History** | What happened to this query, and how long did it take? |
| **Components** | Which components use it? |
| **Settings** | When does it go stale, how long is it kept, how often does it retry? |

**Data** can be read as a tree or as code. Filter it by a key or a value, or copy it from the Code view.

<p align="center"><img src="../features/images/react-query-data.webp" alt="The Data tab with the data as code" width="600"></p>

<details>
<summary><b>See the History, Components and Settings tabs</b></summary>
<br>
<p align="center"><img src="../features/images/react-query-history.webp" alt="The History tab with a fetch and its success" width="600"></p>
<p align="center"><img src="../features/images/react-query-components.webp" alt="The Components tab with the component that uses the query" width="600"></p>
<p align="center"><img src="../features/images/react-query-settings.webp" alt="The Settings tab" width="600"></p>
</details>

## 3. Test your screens

The buttons above the tabs change the query in your running app.

<p align="center"><img src="../features/images/react-query-actions.webp" alt="The Refetch, Invalidate, Reset, Remove, Show loading and Show error buttons" width="640"></p>

| Button | What it does |
| --- | --- |
| **Refetch** | Fetches it again now |
| **Invalidate** | Marks it stale, so components using it fetch it again |
| **Reset** | Puts it back to the start, with no data |
| **Remove** | Takes it out of the cache |
| **Show loading** | Shows your screen's loading state. Nothing is fetched |
| **Show error** | Shows your screen's error state. Nothing is fetched |

For example, **Show loading** puts your app's spinner on screen. Click **Restore** to go back.

<p align="center"><img src="../features/images/react-query-loading.webp" alt="The app showing a spinner while Sidekito forces the query to load" width="900"></p>

## 4. Find out why something fetched

The **Activity** tab lists every fetch, update and call, newest at the bottom. Use the chips to show only one kind.

<p align="center"><img src="../features/images/react-query-activity-list.webp" alt="The Activity list with its filters" width="420"></p>

Click a row to see when it happened, how long it took and why.

<p align="center"><img src="../features/images/react-query-event.webp" alt="A successful fetch with its time, reason and data" width="600"></p>

- **Diff** shows what changed, if the data is different from before
- **Called from** shows the file and line, for a call your app made such as `invalidateQueries`

---

**Read more:** [Sidekito window: your app](../features/devtools-app.md#react-query)

[← All tools](../../README.md#nb-all)
