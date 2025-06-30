# Initial D Virtual File System - VFS - For general use (*.BIN)

Writeup example based on `data\memscene\saveicon_r.bin`.
VERY GOOD for debuggung of the VFS (Contains two normal pngs)

## Header: XBB (Offset 0x00–0x1F)

| Offset     | Description                            | Notes                        |
|------------|----------------------------------------|------------------------------|
| 0x00–0x03  | Identifier `"XBB"`                     | Hex: `58 42 42`              |
| 0x04       | Unknown flags                          | Example: `01`                |
| 0x05       | File count (1 byte)                    | Integer                      |
| 0x06–0x1F  | Reserved / Empty space                 | Padding                      |

## Virtual File System (VFS) Table (Offset 0x20–0x7F)

Each offset member in the VFS structure entry is in 4-byte chunks. One entry is 16 bytes long.

### File Entry Structure (Per File)

| Offset     | Description                            | Notes                        |
|------------|----------------------------------------|------------------------------|
| 0x20–0x23  | File Start Pointer                     | Byte offset to file start    |
| 0x24–0x27  | File End Pointer                       | Start + End = EOF pointer    |
| 0x28–0x2B  | Filename String Pointer                | Null-terminated string       |
| 0x2C–0x2F  | Checksum (CRC32)                       | For more infos see below in the "CRC32 infos" part           |

#### Example Checksums

- File 1: `C2 EE 09 00`
- File 2: `4C A0 58 CE`

## Additional Notes

- VFS Metadata Header is always 0x0F (15 bytes) per file.
- There is a block of unknown data per file, always 8 bytes long (0x00–0x07).
- File entries are assumed to be aligned in 4-byte chunks.

## CRC32 infos

The offsets for the CRC calculation in executable are: (`001B563C/001B5A00`) and the lookup tables (`001EC458`). Sadly, i never got around to code it out and play around with it in my tool. The offsets are for the japanese executable. There exist different ones, for example the korean version.
AFAIK there are two CRC calculation methods and 8 look up tables. One is normal, and the other one is for reverse endianness.

## Container Format For Graphics and Shared Palettes (*.ANA)

Note: is pretty much the same as bin VFS, but doesn't have CRC hashes(?, im not sure), (and it seems that the filename length is limited)  
So: Header is nonstandard, but every file entry that begins with "MIG..." is GIM standarized.
(with a few noncritical errors in header, because reasons)

**WARNING :**  
illegal height align 1  
illegal palette level type 0  
illegal palette frame type 0  

The last sequence before EOF (the palette) is also in GIM standard, but is shared between ALL container files before!
In-game they are merged together at runtime, pretty clever.

- Sequences are always INDEX4 based 
- The Palette is RGBA8888
- Palette is only saved in width in Initial D ANA (e.g. 256x1 px)

---

### Initial D PSP Header - ANA

| Offset     | Description                                      |
|------------|--------------------------------------------------|
| 0x00–0x03  | Identifier "@ANA" (40 41 4E 41)                  |
| 0x04       | ??? (default 16)                                 |
| 0x05–0x07  | Empty                                            |
| 0x08–0x0B  | ??? (not static, changes in every ANA file)      |
| 0x0C       | Empty                                            |
| 0x0D       | Unknown Flag (always 01)                         |
| 0x0E–0x0F  | Empty                                            |
| 0x10       | File Count                                       |
| 0x14–0x1F  | Empty space for the rest of the header           |

---

### Initial D PSP ANA (0x20–0x7F), always 4 byte chunks???

| Offset     | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| 0x20–0x23  | 1.File bytearray Start Pointer                                              |
| 0x24–0x27  | 1.File bytearray End-Pointer (start + endpointer = pointer to end of file) |
| 0x28–0x2F  | 1.File Filename string (value 0x00 at the end as separator)                |

Files have an ANA Part at the end? It seems for me, that it contains a one big palette that is shared for all indexed files.  
Palette seems to be GIM Compatible.  
`title\logo.bin\PSP_SEGALOGO.ana` contains only one file with one palette at the end!  
If you remove the beginning header, programs like Noesis recognize it and display it successfully with all colors!

Additional infos:  
Graphic file is layer based
Header for one layer is 0x0–0xAF Long

---

### PSP/Initial D Image Format *.GIM something like 16x16

Notes:  
Successor to *.TM2 & *.TIM (PSX/PS2 -> for PSP & PS3)  
GFX Multi-format with many possible formatting modes (Palette, DXT5, Raw)
More infos under: [Link](https://www.psdevwiki.com/ps3/GimConv)

Sony official tool for PS3 custom themes has a tool that can work with GIM files (gimconv):  
[Link](http://webassetsa.scea.com/pscomauth/groups/public/documents/webasset/ps_ps3_customthemetoolbox.zip)

---

### Initial D PSP Header - MIG (reverse endianess -> GIM)

| Offset     | Description                                                  |
|------------|--------------------------------------------------------------|
| 0x00–0x0A  | Magic Identifier "MIG.00.1PSP" (4D49472E30302E31505350)      |
| 0x0B–0x0F  | Empty                                                        |
| 0x10–      | Integer File Count (1 byte)                                  |
| 0x06–0x1F  | Empty space for the rest of the header                       |

> at logo gfx file : at end, the E3 Hex mask = palette

---

### Log output from Sony GIM Tool

```
Image "image-0"
    Format INDEX8
    Order PSPIMAGE
    Width 512
    Height 256
    PitchAlign 16
    HeightAlign 8
    PlaneMask 0x00000000
    LevelType MIPMAP
    LevelCount 1
    FrameType SEQUENCE
    FrameCount 1
    Pixels "pixels-0" INDEX8 PSPIMAGE 512 256 16 8

Palette "palette-0"
    Format RGBA8888
    Order NORMAL
    Width 256
    Height 1
    PitchAlign 16
    HeightAlign 1
    PlaneMask 0x00000000
    LevelType MIPMAP2
    LevelCount 1
    FrameType SEQUENCE
    FrameCount 1
    Pixels "pixels-0" RGBA8888 NORMAL 256 1 16 1
```

---

## Notes
 
Inital D GIM is index4 format with separated rgba8888 palette (gimconv analysis)

---

### GIM to PNG

Convert it to PNG using GimConv  
```bash
gimconv "extracted.gim" -o "new_8.png"
```

Convert the new 8bit+Alpha PNG to 32bit PNG using pngout  
```bash
pngout "new_8.png" "new_32bit.png" /c6 /force
```

Edit the graphic with a programm...

**Backconvert**  
Convert new_32bit.png to 8bit+Alpha PNG using pngnq  
```bash
pngnq -s 1 -n 256 "new_32bit.png"
```

Use GimConv to convert new_32bit-nq8.png into a GIM  
```bash
gimconv "logoX-nq8.png" --format_style psp --format_endian little --pixel_order faster --image_format index8 -o "logoX_FIN.gim"
```

---

## UMD replace asset

```bash
UMD-replace.exe InitD_Test.iso \PSP_GAME\USRDIR\data\title\logo.bin logo.bin
```
