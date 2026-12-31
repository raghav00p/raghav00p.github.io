# HTML Applications

A collection of small, browser-based tools hosted with GitHub Pages. Most applications run entirely in your browser and do not require installation or a backend.

## Applications

| Application | Description | Source |
| --- | --- | --- |
| [Local LFM Chat](https://raghav00p.github.io/Chat2.html) | Run a local language model in the browser with WebGPU or CPU support. | [Chat2.html](Chat2.html) |
| [Qwen Chat](https://raghav00p.github.io/chat.html) | A browser chat interface backed by the Qwen model. | [chat.html](chat.html) |
| [Flashcards](https://raghav00p.github.io/flashcards.html) | Create categories and flip-based study cards with IndexedDB storage. | [flashcards.html](flashcards.html) |
| [Browser Inspector](https://raghav00p.github.io/inspector.html) | Inspect browser storage, IndexedDB, caches, and related client-side data. | [inspector.html](inspector.html) |
| [Memory Game](https://raghav00p.github.io/memory.html) | A responsive matching game with multiple difficulty levels and session stats. | [memory.html](memory.html) |
| [JavaScript Runner](https://raghav00p.github.io/javascript.html) | Write JavaScript, execute it instantly, and keep code in local storage. | [javascript.html](javascript.html) |
| [PDF Extractor for AI](https://raghav00p.github.io/pdf.html) | Extract PDF text, OCR scanned pages, detect objects, and export AI-ready text. | [pdf.html](pdf.html) |
| [Image to WebP](https://raghav00p.github.io/webp.html) | Compress images to WebP, targeting a size of 20 KB or less. | [webp.html](webp.html) |
| [Permanent HTML Host](https://raghav00p.github.io/host.html) | Select an HTML file and store it locally for automatic loading on return visits. | [host.html](host.html) |

## Run locally

Open any `.html` file directly in a browser, or serve the repository with a local static server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Privacy

Several tools process files and data locally in the browser. Some applications may load libraries or models from external CDNs or download model files; use of those features depends on the app and your network connection.
