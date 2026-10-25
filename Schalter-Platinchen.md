![Schalter-Platinchen](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/switch/3d_iso.jpg)

Das Schalter-Platinchen (im KiCad-Projekt „Mario Kart PCB Switch“, 56 × 50 mm) sitzt im Auto auf der Motorseite direkt unter dem BTS7960, und zwar so genau, dass das Motortreiber-Modul ohne ein einziges Kabel angeschlossen ist: Die Werks-Stiftleiste des Moduls (2×4, Steuersignale) steckt in einer Buchsenleiste auf dem Platinchen, und die beiden Stifte für B+ und B− kommen direkt vom Platinchen. Hier kommt auch der Akku an, und von hier aus wird verteilt. Es hat vier Aufgaben:

1. **Verpolschutz:** verkehrt eingelegte Zellen dürfen nichts kaputt machen.
2. **Hauptschalter:** aus heißt wirklich aus.
3. **Puffer:** Die Elektronik soll kurze Kontaktabrisse im Akkuhalter überstehen.
4. **Status-LED** und Anschluss für die LEDs der Figur

Es ist neu mit der zweiten Generation entstanden. Warum, steht unter „Was an V1 schiefging“ auf der Seite [[Kart-Board]].

## Aufbau

```
Akku 2S ─► Q1 ─┬─ Q2 ─► BATT_SW ─┬──────────────────────────► BTS7960 (Motorstrom)
             MID                 └─► D2 SS34 ─► BATT_KART ─┬─► Kart-Board (5-V-Regler, Akku-Messung)
                                                         C3 2200 µF
   Gates Q1/Q2 ── 100 kΩ ── MID
   Schiebeschalter zieht die Gates nach GND = an

Kart-Board ═══ Flachbandkabel (8-polig) ═══► Schalter-Platinchen ──► BTS7960 (PWM, 5 V, Enable)
                                                   └─► Status-LED ─► Figur (10 LEDs)
```

## Verpolschutz und Hauptschalter

Das Prinzip ist dasselbe wie bei der [[Fernbedienung]]: zwei P-MOSFETs gegeneinander, Source an Source. Q1 sperrt, wenn die Zellen verkehrt herum liegen. Q2 sperrt, wenn der Schalter auf „aus“ steht. Ein einzelner MOSFET schafft nicht beides, weil seine eingebaute Body-Diode in einer Richtung immer leitet.

Im Auto fließt aber viel mehr Strom: 8 A, wenn der Motor blockiert, dazu die 5-V-Schiene. Und das Gate sieht die volle Akkuspannung von bis zu 8,4 V. Der kleine DMG2301 aus der Fernbedienung verträgt am Gate nur 8 V. Deshalb sitzen hier zwei **AO4407A** im SOIC-8-Gehäuse:

| | AO4407A |
|---|---|
| Typ | P-Kanal, −30 V |
| Gate-Spannung max. | ±25 V |
| Einschaltwiderstand | max. 13 mΩ bei 10 V, 17 mΩ bei 6 V |
| Dauerstrom | 12 A (25 °C) |

Bei 3 A Fahrstrom setzt jeder FET etwa 0,15 W in Wärme um, bei blockiertem Motor etwa 1 W. Die Wärme geht beim SOIC-8 vor allem über die Drain-Pins ab, die an Kupferflächen auf der Oberseite hängen. Für den Fahrbetrieb reicht das locker. Hängt das Auto aber lange mit Vollgas an einer Wand, wird es warm. Beim nächsten Layout würde ich die Flächen unter den FETs zusätzlich auf der Unterseite anlegen und mit Vias verbinden. Das halbiert den Wärmewiderstand ungefähr.

Eine einfache Diode statt der FETs wäre keine Option gewesen: Bei 8 A und 0,5 V Spannungsabfall wären das 4 W.

Der Schalter selbst führt nur Mikroampere. Es ist derselbe kleine 2P3T-Schiebeschalter wie in der Fernbedienung. Zwei Stellungen sind „an“, eine Endstellung ist „aus“, passend zur Markierung am Carrera-Gehäuse.

> **Wichtig:** Der BTS7960 selbst hat keinen Verpolschutz. Laut Datenblatt verträgt er an der Versorgung höchstens −0,3 V. Liegen die Zellen verkehrt, schließen seine Body-Dioden den Akku kurz, auch ohne Steuersignal. Infineon zeigt im Datenblatt deshalb selbst einen P-MOSFET vor dem Treiber.

## Puffer gegen Kontaktabrisse

Bei harten Stößen und beim Aufkommen nach Sprüngen heben die Federkontakte im Akkuhalter kurz ab. Auf V1 hat das Auto dabei neu gestartet. Jetzt sitzt hinter dem Hauptschalter eine **Schottky-Diode SS34**, und dahinter ein **2200-µF-Elko** (Panasonic EEEFK1A222AQ, SMD 12,5 × 13,5 mm). Der Elko hält die Elektronik einige Millisekunden am Leben. Die Diode sorgt dafür, dass der Motor ihn nicht sofort leersaugt. Der Motor setzt bei einem Abriss weiter kurz aus, das ist in Ordnung.

Zwei Dinge musst du beim Nachbau wissen:

