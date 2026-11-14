# Image formats at byte level

![One 16 x 16 image saved as PNG, JPEG and GIF, with each file split into labelled parts](https://raw.githubusercontent.com/Jawal23/CSC360-Group7/main/docs/overview.png)

This wiki explains how PNG, JPEG and GIF files are built. We saved one 16 x 16 test image in each format and wrote Java programs that read the real bytes and label every part. The reports in the repo hold the full detail, and these pages give a faster way in.

## Start here

| If you want to | Go to |
|---|---|
| Understand files, pixels and byte order | [File format basics](File-Format-Basics) |
| See the image all three files are made from | [The test image](The-Test-Image) |
| Learn how one format works | [PNG](PNG), [JPEG](JPEG), [GIF](GIF) |
| See the three side by side | [Comparison](Comparison) |
| Build and run the code | [Getting started](Getting-Started) |
| Find out what each class does | [Code guide](Code-Guide) |
| Look up a term | [Glossary](Glossary) |
| Check a common question | [FAQ](FAQ) |

## Results at a glance

| | PNG | JPEG | GIF |
|---|---|---|---|
| Size of the test image | 352 bytes | 659 bytes | 1,087 bytes |
| First bytes | `89 50 4E 47 0D 0A 1A 0A` | `FF D8 FF E0` | `47 49 46 38 39 61` |
| Compression | Row filters, then DEFLATE | DCT, quantization, Huffman | LZW |
| Lossless | Yes | No | LZW yes, 256 colour limit no |
| Byte order | Big-endian | Big-endian | Little-endian |

Raw RGB for the same image is 768 bytes.

## Suggested reading order

1. [File format basics](File-Format-Basics) and [The test image](The-Test-Image)
2. [PNG](PNG), then [JPEG](JPEG), then [GIF](GIF)
3. [Comparison](Comparison)
4. [Getting started](Getting-Started) to run the programs yourself

## Project

CSC360 Computer Graphics and Digital Image Processing, Ahmedabad University, Monsoon 2026.

| Name | Part |
|---|---|
| Yug Bangoriya | PNG |
| Devraj Sangharajka | JPEG |
| Dvij Desai | GIF |
| Jawal Agrawal | Foundations, comparison, build scripts, slides |

Code and full reports: https://github.com/Jawal23/CSC360-Group7
