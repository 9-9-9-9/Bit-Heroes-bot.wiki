This bot use one code but works across platforms like Windows, Linux ([and maybe MacOS](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Notes-for-MacOS-users)), here is why:
___
Original issue:
- This bot uses pixel color and image detection from screen to make logic
- Detect pixel color and image from screen usually won't works because the `Gamma Correction` issue. For example on Linux the green color show as 138,232,67 (RGB) but on Windows it may display as 100,240,50
___
Resolve:
- Use images with 3 kinds of custom format
  - Same Pix image which was extracted from 2 images and only keep pixels which exists on both source images
    - Pixels with RGB = 0xFFFFFF (white) are treated as transparent color and any color match this
    - Other pixels with RGB != 0xFFFFFF must be matched
  - Keep Pix image which was extracted from a image with only RGB colors from another source image are kept
    - Pixels with RGB = 0xFFFFFF (white) are treated as transparent color and any color match this
    - Other pixels with RGB != 0xFFFFFF must be matched
  - Matrix image image which was extracted from image with only specified RGB colors are kept
    - Pixels with RGB = 0xFFFFFF (white) are treated as transparent color and any color match this
    - The provided RGB colors must be match
    - Other pixels with RGB != 0xFFFFFF and provided RGB will match any pixels with RGB different with provided RGB
- Basically, the images contain only black and similar to black colors which doesn't faced with the `Gamma Correction` issue and will match cross platforms
- Use hard-coded coordinate to detect image on a small screen rectangle with good performance and click <= this is why you have to configure `screen.offset.x` and `screen.offset.y` on user-config.properties file [as described where](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Basic-setup)

For example:
- Same Pix:
  - ReRun button on normal state: ![ReRun button on normal state](https://drive.google.com/uc?export=view&id=1s4Hzv_kyWvOmgvaodHOejEZlcEEu8de7)
  - ReRun button on highlight state: ![ReRun button on highlight state](https://drive.google.com/uc?export=view&id=1yEjaI2Qt5-gogp1W7geETb8v2OzwLFed)
  - Output: ![Same Pix result of ReRun button](https://drive.google.com/uc?export=view&id=1v2zXaLgj4_8mqyedN-ix913gdNT2Q-N3)
- Keep Pix:
  - Source image (to get RGB colors to keep): ![source pixels](https://drive.google.com/uc?export=view&id=1v2zXaLgj4_8mqyedN-ix913gdNT2Q-N3)
  - Image to process: ![catch button](https://drive.google.com/uc?export=view&id=1b3tTQxKb-UjvDTAWSgiKC6IVDqeOGXJp)
  - Output: ![Keep Pix result of Catch button](https://drive.google.com/uc?export=view&id=1P1d_IW2G5XF9WlRnQpC8Qf2dIk4L7QTt)
- Matrix:
  - Color to keep: 0x000000 (black)
  - Source image (to process): ![source RGB colors](https://drive.google.com/uc?export=view&id=1uY2bc1THdVA0Hk3tHAVub3itTwLW-rRz)
  - Output: ![extract matrix result of the right arrow button when talk](https://drive.google.com/uc?export=view&id=1Z5X1D6rXoc-4JJ4izL_1QczyxygpL_10)
  - Note: the red color pixels on result image are filled manually, used to match any pixels which has RGB color different than source color 0x000000 and the transparent color 0xFFFFFF (treated as)