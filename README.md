# QR Studio — QR Code Generator

A lightweight, responsive QR code generator for GitHub Pages. It creates QR codes from website links or plain text, with selectable output size and error-correction level, and supports PNG download.

## Deploy with GitHub Pages

1. Create a GitHub repository (for example, `qr-code-generator`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. After GitHub Pages finishes deploying, the site will be available at:

   `https://YOUR-GITHUB-USERNAME.github.io/qr-code-generator/`

For a repository named `YOUR-GITHUB-USERNAME.github.io`, the URL is instead:

`https://YOUR-GITHUB-USERNAME.github.io/`

## Notes

- This is a static site; no backend or build step is required.
- QR generation happens in the visitor's browser.
- The QRCode.js library is loaded from cdnjs, so an internet connection is required when opening the page.
