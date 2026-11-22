# Changelog

All notable changes to this project will be documented in this file.

## [1.4.4] - 2026-11-21

### Summary
Version 1.4.4 brings dedicated **XEX/XBE Folder-to-ISO** (and GoD/CCI/CSO/ZAR) conversion workflows to all Desktop targets (**Windows & Linux, CLI and GUI**), matching the Android experience with single and batch multi-folder selection, path normalization, and safety guards.

---

### New Features & Fixes

- **Desktop GUI XEX Folder Picker (`src/GUI/MainFrame.cpp`, `src/GUI/MainFrame_Create.cpp`)**:
  - Added a dedicated **XEX Folder** button beside **Browse** in the Input Path bar on both Windows and Linux.
  - Supports single XEX/XBE folder selection and batch multi-selection (`wxMultiChoiceDialog`) when selecting a parent folder containing multiple games (scanning up to 2 levels deep).
  - Automatically switches output format from `Extract` to `XISO` when XEX folders are added, prevents duplicate queue entries, and includes `*.xex;*.xbe` in the file picker wildcard.
- **Desktop CLI & Core Path Hardening (`src/main.cpp`, `src/InputHelper/InputHelper.cpp`, `src/InputHelper/InputHelper_FS.cpp`)**:
  - Added `--iso` as an alias for `--xiso` and explicit error reporting when no valid input files or XEX folders are found.
  - Added `InputHelper::normalize_input_path()` to strip trailing directory slashes (fixing empty `.iso` filenames caused by shell tab-completion).
  - Added automatic parent-directory resolution when a `.xex` file is passed directly, 2-level nested XEX directory discovery in batch folders, safe `remove_duplicate_infos()` / `is_batch_dir()` guards, and output redirection when the destination directory is inside the source XEX folder.
- **Online Title Lookup Fallback (`src/TitleHelper/TitleHelper.cpp`)**:
  - Guarded `nlohmann::json::parse()` in `unity_parse_json()` and `set_ogx_titles_online()` against empty responses and JSON parse errors so network timeouts gracefully fall back to offline title naming instead of aborting conversion.
- **Desktop Localization (`languages/*.xml`, `src/Utils/EmbeddedLanguages.h`)**:
  - Added translations across all 6 desktop languages (EN, IT, DE, ES, FR, PT) and regenerated embedded language headers.

---

## [1.4.3] - 2026-11-17

### Summary
Version 1.4.3 fixes a critical XDVDFS directory table padding comparison discovered during ZAR conversions that could silently omit valid directory branches and files, adds automated directory traversal regression tests, and rebuilds the Android ARM64 native core directly from source during CI releases.

---

### Bug Fixes & Improvements

- **XDVDFS 16-Bit Directory Padding Fix (`src/ImageReader/ImageReader.cpp`)**:
  - **What changed**: Replaced `read_entry.header.left_offset == Xiso::PAD_BYTE` (`0x00FF`) with `read_entry.header.left_offset == Xiso::PAD_SHORT` (`0xFFFF`) in `ImageReader::populate_directory_entries()`.
  - **Why**: `left_offset` in `Xiso::DirectoryEntry::Header` is a 16-bit (`uint16_t`) word offset (`byte_offset / 4`), whereas sector tail padding is filled with `0xFF` bytes (`0xFFFF` in 16-bit). Comparing against `0x00FF` treated any valid directory node whose left child resided at word offset `0x00FF` (`1020` bytes) as sector padding, skipping that entry and its entire subtree during ZAR/image conversion or extraction (reproduced with *Mobile Suit Gundam: Operation Troy*, where 6 shader files were omitted out of 654, causing a disc-read error).
  - Previously converted archives affected by this offset must be recreated from a complete original source image.
