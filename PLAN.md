# Image resize tool: SteveShop

Preparing a photo of a painting, for uploading it to online galleries like singulart, saachi takes time. There are aspect ratios and minimum dimensions to match.

1. It asks for an image of a painting (dropzone, paste image, file input).
2. It shows a small version of the image with original size and asks for the physical dimensions in cm. There is a name input, by default derived from the file name. It acts as the basis for downloads.
3. Per gallery, it resizes the image under the constraints and lets you copy or download the image (include the gallery name in the filename). The image is fit to the ratio of the physical dims, respecting the minimum size in px.

# Implementation

I want to make a dependency free, pure html+css+js single page app.
Clean up files that are not needed from boiler plate html5.
The app is used as local html page.
Make it look like a simple photoshop like app.
I put image.js here with useful functions.


## Galleries
A gallery is a domain object. It has a name and a links to the upload pages. The minimum sizes are hard coded.

Saachi:
min size: 1200 x 1500;

Singulart
min size: 1500 x 1500
