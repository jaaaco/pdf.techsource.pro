---
title: Shrinking a PDF offline, and what it costs in quality
description: This tool's compression is lossy by design. Here is how much each preset gives up on real files, and why text PDFs come back unchanged.
date: 2026-12-14
updated: 2026-12-14
locale: en
slug: compress-pdf-file-size-without-losing-quality-offline
tags: [compression, privacy, offline]
---

Half of this request is easy and half is impossible. This site can make a PDF smaller without the file ever leaving your computer. It cannot make it smaller without losing any quality. Compression here re-renders every page as an image, and that loses detail by design. The two presets let you choose how much.

If the file must stay pixel-identical, for example because you will print it, archive it or zoom in closely, skip to the last section. If you need a scan small enough to email, read on.

## What happens to your file

The compressor is Ghostscript compiled to WebAssembly, and it runs inside your browser tab. Your PDF is read from disk into memory, processed there, and offered back as a download. It is not uploaded, and no network request is made while it is processed.

You do not have to take that on trust. Open the compress page, disconnect from the network, then choose your file. If the job needed a server, it would fail at that point.

## Measured results

These figures come from a public benchmark in the repository. Each of five test files was run through both presets.

| File | Preset | Before | After | Change | Time | Pages |
|---|---|---|---|---|---|---|
| photo-3p.pdf | screen | 4.21 MB (4306 KB) | 0.16 MB (162 KB) | -96.2% | 1.0s | 3 → 3 |
| photo-3p.pdf | ebook | 4.21 MB (4306 KB) | 0.83 MB (850 KB) | -80.3% | 1.0s | 3 → 3 |
| scan-150dpi-5p.pdf | screen | 0.62 MB (634 KB) | 0.08 MB (86 KB) | -86.5% | 1.0s | 5 → 5 |
| scan-150dpi-5p.pdf | ebook | 0.62 MB (634 KB) | 0.24 MB (247 KB) | -61.1% | 1.0s | 5 → 5 |
| scan-300dpi-10p.pdf | screen | 3.94 MB (4040 KB) | 0.17 MB (171 KB) | -95.8% | 3.0s | 10 → 10 |
| scan-300dpi-10p.pdf | ebook | 3.94 MB (4040 KB) | 0.47 MB (482 KB) | -88.1% | 2.0s | 10 → 10 |
| scan-clean-300dpi-3p.pdf | screen | 0.93 MB (949 KB) | 0.05 MB (52 KB) | -94.5% | 1.0s | 3 → 3 |
| scan-clean-300dpi-3p.pdf | ebook | 0.93 MB (949 KB) | 0.14 MB (142 KB) | -85% | 2.0s | 3 → 3 |
| text-native-20p.pdf | screen | 0.02 MB (16 KB) | 0.02 MB (16 KB) | +0% | 1.0s | 20 → 20 |
| text-native-20p.pdf | ebook | 0.02 MB (16 KB) | 0.02 MB (16 KB) | +0% | 1.0s | 20 → 20 |

Three things stand out:

- Scans and photos shrink a lot. Every image-heavy file lost most of its size with the screen preset, and ebook still removed more than half in every case.
- No page was lost, and each run took between 1.0s and 3.0s.
- The text PDF did not shrink at all. It was 16 KB before and 16 KB after, with both presets. That is intentional.

## Why a text PDF comes back unchanged

A PDF exported from Word, Google Docs or LaTeX stores letters as font glyphs and lines as vector paths, which is already compact. Our 20-page test file is 16 KB. Turning those pages into pictures would almost certainly make the file bigger. The text would also stop being text: it would blur when zoomed, and you could no longer select or search it. So the tool hands the file back untouched.

If your text-based PDF is still large, the weight is somewhere else, such as embedded photos, full font sets or attachments. Re-rendering is the wrong fix for that, because it would flatten the text along with everything else. Start with the lossless route described at the end.

## Screen or ebook?

**ebook** is the middle ground. It keeps enough detail to read on screen and zoom a little. Use it for a scanned contract, a lease, or photos you want to look at properly. In the benchmark, photo-3p.pdf went from 4.21 MB (4306 KB) to 0.83 MB (850 KB).

**screen** produces the smallest file. Use it to get under an attachment limit, or when the reader will only glance at the pages. In the benchmark, scan-300dpi-10p.pdf went from 3.94 MB (4040 KB) to 0.17 MB (171 KB).

There is no print preset. If the result is going to a printer, use a different tool.

A practical order is to run ebook first, open the result and zoom in on the smallest text on the page. If that text reads cleanly and the size is acceptable, you are done. If the file is still too big, switch to screen and check the result the same way.

## What happens to searchable text

Because every page becomes an image, any text layer in the original is lost, including one added by an earlier OCR run. If you need the compressed file to be searchable, run OCR on it afterwards.

Our OCR benchmark recorded 100.0% word recall on the test scans, but only on the uncompressed files. We have no measurement for compressed output. The screen preset in particular throws away detail that text recognition relies on, so choose ebook if you plan to run OCR afterwards.

## If quality cannot change at all

Some files can be made smaller without changing a single pixel. Lossless tools rewrite the file's structure instead of its images. They remove duplicate and unused objects, pack objects into compressed streams, and recompress data without altering its content. qpdf is a free command-line tool that does this on your own machine, so it also keeps the file off any server.

On a scan, though, expect little from it. Almost all of a scanned file is image data that is already compressed, so lossless optimisation usually saves little. A large reduction on a scanned document means pixels were thrown away, whichever tool did it. This site makes that trade openly, and the table above shows what you get for it.
