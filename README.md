# Seeed XIAO ESP32-S3 1S Brushed Drone Carrier Board (v2)

A compact, lightweight, 2-layer flight controller carrier PCB designed for **1S LiPo brushed micro-drones**, built around the **Seeed XIAO ESP32-S3** and a flush-mounted **GY-521 (MPU-6050)** IMU.

Revision **v2** streamlines the power architecture by removing the external power switch and external 3.3V LDO—relying directly on the XIAO's onboard 3.3V regulator—while maintaining a hand-solderable, hobbyist-friendly layout.

---

## Key Features

* **MCU:** Seeed XIAO ESP32-S3 (custom 16-pin footprint including bottom `BAT+` / `BAT-` pads; mounted via 2.54 mm headers).
* **IMU:** Flush-mounted GY-521 (`MPU-6050`) 6-axis accelerometer/gyroscope.
* **Motor Drive (4× Brushed Channels):**
  * 4× `SI2300` N-channel MOSFETs (`Q1`–`Q4`) for high-frequency PWM control.
  * 4× `SS24-MS` Schottky flyback diodes (`D1`–`D4`) to clamp inductive turn-off spikes.
* **Power & Filtering:**
  * 1S LiPo (`3.7 V` nominal / `4.2 V` max) input via Harwin spring finger (`BAT+`) and `GND` return.
  * Switchless, LDO-free architecture.
  * **Dual `220 µF` electrolytic bulk capacitors** (`C3A`, `C3B`, `440 µF` total) placed symmetrically on opposite sides of the `BAT_L` rail for lower ESR, reduced voltage sag on throttle punches, and balanced center of gravity.
  * `10 kΩ / 10 kΩ` resistor divider on `ADC_S` for battery voltage monitoring (smoothed in firmware via sample averaging; no hardware `C_ADC` required).
* **Mechanical & Layout:**
  * 2-layer FR4 PCB with solid `B.Cu` `GND` plane and `F.Cu` `GND` pour with keepout/Rule Area clearances.
  * Electrically isolated `2.2 mm` non-plated (`NPTH`) mounting holes sized for **M2 self-tapping screws**.
  * Custom `Edge.Cuts` outline with DRC-verified clearances.

---

## Hardware Architecture & Design Notes

* **No capacitors across motor leads (`M+` / `M-`):** Omitted intentionally to prevent repetitive PWM turn-on current spikes ($I_{\text{peak}} \approx C \cdot \frac{dV}{dt}$) from heating or stressing the `SI2300` MOSFETs. Inductive spikes are handled by the `SS24-MS` flyback diodes.
* **DNP (Do Not Populate) Modules:** The XIAO ESP32-S3 (`U1`) is flagged as **DNP** and excluded from BOM/position outputs for PCBA so only the carrier SMD components are assembled if ordering factory SMT.
* **Normal Plug-In Spark:** Because `440 µF` of bulk capacitance sits directly on `BAT_L` (switchless design), a small inrush spark when plugging in a charged 1S LiPo is normal. Always double-check battery polarity (`+` to `BAT_L`, `-` to `GND`) before first power-up.

---

## Repository Structure

```text
v2/
├── xiao_s3.kicad_v2_pro.kicad_pro   # KiCad project file
├── xiao_s3.kicad_v2_pro.kicad_sch   # Schematic (ERC verified)
├── xiao_s3.kicad_v2_pro.kicad_pcb   # 2-layer PCB layout (0 DRC errors)
├── sym-lib-table                    # Portable symbol library table (${KIPRJMOD})
├── fp-lib-table                     # Portable footprint library table (${KIPRJMOD})
├── lib/
│   ├── symbols/                     # Custom .kicad_sym libraries
│   ├── footprints/                  # Custom .pretty footprint folders
│   └── 3dmodels/                    # Local .step / .wrl 3D models
├── production/
│   ├── gerber/                      # 2-layer Gerbers (.gtl/.gbl/.gts/.gbs/.gto/.gbo/.gm1) + Excellon .drl
│   ├── xiao_s3.kicad_v2_pro-all-pos.csv  # SMD Pick-and-Place (CPL) file
│   └── bom.csv                      # Bill of Materials
├── scripts/                         # Helper automation scripts (e.g., Edge.Cuts generator)
└── docs/                            # Datasheets, pinouts, and reference images
```

---

## Bill of Materials (Core Components)

| Designator | Component | Package / Notes | Qty |
| :--- | :--- | :--- | :---: |
| `U1` | Seeed XIAO ESP32-S3 | Custom 16-pin footprint (DNP for PCBA; 2.54 mm headers) | 1 |
| `U2` | GY-521 (MPU-6050) | Flush-mounted IMU breakout module | 1 |
| `Q1`–`Q4` | `SI2300` N-Channel MOSFET | SOT-23 | 4 |
| `D1`–`D4` | `SS24-MS` Schottky Diode | Flyback protection | 4 |
| `C3A`, `C3B` | `220 µF` Electrolytic Capacitor | Radial (`6.3 V` or `10 V`), placed symmetrically on `BAT_L` | 2 |
| `R_DIV` | `10 kΩ` Resistors | Battery voltage divider (`ADC_S`) | 2 |
| `BAT+` | Harwin Spring Finger | 1S LiPo positive contact | 1 |

*(Refer to `production/bom.csv` for the complete, exact component list and footprints.)*

---

## Manufacturing & Assembly

### Bare PCB Fabrication

1. Compress all files inside `production/gerber/` (`.gtl`, `.gbl`, `.gts`, `.gbs`, `.gto`, `.gbo`, `.gm1`, and `.drl`) into a single `.zip` archive.
2. Upload the `.zip` to your PCB fabricator (e.g., JLCPCB, PCBWay, Robu).
3. Recommended specs: **2-layer FR4**, **1.6 mm** (or **1.0 mm** for ultra-light builds), **1 oz copper**, **tented vias**.

### Hand Soldering Tips

* Solder the SMD components (`SI2300`, `SS24-MS`, resistors, and spring finger) first before installing through-hole headers and radial capacitors.
* If vertical frame clearance is tight, bend the `220 µF` capacitor leads 90° and lay them flat along the board edges.
* Keep M2 self-tapping screw lengths short enough that the tips cannot puncture the 1S LiPo pack beneath the frame.

---

## License

Open-source hardware — feel free to modify, fork, and adapt for your own micro-drone builds.