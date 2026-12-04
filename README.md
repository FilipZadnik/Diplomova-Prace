# Modulární platforma pro vývoj a energetickou analýzu nositelných senzorických zařízení

| Složka / soubor | Co obsahuje |
|---|---|
| `DP/` | **Hlavní KiCad projekt** (schémata a rozpracovaná DPS) |
| `DP/PDF_EXPORT/` | **Exporty schémat v PDF** (pro rychlé prohlédnutí bez KiCadu) |
| `Dokumentace/` |  **Datasheety a podklady** k použitým součástkám |
| `Diplomova_prace_zadani.txt` | Zadání práce |
| `Vyber MCU.txt`, `porovnani20BaL15.txt`, `soucastky_v3.txt` | Poznámky k výběru MCU a součástek |

---

## Struktura schématu (`DP/`)

Schéma je rozdělené do 4 listů ([DP/DP.kicad_pro](DP/DP.kicad_pro)):

1. **`DP.kicad_sch`** – Napájení a správa baterie (PMIC **nPM1300**, USB-C + ESD ochrana, Li-Po konektor)
2. **`mcu.kicad_sch`** – Řídicí jednotka (**nRF54LM20B**, BLE 2.4 GHz anténa, QSPI Flash **IS25WP256D**, SWD, konektor `J4` pro senzorový modul)
3. **`energy_measurement.kicad_sch`** – Dvourozsahové měření spotřeby modulu (2× **INA228** + load switch **TPS22917**, rozsahy LOW `1 µA – 4 mA` a HIGH `1 mA – 100 mA`)
4. **`sensors.kicad_sch`** – Senzorová část: IMU **LSM6DSV80X** na hlavní desce + návrh demonstračního modulu (**SHT40**, **BME688**, **LMT84**, **TEMT6000**, ID EEPROM **24AA02E48**)

---
