# How CertiSheaf works

CertiSheaf is one HTML file with embedded CSS and JavaScript. There are no dependencies and no build step.

## No network access

The page declares a Content Security Policy with `default-src 'none'`. Only inline styles, inline scripts and `data:` images are allowed, so the browser refuses any request to another server. This is how the "your data never leaves this computer" promise is enforced rather than just stated.

## Reading the names

- The first line decides the separator: tab if it contains a tab, otherwise comma.
- A small parser handles quoted cells, doubled quotes and line breaks inside cells, because spreadsheets export them.
- If the first row contains a header called `name`, `full name` or the Bangla word for name, the list is treated as a table and every other column becomes a field that can be used in the wording. Otherwise each non-empty line is one name.

## Wording with fields

The wording box accepts placeholders in braces. `{course}` and `{date}` come from the form; any other placeholder is looked up (case-insensitively) in the participant's spreadsheet row. An unknown placeholder is left as written, which makes mistakes easy to see in the preview.

## Layout and printing

- Each certificate is a fixed 297 mm by 209 mm block. The preview scales the same block with CSS `zoom`, so what you see is what prints.
- `@page` sets A4 landscape with no margin. A print-only container holds one certificate per page with a page break after each.
- Long names are measured after rendering and the font size is reduced one point at a time (from 36 pt down to a floor of 14 pt) until the name fits within 82% of the page width.
- All text from the form and the spreadsheet is HTML-escaped before it is placed in the page.

## Saving a setup

Save setup writes one JSON file with the form values, the names and the images (as data URLs). When it is opened again, the file is checked: the `app` marker must match, text fields are copied only if they are strings, and each image must be a valid base64 `data:image/...` URL. A file that does not pass is rejected with a message.

## Unsaved-work warning

The page asks the browser to confirm before closing when something has changed since the last save.
