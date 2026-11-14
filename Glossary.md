| Term | Meaning |
|---|---|
| Alpha | A value per pixel for transparency. 255 is fully opaque |
| APP0 | A JPEG segment that holds the JFIF identification and version |
| Big-endian | The biggest byte is stored first. Also called network byte order |
| Bit depth | Number of bits for each colour value. PNG often uses 8 |
| Chunk | One block of a PNG file: length, type, data and CRC |
| Chroma subsampling | Storing colour at a lower resolution than brightness. 4:2:0 means half the width and half the height |
| Clear code | An LZW code that tells the decoder to reset its table |
| Colour table | The list of colours a GIF frame uses. Also called a palette |
| CRC | Cyclic redundancy check. A check value that detects damaged bytes |
| DCT | Discrete cosine transform. Rewrites an 8x8 block as 64 numbers that run from smooth to fine |
| DEFLATE | The compression method inside zlib and ZIP. LZ77 plus Huffman coding |
| DHT | A JPEG segment that holds a Huffman table |
| DQT | A JPEG segment that holds a quantization table |
| EOI | End of image. The JPEG marker `FF D9` |
| Header | The part of a file that describes the image before the pixel data |
| Huffman coding | Short codes for common values and long codes for rare ones |
| IDAT | The PNG chunk that holds the compressed pixels |
| IEND | The last PNG chunk. It has no data |
| IHDR | The first PNG chunk. It holds width, height, bit depth and colour type |
| Interlacing | Storing an image in several passes so a rough picture appears early |
| JFIF | JPEG File Interchange Format. A file convention that most JPEG files follow |
| Little-endian | The smallest byte is stored first |
| Lossless | The decoder gets back exactly the original pixels |
| Lossy | Some information is thrown away to make the file smaller |
| LZ77 | Replaces a repeated run of bytes with a pointer to an earlier copy |
| LZW | A compression method that builds a table of byte sequences while encoding |
| Magic bytes | The first bytes of a file, used to recognise its format |
| Marker | A JPEG code that starts with `FF` and starts a segment |
| Palette | A table of colours that pixels point to by index |
| Quantization | Dividing the DCT numbers by a table and rounding. This is where JPEG loses detail |
| RGB, RGBA | Red, green and blue values, with alpha added in RGBA |
| SOF0 | The JPEG frame header. It holds size, precision and components |
| SOI | Start of image. The JPEG marker `FF D8` |
| SOS | Start of scan. The JPEG marker after which the compressed data begins |
| Sub-block | A GIF data block with a length byte and up to 255 data bytes |
| Trailer | The last byte of a GIF file, `3B` |
| YCbCr | Brightness (Y) and two colour differences (Cb and Cr). JPEG converts RGB to this first |
| zlib | A wrapper format around DEFLATE with a 2 byte header and a 4 byte check value |
| Zigzag order | The order JPEG uses to list the 64 values of a block, from low to high detail |
