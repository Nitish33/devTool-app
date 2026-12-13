# Network

Network inspector for React Native apps, with mocks and throttling: requests listed like Chrome's Network panel.

<p align="center"><img src="../features/images/network.webp" alt="The app on the left and its requests in the Network tool on the right" width="900"></p>

## 1. Open Network

Click **Network** under **Debug** in the sidebar.

<p align="center"><img src="../features/images/network-open-sidebar.webp" alt="Network highlighted under Debug in the sidebar" width="220"></p>

Recording starts only when you open Network, so nothing is recorded until you need it. After that it keeps recording while you use other tools. If your app restarts, Network reconnects and keeps your mocks and throttles.

React Native older than 0.83 works too, but only `fetch` and XHR requests show.

The bar at the top controls what you see:

<p align="center"><img src="../features/images/network-header.webp" alt="The Network toolbar: record, clear, filter, throttling, mocks and the request types" width="900"></p>

- **Red dot:** recording is on. Click it to stop, and click again to start
- **Clear** (the circle with a line): empties the list
- **Filter:** type part of a URL, a method like `POST`, or a status like `404`
- **Throttling:** slows down every request, to see how your app copes with a bad network
- **Mocks:** answer requests with your own response. The button shows how many mocks are on
- **App and phone:** the app you are watching. **JS network only** means requests that native SDKs make on their own don't show here
- **All, Fetch/XHR, GraphQL, Img, WS and the rest:** show one type. The number is how many you have. ⌘-click to pick several
- **Errors:** only requests that failed, including 4xx and 5xx responses
- **Mocked:** only requests that a mock answered

Below it is every request, with its status, size and time. Click **Name**, **Status**, **Size** or **Time** to sort.

## 2. Look at a request

Click a request to open its details next to the list.

<p align="center"><img src="../features/images/network-select.webp" alt="A request selected, with its details on the right" width="900"></p>

**Headers** shows the URL, method, status, and the headers sent both ways. Click **cURL** to copy the request and run it in your terminal. The copy includes your tokens, so check it before you share it.

<p align="center"><img src="../features/images/network-headers.webp" alt="The Headers tab and the cURL button highlighted" width="640"></p>

**Payload** shows what the app sent: the query parameters and the body.

<p align="center"><img src="../features/images/network-payload.webp" alt="The Payload tab with the query parameters highlighted" width="640"></p>

**Preview** and **Response** show what came back. Read JSON as a tree or as code.

<p align="center"><img src="../features/images/network-response.webp" alt="The response as code, with the Preview, Response, Tree and Code buttons highlighted" width="600"></p>

Looking for something in a big response? Type in the filter above it, or press ⌘F. Only the matching parts stay, highlighted.

<p align="center"><img src="../features/images/network-response-filter.webp" alt="The response filtered to matches, with the filter box highlighted" width="640"></p>

## 3. Mock a response

A mock answers a request with your own response, so you can test an error or an empty screen without touching the server.

Click **+ Mock** on a request.

<p align="center"><img src="../features/images/network-mock-add.webp" alt="The Mock button on a request highlighted" width="340"></p>

The editor opens, filled with the real response. Change the status, the body or anything else, then click **Add**. **Delay** makes the app wait for the answer.

<p align="center"><img src="../features/images/network-mock-editor.webp" alt="The request editor with the status, response body and Add button highlighted" width="700"></p>

The next time the app makes this request, it gets your response. The request is tagged **mock**. A green dot means the mock is on. Click the dot to pause it, or the pencil to edit it.

<p align="center"><img src="../features/images/network-mock-on.webp" alt="A mocked request with the mock tag and green dot highlighted" width="341"></p>

**Mocks** in the top bar shows how many are on. Click it to see all your mocks.

<p align="center"><img src="../features/images/network-mock-count.webp" alt="The Mocks button showing one mock on" width="887"></p>

## 4. Slow down the network

Slow requests down to check your loading spinners and timeouts. You can do it for every request, or just one.

### Every request

Pick a range in the **Throttling** menu. The button turns red while it's on.

<p align="center"><img src="../features/images/network-throttle-menu.webp" alt="The Throttling menu with its three delay ranges" width="260"> <img src="../features/images/network-throttle-active.webp" alt="The Throttling button in red, set to 11–30 seconds" width="248"></p>

Each request waits a random time in that range before it's sent. The list shows how long.

<p align="center"><img src="../features/images/network-throttle-held.webp" alt="Pending requests, each held for a different time" width="900"></p>

### One request

Click **+ Throttle** on a request.

<p align="center"><img src="../features/images/network-throttle-add.webp" alt="The Throttle button on a request highlighted" width="900"></p>

Pick a **Delay** and click **Add**.

<p align="center"><img src="../features/images/network-throttle-editor.webp" alt="The Throttle editor with the delay and Add button highlighted" width="640"></p>

A green dot means this request has its own delay, which wins over the **Throttling** menu. You can also choose **No delay**, to keep one request fast while everything else is slow. Click the dot to pause it.

<p align="center"><img src="../features/images/network-throttle-on.webp" alt="A request with a green dot and its own 11–30 second delay" width="900"></p>

Mocked requests aren't throttled. To slow one down, set **Delay** in the mock.

## 5. GraphQL

GraphQL calls all go to the same URL, so each one is listed by its operation name. The **GraphQL** button shows only these.

<p align="center"><img src="../features/images/network-graphql-list.webp" alt="GraphQL requests listed by operation name, such as query Posts" width="900"></p>

Click one to open the **GraphQL** tab, with the query and its variables.

<p align="center"><img src="../features/images/network-graphql-query.webp" alt="A query and its variables on the GraphQL tab" width="640"></p>

Mutations work the same way.

<p align="center"><img src="../features/images/network-graphql-mutation.webp" alt="A mutation and its variables on the GraphQL tab" width="640"></p>

GraphQL often answers 200 even when something failed. Those requests are marked with an error badge.

## 6. WebSockets

A WebSocket is one row in the list. The **WS** button shows only these.

<p align="center"><img src="../features/images/network-ws-list.webp" alt="A WebSocket in the request list, with the WS button highlighted" width="900"></p>

Click it to watch its **Messages** as they happen. ↑ was sent by your app, ↓ was received. Click a message to read it, then:

- **Send to server:** send it again
- **Send to app:** give it to your app as if the server had sent it
- **Edit:** change it before you send it

To send something new, open **Send a message** at the bottom.

<p align="center"><img src="../features/images/network-ws-message.webp" alt="An open message with the send buttons and Send a message highlighted" width="600"></p>

A busy socket is hard to read. **Group similar** folds look-alike messages into one row. **Pause** holds the list still and **Clear** empties it. You can also search, or show only **Sent** or **Received**.

<p align="center"><img src="../features/images/network-ws-group.webp" alt="Group similar folding 130 messages into one row" width="600"></p>

[← All tools](../../README.md#nb-all)
