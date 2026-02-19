# PSD File Architecture Documentation

Architectural documentation for the **Photoshop native file format** as it applies to `Product Card - template (1).psd`. This document describes the binary structure, major sections, and data flow of a PSD file using the [Adobe Photoshop File Format Specification](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/).

---

## Document overview

A Photoshop document (`.psd` on Windows, type `8BPS` on Mac OS) is divided into **five major sections** in a fixed order. Length markers are used to skip from one section to the next; all multi-byte values use **big-endian** byte order.

| Section | Purpose |
|--------|---------|
| File Header | Signature, version, dimensions, channels, depth, color mode |
| Color Mode Data | Optional color table (indexed/duotone) |
| Image Resources | Non-pixel data (thumbnail, paths, ICC profile, XMP, etc.) |
| Layer and Mask Information | Layers, channels, masks, effects |
| Image Data | Merged/composite pixel data (planar order) |

---

## Complete architecture (high-level)

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph TB
  subgraph PSD_File["PSD File"]
    direction TB
    FH[File Header]
    CMD[Color Mode Data]
    IRS[Image Resources]
    LMI[Layer & Mask Info]
    IDS[Image Data]
  end

  FH -->|"length"| CMD
  CMD -->|"length"| IRS
  IRS -->|"length"| LMI
  LMI -->|"length"| IDS

  style FH fill:#e1f5fe
  style CMD fill:#fff3e0
  style IRS fill:#f3e5f5
  style LMI fill:#e8f5e9
  style IDS fill:#fce4ec
```

---

## System context (file format scope)

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph LR
  subgraph Input
    A[Product Card - template (1).psd]
  end

  subgraph PSD_Structure["PSD structure"]
    B[Header & metadata]
    C[Resources]
    D[Layers & masks]
    E[Pixels]
  end

  subgraph Consumers
    F[Photoshop]
    G[Other editors / scripts]
  end

  A -->|"read/write"| B
  B --> C --> D --> E
  F -->|"opens/edits"| A
  G -->|"parse"| A
```

---

## File header section

Fixed-length header (26 bytes) defining core image properties.

| Offset | Length | Description |
|--------|--------|-------------|
| 0 | 4 | Signature: `8BPS` (required) |
| 4 | 2 | Version: 1 (PSD); 2 for PSB (large doc) |
| 6 | 6 | Reserved (zeros) |
| 12 | 2 | Number of channels (1–56) |
| 14 | 4 | Height (pixels; 1–30,000; PSB up to 300,000) |
| 18 | 4 | Width (pixels; same range) |
| 22 | 2 | Depth: 1, 8, 16, or 32 bits per channel |
| 24 | 2 | Color mode: Bitmap=0, Grayscale=1, Indexed=2, RGB=3, CMYK=4, Multichannel=7, Duotone=8, Lab=9 |

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph LR
  subgraph File_Header
    S[Signature 8BPS]
    V[Version]
    Ch[Channels]
    H[Height]
    W[Width]
    D[Depth]
    M[Color Mode]
  end
  S --> V --> Ch --> H --> W --> D --> M
```

---

## Color mode data section

- **Length**: 4-byte length field + variable data.
- **Indexed**: length 768; color table in non-interleaved order.
- **Duotone**: proprietary spec; other apps can treat as grayscale and preserve bytes.
- **All other modes**: length field only, set to 0.

---

## Image resources section

Variable-length block of **image resource blocks** (non-pixel data). Each block:

| Part | Length | Description |
|------|--------|-------------|
| Signature | 4 | `8BIM` |
| ID | 2 | Resource type (e.g. 1005=ResolutionInfo, 1036=Thumbnail, 1060=XMP) |
| Name | Variable | Pascal string, padded to even length |
| Data size | 4 | Size of following data |
| Data | Variable | Resource payload (padded to even) |

Important resource IDs include: **1005** ResolutionInfo, **1006** Alpha channel names, **1036** Thumbnail (JFIF), **1039** ICC profile, **1057** Version info, **1060** XMP metadata, **2000–2997** Saved paths, **2999** Clipping path name.

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph TD
  subgraph Image_Resources
    L[4-byte section length]
  end

  subgraph Block["Resource block (repeated)"]
    Sig["8BIM"]
    ID[Resource ID]
    Name[Pascal name]
    Size[Data size]
    Data[Resource data]
  end

  L --> Block
  Sig --> ID --> Name --> Size --> Data
```

---

## Layer and mask information section

Structure:

