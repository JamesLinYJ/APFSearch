<p align="center">
  <img src="Resources/Brand/AppIcon.svg" width="112" height="112" alt="">
</p>

<h1 align="center">APFSearch</h1>

<p align="center"><strong>Local file search for macOS</strong><br>All-Purpose File Search · macOS 14+ · <a href="LICENSE">MIT</a></p>

<p align="center">
  <a href="https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.dmg"><strong>Download Universal DMG</strong></a> ·
  <a href="https://github.com/JamesLinYJ/APFSearch/releases/tag/v1.0.1">v1.0.1</a> · <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center"><a href="#getting-started">Getting started</a> · <a href="#search">Search</a> · <a href="#build-from-source">Build from source</a> · <a href="#documentation">Documentation</a></p>

<p align="center">Find a PDF you edited today, even if you forgot its name.<br><code>ext:pdf dm:today</code> &nbsp; → &nbsp; <kbd>Space</kbd> Preview &nbsp; · &nbsp; <kbd>⇧⌘R</kbd> Show in Finder</p>

APFSearch builds its own index of the folders and local APFS volumes you choose. The Mac app and command-line client search the same index without relying on Spotlight.

## Getting started

1. **Install.** Open the [Universal DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.dmg), drag APFSearch to Applications, then open the app. [Other downloads](#download) · [Build and sign your own copy](#build-from-source)
2. **Choose what to index.** Start with a folder you know contains PDFs: choose **Index → Choose Index Folders…**, select it, and click **Start Indexing**. You can also select local APFS volumes.
3. **Try a search.** Enter `ext:pdf`. Add `dm:today` to see only PDFs modified today. Select a result and press <kbd>Space</kbd> to preview it.

> **Missing a file?** Check **Index → Index Scope and Coverage…** first. A gap can reflect an earlier scan failure as well as a permission issue. If prompted, allow background activity in **System Settings → General → Login Items**. Grant Full Disk Access only if the selected scope needs it. APFSearch skips cloud placeholders rather than downloading them.

## Search

| Find | Type |
| :--- | :--- |
| A name containing “invoice” | `invoice` |
| PDF or DOCX files with “Documents” in the path | `path:Documents ext:pdf;docx` |
| Files over 10 MiB modified today | `file: size:>10mb dm:today` |
| Names containing “annual report” or “invoice” | `"annual report" \| invoice` |
| PDFs without “draft” in the name | `ext:pdf !draft` |
| Names starting with “report” followed by digits | `regex:^report[0-9]+` |
| PDFs containing the phrase “annual report” | `ext:pdf content:"annual report"` |

Spaces mean **AND**, `|` means **OR**, and `!` excludes a term. In a size filter, `1mb` means 1,048,576 bytes. For a content search, add an extension or path to limit how many files need reading. Text, code, PDF, DOCX, XLSX, and PPTX extraction runs on demand and may take longer than a name search.

### From Terminal

Open the installed app and choose an index scope first. The bundled CLI returns JSON. Its `search` command requests the first 200 results.

```sh
cli=/Applications/APFSearch.app/Contents/MacOS/apfsearch-cli
"$cli" status
"$cli" search 'ext:pdf dm:today'
```

## Features

| In the results table | Shortcut |
| :--- | :--- |
| Preview with Quick Look / open | <kbd>Space</kbd> / <kbd>Return</kbd> |
| Show in Finder / copy path | <kbd>⇧⌘R</kbd> / <kbd>⇧⌘C</kbd> |
| Bookmark the current search | <kbd>⌘D</kbd> |
| Add another sort column | <kbd>⇧</kbd> + click a column heading |

- **Review changes** before you rename, copy, move, or trash files. Check conflicts and operation history in the app.
- **Compare files** with duplicate checks and image or media properties. Export a file list to search it offline.
- **Switch languages.** The interface supports English (the fallback), Simplified and Traditional Chinese, Japanese, Korean, Russian, Spanish, and Portuguese. Regional settings control number and date formats.

## Download

**[v1.0.1](https://github.com/JamesLinYJ/APFSearch/releases/tag/v1.0.1)** · macOS 14 or later · [SHA-256 checksums](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/SHA256SUMS.txt)

| Mac | Installer or archive |
| :--- | :--- |
| **Universal** (both architectures) | [DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.dmg) · [ZIP](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.zip) |
| Apple Silicon (M series) | [DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-AppleSilicon.dmg) · [ZIP](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-AppleSilicon.zip) |
| Intel Mac | [DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Intel.dmg) · [ZIP](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Intel.zip) |

Choose Universal if you're unsure. Apps and DMGs are Developer ID signed and notarized by Apple. ZIPs contain the app with its notarization ticket attached. Intel code has run under Rosetta; validation on physical Intel Macs and macOS 14 is still limited.

[What's new in 1.0.1](docs/releases/1.0.1.md): selecting a result no longer waits for synchronous filesystem lookups in the path bar. This release also fixes icon sizing and reduces repeated work during large batches of deletions or renames. It doesn't require rebuilding the index.

## Current limitations

- **Compatibility.** APFSearch is independent of voidtools. It does not implement all Everything 1.5 syntax, property functions, duplicate handling, or advanced batch operations.
- **File operations.** Batches are limited to 100,000 items. Quick Look and dragging require loaded rows. An unresolved selection blocks the operation rather than applying it to only part of the selection. Identical content alone does not establish APFS clone status or recoverable disk space.
- **Coverage and performance.** An invalid or overflowing cache journal can require a slower recovery from SQLite. Some snapshot and sorting work still grows with the index. Full-volume coverage, crash and event-loss recovery, whole-machine latency, and installed-app behavior still need testing under real workloads.

<details>
<summary><strong>Where the index lives and how it works</strong></summary>

The app stores its index and settings (format 1) in `~/Library/Application Support/APFSearch/v1`. Upgrades from 0.1.6 keep that data. Earlier development data elsewhere is left untouched. Before uninstalling, unregister the background service and disable launch at login. Keep the directory to preserve your settings and index.

Swift provides the AppKit search window and SwiftUI settings. The Rust core starts FSEvents before traversal, scans with `getattrlistbulk`, and reconciles changes against the filesystem. It keeps separate entries for hard links and doesn't descend through directory symlinks. No root access, kernel extension, or SIP change is required.

SQLite in WAL mode is the source of truth. Each query uses one immutable snapshot. The derived cache can be rebuilt. The engine uses substring candidates, Roaring bitmaps, numeric columns, Unicode normalization, case folding, and PCRE2. Content extraction and hashing can be cancelled separately.

In a [five-round comparison](docs/SHARED_PATH_LAYOUT.md#acceptance-results) with 5,692,629 entries, the shared-path layout reduced median resident memory after queries by 49.5% versus the previous compact-column candidate, not version 0.1.3. Physical footprint barely changed. This was one Apple Silicon workload, not a system-wide guarantee.

</details>

## Build from source

From the repository root on macOS, use stable Rust, Python 3, and Xcode with the **macOS 26+ SDK**, Swift, and `xcstringstool`. The app's **deployment target is macOS 14**. [Toolchain checks](docs/BUILD_TOOLCHAIN.md)

```sh
# Install both macOS compilation targets once.
rustup target add aarch64-apple-darwin x86_64-apple-darwin

# Compile the app, service, and CLI without signing or installing.
APFSEARCH_COMPILE_ONLY=1 ./build.sh
```

This builds the universal app, indexer, and CLI without installing them. The script prints the path to `APFSearch-build/APFSearch.app` in your system temporary directory.

**To run the XPC service**, sign the app, CLI, and indexer with the same trusted Apple Developer team identity. Replace the example identity below. Unsigned and ad-hoc builds cannot authenticate. Distribution also requires [notarization](docs/DISTRIBUTION.md).

```sh
APFSEARCH_SIGN_IDENTITY='Developer ID Application: Your Name (TEAMID)' ./build.sh
```

<details>
<summary><strong>Build options and validation</strong></summary>

- Choose a single architecture with `APFSEARCH_ARCHITECTURES=arm64` or `APFSEARCH_ARCHITECTURES=x86_64`. Use `DEVELOPER_DIR` to select Xcode.
- Set `APFSEARCH_BUILD_DIR` to a directory you own. The workspace checks reject unsafe ancestors, symlinks, and output entries writable by other users.
- The app build and tests use [the shared deployment target](scripts/build_configuration.py). Standalone Cargo commands run from `core/` use [separate defaults](core/.cargo/config.toml). The build uses `core/Cargo.lock` and statically links SQLite and PCRE2.
- The Rust package is `apfsearch-core`. See [application identity](macos/ApplicationIdentity.swift) for the app, service, and CLI bundle identifiers.

```sh
cargo fmt --manifest-path core/Cargo.toml --check
PCRE2_SYS_STATIC=1 MACOSX_DEPLOYMENT_TARGET=14.0 cargo test --locked --manifest-path core/Cargo.toml -- --test-threads=1
APFSEARCH_SWIFT_ONLY=1 ./tests/run.sh
python3 tests/run_search_window_tests.py --report validation/search-window.json
python3 tests/run_feature_tests.py
python3 tests/check_localization.py
```

The tests use isolated fixtures. GUI tests require WindowServer. Controller tests alone don't cover foreground animation or input methods. Synthetic scale tests and benchmarks against a live index are opt-in. Keep local paths, reports, indexes, file lists, logs, and signing material out of commits.

</details>

## Documentation

| Topic | Guides |
| :--- | :--- |
| Search and indexing | [Core interface](core/README.md) · [Incremental indexing](docs/INCREMENTAL_INDEX.md) · [Snapshot sharing](docs/SNAPSHOT_SHARING.md) |
| App behavior | [File operations and updates](docs/WORKFLOWS.md) · [Localization](docs/LOCALIZATION.md) · [Artwork](Resources/Brand/README.md) |
| Contributing | [Contributor guide](AGENTS.md) · [Validation workflow](.github/workflows/validate.yml) · [Distribution](docs/DISTRIBUTION.md) |

## License

Original code and artwork use the [MIT License](LICENSE). Keep the copyright and permission notices when redistributing. The software comes without warranty. Dependencies retain their [own licenses](THIRD_PARTY_NOTICES.txt).
