Die Firmware des Autos liegt im Repo unter [`car-firmware/`](https://github.com/Wyphorn/MarioKartRC/tree/main/car-firmware). Sie setzt die Steuerpakete der [[Fernbedienung]] in Gas und Lenkung um, spielt Sounds, steuert Licht und Figur, erkennt Zusammenstöße und passt auf den Akku auf. Die Hardware dazu steht unter [[Kart-Board]].

## Grundlagen

Werkzeug und Aufbau sind wie bei der [[Firmware Fernbedienung|Firmware-Fernbedienung]]: PlatformIO mit pioarduino, Arduino-Framework, gemeinsame Header in `shared/`. Dazu kommen die Bibliotheken **Adafruit NeoPixel** (LED-Kette) und **DFRobotDFPlayerMini** (Sound).

## Fahren

- **Gas:** Der Wert der Fernbedienung (−100 bis +100) wird mit der eingestellten Höchstgeschwindigkeit skaliert (Max. Speed 1–10) und als PWM mit 10 kHz an den BTS7960 gegeben, vorwärts oder rückwärts.
- **Lenkung:** Die Mitte inklusive Trimmung ist der Ausgangspunkt. Links und rechts werden getrennt bis zu den kalibrierten Anschlägen abgebildet. Ohne Kalibrierung gelten 1050 / 1500 / 1950 µs. Unabhängig davon begrenzt die Firmware immer hart auf 900–2100 µs, damit der Servo nie gegen den Anschlag drückt.
- **Rückfahrlicht:** geht automatisch an, wenn du rückwärts fährst.
- **Funkabriss:** Kommt 200 ms lang kein Steuerpaket, stehen Motor und Lenkung neutral.

## Die Tasten im Direct Mode

Das Auto bekommt jeden Tastendruck der Fernbedienung als einzelnes Ereignis:

| Taste | Was das Auto tut |
|---|---|
| **Blau** | ein zufälliger fröhlicher Sound der Figur |
| **Rot** | Licht an/aus |
| **Grün** | **Stern:** Das Stern-Lied läuft, die Figur leuchtet im Regenbogen, und das Licht pulsiert im Takt der Musik. |
| **Gelb** | noch frei |

Während der Stern läuft, sind Blau und Grün gesperrt, sonst würde ein neuer Sound das Lied abbrechen.

**Licht im Stern-Modus:** Das Hauptlicht pulsiert zur Lautstärke des Stern-Lieds. Dafür berechnet das Skript `car-firmware/tools/make_star_envelope.py` vorab aus der WAV-Datei die Lautstärkekurve (ein Wert alle 20 ms) und schreibt sie nach `src/star_envelope.h`. **Tauschst du das Lied, lass das Skript neu laufen.** An der Kurvenform feile ich noch.

## Sound und SD-Karte

Der DFPlayer spielt Dateien von der microSD-Karte. Jede Figur hat einen eigenen Ordner:

```
/01/  Mario      /05/  Donkey Kong
/02/  Luigi      /06/  Peach
/03/  Yoshi      /07/  Toad
/04/  Bowser     /08/  Rosalina
/09/  Spiel-Sounds (Stern, Banane, …)
```

In jedem Figurenordner liegen beliebig viele Dateien, nummeriert ab `001.mp3`. Welche davon fröhlich und welche traurig klingen, steht in den Tabellen `kJoy_…` und `kSad_…` ganz oben in `car-firmware/src/main.cpp`:
- **Fröhlich** spielt bei Blau. Die erste fröhliche Datei ist zugleich der Erkennungssound, wenn du die Figur umstellst.
- **Traurig** spielt, wenn der Akku leer ist.

Welche Dateien du brauchst und woher sie kommen, steht unter [[Nachbauen]].

**Figur wechseln:** Stellst du den DIP-Schalter um, während das Auto noch nicht verbunden ist, spielt es nach einer Sekunde zur Kontrolle den Erkennungssound der neuen Figur. Die Sekunde Wartezeit sorgt dafür, dass beim Umlegen mehrerer Schalter nicht jede Zwischenstellung zu hören ist.

**Nachbau-Module:** Viele günstige DFPlayer sind Nachbauten und melden das Ende eines Titels mit einem anderen Code als das Original. Die Firmware wertet beide aus.

## LEDs

| LED | Funktion |
|---|---|
| 0 | Status-LED |
| 1–10 | Figur: aus im Normalbetrieb, Regenbogen beim Stern, Spielerfarbe beim Zuordnen im Game Mode |

| Status-LED | Bedeutung |
|---|---|
| Orange blinkend | sucht die Fernbedienung bzw. Verbindung unterbrochen |
| Grün | verbunden |
| Gelb | Akku unter 6,6 V (3,3 V pro Zelle) |
| Rot blinkend | Akku unter 6,4 V, Abschaltung steht bevor |
| Lila blinkend / dauerhaft | Update-Modus: verbindet sich mit dem WLAN / wartet auf Firmware |

## Zusammenstöße

Der LSM6DS3 erkennt Stöße selbst, siehe [[Kart-Board]]. Die Firmware fragt ihn zehnmal pro Sekunde ab. Bei einem Stoß über 3 g brummt die Fernbedienung 2 s lang, danach folgen 3 s Pause, damit ein Unfall nicht mehrfach zählt. Welche Achse oben ist, ermittelt das Auto beim Einschalten aus der Erdanziehung. So zählen nur waagerechte Stöße.

## Akku

- Die Spannung wird regelmäßig gemessen. 0,3 V kommen für die Diode auf dem [[Schalter-Platinchen]] dazu (`BAT_DIODE_DROP_V`). **Ohne die Diode muss der Wert auf 0.**
- **Tiefentladeschutz:** Liegt die Spannung 30 s lang unter 6,4 V, stoppt das Auto, spielt einen traurigen Sound, schaltet Sound, Sensor, LEDs und Licht ab und legt sich schlafen. Nur Aus- und Einschalten holt es zurück.
- **Jede Messung zählt, auch unter Last:** Erholt sich die Spannung beim Gaswegnehmen, beginnt die Zählung neu. Im Rennen schaltet das Auto also erst ab, wenn der Akku auch ohne Last zu leer ist.

## Firmware-Update über WLAN

Das Auto steckt im Chassis und hat keine Tasten. Deshalb startet die Fernbedienung den Update-Modus: **Menü → Firmware-Update → Auto**, dann mit Grün bestätigen.

1. Das Auto antwortet mit seinem Namen, zum Beispiel `kart-mario-b924`: Figur plus die letzten Stellen der Funkadresse. So bleiben auch zwei Marios unterscheidbar.
2. Es meldet sich im WLAN **„Mario Kart“** an. Die Status-LED blinkt lila und leuchtet dauerhaft lila, sobald es bereit ist. Motor, Servo und Licht sind dabei aus.
3. Am PC:
   ```bash
   cd car-firmware
   pio run -e car_v2_ota -t upload --upload-port kart-mario-b924.local
   ```
4. Das Auto startet neu und meldet sich bei seiner Fernbedienung zurück.

**Sicherheitsregeln:**
- Nur der gekoppelte Partner kann den Update-Modus auslösen.
- Er endet nach spätestens 1,5 Minuten.
- Bei knappem Akku (unter 6,6 V) lehnt das Auto ab.
- Umgeschaltet wird erst, wenn die neue Firmware vollständig und geprüft angekommen ist. Ein abgebrochenes Update lässt die alte Firmware aktiv.

**Einrichtung:**
- **WLAN-Zugangsdaten:** Kopiere `shared/mk_secrets.example.h` nach `shared/mk_secrets.h` und trag dort SSID und Passwort ein. Die Datei ist bewusst nicht im Repo. Ohne sie baut die Firmware trotzdem, lehnt Updates dann aber ab.
- **Firewall am PC:** Das Auto holt die Firmware per TCP auf **Port 3233** ab. Gib den Port einmal frei, zum Beispiel mit ufw: `sudo ufw allow proto tcp from <dein-heimnetz>/24 to any port 3233`, also zum Beispiel `192.168.1.0/24`
- **Erstes Flashen:** Die OTA-fähige Firmware muss einmal per USB aufs Auto.

Später soll der Raspberry Pi der Basisstation das WLAN „Mario Kart“ selbst aufspannen.

## Bauen und flashen

| Variante | Für |
|---|---|
| `car` | Kart-Board V1, per USB |
| `car_v2` | Kart-Board V2, per USB |
| `car_ota` / `car_v2_ota` | dasselbe per WLAN |
| `car_noi2c`, `car_nodrive` | Testbuilds aus der Fehlersuche (ohne Sensor bzw. ohne Motor und Servo) |

```bash
cd car-firmware
pio run -e car_v2 -t upload
pio device monitor
```

Wie bei der Fernbedienung ist der USB-Port meines Autos in `platformio.ini` fest eingetragen, den passt du für dein Board an.

## Noch offen

- **IR-Kennung:** Die Firmware schaltet die IR-LEDs auf Befehl der Basis ein. Die 38-kHz-Modulation, die der Empfänger in der Strecke braucht, fehlt aber noch, ebenso die Auswahl der LED selbst.
- **Spiel-Sounds** für Panzer, Pilz und Ziel sind vorgesehen, aber noch nicht belegt.
- **Zweite Stoßschwelle:** eine empfindliche für den [[Hunter-Modus|Spielmodi]] und eine hohe, damit die Fernbedienung nur bei richtig harten Crashes brummt.
