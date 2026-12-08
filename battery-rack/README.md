# Battery rack

Holds nine Eco-Worthy 48V 100Ah 3U server-rack batteries in three columns of three. Built from 30 × 30 mm aluminium extrusion (3030, 8 mm slot).

**Drawings:** print [`rack-drawings.pdf`](rack-drawings.pdf) (9 pages, letter landscape), or download [`rack-drawings.html`](rack-drawings.html) and open it in a browser. It has a 3D view of the bare frame, dimensioned front and side elevations (with a toggle to hide the batteries), the DC wiring diagram, cut list, hardware and assembly steps.

## Overall

| | mm | in |
|---|---|---|
| Width | 1455 | 57¼ |
| Depth | 500 | 19¾ |
| Height on casters | 790 | 31⅛ |

- Battery load: 9 × ~43 kg = ~387 kg (853 lb); frame ~21 kg
- Bays between posts: 445 mm for a 435 mm battery (5 mm each side)
- Shelf pitch: 210 mm (30 mm beam + 143 mm battery + 37 mm clear above)
- Rack ears are not used; the posts keep each battery in its bay

## Design

- 8 posts make three bays.
- Front and rear cross-beams are single full-width pieces fixed to the **inside faces** of the posts, one pair at each of four levels.
- Depth rails run between the front and rear beams, in line with each post.
- Each battery rests on the front and rear beam, 410 mm apart. Spans between posts are 445 mm, so sag is negligible.
- Every beam/post crossing gets two brackets, one above and one below the beam. The upper one stays within the post's 30 mm width so it never touches a battery.
- Levelling casters on all eight posts. Screw the pads down before loading so the weight sits on the pads, not the wheels.
- Anchor the top rear beam to two wall studs.

## Cut list (3030)

| Mark | Part | Length | Qty |
|---|---|---|---|
| A | Post, one end tapped M8 for caster | 705 mm (27¾″) | 8 |
| B | Cross-beam, full width | 1455 mm (57 5/16″) | 8 |
| C | Depth rail | 380 mm (14 15/16″) | 16 |

Total 32 pieces, ~23.4 m (76.6 ft).

**Ordered:** Faztek Canada (fazstore.ca), 30QE3030, order FS-19243, receipt 1018-9501.

| Item | Qty |
|---|---|
| 30QE3030-27: 27¾″ post, M8 × 1.25″ deep tap one end | 8 |
| 30QE3030-57: 57 5/16″ cross-beam | 8 |
| 30QE3030-15: 15″ depth rail (381 mm; 1 mm over design, harmless) | 16 |

- Paid: CA$490.88 incl. shipping and HST, 23 Nov 2026
- Shipped: UPS Standard, 24 Nov 2026

## Hardware (ordering from Amazon)

Match listings for **3030, 8 mm slot (European standard)**.

| Item | Qty |
|---|---|
| 3030 die-cast corner bracket, 28 × 28 mm, M6 | 128 |
| M6 drop-in / hammer-head T-nut, 8 mm slot | ~265 |
| M6 × 12 button or socket head screw | ~256 |
| Levelling caster, M8 stem (thread ≤ 30 mm), rated ≥ 100 kg each | 8 |
| 3030 end cap | 8 |
| Steel angle + ¼″ lag screws into studs | 2 |
| Ground lug, star washer, M6 | 1 |
| EPDM rubber strip for beam tops (optional) | ~9 m |

Bracket kits that include 2 T-nuts and 2 screws per bracket cover most of this.

## Assembly

1. Thread the levelling casters into the tapped post ends.
2. Build the front ladder flat: 4 posts face-down at 445 mm clear spacing, 4 full-width beams across their inside faces, ends flush with the outer posts. Beam bottoms at 45, 255, 465 and 675 mm from the post bottom; the top beam is flush with the post tops. A 180 mm spacer block sets each gap.
3. Bracket every crossing twice (above and below the beam, on the post's inside face).
4. Square it: diagonals within 2 mm.
5. Build the rear ladder the same way.
6. Stand both ladders, beams facing each other, and join with the 16 depth rails, tops flush with the beams.
7. Roll into place, screw the pads down until the wheels lift, level, recheck diagonals, anchor the top rear beam to the wall.
8. Bond the frame to equipment ground (scrape the anodizing, star washer under the lug).
9. Load the bottom shelf first, then middle, then top.

## DC wiring

- Parallel each column of three with jumpers.
- Take the column off **diagonally**: positive from the top battery, negative from the bottom, so the three share current evenly.
- Fuse each column's positive lead close to the battery (Class T is the usual choice for lithium).
- Run equal-length leads from each column to positive and negative busbars on the wall beside the rack.
- Each inverter gets its own DC breaker and its own pair of equal-length leads from the busbars.
- BMS communication cables chain through all nine batteries; the master battery connects to the inverter's BMS port.

Approximate full-load currents (for the electrician to size from):

| Conductor | Approx. |
|---|---|
| Busbars and main feeds (6 × 5 kW) | 600–625 A |
| Each column lead | ~200 A |
| Worst jumper inside a column | ~130 A |
| Each inverter battery lead | ~105 A |

**Check before building:** terminals one shelf apart are 210 mm apart vertically. Make sure the supplied jumpers reach, or make up custom jumpers of the same gauge.

## Assumptions to verify

Measure one battery before cutting. The design uses Eco-Worthy's published dimensions: 435 mm wide, up to 143 mm tall, ~521 mm deep without handles. If yours differ: bay = width + 10 mm, beam length = 3 × bay + 120 mm, shelf pitch = height + 67 mm.
