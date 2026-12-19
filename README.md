# RadioTerra – telepítők

A RadioTerra rádiós lefedettségtervező program tesztverziói. Ez a tároló csak a kész telepítőket tartalmazza, a program forráskódja zárt.

**Letöltés:** a jobb oldali **Releases** résznél, vagy a [legfrissebb kiadásnál](../../releases/latest).

## Mit tud

- Lefedettségi térkép az NTIA ITM (Longley–Rice) modellel, 30 m-es Copernicus domborzaton
- Erdő és beépített terület hatása (ESA WorldCover)
- Kész profilok: 2 m és 70 cm FM/DMR átjátszó, Meshtastic EU868
- Útvonalprofil rálátással és Fresnel-zónával
- Hálózati nézet: több állomás együtt, legerősebb állomás, átfedés, hézagok
- Mérések betöltése (Meshtastic `rangetest.csv`, CSV, GPX) és a modell kalibrálása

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

Domborzat: Copernicus DEM GLO-30 © DLR e.V. 2010–2014 és © Airbus Defence and Space GmbH 2014–2018, az ESA és az Európai Unió Copernicus programja keretében. Felszínborítás: ESA WorldCover 2021 (CC BY 4.0). Alaptérkép: © OpenStreetMap közreműködők. Terjedési modell: NTIA ITM.
