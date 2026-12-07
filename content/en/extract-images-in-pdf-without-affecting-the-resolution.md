---
title: Getting a PDF's images out with their original pixels
description: Copy embedded images out of a PDF untouched and offline, why page exports resample, and why compressing first throws pixels away.
date: 2026-12-07
updated: 2026-12-07
locale: en
slug: extract-images-in-pdf-without-affecting-the-resolution
tags: [images, privacy, command-line]
---

pdf.techsource.pro has no image extractor. Its four tools compress, merge, split and OCR. None of them pull embedded images out of a file. For extraction you need a small local program that copies the image data out of the PDF exactly as it is stored. Two free ones do this well, and both run offline, so your file never leaves your machine:

- **pdfimages**, part of poppler (`brew install poppler` on macOS, `apt install poppler-utils` on Debian and Ubuntu).
- **mutool**, part of MuPDF.

Neither one decodes and re-encodes anything. A JPEG inside the PDF comes out as the same JPEG, byte for byte. That is the only way to be sure the resolution has not changed.

## Extracting is not the same as exporting

Most "PDF to image" features render the page. They draw text, vector shapes and images onto a fresh canvas at whatever DPI you pick, then save that canvas. A photo placed in a corner of the page gets resampled to fit the canvas grid. A JPEG gets compressed a second time. Screenshots have the same problem, only worse.

Extraction skips drawing. A PDF stores each image as its own object, with fixed pixel dimensions and an encoding: JPEG, JPEG 2000, Flate, CCITT fax for black-and-white scans, and a few others. An extractor finds those objects and writes them to disk.

## The commands

List the images first, before you write any files:

```
pdfimages -list report.pdf
```

You get one row per image, with page, width, height, colour space, encoding (`enc`) and two PPI columns. Then extract them:

```
pdfimages -all report.pdf out/img
```

`-all` keeps each image in its native format. JPEGs stay `.jpg` and JPEG 2000 stays `.jp2`. Flate-compressed images are written as PNG, which is lossless, so no pixels change. Without `-all`, pdfimages writes PPM and PBM files. Those are lossless too, just bulky.

With MuPDF:

```
mutool extract report.pdf
```

This dumps every image, and every embedded font, into the current folder.

## What "resolution" means for an embedded image

The fixed property is the pixel count: width by height. That is what extraction preserves.

The PPI figure in `pdfimages -list` is different. It describes how large the image is drawn on the page, so the same photo shrunk to a thumbnail shows a high PPI and the same photo stretched across the page shows a low one. That number is not stored in the image itself. When you open an extracted file, compare its width and height with the listing. If they match, nothing was lost.

One consequence: if the image was low-resolution when it went into the PDF, extraction cannot improve it. You get exactly what was embedded, and nothing more.

## Things that will surprise you

- **Transparency comes out separately.** An image with a soft mask is written as two files, the colour image and a greyscale mask. You need to recombine them in an image editor if you want transparency back.
- **Some images come out in pieces.** Some producers cut large images into strips or tiles. You will see several narrow files where you expected one picture.
- **CMYK JPEGs may look inverted** in some viewers. The pixels are intact. The viewer is misreading the colour data.
- **Charts and logos are often not images at all.** Vector artwork has no pixels to extract. To get a bitmap of it you have to render the page, for example with `pdftoppm -png` at a high `-r` value, and accept that you are choosing the resolution yourself.
- **Scans are usually one image per page.** Extracting a scanned PDF gives you each page at the resolution it was scanned at.

## Do not compress before you extract

It is tempting to shrink a large file first. With this site's compressor that destroys exactly what you are trying to keep. Compression here works by re-rendering each page as a new image at lower detail. These are our own benchmark results on a photo-heavy file:

| File | Preset | Before | After |
|---|---|---|---|
| photo-3p.pdf | screen | 4.21 MB (4306 KB) | 0.16 MB (162 KB) (-96.2%) |
| photo-3p.pdf | ebook | 4.21 MB (4306 KB) | 0.83 MB (850 KB) (-80.3%) |
| text-native-20p.pdf | screen | 0.02 MB (16 KB) | 0.02 MB (16 KB) (+0%) |

The page count stayed the same on every run. The photo file shrank because the original image data was replaced. If you extracted images from the compressed copy, you would get the re-rendered pixels, not the originals. The text-only file came back unchanged because it has no images to throw away. That result is deliberate.

Use the compressor on your own copy after you have the originals, or not at all.

## Why do it locally

Online "extract images" services ask you to upload the whole document. That often includes pages you did not need to share: contracts, medical scans, ID photos. pdfimages and mutool read the file on your own disk and make no network requests. If you only want images from a few pages, you can first cut those pages out with the Split tool on this site, which also runs in your browser without uploading anything, and then extract from the smaller file.
