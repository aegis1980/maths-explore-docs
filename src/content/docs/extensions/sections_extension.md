---
title: Sections
description: Steel section properties from about 4,500 standard sections, or your own sections imported from a file, inserted as definitions or kept under a member name like b1.
---

About 4,500 structural steel sections (beams, columns, channels, angles, tees, piles and hollow sections) from AS/NZS, ASTM and BS/EN tables. Pick one and its properties land on the calcsheet, units attached. No more copying $Z_x$ out of a table (or copying it wrong). Sections of your own, calculated from a drawing, [import from a file](#import-your-own-sections) and behave the same way.

Two ways to use one:

- **Insert**: the properties you tick, as ordinary definitions like $A_g := 5210\ \mathrm{mm^2}$. Visible, and it prints.
- **Add to worksheet**: a member name like `b1`, with every property kept in the background ($A_{b1.g}$, $Z_{b1.x}$…). Any number of sections, no name clashes.

Free on every plan; needs an account. The catalogue loads when you first open the panel. If it can't, you get *Could not load the section catalogue.* and a **Retry** button.

## Find a section

Click the section icon in the activity bar. The panel opens on **Catalogue**.

![The Sections panel on the Catalogue tab: a search box, the Show all standards and Show all (4548) menus, and the first few sections](../../../assets/sections/catalogue.png)

Three filters, applied in order:

- **Standard** (**Show all standards**): AS/NZS sections, ASTM sections, ASTM A1085 HSS or BS/EN sections.
- **Family** (**Show all**): universal beam, equal angle, circular hollow section and so on, narrowed to the chosen standard.
- **Search**: the letters you type, in order, against designation, alternative names and family; best match first. `310ub40` finds **310 UB 40.4**. American shapes answer to their metric names too: `S250X37.8` finds **S10X25.4**.

The list stops at 200: *Showing the first 200 of 4548 sections — refine your search to see the rest.*

## See its properties

The chevron under **+** opens a section: its outline, then every property the data has, in your units and symbols. Hover over a row for its full name.

![310 UB 40.4 expanded: the I-section outline, Include outline diagram, eighteen properties from m l to r 1 with their values, and the Add to worksheet box](../../../assets/sections/properties.png)

What's listed depends on the shape: flange and web for an I-section, diameter and wall for a tube. Pre-ticked are mass per metre, area, both second moments, both elastic moduli, and depth and flange width (or diameter and wall thickness).

**Include outline diagram** comes first. Compound sections (back-to-back angles and channels) have no outline, so no box.

## Insert a section

Click the page to place the beacon, then press **+**. With no beacon it goes below everything. **+** on a closed row inserts the pre-ticked set; open the list to choose.

![310 UB 40.4 on the calcsheet: the heading with AS/NZS 3679.1:2016, Table 9, p. 12 in italics below it, the outline, then eight definitions from m l = 40.4 kg/m to b f = 165 mm, each with a description](../../../assets/sections/inserted.png)

You get:

- **A heading**: the designation, with the standard, table and page in italics. The calc cites its source for you.
- **The outline**, as a diagram block, unless unticked.
- **One definition per ticked property**, its full name alongside.

It arrives selected, so it drags as one. One **Undo** removes it.

Ordinary definitions, ordinary names. Insert a second section and its $A_g$ and $I_x$ replace the first's from there down, silently. So: one inserted section per sheet. For more, name them.

## Name a section

In the open list, type a member name beside **Add to worksheet** (blank takes the suggested `s1`) and click it. The panel switches to **In worksheet**:

![The In worksheet tab: b1, 310 UB 40.4, with Rename, Change section, Refresh and Remove, the outline, and every property from m b1.l to r b1.1 with its value](../../../assets/sections/in-worksheet.png)

Every property is now defined under that name: $A_{b1.g}$, $I_{b1.x}$, $Z_{b1.x}$… Type `Z_b1.x` for $Z_{b1.x}$; autosuggest offers them too.

![f y := 300 MPa, then M s := f y times Z b1.x, then M s = 170.7 kN·m](../../../assets/sections/use.png)

$$
M_s := f_y \cdot Z_{b1.x} = 300\ \mathrm{MPa} \times 569\,000\ \mathrm{mm^3} = 170.7\ \mathrm{kN \cdot m}
$$

Left alone it reads $170.7\ \mathrm{kJ}$ – a joule is a newton metre, and the units engine can't tell you meant a moment. Put `kN.m` in the unit box.

Worth knowing:

- **Available everywhere.** They're worked out before anything on the page, so a formula can use them above or below where you added them.
- **Saved with the calcsheet.** They work for anyone who opens it, Sections on or off.
- **Not printed.** A printout shows $Z_{b1.x}$ but not its value. Give the checker a block holding just $Z_{b1.x}$.
- **Names** are a letter then letters or digits (`b1`, `col2`, `rafter`), once per calcsheet. No underscores or dots.
- **Symbols are fixed when added.** Changing the notation later doesn't rename existing members.
- **The list rounds; the values don't.** Big values show in metres at the sheet's decimal places: $I_{b1.x}$ as $0.0001\ \mathrm{m^4}$, the warping constant as $0\ \mathrm{m^6}$. Put `mm^4` in a block's unit box and $I_{b1.x}$ reads $86\,400\,000\ \mathrm{mm^4}$.

### Manage named sections

Open a member on **In worksheet**:

- **Rename**: every reference follows (the dialog counts them). One **Undo** reverses it.
- **Change section**: swaps in another section, keeping the name and symbols. Properties the new one lacks go undefined, and the panel says so: *The new section lacks 1 previously referenced property — those references now show as undefined.*
- **Refresh**: fetches the values again, for when the source data is corrected.
- **Remove**: deletes it. The dialog counts the references left undefined.

## Import your own sections

The catalogue holds standard rolled sections. A facade mullion, a cold-formed channel, a built-up box, anything cut from a drawing: not in any catalogue. [sectionprops.com](https://sectionprops.com) will calculate one from a DXF and hand you the result as a file, and this panel reads that file.

**Import sections…** sits at the top of **Catalogue**. Choose one file or several. They are read here in your browser and nothing is uploaded, which is also why it works when the catalogue itself will not load.

Each section in the file gets:

- a row of its own under a **My sections** standard, named as you named it in SectionProps
- its outline, drawn from the geometry in the file
- the 26 properties it carries, in your units

![The Sections panel after an import: the Import sections button, the message Imported 2 sections, and mullion_male.dxf expanded to its outline and twenty-six properties from A g to A sy](../../../assets/sections/imported.png)

From there it is an ordinary section. Tick properties and press **+** to insert them, or give it a member name and keep every property in the background, exactly as above. The inserted heading cites the drawing it came from (*Imported from mullion_male.dxf*) in place of a standard, table and page, because there is no standard behind it.

The panel reports what it did: *Imported 2 sections.*, *Updated 1 section.*, *1 section already current.* A file that is not one of these downloads is refused by name: *notes.json is not a section file downloaded from sectionprops.com.* The limit is 8 MB a file, which is also the largest SectionProps will write.

### The symbols are the drawing's axes

A calculated section follows no design standard, so it has no major or minor axis to name: $x$ and $y$ are the drawing's horizontal and vertical, 11 and 22 the principal axes through the centroid, and the moduli are named for the fibre they belong to. The **Notation** setting does not touch any of this, and these symbols are the same for every imported section.

| Property | Symbol |
| :-- | :-- |
| Cross-section area | $A_g$ |
| Perimeter | $P_s$ |
| Centroid, x and y | $x_c$, $y_c$ |
| Second moment of area, x and y | $I_x$, $I_y$ |
| Product moment of area | $I_{xy}$ |
| Second moment of area, principal axes | $I_{11}$, $I_{22}$ |
| Elastic modulus, x axis, top and bottom fibre | $Z_{x.top}$, $Z_{x.bottom}$ |
| Elastic modulus, y axis, right and left fibre | $Z_{y.right}$, $Z_{y.left}$ |
| Plastic modulus, x and y | $S_x$, $S_y$ |
| Plastic modulus, principal axes | $S_{11}$, $S_{22}$ |
| Radius of gyration, x and y | $r_x$, $r_y$ |
| Angle from x to the major principal axis | $\phi_p$ |
| Torsion constant | $J_t$ |
| Warping constant | $I_w$ |
| Shear centre, x and y | $x_s$, $y_s$ |
| Shear area, parallel to x and y | $A_{sx}$, $A_{sy}$ |

Geometry only. There is no mass per metre, no grade and no material in the file, so none of those appear.

### Worth knowing

- **They live in the calcsheet.** Imported sections are saved inside the file, so the calculation travels with the sections it was built on: send someone the calcsheet and they get both. One **Undo** takes an import straight back out, and **Remove from this worksheet** in a section's property list removes it for good.
- **Re-importing is safe.** A section you already hold is replaced only when the arriving copy is newer, so importing the same file twice changes nothing the second time. Recalculate a section in SectionProps, download it again, import it again, and the values update under the same member name.
- **An unsolved property is left out, not zeroed.** Plastic and warping quantities come from a solver that can fail on an awkward outline. Where it did, the property is simply absent and SectionProps' own warning appears under the property list. Nothing is quietly rounded to zero.
- **Refresh and Change section need the file.** A member named from an imported section keeps working forever, because its values are numbers on the sheet. But **Refresh** and **Change section** read the imported section itself, so if you have removed it, import the file again first.

The *Facade panel and supporting mullion* sample is built this way: the two halves of a split curtain wall mullion, imported, sharing the wind load by stiffness and checked to AS 1664.1.

## Settings

Open **⋮** at the top of the panel, then **Settings…**.

![The Section settings dialog: Units, with mm and SI (m), and Notation, set to Australia / NZ (AS/NZS)](../../../assets/sections/settings.png)

- **Units**: **mm** inserts $A_g := 5210\ \mathrm{mm^2}$, **SI (m)** inserts $A_g := 0.00521\ \mathrm{m^2}$. Same quantity, different literal. Named sections always store mm.
- **Notation**: six regional symbol sets. **Australia / NZ (AS/NZS)** is the default.

Both are saved to your account.

### The notations

The same in every notation:

| Property | Symbol |
| :-- | :-- |
| Mass per metre | $m_l$ |
| Cross-section area | $A_g$ |
| Depth of section | $d_s$ |
| Width of section | $b_s$ |
| Flange width | $b_f$ |
| Flange thickness | $t_f$ |
| Web thickness | $t_w$ |
| Depth between flanges | $d_1$ |
| Root radius | $r_1$ |
| Outside diameter | $d_o$ |
| Wall thickness | $t_s$ |

The rest follow the design standards:

| Property | Europe | US / Canada | Australia / NZ | China | Japan | India |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Second moment of area, major | $I_y$ | $I_x$ | $I_x$ | $I_x$ | $I_x$ | $I_z$ |
| Second moment of area, minor | $I_z$ | $I_y$ | $I_y$ | $I_y$ | $I_y$ | $I_y$ |
| Elastic modulus, major | $W_{el.y}$ | $S_x$ | $Z_x$ | $W_x$ | $Z_x$ | $Z_{ez}$ |
| Elastic modulus, minor | $W_{el.z}$ | $S_y$ | $Z_y$ | $W_y$ | $Z_y$ | $Z_{ey}$ |
| Plastic modulus, major | $W_{pl.y}$ | $Z_x$ | $S_x$ | $W_{px}$ | $Z_{px}$ | $Z_{pz}$ |
| Plastic modulus, minor | $W_{pl.z}$ | $Z_y$ | $S_y$ | $W_{py}$ | $Z_{py}$ | $Z_{py}$ |
| Radius of gyration, major | $i_y$ | $r_x$ | $r_x$ | $i_x$ | $i_x$ | $r_z$ |
| Radius of gyration, minor | $i_z$ | $r_y$ | $r_y$ | $i_y$ | $i_y$ | $r_y$ |
| Torsion constant | $I_t$ | $J_t$ | $J_t$ | $I_t$ | $J_t$ | $I_t$ |
| Warping constant | $I_w$ | $C_w$ | $I_w$ | $I_w$ | $I_w$ | $I_w$ |

Every symbol has a subscript on purpose. A bare $A$ is the ampere and a bare $m$ the metre; a property named either would take over the unit for the whole sheet.

Stick to one notation per calcsheet. $Z_x$ is elastic in AS/NZS and plastic in US / Canada; $I_y$ is the major axis in Europe and the minor everywhere else. Mix them and a formula quietly picks up the wrong property.
