# Testing

The application utilizes Rust's built-in testing framework (`cargo test`), but the testing coverage varies by component.

## Core Logic & Parsers:
- **`ds9-marker` (Regions):** Contains unit tests (`#[test]`) for parsing basic regions, sexagesimal coordinate conversions, FK5 coords with WCS, and round-tripping region data. (Run via `cargo test -p ds9-marker`).
- **`ds9-catalog` (Catalogs):** Contains unit tests for parsing various text formats like CSV, VOTable XML strings, and SExtractor outputs. (Run via `cargo test -p ds9-catalog`).
- **`vendor/fitsrs`:** Has tests for reading FITS headers and tables.

## GUI and Interaction Testing:
- The codebase currently lacks automated end-to-end (E2E) or integration GUI tests. There are no UI automation tests using tools like Slint's testing APIs or external accessibility drivers.
- **Manual/Ad-hoc Testing:** The GUI logic relies heavily on manual testing. The `ds9-app/src/main.rs` file wires the Slint UI to the application state (e.g., `hit_test_markers` function determines if a user clicked a region mathematically based on coordinates, rather than relying on UI-layer hit testing). This mathematical approach makes the underlying logic potentially testable via unit tests, but the actual Slint event handlers (mouse clicks, drags) are not currently covered by automated tests.
