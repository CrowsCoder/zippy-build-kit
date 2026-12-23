# Zippy Build Kit

Zippy is a desktop robot: a 280 mm riveted ball with a Mac mini M4 inside.
This kit has the build guide, the print files and the purchase list to print and build one.

![Render of Zippy, painted look](img/hero.jpg)

*Rendered image from the CAD model, not a photo of a built robot.*

## Download

**[Download the kit (zip, about 540 MB)](https://github.com/CrowsCoder/zippy-build-kit/releases/latest)**

Unzip it, then open `READ ME FIRST.txt`.

## Status

This is version 3. The first Zippy is still being built from this guide, so no Zippy
has been finished end to end yet. Some parts depend on checks with real bought parts
(guide, Stage 4), and not every print file has been test-printed in its current form.
Print the test coupon first, and print one part at a time until you trust your printer.

## What it takes

- **Parts:** about $1,960 with the Bambu Lab H2S printer, about $761 without it,
  plus a Mac mini M4, shipping and tax. Prices were seen in late 2026.
  Shops change their prices and links: check each one.
- **Printing:** about 167 hours and 2.6 kg of ASA.
- **Skills:** soldering small wires, heat-set inserts, gluing, painting, and uploading a sketch
  with the Arduino IDE.

## What is in the kit

| Folder | What it holds |
|---|---|
| `1 Build Guide` | Step-by-step guide (open `index.html` in a web browser), Stages 1 to 16, with pictures of every part and every connection, a labelled picture for every instruction paragraph, and 26 narrated 3D videos that play inside the guide: one for each of the 24 assembly steps, and 2 for setting up the Mac. Stage 2 is the purchase list, with a picture of each bought part, a price, and Buy links. |
| `2 Sliced for Bambu H2S` | Ready-to-print files for a Bambu Lab H2S (0.4 mm nozzle, textured PEI plate, Bambu ASA). |
| `3 Print Files (STL)` | The same parts as STL files, for any other printer. Print them in ASA. |
| `4 Shopping List` | The purchase list as a spreadsheet file (CSV), with shop links. |
| `5 CAD Source` | The Python code (build123d) that makes every part. Change a size in `cad/params.py` and make new print files. |

![Render of Zippy, exploded view](img/exploded.jpg)

## Not in the kit

Zippy's software (voice, personality, eyes, computer control) is not in this kit.
The kit is the hardware only.

## Safety

ASA gives off fumes while it prints: print in a closed printer, in a room with fresh air.
The heat-set iron and the soldering iron are hot enough to burn you.
Keep the magnets away from children and pets. A swallowed magnet is dangerous.
Never open the Mac mini. Zippy uses only Apple's own power cord.
You build and use Zippy at your own risk.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may build Zippy,
share the files and change them. Credit "Zippy Build Kit", link to the license and say what you changed.
Do not sell the kit, the files, printed parts or built robots made from them.
Share your changes under the same license. There is no warranty. See `LICENSE`.
