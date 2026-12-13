# Camera

Simulator camera for React Native apps: use a photo or video as the feed.

A simulator has no camera. Give it a picture or a video, and your app sees it as the real thing.

<p align="center"><img src="../features/images/camera-feed.webp" alt="An app's camera screen showing a forest video as the camera feed" width="280"></p>

<p align="center"><sub>A video of a forest, as the app's camera. <a href="../features/images/camera-injection.mp4">Watch a short demo</a></sub></p>

---

## 1. Open the camera

Click the **camera button** under the simulator, or open **Camera** under **Device** in the sidebar.

<table align="center">
<tr>
<td align="center" valign="middle"><img src="../features/images/camera-button.webp" alt="The camera button under the simulator, highlighted" width="330"></td>
<td align="center" valign="middle"><img src="../features/images/camera-sidebar.webp" alt="Camera highlighted in the sidebar" width="200"></td>
</tr>
<tr>
<td align="center"><sub>For a quick swap</sub></td>
<td align="center"><sub>To add your own files</sub></td>
</tr>
</table>

## 2. Pick a picture or a video

Press one, and your app sees it as its front and back camera. The app restarts the first time. After that, it changes at once.

<p align="center"><img src="../features/images/camera-picker.webp" alt="The camera popover with the saved pictures and video highlighted" width="380"></p>

To add your own, open the **Camera** tool. Drop an image or a video there, click to choose one, or paste an image with **⌘V**. It stays in **Saved pictures** for next time.

<p align="center"><img src="../features/images/camera-tool.webp" alt="The Camera tool with the drop area and saved pictures highlighted" width="720"></p>

- **Mirror** flips the picture, if it looks the wrong way round
- **Remove the camera** takes it away again

> [!NOTE]
> Only an app opened from Sidekito gets the camera. If you open it from the home screen, the camera is gone.

**On an Android emulator**, the picture goes on a wall in its virtual scene instead. Set the back camera to **Virtual Scene** in the emulator's settings, and the Camera tool explains how to walk up to it.

[← All tools](../../README.md#nb-all)
