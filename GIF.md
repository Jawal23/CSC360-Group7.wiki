GIF (Graphics Interchange Format) holds pictures with at most 256 colours per frame. Each frame picks its colours from a small palette, and the stream of palette indices is packed with LZW compression. GIF is lossless over the indices it stores, but cutting a photo down to 256 colours first is lossy. Full report: [research/04-gif.md](https://github.com/Jawal23/CSC360-Group7/blob/main/research/04-gif.md)

## Our sample file

`samples/gif/t16.gif` is 1,087 bytes. It is a short header followed by blocks, read in order until a one byte trailer ends the file.

| Offset | Size | Part | Bytes and meaning |
|---|---|---|---|
| `0x00` (0) | 6 | Header | `47 49 46 38 39 61`, the letters GIF89a |
| `0x06` (6) | 7 | Logical screen descriptor | `10 00 10 00 F7 00 00` |
| `0x0D` (13) | 768 | Global colour table | 256 entries of 3 bytes |
| `0x30D` (781) | 10 | Image descriptor | `2C 00 00 00 00 10 00 10 00 47` |
| `0x317` (791) | 1 | LZW minimum code size | `08` |
| `0x318` (792) | 294 | Image data sub-blocks | 2 sub-blocks, 291 compressed bytes, ended by `00` |
| `0x43E` (1086) | 1 | Trailer | `3B` |

ImageIO wrote no extension blocks for this file.

## Little-endian sizes

GIF stores 16 bit numbers with the smallest byte first. The width 16 is `10 00` and the height 16 is `10 00`. PNG and JPEG use big-endian, so the same number would be `00 10` in a JPEG.

## The logical screen descriptor

| Bytes | Field | Meaning |
|---|---|---|
| `10 00` | Width | 16, little-endian |
| `10 00` | Height | 16, little-endian |
| `F7` | Packed byte | Global colour table present, table size field 7 which means 2^(7+1) = 256 entries |
| `00` | Background colour index | 0 |
| `00` | Pixel aspect ratio | 0 |

The colour table size is 3 * 256 = 768 bytes, which equals the raw RGB size of the whole image.

## The image descriptor

The block starts with `2C`. After it come the left and top position (both 0), then width 16 and height 16 as little-endian numbers, and a packed byte `47`. Bit 7 of that byte is 0, so the frame has no local colour table. Bit 6 is 1, so the frame is interlaced. We checked this against the metadata ImageIO reports for the file.

## Data sub-blocks

The compressed bytes are stored as sub-blocks. Each one starts with a length byte and holds up to 255 data bytes. A sub-block of length 0 ends the data. Ours has a first sub-block of 255 bytes (`FF`), a second one of 36 bytes, and the closing `00`.

## How the pixels become bytes

1. Reduce the colours to at most 256 and store them in the colour table. T16 has exactly 256 colours, so nothing is lost here.
2. Replace each pixel with the index of its colour in the table.
3. LZW encode the index stream. The code size starts at the minimum code size plus 1 and grows as the table fills, up to 12 bits. Two codes are reserved at the start: a clear code and an end code.
4. Pack the codes into bytes starting from the least significant bit.
5. Cut the bytes into sub-blocks of up to 255 bytes.
6. Write `3B` as the last byte.

## LZW on a small example

`GifLzwDemo` encodes the indices `1 0 1 0 1 0 2 1 0 2 1 0 2` with a minimum code size of 2.

| Step | Current | Emit | New table entry | Code size |
|---|---|---|---|---|
| init | none | 4 | none | 3 (clear code) |
| 1 | 1 | 1 | 1,0 = 6 | 3 |
| 2 | 0 | 0 | 0,1 = 7 | 3 |
| 3 | 1,0 | 6 | 1,0,1 = 8 | 4 |
| 4 | 1,0 | 6 | 1,0,2 = 9 | 4 |
| 5 | 2 | 2 | 2,1 = 10 | 4 |
| 6 | 1,0,2 | 9 | 1,0,2,1 = 11 | 4 |
| flush | 1,0,2 | 9 | none | 4 |
| end | none | 5 | none | 4 (end code) |

The emitted codes are `4, 1, 0, 6, 6, 2, 9, 9, 5`. Decoding them gives back the original indices, and the program prints `Round trip OK: true`. The decoder builds the same table with the same rule, so the table is never stored in the file.

## Transparency and animation

Transparency is on or off. A frame can mark one palette index as transparent, but there is no partial transparency. Animation puts several frames in one file, with a Graphic Control Extension (`21 F9`) for each frame's delay and a NETSCAPE block for looping. Our sample has one frame and no extensions.

## Strengths and weaknesses

| Strengths | Weaknesses |
|---|---|
| Small and simple, supported everywhere | At most 256 colours per frame |
| Transparency and animation in one file | No partial transparency |
| LZW suits flat graphics with runs of one colour | The colour table costs real bytes, 768 here |

Use GIF for icons, pixel art, line drawings and short animations.

Continue to [Comparison](Comparison)
