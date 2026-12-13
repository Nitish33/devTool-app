# File browser

File browser for React Native apps.

Look through the files of the app you are developing, right on the simulator: preview them, copy them out, or put new ones in.

## 1. Open the File browser

Click **File browser** under **App** in the sidebar.

<p align="center"><img src="../features/images/file-browser-open-sidebar.webp" alt="File browser highlighted under App in the sidebar" width="220"></p>

It opens the app that is running in a development build (Metro tells it which one). You don't need Metro to browse: without it, the app you looked at last opens, or you pick one from the installed apps. The files are read directly from the simulator.

## 2. Browse and sort

Open folders in the tree on the left. Image files show a thumbnail, even cached images that have no file extension. Click a file to see it on the right.

<p align="center"><img src="../features/images/file-browser-browse.webp" alt="The app's folders with thumbnails of cached images, and one image previewed" width="900"></p>

- **Your app** shows what the app made, without the system's own files. **Everything** shows every file in the folder
- **Search files** finds a file by name
- A cached file shown in **amber** is more than a week old, so it may be out of date

To change the order, choose **Name**, **Date modified** or **Size**. The arrow beside it switches between ascending and descending. A folder shows the total size of its files and the date the newest one changed, so sorting by size or date works for folders too.

<p align="center"><img src="../features/images/file-browser-sort.webp" alt="The sort menu highlighted, with Name, Date modified and Size" width="785"></p>

## 3. See what is changing in your files

The File browser remembers how the files were when you opened it, and marks what the app has written since. Use your app, then refresh the tree to see what it did.

<p align="center"><img src="../features/images/file-browser-changes.webp" alt="The tree with a +6.2 MB growth figure and new tags highlighted" width="340"></p>

- A **new** tag marks a file or folder that wasn't there before
- A figure such as **+6.2 MB** shows how much a folder or file has grown

To measure from this moment instead, for example just before trying a screen, click **Start monitoring**. It clears the changes so far and watches from now.

<p align="center"><img src="../features/images/file-browser-monitor.webp" alt="The Start monitoring button highlighted" width="593"></p>

**Changes** in the same toolbar lists what was added, changed or removed, and updates every few seconds while it is open.

## 4. Manage files

Pick a file or folder and its actions appear above the preview.

<p align="center"><img src="../features/images/file-browser-actions.webp" alt="The Pull, Rename, Delete, copy path and Reveal in Finder buttons highlighted above an image preview" width="424"></p>

- **Pull** copies it to a folder you choose on your Mac
- **Rename** gives it a new name
- **Delete** removes it from the app
- The copy icon copies its path, and **Reveal in Finder** shows it in Finder

### Add files and folders

Select a folder, then click **Push** to send files from your Mac into it, or **New folder** to make one inside it. You can also drop files on the window.

<p align="center"><img src="../features/images/file-browser-add.webp" alt="The Push and New folder buttons highlighted in the toolbar" width="768"></p>

### Rename

Click **Rename**, type the new name and confirm.

<p align="center"><img src="../features/images/file-browser-rename.webp" alt="The Rename dialog with a new name typed in" width="405"></p>

### Delete

Click **Delete** and confirm. **This cannot be undone**, so pull the file first if you want to keep a copy.

<p align="center"><img src="../features/images/file-browser-delete.webp" alt="The confirmation asking whether to delete the file from the app" width="405"></p>

The tree updates at once. Folders that lost files show how much smaller they are, such as **−66.5 KB**.

<p align="center"><img src="../features/images/file-browser-deleted.webp" alt="The tree after deleting a file, with the −66.5 KB figures highlighted" width="636"></p>

**Read more:** [Sidekito window: your app](../features/devtools-app.md#file-browser)

<!-- Add this tool's own screenshot and video here. Suggested files: ../features/images/file-browser.webp and file-browser.mp4 -->

[← All tools](../../README.md#nb-all)
