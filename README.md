# Protein Scanner

Point your phone camera at a nutrition facts table and the page reads the protein line and logs it in a table. Hold the next label up and it adds another row, with a running total.

Live at https://mahdinaderinejad.github.io/protein-scanner/

How it works

- Live rear camera feed through `getUserMedia`
- Each cycle crops the frame area, converts it to grayscale, and runs Tesseract.js OCR in the browser
- The parser finds the `Protein` / `Protéines` line and the serving line (`Per ...` or `Serving size ...`)
- A reading is accepted when the same number shows up in 2 of the last 3 reads
- After a reading, the same number is ignored until the camera view changes, so one label is logged once
- Rows are kept in the browser's local storage, nothing is uploaded
