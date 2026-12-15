# DN branch-marking square — layout tool for pipefitters

*Version française : [README.md](README.md)*

3D-printable square for **laying out and centring branch connections** on industrial pipe, from **DN 40 to DN 350** (plus DN 400 on the long leg of V1.2).

This repository is the **reference technical publication** of the tool. It is published free of charge so that every pipefitter can use, print and improve it. Its publication date on GitHub (Git history and timestamped release) records its public disclosure.

> Current version: **V2.0** — see [CHANGELOG.md](CHANGELOG.md)

## Available versions

| Version | Designed | Features | Files |
|---|---|---|---|
| **V2.0** | 2026-12-09 | Pocket for a built-in **spirit-level vial**, **guide lip** for the marker tip, **fillets** on edges to avoid cuts | [STL](stl/equerre-piquages-dn-v2.0.stl) · [3MF](3mf/equerre-piquages-dn-v2.0.3mf) |
| **V1.3** | 2026-12-09 | Same changes as V2.0, **without the vial pocket** | [STL](stl/equerre-piquages-dn-v1.3.stl) · [3MF](3mf/equerre-piquages-dn-v1.3.3mf) |
| V1.2 | 2026-11-23 | Reference version described in the PDF manual | [STL](stl/equerre-piquages-dn-v1.2.stl) · [3MF](3mf/equerre-piquages-dn-v1.2.3mf) |

All versions share the same base geometry: 245 × 220 mm footprint, notches at half the outside diameter, DN 40 → DN 350 on both legs and DN 400 on the long leg.

![V2.0 square](photos/vue-3d-v2.0.png)

### What's new in V2.0

- **Built-in spirit level.** A pocket on the long leg holds a bubble vial, so the levelling of step 3 is done on the square itself, without a separate level and without losing contact with the pipe.
- **Marker guide.** A lip guides the marker tip in line with the notches for a centred, repeatable mark.
- **Fillets.** Sharp edges are rounded to avoid cuts when handling the tool.

---

## Description

![V1.2 square](photos/vue-v1.2.png)

*Fusion view of the V1.2 model (23 November 2026). Not a scale drawing.*

![3D view of the V1.2 square](photos/vue-3d-v1.2.png)

*3D view of the V1.2 model (3MF preview).*

- Square with **two perpendicular legs**.
- Along the inside edge of each leg, a row of **notches labelled directly with their nominal diameter (DN)**.
- Range common to both legs: **DN 40 to DN 350**. Extra **DN 400** on the long leg (V1.2).
- Reference outside diameters: **EN 10220 series 1 / ISO 4200** (marked on the tool; not a certification).
- V1.2 overall size: **245 × 220 × 25 mm** (long leg × short leg × thickness).
- Made by **3D printing** (STL and 3MF provided).

### Notch placement

The origin is the theoretical intersection of the two inside edges, extended past the corner relief. On each edge, the distance from this origin to the notch axis equals **half the reference outside diameter** of the pipe (not half the DN).

Example: DN 250, OD 273 mm → notch at 136.5 mm from the origin. Using 250 / 2 would be 11.5 mm off.

| DN | Outside Ø (mm) | Origin → notch distance (mm) | Legs |
|---|---|---|---|
| 40 | 48.3 | 24.15 | Both |
| 50 | 60.3 | 30.15 | Both |
| 65 | 76.1 | 38.05 | Both |
| 80 | 88.9 | 44.45 | Both |
| 100 | 114.3 | 57.15 | Both |
| 125 | 139.7 | 69.85 | Both |
| 150 | 168.3 | 84.15 | Both |
| 200 | 219.1 | 109.55 | Both |
| 250 | 273.0 | 136.50 | Both |
| 300 | 323.9 | 161.95 | Both |
| 350 | 355.6 | 177.80 | Both |
| 400 | 406.4 | 203.20 | Long leg only |

*Theoretical values. Check the pipe series and the manufacturing file before use.*

### Why the two marks are 90° apart

In cross-section, both inside edges are tangent to the pipe. The radii to the contact points are perpendicular to the edges; since the edges are square to each other, those radii are at a right angle too. The contact points fall exactly at the notches for that DN (OA = OB = outside radius), giving two lines a quarter turn apart.

## How it works

1. **Pick the mark.** Measure the outside diameter at the contact surface and check it against the table. Lagging, thick coating or another pipe series can shift the mark.
2. **Position the square.** On a horizontal pipe, hold the square in a plane perpendicular to the pipe axis, with both inside edges bearing at once, without rocking.
3. **Take the flange reference.** If the flange was oriented level, use the same horizontal reference for the chosen leg and check with a spirit level without losing either contact. For a flange oriented otherwise, transfer its actual angle.
4. **Mark both positions.** Mark at the centre of each notch with the same DN. To extend the marks into pipe lines, repeat at a second section keeping the orientation and join matching points.
5. **Check before cutting.** The arc distance between the two marks is π × OD / 4 (≈ 214.4 mm for OD 273 mm). Also check the branch's position along the pipe.

On V2.0, step 3 uses the built-in vial.

Full manual (French, V1.2, same principle for all versions): [docs/Notice_V1.2.pdf](docs/Notice_V1.2.pdf)

## Repository contents

```
stl/           Printable STL files
3mf/           3MF projects (if available)
docs/          PDF manual (French)
photos/        Model views
CHANGELOG.md   Version history
EMPREINTE.md   SHA-256 fingerprint of the (unpublished) design file
LICENSE        CC BY-NC-SA 4.0
```

## Printing

Suggested settings (FDM printer, 0.4 mm nozzle):

| Setting | Recommendation |
|---|---|
| Material | PETG (or PLA in a temperate workshop) |
| Layer height | 0.16 to 0.2 mm |
| Walls | 4 |
| Infill | 20 % (gyroid) |
| Supports | Normally none |
| Orientation | Flat, engraved face up |

After printing, **check one or two notches** on a pipe of known DN before use.

## Prior art

Placing marks at the **outside radius** of pipes on both legs of a pipefitting square, to lay out positions 90° apart on the circumference, **is known and is not claimed here**. See in particular:

- **US 4,095,346 A** — *Pipefitting square*, Huey Cox, filed 13 Dec 1976, published 20 Jun 1978 (expired). Fig. 3: quartering the outside circumference of a pipe using the marks on both legs.
  https://patents.google.com/patent/US4095346A/en

This repository documents a **practical embodiment**, designed by the author in Autodesk Fusion (design file fingerprint: [EMPREINTE.md](EMPREINTE.md)) of this kind of tool: physical notches at the outside radius, direct DN labelling (DN 40 to DN 400), use with a spirit level and an oriented flange, and manufacture by 3D printing. It is made public so that these features belong to the state of the art and remain free for everyone to use.

## License

© colonel-poulpe, 2026.

Files, documentation and images in this repository are licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

You may freely download, print for your own use, modify, and redistribute free of charge, **provided that** you credit the author and this repository, do not use it commercially, and share your changes under the same license.

License text: https://creativecommons.org/licenses/by-nc-sa/4.0/

**Notes:**
- This project is **free and shared**, but it is **not "open source"** in the strict sense (the non-commercial clause excludes it from the OSI / Open Source Hardware definitions).
- The license covers the files, text and images in this repository. It neither creates nor claims any exclusive right over the technical principle of the tool.
- The model was designed with Autodesk Fusion under a personal, non-commercial use license; it is distributed here free of charge and non-commercially.

## Disclaimer

Provided **as is**, without warranty. Users are responsible for checking the accuracy of their print and layout before any cutting or welding.
