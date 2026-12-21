---
title: Pulling pages out of a PDF without uploading it
description: How to extract specific pages from a PDF in your browser, offline and for free, what survives the copy, and what to do when the result is still too big.
date: 2026-12-21
updated: 2026-12-21
locale: en
slug: extract-pages-from-pdf-free-offline
tags: [split, privacy, offline]
---

## The short answer

Open the [Split tool](/split), drop in your PDF, choose the pages you want, and download the new file. That's all. The file is read and rewritten inside your browser tab by pdf-lib, a JavaScript PDF library. Nothing gets sent to a server. You need a network connection only to load the page the first time. After that, the extraction runs with no connection at all.

You don't have to take that on trust. You can check it yourself, as the next section shows.

## How to check that nothing is uploaded

"We don't upload your files" costs nothing to say. These two checks cost you about a minute:

1. **Airplane mode.** Load the Split page, then turn off Wi-Fi or unplug the cable. Run the extraction. If it finishes and you can download the file, no server was involved.
2. **The Network tab.** Open your browser's developer tools (F12), go to Network and clear the list. Then drop in your file and extract. No request carrying your document should show up. Requests made when the page itself loaded are scripts and fonts, and they happened before you picked a file.

Either check is worth doing before you put a contract, a medical record or an ID scan into any online tool, this one included.

## What extraction actually does

Extracting pages isn't printing them to a new PDF, and it isn't converting them. The selected pages, with their text, vector drawings, fonts and images, are copied as objects into a fresh document. So:

- Text stays text. You can still select and search it.
- Images keep their original pixels. Nothing is recompressed.
- Page size and orientation stay the same.

Some things belong to the document rather than to a single page. Those usually don't come along:

- **Digital signatures.** A signature covers the exact bytes of the original file. Any new file built from its pages is no longer what was signed, so the signature is gone or reads as invalid. If you need to prove a page came from a signed document, keep the original and send it alongside.
- **Bookmarks and the outline.** The outline points into the old document's page tree. Expect the extracted file to have no bookmarks.
- **Form fields.** Fields are tied to a document-level form object, so they may come through broken or flattened. If the form needs to stay fillable, test the result before you rely on it.

If any of these matter for your job, extraction is the wrong tool. Keep the full original instead.

## Why the extracted file can still be large

Pulling 3 pages out of 200 doesn't make the file shrink in proportion. Fonts and images shared across pages are copied in full whenever one of your chosen pages uses them. And if the source is a scan, every page is a full-resolution photograph, so 3 scanned pages can easily be several megabytes.

When the file has to fit an email attachment limit or an upload form, run the extracted file through the [Compress tool](/compress) as a second step. Like Split, it works locally. It re-renders each page as an image at a lower resolution, which is why it helps so much on scans. These are measured results from the site's public benchmark:

| File | Preset | Before | After | Change | Time |
|---|---|---|---|---|---|
| scan-150dpi-5p.pdf | screen | 0.62 MB | 0.08 MB | -86.5% | 1.0s |
| scan-150dpi-5p.pdf | ebook | 0.62 MB | 0.24 MB | -61.1% | 1.0s |
| scan-300dpi-10p.pdf | screen | 3.94 MB | 0.17 MB | -95.8% | 3.0s |
| scan-300dpi-10p.pdf | ebook | 3.94 MB | 0.47 MB | -88.1% | 2.0s |
| photo-3p.pdf | screen | 4.21 MB | 0.16 MB | -96.2% | 1.0s |
| text-native-20p.pdf | screen | 0.02 MB | 0.02 MB | +0% | 1.0s |

The last row matters. A PDF made of real text, like a Word export or an invoice from accounting software, comes back unchanged. That's on purpose. Turning crisp vector text into a picture of text would make it worse and often bigger. If your extracted pages are digital text and the file is still large, the cause is usually embedded fonts or images, and re-rendering won't fix it.

There are two presets. **Screen** gives the smallest file and suits reading on a monitor. **Ebook** keeps more detail when small print or photos have to stay legible. There is no print preset. If the pages are going to a printer, send them uncompressed.

## A practical order of operations

For a scanned document you want to share part of:

1. **Extract** the pages you need with Split.
2. **Compress** the result with the ebook preset, and check that small print is still readable. Move to screen if you need it smaller.
3. **OCR** it if the recipient needs to search or copy text. In the benchmark, OCR found every word on the test scans (100.0% word recall). It took 2.0s on the 3-page scan and 5.0s on the 10-page one.

Do the extraction first. Compressing or OCR-ing pages you're about to throw away is wasted work.

For a digital, text-based PDF, step 1 is usually all you need.

## What this tool won't do

It won't keep a signature valid. It won't rebuild bookmarks. It won't let you pick pages from several files in one step. For that, extract from each file and then use [Merge](/merge). It also won't edit the content of a page: extraction only moves whole pages. If you need to blank out part of a page, that's redaction, which is a separate job.
