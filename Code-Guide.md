All code is in `src/imgformats/`, in one package called `imgformats`. It uses Java 17 and the JDK only.

## The idea

Each format has an inspector. An inspector walks the bytes of a real file and returns a list of segments. A segment is one labelled byte range. The demos print the list as a table, so you can read a file the way a decoder does.

The rule is that the segments must cover every byte exactly once, in file order, with no gap and no overlap. `HexDump.checkCoverage` tests this.

## Shared classes

| Class | What it does |
|---|---|
| `Segment` | A record with `offset`, `length`, `name`, `category` and `description` |
| `FormatInspector` | The interface: `formatName()` and `inspect(byte[] file)` returning a list of segments |
| `HexDump` | `hex` prints bytes as `89 50 4E 47`, `printSegments` prints the table, `checkCoverage` returns `null` when the segments tile the file |
| `TestImage` | `t16()` builds the 16 x 16 ARGB image and `t16Rgb()` builds the same image without alpha |

A segment category is one of `signature`, `header`, `metadata`, `table`, `data`, `checksum`, `terminator` or `other`.

## Format classes

| Class | What it does |
|---|---|
| `PngInspector` | Splits the file into the signature and chunks. Each chunk is cut into length, type, data and CRC, and IHDR is cut field by field |
| `PngDemo` | Writes the PNG with ImageIO, prints the table, checks the coverage, compares the CRC over type and data with the CRC over length, type and data, then inflates the IDAT data |
| `PngFilterDemo` | Applies the five row filters to a grayscale row and to a real row of T16 |
| `JpegInspector` | Walks the markers. It also writes the JPEG sample and prints the image properties and quantization tables read from the file |
| `JpegDctDemo` | Runs our own DCT on one 8x8 block, quantizes it at quality 75 and 25 and reports the zeros and the biggest pixel error |
| `GifInspector` | Splits the file into header, screen descriptor, colour table, image descriptor, code size byte, data sub-blocks and trailer |
| `GifDemo` | Writes the GIF with ImageIO, prints the table and checks the coverage |
| `GifLzwDemo` | An LZW encoder with a step table and a decoder that proves the round trip |

## Project classes

| Class | What it does |
|---|---|
| `FoundationsDemo` | Packs T16 into RGB and RGBA arrays, counts the colours and shows byte order |
| `ComparisonDemo` | Lists every image under `samples/` with its size and first bytes, and names the format from those bytes alone |
| `OverviewFigure` | Reads the three sample files, runs the inspectors and draws `docs/overview.png` |

## How an inspector works

1. Keep a position that starts at byte 0.
2. Read the next group of bytes, for example a marker and its length.
3. Add a `Segment` with the position, the size, a name, a category and a description.
4. Move the position forward by the size.
5. Stop at the end of the file, then call `HexDump.checkCoverage` to prove nothing was skipped.

## Where files go

| Folder | Contents |
|---|---|
| `samples/png`, `samples/jpeg`, `samples/gif` | The generated sample files |
| `docs/` | `overview.png` |
| `research/` | The reports |

To redraw the figure after a build, run `java -cp out imgformats.OverviewFigure` from the repo root.

Continue to [Glossary](Glossary)
