# QR Studio — QR Code Generator

A lightweight, responsive, browser-based QR code generator. It creates QR codes from website links or plain text, with selectable output size and error-correction level, an optional logo in the centre, and PNG download.

Live site: https://david031.github.io/qr-studio/

## Files

- `index.html` — the whole app (HTML, CSS, and JavaScript in one file)
- `README.md` — this file
- `.nojekyll` — empty marker file that stops GitHub Pages from running Jekyll on the site

## Notes

- This is a static site with no backend and no build step.
- QR generation happens in the visitor's browser, and input is not sent anywhere.
- The qrcode-generator library is loaded from cdnjs, so an internet connection is required when opening the page.
