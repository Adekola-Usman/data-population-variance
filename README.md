# Population Variance

**Category:** Data

Calculate mean squared deviation using N.

## What it does

Analyzes a comma-separated list of numeric values in your browser.

## How to run

Open `index.html` in any modern browser. No installation, external libraries, analytics, or API keys are needed.

## Logic

`values.reduce((a,b)=>a+Math.pow(b-mean,2),0)/values.length`

## Files

- `index.html` — interface
- `style.css` — mobile-responsive layout
- `app.js` — calculation and validation

## Caveats

Results are educational illustrations based on entered values, not verified third-party data.
