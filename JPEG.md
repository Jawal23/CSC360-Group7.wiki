JPEG is the usual format for photographs. It keeps files small by throwing away fine detail that the eye barely notices, and that loss cannot be undone. JPEG itself is the compression method. Most `.jpg` files also follow JFIF, a file convention that adds a small APP0 header. Full report: [research/03-jpeg.md](https://github.com/Jawal23/CSC360-Group7/blob/main/research/03-jpeg.md)

## Our sample file

`samples/jpeg/t16.jpg` is 659 bytes. It is a list of segments, and every segment starts with a marker, which is the byte `FF` followed by a code byte.

| Offset | Size | Marker | Holds |
|---|---|---|---|
| `0x00` (0) | 2 | SOI `FF D8` | Start of image |
| `0x02` (2) | 18 | APP0 `FF E0` | JFIF header, version 1.02 |
| `0x14` (20) | 69 | DQT `FF DB` | Quantization table 0, for brightness |
| `0x59` (89) | 69 | DQT `FF DB` | Quantization table 1, for colour |
| `0x9E` (158) | 19 | SOF0 `FF C0` | Frame header: size, precision, components |
| `0xB1` (177) | 33 | DHT `FF C4` | Huffman table |
| `0xD2` (210) | 183 | DHT `FF C4` | Huffman table |
| `0x189` (393) | 33 | DHT `FF C4` | Huffman table |
| `0x1AA` (426) | 183 | DHT `FF C4` | Huffman table |
| `0x261` (609) | 14 | SOS `FF DA` | Start of scan |
| `0x26F` (623) | 34 | none | Compressed image data |
| `0x291` (657) | 2 | EOI `FF D9` | End of image |

Only 34 of the 659 bytes are image data. The other 625 bytes are markers, headers and tables. Every JPEG file carries its tables, so a tiny image pays for them in full.

## The length rule

After every marker except SOI and EOI comes a 2 byte length. It is big-endian and it counts its own 2 bytes but not the 2 marker bytes. A segment therefore takes length + 2 bytes on disk. For the first DQT the bytes are `FF DB 00 43`, so the length is 67 and the segment takes 69 bytes.

## Image properties from SOF0

The SOF0 segment is `FF C0 00 11 08 00 10 00 10 03` followed by 3 bytes per component.

| Bytes | Meaning |
|---|---|
| `08` | 8 bits per sample |
| `00 10` | Height 16, big-endian |
| `00 10` | Width 16, big-endian |
| `03` | 3 components: Y (brightness), Cb and Cr (colour) |
| `01 22 00` | Y, sampling 2 by 2, quantization table 0 |
| `02 11 01` | Cb, sampling 1 by 1, quantization table 1 |
| `03 11 01` | Cr, sampling 1 by 1, quantization table 1 |

The sampling byte packs two numbers into 4 bits each. Y has 2 and 2 and colour has 1 and 1, so colour is stored at half the width and half the height of brightness. This is called 4:2:0 subsampling, and the program reads it from the file instead of assuming it.

## Quantization tables

Each DQT holds 64 divisors. The file stores them in zigzag order and our program prints them as an 8x8 grid. Table 0 starts `8 6 5 8 12 20 26 31` along the top row. Table 1 starts `9 9 12 24 50 50 50 50`, and 51 of its 64 values are 50.

## How the pixels become bytes

1. Convert RGB to brightness (Y) and colour (Cb, Cr).
2. Store colour at lower resolution (4:2:0). Information is lost here.
3. Split the image into 8x8 blocks.
4. Apply the DCT to each block. This can be undone.
5. Divide by the quantization table and round. Information is lost here.
6. Pack the result into bits with Huffman coding.

The DCT only rewrites 64 pixel values as 64 numbers that describe the block from smooth to fine. The top-left number is the average level of the block. The divide and round stage is what throws data away.

## DCT and quantization on one block

`JpegDctDemo` runs our own DCT on the top-left 8x8 brightness block of T16. The first rows of the coefficients are:

```
  -484   -92     0   -10     0    -3     0    -1
  -182     1     1     0     0     0     0     0
```

After dividing by the quantization table and rounding:

| Quality | First row after rounding | Zeros out of 64 | Biggest pixel error after decoding |
|---|---|---|---|
| 75 | `-61 -15 0 -1 0 0 0 0` | 59 | 2 |
| 25 | `-15 -4 0 0 0 0 0 0` | 60 | 6 |

Lower quality means bigger divisors, so more values round to 0 and the decoded block moves further from the original. The quality number is not stored in the file. It only scales the table that is stored, and that scaling rule is a library convention, not part of the standard.

## Strengths and weaknesses

| Strengths | Weaknesses |
|---|---|
| Small files for photographs | Lossy, and saving again loses more |
| Adjustable quality | No transparency |
| Supported everywhere | Text and sharp edges get blurry blocks |

Use JPEG for photographs when a small file matters more than exact pixels.

## Scope

We read and label a real file and run the key step on one block. We did not write a JPEG decoder, and Huffman coding is explained in words only.

Continue to [GIF](GIF)
