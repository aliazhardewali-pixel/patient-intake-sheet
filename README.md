# Patient Intake Sheet Generator

A lightweight, zero-install clinical tool that lets physicians fill in patient information through a clean form and print a professionally formatted, single-page A4 patient intake sheet — or save it as a PDF.

**Live tool:** https://aliazhardewali-pixel.github.io/patient-intake-sheet/

## Features

- **Live preview** — the A4 sheet updates in real time as fields are filled
- **Automatic date & time** — stamped on the sheet, no manual entry
- **Auto-calculated age** — derived from date of birth
- **Auto-calculated BMI** — computed from height and weight, with WHO category (Underweight / Normal / Overweight / Obese)
- **Vitals panel** — blood pressure, heart rate, temperature, SpO₂
- **Clinical sections** — chief complaint, allergies, current medications, medical history
- **Ruled notes area** — automatically stretches to fill the remaining page, with signature and date lines at the bottom
- **One-page print guarantee** — optimized print CSS fits everything on a single A4 page
- **Privacy by design** — runs entirely in the browser; no server, no database, no data ever leaves the physician's computer
- **Works offline** — a single HTML file with no external dependencies

## Usage

1. Open `index.html` in any modern browser (or use the live link above)
2. Fill in the form on the left — the sheet on the right updates instantly
3. Click **Print / Save as PDF**
4. In the print dialog, enable **Background graphics** for full styling

## Tech

Single-file HTML + CSS + vanilla JavaScript. No frameworks, no build step, no dependencies.

## Author

**Ali Azhar Dewali** — Biomedical Engineering
GitHub: [@aliazhardewali-pixel](https://github.com/aliazhardewali-pixel) · Portfolio: [aliazhardewali-pixel.github.io](https://aliazhardewali-pixel.github.io)
