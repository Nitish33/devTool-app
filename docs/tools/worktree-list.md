# Worktree list

Git worktree list for React Native projects and any other repository.

All your worktrees in one window, grouped by project, so you can see where you left work.

<p align="center"><img src="../features/images/worktree-list.webp" alt="Two projects with their worktrees, each showing its branch, folder, size and Git status" width="720"></p>

## 1. Your worktrees

Open the **Worktree** tab. Each project lists its worktrees, and every row shows:

- the **branch** name, with its folder under it
- a **main** tag on the project's main worktree
- the **size** it takes on disk

## 2. Read the status

The right side of each row tells you what is left to do.

<p align="center"><img src="../features/images/worktree-status.webp" alt="Four worktree rows with their status chips highlighted" width="720"></p>

| Chip | Means |
| --- | --- |
| **✓ clean** | No uncommitted changes |
| **↑ 7** | Commits to push |
| **↓ 3** | Commits to pull |
| **+8** | Staged files |
| **~2** | Changed or new files, not staged |
| **⚠ 1** | Files with conflicts |
| **local** | The branch hasn't been pushed yet |

Hover a chip to see it in words. Status doesn't update on its own, so click the refresh button at the top to reload it.

## 3. Act on a worktree

Point at a row and its buttons take the place of the status chips.

<p align="center"><img src="../features/images/worktree-actions.webp" alt="A worktree row with its buttons highlighted" width="720"></p>

From left to right:

| Button | Does |
| --- | --- |
| **Run** | Starts the project's `start` script in a Terminal tab |
| **Xcode** | Opens the iOS project |
| **Android Studio** | Opens the Android project |
| **Gear** | Launch settings: change what the three buttons above do |
| **Terminal** | Opens a terminal in the worktree |
| **Folder** | Shows the folder in Finder |
| **···** | Edit or delete the worktree |

Xcode and Android Studio appear only when the project has an iOS or Android folder.

To open a worktree in your editor, click its row.

## 4. Create a worktree

Click the new worktree button next to the project's name.

<p align="center"><img src="../features/images/worktree-new-button.webp" alt="The new worktree button highlighted next to the project name" width="720"></p>

Fill in the form and click **Create**.

<p align="center"><img src="../features/images/worktree-new-form.webp" alt="The New Worktree form" width="480"></p>

- **Base Branch:** the branch to start from. Keep **Fetch before create** on to start from the latest code
- **Issue Number:** also used as the branch name, until you type a different one
- **New Branch Name** and, if you like, a **Description**
- **Worktree Path:** filled in for you
- **Open in VS Code after creation:** opens your editor as soon as it's ready

> [!TIP]
> Copied text like `[ABC-123] Add a basket badge`? Press **⌘V** over the window and the form opens with the issue number and description filled in.

## 5. Launch settings

Some projects need setting up before they start, such as the right Node version. Set it once: point at a worktree and click the **gear**.

<p align="center"><img src="../features/images/worktree-launch-settings.webp" alt="The Launch settings page of a worktree" width="600"></p>

- **Before launching:** commands that run first, one per line, such as `nvm use 22`
- **Start**, **Android Studio** and **Xcode:** replace what each button does
- **Metro port:** choose a fixed port. Otherwise it's 8081, or the next free one

Leave a field empty to use the project's setting. **Use default** clears one field, and **Reset all** clears the page.

[← All tools](../../README.md#nb-all)
