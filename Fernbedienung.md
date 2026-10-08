![Fernbedienung V2](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/controller/3d_iso.jpg)

Die Fernbedienung ist komplett selbst gebaut: eine Hauptplatine mit ESP32-C6, zwei Analogsticks wie beim Gamepad, ein kleines Farbdisplay, vier Tasten auf einer eigenen [[Tasterplatine]], eine Status-LED und zwei Vibrationsmotoren. Den Strom liefert eine einzelne 18650-Zelle.

Diese Seite beschreibt **Version 2** (bestellt im Oktober 2026). Was an Version 1 schiefging, steht ganz unten.

## Die Bauteile

| Teil | Was | Warum |
|---|---|---|
| Mikrocontroller | ESP32-C6-SuperMini | derselbe Chip wie im Auto, klein, eingebaute Antenne |
| Analog-Digital-Wandler | ADS1115 als Breakout-Modul, I²C, Adresse 0x48 | Der eingebaute ADC des ESP32 rauscht zu stark für Sticks. |
| Sticks | 2× PS2-Analogstick | günstig, überall erhältlich |
| Display | 1,9" IPS, 170 × 320, ST7789, SPI | Farbe und ein langes Format. Die getesteten OLEDs hatten ungünstige Seitenverhältnisse. |
| Status-LED | WS2812B | eine LED, alle Farben |
| Rumble | 2× ERM-Vibrationsmotor 28 × 12 mm | brummt bei einem Zusammenstoß des Autos |
| Spannungsregler | MCP1826T-3302E/DC (LDO, fest 3,3 V) | siehe unten |
| Verpolschutz und Hauptschalter | 2× DMG2301L (P-MOSFET) | siehe unten |
| Schalter | Schiebeschalter 2P3T | aus, Game Mode, Direct Mode |
| Akku | 1× 18650, ungeschützt, extern geladen (bei mir SkyRC MC3000) | eine Zellsorte für Auto und Fernbedienung |

Die Bauteile auf der Platine haben, wo immer möglich, eine feste Bestellnummer und sind alle von Hand lötbar: 0805, SOT-23, SOT-223, SMA, keine QFN-Gehäuse. Module wie C6-Board, ADS1115-Breakout, Display und Sticks sowie Schiebeschalter und Akkuhalter gibt es nur als Handelsware. Das C6-Modul und der ADS1115 werden über Stiftleisten aufgesteckt.

## Stromversorgung

```
18650 ──► Q1 + Q3 (Verpolschutz + Hauptschalter) ──► +BATT ──┬──► LDO 3,3 V ──► C6, ADS1115, Display, LED, Sticks
                                                              ├──► Rumble-Motoren (direkt an der Zelle)
                                                              └──► Spannungsteiler ──► Akku-Messung
```

### Eine 3,3-V-Schiene für alles

Alles Digitale und auch die Sticks hängen an einer einzigen 3,3-V-Schiene. Die Sticks sind einfache Potentiometer. An 3,3 V liefern sie höchstens 3,3 V und überfahren damit die Eingänge des ADS1115 nicht. Ein Spannungsteiler ist dafür nicht nötig.

### Warum ein LDO und kein Schaltregler

Eine Li-Ion-Zelle liefert zwischen 4,2 V (voll) und etwa 3,0 V (leer). Im ersten Moment denkt man, dafür braucht es einen Buck-Boost-Regler, der aus jeder Zellspannung genau 3,3 V macht. Die Suche danach hat lange gedauert, denn alle passenden Chips gibt es nur in QFN-Gehäusen, die man nicht von Hand löten kann.

Der Denkfehler: Die Schiene muss gar nicht genau 3,3 V haben. Der C6 läuft von 3,0 bis 3,6 V. Ein einfacher **LDO** (Linearregler) mit wenig Spannungsabfall reicht also. Der MCP1826 verliert bei voller Last nur 0,25 V. Gegenüber einem Buck-Boost kostet das etwa eine Stunde Laufzeit von rund 19 Stunden. Dafür fallen Spule, Schaltreglerlayout und QFN weg.

> **Achtung, Bastelkisten-Falle:** AMS1117, LD1117 und Verwandte sehen ähnlich aus, haben aber über 1 V Spannungsabfall. An einer einzelnen Li-Ion-Zelle fallen sie praktisch sofort aus der Regelung.

### Abschalten bei 3,4 V, nicht bei 3,0 V

