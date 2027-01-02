# Homebrew Tap

Homebrew formulae maintained by Kento Yanagisawa.

## codex-notify

Play local macOS sounds when Codex requests approval or completes a turn:

```bash
brew install KentoYana/tap/codex-notify
codex-notify install
brew services start codex-notify
```

See [KentoYana/codex-notify](https://github.com/KentoYana/codex-notify)
for configuration and troubleshooting.

## BibCollect

Collect exported `.bib`, `.bibtex`, and `.ris` files into a single
`today.bib`, while organizing associated PDF files:

```bash
brew install KentoYana/tap/bibcollect
bibcollect --path ~/Downloads/citations
```

See [KentoYana/BibCollect](https://github.com/KentoYana/BibCollect) for usage
and release notes.

## SpotScanner

Install SpotScanner 8.1.0 with the fully qualified formula name:

```bash
brew install KentoYana/tap/spotscanner
```

Alternatively, tap the repository first:

```bash
brew tap KentoYana/tap
brew trust --formula KentoYana/tap/spotscanner
brew install spotscanner
```

The formula uses Homebrew-managed Python, NumPy, and OpenCV. It does not use or
modify the user's system Python, pyenv installations, or global pip packages.

### SpotScanner dependency policy and verification

SpotScanner 8.1.0 uses Python 3.15, matching the current Homebrew
OpenCV bindings. Its virtual environment shares Homebrew's NumPy and OpenCV.
The upstream pip package retains its exact NumPy and `opencv-python-headless`
pins for reproducibility; the Formula deliberately installs the package with
`--no-deps` and uses Homebrew's native libraries instead. The two distribution
runtimes are validated separately. A pip dependency-version assertion or
`pip check` against the upstream metadata is not a Homebrew compatibility test.

Update and verify an existing installation:

```bash
brew update
brew upgrade KentoYana/tap/spotscanner
brew test KentoYana/tap/spotscanner
```

The Python compatibility fix first shipped as SpotScanner `8.0.1_1`
(8.0.1 revision 1). The commands above upgrade 8.0.2 and earlier installations
to 8.1.0. Check that `spotscanner --version` reports `8.1.0` and
`brew list --versions spotscanner` includes `8.1.0`.

Version 8.1.0 uses integer arithmetic when resizing binary masks. It preserves
the earlier 8.0.2 macOS arm64 results on the
[validation collection](https://github.com/KentoYana/SpotScanner/blob/v8.1.0/docs/resize-validation.md).
Results can differ from 8.0.2 with a different OpenCV build, even when the
diagnostic images match. Record the application and dependency versions
when comparing measurements.

The [SpotScanner Homebrew workflow](.github/workflows/spotscanner.yml) runs on
macOS for Formula or workflow changes, every January 1 and July 1 at
03:23 UTC (12:23 JST), and through **Actions → SpotScanner Homebrew → Run workflow**. It refreshes
Homebrew metadata, registers and verifies the exact checked-out tap commit,
checks that OpenCV and SpotScanner declare the same Python minor version,
installs current dependencies and the Formula, imports the installed runtime,
and runs `brew test` for both analysis modes. The test exercises JPEG writing
separately and analyzes a fixed synthetic JPEG. It checks diagnostic images,
CSV structure, coordinates and all 120 expected values. Runtime versions, paths,
and installation/test logs are retained as workflow artifacts for 30 days.

Scheduled runs use the default branch. The workflow uses targeted dependency
installation, without a global `brew upgrade` or cleanup. It supplements the
application repository's pip CI; synthetic tests do not replace the real-image
regression procedure documented in the application repository.

When Homebrew changes OpenCV's Python minor version, review the failure and
update the Formula's Python dependency and venv interpreter together, increment
the Formula revision, and rerun both `brew test` and real-image regression.
Do not loosen pip pins or numerical expectations merely to make CI pass.

## BibDesk RAG

Search a BibDesk library, PDFs and supplementary files from Codex using a local,
read-only MCP server:

```bash
brew install KentoYana/tap/bibdesk-rag
bibdesk-rag --setup
```

BibDesk RAG includes local multilingual title/abstract semantic retrieval
and read-only extraction of DOCX, PPTX, DOC, XLS, TeX, Keynote, Pages and Numbers.
Legacy DOC/XLS and iWork return partial extraction with explicit limitations;
images and videos are excluded. Per-file and total container-expansion defaults
are both 200 MiB; existing explicit settings are preserved on upgrade. See the
[format scope](https://github.com/KentoYana/BibDeskRAG/blob/main/docs/file-formats.md).
No-argument usage includes the version, author and terminal colors.

Interactive setup selects your `.bib`, offers semantic retrieval and explicit
model acquisition, creates or reuses the shared SQLite index, and optionally
registers the local MCP server in Codex. Keyword retrieval remains the default.
Model-loading and indexing progress use matching bars on separate lines.
Existing configuration and index data are retained. For a custom configuration
location, select it before setup:

```bash
bibdesk-rag --config use "/absolute/path/to/config.toml"
bibdesk-rag --setup
```

Codex CLI is optional. Setup asks for confirmation before registration and shows
manual app connection details if the CLI is unavailable or registration is
skipped. See the [Codex connection guide](https://github.com/KentoYana/BibDeskRAG/blob/main/docs/codex.md)
for manual registration and connection diagnostics.

Follow the [BibDesk RAG setup guide](https://github.com/KentoYana/BibDeskRAG#homebrewで導入してcodexから使う)
for the full setup and manual CLI procedures. The Formula uses Homebrew-managed
Python in its own environment; users do not need to configure pyenv or global
pip. Original libraries and linked files remain read-only. Configuration and
indexes are stored outside the Cellar and are retained during upgrades and
uninstall.

Apple Silicon includes checksum-locked inference dependencies in that same
environment. Model weights are not bundled; after explicit initial acquisition,
indexing and retrieval work offline. Pip users can choose the optional semantic
extra. See the [semantic search guide](https://github.com/KentoYana/BibDeskRAG/blob/main/docs/semantic-search.md).

```bash
bibdesk-rag --index update
bibdesk-rag --index check
bibdesk-rag --paper search "相同組換え修復" --mode semantic
```

The `--index` commands manage bibliography, text and enabled vectors together.
When upgrading from 0.7.1 to 0.7.2, run `bibdesk-rag --index update` to
refresh PDFs and ZIPs once. The existing index remains searchable until then.
Unchanged unrelated attachments are reused. For older indexes,
an explicit update or rebuild migrates schema 1 or 2 to schema 3. Keep a backup
of the closed database if you need to return to an older app that cannot read
schema 3. The nine read-only MCP tools include `semantic_search_papers`,
`similar_papers` and `get_index_status`.

Run `bibdesk-rag --web-open=''` to open or restart the local search interface.
**Open in Skim** opens a PDF from a search result card. The server
stops after one hour of inactivity across all tabs for the same configuration.

Update an existing installation:

```bash
brew update
brew upgrade KentoYana/tap/bibdesk-rag
bibdesk-rag --version
brew test KentoYana/tap/bibdesk-rag
```

Restart the Codex MCP connection after an upgrade. Normal registration uses the
stable executable path without arguments and follows the selected configuration.

To stop using BibDesk RAG, remove its MCP registration with
`codex mcp remove bibdesk-rag` or through the app settings, close active Codex/MCP
sessions, then run:

```bash
brew uninstall KentoYana/tap/bibdesk-rag
```

This removes the application and its dedicated Python environment. Your BibDesk
originals, configuration and search index remain. See the
[removal guide](https://github.com/KentoYana/BibDeskRAG#アンインストール)
for optional removal of derived data and of a Codex CLI installed only for this
tool. Keep the shared tap and other packages if you still use them.

The [BibDesk RAG Homebrew workflow](.github/workflows/bibdesk-rag.yml) runs on macOS
when its Formula or workflow changes, and through **Actions → BibDesk RAG Homebrew
→ Run workflow**. It registers and verifies the checked-out tap commit, checks
the Formula, tests fresh installation and upgrade from 0.7.1 on separate
runners, and runs CLI/MCP retrieval tests using generated
PDF, CSV and document fixtures. Tests verify source preservation and detailed citations;
they do not require a personal library. Logs are retained for 30 days.

## LiteratureDigest

Collect scientific RSS/Atom entries, edit them into concise Japanese articles with
Sarashina, and serve a local RSS feed for NetNewsWire:

```sh
brew install KentoYana/tap/literature-digest
literature-digest init
```

Register feeds and an API key using the [Japanese setup guide](https://github.com/KentoYana/LiteratureDigest#readme).
Installation does not start background processes. Homebrew manages an isolated
Python environment; configuration, SQLite articles, logs and Keychain credentials
remain outside the Cellar during upgrades and uninstall.

```sh
brew upgrade KentoYana/tap/literature-digest
brew test KentoYana/tap/literature-digest
# Before uninstalling:
literature-digest service uninstall
brew uninstall KentoYana/tap/literature-digest
```

The [LiteratureDigest Homebrew workflow](.github/workflows/literature-digest.yml)
checks the exact Tap commit on macOS, audits and installs the published source
archive, and tests the CLI and bundled templates without an API key.
The Formula is generated from the application's checksummed release using
`scripts/render_formula.py`; see the [release procedure](https://github.com/KentoYana/LiteratureDigest/blob/main/docs/RELEASING.md).
