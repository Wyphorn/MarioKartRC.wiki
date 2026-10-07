Auf dieser Seite siehst du, aus welchen Teilen das System besteht und wie sie miteinander reden. Die Details zu jedem Teil stehen auf den eigenen Seiten.

## Die Bausteine

| Baustein | Was es ist | Stand |
|---|---|---|
| **Auto** | Umgebautes Carrera-RC-Auto mit ESP32-C6, Motortreiber, Lenkservo, Lagesensor, Soundmodul und einer leuchtenden Figur | fährt |
| **Fernbedienung** | Selbstbau mit ESP32-C6, zwei Analogsticks, Display, vier Tasten, Rumble und einer 18650-Zelle | fährt |
| **Basisstation** | Raspberry Pi 5, der das Spiel leitet, mit mehreren ESP32-S3 als Funkbrücken | Planung |
| **Strecke** | Tore und Bodenplatten mit Infrarot-Empfängern, verbunden per CAN-Bus | Planung |

Auto und Fernbedienung haben denselben Chip, einen **ESP32-C6**. Angefangen hat die Fernbedienung mit einem D1 Mini (ESP8266). Mit nur einem Chiptyp gibt es eine Werkzeugkette, eine Funk-API und ein Update-Verfahren für alles.

**Faustregel:** Was ein Kabel hat, spricht CAN. Was sich bewegt, funkt per ESP-NOW.

## Funk: ESP-NOW

ESP-NOW ist ein Funkprotokoll von Espressif. Die Chips schicken sich kurze Pakete direkt zu, ohne WLAN-Router und ohne Verbindungsaufbau. Für ein RC-Auto hat das zwei Vorteile: Die Verzögerung ist klein, und es gibt nichts, was erst „verbinden“ muss.

- Die Fernbedienung schickt ihre Stickwerte mit **50 Hz**, also alle 20 ms.
- Das Auto antwortet mit einem Rückmeldepaket: Akkustand, Lenk-Trimmung und Rumble-Befehl bei einem Zusammenstoß.
- **Sicherheit:** Kommen 200 ms lang keine Steuerpakete an, bleibt das Auto stehen. Ein Funkabriss führt also nie zu einem Auto, das mit Vollgas weiterfährt.
- **Reichweite:** Mit der ersten Fernbedienung waren es auf der Straße mit Sichtkontakt zum Auto rund 50 m, bevor die Verbindung ab und zu abriss. Die zweite Version hat die Antenne vorne und eine kupferfreie Zone darum.

## Zwei Spielarten

Am Schiebeschalter der Fernbedienung wählst du: **Mitte = aus, links = Game Mode, rechts = Direct Mode.**

### Direct Mode: einfach fahren

Die Fernbedienung steuert ihr Auto direkt. Dafür brauchst du keine weitere Technik. So wird gerade gefahren und getestet.

```mermaid
flowchart LR
    FB[Fernbedienung] -- "Steuerung 50 Hz" --> Auto
    Auto -- "Rückmeldung: Akku, Trim, Rumble" --> FB
```

Über die Fernbedienung erreichst du alles am Auto: Fahren, Licht, Sound, Lenk-Trimmung, Lenkung kalibrieren und Firmware-Update über WLAN.

### Game Mode: das eigentliche Spiel *(Planung)*

Hier läuft alles über die Basisstation. Sie sitzt als Mittelsmann zwischen Fernbedienung und Auto und kann die Steuerbefehle unterwegs verändern: Lenkung vertauschen, Gas geben oder wegnehmen, die Höchstgeschwindigkeit begrenzen. Daraus werden die Items. Auto und Fernbedienung sehen dabei nur normale Steuerpakete, ihre Firmware muss davon nichts wissen.

#### Items

Im Spiel fahren alle Autos normalerweise mit **80 % der Höchstgeschwindigkeit**. So bleibt Luft nach oben für die Items, die schneller machen. Diese Items stehen auf meinem Plan:

| Item | Wirkung |
|---|---|
| **Pilz** | 3 s Vollgas |
| **Turbo-Pilz** | 10 s Vollgas |
| **Stern** | 15 s lang 100 % Geschwindigkeit. Wen du rammst, der bleibt stehen und kann nur langsam wieder anfahren. |
| **Roter Panzer** | Trifft den Spieler vor dir mit 90 % Wahrscheinlichkeit und bremst ihn kurz ab. |
| **Drei rote Panzer** | Wie der rote Panzer, nur dreimal. Wie viele du noch hast, zeigt dir ein Bild auf der Fernbedienung. |
| **Grüner Panzer** | Die Basis zählt mit, wie viele grüne Panzer im Spiel sind. Alle 10 s wird mit 2 % Wahrscheinlichkeit pro Panzer ein Spieler gebremst, dann ist der Panzer verbraucht. |
| **Banane** | Liegt hinter dir. Der nächste Spieler hinter dir bekommt mit 5 % Wahrscheinlichkeit eine vertauschte Lenkung. Hat er Glück, ist der nächste dran. Erwischt es keinen, ist die Banane weg. |
| **Blauer Panzer** | Trifft nach 10 s, wer dann vorne liegt. Wer gerade Erster ist, sieht die Warnung auf seiner Fernbedienung und kann versuchen, sich zurückfallen zu lassen. Wer nach 10 s Erster ist, bleibt stehen. |
| **Blitz** | Alle außer dir fahren 10 s lang mit 30 % Leistung. |
| **Blooper** | Die Lenkung schlägt nicht mehr voll ein, nur noch große Kurven sind möglich. |

