# RadioTerra – telepítők / installers

**Magyar** | [English](#english)

A RadioTerra rádiós lefedettségtervező program tesztverziói. Ez a tároló csak a kész telepítőket tartalmazza, a program forráskódja zárt.

**Letöltés:** a jobb oldali **Releases** résznél, vagy a [legfrissebb kiadásnál](../../releases/latest).

## Mit tud

- Lefedettségi térkép az NTIA ITM (Longley–Rice) modellel, 30 m-es Copernicus domborzaton
- Erdő és beépített terület hatása (ESA WorldCover)
- Kész profilok: 2 m és 70 cm FM/DMR átjátszó, Meshtastic EU868 és US915 (USA, Kanada)
- Útvonalprofil rálátással és Fresnel-zónával
- Hálózati nézet: több állomás együtt, legerősebb állomás, átfedés, hézagok
- Helyoptimalizáló: hová érdemes új átjátszót vagy Meshtastic-csomópontot tenni
- Mérések betöltése (Meshtastic `rangetest.csv`, CSV, GPX) és a modell kalibrálása
- Magyar és angol felület, nyelvválasztóval

## Tesztverzió

A tesztverziókban minden funkció kulcs nélkül elérhető. A 0.1.16-tól kezdve egy tesztverzió a készítésétől számított 90 napig számol; az utolsó 14 napban figyelmeztet. Utána töltsd le a legfrissebbet, az állomásaid megmaradnak.

## Telepítés

| Rendszer | Fájl | Megjegyzés |
| --- | --- | --- |
| Windows 10/11 | `…_x64-setup.exe` vagy `…_x64_en-US.msi` | A SmartScreen figyelmeztethet, mert a telepítő még nincs aláírva: „További információ” → „Futtatás mindenképp”. |
| macOS | `…_universal.dmg` | Az első indításnál: jobb klikk a programon → „Megnyitás”, mert még nincs Apple-aláírás. |
| Ubuntu / Debian | `…_amd64.deb` | `sudo dpkg -i RadioTerra_*_amd64.deb`, indítás: `radioterra-app` vagy a menüből. |
| Más Linux | `…_amd64.AppImage` | `chmod +x RadioTerra_*.AppImage`, majd futtasd. |

Az első számításnál a program letölti a szükséges domborzati és felszínborítási adatokat (csempénként 40–75 MB), utána a gépen tárolja őket.

A futó verzió a bal oldali sáv alján látszik („RadioTerra v0.1.…”). Hibabejelentésnél ezt is írd meg.

## Visszajelzés

Hibát, ötletet és méréseket a tesztelői csoportban vagy közvetlenül a fejlesztőnek várunk. A valódi mérések (Meshtastic hatótávteszt, menetmérés RSSI-vel) különösen hasznosak: ezekből derül ki, mennyire pontos a modell.

## Adatforrások

Domborzat: Copernicus DEM GLO-30 © DLR e.V. 2010–2014 és © Airbus Defence and Space GmbH 2014–2018, az ESA és az Európai Unió Copernicus programja keretében. Felszínborítás: ESA WorldCover 2021 (CC BY 4.0). Alaptérkép: OpenFreeMap © OpenMapTiles, © OpenStreetMap közreműködők; OpenTopoMap (CC-BY-SA). Terjedési modell: NTIA ITM.

---

<a id="english"></a>

# RadioTerra – installers (English)

[Magyar](#radioterra--telepítők--installers) | **English**

Test versions of RadioTerra, a radio coverage planning application. This repository contains only the ready-to-use installers; the program is closed source.

**Download:** see **Releases** on the right, or go to the [latest release](../../releases/latest).

## Features

- Coverage maps using the NTIA ITM (Longley–Rice) model on 30 m Copernicus terrain data
- Effects of forests and built-up areas (ESA WorldCover)
- Ready-made profiles: 2 m and 70 cm FM/DMR repeaters, Meshtastic EU868 and US915 (USA, Canada)
- Path profile with line of sight and Fresnel zone
- Network view: multiple stations together, strongest station, overlap, gaps
- Site optimizer: where to place a new repeater or Meshtastic node
- Measurement import (Meshtastic `rangetest.csv`, CSV, GPX) and model calibration
- English and Hungarian interface, with a language selector

## Test versions

All features of the test versions are available without a key. From 0.1.16 on, a test version calculates for 90 days after it was built and warns you during the last 14 days. After that, download the latest one; your stations are kept.

## Installation

| System | File | Notes |
| --- | --- | --- |
| Windows 10/11 | `…_x64-setup.exe` or `…_x64_en-US.msi` | SmartScreen may show a warning because the installer is not signed yet: “More info” → “Run anyway”. |
| macOS | `…_universal.dmg` | On first launch, right-click the app → “Open”, because it is not signed with an Apple certificate yet. |
| Ubuntu / Debian | `…_amd64.deb` | `sudo dpkg -i RadioTerra_*_amd64.deb`, then start it with `radioterra-app` or from the menu. |
| Other Linux | `…_amd64.AppImage` | `chmod +x RadioTerra_*.AppImage`, then run it. |

Before the first calculation, the program downloads the terrain and land cover data it needs (40–75 MB per tile) and then stores it on your computer.

The running version is shown at the bottom of the left sidebar (“RadioTerra v0.1.…”). Please include it in bug reports.

## Feedback

Please send bug reports, ideas and measurements to the testers' group or directly to the developer. Real-world measurements (Meshtastic range tests, drive tests with RSSI) are especially useful, because they show how accurate the model is.

## Data sources

Terrain: Copernicus DEM GLO-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under Copernicus by the European Union and ESA. Land cover: ESA WorldCover 2021 (CC BY 4.0). Base map: OpenFreeMap © OpenMapTiles, © OpenStreetMap contributors; OpenTopoMap (CC-BY-SA). Propagation model: NTIA ITM.
