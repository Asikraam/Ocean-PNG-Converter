# Changelog

All notable changes to **Ocean PNG Converter** are documented in this file.

## [1.0.2] - 2026-12-24

### Fixed
- **Eliminated Hairline Seam Cracks on Tessellated CAD/GIS Bathymetry WMF/EMF Fills**: Added `_seal_vector_pdf_polygon_seams()` before PDFium rasterization to seal fill-only tessellated polygons (`h f*`) with a `0.25` same-color hairline join (`RG 0.25 w 1 j` + `B*`), removing anti-aliasing conflation streaks across gradient/contour fills while keeping contour strokes, annotations, and fine structural details crisp.

## [1.0.1] - 2026-12-16

### Fixed
- **Windows `MAX_PATH` (260-char) Error on Long PDF Filenames**: Prevented `[Errno 2] No such file or directory` failures when converting long-named PDFs by bounding output folder stems (`_safe_pdf_folder_stem()` with a 6-char SHA-1 collision suffix), using compact per-page filenames (`page_0001.png`), and enabling Windows extended-length path (`\\?\`) support (`_win_long_path()`) for directory creation, PNG saving, ZIP packaging, and long-path PDF reads.
- **Isolated Smoke Tests**: Updated `run_smoke_test()` to run inside `tempfile.TemporaryDirectory` with automated long-filename PDF regression coverage.

## [1.0.0] - 2026-11-25

### Added
- **Unified Windows Desktop App (`Ocean PNG Converter.exe`)**: Combines WMF/EMF/WMZ/EMZ vector-to-PNG and multi-page PDF-to-PNG conversion in one single-window workbench powered by native Edge WebView2 (`pywebview`).
- **Vector Metafile Engine (`emf-converter` + `PDFium`)**: Renders CAD, GIS, and SACS metafiles to vector PDF with on-demand Windows font resolution (including `.shx` fallbacks) and rasterizes via PDFium, keeping thin cosmetic lines, leader arrows, and borders intact.
- **High-Speed Parallel PNG Pipeline**: Uses bounded `ThreadPoolExecutor` PNG saving (`compress_level=2`), in-memory font caching, uncompressed internal vector handoff, and `ZIP_STORED` packaging to cut 10-page 300 DPI PDF conversion time from 11.74s to 5.58s (with ZIP enabled).
- **Drafter Workbench UI**: Supports drag-and-drop for mixed files or folders, numbered action controls (`1. Mulai Konversi ke PNG`, `Stop / Batal`, `2. Buka Folder Hasil`), per-file status/duration/filter tabs (`Semua`, `Berhasil`, `Lewat`, `Gagal`), double-click / `Enter` to open output, and persistent preferences.
- **1-Click Installer & Portable Build**: Packaged as `Ocean-PNG-Converter-Setup-v1.0.0-win-x64.exe` (Inno Setup 6) and `Ocean-PNG-Converter-v1.0.0-win-x64-Portable.zip`.
