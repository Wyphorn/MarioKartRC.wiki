![Kart-Board V2](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/kart/3d_iso.jpg)

Das Kart-Board ist die Hauptplatine im Auto (56 × 50 mm). Es ersetzt die komplette Carrera-Elektronik: Funk, Motorsteuerung, Lenkung, Sound, Licht, Figur und Zusammenstoß-Erkennung. Den Motorstrom schaltet ein fertiges BTS7960-Modul. Verpolschutz und Hauptschalter sitzen auf dem [[Schalter-Platinchen]].

Diese Seite beschreibt **Version 2** (bestellt im Oktober 2026). Was an Version 1 schiefging, steht ganz unten.

## Das Auto

Basis sind **Carrera-RC-Autos von 2013**. Das System ist für acht Autos gleichzeitig ausgelegt. Von Carrera bleiben Karosserie, Fahrwerk, Antriebsmotor und Getriebe.

- **Antriebsmotor:** Bürstenmotor im 380er-Format, 7,4 V, rund 0,9 Ω. Blockiert er, zieht er etwa 8 A. Ersatz findest du unter „380 brushed motor 2mm shaft 7.4V“.
- **Lenkung:** Carrera hat zwei verschiedene Lenkungen verbaut, einen Motor, der einfach gegen einen Anschlag dreht, und eine mit Analogsignal. Beide ersetze ich durch einen echten Servo, den **Multiplex MS-12022 MG DIGI** (Metallgetriebe, digital). Für jeden Chassis-Typ gibt es einen eigenen gedruckten Halter aus PETG.
- **Akku:** 2× 18650 in Reihe (7,4 V nominal) im originalen Akkufach, mit einem kleinen gedruckten Adapter. Geladen wird außerhalb des Autos, bei mir mit einem SkyRC MC3000.

## Die Bauteile

| Teil | Was | Wofür |
|---|---|---|
| Mikrocontroller | ESP32-C6-SuperMini | Funk, Steuerung, alles |
| 5-V-Regler | AP63205WU (Schaltregler, fest 5 V, 2 A) | versorgt C6, Servo, Sound, LEDs |
| Motortreiber | BTS7960-Modul (extern, über Flachbandkabel) | 43 A Spitze. Ein DRV8833 mit 1,5 A wäre bei 8 A Blockierstrom sofort tot. |
| Lagesensor | LSM6DS3 als Breakout, I²C | erkennt Zusammenstöße |
| Sound | DFPlayer Mini mit microSD, Lautsprecher | Sounds je Figur |
| Figur und Status | 11× WS2812B in einer Kette | Status-LED plus 10 LEDs in Kopf und Körper der Figur |
| Licht | 3× MMBT2222A als Schalter | Front und Heck, Rückfahrlicht, IR-LEDs |
| Figurenwahl | 4-fach DIP-Schalter mit Widerständen | Welche Figur fährt in diesem Auto? |

## Stromversorgung

```
2× 18650 ──► Schalter-Platinchen ──┬──► BTS7960 (Motorstrom, direkt)
             (Verpolschutz,        │
              Hauptschalter)       └──► Kart-Board: AP63205 ──► 5 V ──► C6-Modul (macht selbst 3,3 V), Servo, DFPlayer, LEDs
```

- Der **AP63205** macht aus 5,0–8,4 V saubere 5 V mit bis zu 2 A. Beschaltung nach Datenblatt: 10 µF am Eingang, 4,7-µH-Spule (Bourns SRN6045-4R7Y), 22 µF am Ausgang. Sein Enable-Pin liegt fest an der Batterie: An und aus schaltet das [[Schalter-Platinchen]].
- **Puffer an jeder Last mit Stromspitzen:** 220 µF + 22 µF direkt am Servostecker, dazu 100 nF und 22 µF an der 5-V-Schiene. Auf V1 fehlten diese Kondensatoren (siehe unten).
- **Der Motorstrom läuft nie über das Kart-Board.** Er geht vom [[Schalter-Platinchen]] direkt zum BTS7960.
- **Akku messen:** Ein Teiler aus 100 kΩ und 47 kΩ macht aus maximal 8,4 V rund 2,7 V für den ADC. Dazu kommen 100 nF, aus demselben Grund wie bei der [[Fernbedienung]]: Ohne den Kondensator misst der ADC zu wenig.
- **Tiefentladeschutz:** Die Zellen sind ungeschützt. Unter 6,6 V leuchtet die Status-LED gelb. Bleibt die Spannung 30 s lang unter 6,4 V (3,2 V pro Zelle), hält das Auto an, spielt einen traurigen Sound und legt sich schlafen.

