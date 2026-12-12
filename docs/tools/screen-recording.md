# Screen recording

Capture what happened and share it.

<p align="center"><img src="../features/images/recording.webp" alt="The Recording and screenshots tool with saved files" width="900"></p>

## 1. Record

Click the video button at the top of **Dev tools**, and click it again to stop. The path of the video is copied to your clipboard.

In **Recording & screenshots** you can choose what goes into it:

- **Show touches** as markers in the video, in a colour you pick
- **Capture logs** alongside it, or only the JavaScript logs for React Native
- **Shrink** simulator videos to a much smaller file
- **Auto-delete** old recordings after a while, or never

Showing touches and shrinking need ffmpeg (`brew install ffmpeg`).

## 2. Find it later

Open **Recording & screenshots** under **Device** in the sidebar, then **Recording**. Each saved recording has buttons to play it, review it, copy its path, show it in Finder or delete it.

## Review a recording

Turn a recording into a precise bug report.

<p align="center"><img src="../features/images/recording-review.webp" alt="The recording review with the frame strip, trim bar and pinned moments" width="900"></p>

1. **Find the moment:** move along the frame strip, or step frame by frame with **Shift** and the arrow keys
2. **Trim** to the part that matters
3. **Pin** a moment, add a short note, and mark it up if it helps
4. Share it:
   - **Copy for AI** saves the pinned frames, the trimmed clip and the logs around it, and copies a prompt that points to them
   - **A video for people** holds each pinned frame still, with your marks and notes

You can also copy a single frame as an image, or save the trimmed clip on its own.

[← All tools](../../README.md#nb-all)