- **Directory Traversal Regression Suite (`tests/test_directory_entries.py`, `tests/CMakeLists.txt`)**:
  - Added 7 CTest regression cases exercising the production `ImageReader` directory traversal against synthetic XDVDFS metadata (`0x00FF` subtree preservation, `0xFFFF` padding filtering, nested folders, executable discovery, byte total caching, and non-zero partition offsets).
- **Android Native Core Rebuild in CI (`tools/build_android_native.sh`, `android/jni/CMakeLists.txt`)**:
  - Added automated NDK r27c + vcpkg (`arm64-android`) compilation of `libxgdtool.so` in CI with ELF dependency and SHA-256 verification inside the packaged APK.
- **Release Workflow Improvements (`.github/workflows/release.yml`)**:
  - Configured GitHub Releases to publish version-specific release notes from `docs/releases/<tag>.md` instead of auto-generated diff links.

---

## [1.4.2] - 2026-11-16

### Summary
Version 1.4.2 introduces dedicated **XEX/XBE Folder Selection (Single & Multi-Select)** on Android and full conversion support from extracted game folders to any target image or archive format (`ISO`, `ZAR`, `GOD`, `CCI`, `CSO`), alongside executable discovery and extension matching refinements in the C++ core.

---

### New Features & Improvements

- **Android XEX/XBE Folder Selection UI (`activity_main.xml`, `MainActivity.kt`)**:
  - Added a dedicated **XEX Folders** (`Cartelle XEX`) button in the Source panel right below **Choose ISO/XISO**, preserving the compact 50/50 side-by-side layout.
  - Supports **single game folder selection** (cumulatively appending folders to the conversion queue with calculated total folder size and `[XEX]` badge).
  - Supports **batch multi-folder selection**: when selecting a parent directory containing multiple extracted games (scanning up to 2 directory levels deep), a Material 3 multi-choice dialog lists all detected XEX/XBE game folders with sizes, checkboxes, and an **All / None** toggle for one-tap batch queueing.
  - Added automatic parent-folder resolution if a user selects a `.xex` or `.xbe` file directly through the file picker.
  - Automatically disables the `Extract (HDD)` output chip (and switches to `ISO` if selected) when the queue contains only extracted XEX/XBE folders, keeping all image/archive target formats (`ISO`, `ZAR`, `GOD`, `CCI`, `CSO`) active.
- **Android Zero-Copy & SAF Directory Conversion Pipeline (`ConvertService.kt`, `PathUtils.kt`)**:
  - Extended `PathUtils.resolveDocumentFile()` to resolve `file://` URIs, SAF Document URIs, and SAF Tree URIs for directories in Zero-Copy direct I/O mode.
  - Added automatic nested game root discovery (`resolveGameDirectory`) and fallback `default.xex`/`default.xbe` staging (`ensureDefaultExecutable`) for game folders with non-standard executable filenames.
  - Added safe output path isolation when the selected destination directory is identical to or nested inside the source XEX directory.
  - Added recursive SAF directory caching (`copyDocumentDirToLocal`) with byte-accurate progress reporting when running without All Files Access permission.
- **Core C++ Executable & Extension Discovery (`TitleHelper.cpp`, `InputHelper_FS.cpp`)**:
  - `TitleHelper::initialize()` now falls back to any `.xex` or `.xbe` file in the input directory if `default.xex` or `default.xbe` is not present.
  - `InputHelper::has_extension()` now performs exact case-insensitive file extension comparison via `path.extension()` instead of substring matching on the full filename.
- **Multilingual Localization**:
  - Updated string resources across all supported languages (EN, IT, ES, DE, FR, PT, ZH-CN).

---

## [1.4.1] - 2026-09-09

### Summary
Version 1.4.1 adds native **Linux x86_64** support for both the CLI and GUI targets. All existing C++ code was already cross-platform; this release introduces the CMake build infrastructure, dependency detection, and source-level portability fixes required to compile and run on Linux distributions.

---

### New: Linux x86_64 Support

