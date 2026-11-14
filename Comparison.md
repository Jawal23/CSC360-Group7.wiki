All three sample files come from the same 16 x 16 image, so the sizes can be compared. Raw RGB is 768 bytes. The full version is [research/05-comparison.md](https://github.com/Jawal23/CSC360-Group7/blob/main/research/05-comparison.md).

## Side by side

| | PNG | JPEG | GIF |
|---|---|---|---|
| Main use | Screenshots, logos, exact pixels | Photographs | Icons, flat graphics, short animations |
| Compression | Row filters, then DEFLATE | DCT, quantization, Huffman coding | LZW on palette indices |
| Lossless or lossy | Lossless | Lossy | LZW is lossless, but the 256 colour limit can lose colour |
| Colour depth | 8 or 16 bits per sample, palette optional | 8 bits per sample, 3 components | Palette of up to 256 colours per frame |
| Transparency | Alpha channel in colour types 4 and 6 | None | One transparent colour, on or off |
| Animation | Not in the basic format | None | Yes, several frames in one file |
| Byte order | Big-endian | Big-endian lengths | Little-endian sizes |
| Magic bytes | `89 50 4E 47 0D 0A 1A 0A` | `FF D8 FF` | `47 49 46 38 39 61` |
| Size of T16 | 352 bytes | 659 bytes | 1,087 bytes |
| Compared with raw 768 bytes | 0.46 | 0.86 | 1.42 |

The PNG stores an alpha channel, so it holds 1,024 bytes of raw data. The JPEG and GIF were made from the RGB version of the image. All three ratios use 768 bytes.

## Where the bytes go

| Format | Breakdown |
|---|---|
| PNG, 352 bytes | Signature 8, IHDR chunk 25, IDAT chunk 307, IEND chunk 12 |
| JPEG, 659 bytes | Compressed image data 34, markers headers and tables 625 |
| GIF, 1,087 bytes | Colour table 768, image data sub-blocks 294, everything else 25 |

The JPEG tables are two DQT segments of 69 bytes each and four DHT segments of 33, 183, 33 and 183 bytes. The GIF colour table has 256 entries of 3 bytes, so it equals the raw RGB size on its own. In T16 the blue value is always 128 and alpha is always 255, which suits DEFLATE.

T16 is a very small image, so these numbers do not show how the formats behave on a photograph. We did not measure a photograph.

## When to use which

| Need | Format |
|---|---|
| Sharp edges, exact pixels or smooth transparency | PNG |
| A photograph and a small file | JPEG |
| An icon, pixel art or a short animation | GIF |
| More than 256 colours or partial transparency | PNG instead of GIF |
