![Tasterplatine](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/buttons/3d_iso.jpg)

Die vier Aktionstasten der [[Fernbedienung]] sitzen auf einer eigenen kleinen Platine (35 × 41,5 mm). So lassen sie sich unabhängig von der Hauptplatine im Gehäuse platzieren.

## Aufbau

- **4× Taster 12 × 12 mm** (THT), Farben Rot, Gelb, Blau, Grün wie die Tasten im Spiel
- **JST-XH-Stecker, 5-polig, liegend:** GND und je eine Leitung pro Taste
- **3 Befestigungslöcher** für M2,5

Mehr ist nicht drauf. Jede Taste schaltet ihre Leitung nach GND. Die Pull-up-Widerstände (je 10 kΩ nach 3,3 V) sitzen auf der Hauptplatine. Kondensatoren zum Entprellen gibt es bewusst nicht, das übernimmt die Firmware: Eine Taste gilt erst als gedrückt, wenn sie dreimal hintereinander im Abstand von 20 ms gedrückt gemessen wurde.

Für die Taster gab es keinen passenden KiCad-Footprint. Ich habe ihn nach der Herstellerzeichnung selbst gezeichnet: Raster 12,5 × 5,0 mm, Bohrung 1,2 mm, je zwei Beine intern verbunden. Er liegt in der eigenen Bibliothek unter [`kicad/libs/zzzz_Own.pretty`](https://github.com/Wyphorn/MarioKartRC/tree/main/kicad/libs/zzzz_Own.pretty).

## Was die Tasten tun

| Taste | Direct Mode |
|---|---|
| Blau | Sound der Figur |
| Rot | Licht an/aus |
| Grün | Stern: Musik, Regenbogen in der Figur und pulsierendes Licht |
| Gelb | noch frei |

Im Menü der Fernbedienung bestätigst du mit Grün und gehst mit Rot zurück. Was die Tasten im Game Mode tun, ist noch offen. Mehr dazu unter [[Firmware Fernbedienung|Firmware-Fernbedienung]] und [[Spielmodi]].

## Teileliste

Alle Bauteile auf dieser Platine, direkt aus dem Schaltplan. Dieselbe Liste gibt es als [CSV-Datei](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/buttons.csv). Module, Kabel und alles, was außerhalb der Platine sitzt, stehen mit Bezugsquellen unter [[Nachbauen]].

Widerstände und Kondensatoren sind Standardware. Die Bauform 0805 bzw. 1206 und der Wert reichen zum Bestellen. Größere Keramikkondensatoren (10 µF, 22 µF) möglichst als X7R mit mindestens 16 V.

| Referenz | Funktion | Wert | Bauform | Anzahl | Bestellnummer / Hinweis |
|---|---|---|---|---|---|
| SW1 | Taste Rot | – | Taster 12 × 12 mm, THT | 1 | siehe [[Nachbauen]] |
| SW2 | Taste Gelb | – | Taster 12 × 12 mm, THT | 1 | siehe [[Nachbauen]] |
| SW3 | Taste Blau | – | Taster 12 × 12 mm, THT | 1 | siehe [[Nachbauen]] |
| SW4 | Taste Grün | – | Taster 12 × 12 mm, THT | 1 | siehe [[Nachbauen]] |
| J1 | Kabel zur Fernbedienung | – | JST-XH 5-polig, liegend | 1 |  |

## Dateien

- Schaltplan: [SVG](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/buttons/schematic.svg) · [PDF](https://github.com/Wyphorn/MarioKartRC/raw/main/docs/images/buttons/schematic.pdf)
- KiCad-Projekt: [`kicad/projects/buttons`](https://github.com/Wyphorn/MarioKartRC/tree/main/kicad/projects/buttons)
- Gerber: [`buttons_v1_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/buttons/gerber/buttons_v1_pcbway.zip)

| Oberseite | Unterseite |
|---|---|
| ![Oberseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/buttons/layer_top.png) | ![Unterseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/buttons/layer_bottom.png) |
