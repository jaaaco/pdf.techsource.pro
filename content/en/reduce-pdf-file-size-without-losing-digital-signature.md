---
title: Why compressing a signed PDF breaks its signature
description: A smaller signed PDF is a new, unsigned file. Why that happens, what to do instead, and when compression is worth running at all.
date: 2026-11-30
updated: 2026-11-30
locale: en
slug: reduce-pdf-file-size-without-losing-digital-signature
tags: [privacy, compression, signatures]
---

A digital signature cannot survive compression. The signature is a cryptographic seal over the exact bytes of the file, and any tool that makes the file smaller has to rewrite those bytes. The result is a new document with no valid signature, whichever tool you use, including this one.

You still have useful options. Which ones apply depends on what kind of signature you have and when you can compress.

## Why does compression break the signature?

When someone signs a PDF with a certificate, their software computes a hash of the document's bytes and seals it. A reader recomputes the hash when the file opens. If one byte differs, the seal no longer matches and the reader reports the signature as invalid or the document as modified.

The PDF format does allow changes after signing, but only by appending new data to the end of the file. The original signed bytes stay untouched, which is how a second person can countersign. Appending always makes the file larger. There is no way within the format to make a signed file smaller and keep the seal.

Compression on this site goes further than most: it re-renders every page as an image. Text, form fields and signature data are not carried over as structure. If a visible signature stamp survives the render, it is a picture of a signature, not a signature.

## Which kind of signature do you have?

"Signature" means two different things, and the answer depends on which one you have.

- **A digital (certificate) signature.** Your PDF reader shows a signature panel or a banner such as "Signed and all signatures are valid". This is the kind that breaks.
- **A scanned or pasted signature.** Someone signed on paper and scanned the page, or dropped an image of their signature onto it. It is just pixels. Compression keeps it, at whatever quality the preset allows.

If you are unsure, open the file in a reader that shows signatures. No panel and no banner means you have the second kind, and you can compress freely.

## What works: compress first, sign after

The clean order is to shrink the document before anyone signs it. The signature then seals the small file, and nothing needs to touch it again.

Whether compression helps at all depends on what is inside the PDF. From the public benchmark in the repository:

| File | Preset | Before | After | Change |
|---|---|---|---|---|
| scan-300dpi-10p.pdf | screen | 3.94 MB | 0.17 MB | -95.8% |
| scan-300dpi-10p.pdf | ebook | 3.94 MB | 0.47 MB | -88.1% |
| text-native-20p.pdf | screen | 0.02 MB | 0.02 MB | +0% |
| text-native-20p.pdf | ebook | 0.02 MB | 0.02 MB | +0% |

A scanned contract shrinks dramatically. A contract exported from a word processor, which is what most digitally signed documents are, does not shrink at all: the 20-page text file went in at 16 KB and came out at 16 KB. That is deliberate. Re-rendering vector text as images would only make it bigger and blurrier, so the tool hands it back as it was.

So if your text contract is large, the size is coming from something else, usually embedded images or attachments. Deal with those in the source document before it goes out for signing.

For scans, pick the preset by use. Screen is the smallest and fine for reading on a display. Ebook keeps more detail for zooming in and printing at home. There is no print preset.

## The file is already signed and too big. Now what?

You cannot shrink it without losing the signature, so decide what you actually need.

1. **Keep the signed original as the record.** Send it through a channel that accepts larger files: a shared folder, a file transfer service, or the signing platform's own download link.
2. **Send an unsigned reading copy alongside it.** Compress a copy, name it plainly (for example "contract – reading copy, not signed"), and tell the recipient where the signed original is.
3. **Have it re-signed.** If the recipient needs a file that is both small and signed, compress the unsigned version and ask the signer to sign that one.

Do not send the compressed copy as if it were the signed document. The recipient's reader will flag it, and in a dispute an altered copy is weaker evidence than the original.

## How do you check what you ended up with?

Open the output in a PDF reader with a signature panel. A valid signature shows the signer's name and a valid status. A compressed copy will show no signature, or one marked invalid. Check before you send, not after.

## Why do this in the browser?

Draft contracts are exactly the documents you shouldn't upload to a stranger's server. Compression here runs entirely in your browser: the file is processed in memory on your own machine and never sent anywhere. That makes it a reasonable step for unsigned drafts before they go out for signature.

The same rule applies to every tool on the site. Merge, split and OCR also write a new file, so any of them will invalidate a digital signature. Do that work first, then sign.
