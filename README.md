# Furniture Planner

A single-page web app for planning built-in furniture with shaker fronts: under-stairs pull-out storage and fitted wardrobes. Add as many units as a project needs, and it works out each one and a combined order list for the lot.

## Projects and the order list

- A project holds any mix of under-stairs units and built-in wardrobes. Add, duplicate, rename and delete units, and keep several projects.
- The **order list** combines every unit: sheets and boards worked out from a simple cutting layout of all the parts together, timber in stock lengths, and hardware with packs to buy and B&Q product links.
- Everything saves automatically in your browser's local storage. Plans saved in the older Under-Stairs Storage Planner are imported into the first project.

## Under-stairs units

Enter which side is low, the min and max height, bottom width and overall depth. Options:

| Option | Choices |
|---|---|
| Drawer runners | Side-mounted on the partitions, or bottom-mounted on the floor (tall carriages get a side-mounted top guide) |
| Existing skirting | Keep (unit sits on a levelled, battened base the height of the skirting) or remove |
| Plinth shoe drawers | None, or push-to-open drawers in the base: tap the skirting line and a drawer springs out |
| Build method | Built in place, or prebuilt modules screwed in on site |
| Build grade | Premium birch ply, standard hardwood ply, budget MR MDF, or white melamine furniture board |
| Bays | Auto or 1 to 8 |
| Tallest bay | Pull-out, or hinged door cupboard with or without shelves |
| Shaker mid rail | On every front tall enough, at a shared height, or none |

## Built-in wardrobes

Enter the wall-to-wall width, floor-to-ceiling height and depth. Options:

| Option | Choices |
|---|---|
| Height | Floor to ceiling with top cupboards on tall ceilings, floor to ceiling with full-height doors, or a set height open above |
| Doors | Auto or 1 to 12; doors are paired into sections |
| Inside each section | Long hanging, double hanging, shelves, drawers and hanging, or drawers and shelves |
| Doors open with | Knobs and soft-close hinges, or push-to-open |
| Drawer runners | Side-mounted ball-bearing or bottom-mounted undermount |
| Build method | Prebuilt carcasses, or built in place using the wall as the back |
| Existing skirting | Keep (the skirting becomes the plinth on a levelled base) or remove |
| Plinth shoe drawers | None, or push-to-open drawers in the plinth, one per section |
| Build grade | White furniture board (MFC) throughout (default), MFC carcasses with MR MDF shelves and drawers, MR MDF throughout, hardwood ply, or birch ply |
| Design options | End filler width, shaker mid rail and height, rail width |

With top cupboards, ceilings over about 2.4 m get a row of short cupboards above the main carcasses. Full-height doors are cut from 2440 mm sheets, so above that height the planner falls back to top cupboards.

## Plinth shoe drawers

Both unit types can have push-to-open drawers in the levelled base. They sit between the base's support joists, one under each bay or section, because a joist has to carry each partition or carcass side above. The fronts are 3 mm apart so the plinth reads as one line. At skirting height the fronts are cut from skirting board; a taller plinth (160 mm by default, about 116 mm inside, enough for trainers) gets painted MDF fronts.

## What each unit gives you

Front elevation, plan or inside view, a 3D model with build stages and opening doors or pull-outs, a schedule, a cut list (copy as CSV), materials and hardware, and a step-by-step build guide with a card of pieces and sizes for every carriage, carcass, section and door.

## Running it

It is one HTML file with no build step. Open `index.html` in a browser, or serve the folder with any static host. The 3D view loads three.js r128 from cdnjs.

## Disclaimer

Sizes, load ratings and fixings are a starting point. Check every measurement on site, and check runner ratings and wall, floor and ceiling fixings against what you will store and what your walls are made of. Sheet counts are estimates from a simple cutting layout. B&Q links and prices change; check each page before buying.
