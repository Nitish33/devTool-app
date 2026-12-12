# Screen recording

Capture what happened and share it.

<p align="center"><img src="../features/images/recording.webp" alt="The Recording and screenshots tool with saved files" width="900"></p>

## 1. Record

Click the video button at the top of **Dev tools** to start. While it records, the button turns into a red stop button with a timer. Click it again to stop.

<p align="center"><img src="../features/images/recording-button.webp" alt="The video button highlighted in the Dev tools toolbar" width="420"></p>

> [!TIP]
> **A ready-made prompt that points to the video is copied to your clipboard.**

## 2. Review a recording

When you stop, the review opens. If the video is all you need, paste the prompt into your AI chat and click **Close**.

<p align="center"><img src="../features/images/recording-review.webp" alt="The review after recording, with the trim strip, the pin and mark up buttons, Copy for AI and the video for people highlighted" width="900"></p>

To turn it into a precise bug report, pick out what matters and then copy it for your AI. Move through the recording with the **Left** and **Right** arrow keys, or frame by frame with **Shift**.

### Trim

Drag the yellow ends of the strip to keep only the part that matters. **Clear the trim** brings the whole recording back.

<p align="center"><img src="../features/images/recording-trim.webp" alt="The frame strip trimmed to the middle of the recording, showing 7.6 s kept of 17.5 s" width="900"></p>

### Pin a moment

Stop on the frame where the problem shows and click **Pin this moment**. It is added to **Pinned moments**, with a flag on the strip, and the button changes to **Unpin**.

<p align="center"><img src="../features/images/recording-pin.webp" alt="A pinned moment in the list, with the pin button and the flag on the strip highlighted" width="900"></p>

Click the **pencil** on the pinned moment to draw on its frame, and say what is wrong in the note.

<p align="center"><img src="../features/images/recording-pin-note.webp" alt="A box and an arrow drawn on the back button, with the note that the arrow icon should point down" width="900"></p>

Pin as many moments as you need, each with its own marks and note.

<p align="center"><img src="../features/images/recording-pins.webp" alt="Four pinned moments in the list and their flags on the strip" width="900"></p>

### Copy for AI

Click **Copy for AI**. The number next to it is how many moments you pinned.

<p align="center"><img src="../features/images/recording-copy-ai.webp" alt="The Copy for AI button showing 4 pinned moments" width="900"></p>

Paste into your AI chat. The prompt lists each moment with its note and frame, and points to the video and the logs:

```text
Please analyze this mobile app issue. I went through a screen recording and picked
the moments that matter. Each frame below is an image of the screen at that moment,
with my marks drawn on it where I made some.

Video recording: …/devtool-recordings/recording.mp4
App logs from around those moments: …/review/logs.txt
All app logs: …/devtool-recording-logs/recording.log

The moments, in the order they happened:
1. At 0:07.312 in the video: Arrow icon should point down
   Frame: …/review/01-at-0-07-312.png
2. At 0:09.821 in the video
   Frame: …/review/02-at-0-09-821.png
…

Look at each frame first, as it shows what I am pointing at, then use the video and
the logs around those times to find what went wrong. Summarize the likely root cause
and suggest concrete next debugging or fix steps.
```

### Send it to a person

Use **A video for people** and click **Make the video**. It saves the part you kept, holding each pinned frame still with your marks and notes. **Copy frame** copies a single picture.

## 3. Video settings

Open **Recording & screenshots** under **Device** in the sidebar, then **Recording**.

<p align="center"><img src="../features/images/recording-settings.webp" alt="The recording settings: touches, logs, shrinking, quality, frame rate, size, format and deleting old recordings" width="900"></p>

- **Show touches** adds tap and drag markers to the video, in the **Pointer color** you pick
- **Capture logs** saves the app's log next to each video. **JavaScript logs only** keeps just the React Native ones
- **Shrink simulator recordings** makes much smaller files. **Quality**, **Frame rate**, **Size** and **Format** control how
- **Delete old recordings** clears them after the time you choose

The review, touch markers and shrinking need ffmpeg (`brew install ffmpeg`). Without it, the recording just plays.

## 4. Find it later

Your recordings are listed under the settings, on the same tab.

<p align="center"><img src="../features/images/recording-saved.webp" alt="Saved recordings, with the buttons of one row highlighted" width="900"></p>

The buttons on each row play it, review it, copy its path, show it in Finder or delete it.

[← All tools](../../README.md#nb-all)
