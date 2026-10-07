Du willst das nachbauen? Sehr gern. Hier steht, was du brauchst, wo du es herbekommst und in welcher Reihenfolge du vorgehst. Die Hintergründe zu jedem Teil stehen auf den Hardware-Seiten.

> **Stand Oktober 2026:** Die V2-Platinen sind bestellt, aber noch nicht aufgebaut. Was hier zu V2 steht, ist geplant, nicht erprobt. Bei V1 kennst du die Macken aus [[Pannen und Lehren|Pannen-und-Lehren]].

## Was du brauchst

Pro Spieler: **ein Auto** und **eine Fernbedienung**. Das ergibt vier Platinen: [[Kart-Board]] und [[Schalter-Platinchen]] fürs Auto, [[Fernbedienung]] und [[Tasterplatine]] für die Fernbedienung.

Wo immer möglich, haben die Bauteile eine feste Bestellnummer eines Herstellers mit Datenblatt. Module wie das ESP32-Board, das Display oder der Motortreiber und Kleinteile wie Schiebeschalter und Akkukontakte gibt es aber nur als Handelsware. Achte dort beim Kauf auf Maße und Pinbelegung. Wo ich einen Link angebe, ist das genau das Teil, das ich verbaut habe. Händlerlinks ändern sich aber, und unter derselben Nummer kann irgendwann etwas anderes kommen.

### Bauteile auf den Platinen

Die kompletten Stücklisten direkt aus KiCad, mit Referenzen und Footprints:
[Kart-Board](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/kart.csv) · [Schalter-Platinchen](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/switch.csv) · [Fernbedienung](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/controller.csv) · [Tasterplatine](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/buttons.csv)

Die wichtigen Teile mit Bestellnummer:

| Teil | Bestellnummer | Hersteller | Wo | Anzahl |
|---|---|---|---|---|
| 5-V-Schaltregler | AP63205WU-7 | Diodes Inc. | Kart-Board | 1 |
| Spule 4,7 µH | SRN6045-4R7Y | Bourns | Kart-Board | 1 |
| NPN-Transistor | MMBT2222A | diverse | Kart-Board 3, Fernbedienung 1 | 4 |
| P-MOSFET, groß | AO4407A | Alpha & Omega | Schalter-Platinchen | 2 |
| Schottky-Diode 3 A | SS34 | diverse | Schalter-Platinchen | 1 |
| Elko 2200 µF / 10 V *(optional)* | EEEFK1A222AQ | Panasonic | Schalter-Platinchen | 1 |
| 3,3-V-LDO | MCP1826T-3302E/DC | Microchip | Fernbedienung | 1 |
| P-MOSFET, klein | DMG2301L-7 | Diodes Inc. | Fernbedienung | 2 |
| Schottky-Diode 1 A | SS14 | diverse | Fernbedienung | 1 |
| RGB-LED | WS2812B | Worldsemi | Schalter-Platinchen 1, Fernbedienung 1 | 2 |
| Elko 220 µF / ≥ 10 V, 6,3 × 5,4 mm | – | | Kart-Board 1, Fernbedienung 1 | 2 |

- **Widerstände und Keramikkondensatoren:** Bauform 0805, die größeren Kondensatoren (10 µF / 25 V, 22 µF / 16 V, X7R) in 1206. Werte siehe Stücklisten.
- **MCP1826:** Bei Digikey „Cut Tape (CT)“ wählen, sonst kommt eine Rolle mit 4000 Stück.
- **220-µF-Elkos:** Meine sind No-Name. Nimm einen Markentyp in 6,3 × 5,4 mm mit mindestens 10 V. Höhere Bauformen passen nicht.
- **Ersatz für den DMG2301L-7:** Der DMG2301LK-7 hat dieselbe Pinbelegung und passt ohne Änderung.

### Module und Teile außerhalb der Platinen

**Auto:**