Fällt die Zelle unter etwa 3,35 V, kann der LDO die 3,3 V nicht mehr halten, und die Schiene sinkt mit. Der ADS1115 misst gegen seine eigene, feste Referenz. Die Sticks liefern aber einen Anteil der Schienenspannung. Sinkt die Schiene, wandert also auch die gemessene Mittelstellung, und das Auto würde bei halbleerem Akku langsam von allein rückwärts fahren.

Deshalb meldet die Fernbedienung den Akku **schon bei 3,4 V als leer**. Das kostet etwa 20 % Kapazität, also rund 16 statt 19 Stunden, und schont die Zelle zusätzlich. Unter 3,3 V schaltet die Fernbedienung nach 30 Sekunden ab und zeigt „Akku leer / Bitte ausschalten“.

### Verpolschutz und Hauptschalter mit zwei MOSFETs

Die Zelle kommt zum Laden aus dem Halter. Viele billige 18650-Halter nehmen sie auch verkehrt herum an. Ohne Schutz fließt dann der Kurzschlussstrom der Zelle durch die Schutzdioden in jedem Chip. Das Risiko besteht bei jedem Ladezyklus.

Ein P-MOSFET ist dafür der Klassiker, aber ein einzelner kann nur eines von beidem: verpolt sperren **oder** als Schalter abschalten. Seine eingebaute Body-Diode leitet in einer Richtung immer. Deshalb sitzen zwei gegeneinander, Source an Source:

```
Zelle + ── D │Q1│ S ──┬── S │Q3│ D ── +BATT
                      MID
        beide Gates verbunden, 100 kΩ von Gate nach MID
        Schiebeschalter zieht die Gates nach GND = an
```

- **Schalter an:** Beide Gates liegen auf GND, beide FETs leiten.
- **Schalter aus:** Der Widerstand zieht die Gates auf die Source-Spannung, beide sperren. Q3 blockiert mit seiner Body-Diode, die Fernbedienung ist wirklich von der Zelle getrennt.
- **Zelle verkehrt:** Q1 blockiert mit seiner Body-Diode.

Der Schalter führt dabei nur ein paar Mikroampere. Ein winziger Schiebeschalter reicht. Seine zweite Ebene legt den Modus-Pin auf 3,3 V oder GND, also Direct Mode oder Game Mode.

### Akkuspannung messen

Ein Teiler aus 2× 100 kΩ halbiert die Zellspannung für den ADC des C6 (GPIO0). Dazu kommt ein 100-nF-Kondensator, und der ist **nicht optional**: Der ADC lädt beim Messen einen internen Kondensator um, und über 50 kΩ kommt der Strom nicht schnell genug nach. Ohne den Kondensator sind die Messwerte zu niedrig und springen.

## Sticks und ADS1115

Der ADS1115 wandelt die vier Stickachsen mit 16 Bit. An jedem seiner Eingänge sitzen:

- **zwei 1-MΩ-Widerstände** nach 3,3 V und nach GND. Reißt die Verbindung zum Stick ab, liegt der Eingang so in der Mitte, und das bedeutet „Stick in Ruhe“. Ohne sie würde der offene Eingang irgendwohin wandern.
- **100 nF** nach GND gegen Störungen

Der Hintergrund: Mit V1 ist das Auto einmal mit Vollgas losgefahren, obwohl niemand die Sticks angefasst hat. Die Ursache ist nicht sicher geklärt, vermutlich hat eine Störung auf der Platine dem ADS1115 Unsinn entlockt. Seitdem prüft auch die Firmware jeden Messwert auf Plausibilität. Die Geschichte dazu steht unter [[Pannen und Lehren|Pannen-und-Lehren]].

## Rumble

```
+BATT ──┬── Motor 1 ──┬── Kollektor │Q2 MMBT2222A│ Emitter ── GND
        ├── Motor 2 ──┤
        └── SS14 ─────┘  (Kathode an +BATT)
GPIO17 ── 1 kΩ ── Basis, 10 kΩ Basis → GND
```

- **Ein Transistor für beide Motoren.** Zusammen ziehen sie etwa 200 mA, der MMBT2222A kann 600 mA.
- **Schottky-Diode** fängt die Spannungsspitze beim Abschalten ab. Schottky statt 1N4001, weil die Motoren per 20-kHz-PWM angesteuert werden können, und dafür ist eine normale Diode zu träge.
- **10 kΩ von der Basis nach GND** halten den Transistor beim Einschalten sicher aus, bevor die Firmware den Pin übernimmt.
- **Ein 220-µF-Elko** puffert den Anlaufstrom der Motoren.

