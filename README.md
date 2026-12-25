# LayerWindowBerth

[配布ZIPをダウンロード](./LayerWindowBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Make a compact, editable viewport edition of an OpenRaster document without flattening its layer tree.**

The same PNG source can be referenced by multiple layer occurrences at different canvas offsets. A rectangular crop of the document can require disjoint regions of that shared source. Copying every full PNG wastes stored pixels; cropping each occurrence separately loses sharing. LayerWindowBerth finds an exact minimum total number of stored raster pixels under a user-selected extra-source budget. It preserves all individual layer RGBA pixels inside the viewport, including invisible layers and RGB values under zero alpha. Selected layer occurrences may be locked to retain full original raw bounds, including off-canvas data.

The new document is a **deliberately cropped derivative**. Off-viewport data on unlocked layers can be discarded. The original ORA is never altered. Do not use the derivative as the only master if you want to move layers later or restore a larger canvas.

## Usage
Python 3.10+, Pillow; GIMP 3.0.4 with Python batch support for actual output. No network or paid API.

    python3 layer_window_berth.py examples/harbor.ora examples/harbor-policy.json my-plan.json
    python3 ora_export.py examples/harbor.ora examples/harbor-policy.json my-plan.json viewport.ora viewport-audit.json

Open viewport.ora in GIMP. It has editable nested groups/layers and a full canvas-size merged image and thumbnail. The source preview is ignored; the exporter opens the actual original and proposed stack in real GIMP, renders full-canvas RGBA projections, and compares the proposed projection exactly to the specified original viewport. Source raw cropped pixels, colors/physical PNG tags, positions, group hierarchy, opacity, visibility and supported blend-mode attributes are also checked. If source changes, a plan differs, or native output is inconsistent, do not save the proposed edition. GIMP may duplicate all shared resources if you re-export from GIMP; preserving sharing through third-party exports is not certified.

Policy JSON:
- schema: layer-window-berth-v1.
- viewport: [x,y,width,height], positive size entirely within old canvas; top-left integer pixel coordinates.
- max_extra: maximum number of additional **unique PNG resources** beyond original distinct source paths (0 means keep source sharing). Objective stored total rectangle area, then minimum extra source count, then deterministic grouping order. Actual compressed byte count is not optimized.
- lock: list of layer path IDs (zero-indexed XML child path, e.g. "1/0"). The report enumerates all paths, names, input source paths and original/new offsets. Lock retains the full raw source rectangle for that occurrence. Reuse the policy with edited locks and recompute plan. No alpha threshold: retain complete RGBA in the viewport intersection, even invisible and transparent pixels. An occurrence entirely outside the viewport may share a crop or receive a single original pixel at an off-screen location; it is still represented as a layer.

Plan reports each shared crop, required rectangles, new positions, count of discarded pixels and discarded nonzero-alpha pixels *per occurrence* (not unique asset total). The report exposes off-viewport data removed, especially hidden layers. READY is a combinatorially exact plan; actual successful GIMP verification is required before output.

## Examples
- harbor: 96×56 →40×32, 4→5 unique sources, 9,216→3,526 stored pixels (~61.7% reduction), 2,198 viewport layer pixels and all 480 protected hidden-layer pixels retained, exactly 1,280 projected pixels match source crop. Actual ORA ZIP 6,742→3,562 bytes.
- no-clones: 5,120 pixels; four resources. two-clones: 2,678 pixels, six resources, ZIP 3,724 bytes (larger than one-clone output); area and compressed size differ.
- unlocked-backup: the wholly off-screen hidden backup can shrink to one pixel at original offset; protected version retains all480.
- transparent: pass-through group and offscreen hidden layer; sparse visible transparency. empty-view: all original layer support outside crop; transparent 10×7 edition.
- tagged: standard sRGB/gAMA/cHRM/pHYs chunks stay exact; synthetic text metadata is intentionally removed.

## Supported input and limitations

Bounded baseline .ora ZIP (mimetype first/STORED, stack.xml, plain data/<filename>.png, optional mergedimage/Thumbnails; no extraction of arbitrary entries). Up to 2048×2048 canvas and layer dimensions, ≤40 leaves, 32 unique source paths, ≤10 aliases/source, depth6, aggregate unique source pixel count≤16M, compressed members STORE/DEFLATE, bounded archive size. No DTD, duplicate names, paths outside data, unknown elements/attributes, unknown PNG chunks, indexed/16-bit/interlaced PNG, or EXIF orientation other than1. Supported straight RGBA8. PNG sRGB/gAMA/cHRM/iCCP/pHYs/bKGD chunks preserved exactly; eXIf/tIME/text chunks deliberately stripped in derivative; no metadata fidelity claim. Root stack must have no attributes, nested group x/y not accepted (layer offsets are absolute by spec). Isolated groups and normal opacity1 nonisolated groups, visibility and opacity; supported per-pixel modes src-over, multiply, screen, darken, lighten. Others fail closed. Input photos and user-specific projects were not used. Native GIMP headless CLI tested, no GUI, other GIMP versions or other ORA apps certified. Output is not a guarantee of off-viewport editability, roundtrip layer extent, compression minimum, arbitrary blend effects or animation.

Primary [OpenRaster Layer Stack 0.0.6](https://www.openraster.org/baseline/layer-stack-spec.html), [File Layout 0.0.6](https://www.openraster.org/baseline/file-layout-spec.html), [GIMP 3 file_load](https://developer.gimp.org/api/3.0/libgimp/func.file_load.html), [file_save](https://developer.gimp.org/api/3.0/libgimp/func.file_save.html). Distinct from earlier Layer/Fringe/flat crop tools: preserves nested editable RGBA layers, optimizes **shared-source rectangle partition under clone count**. No patent/novelty claim. MIT, original synthetic assets.

Replay: bash tests/verify_release.sh /tmp/layer-window-new
