# The World Was Brighter — AR

Three AR pages, one per image (image tracking, works in the phone browser, no app).

| Page | Image it tracks | URL after publishing |
|---|---|---|
| `hero.html` | hero image | `https://<user>.github.io/<repo>/hero.html` |
| `problem.html` | "Remembered" | `https://<user>.github.io/<repo>/problem.html` |
| `tent.html` | kids behind the sheet | `https://<user>.github.io/<repo>/tent.html` |

## Publish
1. Create a repo and upload everything in this folder (keep `.nojekyll`).
2. Settings → Pages → Deploy from branch → `main` / root.
3. Wait ~1 min. Make one QR code per URL above (QR goes next to the image, not over it).

## Test
Open the URL on a phone, press START, point at `print/print-*.pdf` (printed on any paper, or on another screen).
Add `?preview` to a URL to see the model without a camera. `?life=10` makes the dissolve start after 10 s.
Other options: `dot`, `density`, `lumK`, `grain`, `life`, `dsec`, `reach`.