- **Der Elko ist optional.** Er wird nur gebraucht, wenn dein Auto trotz gut gesicherter Zellen bei Stößen neu startet. Sichere die Zellen zuerst mechanisch, zum Beispiel mit einem Klett- oder Gummiband. Nachrüsten kannst du ihn jederzeit, ohne die Firmware zu ändern.
- **Die Diode solltest du bestücken.** Sie kostet etwa 0,3 V, die Akku-Messung auf dem [[Kart-Board]] misst also 0,3 V zu wenig. Die Firmware gleicht das aus (`BAT_DIODE_DROP_V` in `car-firmware/src/main.cpp`). **Ersetzt du die Diode durch eine Drahtbrücke, setz den Wert auf 0.** Sonst zeigt das Auto zu viel Spannung an, und der Tiefentladeschutz greift zu spät.

## Status-LED und Figur

Die Status-LED (WS2812B) sitzt hier und nicht auf dem [[Kart-Board]], weil sie hier im eingebauten Zustand zu sehen ist. Ihre Daten kommen über das Flachbandkabel vom Kart-Board. Hinter ihr geht die Kette über einen 3-poligen Anschluss weiter zu den zehn LEDs in Kopf und Körper der Figur. Die Figur zieht bis zu 0,6 A. Deshalb hat das Flachbandkabel zwei GND-Adern.

## Anschlüsse

| Anschluss | Wohin |
|---|---|
| J5 | Akku (Litze 20 AWG direkt eingelötet) |
| J2 | B+ / B− zum BTS7960: zwei Stifte, direkt in die Anschlüsse des Moduls gesteckt (Raster 5,0 mm) |
| J3 | Batteriespannung zum Kart-Board (gepuffert) |
| J1 | Flachbandkabel vom Kart-Board: 5 V, GND, PWM vorwärts/rückwärts, LED-Daten |
| J6 | 2×4-Buchsenleiste, nimmt die Stiftleiste des BTS7960 auf: PWM, Enable, 5 V |
| J4 | Figur (10× WS2812B) |

Die Platine hat **sechs Befestigungslöcher**: zwei innen für das alte Carrera-Chassis, vier außen für das neue.

## Teileliste

Alle Bauteile auf dieser Platine, direkt aus dem Schaltplan. Dieselbe Liste gibt es als [CSV-Datei](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/switch.csv). Module, Kabel und alles, was außerhalb der Platine sitzt, stehen mit Bezugsquellen unter [[Nachbauen]].

Widerstände und Kondensatoren sind Standardware. Die Bauform 0805 bzw. 1206 und der Wert reichen zum Bestellen. Größere Keramikkondensatoren (10 µF, 22 µF) möglichst als X7R mit mindestens 16 V.

| Referenz | Funktion | Wert | Bauform | Anzahl | Bestellnummer / Hinweis |
|---|---|---|---|---|---|
| Q1, Q2 | Verpolschutz und Hauptschalter (gegeneinander) | AO4407A | SOIC-8 | 2 | AO4407A (Alpha & Omega) |
| R1 | Gate-Widerstand Q1/Q2 | 100k | 0805 | 1 |  |
| SW1 | Hauptschalter | 2P3T | Schiebeschalter 2P3T, 8 Pins | 1 |  |
| D2 | Trenndiode zum Puffer | SS34 | SMA | 1 |  |
| C3 | Puffer gegen Kontaktabrisse (optional) | 2200 µF / 10 V | Elko SMD Ø12,5 × 13,5 mm | 1 | EEEFK1A222AQ (Panasonic) |
| D1 | Status-LED | WS2812B | PLCC-4, 5 × 5 mm | 1 |  |
| C1 | Stütze 5 V an der LED | 100 nF | 0805 | 1 |  |
| C2 | Stütze 5 V | 22 µF | 1206 | 1 |  |
| J5 | Akku 2S | – | Lötbohrungen für 0,75 mm² | 1 | 20-AWG-Litze |
| J2 | B+ / B− zum BTS7960 (direkt gesteckt) | – | 2 Drahtstifte, RM 5,0 | 1 | Kupferdraht |
| J6 | Signale zum BTS7960 (direkt gesteckt) | – | Buchsenleiste 2×04, RM 2,54 | 1 | Die Stiftleiste bringt das BTS-Modul ab Werk mit. |
| J1 | Flachbandkabel vom Kart-Board | – | Wannenstecker 2×4, RM 2,54 | 1 |  |
| J3 | Batteriespannung zum Kart-Board | – | Lötbohrungen für 0,75 mm² | 1 | 20-AWG-Litze |
| J4 | Figur (10× WS2812B) | – | Stiftleiste 1×03, RM 2,54 | 1 |  |
| +Batt1, +5V1, GND1 | Messpunkte (kein Bauteil) | – | Lötpad Ø2 mm | 3 |  |

## Dateien

- Schaltplan: [SVG](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/switch/schematic.svg) · [PDF](https://github.com/Wyphorn/MarioKartRC/raw/main/docs/images/switch/schematic.pdf)
- KiCad-Projekt: [`kicad/projects/switch`](https://github.com/Wyphorn/MarioKartRC/tree/main/kicad/projects/switch)
- Gerber: [`switch_v1_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/switch/gerber/switch_v1_pcbway.zip)

| Oberseite | Unterseite |
|---|---|
| ![Oberseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/switch/layer_top.png) | ![Unterseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/switch/layer_bottom.png) |
