# Algidone Trophy – APPALOKNIAX 2027

Algidone sits on a toilet, straining hard with gritted teeth and both fists clenched. The toilet stands on a round tiled podium engraved **APPALOKNIAX 2027**.

![hero](renders/hero_q34l.png)

Every size has **two parts**: the **figure** and the **stand** (podium + toilet + peg).
A peg on the toilet seat goes into a socket in his bottom, and his boots drop into
matching recesses in the floor, so the two parts only fit together one way.

## Sizes

| Size | Total height | Podium Ø | Figure (W × D × H) | Stand (Ø × H) | Files |
|---|---|---|---|---|---|
| S | 150 mm | 119 mm | 94 × 113 × 134 mm | 120 × 67 mm | `stl/S/` |
| M | 220 mm | 174 mm | 138 × 166 × 196 mm | 177 × 98 mm | `stl/M/` |
| L | 300 mm | 238 mm | 188 × 227 × 268 mm | 241 × 133 mm | `stl/L/` |

The L figure is 268 mm tall. For printers with less than about 26 cm of Z height there is also a
**waist split**: `algidone_L_figure_split_lower.stl` and `algidone_L_figure_split_upper.stl`.
The cut is horizontal at the belt line; the lower half is 122 mm tall and the upper half 158 mm. A hidden keyhole-shaped key (boss on the lower half, socket
in the upper half) lines the halves up and stops them rotating. Glue the halves together.

All STLs are in millimetres, watertight and manifold, and already in the correct
orientation and position relative to each other.

## Fit and tolerances

| Joint | Clearance | Notes |
|---|---|---|
| Seat peg → socket in the figure | 0.25 mm per side | Socket is 0.5 mm deeper than the peg; the peg has a chamfered tip |
| Boots → floor recesses | 0.25 mm per side | Recesses are about 2.5 mm deep at M; the soles sit just above the recess floor |
| Seat top ↔ figure bottom | about 0.5 mm (M) | The figure stands on its boot soles; a little glue fills the seat gap |
| L waist key | 0.25 mm per side | Socket 0.6 mm deeper than the key |

Checked on every size: no overlap between figure and stand, 0.25 mm gap around the peg,
0.28–0.31 mm gap around the boots, and the socket is closed above the peg.

Minimum feature sizes at **S**: cape about 1.9 mm thick, glasses frames 2 mm,
engraved text and tile grout 0.6–1 mm deep. M and L are proportionally thicker.

## Print settings (suggested)

**Figure**
- Resin is best for S. FDM works well for M and L.
- FDM: 0.4 mm nozzle, 0.12 mm layers (0.08 mm for S on FDM), 3 walls, 15 % gyroid infill.
- Print it upright, sitting as it is in the file.
- Use tree/organic supports for the arms and fists, the cap brim and the cape. Supports touching the face are easy to clean off the beard and cheeks.
- PLA/PLA+ is fine. Sand lightly before priming.

**Stand**
- Print it flat on its base. It needs no supports: the toilet, tank and peg are all vertical.
- 0.16 mm layers, 3 walls, 15 % infill.
- The engraved text sits on the side of the drum. It prints cleanly when the stand is upright.

**L split:** print the upper half standing on its flat cut face, which needs few supports. Print the lower half upright.

## Assembly

1. Test-fit the figure on the stand before painting: peg into the socket, boots into the recesses.
2. Paint both parts separately (see the [colour guide](COLOR_GUIDE.md)).
3. Glue with a drop of CA glue or 5-minute epoxy in the socket and on the boot soles.
4. For the L split, glue the two halves first, then fill and sand the belt seam.

## Files

```
stl/S/  algidone_S_figure.stl   algidone_S_stand.stl
stl/M/  algidone_M_figure.stl   algidone_M_stand.stl
stl/L/  algidone_L_figure.stl   algidone_L_stand.stl
        algidone_L_figure_split_lower.stl   algidone_L_figure_split_upper.stl
color/  full-colour textured model (for colour printers / reference)
renders/  preview renders
```