## Motor

Der BTS7960 bekommt zwei PWM-Signale: eins für vorwärts und eins für rückwärts. Beide haben **10 kΩ nach GND** auf dem Kart-Board. Hintergrund: Beim Einschalten sind die Pins des C6 kurz offen, bevor die Firmware sie übernimmt. Ohne die Widerstände hat der Motor dabei ab und zu kurz gezuckt.

Die Enable-Eingänge des Moduls liegen fest auf 5 V. Die Logik des Moduls arbeitet mit 5 V, und 3,3 V lag nur knapp über seiner Schaltschwelle.

## Lenkung

Der Servo hängt an einem 3-poligen JST-XH-Stecker und bekommt ein normales Servosignal (50 Hz, 1000–2000 µs). Wichtig: **Der Servo darf nie gegen den mechanischen Anschlag der Lenkung drücken.** Deshalb fährst du über die [[Fernbedienung]] einmal links, rechts und geradeaus an, und das Auto speichert sich diese drei Werte. Unabhängig davon begrenzt die Firmware hart auf 900–2100 µs.

## Zusammenstöße erkennen

Der LSM6DS3 ist ein Beschleunigungssensor. Er erkennt Stöße selbst, der C6 muss nicht ständig mitlesen:

- Er misst mit 416 Hz. Ein Hochpass entfernt Erdanziehung, Anfahren und Kurven, ein Tiefpass das Rütteln von Motor und Getriebe.
- Überschreitet eine Achse **3 g**, merkt er sich das, bis der C6 nachfragt.
- **Nur waagerechte Stöße zählen.** Welche Achse nach oben zeigt, erkennt das Auto beim Einschalten an der Erdanziehung. So lösen Bodenwellen nichts aus.

Bei einem Zusammenstoß brummt die Fernbedienung.

## Sound

Der **DFPlayer Mini** spielt MP3- und WAV-Dateien von einer microSD-Karte und treibt den Lautsprecher direkt. Er hängt per UART am C6, in der Empfangsleitung mit 1 kΩ in Reihe. Auf der Karte hat jede Figur einen eigenen Ordner. Welche Dateien wohin gehören, steht unter [[Nachbauen]].

## Licht und Figur

- **Front weiß und Heck rot** schaltet ein gemeinsamer Transistor. Das Licht ist dimmbar: Beim Stern pulsiert es im Takt der Musik.
- Das **Rückfahrlicht** geht automatisch an, wenn du rückwärts fährst.
- **IR-LEDs:** Drei LEDs auf der Unterseite senden später die Kennung des Autos an die Strecke. Treiber und Stecker sind auf dem Board, den LED-Typ suche ich noch aus.
- **WS2812B-Kette:** Die erste LED ist die Status-LED, dahinter folgen die zehn LEDs der Figur: drei als kleiner Ring im Kopf, sieben im Körper. Die Datenleitung geht mit 330 Ω in Reihe über das Flachbandkabel zum [[Schalter-Platinchen]], wo die Kette beginnt.

Alle drei Lichtausgänge schalten über einen MMBT2222A mit 1 kΩ an der Basis und 10 kΩ nach GND. So sind sie beim Einschalten sicher aus.

## Figurenwahl per DIP-Schalter

Welche Figur in einem Auto sitzt, stellst du mit einem 4-fach DIP-Schalter ein. Dafür braucht es nur einen einzigen ADC-Pin: Ein 10-kΩ-Widerstand geht nach 3,3 V, und jeder Schalter legt einen weiteren Widerstand nach GND dazu (4,7 k, 10 k, 20 k, 51 k). Jede Kombination ergibt eine andere Spannung:

| Figur | DIP (4,7k 10k 20k 51k) | Spannung |
|---|---|---|
| Mario | 1110 | 0,71 V |
| Luigi | 1000 | 1,06 V |
| Yoshi | 0110 | 1,32 V |
| Bowser | 0100 | 1,65 V |
| Donkey Kong | 0011 | 1,95 V |
| Peach | 0010 | 2,20 V |
| Toad | 0001 | 2,76 V |
| Rosalina | 0000 | 3,30 V |

