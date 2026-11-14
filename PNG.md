# PNG

PNG (Portable Network Graphics) stores an image without losing any detail. A file is an 8 byte signature followed by a list of chunks. The pixel rows are filtered, compressed with zlib and stored in IDAT chunks. Full report: [research/02-png.md](https://github.com/Jawal23/CSC360-Group7/blob/main/research/02-png.md)

## Our sample file

`samples/png/t16.png` is 352 bytes. It has three chunks, in this order: IHDR, IDAT, IEND. ImageIO added no optional chunks.

| Offset | Size | Part | Bytes and meaning |
|---|---|---|---|
| `0x00` (0) | 8 | Signature | `89 50 4E 47 0D 0A 1A 0A` |
| `0x08` (8) | 25 | IHDR chunk | length `00 00 00 0D`, type IHDR, 13 data bytes, CRC `1F F3 FF 61` |
| `0x21` (33) | 307 | IDAT chunk | length `00 00 01 27` (295), type IDAT, zlib data starting `78 5E`, CRC `50 03 2F 84` |
| `0x154` (340) | 12 | IEND chunk | length 0, type IEND, CRC `AE 42 60 82` |

## The signature

| Bytes | Job |
|---|---|
| `89` | Not a text character. Catches transfers that strip the top bit or treat the file as text |
| `50 4E 47` | The letters P, N, G |
| `0D 0A` | Carriage return and line feed. Catches a conversion of Windows line endings |
| `1A` | Stops the display on old DOS systems if the file is printed as text |
| `0A` | Line feed. Catches a conversion of Unix line endings |

## Chunks

Every chunk has the same four parts, so it takes 12 bytes plus the length of its data.

| Part | Size | Meaning |
|---|---|---|
| Length | 4 bytes | Number of bytes in the data part only |
| Type | 4 bytes | Four letters, for example IHDR |
| Data | Length bytes | The content |
| CRC | 4 bytes | Check value over the type and the data, not the length |

The critical chunks are IHDR (image header), IDAT (image data) and IEND (image end). A type that starts with a capital letter is critical. A PLTE chunk holds a palette and is only needed for palette images.

## IHDR field by field

| Offset | Size | Field | Bytes | Meaning |
|---|---|---|---|---|
| `0x10` | 4 | Width | `00 00 00 10` | 16 pixels |
| `0x14` | 4 | Height | `00 00 00 10` | 16 pixels |
| `0x18` | 1 | Bit depth | `08` | 8 bits per sample |
| `0x19` | 1 | Colour type | `06` | RGB with alpha |
| `0x1A` | 1 | Compression | `00` | zlib with DEFLATE |
| `0x1B` | 1 | Filter method | `00` | the five standard row filters |
| `0x1C` | 1 | Interlace | `00` | no interlacing |

## Colour types

| Type | Meaning | Bytes per pixel at 8 bits |
|---|---|---|
| 0 | Grayscale | 1 |
| 2 | RGB | 3 |
| 3 | Palette | 1 |
| 4 | Grayscale with alpha | 2 |
| 6 | RGB with alpha | 4 |

Our file uses type 6, so every pixel is 4 bytes.

## How the pixels become bytes

1. Turn each pixel into bytes. In T16 that is red, green, blue and alpha.
2. Put a filter byte at the start of each row and rewrite the row with that filter.
3. Join all the rows into one stream.
4. Compress the stream with zlib, which uses DEFLATE.
5. Cut the compressed data into IDAT chunks and add the signature, IHDR and IEND.

One row is 16 pixels of 4 bytes plus 1 filter byte, which is 65 bytes. Sixteen rows give 1,040 bytes. The IDAT data is 295 bytes, and `PngDemo` inflates it back to 1,040 bytes.

## The five filters

Each row starts with a byte that names its filter. The filter replaces every byte with its difference from a guess, and the arithmetic wraps at 256.

| Byte | Name | Guess that is subtracted |
|---|---|---|
| 0 | None | Nothing |
| 1 | Sub | The byte one pixel to the left |
| 2 | Up | The byte above |
| 3 | Average | The average of left and above, rounded down |
| 4 | Paeth | Whichever of left, above and upper left is closest to left + above - upper left |

Output of `PngFilterDemo` on one grayscale row:

```
Row above    98 100 103 107 112 118
Current row  100 102 105 109 114 120
0 None       100 102 105 109 114 120
1 Sub        100 2 3 4 5 6
2 Up         2 2 2 2 2 2
3 Average    51 2 3 3 4 4
4 Paeth      2 2 2 2 2 2
```

The filter does not make the data smaller. It turns smooth areas into small repeating numbers that DEFLATE compresses well. In our file all 16 rows start with `00`, so ImageIO used None everywhere and DEFLATE did all the compression.

## Compression

DEFLATE is from the same family as ZIP. LZ77 replaces a repeated run of bytes with a short pointer, and Huffman coding gives short codes to common values. Nothing is thrown away. A zlib stream adds 2 header bytes (`78 5E` here) and a 4 byte check value that is not the PNG CRC. A decoder joins the data of all IDAT chunks before inflating.

## The CRC

| Chunk | Stored CRC | CRC of type and data | CRC of length, type and data |
|---|---|---|---|
| IHDR | `1F F3 FF 61` | match | no match |
| IDAT | `50 03 2F 84` | match | no match |
| IEND | `AE 42 60 82` | match | no match |

The CRC covers the type and the data. The length field is left out.

## Transparency and interlacing

Alpha exists only in colour types 4 and 6. An RGBA image has one more byte per pixel than RGB, which is a third more raw data. The interlace byte in IHDR is 0 for no interlacing or 1 for Adam7, which stores the image in seven passes. Our file uses 0.

## Strengths and weaknesses

| Strengths | Weaknesses |
|---|---|
| Exact pixels | Photos are usually much bigger than a JPEG |
| Transparency | The basic format holds one image, so no animation |
| 8 or 16 bits per sample | |
| Each chunk has a CRC, so damage is easy to detect | |

Use PNG for screenshots, logos, diagrams and anything that needs sharp edges, transparency or exact pixels.

Continue to [JPEG](JPEG)
