## Behind the Scenes: *GETTING AND MAKING BMG ASSETS*

BMG, since the very first build specialized in creating high-resolution images, which made it distinct, but also hard to maintain.

Every single asset for the Brawl Stars preset was traced and recreated. Here's the process of how I work on BMG, how I get, make and define the assets.

### 🞜 STEP 1: *Getting the original tiles*.

The tiles are taken from the Brawl Stars APK file. The app is extracted into folders and 2 files are copied.
The most important files for tracing and getting the assets are:
* `assets/sc/level.sc`
* `assets/sc/level_tex.sc`

Using my own tool (SCB) I extract every single image in those 2 files.

<img src="https://i.imgur.com/ojRWGis.png" height="400" />

This really helps as every single tile relatively uses the same scaling. So I don't have to worry about resizing post-tracing.

### 🞜 STEP 2: *Setting it up*.

As easy as it would be to just use the PNG files from my tool, they're not vector, so they have strict limits for the size they support so that they still look good.

To make them vector I trace them using a free program called [Inkscape](https://inkscape.org). (I have a love-hate relationship with this program... I love how powerful it can be, but I hate how buggy it sometimes is)

To trace, I first import the image in and pick the `Blocky` rendering mode. This will not interpolate between the pixels of the image, which is what I want for best precision.

<img src="https://i.imgur.com/X4BTnxp.png" />

This is the comparison between `Smooth` and `Blocky`:

<img src="https://i.imgur.com/pFSUVpB.png" width="350" />

Once I have every single asset imported the next step becomes...

### 🞜 STEP 3: *Making it vector*.

I turn on the grid on Inkscape and make sure the imported image is aligned.

<img src="https://i.imgur.com/pYPUicO.png" width="200" />

Then comes the really complex step of placing shapes to match the image.

In order for me to see the shapes more clearly, I choose a color that's the furthest away from the image's color (you know, to get the biggest contrast).

<img src="https://i.imgur.com/mA5yR19.png" width="200" />

After that's done, then comes the long series of steps of using path maths (union, difference, intersection, exclusion, division) to create the final shapes that the asset will use. And, of course, coloring it all.

<img src="https://i.imgur.com/mA5yR19.png" width="150" />
<img src="https://i.imgur.com/mA5yR19.png" width="150" />