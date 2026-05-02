# Technical Description

The application `ds9-rust` is a clean rewrite of the astronomical FITS viewer SAOImage DS9 in Rust. The primary UI library used is **slint**.

## Libraries

- **slint (1.16)**: A declarative UI framework for building native user interfaces in Rust. It compiles the UI described in `.slint` files to native code.
  - *Pros:* Native performance, declarative UI syntax, modern Rust support.
  - *Cons:* Relatively new, smaller ecosystem compared to older frameworks.
  - *Alternatives:* **egui** (Immediate mode GUI, great for tools, less native look/feel), **iced** (Elm-inspired, reactive, growing ecosystem), **gtk-rs** (Mature, heavy, native to GNOME).

- **fitsrs (0.4) / ds9-fits**: Handles reading FITS files, including tiled-compressed (`.fz`) formats. It's a key component for astronomical data parsing. The codebase uses a vendored and patched version of `fitsrs` to fix `f32` precision loss.
  - *Pros:* Rust native, safe parsing.
  - *Cons:* Smaller community than Python's `astropy.io.fits`.
  - *Alternatives:* C/C++ bindings to **CFITSIO** (Mature, industry standard, but requires C interoperability and unsafe Rust).

- **wcs**: Used for World Coordinate System transformations, translating pixel coordinates to celestial coordinates (RA/Dec).
  - *Pros:* Native Rust implementation.
  - *Cons:* May lack some obscure WCS projections supported by `wcslib`.
  - *Alternatives:* C/C++ bindings to **wcslib** (Extremely complete, standard, but C-based).

- **ureq (2.10)**: Used for synchronous HTTP requests (e.g., online catalog queries to VizieR/NED).
  - *Pros:* Lightweight, simple synchronous API, uses `rustls` (no system OpenSSL dependency).
  - *Cons:* Not asynchronous.
  - *Alternatives:* **reqwest** (De facto standard, async, very feature-rich but heavier dependency footprint).

- **rfd (0.15)**: Rust File Dialog. Used for native file open/save dialogs across platforms.
  - *Pros:* Cross-platform, uses native OS dialogs.
  - *Cons:* Limited customization.
  - *Alternatives:* **nfd** (older, unmaintained), building custom file dialogs in Slint (less native feel).