- **Linux CLI target** (`-DENABLE_GUI=OFF`): Fully functional standalone command-line executable on Linux. Dependency-free from wxWidgets; links only against ZArchive, LZ4, Zstd, OpenSSL, and libcurl.
- **Linux GUI target** (`-DENABLE_GUI=ON`): Full wxWidgets 3.2 GTK3 GUI application on Linux. Requires `libwxgtk3.2-dev` and `libgtk-3-dev`.
- **CMake Linux build system** (`CMakeLists.txt`):
  - Added `pkg_check_modules(GTK3)` for GTK3 header discovery.
  - Used `separate_arguments` to properly parse `wx-config --cxxflags` output, ensuring `-D__WXGTK__`, `-DWXUSINGDLL`, and `-pthread` are correctly propagated to the compiler.
  - GTK3 includes are applied before wx includes via `target_include_directories` ordering, resolving `GdkWindow`/`GtkWidget` undeclared-type errors in wx/gtk internal headers.
  - Added `cmake/toolchain-linux-aarch64.cmake` for cross-compilation to Linux aarch64 targets.
  - Added `cmake/appimage.cmake` for optional AppImage packaging (`-DENABLE_APPIMAGE=ON`).
- **LocalizationManager portability** (`src/Utils/LocalizationManager.cpp`):
  - Added pure-stdlib CLI fallback for Linux: detects language via `$LANG`/`$LC_ALL`/`$LC_MESSAGES` environment variables and parses embedded XML with `std::string` operations instead of `wxXmlDocument`.
  - Replaced MSVC-only `_strnicmp` with POSIX `strncasecmp` under `#ifndef _WIN32` guard.
  - Fixed variable scope: `std::string l` declared at function scope rather than inside the `#ifdef _WIN32` block, preventing undeclared-identifier errors on Linux.
- **CI/CD** (`.github/workflows/release.yml`): Added Linux x86_64 build matrix entry that produces `XGDTool-CLI-linux-x86_64` and `XGDTool-GUI-linux-x86_64` release artifacts.

### Build Instructions (Linux)

```bash
# CLI
cmake -B build_linux_cli -S . -DENABLE_GUI=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build_linux_cli -j$(nproc)

# GUI (requires libwxgtk3.2-dev libgtk-3-dev)
cmake -B build_linux_gui -S . -DENABLE_GUI=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build_linux_gui -j$(nproc)
```

---

## [1.4.0] - 2026-09-03

### Summary
Version 1.4.0 is a major **Engine Throughput & Quality of Life Overhaul** by **Ashnar2602**, introducing hardware-accelerated CRC32 vectorization, asynchronous double-buffering I/O prefetching, real-time MB/s throughput and ETA tracking, an image verification diagnostic engine, smart title renamer, Windows Explorer context menu integration, and automated post-conversion workflows.

---

### Key Improvements & Optimizations
- **Hardware-Accelerated Vectorized CRC32 (`ChecksumHelper.h`)**:
  - Implemented ARMv8-A ACLE hardware CRC32 (`__ARM_FEATURE_CRC32` via `__crc32d` and `__crc32b`), reaching 15–20 GB/s on modern ARM64 devices (Android & Apple Silicon).
  - Implemented Slice-by-8 vectorized algorithm on x86_64, processing 8 bytes per clock cycle straight in L1 cache (4–5 GB/s per core).
- **Asynchronous Double-Buffering Ring Pipeline (`CSOWriter` & `CCIWriter`)**:
  - Integrated ping-pong double-buffering with background asynchronous read prefetching (`std::async(std::launch::async, ...)`).
  - Completely hides storage read latency behind parallel LZ4 compression passes, keeping worker threads continuously fed.
