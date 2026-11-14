## General

### How does a program know which format a file is?
It reads the first bytes, which are called magic bytes. The file extension is only a hint. `ComparisonDemo` names each sample from its first bytes and ignores the extension.

### Why do three formats exist?
They suit different jobs. JPEG throws away detail the eye misses, so it suits photographs. PNG keeps every pixel and supports alpha, so it suits graphics and screenshots. GIF uses a 256 colour palette and can hold several frames, so it is still used for simple animation.

### If I rename a PNG to `.jpg`, does it become a JPEG?
No. The bytes do not change, so it is still a PNG. A decoder that checks the signature still reads it as a PNG. To convert, a program has to decode the pixels and encode them again.

### Why is the PNG smaller than raw RGB but the GIF bigger?
The PNG compresses 1,040 bytes of filtered rows to 295 bytes of data. The GIF has a colour table of 768 bytes, which equals the raw RGB size by itself, plus 294 bytes of image data.

### Why is the JPEG 659 bytes for such a small image?
Only 34 bytes are image data. The other 625 bytes are markers, headers and tables, and every JPEG file carries its tables.

### Do all Java builds write the same PNG?
No. On another Java build the same program wrote a 540 byte file instead of 352 bytes. Only the compressed data differs.

## PNG

### Does the filter byte compress anything?
No. The filter changes the values but not the number of bytes. It makes smooth areas into small repeating numbers, and DEFLATE does the compressing. In our file every row uses filter None.

### What does the CRC cover?
The chunk type and the chunk data. The length field is not included.

### Why does the signature have 8 bytes?
Each byte catches a specific kind of damage, such as a transfer that strips the top bit or converts line endings.

### Why is the file bigger with an alpha channel?
Alpha adds one byte to every pixel, so RGBA has a third more raw data than RGB before compression.

## JPEG

### Where does JPEG lose information?
In chroma subsampling and in quantization, the divide and round step. The DCT only rewrites the numbers and can be undone.

### What does the quality setting change?
The quantization tables that are stored in the file. The quality number itself is not stored. The rule that turns a quality number into a table is a library convention, not part of the standard.

### Why does saving a JPEG again make it worse?
Each save quantizes again, and the detail removed earlier cannot come back.

### Can the length fields be read in either byte order?
No. JPEG is always big-endian, so `00 10` means 16.

## GIF

### Is GIF lossless?
LZW is lossless. The lossy step is reducing a photo to 256 colours before encoding. Our test image has exactly 256 colours, so nothing is lost for it.

### Why are GIF sizes little-endian when PNG and JPEG are big-endian?
Each specification chose its own order, and a reader has to follow each one. GIF89a stores 16 bit numbers with the smallest byte first, so the width 16 is `10 00`.

### How does LZW build its table without storing it?
The decoder follows the same rule as the encoder, so it rebuilds the same table while it decodes. `GifLzwDemo` shows the round trip.

### Does GIF support partial transparency?
No. A pixel is either fully transparent or fully opaque.

### What are data sub-blocks for?
They cut the compressed bytes into pieces of at most 255 bytes. Each piece starts with a length byte, and a length of 0 ends the data.
