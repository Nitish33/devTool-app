# Inspect

Element inspector for React Native apps: props and styles, editable live.

Click any element of your running app on the device preview and see what it is: its component chain, size, style and props. Edit style and props to try a change before touching code, and open the element's source in your editor.

## 1. Starting Inspect mode

Your app needs to be running in dev mode with Metro. You can start Inspect mode in either of two ways.

**From the toolbar:** click the pointer icon at the top of the window, or press **⌘⇧C**.

<p align="center"><img src="../features/images/inspect-start-toolbar.webp" alt="The pointer icon highlighted in the toolbar" width="494"></p>

**From the sidebar:** open **Inspect** under **Device**, then click **Inspect element**.

<p align="center"><img src="../features/images/inspect-start-sidebar.webp" alt="Inspect highlighted under Device in the sidebar" width="220"></p>

## 2. Selecting an element

Move your pointer over the device screen. The element under it is outlined, with its size shown beside it. You can pick a whole container, such as a card, or a single element inside it, such as its image or a button.

<p align="center">
  <img src="../features/images/inspect-select-card.webp" alt="A whole product card outlined, 175 × 239" width="230">
  <img src="../features/images/inspect-select-image.webp" alt="The image inside a card outlined, 155 × 124" width="230">
  <img src="../features/images/inspect-select-button.webp" alt="The Invite now button outlined, 97 × 35" width="230">
</p>

Click the element to inspect it. While Inspect mode is on, hold **Shift** to scroll or tap the app as usual, and press **Esc** to stop.

## 3. Element details

Click an element and its details open beside the device preview.

<p align="center"><img src="../features/images/inspect-details-text.webp" alt="Details of a picked Text element: component chain, box model, source, render path and style" width="900"></p>

- **Component chain:** the components that lead to the element, ending with the one you picked. Click any of them to inspect it instead. A **+N** badge expands the library components folded inside
- **Box model:** size, margin, border and padding, plus the position on screen and the size in pixels
- **Source:** the file and line that rendered the element. Open it in your editor, or copy the location
- **Render path:** a short view of how your components reach the element
- **Style, Props and Image:** the element's current values ([section 5](#5-style-props-and-image))

## 4. Browse the elements

Switch from **Pick** to **Elements** to see your app's components as a tree, down to the screen in front. Use it when an element is hard to point at, or to see how components are nested.

<p align="center"><img src="../features/images/inspect-elements-tab.webp" alt="The Elements tab highlighted next to Pick" width="336"></p>

Click a component in the tree and it is outlined on the device preview. Its box model, source, render path, style and props open beside the tree, just as when you pick it on the screen.

<p align="center"><img src="../features/images/inspect-elements-card.webp" alt="ProductCard selected in the element tree and its card outlined on the device" width="900"></p>

Expand a component to reach what is inside it, such as the image in a card.

<p align="center"><img src="../features/images/inspect-elements-image.webp" alt="FastImage selected in the element tree and the image outlined on the device" width="900"></p>

Components that are not currently visible are marked **off screen**. Use the refresh button above the tree to reload it.

## 5. Style, props and image

The tabs under the box model show the element's values. Filter them, or copy them with **Copy JSON**.

### Style

The styles applied to the element. Narrow them to layout, color, border or other.

<p align="center"><img src="../features/images/inspect-values-style.webp" alt="The Style tab listing the element's style values" width="520"></p>

### Props

The props the element received, including objects such as an image's source.

<p align="center"><img src="../features/images/inspect-values-props.webp" alt="The Props tab showing the image source object" width="520"></p>

You can also change these values: see [section 6](#6-edit-style-and-props-directly).

### Image

Images get an extra tab comparing the size on screen with the size of the file, along with the file size, the memory it takes when decoded and its URL. A file much larger than it is shown is marked in red.

<p align="center"><img src="../features/images/inspect-values-image.webp" alt="The Image tab: size on screen, file size in pixels and bytes, memory and URL" width="520"></p>

### Open the cached file

When the image is **Cached on disk**, click **Show in file browser** to open the file in your app's cache. **Show in Image audit** looks it up among the app's other images.

<p align="center"><img src="../features/images/inspect-values-cache.webp" alt="The Show in file browser button highlighted under the image URL" width="520"></p>

## 6. Edit style and props directly

Change a value and the app updates at once, with no code edit or rebuild. This is very useful in a design review: try a spacing, size or color while everyone is looking, and settle on the value before writing it into code.

1. Pick the element, then open **Style** or **Props**
2. Double-click a value, or click its pencil icon
3. Type the new value and press **Enter**. **Esc** drops the change. True/false values flip with one click, and colors have a color picker

Here `bottom` on a product image is changed from `0` to `50`:

<p align="center">
  <img src="../features/images/inspect-edit-before.webp" alt="The Cappuccino card before the change" width="230">
  <img src="../features/images/inspect-edit-after.webp" alt="The Cappuccino card after the change, with a shorter image" width="230">
</p>

<p align="center"><img src="../features/images/inspect-edit-style.webp" alt="The changed bottom value, the Put all back button and the updated card highlighted" width="900"></p>

A dot marks each value you changed. Use the undo icon on a row to restore that value, or **Put all back** to restore them all.

Changes are temporary and don't touch your source code. They last until the app reloads or the screen draws the element again.

**Read more:** [Sidekito window: device](../features/devtools-device.md#design-tools)

<!-- Add this tool's own screenshot and video here. Suggested files: ../features/images/inspect.webp and inspect.mp4 -->

[← All tools](../../README.md#nb-all)
