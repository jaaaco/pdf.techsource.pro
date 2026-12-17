---
title: Why split pages lose a PDF's digital signature
description: Extracting pages always invalidates a digital signature. Here is why, what to send instead, and how to split signed files without uploading them.
date: 2026-12-17
updated: 2026-12-17
locale: en
slug: split-pdf-without-losing-digital-signature
tags: [signatures, split, privacy]
---

You can't. No tool can split a signed PDF and keep a valid signature on the extracted pages. That includes Acrobat, online splitters and this site. The signature belongs to the original file, and the original stays valid as long as you leave it unchanged. What you can choose is how you give someone part of the document without misrepresenting what they receive.

## Why the signature can't follow the pages

A PDF digital signature is a cryptographic hash of the file's bytes, encrypted with the signer's private key. The signature records a byte range, which covers the whole file except the signature value itself. To validate it, a reader recomputes the hash over that range and compares the two.

Splitting writes a new file, with different pages, a different object structure and different bytes. The old signature has nothing left to match, so it cannot be carried over. This is not a missing feature. If a signature survived page removal it would be worthless, because anyone could cut a clause out of a signed contract and keep the signature.

The same goes for any other rewrite of the file: merging, rotating and saving, or compressing. Compression on this site re-renders every page as an image, so almost nothing of the original file structure is left.

## What the split file will look like

An extracted page usually ends up in one of two states:

- **No signature.** The signature panel in your reader is empty.
- **A visible stamp with nothing behind it.** If the signature had a visible appearance, such as a name, a date or an image of a handwritten signature, that drawing may be copied along with the page. It is only a picture. It will not verify as a signature.

Before you send an extract, open it in a reader that shows signatures, such as the Signatures panel in Acrobat Reader. Don't describe the extract as signed.

## What about deleting pages as an incremental update?

A signed PDF can be edited by appending an incremental update after the signed bytes. A reader then checks the signature against the original revision and reports that the document was changed after signing. If the signer certified the document and allowed no changes, the signature shows as broken.

The bigger problem is that the original revision is still inside the file, with every page in it. You get neither a smaller file nor privacy for the pages you "removed". Don't use this as a way to split.

## What to send instead

Pick the option that matches what the recipient actually needs.

1. **The whole signed original, with a page reference.** The recipient can verify it. Use this when proof matters: a court, a bank, an auditor, a landlord.
2. **An excerpt plus the original.** Label the excerpt as an unsigned convenience copy, for example "pages 4–6 of the attached signed agreement". The original carries the evidence.
3. **A new signature on the excerpt from the original signer.** If an extract has to stand alone as a signed document, such as an annex filed separately, the signer has to sign that new file.
4. **Split first, then sign.** If you organise the signing, prepare separate files for separate recipients before anyone signs. Each part then gets its own valid signature.
5. **Your own signature on the extract, with care.** That signature attests that you produced the extract. It says nothing about the original signer. It is fine for internal records, but don't present it as theirs.

## Splitting a signed document without uploading it

Once you accept that the excerpt is unsigned, the remaining question is where the splitting happens. Signed files are often the sensitive ones: contracts, salary statements, consent forms, loan agreements. An online splitter means a copy of that file sits on someone else's server, under their retention policy.

This site's Split tool runs in your browser. Pages are extracted with pdf-lib in a Web Worker on your own device. The file is not sent anywhere, and the tool keeps working offline once the page has loaded.

1. Open Split and drop in the signed PDF.
2. Choose the pages or ranges you need.
3. Download the parts.
4. Leave the original untouched. Don't overwrite it with a split part, and don't re-save it from an editor. Keep it read-only if you can.
5. Open each part in a signature-aware reader and confirm that it isn't presented as signed.

The local processing protects the content. It does not protect the signature, and nothing can.

## Quick reference

| What you do | Signature on the original file | Signature on the new file |
|---|---|---|
| Extract or split pages | Valid, if left untouched | None |
| Merge with another PDF | Valid, if left untouched | None |
| Compress | Valid, if left untouched | None |
| Delete pages as an incremental update | Flagged as changed, or broken if certified | Not a separate file |
| Have the signer sign the extract | Valid, if left untouched | Valid, made by whoever signs it |

The signed original is the evidence. Anything you cut from it is a copy, so label it as one.
