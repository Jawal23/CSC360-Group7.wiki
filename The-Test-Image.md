# The test image

All three sample files are made from the same image, called T16, so their sizes can be compared fairly. It is built by `TestImage` in `src/imgformats/`.

## Definition

| Property | Value |
|---|---|
| Size | 16 x 16 pixels, 256 pixels in total |
| Red | `x * 17`, from 0 on the left to 255 on the right |
| Green | `y * 17`, from 0 at the top to 255 at the bottom |
| Blue | 128 everywhere |
| Alpha | 255 everywhere, fully opaque |
| Distinct colours | 256 (counted by `FoundationsDemo`) |

Because it has exactly 256 colours, it fits a GIF palette without any reduction.

## Raw size

| Layout | Bytes per pixel | Size |
|---|---|---|
| RGB | 3 | 768 bytes |
| RGBA | 4 | 1,024 bytes |

## One pixel and one row

The pixel at x = 5, y = 3 starts at index (3 * 16 + 5) * 3 = 159 in the RGB array. Its three bytes are `55 33 80`, which is R = 85, G = 51, B = 128.

The first 4 pixels of row 1 as RGBA bytes, as printed by `PngFilterDemo`:

```
00 11 80 FF  11 11 80 FF  22 11 80 FF  33 11 80 FF
```

Red climbs `00 11 22 33` along the row. Green stays `11`, blue stays `80` and alpha stays `FF`.

## Two versions of the image

| Version | Used for |
|---|---|
| `t16()` with an alpha channel | The PNG, which stores RGBA |
| `t16Rgb()` without alpha | The JPEG and the GIF, because the Java writers for those formats need an RGB image |

## The sample files

| File | Size |
|---|---|
| `samples/png/t16.png` | 352 bytes |
| `samples/jpeg/t16.jpg` | 659 bytes |
| `samples/gif/t16.gif` | 1,087 bytes |

Continue to [PNG](PNG), [JPEG](JPEG) or [GIF](GIF)
