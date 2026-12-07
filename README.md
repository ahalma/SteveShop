# SteveShop

Prepare a photo of a painting for upload to online galleries. SteveShop crops the photo to the painting's
physical aspect ratio and resizes it to meet each gallery's minimum size.

**Use it:** https://ahalma.github.io/SteveShop/ (or open `index.html` directly from disk)

## How it works

1. Drop, paste (⌘V) or open a photo.
2. Enter the painting's width and height in cm. The photo is cropped to that ratio, centered by default.
   - Drag the crop to move it, drag a corner, scroll or pinch to resize it, double-click to reset.
3. Per gallery, download the result as JPEG (`<name>-<gallery>.jpg`) or copy it to the clipboard.
   On phones, Share saves it to your photos.

Output keeps the photo's resolution (long side capped at 4000 px). If the crop is below a gallery's minimum,
it is upscaled and a warning is shown.

| Gallery     | Minimum (short × long side) |
|-------------|-----------------------------|
| Saatchi Art | 1200 × 1500 px              |
| Singulart   | 1500 × 1500 px              |

Galleries, minimum sizes and upload links are defined in `GALLERIES` in `index.html`.

## Devalue

`devalue.html` (the **Devalue** link in the menu bar) sets every pixel of an image to the same value, so only
hue and chroma remain: useful for studying the colors of a painting apart from its values.

- **Value** (0–100) is the OKLab lightness given to every pixel. Colors that do not fit in sRGB at that
  lightness lose chroma, not lightness.
- **Hue stretch** (0–100) is a decorrelation stretch of the OKLab a/b channels, like DStretch: the principal
  color axes are equalized and amplified around the mean color, which spreads subtle hue differences apart.
- **Effect power** (0–100, default 100) mixes the original image (0) linearly with the result (100).
- Hold the image to see the original. Download saves `<name>-devalued.jpg` (long side up to 4000 px).

## Install as an app

Open the hosted page in Chrome or Edge and click the install icon in the address bar, or in Safari use
**File → Add to Dock**. The installed app works offline and can open images via "Open with".

## Files

- `index.html`: the whole app (HTML, CSS, JS), no dependencies or build step
- `devalue.html`: the Devalue tool, also self-contained
- `manifest.webmanifest`, `sw.js`, `icons/`: only needed for installing as an app and offline use