Die engste Stelle liegt 254 mV auseinander, das Rauschen des ADC bei etwa 50 mV. Die Werte sind so gewählt, dass gängige E12-Widerstände reichen. Beim ersten Entwurf war R8 noch 3,3 kΩ, damit lagen Mario und Luigi zu dicht beieinander.

## Pinbelegung (V2)

| GPIO | Funktion |
|---|---|
| 0 / 1 | I²C SCL / SDA (Lagesensor) |
| 2 | Figurenwahl (ADC) |
| 3 | Akku-Messung (ADC) |
| 4 / 5 | Motor rückwärts / vorwärts (PWM zum BTS7960) |
| 6 | Servo |
| 7 | LED-Kette (über 330 Ω) |
| 14 | Rückfahrlicht |
| 15 | Front- und Hecklicht |
| 18 / 19 | DFPlayer TX / RX |
| 20 | IR-LEDs |

**Analoge Messungen nur auf GPIO0–6:** Nur dort liegt der ADC1 des C6. **Freigehalten:** GPIO8/9 (Bootmodus) und GPIO12/13 (USB).

## Teileliste

Alle Bauteile auf dieser Platine, direkt aus dem Schaltplan. Dieselbe Liste gibt es als [CSV-Datei](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/bom/kart.csv). Module, Kabel und alles, was außerhalb der Platine sitzt, stehen mit Bezugsquellen unter [[Nachbauen]].

Widerstände und Kondensatoren sind Standardware. Die Bauform 0805 bzw. 1206 und der Wert reichen zum Bestellen. Größere Keramikkondensatoren (10 µF, 22 µF) möglichst als X7R mit mindestens 16 V.

| Referenz | Funktion | Wert | Bauform | Anzahl | Bestellnummer / Hinweis |
|---|---|---|---|---|---|
| U1 | Mikrocontroller | ESP32-C6-SUPERMINI | Modul, 2 × Stiftleiste 1×10 | 1 | Modul, siehe [[Nachbauen]] |
| U6 | 5-V-Schaltregler, 2 A | AP63205WU | TSOT-23-6 | 1 | AP63205WU-7 (Diodes) |
| L1 | Spule des 5-V-Reglers | 4,7 µH | SMD 6 × 6 mm | 1 | SRN6045-4R7Y (Bourns) |
| C1 | Eingang 5-V-Regler | 10 µF | 1206 | 1 |  |
| C2 | Ausgang 5-V-Regler | 22 µF | 1206 | 1 |  |
| C3 | Bootstrap des Reglers (BST–SW) | 100 nF | 0805 | 1 |  |
| C6 | Stütze 5-V-Schiene | 100 nF | 0805 | 1 |  |
| C10 | Stütze 5-V-Schiene | 22 µF | 1206 | 1 |  |
| C5 | Puffer am Servo | 220 µF | Elko SMD Ø6,3 × 5,4 mm | 1 | Markentyp, ≥ 10 V |
| C8 | Puffer am Servo | 22 µF | 1206 | 1 |  |
| R16 | Spannungsteiler Akku-Messung, oben | 100k | 0805 | 1 |  |
| R14 | Spannungsteiler Akku-Messung, unten | 47k | 0805 | 1 |  |
| C7 | Filter Akku-Messung | 100 nF | 0805 | 1 |  |
| SW1 | Figurenwahl | 4-fach | DIP-Schalter 4-fach, Piano | 1 |  |
| R9 | Figurenwahl: Widerstand nach 3,3 V | 10k | 0805 | 1 |  |
| R8, R10, R13, R15 | Figurenwahl: je einer pro DIP-Schalter | 4,7k / 10k / 20k / 51k | 0805 | 4 |  |
| C9 | Filter Figurenwahl | 100 nF | 0805 | 1 |  |
| R11, R12 | Pulldown an den Motor-PWM-Leitungen | 10k | 0805 | 2 |  |
| R17 | Serienwiderstand LED-Daten | 330 | 0805 | 1 |  |
| Q1 | Schalter IR-LEDs | MMBT2222A | SOT-23 | 1 |  |
| Q2 | Schalter Front- und Hecklicht | MMBT2222A | SOT-23 | 1 |  |
| Q3 | Schalter Rückfahrlicht | MMBT2222A | SOT-23 | 1 |  |
| R1, R2, R3 | Basiswiderstände Q1–Q3 | 1k | 0805 | 3 |  |
| R4, R5, R6 | Basis-Pulldowns Q1–Q3 | 10k | 0805 | 3 |  |
| U2 | Soundmodul DFPlayer Mini (Steckplatz) | DFPlayer Mini | Stiftleiste 1×08, RM 2,54 | 1 | Modul, siehe [[Nachbauen]] |
| R7 | Serienwiderstand UART zum DFPlayer | 1k | 0805 | 1 |  |
| U3 | Lagesensor LSM6DS3 (Steckplatz) | LSM6DS3 | Stiftleiste 1×07, RM 2,54 | 1 | Modul, siehe [[Nachbauen]] |
| J2 | Servo | – | JST-XH 3-polig, stehend | 1 |  |
| J3 | Flachbandkabel zum Schalter-Platinchen | – | Wannenstecker 2×4, RM 2,54 | 1 |  |
| J4 | Batteriespannung vom Schalter-Platinchen | – | Lötbohrungen für 0,75 mm² | 1 | 20-AWG-Litze |
| J5 | Lautsprecher | – | Stiftleiste 1×02, RM 2,54 | 1 |  |
| J7 | IR-LEDs | – | Stiftleiste 1×02, RM 2,54 | 1 |  |
| J8 | Front- und Hecklicht | – | Stiftleiste 1×02, RM 2,54 | 1 |  |
| J9 | Rückfahrlicht | – | Stiftleiste 1×02, RM 2,54 | 1 |  |
| +Batt1, +5V1, +3V3, GND1 | Messpunkte (kein Bauteil) | – | Lötpad Ø2 mm | 4 |  |

