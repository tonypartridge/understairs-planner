# Under-Stairs Storage Planner

A single-page web app that designs a hidden, push-to-open, shaker-clad storage system for the space under a staircase.

Enter the opening sizes in millimetres and it works out the whole build:

- **Opening:** which side is low, min and max height, bottom width and overall depth
- **Front elevation and plan view** with dimensions
- **3D model** you can turn, with build stages and a pull-out slider
- **Bay schedule, cut list** (copy as CSV) **and hardware list** with B&Q product links
- **Step-by-step build guide** with a card of pieces and sizes for every carriage and front

## Options

| Option | Choices |
|---|---|
| Existing skirting | Keep (unit sits on a levelled, battened base the height of the skirting, 120 mm default) or remove |
| Build method | Built in place, or prebuilt modules screwed in on site |
| Build grade | Premium birch ply, standard hardwood ply, budget MR MDF, or white melamine furniture board |
| Bays | Auto or 1 to 8 |
| Tallest bay | Pull-out, or hinged door cupboard with or without shelves |
| Shaker mid rail | On every front tall enough, at a shared height, or none |
| Shaker rail width | 40 to 120 mm |

Plans are saved by name in your browser's local storage.

## Running it

It is one HTML file with no build step. Open `index.html` in a browser, or serve the folder with any static host. The 3D view loads three.js r128 from cdnjs.

## Disclaimer

Sizes, load ratings and fixings are a starting point. Check every measurement on site, and check runner ratings and wall and floor fixings against what you will store and what your walls are made of. B&Q links and prices change; check each page before buying.