Die Motoren hängen direkt an der Zelle, nicht an den 3,3 V. Eine volle Zelle brummt deshalb kräftiger als eine fast leere. **Das ist gewollt:** Bei knappem Akku zieht das Rumble automatisch weniger Strom.

## Display

Das ST7789-Display hängt am SPI-Bus. In beiden schnellen Leitungen (Takt und Daten) sitzt ein **33-Ω-Widerstand**. Er bremst die steilen Flanken und dämpft Störungen, die sonst auf die Nachbarleitungen überspringen. Den Reset-Pin des Displays braucht es nicht, er liegt fest auf 3,3 V, denn der ST7789 lässt sich per Befehl zurücksetzen.

## Pinbelegung (V2)

| GPIO | Funktion | Bemerkung |
|---|---|---|
| 0 | Akku-Messung | ADC, Teiler 100k/100k |
| 1 | Modus (Game/Direct) | vom Schiebeschalter auf 3,3 V oder GND |
| 2 | I²C SDA | ADS1115 |
| 3 | Display DC | |
| 4 | Display CS | |
| 5 | Display-Hintergrundlicht | PWM-gedimmt |
| 6 | Display SPI-Takt (SCL) | über 33 Ω |
| 7 | Display SPI-Daten (SDA) | über 33 Ω |
| 14, 15, 18, 19 | Tasten 1–4 | zur [[Tasterplatine]], je 10 kΩ nach 3,3 V |
| 16 | Status-LED | über 330 Ω |
| 17 | Rumble | PWM |
| 20 | I²C SCL | ADS1115 |
| 21, 22 | Stick-Taster rechts / links | verdrahtet, aber bewusst ohne Funktion |

**Freigehalten:** GPIO12/13 (USB zum Flashen und für den seriellen Monitor), GPIO8/9 (bestimmen beim Start den Bootmodus).

Welche Taste welche Farbe hat und welche Stickachse wohin zeigt, prüfe ich am fertigen Gerät. Das hängt auch an der Verkabelung zur Tasterplatine.

## Teileliste

Alle Bauteile auf dieser Platine, direkt aus dem Schaltplan. Dieselbe Liste gibt es als [CSV-Datei](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/controller.csv). Module, Kabel und alles, was außerhalb der Platine sitzt, stehen mit Bezugsquellen unter [[Nachbauen]].

Widerstände und Kondensatoren sind Standardware. Die Bauform 0805 bzw. 1206 und der Wert reichen zum Bestellen. Größere Keramikkondensatoren (10 µF, 22 µF) möglichst als X7R mit mindestens 16 V.

