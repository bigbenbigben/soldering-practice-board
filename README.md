# Soldering Practice Board

Practice hand-soldering four yellow 0402 LEDs, then move on to four smaller red 0201 LEDs. Hold **PUSH** to test your work. Each LED has its own 2.2 kΩ resistor, so you can test one pair at a time as you build.

| Front | Back |
| --- | --- |
| ![Front of the board with two groups of LEDs and a push button](outputs/top.png) | ![Back of the board with the coin cell holder](outputs/bottom.png) |

**Rev 1.0** · 40 × 36 mm · 2 layers · 1.6 mm thick · 3 V CR2032

[Schematic (PDF)](outputs/Schematic.pdf) · [3D model (STEP)](outputs/PracticeBoard.step)

## Parts

**The board labels use metric package codes.** When ordering from a supplier that uses imperial codes, choose **0402** for the section marked **1005** and **0201** for the section marked **0603**.

| References | Qty | Part | Package (imperial / metric) |
| --- | ---: | --- | --- |
| R1–R4 | 4 | 2.2 kΩ resistor | 0402 / 1005 |
| D1–D4 | 4 | Yellow LED, OSY50402C1C | 0402 / 1005 |
| R5–R8 | 4 | 2.2 kΩ resistor | 0201 / 0603 |
| D5–D8 | 4 | Red LED, OSR50201C1E | 0201 / 0603 |
| SW1 | 1 | TVAF06-A020B-R push button | — |
| BT1 | 1 | CH224-2032LF coin cell holder | — |
| — | 1 | CR2032 coin cell | — |

## Assembly and testing

1. Start with R1 and D1. With the front lettering upright and **PUSH** at the bottom, orient every LED with its **cathode on the right**, toward the small silkscreen dot. Resistors work in either direction.
2. Apply flux and tin one pad lightly. Hold the part with tweezers, reheat the pad, and align the part. Solder the other end and inspect both joints under magnification.
3. Fit SW1 on the front and BT1 on the back. Insert the CR2032 with the **positive (+) face outward**. Hold SW1 to check that D1 lights, then release it to turn the LED off.
4. Remove the cell before soldering more parts. Finish the yellow group, then repeat with the smaller red parts. With all eight pairs installed, all eight LEDs should light while you hold SW1.

If one LED stays dark, check its polarity and the joints on the matching resistor. For example, D6 pairs with R6. If all LEDs stay dark, check the cell orientation, holder contacts, and SW1 joints first.

## KiCad files

Open the [project](SOLDERING-PRACTICE_BOARD.kicad_pro) in KiCad 10. Keep the [libraries](libraries/) directory alongside the project so KiCad can find the custom symbols, footprints, and 3D models.

- [Schematic source](SOLDERING-PRACTICE_BOARD.kicad_sch)
- [PCB layout](SOLDERING-PRACTICE_BOARD.kicad_pcb)

## Bare PCB fabrication

Run DRC with copper zones refilled before exporting. For JLCPCB, plot both copper layers, both solder masks, both silkscreens, and `Edge.Cuts`. Generate separate plated and non-plated Excellon drill files using the same origin as the Gerbers.

Place the seven Gerbers and two drill files at the root of a ZIP archive. The `manufacturing/` directory is ignored by Git, so generate these files locally from the revision you want to order.