- **OS Sequential Hints & Zero-Fragmentation Pre-allocation (`IOHints.h`)**:
  - Integrated `FILE_FLAG_SEQUENTIAL_SCAN` on Windows and `posix_fadvise(POSIX_FADV_SEQUENTIAL | POSIX_FADV_WILLNEED)` on Linux/Android.
  - Zero-fragmentation disk pre-allocation (`resize_file` / `posix_fallocate`) eliminates dynamic cluster fragmentation during file extraction.
- **Real-Time Throughput (MB/s) & Dynamic ETA Countdown**:
  - Live throughput metric (MB/s) and formatted ETA countdown (`hh:mm:ss`) computed in `XGDLog::print_progress()` for both terminal CLI output and GUI status.
- **Diagnostic Image Verification Mode (`--verify` / UI button)**:
  - New diagnostic scanner inspecting disc geometry (XGD2/XGD3, layer break), AVL filesystem tree, primary executable (`default.xex` / `default.xbe`), Title ID, Title Name, and streaming checksums (CRC32, MD5, SHA-1) without modifying disc images.
- **Smart Game Renamer (`--smart-rename` / UI option)**:
  - Automatically formats output file and directory names as `[<TitleID>] <GameName>` using internal executable certificates and online title matching.
- **Windows Explorer Shell Context Menu (`--register-shell` / `--unregister-shell`)**:
  - Instant non-elevated context menu integration in `HKEY_CURRENT_USER\Software\Classes\SystemFileAssociations` for `.iso`, `.xiso`, `.cso`, `.cci`, and `.zar`.
- **Quality of Life Enhancements**:
  - Added completion sound alert (`wxBell()`), automatic destination folder opening upon queue completion, and Android keep-screen-on setting.

---

## [1.3.1] - 2026-09-03

### Summary
Version 1.3.1 brings critical engine fixes and major Android storage optimizations by **Ashnar2602**, featuring **Zero-Copy direct storage access** (eliminating up to 20 GB of duplicate cache consumption on mobile devices), a **critical fix for ZAR-to-image conversion** across all platforms, and a redesigned responsive Android UI.

---

### Key Improvements & Fixes
- **Critical Fix for ZAR Image Conversions (`InputHelper::create_image`)**:
  - Fixed an engine bug where extracting a `.zar` archive into an intermediate directory caused the output image path to be computed inside the temporary folder (`_temp/_temp.iso`), leading to the generated image being deleted during post-conversion cleanup.
  - Preserved the original input file path so images are placed into their correct title folder, and isolated temporary extraction files in a dedicated hidden `.xgd_temp` folder.
- **Android Zero-Copy Direct Storage Access (`MANAGE_EXTERNAL_STORAGE`)**:
  - Enabled all-files access permission and implemented direct SAF path resolution in `PathUtils.kt`.
  - Conversions now read and write directly to the device storage at full native UFS speed without duplicating input and output files into internal app cache, saving over 15–20 GB of storage.
- **Android 2-Step ZAR Conversion Pipeline (`ConvertService.kt`)**:
  - Automated 2-step conversion for ZAR archives (clean extraction to `.xgd_zar_temp` followed by direct image building), guaranteeing 100% reliability.
- **Verified Cache Cleanup & MediaStore Indexing**:
  - Intermediate cache files are verified for exact byte length before removal, ensuring no data loss while keeping device flash clean. User source files are never touched.
  - Integrated `MediaScannerConnection.scanFile()` so newly generated ISO, CSO, CCI, GoD, and ZAR files show up immediately in all Android file explorers.
- **Android UI Modernization**:
  - Fully adaptive scrollable interface, compact side-by-side collapsible source/destination cards, collapsible conversion queue, expandable log viewer, and sticky footer action bar.
  - Added top app bar author attribution (`by Ashnar2602`) and neon version badge.

---

## [1.3.0] - 2026-09-03

### Summary
Version 1.3.0 is a comprehensive **High-Performance Engine Overhaul** by **Ashnar2602**. Every supported disc and archive format has been refactored for maximum throughput across all available CPU cores and modern NVMe/SSD storage, eliminating micro-I/O bottlenecks, single-threaded compression stalls, and redundant disk re-reads while preserving 100% bit-for-bit format integrity and emulator compatibility.

