# File format basics

The ideas every format page relies on. The full version is in [research/01-foundations.md](https://github.com/Jawal23/CSC360-Group7/blob/main/research/01-foundations.md).

## What an image file is

An image file is a list of bytes that follows a fixed plan. Most formats have three parts.

| Part | Job |
|---|---|
| Signature | A few bytes at the very start that name the format |
| Header | The facts a decoder needs first, such as width, height and colour type |
| Data | The pixels, almost always compressed |

Many formats also end with a marker or carry checksums so a decoder knows the file is complete.

## How a program finds the format

It reads the first bytes, not the file extension. These bytes are called magic bytes.

| Format | First bytes | In text |
|---|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` | the letters PNG inside a fixed 8 byte pattern |
| JPEG | `FF D8 FF` | start of image marker |
| GIF | `47 49 46 38 39 61` | the letters GIF89a (GIF87a for the older version) |

`ComparisonDemo` does this. It names each sample file from its first bytes and ignores the extension.

## A pixel in memory

With 8 bits per channel, one pixel takes 3 bytes in RGB and 4 bytes in RGBA. A decoder holds the image as one long byte array and finds a pixel with

```
index = (row * width + column) * bytesPerPixel
```

For our 16 x 16 test image that gives 768 bytes in RGB and 1,024 bytes in RGBA. These are the raw sizes that every compressed file is compared with.

## Byte order

A number that needs more than one byte can be stored with the biggest byte first (big-endian) or the smallest byte first (little-endian).

| Value | Big-endian | Little-endian |
|---|---|---|
| `0x12345678` as 32 bits | `12 34 56 78` | `78 56 34 12` |
| The width 16 as 16 bits | `00 10` | `10 00` |
| The width 16 as 32 bits | `00 00 00 10` | not used here |

PNG stores integers as 4 byte big-endian numbers, also called network byte order. JPEG stores segment lengths as 2 byte big-endian numbers. GIF stores width and height as 2 byte little-endian numbers.

## Lossless and lossy

A lossless format gives back exactly the pixels that went in. A lossy format throws information away to save space. Each format loses information in a specific step, or in none.

| Format | Where information is lost |
|---|---|
| PNG | Nowhere. Filtering and DEFLATE can both be undone. |
| JPEG | Quantization and chroma subsampling. The DCT itself can be undone. |
| GIF | LZW is lossless. Reducing a photo to 256 colours is the lossy step. |

## Where the compression comes from

| Idea | What it does | Used by |
|---|---|---|
| Filtering | Rewrites each row as differences from its neighbours | PNG |
| LZ77 | Replaces a repeated run of bytes with a pointer to an earlier copy | PNG, inside DEFLATE |
| Huffman coding | Gives short codes to common values and long codes to rare ones | PNG, JPEG |
| Palette | Replaces each colour with an index into a small table | GIF |
| LZW | Builds a table of byte sequences while encoding, so the table is never stored | GIF |
| DCT and quantization | Describes an 8x8 block by how smooth or fine it is, then rounds | JPEG |

Continue to [The test image](The-Test-Image)
