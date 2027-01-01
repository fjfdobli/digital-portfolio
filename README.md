# Digital portfolio

A single-page reflective portfolio for the Seniors' Integration Program at Ateneo de Davao University, with a companion Passion Plan document.

## What it does

- Three modules in one page, switched from the top navigation without reloading: 01 Journey, 02 Conversion and 03 Passion Plan.
- Journey module: a journey map image, class memory photos and written reflection answers.
- Conversion module: a personal story and reflections on the Ignatian themes covered in the program.
- Passion Plan module: a mission statement, a prayer, a 10 to 20 year roadmap, a set of values and the Passion Plan PDF embedded in the page, with links to open the PDF or a print layout.
- Mobile menu for small screens.
- `passion-plan.html`: an A4 print layout of the Passion Plan.
- `generate_passion_plan_pdf.py`: draws the two Passion Plan pages with Pillow and saves them as `DOBLI_Passion-Plan-Resubmission.pdf`.

## Built with

- HTML, CSS and vanilla JavaScript
- Tailwind CSS (Play CDN)
- Lucide icons (CDN)
- Google Fonts: Fraunces and JetBrains Mono
- Python and Pillow for the PDF script

## How to run it locally

The site is static. Open `index.html` in a browser, or serve the folder so the embedded PDF loads reliably:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. An internet connection is needed for Tailwind, the icons and the fonts, which load from CDNs.

To rebuild the PDF:

```bash
pip install Pillow
python generate_passion_plan_pdf.py
```

The script loads Segoe UI, Arial and Georgia from `C:\Windows\Fonts`, so it runs on Windows as written.

## Project structure

```text
index.html                        the portfolio page (styles and script inline)
passion-plan.html                 A4 print layout of the Passion Plan
generate_passion_plan_pdf.py      builds the Passion Plan PDF
DOBLI_Passion-Plan-Resubmission.pdf
class picture.png, me.png         photos used on the page
passion-plan-preview-*.png        page previews of the Passion Plan
```

## School project

Made for the Seniors' Integration Program at Ateneo de Davao University.