---

### Key Improvements & Optimizations
- **High-Throughput 2 MB Chunked I/O (`XisoWriter` & `ImageReader`)**:
  - Replaced legacy 2 KB micro-sector operations with 2 MB sequential batches (`CHUNK_SECTORS = 1024`).
  - Syscall count for reading and writing standard 8 GB discs reduced by over 99.9% (from ~4,000,000 to ~4,000).
  - In-memory OG Xbox scrub padding zeroing eliminates extraneous disk seeks.
  - Eliminated redundant `seekg()` repositioning during sequential reads, keeping OS read-ahead caches hot.
  - Upgraded global transfer buffer `XGD::BUFFER_SIZE` from 64 KB to 2 MB.
- **Zero-Overhead Streaming Verification Checksums (`ChecksumHelper`)**:
  - CRC32 (zlib), MD5 (OpenSSL), and hardware-accelerated SHA-1 (SHA-NI) are now accumulated in RAM on the fly during image writing.
  - Output verification checksum calculation overhead reduced to **0.0 seconds** for ISO creation, eliminating the 8 GB disc re-read entirely.
  - Upgraded fallback reader to a 4 MB streaming buffer operating at RAM speeds (4–6 GB/s) from the OS page cache.
- **Lock-Free Multithreaded Compression Engine (`CSOWriter` & `CCIWriter`)**:
  - Replaced single-sector micro-queues, mutex locks, and `std::promise` heap allocations with a coarse-grained batch coordinator (`BatchContext`).
  - Worker threads steal 8-sector work slices using lock-free atomic `fetch_add`, saturating all CPU cores without mutex contention during compression.
  - Reusable preallocated batch buffers eliminate millions of heap allocations.
- **High-Speed Multithreaded Zstd Engine (`ZARWriter` & `external/ZArchive`)**:
  - Transformed ZArchive compression from single-threaded into a fully parallel multi-core engine with persistent per-thread `ZSTD_CCtx*` contexts.
  - 4 MB data block batches are compressed concurrently across all CPU threads and written sequentially to maintain 100% compliance with Cemu/ZArchive specifications, block offset tables, and SHA-256 integrity signatures.
  - Fully hooked up GUI & CLI compression level presets to Zstd (`Default = Level 2`, `Fast = Level 1`, `Balanced = Level 3`, `Maximum = Level 6`).
  - Confirmed via technical benchmarks that Zstd decompression speed in emulators remains flat and ultra-fast (~2 GB/s) regardless of compression level.
- **Contiguous Block I/O & Fast Hashtables (`GoDWriter`)**:
  - Replaced 2 KB single-sector reads and writes with contiguous block chunks of up to 816 KB (408 sectors) per syscall via `get_contiguous_sectors()`.
  - Upgraded Sub-Hash Table (SHT) computation to read all 204 blocks (816 KB) in a single file read before hashing in memory.
- **High-Performance Chunked Readers (`CSOReader`, `CCIReader`, `GoDReader`)**:
  - Implemented multi-sector `read_sectors` across all compressed and container formats.
  - `CSOReader` and `CCIReader` now load compressed block spans in single I/O operations and decompress sector slices in parallel across all CPU cores.
  - `GoDReader` reads contiguous slices of up to 816 KB per syscall, eliminating seek thrashing during extraction or format conversion from GoD.

---

## [1.2.0] - 2026-09-02

### Summary
Version 1.2.0 is a major feature expansion by **Ashnar2602**, bringing Drag & Drop support, dark mode, advanced queue management, automatic LayerBreak `.dvd` generation, CRC32/MD5/SHA-1 verification checksums, multi-threaded parallel batch execution, configurable compression levels, and GitHub Actions CI/CD workflows.

---

