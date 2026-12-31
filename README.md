# Seeed XIAO ESP32-S3 1S Brushed Drone Carrier Board (v2)

A 2-layer flight-controller carrier PCB for **1S LiPo brushed micro-drones**, built around the **Seeed XIAO ESP32-S3** and a **GY-521 (MPU-6050)** IMU module.

v2 removes the power switch and the external 3.3 V LDO. The LiPo feeds the XIAO through its underside `BAT+` / `BAT-` pads, and the XIAO's onboard regulator supplies the `ESP_3.3V` rail.

**Status:** prototype, pre-fabrication. See [Before ordering](#before-ordering) for open items.

---

## Key features

* **MCU:** Seeed XIAO ESP32-S3 (`U1`), flush-mounted on a custom 16-pad footprint. Pads 15 and 16 are plated slots for soldering `BAT+` and `BAT-` from the back of the board.
* **IMU:** flush-mounted GY-521 (MPU-6050), I2C address `0x68` (`AD0` tied to GND).
* **Motor drive:** four low-side N-channel MOSFETs (`Q1`–`Q4`), each with an `SS24-MS` flyback diode (`D1`–`D4`) and a 10 kΩ gate pull-down.
* **Power:** switchless 1S LiPo input at `BAT_SMALL1`, with 2 × 220 µF (`C3`, `C4`) and 10 µF ceramic (`C1`) on `BAT_L`.
* **Battery sensing:** 10 kΩ / 10 kΩ divider (`R2`, `R3`) to `ADC_S`. At 4.2 V the pin sees 2.1 V. The divider is always connected and draws about 0.2 mA.
* **Copper:** the `GND` pour is on `F.Cu` only, across the XIAO and MPU sections, with a keepout under the XIAO's bottom test pads. `B.Cu` is intentionally not poured; it carries the SMD parts, power traces and signals.
* **Mounting:** two 2.2 mm holes for M2 screws, at the front only.

---

## Pin map

| XIAO pin | GPIO | Net | Function |
| :--- | :--- | :--- | :--- |
| D0 | GPIO1 | `ADC_S` | Battery voltage (ADC1) |
| D1 | GPIO2 | `PWM_M1` | Motor 1 gate (`Q1`) |
| D2 | GPIO3 | `PWM_M2` | Motor 2 gate (`Q2`) |
| D3 | GPIO4 | `INT_PIN` | MPU-6050 interrupt |
| D4 | GPIO5 | `I2C_SDA` | MPU-6050 SDA |
| D5 | GPIO6 | `I2C_SCL` | MPU-6050 SCL |
| D8 | GPIO7 | `PWM_M4` | Motor 4 gate (`Q4`) |
| D9 | GPIO8 | `PWM_M3` | Motor 3 gate (`Q3`) |
| D6, D7, D10, 5V | – | – | Not connected |
| 3V3 | – | `ESP_3.3V` | Supply to the GY-521 |
| BAT+ / BAT- | – | `BAT_L` / `GND` | Pads 15 / 16, back-soldered |

---

## Bill of materials

### Factory PCBA (15 SMD parts, all on the bottom side)

The board is fabricated and SMT-assembled in India. This matches `production/xiao_s3.kicad_v2_pro.csv`.

| Designator | Manufacturer and MPN | Value / specs | Supplier and SKU | Qty |
| :--- | :--- | :--- | :--- | :---: |
| `Q1`–`Q4` | HXY MOSFET SI2300-HXY | N-channel, 20 V, 6 A, SOT-23 | Robu.in `R248300` | 4 |
| `D1`–`D4` | MSKSEMI SS24-MS | Schottky, 40 V, 2 A, SMA | Robu.in `R241403` | 4 |
| `C1` | Samsung CL21A106KAYNNNE | 10 µF, 25 V, X5R, 0805 | Robu.in `1544916` (or Evelta `110-CL21A106KAYNNNE`) | 1 |
| `R2`, `R3`, `R11`–`R14` | YAGEO RC1206FR-0710KL | 10 kΩ, 1%, 0.25 W, 1206 | element14 India `9241000` | 6 |

**MOSFET choice (`Q1`–`Q4`).** Order the HXY part by SKU, not a generic "SI2300": parts sold under that name vary widely.

| Part | RDS(on) max at 2.5 V gate | Max power (datasheet) | Supplier SKU |
| :--- | :---: | :---: | :--- |
| HXY SI2300-HXY (fitted) | 42 mΩ | 0.35 W | Robu.in `R248300` |
| XBLW AO3416A (alternate for more stall margin) | 26 mΩ | 1.4 W | Robu.in `R194609` |

* At 42 mΩ, the SI2300-HXY reaches its 0.35 W rating at about 2.9 A continuous. For motors that draw more than about 2.5 A each at full throttle, fit the AO3416A.
* AO3400 / AO3400A is not an upgrade here. Alpha & Omega rates the AO3400A at 48 mΩ maximum at 2.5 V.
* The HXY datasheet numbers its pins G = 1, D = 2, S = 3, while this footprint uses G = 1, S = 2, D = 3. The physical layout is the same: the single leg is the drain. Tell the assembler to go by the package drawing, not the pin numbers.

### Fitted after PCBA (DNP for factory assembly)

| Designator | Component | Qty |
| :--- | :--- | :---: |
| `U1` | Seeed XIAO ESP32-S3 | 1 |
| `MPU-6050` | GY-521 module (pads 5 and 6, XDA/XCL, are not on the PCB) | 1 |
| `C3`, `C4` | 220 µF radial electrolytic, ≥ 6.3 V, 6.3 mm diameter, 2.5 mm pitch | 2 |
| (no designator) | 22 µF leaded capacitor, ≥ 6.3 V, fitted at the MPU header | 1 |
| `BAT_SMALL1` | 1S LiPo leads | 1 |
| `M1`–`M4` | Motor leads | 4 |

---

## Before ordering

- [ ] **Re-export the fabrication files.** `production/gerber/` and `production/gerber.rar` predate the enlarged `BAT_SMALL1` pads and the `+` / `-` marks. Run DRC, then export Gerbers, drill files and the archive together.
- [ ] Include **`B.Paste`** in the export. The assembler needs it for the bottom-side stencil. It should have 34 openings.
- [ ] Open the new `B.Silkscreen` Gerber and confirm the `BAT_SMALL1` `+` and `-` are visible.
- [ ] If fitting an alternate `Q1`–`Q4`, update the value in KiCad and the BOM before ordering.
- [ ] Check stock and pack sizes for every supplier SKU.
- [ ] Check every bottom-side part in the assembler's placement preview or first-article photo (table below).

### Bottom-side placement check

CPL positions are in millimetres and share the Gerber origin. Rotations are KiCad's own values, normalised to 0–359°, with no assembler-specific correction. Assemblers may define 0° differently for SOT-23 and SMA parts, or mirror bottom-side angles, so send them this table with the CPL.

Directions use board coordinates. "Front" is the edge nearest the XIAO's USB connector, and "rear" is the `BAT_SMALL1` edge.

| Part | CPL rotation | Must look like this |
| :--- | :---: | :--- |
| `Q1` | 180 | Drain toward the `M1` edge; gate is the front pin of the G/S pair |
| `Q2` | 0 | Drain toward the `M2` edge; gate is the rear pin of the G/S pair |
| `Q3` | 180 | Drain toward the `M3` edge; gate is the front pin of the G/S pair |
| `Q4` | 0 | Drain toward the `M4` edge; gate is the rear pin of the G/S pair |
| `D1`, `D2`, `D4` | 270 | Cathode band toward the front |
| `D3` | 90 | Cathode band toward the **rear** |

A reversed diode shorts the battery when its MOSFET turns on.

---

## Fabrication

1. After the re-export described above, upload `production/gerber.rar`, or a `.zip` of everything in `production/gerber/` (`.gbr` layers plus the `PTH` and `NPTH` `.drl` files).
2. Settings: 2-layer FR4, 1.6 mm, 1 oz copper, tented vias.
3. The board has plated slots (`U1` pads 15 and 16, 1.8 × 0.9 mm). Confirm the fabricator's preview shows them as slots.
4. The mounting holes are drawn on `Edge.Cuts`, so the `NPTH` drill file is empty by design.
5. For PCBA, send the assembler the BOM and CPL from `production/`, the `B.Paste` Gerber and the placement table above. Specify **bottom-side SMT only**, 15 parts.

---

## Assembly after PCBA

Battery positive is `BAT_SMALL1` pin 1 (`BAT_L`), the pad on the `M4` side. Pin 2, on the `M3` side, is `GND`. The `+` and `-` marks are on the bottom silkscreen (`B.SilkS`) beside the pads. There are no marks on the front, and both pads have the same shape, so check with a multimeter. The board has no reverse-polarity protection, so a reversed LiPo will destroy it.

1. **XIAO:** seat it flat on the board, without headers. Solder the edge pads, then fill the `BAT+` and `BAT-` slots from the back so solder reaches the module's pads. Check continuity from `BAT_L` and `GND` to the module, and check there is no short between them.
2. **`C3` and `C4`:** the footprints are on the bottom side. The square pad is positive (`BAT_L`). Mount `C3` slanted, with bent leads, so it clears the GY-521 and the frame. Insulate any exposed lead.
3. **Battery and motor leads:** solder these before the GY-521, because the module covers `BAT_SMALL1`. Trim the joints flush.
4. **Kapton tape:** cover the board under the GY-521, including the `C3` and `BAT_SMALL1` joints.
5. **GY-521 and 22 µF capacitor:** fit the module flush. Pass the capacitor leads through the module and the `ESP_3.3V` (pin 1, square) and `GND` (pin 2) holes. If it is polarised, positive goes to pin 1.
6. **First power-up:** with props off, use a current-limited 3.7 V supply before connecting a LiPo. A small spark when plugging in a LiPo is normal, because 440 µF sits directly on `BAT_L`.

---

## Design notes and accepted risks (v2 prototype)

* **Mounting holes:** the FR4 wall is only 0.20 mm at (127.1, 121.75) and 0.21 mm at (152.7, 121.45), and `BAT_L` copper is 0.29–0.30 mm from both holes. There are no rear holes; the frame supports the board. Accepted by the designer. Use nylon M2 screws or insulating washers, because a metal screw head can reach `BAT_L`.
* **Edge-clearance DRC:** the violations at these holes are excluded in the project file.
* **Screw length:** screw tips must not reach the LiPo.
* **GY-521 clearance:** the module sits over `BAT_SMALL1` and the `C3` joints. Mitigated by Kapton tape and the slanted `C3`; the remaining risk is accepted.
* **No capacitors across the motor leads:** omitted to avoid PWM turn-on current spikes through the MOSFETs. `D1`–`D4` clamp the inductive turn-off.
* **USB and motors:** the motors stay connected to `BAT_L` whenever a battery is fitted. With USB connected and no battery, the XIAO's charger drives `BAT_L`.

### Firmware requirements

* Boot disarmed, with all PWM outputs low, and arm only on an explicit command.
* Refuse to arm while a USB host is detected.
* USB host detection does **not** detect a plain charger or power bank, because the XIAO `5V` pin is not connected on this board. Remove the props before connecting USB.

---

## Repository structure

```text
.
├── xiao_s3.kicad_v2_pro.kicad_pro    # KiCad 10 project
├── xiao_s3.kicad_v2_pro.kicad_sch    # Schematic
├── xiao_s3.kicad_v2_pro.kicad_pcb    # PCB layout
├── sym-lib-table, fp-lib-table       # Library tables (${KIPRJMOD} paths)
├── lib/
│   ├── symbols/esp.kicad_sym
│   └── footprints/espdrone.pretty/   # XIAO and MPU header footprints
├── production/
│   ├── gerber/                       # .gbr layers, .drl drills, .gbrjob
│   ├── gerber.rar                    # The same files, archived
│   ├── xiao_s3.kicad_v2_pro.csv      # BOM
│   └── xiao_s3.kicad_v2_pro-all-pos.csv  # CPL / pick-and-place
├── AIREVIEW.md                       # Design-review brief
└── README.md
```

---

## License

Open-source hardware: feel free to modify, fork and adapt for your own micro-drone builds.
