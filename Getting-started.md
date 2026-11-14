# Getting started

## What you need

Java 17 or newer. The code uses only the JDK, so there is nothing else to install. Check your version with `java -version`.

## Get the code

```
git clone https://github.com/Jawal23/CSC360-Group7.git
cd CSC360-Group7
```

## Build and run everything

| System | Command |
|---|---|
| Linux and macOS | `./build.sh` |
| Windows PowerShell | `powershell -ExecutionPolicy Bypass -File .\build.ps1` |

The script compiles `src/imgformats/*.java` into `out/` and runs the demos in this order:

| Demo | What it prints |
|---|---|
| `FoundationsDemo` | Raw sizes of the test image, one pixel, byte order examples |
| `PngDemo` | The PNG table, the coverage check, the CRC check and the row filter bytes |
| `PngFilterDemo` | The five PNG filters on a real row |
| `JpegInspector` | The JPEG table, the image properties and both quantization tables |
| `JpegDctDemo` | DCT and quantized coefficients at quality 75 and 25 |
| `GifDemo` | The GIF table and the coverage check |
| `GifLzwDemo` | The LZW step table and the round trip |
| `ComparisonDemo` | Each sample file with its size, first 8 bytes and format |

If a line says `class not found, skipped`, that demo is missing from your copy. Run `git pull` and try again.

## Run one demo

Run these from the repo root, because the demos read and write the `samples/` folder with relative paths.

```
javac -d out src/imgformats/*.java
java -cp out imgformats.PngDemo
```

## What to expect

- Each format demo ends with a coverage check that says every byte belongs to exactly one segment.
- `ComparisonDemo` lists three files. The sizes should be 352 bytes for the PNG, 659 for the JPEG and 1,087 for the GIF.

## Troubleshooting

| Problem | Fix |
|---|---|
| PowerShell says scripts are disabled | Use the command in the table above, which allows this one script |
| `Could not find or load main class .awt.headless=true` | Update to the latest `build.ps1`, which quotes that option |
| `javac` is not found | Install a JDK, not only a JRE, and open a new terminal |
| The PNG is not 352 bytes | Your Java build compresses differently. On another Java build the same program wrote 540 bytes with 483 bytes of IDAT data. Only the compressed data changes, the header and the other chunks stay the same |
| `git status` shows files under `samples/` as changed | The demos rewrite the sample files. Run `git restore samples` to keep the committed ones |

Continue to [Code guide](Code-Guide)
