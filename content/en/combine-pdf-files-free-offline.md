---
title: Merging PDFs in your browser with no upload or account
description: How to combine PDF files for free without sending them to a server, what merging changes, and what to do when the result is too big to send.
date: 2026-12-24
updated: 2026-12-24
locale: en
slug: combine-pdf-files-free-offline
tags: [merge, privacy, offline]
---

Open the [Merge tool](/merge) and drop in your PDFs. Check that they are listed in the order you want, then press merge and download the result. The files never leave your computer. The merge runs in your browser, in a Web Worker, using the pdf-lib library. Nothing gets uploaded, you don't need an account, and nobody puts a watermark on the output.

That covers the job. The rest of this page explains how to check the privacy claim yourself, what merging does to a PDF, and what to do when the combined file is too large to email.

## How can you tell nothing was uploaded?

Don't take the site's word for it. You can check it two ways.

1. **Go offline.** Load the Merge page once, then turn off Wi-Fi or unplug the cable. Add your files and merge them. If the download still arrives, no server took part in making it. The site is built to work offline and shows a banner when you have no connection.
2. **Watch the network.** Open your browser's developer tools, go to the Network tab, and clear it. Then run the merge. You will see no request that carries your file's contents.

The second check is worth doing on any "free online PDF merger". Many of them upload your file, merge it on a server, and send it back. They may delete it afterwards. Their marketing tells you nothing about that. The Network tab tells you whether the file left your machine in the first place.

## What happens to the pages when you merge?

Merging copies pages from each source file into one new document. The pages are not re-rendered and their content is not re-encoded. Text stays selectable, vector drawings stay sharp, and scanned images keep their original pixels. If a page looked fine before the merge, it looks the same after.

There are a few things you should know before you rely on the output:

- **Digital signatures don't survive.** A signature certifies one exact sequence of bytes. The merged file is a different file, so any signature from the sources no longer validates. If the signed document is what matters, send it separately.
- **Password-protected files need unlocking first.** A PDF with an open password can't be read until it is decrypted. Remove the protection in a program where you know the password, then merge the unlocked copy.
- **Bookmarks and form fields may not carry over cleanly.** Open the merged file and check them before you send it. This matters most for fillable forms, because merged fields can stop working.
- **Size is roughly the sum of the inputs.** Merging doesn't compress anything. Three files of a few megabytes each produce one file of about their combined size, sometimes a bit more if they share fonts or images that end up stored twice.

Very large batches are limited by your browser's memory, not by any account tier. If a merge stalls on a big set of files, merge them in two halves, then merge the halves.

## The merged file is too big to send. Now what?

Run it through [Compress](/compress) as a second step. It also works offline. Whether it helps depends on what is inside your PDF.

The compressor re-renders each page as an image at a lower resolution. That works very well on scans and photos. On a PDF that was exported from a word processor, it does nothing, on purpose: re-rendering clean vector text as an image would make the file worse and the text blurry. Those files come back unchanged.

These are the results from the site's public benchmark:

| File | Original | Screen preset | Ebook preset |
|---|---|---|---|
| photo-3p.pdf (3 pages) | 4.21 MB | 0.16 MB (-96.2%) | 0.83 MB (-80.3%) |
| scan-300dpi-10p.pdf (10 pages) | 3.94 MB | 0.17 MB (-95.8%) | 0.47 MB (-88.1%) |
| scan-clean-300dpi-3p.pdf (3 pages) | 0.93 MB | 0.05 MB (-94.5%) | 0.14 MB (-85%) |
| scan-150dpi-5p.pdf (5 pages) | 634 KB | 86 KB (-86.5%) | 247 KB (-61.1%) |
| text-native-20p.pdf (20 pages) | 16 KB | 16 KB (+0%) | 16 KB (+0%) |

Every run kept its page count. The longest took 3.0s, on the ten-page 300 dpi scan with the screen preset.

There are two presets. **Screen** gives the smallest file, and fine print can get soft. **Ebook** keeps more detail at a larger size. Try ebook first if the document has small text you need to read, and go to screen only if ebook still isn't small enough. There is no print preset. If the file is going to a printer, send it uncompressed.

## A practical order of operations

When you combine scans for an application, a claim or an archive, do the steps in this order:

1. **OCR the scans first** if you want the text to be searchable. On the benchmark scans, the site's [OCR](/ocr) recovered every word (100.0% word recall), and each run took between 2.0s and 5.0s.
2. **Merge** the files into one document in the order you need.
3. **Compress** the merged file if it is over the upload or email limit.
4. **Open the result** and check the page order, legibility and page count before you send it.

Each of those steps runs on your own machine, and you can do all four with the network cable unplugged.
