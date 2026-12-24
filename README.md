# CertiSheaf: Bulk Certificate Maker

A single-file, offline web tool that prints a certificate for every name on a list. Paste the names, fill in the details once, and print or save the whole batch as one PDF.

> This repository describes the product and shows how it works. The tool itself is distributed as a Gumroad download, so the application file is not included here.
>
> **Get CertiSheaf:** https://affiliaterum.gumroad.com/l/hxvhof

## The problem

After a training, workshop or event, someone has to make a certificate for every participant. Doing it by hand in a word processor means copying and pasting names one at a time, fixing layouts that break on long names, and checking each page. For 40 participants that is an afternoon, and one typo means reprinting.

## What it does

- Paste one name per line, or paste a spreadsheet with a header row that includes a Name column
- Any other column can be used in the certificate wording, for example `{Grade}`
- Three certificate designs (double border, side band, top and bottom bands) and a colour picker
- Organisation name, title, course or event, date, and up to two signers with roles
- Optional logo and signature images
- Optional certificate numbers with your own prefix (for example `LCT-2026-001`)
- Live preview with Previous and Next, so every page can be checked before printing
- Long names shrink automatically until they fit on one line
- Prints A4 landscape, up to 1,000 certificates in one go, or saves them as one PDF
- Save the whole setup as a file and open it again next time
- Works with Bangla and English names

## Privacy

The tool is one HTML file with a content security policy that blocks every network request. Names, logos and signatures are processed in the browser and never leave the computer. Nothing is stored unless you choose Save setup.

## How it is used

1. Fill in the certificate details.
2. Paste the names (see `samples/sample-participants.csv` for the layout).
3. Check the preview, then choose Print or save as PDF with A4, landscape, margins None and background graphics on.

## Technical notes

See [docs/how-it-works.md](docs/how-it-works.md).

## Limitations

- Certificates are A4 landscape only.
- Printing quality depends on the browser's print dialog settings.
- One batch of at most 1,000 names per print; longer lists need to be split.
- It makes certificates; it does not email them or keep a register of who received one.

## Rights

All rights reserved. The sample data in this repository is invented.
