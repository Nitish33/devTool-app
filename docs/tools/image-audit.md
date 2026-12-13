# Image audit

Image audit for React Native apps: find images that waste memory and data.

<p align="center"><img src="../features/images/image-audit-overview.webp" alt="The app on the left and its image audit on the right" width="900"></p>

## 1. Audit a screen

Click **Image audit** under **Performance** in the sidebar.

<p align="center"><img src="../features/images/image-audit-open-sidebar.webp" alt="Image audit highlighted under Performance in the sidebar" width="220"></p>

Open the screen you want to check in your app, then click **Audit this screen**.

<p align="center"><img src="../features/images/image-audit-start.webp" alt="The Audit this screen button highlighted" width="820"></p>

You get every image on that screen, with how much you could save at the top. Changed something? Click **Audit again**.

<p align="center"><img src="../features/images/image-audit-results.webp" alt="The audit results, with the totals highlighted above the list of images" width="820"></p>

To count repeated downloads too, open Image audit before you open the screen.

## 2. Read the results

The five numbers at the top tell you how much there is to fix.

<p align="center"><img src="../features/images/image-audit-totals.webp" alt="The totals: images on screen, with something to fix, memory and download size that could be saved, and repeated downloads" width="900"></p>

- **Images on screen:** how many images this screen has loaded, including ones further down a list
- **With something to fix:** how many of them have a problem, such as being too big or blurry
- **Memory that could be saved:** what you would free if each picture were only as big as it is shown
- **Download size that could be saved:** roughly how much less your users would download with right-sized pictures
- **Repeated downloads:** images fetched more than once instead of coming from the cache

### What each row says

<p align="center"><img src="../features/images/image-audit-row.webp" alt="One image in the list, with its sizes, memory and issue" width="900"></p>

From left to right:

- **Image:** a thumbnail, its name and the component that shows it
- **Picture:** the size of the file you loaded, here 720×720 px, 39 KB, JPG
- **View:** how big it is shown, 134×134 points, which on this phone needs only 403×403 px
- **Too big:** the picture is 1.8 times wider and taller than it needs to be
- **In memory:** it takes 2.0 MB, where 634 KB would do
- **Issues:** what to fix
- The target icon scrolls to the image in your app and outlines it

#### Why is a 39 KB file taking 2.0 MB?

39 KB is only the download. To draw a picture, the phone unpacks it, and every pixel takes 4 bytes. So what matters is the width and height, not the file size:

| Picture | Sum | In memory |
| --- | --- | --- |
| What you loaded | 720 × 720 × 4 bytes | 2.0 MB |
| What the screen needs | 403 × 403 × 4 bytes | 634 KB |

That is about 1.4 MB wasted on one small card. A list with dozens of them adds up, and can make scrolling slow or even crash the app on older phones. The fix is to ask your server or image CDN for a smaller picture.

## 3. Fix an image

Click a row to see everything about that image.

<p align="center"><img src="../features/images/image-audit-details.webp" alt="The details of one image, with Show in app, Open source and Show in file browser highlighted" width="900"></p>

The line at the top says what's wrong. Below it:

- **Source:** where the image came from
- **Picture, View, Needed, Memory:** the same numbers as the row. **cover** is its resize mode
- **Used in:** the components that show it, nearest first
- **Also:** whether the same image appears more than once on this screen
- **Address:** the image's link, with a button to copy it

Then act on it:

- **Show in app** scrolls to the image and outlines it
- **Open source** opens the code that shows it in your editor
- **Show in file browser** finds the saved file of the image

In this example the link ends in `w=720&h=720`, so asking for a smaller size fixes it. The image is shown twice, so use the size the bigger view needs.

**Read more:** [Sidekito window: debug and performance](../features/devtools-debug.md#image-audit)

<!-- Add this tool's own screenshot and video here. Suggested files: ../features/images/image-audit.webp and image-audit.mp4 -->

[← All tools](../../README.md#nb-all)