## Dateien

- Schaltplan: [SVG](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/kart/schematic.svg) · [PDF](https://github.com/Wyphorn/MarioKartRC/raw/main/docs/images/kart/schematic.pdf)
- KiCad-Projekt: [`kicad/projects/kart`](https://github.com/Wyphorn/MarioKartRC/tree/main/kicad/projects/kart)
- Gerber: [`kart_v2_pcbway.zip`](https://github.com/Wyphorn/MarioKartRC/raw/main/kicad/projects/kart/gerber/kart_v2_pcbway.zip)

| Oberseite | Unterseite |
|---|---|
| ![Oberseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/kart/layer_top.png) | ![Unterseite](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/kart/layer_bottom.png) |

## Was an V1 schiefging

![Kart-Board V1](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/kart_v1/3d_iso.jpg)

Das Kart-Board V1 war meine erste SMD-Platine, und es fährt. Ein paar Dinge haben mich aber Nerven gekostet:

| Problem an V1 | Folge | Lösung in V2 |
|---|---|---|
| Hauptschalter schaltete nur den Enable-Pin des 5-V-Reglers | Das Auto ging von selbst an, sogar direkt beim Einlegen der Akkus. Vermutlich ein Leckstrom über Lötrückstände neben dem Enable-Pin. | [[Schalter-Platinchen]] mit zwei MOSFETs trennt die Batterie wirklich. |
| Beim Messen ist mir die Messspitze abgerutscht | Leiterbahn am Enable-Pin durchgebrannt, mit Draht geflickt | (Mensch-Problem, aber siehe oben: Enable hängt jetzt fest an der Batterie) |
| Kein Verpolschutz vor dem BTS7960 | Verkehrt eingelegte Zellen hätten über den Motortreiber einen Kurzschluss gemacht. | Verpolschutz auf dem [[Schalter-Platinchen]] |
| Stützkondensatoren an Servo, DFPlayer, LEDs und C6 fehlten, ebenso der Kondensator am Akku-ADC | Risiko für Aussetzer und falsche Akkuwerte | alle ergänzt |
| Federkontakte im Akkuhalter reißen bei harten Stößen kurz ab | Das Auto startete nach Crashes und Sprüngen neu. | Puffer-Elko hinter einer Diode auf dem [[Schalter-Platinchen]] |
| Status-LED auf dem Kart-Board | schlecht sichtbar in der Einbaulage | sitzt jetzt auf dem [[Schalter-Platinchen]] |
| Lötanschluss für 1,5 mm² Litze | 20-AWG-Litze hat zu viel Spiel | Anschluss für 0,75 mm² |

Dazu kam ein falsch verpresstes Flachbandkabel zum Motortreiber, das die 5-V-Schiene so stark belastet hat, dass der Regler in die Strombegrenzung ging. Mehr dazu unter [[Pannen und Lehren|Pannen-und-Lehren]].