Wie im Original bekommt nicht jeder jedes Item: **Was du aus einer Itembox ziehst, hängt von deiner Platzierung ab.**

Firmware von Auto und Fernbedienung bleibt dabei unverändert, weil beide nur normale Steuerpakete sehen.

```mermaid
flowchart LR
    FB[Fernbedienung] -- Steuerung --> S3[ESP32-S3<br/>Funkbrücke]
    S3 -- "Steuerung (verändert)" --> Auto
    Auto -- Rückmeldung --> S3
    S3 -- "Position, Runde, Item" --> FB
    S3 <-- USB --> Pi[Raspberry Pi 5<br/>Spiellogik]
    Strecke[Tore und Bodenplatten<br/>IR-Empfänger] -- CAN-Bus --> Pi
    Auto -. "IR-Kennung" .-> Strecke
```

Jedes Auto sendet von unten eine Infrarot-Kennung. Fährt es über ein Tor oder eine Bodenplatte, weiß der Pi, wer wo war: Rundenzeit, Zwischenzeit oder Itembox. Mehr dazu unter „Strecke und IR-System“ *(folgt)*.

**Geplant:** Vier ESP32-S3 hängen per USB am Pi. Drei funken auf den Kanälen 1, 6 und 11, die sich nicht überlappen, und teilen sich die bis zu acht Autos. Der vierte steht als Ersatz bereit: Fällt eine Brücke aus, übernimmt er ihren Kanal und ihre Adresse, und die Autos merken nichts davon.

Als zweite Spielart steht **„Hunter“** auf meinem Plan. Ein Auto ist Hunter, und wen es rammt, der wird neuer Hunter. Wer am Ende insgesamt am kürzesten Hunter war, gewinnt. Wen der Hunter getroffen hat, erkennen die Autos selbst: Beim Zusammenstoß sendet das gerammte Auto kurz ein Bluetooth-Signal. Der Hunter identifiziert das stärkste Signal und meldet es an die Basis. Die Basis entscheidet dann, ob der Hunter wechselt. Wer gerade Hunter ist, zeigt sein Auto mit Licht und Sound an.

## Wie Fernbedienung und Auto zueinander finden

Im Direct Mode gehört jede Fernbedienung fest zu einem Auto:

1. **Erstes Koppeln** auf Kanal 1: Das Auto ruft „hier bin ich“, die Fernbedienung antwortet und schickt beide auf einen zufälligen Betriebskanal (4, 6, 9 oder 11). Mehrere Paare stören sich so seltener.
2. Beide **merken sich** Kanal und Partner dauerhaft.
3. **Nach dem Einschalten** geht die Fernbedienung direkt auf den gemerkten Kanal und schickt einfach Steuerpakete. Antwortet das Auto, steht die Verbindung, ganz ohne neues Koppeln.
4. Erst wenn der Partner wirklich weg ist (30 s Funkstille, kurz nach dem Einschalten 5 s), geht es zurück auf Kanal 1.

Warum so? Auf Kanal 1 gewinnt die Fernbedienung, die zuerst antwortet. Würden alle nach jedem Aussetzer dorthin zurückfallen, könnten die Paare durcheinandergeraten.

## Was über die Funkstrecke geht

Alle Pakete sind in [`shared/mk_protocol.h`](https://github.com/Wyphorn/MarioKartRC/blob/main/shared/mk_protocol.h) definiert. Auto, Fernbedienung und Basis nutzen dieselbe Datei. Jedes Paket beginnt mit einem Byte, das seinen Typ angibt.

| Gruppe | Pakete | Wofür |
|---|---|---|
| Fahren | `CONTROL`, `FEEDBACK` | Gas, Lenkung, Tasten, Höchstgeschwindigkeit und zurück Akku, Trim, Rumble, Position, Runde, Item |
| Einstellen | `CONFIG`, `SERVO_CAL` | Lenk-Trimmung (live oder speichern), Lenkanschläge kalibrieren |
| Verbindung | `BEACON`, `ASSIGN`, `CHANNEL_SWITCH`, `MAPPING` | Koppeln, Kanal wechseln, Spieler zuordnen |
| Spiel | `IR_CONFIG`, `HUNTER_*` | IR-Kennung einschalten, Hunter-Modus |
| Wartung | `OTA_REQUEST`, `OTA_STATUS` | Auto in den Update-Modus schicken |

## Bilder

So sehen die Platinen im aktuellen Stand aus (V2, bestellt im Oktober 2026):

| Auto | Fernbedienung |
|---|---|
| ![Kart-Board V2](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/kart/3d_iso.jpg) | ![Fernbedienung V2](https://raw.githubusercontent.com/Wyphorn/MarioKartRC/main/docs/images/controller/3d_iso.jpg) |
