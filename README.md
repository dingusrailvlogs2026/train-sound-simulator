# Train Sound Simulator

A browser-based VVVF inverter sound simulator. Pick a notch, watch the speedometer and the pulse scope, and hear the inverter change pulse modes as the train speeds up and slows down.

**▶ Play it:** open `index.html` in Chrome or Safari (or use the GitHub Pages link once it's switched on).

## Features
- Notch controller: B5–B1, N (coast), P1–P5. Keys: **W** / ↑ toward power, **S** / ↓ toward brake, **N** neutral.
- Speedometer, motor frequency readout and status badge.
- Live modulation scope: reference wave, carrier and output pulses.
- Idle hum when the inverter is off.
- Loads VVVF Simulator pattern files (`.yaml`, or `.json`).
- 2-level and 3-level inverters, ASYNC / SYNC / CHM / SHE / HO / ΔΣ, carrier tables, vibrato and random modulation.

## Pattern files
The `patterns` folder has ready-to-load files. Click **Load pattern** in the page and choose one.

- Alstom
- HANKYU_8300_HITACHI_GTO
- HANSHIN_5500_MITSUBISHI_GTO
- JRE_209_MITSUBISHI
- JRE_E231-900_MITSUBISHI_IGBT
- JRE_E231_HITACHI
- JRE_E231_MITSUBISHI
- JRE_E233_1000_MITSUBISHI
- JRW_207-2000_TOSHIBA_IGBT
- JRW_207_0_MITSUBISHI_IGBT
- JRW_207_1000_TOSHIBA
- JRW_223-2000_HITACHI_IGBT
- JRW_223-2000_MITSUBISHI_IGBT
- KINTETSU_16600_HITACHI_IGBT
- KINTETSU_21020_MITSUBISHI_IGBT
- KINTETSU_7000_UPDATE_MITSUBISHI_IGBT
- KINTETSU_9820_HITACHI_IGBT
- MEITETSU_100_MITSUBISHI_GTO
- MEITETSU_100_MITSUBISHI_IGBT
- MY_PATTERN_LEVEL3
- N1000_SIEMENS_GTO
- N1000_SIEMENS_IGBT
- N1000_TOYO_IGBT
- NAGOYA-SUBWAY_6000
- OSAKA-METRO_10A_HITACHI_IGBT
- TOKYO-MONORAIL_2000_HITACHI_IGBT
- TOKYU_300_MITSUBISHI_IGBT
- TOKYU_5000_HITACHI_IGBT
- TOKYU_9000_HITACHI_GTO
- TOUBU_50050_HITACHI
- YOKOHAMA-RAILWAY_3000N_MITSUBISHI_IGBT

## Credits
- Sound engine is a JavaScript port of **[VVVF Simulator](https://github.com/VvvfGeeks/VVVF-Simulator) by VvvfGeeks**, including its CHM/SHE switching-angle tables. Used under its terms: free for **non-commercial** use, with a link back to the program.
- Pattern files (except `MY_PATTERN_LEVEL3.yaml`) are from VvvfGeeks' shared YAML collection for VVVF Simulator v1.10.0.0. As that collection notes, they are recreations and not exactly the same as the real trains.

This project is non-commercial. If you make a video with it, please link to VVVF Simulator in the description.