| Teil | Hinweis |
|---|---|
| Carrera-RC-Auto (2013) | Basis: Karosserie, Fahrwerk, Motor, Getriebe |
| ESP32-C6-SuperMini | Ich nutze das Board von MakerGO ([meins](https://www.amazon.de/dp/B0FKH2M99L)). Es gibt Varianten, prüf die Pinbelegung gegen den Footprint. |
| BTS7960-Motortreibermodul | das übliche Modul mit Schraubklemmen und 2×4-Stiftleiste, [meins](https://de.aliexpress.com/item/1005010250666602.html) |
| Servo Multiplex MS-12022 MG DIGI | [direkt bei Multiplex](https://shop.multiplex-rc.de/de/servo-ms-12022-mg-digi-p2637/), dazu ein gedruckter Halter für deinen Chassis-Typ |
| DFPlayer Mini + microSD-Karte + Lautsprecher | [mein DFPlayer](https://de.aliexpress.com/item/1005008209885534.html), [meine Lautsprecher](https://www.amazon.de/dp/B0CMQCQQV4) |
| LSM6DS3-Breakout | 7-polige Variante, [meins](https://de.aliexpress.com/item/1005008671494591.html) |
| 4-fach DIP-Schalter | Figurenwahl, [meine](https://www.amazon.de/dp/B0DP8MK9TB) |
| 10× WS2812B | 3 als kleiner Ring im Kopf, 7 im Körper der Figur, [meine](https://de.aliexpress.com/item/1005007580679026.html) |
| 3× IR-LED 940 nm | Typ noch offen, siehe [[Strecke und IR-System|Strecke-und-IR-System]] |
| 2× 18650 + Halter | ich nutze Murata VTC6 (3120 mAh), [mein Halter](https://de.aliexpress.com/item/1005008803291008.html) mit gedrucktem Adapter im Akkufach |
| Schiebeschalter 2P3T, 8 Pins | [meine](https://www.amazon.de/dp/B01N6U155N), dieselben wie in der Fernbedienung |
| 8-poliges Flachbandkabel mit IDC-Steckern | Kart-Board ↔ Schalter-Platinchen. Meins kommt aus der Grabbelkiste: zwei IDC-Buchsen 2×4, Raster 2,54 mm, selbst verpresst (vorher durchpiepen!). |

**Fernbedienung:**

| Teil | Hinweis |
|---|---|
| ESP32-C6-SuperMini | wie im Auto, [meins](https://www.amazon.de/dp/B0FKH2M99L) |
| ADS1115-Breakout | Modul mit eigenen I²C-Pull-ups, Adresse 0x48, [meins](https://de.aliexpress.com/item/1005008768714509.html) |
| Display 1,9" IPS 170 × 320, ST7789, SPI | ohne eigenen Spannungsregler, läuft an 3,3 V, [meins](https://de.aliexpress.com/item/1005007298032441.html) |
| 2× PS2-Analogstick-Modul | [meine](https://de.aliexpress.com/item/1005005496037039.html) |
| 2× ERM-Vibrationsmotor 28 × 12 mm, 3–6 V | [meine](https://www.amazon.de/dp/B085G37426) |
| 4× Taster 12 × 12 mm, THT | für die Tasterplatine, [meine](https://de.aliexpress.com/item/1005005924012567.html) |
| Schiebeschalter 2P3T, 8 Pins | aus / Game / Direct, [meine](https://www.amazon.de/dp/B01N6U155N) |
| 1× 18650 + Halter | [mein Halter](https://de.aliexpress.com/item/1005008803291008.html) |
| JST-XH-Kabel | Sticks (5-polig), Display (8-polig), Tasterplatine (5-polig) |

**Kabel:** Für Akku- und Motorleitungen im ganzen Projekt **20 AWG**, und zwar **feindrähtige Silikonlitze**, wie sie im RC-Bereich üblich ist ([meine](https://www.amazon.de/dp/B0DGV5ZM25)). Steifer PVC-Draht drückt auf 3 cm den Akkuhalter weg. Kleine Abgänge wie LEDs, Lautsprecher und Licht kommen in Stiftleisten-Bohrungen.

## Platinen bestellen

Für jede Platine liegt ein Gerber-ZIP im Repo:

| Platine | Gerber |
|---|---|
| Kart-Board V2 | [`kart_v2_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/kart/gerber/kart_v2_pcbway.zip) |
| Schalter-Platinchen | [`switch_v1_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/switch/gerber/switch_v1_pcbway.zip) |
| Fernbedienung V2 | [`controller_v2_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/controller/gerber/controller_v2_pcbway.zip) |
| Tasterplatine | [`buttons_v1_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/buttons/gerber/buttons_v1_pcbway.zip) |

Alle sind zweilagig, 1,6 mm dick und mit Werten erzeugt, die jeder günstige Fertiger schafft. Ich bestelle bei PCBWay, und zwar jede Platine einzeln statt als Nutzen, aber alle in einer Bestellung. So gibt es saubere Kanten und nur einmal Versand.

## Aufbauen

- **Erst SMD, dann bedrahtet:** Die kleinen Teile lötest du, solange die Platine noch flach liegt.
- **Dünner Lötdraht** für SMD, das erleichtert das Leben ungemein.
- **Gepolte Bauteile prüfen:** Dioden, Elkos, LEDs. Auf der Fernbedienung V1 musst du die Diode D2 **entgegen dem Bestückungsdruck** einlöten, Kathodenring zur Seite von +BATT. Auf V2 ist das korrigiert.
- **Die MOSFETs richtig herum:** Beim Verpolschutz fällt ein vertauschter FET im Test nicht auf. Er schützt dann nur nicht. Halte dich genau an den Bestückungsdruck.
- **Akkuleitungen** direkt in die Bohrungen einlöten, `+` und `−` stehen im Bestückungsdruck.
- **C3 auf dem Schalter-Platinchen ist optional.** Lass ihn erst weg und rüste ihn nach, falls das Auto bei Stößen neu startet. **D2 dagegen bestücken.** Ersetzt du sie durch eine Brücke, setz `BAT_DIODE_DROP_V` in der Kart-Firmware auf 0.
- **Neue Kabel vor dem Einstecken durchpiepen**, vor allem das Flachbandkabel. Ein falsch verpresstes hat mir die 5-V-Schiene belastet.
- **Figurenwahl:** DIP-Schalter laut Tabelle auf [[Kart-Board]] einstellen. Den Widerstand R8 mit 4,7 kΩ bestücken.

## Firmware aufspielen

Du brauchst [PlatformIO](https://platformio.org/), zum Beispiel als VS-Code-Erweiterung, dann:

```bash
git clone https://github.com/Wyphorn/MarioKartRC.git
cd MarioKartRC/car-firmware
pio run -e car_v2 -t upload       # Auto, Kart-Board V2
cd ../fb-firmware
pio run -e fb_v2 -t upload        # Fernbedienung V2
```

- In beiden `platformio.ini` stehen die USB-Ports meiner Geräte. Pass `upload_port` und `monitor_port` an oder lösch die Zeilen.
- Für Updates über WLAN: `shared/mk_secrets.example.h` nach `shared/mk_secrets.h` kopieren und die Zugangsdaten eintragen. Details unter [[Firmware Kart|Firmware-Kart]].
- **Das erste Mal immer per USB**, denn erst danach stimmt die Partitionstabelle für Updates per WLAN.

## In Betrieb nehmen

1. **Fernbedienung einschalten**, Schalter auf **Direct**.
2. **Sticks kalibrieren:** Menü öffnen (Grün + Blau 3 s), dann **Kalibrierung → Offset** und **Min/Max**.
3. **Auto einschalten.** Es macht einen kurzen Selbsttest: Lenkung links, rechts, Mitte, Motor kurz vor und zurück, dann der Erkennungssound der Figur.
4. **Koppeln** passiert von selbst. Die Status-LEDs werden an beiden Geräten grün.
5. **Lenkung kalibrieren:** **Kalibrierung → Lenkung kalibrieren**, dann linken Anschlag, rechten Anschlag und geradeaus anfahren. Danach bei Bedarf **Servo-Trim**.

Alle Einzelheiten unter [[Firmware Fernbedienung|Firmware-Fernbedienung]] und [[Firmware Kart|Firmware-Kart]].

## Akkus: drei Regeln

Die 18650-Zellen sind **ungeschützt**. Auto und Fernbedienung haben einen Tiefentladeschutz in der Firmware, aber:

1. **Nach dem Fahren kommen die Zellen raus.** Im ausgeschalteten Zustand hängt noch etwas an der Zelle, über Wochen entlädt sie sich bis zum Totalschaden.
2. **Geladen wird außerhalb**, mit einem ordentlichen Ladegerät. Ich nutze ein SkyRC MC3000.
3. **Beim Einsetzen auf die Richtung achten.** Viele Halter nehmen Zellen auch verkehrt herum an. Der Verpolschutz fängt das ab, aber gewöhn es dir trotzdem gar nicht erst an.

## Sounds und SD-Karte

Die Sounds sind **nicht im Repo**. Die Rechte liegen bei Nintendo. Meine stammen aus der Sammlung zu Mario Kart 64 bei **The Sounds Resource**: <https://sounds.spriters-resource.com/nintendo_64/mariokart64/>

Die SD-Karte wird mit FAT32 formatiert. Ordner sind **zweistellig**, Dateien **dreistellig** (`02/004.mp3`), sonst findet der DFPlayer sie nicht. Die Ordnernummer ist die Nummer der Figur aus der DIP-Tabelle auf [[Kart-Board]].

| Ordner | Figur | fröhlich (Blau) | traurig (Akku leer) |
|---|---|---|---|
| `01` | Mario | 001, 002, 004 | 003, 005 |
| `02` | Luigi | 001, 002, 004 | 003, 005 |
| `03` | Yoshi | 001, 002, 004 | 003, 005 |
| `04` | Bowser | 001, 004 | 002, 003, 005 |
| `05` | Donkey Kong | 001, 003, 005 | 002, 004 |
| `06` | Peach | 001, 002, 004 | 003, 005 |
| `07` | Toad | 001, 002, 004 | 004, 005 |
| `08` | Rosalina | 001, 002, 004 | 004, 005 |

Für Rosalina habe ich noch keine eigenen Sounds, Mario Kart 64 kennt sie nicht.

**Deine eigene Auswahl:** Du musst dich nicht an fünf Dateien halten. Pack in jeden Ordner so viele Sounds, wie du für die Figur findest, nummeriert ab `001`, und trag dann in `car-firmware/src/main.cpp` ein, welche Nummern fröhlich und welche traurig sind:

```cpp
static const uint8_t kJoy_Mario[] = {1,2,4};   // Blau: zufällig einer davon
static const uint8_t kSad_Mario[] = {3,5};     // Akku leer
```

Die **erste** Nummer in `kJoy_…` ist zugleich der Erkennungssound beim Einschalten und beim Umstellen der Figur.

### Ordner `09`: Spiel-Sounds

| Datei | Sound | genutzt |
|---|---|---|
| `001.mp3` | Banane | vorgesehen |
| `002.mp3` | Stern, kurz | – |
| `003.mp3` | Federsprung | – |
| `004.mp3` | Countdown zum Rennstart | – |
| `005.mp3` | Ankündigung eines Rennens | – |
| `006.mp3` | Startsound des Spiels | – |
| `007.wav` | Stern-Lied, viermal hintereinander (12,4 s) | Grün im Direct Mode, auch für das pulsierende Licht |

Viele davon wird später eher die Basisstation abspielen als das Auto. Fürs Auto fehlen noch Sounds wie „von einem Panzer getroffen“.
