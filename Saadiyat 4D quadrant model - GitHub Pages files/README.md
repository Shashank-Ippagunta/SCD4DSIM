# Saadiyat - 4D quadrant model

A single web page with four linked quadrants:

1. 3D model (Cesium) with level filter, category filter, colour legend and an info box on click
2. Timeline (Gantt) of the 16 building levels from `NewSCD_TS.xlsx`
3. Concrete volume by month with the cumulative line
4. Level table with start, finish, duration, concrete volume and cumulative volume

## Files

| File | What it is |
| --- | --- |
| `index.html` | Page layout and styling |
| `apps.js` | All the logic, in four marked parts: Core, 3D model, Charts, Start-up |
| `data/schedule.json` | The level schedule (level, duration, start, finish) |
| `data/saadiyat-elements.json` | One row per model element: Revit Element ID, IfcGUID, category, level, volume, concrete basis |

## Put it on GitHub Pages

1. In the `SCDPbi2Git` repository replace `index.html`, `apps.js` and `data/saadiyat-elements.json` with these
   files (keep the `data` folder name). `data/schedule.json` is unchanged in content.
2. Wait about a minute, then open `https://shashank-ippagunta.github.io/SCDPbi2Git/` and press Ctrl+F5.

`apps.js` and `data/saadiyat-elements.json` belong together: both are built for Cesium ion asset 6253017.

The page must be opened through a web address (GitHub Pages or a local web server). Opening `index.html` by
double-click will not load the data files.

## Things you can edit

- Schedule dates and durations: `data/schedule.json`.
- Cesium ion token, asset id: `CONFIG` at the top of `apps.js` (EDIT 1).
- Category classes and colours: `STANDARD_CLASSES` in `apps.js` (EDIT 2).
- Categories that are always counted in the volume: `ALWAYS_COUNT_CATEGORIES` in `apps.js` (EDIT 3).

## How the numbers are built

- Schedule: taken from `NewSCD_TS.xlsx` (calendar days, Finish = Start + Duration).
- Level, volume, Revit Element ID and IfcGUID: read from Cesium ion for asset 6253017 (Saadiyat-P02, Revit files
  `2026_SID-TG-ATR-ST-MDL-02001.rvt` and `2026_SID-TG-ATR-ST-MDL-02002.rvt`). The asset has 4,332 elements;
  3,602 have 3D geometry and 3,035 of those are drawn and listed in the data file.
- Left out (never drawn, never counted), 567 objects, listed under `hidden` in the data file:
  - 294 non-physical objects: 5 scope boxes and the analytical model (members, panels, openings).
  - 273 duplicate tower elements (6,521 m3). The tower from PW-LEVEL 01 upwards is in the asset twice at the
    same place: in `...02002.rvt` on the scheduled level names and in `...02001.rvt` on a second set of
    levels (HRES-LEVEL 11 to 26). The `...02001.rvt` copy is left out so the volume is counted once.
- 46 elements sit more than 4 m above or below the Revit level they are tagged to (for example 9 beams at
  lower ground that are tagged to upper ground). They keep their Revit level name in the info box but follow
  the schedule level of their real position.
- Concrete rule "Extended" (default): the material parameter says concrete, or the family / type name says
  RC / PT slab / raft / pile / STR wall / beam, or the element is on the S-Concrete or S-Pilling workset.
  "Material only" counts only the first test.
- Structural Foundations and Structural Columns are always counted, whatever their material and whichever
  rule is chosen (EDIT 3 in `apps.js`). In this model that is 143 foundations (10,074.5 m3: rafts, pile caps
  and 98 piles) and 459 columns (2,200.0 m3, of which 34 steel columns are 3.6 m3).
- Piles are counted with PW-BASEMENT 02, the level they are hosted on.
- "At level finish" puts the whole level volume in the month the level finishes. "Spread over duration" shares
  it evenly over the level's days.

## Known limits

- HRES-LEVEL 09 is at 47.425 m in `...02001.rvt` and 47.875 m in `...02002.rvt`. The page uses 47.875 m.
- Two piles (type P9D) carry almost no volume in the model (0.00002 m3 each) although their depth is 22.6 m.
- One 800 mm round column is modelled twice at the same place (1.7 m3 counted twice).
- The first model (asset 6246644, 2026_SI-P01) is a separate plot next to this one and is not on this page.