### Added
- **Drag & Drop Support (GUI)**:
  - Drag and drop ISO, CSO, CCI, ZAR, or game folders directly onto the application window or the File List to instantly queue items.
- **Advanced File List Queue & Status Tracking**:
  - File list upgraded with 3 clear columns: **Format**, **Filename**, and **Status** (`In queue`, `Processing...`, `Done`, `Error`).
  - Right-click context menu allowing removal of selected entries or clearing the entire list.
  - Keyboard shortcut: press `Delete` to remove selected items from the queue.
- **Dark Theme / Dark Mode (GUI)**:
  - Built-in Dark Mode toggle with deep charcoal/slate palette for modern aesthetic and comfortable night-time use.
- **Automatic `.dvd` File & LayerBreak Generation (`--dvd`)**:
  - Automatically writes a companion `.dvd` file alongside XISO images with the exact LayerBreak sector (`2133520` for XGD3 games > 7.5GB, `1913760` for XGD2 / OG Xbox games), ready for burning utilities like ImgBurn.
- **CRC32, MD5, and SHA-1 Checksum Verification (`--checksum`)**:
  - Simultaneously computes hardware-accelerated CRC32, MD5, and SHA-1 hash signatures as image blocks are read and written, logging results into `xgdtool.log` and console output without slowing down conversions.
- **Adjustable Compression Levels (`-l` / `--level` / `--compression-level`)**:
  - Configurable compression presets (`Default`, `Fast`, `Balanced`, `Maximum`) for CCI, CSO, and ZAR formats.
- **Multi-threaded Parallel Batch Processing (`-j` / `-t` / `--threads` / `--jobs`)**:
  - Process multiple batch files concurrently across multiple CPU threads/workers for dramatically faster bulk conversions.
- **GitHub Actions Automated CI/CD (`.github/workflows/release.yml`)**:
  - Automated Windows MSVC static compilation of both GUI (`XGDTool-GUI.exe`) and CLI (`XGDTool-CLI.exe`) and release publishing on GitHub tag push.

---

## [1.1.0] - 2026-09-02

### Summary
Version 1.1.0 is a major maintenance and reliability release by **Ashnar2602**, bringing critical stability fixes backported from the Android port (`xgdtool-android`), integrating community upstream pull requests, adding automatic file logging, and fixing modern wxWidgets 3.2+/3.3+ GUI assertions.

---

### Added
- **Real-time Total Batch Progress Bar**:
  - The total progress gauge now advances continuously and smoothly in real time proportionally to the active file's progress (e.g. 10 files with file 1 at 50% = 5% total progress), instead of only stepping upon whole file completion.
- **Dynamic Window Auto-fitting on Language Change**:
  - Automatically recalculates layout and resizes/expands the main frame when switching between languages so longer strings in Italian/English are never truncated and no manual window resizing is needed.
