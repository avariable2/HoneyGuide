# HoneyGuide

**Ask questions about your documents, with source-linked answers in a native macOS menu bar app.**

Built with SwiftUI, HoneyGuide combines document extraction, local search and a locally hosted language model. You choose a file or folder, ask a question, and get an answer with references back to the material it used.

Local inference through Ollama is the default. An optional Claude Code engine is available, with different privacy boundaries.

## What it does

- **Search selected sources:** work with an explicitly chosen file or folder, not unrestricted access to your Mac.
- **Check the evidence:** references identify the source file and its page, sheet or lines. References to passages the model has not consulted are rejected.
- **Read different formats:** text, Markdown, code, CSV/TSV, PDF, images, DOCX, XLSX and Apple Pages documents.
- **Handle scans:** PDFKit extracts PDF text; Apple Vision provides OCR where needed.
- **Inspect visual content:** compatible local vision models can inspect PDF pages and images to interpret charts and diagrams.
- **Keep control:** cancel indexing or generation, refresh changed sources, pause source search, or clear saved sources and indexes.

## How it works

```text
Selected file or folder
        |
        v
Text extraction / Apple Vision OCR
        |
        v
Local SQLite FTS5 index + BM25 search
        |
        v
Relevant passages + scoped read-only tools
        |
        v
Ollama model -> answer with source references
```

Retrieval uses full-text search rather than an embedding service. Documents are processed incrementally, with explicit limits on indexing, model context and tool calls.

The local model's document tools are read-only and scoped to the selected sources. They do not provide shell execution or file modification. A valid reference makes an answer easier to check; it does not prove that the model interpreted the source correctly.

## Requirements

- Apple Silicon Mac running **macOS 14 or later**.
- **Swift 6.2 or later** and compatible Apple developer tools to build from source.
- At least **8 GB of memory**; memory pressure is a concern on 8 GB machines.
- Approximately **12 GB of free storage** for model setup.
- Internet access for the initial runtime and model downloads.

The installer selects a local Qwen model based on available physical memory. Performance and stability on a physical M1, particularly with 8 GB of memory, remain to be measured. See the [technical documentation](HONEYGUIDE.md) for model selection and hardware caveats.

## Install and launch

Review the source and installation scripts before running them: installation builds executable code and can download Ollama and model weights.

```sh
git clone https://github.com/avariable2/HoneyGuide.git
cd HoneyGuide
bash scripts/install.sh
open ~/Applications/LocalMenu.command
```

The installer checks the platform and toolchain, builds the arm64 app, prepares the local runtime and installs the app and launcher in `~/Applications`. It does not require administrator privileges or add a login item.

**Why LocalMenu?** The Swift package, executable, launcher and storage paths retain the project's former internal name, `LocalMenu`. This is expected; HoneyGuide is the product name.

Use the launcher to start the local server when needed. Closing the interface does not automatically stop an Ollama server started by the launcher. Existing Ollama installations are not forcibly replaced or reconfigured.

## First question

1. Open the menu bar panel.
2. Use the paperclip to choose a file or folder and wait for indexing to finish.
3. Ask a question about those sources.
4. Check the cited passages before relying on the answer.

For an initial trial, use synthetic or non-sensitive documents. For example, select a sample report and ask: **“What deadline does this report specify? Cite the source.”**

Source permissions and extracted indexes persist between launches. Refresh sources after editing documents; the app does not continuously watch the filesystem. Use **Tout effacer (sources et index)** to remove the saved selection and local indexes without modifying the original documents.

## Privacy: local and cloud are different

| Engine | Processing boundary |
| --- | --- |
| **Local Ollama, default** | Inference requests use the loopback endpoint. Document search and OCR run locally. Use a trusted Ollama server with cloud features disabled; existing server settings need to be checked separately. |
| **Claude Code, optional** | Questions, file names and document content read by the engine can be sent to Anthropic through the connected Claude Code account. This is not an on-device mode. |

Extracted text and saved source permissions are stored under `~/Library/Application Support/LocalMenu/Sources`. Private filesystem permissions restrict access, but **the indexes are not encrypted by the app**. Consider FileVault and the contents of your backups when handling sensitive material.

The app does not save conversations. Ollama and the optional cloud provider have their own storage and data-handling behavior. Clearing an index does not guarantee secure erasure from SSDs, backups or memory.

## Development and verification

From the repository root:

```sh
# Installer tests using a simulated environment
python3 -m unittest discover -s scripts/tests -v

# Swift tests, without requiring Ollama
swift test

# Build the app bundle
bash scripts/build-app.sh
```

Optional live-model and large-document checks are documented in [HONEYGUIDE.md](HONEYGUIDE.md#vérifier). They have additional runtime requirements; running the standard tests alone does not validate model behavior.

The project uses Swift Package Manager and native Apple frameworks, including SwiftUI, PDFKit and Vision, with SQLite for retrieval. The package defines separate `LocalLLM` and `LocalMenu` targets and corresponding test targets.

## Limitations

- OCR, retrieval and model answers can be incomplete or incorrect. A search with no results is not proof that the information is absent.
- Complex layouts, protected documents and some Office features have extraction limits. XLSX formulas are not recalculated.
- Local indexes are snapshots, not a live search across the whole Mac.
- Resource limits deliberately bound document processing and tool use.
- The current distribution is ad hoc signed for local use, not notarized or distributed through the App Store.

For supported formats, resource limits, runtime behavior and documented verification conditions, read the [full technical documentation](HONEYGUIDE.md).

---

Built as a native Apple engineering project exploring practical AI, explicit source access and verifiable document workflows. More projects: [avariable2](https://github.com/avariable2).
