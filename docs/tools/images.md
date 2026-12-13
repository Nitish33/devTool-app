# Images

Image optimizer for React Native projects.

Find the heavy images in your app, make the missing 1x and 2x files, and shrink them, without leaving Sidekito.

---

## 1. See your images

Open **Sidekito → App → Images** with your app running. Every image your code imports is listed with its folder, size and the sizes it has: **1x**, **2x** and **3x**.

<p align="center"><img src="../features/images/images.webp" alt="The Images tool listing the app's images, with the sidebar entry, the filter and sort controls and Scan again highlighted" width="900"></p>

- Filter by name or folder
- Sort by date added, file size or name. **File size** is the quickest way to find the heavy ones
- **Only those not converted yet** hides the images you've already done
- **NEW** marks images added in the last two weeks that you haven't converted yet
- **Scan again** after you add an image

## 2. Make 1x, 2x and 3x

React Native picks the file that fits the screen, so a smaller phone doesn't have to load your biggest image. Click an image and Sidekito makes the sizes you're missing from the large one.

<p align="center"><img src="../features/images/images-variants.webp" alt="The 3x file and the 1x and 2x made from it, with their sizes, and the size choice and save button highlighted" width="460"></p>

1. Check each one: its pixels, its file size and how much smaller it is
2. Choose what your file is under **Take the file as**: **3x** or **2x**
3. Click **Rename to …@3x.png and save the 1x and 2x**

Nothing is saved until you click. Your `require('./avatar.png')` keeps working.

> [!WARNING]
> React Native shows an image at its size divided by its scale. An image with no `width` and `height` set will look smaller once it's treated as 3x.

## 3. Compress an image

Click **Compress image** and move the **Quality** slider. The new file size shows at the top, and you can drag across the picture to compare it with the original.

<p align="center"><img src="../features/images/images-compress.webp" alt="The compare view at quality 45, with the quality slider, the size saved, the compare choices and Save highlighted" width="900"></p>

- **Slide** drags a line between the two, **Flip** switches from one to the other
- **Real pixels** shows it at full size, where flaws are easy to spot
- Look closely at soft gradients. In the picture above, quality 45 saves 83% but leaves stripes in the background
- For a PNG, **90 and above** changes no pixels. **85 and below** cuts it to 256 colours, which saves much more

Happy with it? Click **Save and replace the file**. Changed your mind? **Undo** puts the original back.

[← All tools](../../README.md#nb-all)
