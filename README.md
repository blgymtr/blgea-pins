<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="BLGEA Pins"></p>

**English** · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Türkçe](README.tr.md)

# BLGEA Pins

Pin images for the BLGEA digital shop. Each image is a 1000x1500 vertical pin made in code from the product's own preview images. Pinterest reads them from this repository through their raw URLs.

This repository holds images only. There is no code, no personal data and no keys.

## Why it exists

Pinterest needs a public image URL for every pin. The BLGEA shop sells digital products, and each product needs vertical promotional images in the right format. This repository stores those pins and serves them through raw URLs, so they can be fetched without a separate image host.

## What it does

- Holds 96 pin images in the `pins/` folder, all 1000x1500 pixels (vertical 2:3).
- Uses a pair per product, named `NN-a-...` and `NN-b-...`: the `a` image shows the product title and preview, the `b` image shows a benefit line.
- Names every file after its product or message, so the content can be told from the file name.
- Serves the files through raw URLs that Pinterest reads.

## What it is good for

- Feeding Pinterest with ready-made vertical pins for each product.
- Keeping all promotional images for the shop in one place.
- Checking which products already have pins, using the numbered names.
- Reusing the same images for other vertical formats.

## Ideas for future work

- Add a manifest (CSV or JSON) that maps each pin to its product, board, title and description.
- Add the generator script, or a note about it, so pins can be rebuilt; the images are described as made in code, but the code is not in this repository.
- The numbering has gaps (for example 04, 06 and 07); a note could say whether those are unused or removed.
- Add alt-text files for accessibility and for Pinterest descriptions.
- Create a variant per language where the product is sold in several languages.
- Compress the JPEG files further to reduce the repository size.

## How it looks

![Contact sheet of nine BLGEA pins](docs/images/contact-sheet.png)

*Nine of the 96 pins: a product title on top, a preview of the product, and a line such as Instant download BLGEA at the bottom.*

