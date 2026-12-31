# View-Only PDF Exporter (Browser Console Script)

A zero-dependency JavaScript console script for saving PDFs rendered in browser-based viewers (such as Google Drive's view-only PDF previewer and PDF.js viewers) directly to a local `download.pdf` file—no extensions, third-party libraries, or external network requests required.

> **Disclaimer:** This script is intended for personal offline backup, accessibility, and archival of documents you already have legitimate access to view. Please respect copyright laws, document owners' permissions, and applicable Terms of Service.

---

## Features

- **Original PDF First:** Automatically checks whether the unmodified PDF is accessible via `PDFViewerApplication` or an embedded PDF source before falling back to page capture.
- **Zero Dependencies:** Generates a valid `%PDF-1.4` file directly in memory using raw JPEG (`/DCTDecode`) image streams—no `jsPDF` or external CDNs needed.
- **Smart Auto-Scrolling & Stability Detection:** Detects the scrollable viewer container automatically, scrolls step-by-step, and waits until each page has fully rendered and stabilized (two identical snapshots) before capturing.
- **Blank-Page Guard & Multi-Pass Retries:** Skips unloaded/blank placeholders by default and runs alternating forward/reverse retry passes if any pages are missed.
- **Strict Completeness Check:** Verifies the captured page count against the viewer's total page count (or prompts you if undetectable) and refuses to save an incomplete PDF.
- **Cancellable & Non-Destructive:** Press `Escape` on the page at any time to stop; automatically restores your original scroll position when finished.

---

## Usage

1. Open the PDF in your browser (e.g., Google Drive preview) and wait for the first page to render.
2. Open **Browser DevTools** (`F12` or `Ctrl + Shift + I` / `Cmd + Option + I`) and switch to the **Console** tab.
   - *Tip:* If the PDF is rendered inside an `<iframe>`, select that frame from the Console's JavaScript context dropdown (usually next to the filter box, defaulting to `top`).
3. Copy the entire contents of [`main`](./main), paste it into the Console, and press **Enter**.
   - *Note:* In Chrome/Edge, if pasting is blocked for the first time, type `allow pasting` and press **Enter** before pasting.
4. **Keep the browser tab active and visible** while the script scrolls through the document. Progress is logged in the Console with the `[PDF]` prefix.
5. If the total page count cannot be auto-detected, enter the total number of pages shown in the viewer when prompted.
6. Once all pages are captured, `download.pdf` will download automatically.

Press **`Escape`** on the document page at any time to cancel the run.

---

## Configuration

You can customize behavior by editing the `opt` object at the top of [`main`](./main) before running it:

```js
const opt = {
  totalPages: 0,         // 0 = auto-detect or prompt
  scrollSelector: "",    // Optional CSS selector, e.g. "#viewerContainer"
  settleMs: 350,         // Delay (ms) after each scroll before scanning
  timeoutMs: 5000,       // Max time (ms) to wait for visible pages to finish rendering
  retries: 2,            // Additional full passes (alternating direction) if pages are missed
  step: 0.72,            // Fraction of viewport height to scroll per step
  quality: 0.96,         // JPEG quality (0.0 – 1.0) for captured pages
  allowBlankPages: false // Set to true if the PDF intentionally has completely blank white pages
};
```

| Option | Default | Description |
| --- | --- | --- |
| `totalPages` | `0` | Expected total page count. Leave `0` to auto-detect from viewer metadata (or prompt). |
| `scrollSelector` | `""` | CSS selector for the scrollable viewer container if auto-detection picks the wrong element. |
| `settleMs` | `350` | Wait time in milliseconds after scrolling so lazy-loaded pages can start rendering. |
| `timeoutMs` | `5000` | Maximum wait time per scroll stop for visible pages to stabilize. Increase on slow connections. |
| `retries` | `2` | Extra scroll passes (reversing direction each pass) to catch any missed pages. |
| `step` | `0.72` | Scroll increment as a fraction of the viewer's visible height. |
| `quality` | `0.96` | JPEG encoding quality for rasterized pages. Lower this for smaller file sizes. |
| `allowBlankPages` | `false` | Allows capturing all-white pages. Keep `false` to prevent capturing unloaded placeholders. |

---

## How It Works

1. **Direct Fetch Attempt:** Checks `window.PDFViewerApplication?.pdfDocument.getData()` and single-document `<embed>`/`<object>`/`<iframe>` PDF sources, verifying valid `%PDF-` / `%%EOF` markers.
2. **Viewer Discovery:** Finds visible rendered `<canvas>` or `<img>` page elements (ignoring thumbnails, toolbars, and hidden nodes) and walks up the DOM to locate the scrollable container.
3. **Scroll & Capture Loop:** Steps through the document, checking each visible page against a 64×64 stability snapshot before encoding the full-resolution page to JPEG on an offscreen canvas.
4. **In-Memory PDF Construction:** Assembles a standards-compliant `%PDF-1.4` document with scaled `/MediaBox` dimensions (clamped to PDF's 14,400 pt limit), `/DCTDecode` image XObjects, and a valid `xref` table, then triggers a browser download via `URL.createObjectURL`.

---

## Troubleshooting

| Console Message | Cause & Fix |
| --- | --- |
| `No pages found. Wait for a page to load and select the PDF frame in DevTools.` | The viewer hasn't finished rendering, or DevTools is targeting the wrong frame. Wait for page 1 to appear and switch the Console context dropdown to the PDF's iframe. |
| `Scrolling stalled. Set scrollSelector.` | Auto-detected container did not scroll. Inspect the scrollable wrapper element in DevTools and set `opt.scrollSelector`. |
| `Mixed page types. Set scrollSelector.` | Both numbered and unnumbered images/canvases were detected. Narrow the target container with `opt.scrollSelector`. |
| `Cannot verify the page count.` / `Page count mismatch.` | Auto-detection disagreed with captured pages. Set `opt.totalPages` explicitly to the page count shown in the viewer. |
| `Missing pages: ... No partial PDF saved.` | Some pages didn't finish loading in time, or are intentionally blank. Increase `settleMs`/`timeoutMs`/`retries`, or set `allowBlankPages: true` if the document contains blank pages. |
| `JPEG encoding failed. Try reducing zoom.` | The rendered page canvas is too large for browser memory. Zoom out in the viewer and re-run. |
| `Browser blocked pixel access. Use the viewer's Download button.` | The browser blocked canvas readout (`SecurityError`) due to cross-origin image restrictions. |

---

## Limitations

- **Image-Based Output:** When the original PDF isn't directly accessible, pages are saved as rasterized JPEG images, so text will not be selectable/searchable unless you run OCR on the output file.
- **Resolution Depends on Viewer Rendering:** Higher zoom levels generally yield sharper captures, at the cost of larger file sizes and memory usage.
- **Modern Browser Required:** Uses modern Web APIs (`checkVisibility`, `AbortSignal.timeout`, `Array.prototype.at`), supported in up-to-date Chromium-based browsers (Chrome, Edge, Brave), Firefox, and Safari.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
