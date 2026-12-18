# Hotel e-Solutions website

Two-page site for Hotel e-Solutions (hotelrevenuemanager.com).

- `index.html` – home page
- `performance-report.html` – The Hotel Report Card page
- `hotel-report-card-sample.pdf` – full sample report (The Fulton Hotel, fictional)

Each page is self-contained (styles, scripts and images inline). Keep all three files in the same folder so the sample report links work.

## The Hotel Report Card landing page (GHL)

- `landing/hrc.js` – the full landing page (styles, content, animations). The GHL page loads it with a two-line Custom Code element:
  `<div id="hrc-mount"></div><script src="https://hashimk9878-pixel.github.io/hotel-management/landing/hrc.js"></script>`
- `landing/report-card-landing.html` – the same page as one HTML block, if you ever want to paste it straight into GHL instead.
- Images and the sample PDF are in Jason's GHL Media Library (files.leadconnectorhq.com).
