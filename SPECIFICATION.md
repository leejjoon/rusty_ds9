# Specification

The application is a GUI tool for astronomers to visualize and analyze FITS images and catalogs. It follows a multi-frame architecture where each open image is a separate, independent frame.

## High-Level Behavior:
1.  **File Loading & Saving:** Opens various FITS formats (`.fits`, `.fz`) including 3D cubes. Can load regions (`.reg`) and catalogs (CSV, TSV, SExtractor, VOTable). Can save as PNG, FITS, TIFF, or print.
2.  **Visualization (ds9-image):** Translates raw FITS data (f32/f64) into RGBA pixels using user-defined stretches (linear, log, asinh, etc.), limits (zscale, minmax), and colormaps (gray, heat, custom LUTs). Smoothing and binning are applied strictly for visualization (WCS is unmutated).
3.  **Frame Management (ds9-app):** Supports multiple active frames. Users can Blink, Tile, or Match (broadcast view state) across frames. Can combine frames into RGB Composites or Mosaic WCS.
4.  **Regions (ds9-marker):** Users can draw, edit, and save WCS-aware regions (circles, boxes, polygons) over the image.
5.  **Catalogs (ds9-catalog):** Overlays tabular data on the image. Can run SExtractor as an external process and read the results, or query online services (Sesame, VizieR, NED).
6.  **Inter-Process Communication (IPC & SAMP):** Exposes an XPA-style line protocol over Unix socket and TCP for scripting. Supports sending data to other tools via SAMP.