- **XML-Based Localization System & Language Selectors (GUI & CLI)**:
  - Implemented `LocalizationManager` for extensible, non-hardcoded translations using XML resource files.
  - **Embedded Single-File Executable**: All 6 language translation XML resources are embedded directly into the executable binary ([`EmbeddedLanguages.h`](file:///c:/Progetti/XGD_Tools_Merge/XGDTool/XGDTool/src/Utils/EmbeddedLanguages.h)), enabling a true portable single-file binary with zero external asset dependencies, while still allowing optional external `languages/<lang>.xml` file overrides.
  - Added full translation support for **6 languages**: English (`en`), Italian (`it`), German (`de`), French (`fr`), Spanish (`es`), and Portuguese (`pt`).
  - Added **"Language"** section in GUI (positioned to the right of Settings and above the action buttons) with runtime switching between **System** (default) and all 6 languages, instantly updating all labels, buttons, tooltips, and dialogs without restart.
  - Automatic detection of OS system language across Windows Win32 API (`GetUserDefaultUILanguage`, `GetUserDefaultLocaleName`), wxLocale, and POSIX environment variables (`LANG`, `LC_ALL`).
  - Added `--lang` / `--language` flag in CLI mode (e.g. `--lang it`, `--lang de`, `--lang fr`, `--lang es`, `--lang pt`, `--lang en`, `--lang system`), translating `--help`, flag descriptions, option group titles, error messages, and progress outputs accordingly.
  - Parameterized string interpolation (`{0}`, `{1}`, etc.).
- **Windows Toast / Balloon System Notifications (`wxNotificationMessage`)**:
  - Silent, non-intrusive bottom-right toast notification when processing completes (even if app is in background or minimized).
  - Summarizes batch results (e.g., *"10 di 10 riusciti"* or *"9 di 10 riusciti, 1 fallito"*).
- **"Keep Original Name" Setting (`--keep-name`)**:
  - Added setting option in GUI and `--keep-name` CLI flag to preserve original source filenames and folder stems.
  - Prevents multi-disc games (such as *MagnaCarta 2 (Disk 1)* and *MagnaCarta 2 (Disk 2)*) from colliding and overwriting each other due to identical internal title headers / database lookups.
- **Completion Summary Dialog (`CompletionDialog`)**:
  - Displays detailed status upon task completion.
  - Dynamically shows an **"Apri File di Log" / "Open Log File"** button *only* when errors or failed inputs occurred, opening `xgdtool.log` directly.
- **Persistent Timestamped File Logging (`xgdtool.log`)**:
  - Implemented automatic, thread-safe file logging with `[YYYY-MM-DD HH:MM:SS]` timestamps and log levels (`[INFO]`, `[DEBUG]`, `[ERROR]`).
  - Added comprehensive dump of user batch conversion settings (`log_output_settings`) on start of processing.
  - Exception traces and conversion progress are now persisted to disk for easy debugging.
- **cURL Connection & Transfer Timeouts** in `TitleHelper`:
  - Added connect timeouts (3–5s) and total operation timeouts (5–15s) with connection test logging to prevent network hangs on unstable connections.

---

### Fixed
- **Silent Stream Truncation & State in `SplitIFStream`**:
  - Added `stream.clear()` before seeking to clear `eofbit`/`failbit`.
  - Added automatic stream position recovery when `stream_pos < 0` (preventing unsigned wraparound when `tellg()` returns `-1` on EOF).
- **Modern C++20 Endianness Detection in `EndianUtils.h`**:
  - Replaced legacy runtime pointer checks with standard `<bit>` header (`std::endian::native == std::endian::big`), fixing undefined behavior across modern compilers.
- **Enhanced `XisoReader` Read Failure Diagnostics**:
  - `read_bytes` now outputs detailed context on I/O failures (file offset, requested bytes, received bytes, and total file size).
- **`XGDException` Message Propagation**:
  - Fixed `XGDException::what()` returning empty strings by assigning `full_message_ = error_message;` and routed exceptions directly to `XGDLog(Error)`.
- **wxWidgets 3.2+/3.3+ `wxTextCtrl` Assertion in GUI**:
  - Replaced invalid `SetLabel()` / `GetLabel()` calls on `status_field_` (`wxTextCtrl`) with `ChangeValue()` / `GetValue()`, eliminating debug alert assertion popups on startup and stage updates.

---

### Merged Upstream PRs
- **PR #10 (Linux Build & Modern Standard Headers)**:
  - Added missing `#include <algorithm>` in `CCIWriter.cpp` and `CSOWriter.cpp`.
  - Added missing `#include <cstdint>` in `StringUtils.h` and `XGDLog.h`.
  - Updated CMake Linux dependency check to `pkg_check_modules(LZ4 REQUIRED liblz4)`.
- **PR #12 (Exception Handling & Network Diagnostics)**:
  - Incorporated exception message fixes, curl timeouts, and log flushing improvements.
