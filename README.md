# Browser Extensions for Chinese Learning and NotebookLM

Split a book into chapter files before adding it to NotebookLM, or add tone-marked pinyin as you type Chinese in Chrome or Edge. Each extension is installed separately. No build step or dependency installation is needed.

## Pick an extension

| Extension folder | Pick it when you want to… | First thing to try |
| --- | --- | --- |
| [`book-splitter-extension`](book-splitter-extension/README.md) | Choose how to detect chapters and export TXT, Markdown, or HTML. | Open the extension popup, pick a small text-based PDF or EPUB, select an export format, split, then download the chapters. |
| [`notebooklm-chapter-splitter`](notebooklm-chapter-splitter/README.md) | Prepare plain-text chapter files to add to NotebookLM yourself. | Open the extension popup, pick a small text-based PDF or EPUB, split it, then download the chapter files. |
| [`pinyin-extension`](pinyin-extension/README.md) | Add pinyin to Chinese you type into a supported text field. | Refresh an ordinary web page with a text field. Type `你好` with a Chinese input method and confirm that tone-marked pinyin appears. Leave translation off for this check. |

The extension guides above show the Chinese control labels. For scanned PDFs, run OCR before splitting. If a MOBI file does not parse, convert it to EPUB or PDF first.

## Install from source

1. Clone this repository or use **Code → Download ZIP** on GitHub and extract it.
2. Open `chrome://extensions/` in Chrome or `edge://extensions/` in Edge. Turn on **Developer mode**.
3. Click **Load unpacked** and select the extension folder, not the repository root. Open its popup from the browser toolbar. Reload the extension and refresh affected pages after a source change.

The splitters read files selected in their popups and create downloads. They do not upload the resulting chapters to NotebookLM; importing them is a separate action. Check the browser's download settings if it blocks multiple downloads.

## Pinyin and translation privacy

Pinyin runs locally. The extension requests broad site access to find supported input fields. Remote translation is off by default. If you enable English translation in the popup for the current site, eligible Chinese text typed there can be sent to Google Translate (`translate.googleapis.com`). Turn it off in the same popup. Do not enable translation where you type confidential or personal information.

## Verify changes

CI uses Node.js 22. Run from the repository root:

```bash
node --test tests/*.test.js
```

The tests use synthetic text and mock the PDF reader, popup DOM, download API, and translation transport. They check chapter detection, export behavior, file-selection races, download request errors, and translation consent without opening a browser or calling remote APIs. For browser verification, load each extension, try the steps above, and check that the expected files actually appear in Downloads. The mock tests do not verify installation or completed downloads.

[MIT License](LICENSE) · [Reporting security issues](SECURITY.md)