1. **Section length** (4 bytes; 8 for PSB).
2. **Layer info**: length, layer count (negative if merged alpha present), then per-layer records and channel image data.
3. **Global layer mask info** (overlay color, opacity, kind).
4. **Additional layer information**: tagged blocks (`8BIM`/`8B64` + 4-char key + length + data).

### Layer record (per layer)

| Content | Description |
|---------|-------------|
| Rectangle | Top, left, bottom, right (layer bounds) |
| Channel count | 2 bytes |
| Channel info | 6 bytes per channel (ID + data length; 8 bytes length in PSB) |
| Blend | Signature `8BIM`, blend key (e.g. `norm`, `mul `), opacity, clipping, flags |
| Extra data length | 4 bytes |
| Layer mask data | Variable (or 4 bytes if none) |
| Blending ranges | Variable |
| Layer name | Pascal string, padded to multiple of 4 |

Channel IDs: 0=red, 1=green, 2=blue, …; -1=transparency mask; -2=user layer mask.

### Channel image data

- **Compression**: 0=raw, 1=RLE (PackBits), 2=ZIP no prediction, 3=ZIP with prediction.
- **Data**: Planar, one channel at a time; for RLE, row byte counts then compressed rows.

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph TB
  subgraph Layer_Section["Layer and mask section"]
    LEN[Section length]
    LI[Layer info length]
    LC[Layer count]
  end

  subgraph Layer_Info
    LR[Layer records]
    CID[Channel image data]
  end

  subgraph Global_Mask["Global layer mask"]
    GM[Length, overlay, opacity, kind]
  end

  subgraph Tagged["Additional layer info"]
    T1[8BIM/8B64 + key + data]
  end

  LEN --> LI --> LC --> LR --> CID --> GM --> T1
```

---

## Image data section

Final section: merged/composite pixel data (unless “maximize compatibility” is off, in which case it may be omitted).

| Part | Description |
|------|-------------|
| Compression | 2 bytes: 0=raw, 1=RLE, 2=ZIP no prediction, 3=ZIP with prediction |
| Data | Planar order: all R, then all G, then all B, etc. Scan-line order, no pad bytes |

RLE layout: one run of byte counts per scan line (2 bytes per count; 4 in PSB), then RLE-compressed data per line.

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph LR
  subgraph Image_Data
    C[Compression code]
    R[Red plane]
    G[Green plane]
    B[Blue plane]
    A[Alpha plane optional]
  end
  C --> R --> G --> B --> A
```

---

## Key interaction patterns (read flow)

Typical order when reading a PSD (e.g. for parsing or export):

```mermaid
%%{init: {'theme': 'neutral'}}%%
sequenceDiagram
  participant R as Reader
  participant FH as File Header
  participant CMD as Color Mode
  participant IRS as Image Resources
  participant LMI as Layer & Mask
  participant IDS as Image Data

  R->>FH: Read 26 bytes, validate 8BPS
  R->>CMD: Read length, skip/parse color data
  R->>IRS: Read length, iterate 8BIM blocks
  R->>LMI: Read length, parse layers & channels
  R->>IDS: Read compression + planar pixels
```

---

## Large document format (PSB)

For documents &gt; 30,000 pixels in any dimension, Photoshop uses **PSB** (Large Document Format):

- File signature remains `8BPS`; **version = 2**.
- Layer/mask section length and layer info length use **8 bytes** instead of 4.
- Channel data lengths in layer records are **8 bytes**.
- RLE row counts are **4 bytes** per row.
- Width/height up to **300,000** pixels.

---

## Legend

| Element | Meaning |
|---------|--------|
| Solid arrow | Sequential layout / read order in file |
| Boxes | Major sections or logical parts of the PSD |
| Subgraphs | Grouping of related structures (e.g. “Layer and mask section”) |
| Colors (in diagram) | Different section types (header, resources, layers, image data) |

---

## References

- [Adobe Photoshop File Format Specification](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/) — official specification (November 2019).
- **Subject file**: `Product Card - template (1).psd` in this repository.

---

## Summary

| Section | Role in PSD |
|--------|-------------|
| **File Header** | Identity (8BPS), dimensions, channels, depth, color mode. |
| **Color Mode Data** | Optional palette (indexed/duotone); often empty. |
| **Image Resources** | Thumbnail, paths, ICC, XMP, version, and many optional 8BIM blocks. |
| **Layer and Mask** | All layers, channel data, masks, effects, and tagged extra data. |
| **Image Data** | Merged composite pixels in planar order (optional if compatibility not maximized). |

This architecture enables tools to parse `Product Card - template (1).psd` by reading the header first, then using length fields to skip or parse each section without loading unnecessary data.
