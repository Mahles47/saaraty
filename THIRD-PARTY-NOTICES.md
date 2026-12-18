# Third-party notices

سُعراتي includes the following third-party works.

## adhan 4.4.6 — MIT

Source: https://github.com/batoulapps/adhan-js (npm package `adhan` 4.4.6)
License: MIT. The full MIT text is reproduced inside `index.html`, in the comment block directly above the inlined library.

## Egypt administrative boundary (ADM0) — ODbL 1.0

The app embeds a simplified outline of Egypt. It is used only to decide whether a GPS fix is inside Egypt before automatic location is accepted.

- Dataset: geoBoundaries gbOpen, Egypt, ADM0
- geoBoundaries record: boundaryID `EGY-ADM0-61154384`, build date 2026-11-02
- File used: `geoBoundaries-EGY-ADM0_simplified.geojson` from the snapshot
  https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/EGY/ADM0/geoBoundaries-EGY-ADM0_simplified.geojson
- Original source recorded by geoBoundaries: OpenStreetMap, via Wambacher (https://wambachers-osm.website/boundaries/)
- License: Open Data Commons Open Database License (ODbL) 1.0
  https://opendatacommons.org/licenses/odbl/1-0/
- Attribution: © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
- Citation requested by geoBoundaries: Runfola, D. et al. (2020). geoBoundaries: A global database of political administrative boundaries. PLoS ONE 15(4): e0231866. https://doi.org/10.1371/journal.pone.0231866

The outline in `index.html` (`EGYPT_RINGS`) is a derivative of that database: simplified with Douglas–Peucker at about 0.003° and rounded to three decimals. As a derivative database it is made available under the ODbL 1.0, the same license as the original. The application code around it is not part of that database and is not licensed under the ODbL.

Attribution is shown in the app: in the location sheet, and in Settings.
