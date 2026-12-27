# Pakistan Agricultural Intelligence

An animated 3D district map of agriculture in Punjab, Pakistan. First version: Punjab only.

## Run it
`python3 -m http.server`, then open http://localhost:8000. An internet connection is needed for Three.js and fonts.

## Data
Pakistan Bureau of Statistics (PBS), Agricultural Census 2024, Punjab tables 4.2 (irrigation), 6.5 (crop shares) and 7.1 (livestock): https://www.pbs.gov.pk/agriculture-census/

- `data/punjab_districts.csv` was transcribed from the PDF tables. Verify against PBS before citing.
- An empty cell means PBS shows no value. A crop share of 0 means under 0.5%.
- Crop acres on the page are calculated from whole-percent shares, so they are approximate. Crop columns were identified by checking them against Punjab totals.
- Figures are sample-based estimates (15% margin of error by design). Cholistan Area is not a district.

## Map outlines
Not a PBS product. Simplified from a World Food Programme district file (2022), obtained via https://github.com/AhmadAmmar/shared-geodata. Original terms apply; confirm them before reuse.

## Not yet included
Other provinces, farm size, tenure, machinery, story chapters, processing scripts for the source tables.