| Referenz | Funktion | Wert | Bauform | Anzahl | Bestellnummer / Hinweis |
|---|---|---|---|---|---|
| U2 | Mikrocontroller | ESP32-C6-SUPERMINI | Modul, 2 × Stiftleiste 1×10 | 1 | Modul, siehe [[Nachbauen]] |
| U3 | 3,3-V-LDO | MCP1826T-3302E/DC | SOT-223-5 | 1 | MCP1826T-3302E/DC (Microchip) |
| C1 | Eingang LDO | 4,7 µF | 0805 | 1 |  |
| C2 | Ausgang LDO | 1 µF | 0805 | 1 |  |
| C5, C6, C8, C10 | Stütze 3,3-V-Schiene | 100 nF | 0805 | 4 |  |
| C7, C9, C15 | Stütze 3,3-V-Schiene | 10 µF | 1206 | 3 | X7R |
| Q1, Q3 | Verpolschutz und Hauptschalter (gegeneinander) | DMG2301L | SOT-23 | 2 | DMG2301L-7 (Diodes) |
| R1 | Gate-Widerstand Q1/Q3 | 100k | 0805 | 1 |  |
| SW2 | Ein/Aus und Modus (Game/Direct) | 2P3T | Schiebeschalter 2P3T, 8 Pins | 1 |  |
| R4, R5 | Spannungsteiler Akku-Messung | 100k | 0805 | 2 |  |
| C4 | Filter Akku-Messung | 100 nF | 0805 | 1 |  |
| J8 | ADS1115-Breakout (Steckplatz) | – | Stiftleiste 1×10, RM 2,54 | 1 | Modul, siehe [[Nachbauen]] |
| R8, R9, R10, R11, R12, R13, R14, R15 | Mittenteiler an den vier ADS-Eingängen (je 2) | 1M | 0805 | 8 |  |
| C11, C12, C13, C14 | Filter an den vier ADS-Eingängen | 100 nF | 0805 | 4 |  |
| J2 | linker Stick | – | JST-XH 5-polig, liegend | 1 |  |
| J3 | rechter Stick | – | JST-XH 5-polig, liegend | 1 |  |
| J4 | Display | – | JST-XH 8-polig, liegend | 1 |  |
| R16, R17 | Serienwiderstände SPI-Takt und -Daten | 33 | 0805 | 2 |  |
| J1 | Tasterplatine | – | Stiftleiste 1×05, RM 2,54 | 1 |  |
| R18, R19, R20, R21 | Pull-ups der vier Tasten | 10k | 0805 | 4 |  |
| D1 | Status-LED | WS2812B | PLCC-4, 5 × 5 mm | 1 |  |
| R6 | Serienwiderstand LED-Daten | 330 | 0805 | 1 |  |
| J9 | Ausgang LED-Kette: reserviert für weitere WS2812B, z. B. indirekte Beleuchtung des Gehäuses | – | Stiftleiste 1×03, RM 2,54 | 1 |  |
| Q2 | Schalter Rumble-Motoren | MMBT2222A | SOT-23 | 1 |  |
| R3 | Basiswiderstand Q2 | 1k | 0805 | 1 |  |
| R7 | Basis-Pulldown Q2 | 10k | 0805 | 1 |  |
| D2 | Freilaufdiode Rumble | SS14 | SMA | 1 |  |
| C3 | Puffer für den Rumble-Anlaufstrom | 220 µF | Elko SMD Ø6,3 × 5,4 mm | 1 | Markentyp, ≥ 10 V |
| J6, J7 | Rumble-Motoren | – | Stiftleiste 1×02, RM 2,54 | 2 |  |
| J5 | Akku 18650 | – | Lötbohrungen für 0,75 mm² | 1 | 20-AWG-Litze |

## Dateien

- Schaltplan: [SVG](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/controller/schematic.svg) · [PDF](https://github.com/Wyphorn/MarioKartRC/raw/main/docs/images/controller/schematic.pdf)
- KiCad-Projekt: [`kicad/projects/controller`](https://github.com/Wyphorn/MarioKartRC/tree/main/kicad/projects/controller)
- Gerber für die Fertigung: [`controller_v2_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/controller/gerber/controller_v2_pcbway.zip)

| Oberseite | Unterseite |
|---|---|
| ![Oberseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/controller/layer_top.png) | ![Unterseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/controller/layer_bottom.png) |

## Was an V1 schiefging

![Fernbedienung V1](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/controller_v1/3d_iso.jpg)

V1 war meine erste eigene Platine überhaupt. Sie läuft und ist im Einsatz, aber nur mit Nacharbeiten. Alles, was V2 anders macht, kommt von hier:

| Problem an V1 | Folge | Lösung in V2 |
|---|---|---|
| Freilaufdiode im Footprint verkehrt herum | Beim Rumble hätte sie leitend den Transistor überlastet. Auf V1 entgegen dem Bestückungsdruck einlöten. | Diode gedreht |
| Kein Basis-Widerstand nach GND am Rumble-Transistor | Zustand beim Einschalten nur rechnerisch harmlos | 10 kΩ ergänzt |
| Eine Taste auf einem inneren Pad des C6 | fliegender Draht nötig | alles an den Hauptleisten |
| Signale alle auf der Oberseite, Display-SPI lang und im Bündel mit anderen Leitungen, Massefläche zerstückelt, kein Stützkondensator am C6 | I²C-Fehler, Display-Aussetzer, vermutlich auch der Vollgas-Durchgeher | kurze, getrennte Leitungen, 33-Ω-Widerstände, durchgehende Masse mit vielen Vias, Kondensatoren am C6 und am Display, 1 MΩ an den ADS-Eingängen |
| Hauptschalter schaltete nur den Regler ab | eine volle Zelle über Nacht fast leer, obwohl die Fernbedienung aus war | zweiter MOSFET trennt die Zelle wirklich |
| Lötanschluss für 1,5 mm² Litze | 20-AWG-Litze hat zu viel Spiel | Anschluss für 0,75 mm² |
| Kupfer unter der Antenne | kostet vermutlich Reichweite | Antenne an der Vorderkante, kupferfreie Zone |

Wie ich den Störungen auf die Spur gekommen bin und was ich daraus gelernt habe, steht unter [[Pannen und Lehren|Pannen-und-Lehren]].
