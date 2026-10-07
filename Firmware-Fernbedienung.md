Die Firmware der [[Fernbedienung]] liegt im Repo unter [`fb-firmware/`](https://github.com/Wyphorn/MarioKartRC/tree/main/fb-firmware). Sie liest Sticks und Tasten, schickt 50-mal pro Sekunde ein Steuerpaket ans Auto, zeigt alles auf dem Display an und bringt ein Menü für Kalibrierung und Einstellungen mit.

## Grundlagen

- **Werkzeug:** [PlatformIO](https://platformio.org/) mit dem Arduino-Framework. Für den ESP32-C6 braucht es die Plattform von [pioarduino](https://github.com/pioarduino/platform-espressif32), weil die offizielle PlatformIO-Plattform noch einen Arduino-Core ohne C6-Unterstützung mitbringt.
- **Bibliotheken:** Adafruit ST7789 und GFX (Display), Adafruit ADS1X15 (Sticks), Adafruit NeoPixel (Status-LED)
- **Gemeinsamer Code** mit dem Auto liegt in [`shared/`](https://github.com/Wyphorn/MarioKartRC/tree/main/shared):
  - `mk_protocol.h`: alle Funkpakete
  - `mk_clock_guard.h`: Workaround für den Uhrenfehler des C6, siehe [[Pannen und Lehren|Pannen-und-Lehren]]
  - `mk_watchdog.h`: Watchdog gegen Hänger

## Was in einer Runde passiert

Die Hauptschleife läuft fest mit 50 Hz, also alle 20 ms:

1. **Sticks lesen:** Der ADS1115 misst mit 860 Messungen pro Sekunde, das reicht locker für vier Achsen in 20 ms.
2. **Prüfen:**
   - Antwortet der Wandler?
   - Liegt jeder Wert in der Nähe der Kalibrierung?
   - Liest der Gegencheck auf einem ungenutzten Kanal etwas Plausibles?

   Fällt eine Prüfung durch, gelten die Sticks als neutral, und der Bus wird neu gestartet.
3. **Tasten auswerten:** Jede Taste wird dreimal im Abstand von 20 ms gelesen, das entprellt.
4. **Zustandsmaschine:** Je nach Zustand (Fahren, Menü, Kalibrierung, Update) werden Sticks und Tasten unterschiedlich verwendet.
5. **Senden:** Gas, Lenkung, Tasten und Höchstgeschwindigkeit gehen als ein Paket an Auto oder Basis.
6. **Anzeigen:** Display und Status-LED werden nur aktualisiert, wenn sich wirklich etwas geändert hat.

Die Stickwerte werden auf −100 bis +100 umgerechnet, getrennt für jede Richtung. So erreicht jeder Stick seinen vollen Ausschlag, auch wenn die Mitte nicht genau in der Mitte liegt. Um die Mitte herum liegt eine **Totzone von ±6**, damit das Auto in Ruhe wirklich steht.

## Bedienung

**Sticks:** Normalerweise gibt der linke Stick mit vor/zurück Gas, der rechte lenkt mit links/rechts. Im Menü lässt sich das tauschen.

**Tasten:** Ein einzelner Tastendruck geht beim **Loslassen** ans Auto. Was er dort auslöst, entscheidet das Auto. Siehe [[Tasterplatine]] und [[Firmware Kart|Firmware-Kart]]. Tastendrücke, die im Menü beginnen, kommen nie beim Auto an. Sonst würde zum Beispiel das Verlassen des Menüs mit Rot nebenbei das Licht umschalten.

| Kombination | Wirkung |
|---|---|
| Grün + Blau 3 s halten | Menü öffnen |
| Rot 10 s halten | alle Einstellungen zurücksetzen (Countdown ab 5 s) |
| beliebige Taste kurz nach dem Einschalten | Suche nach dem gespeicherten Auto abbrechen und neu koppeln |

## Das Menü

Neun Einträge, von denen sechs gleichzeitig sichtbar sind, gescrollt wird mit dem Stick. **Grün** bestätigt, **Rot** geht zurück. Jede Änderung wird sofort gespeichert. „Speichern & beenden“ ist nur der sichtbare Ausgang.

| Eintrag | Was es tut | Gespeichert in |
|---|---|---|
| **Kalibrierung** | Untermenü, siehe unten | |
| **Max. Speed** | Höchstgeschwindigkeit 1–10 | nur bis zum Ausschalten |
| **Sprache** | Deutsch / Englisch | Fernbedienung |
| **Rumble** | an/aus. Beim Aktivieren vibriert sie 5 s zur Probe. | nur bis zum Ausschalten |
| **Joysticks tauschen** | Gas und Lenkung auf den anderen Stick | nur bis zum Ausschalten |
| **Firmware-Update** | Auto per WLAN aktualisieren, siehe unten | |
| **Debug** | Live-Werte: Achsen, Tasten, Spannung, Kanal, Funkadresse | |
| **Reset** | Einstellungen löschen, Neustart | |
| **Speichern & beenden** | zurück zum Fahren | |

### Kalibrierung

| Unterpunkt | Wofür |
|---|---|
| **Offset (Nullpunkt)** | Sticks loslassen, die Fernbedienung merkt sich die Mitte. **Vor der ersten Fahrt machen**, sonst kriecht das Auto los. |
| **Min/Max (Sticks)** | in acht geführten Schritten jeden Stick in jede Richtung bis zum Anschlag |
| **Servo-Trim** | Geradeauslauf in ±10 Stufen zu je 15 µs. Die Räder bewegen sich live mit. Gespeichert wird im Auto. |
| **Lenkung kalibrieren** | Du fährst mit dem Lenk-Stick nacheinander den linken Anschlag, den rechten Anschlag und geradeaus an und bestätigst jeweils mit Grün. Der Stick gibt dabei die Geschwindigkeit vor, nicht die Position. Das Auto speichert die drei Werte und lenkt danach nie weiter als bis dorthin. |

### Firmware-Update des Autos

Das Auto hat keine Tasten und steckt im Chassis. Deshalb schickt die Fernbedienung es in den Update-Modus: **Firmware-Update → Auto** und mit Grün bestätigen. Das geht nur im Direct Mode mit verbundenem Auto. Das Auto meldet sich danach in einem WLAN an, und du spielst die neue Firmware vom PC aus auf. Die Fernbedienung zeigt dir den Namen des Autos und wartet, bis es zurück ist. Details unter [[Firmware Kart|Firmware-Kart]].

Ein Update der Fernbedienung selbst über WLAN ist geplant, aber noch nicht fertig. Bis dahin wird sie per USB geflasht.

## Status-LED

| Farbe | Bedeutung |
|---|---|
| Orange blinkend | sucht Auto bzw. Basis |
| Grün | verbunden, alles gut |
| Orange | Akku unter 33 % |
| Rot blinkend | Akku unter 16 % |
| Pink | Menü offen |
| Gelb pulsierend / dauerhaft | Kalibrierung startet / läuft |

## Display

Das ST7789 hat **keinen Bildspeicher**. Jeder Zeichenbefehl landet sofort auf dem Bildschirm, auch „alles löschen“. Deshalb zeichnet die Firmware nur neu, was sich geändert hat, und schreibt Text mit deckendem Hintergrund über den alten. So flackert nichts. Nach 60 s ohne Eingabe wird das Hintergrundlicht gedimmt.

Geplant ist eine Rennanzeige mit Figur, Platzierung, Runde und Item, siehe [[Spielmodi]].

## Akku

- **Anzeige:** 3,4 V = 0 %, 4,2 V = 100 %. Warum schon 3,4 V als leer gilt, steht auf der Seite [[Fernbedienung]].
- **Tiefentladeschutz:** Die Spannung wird alle 10 s gemessen. Liegt sie dreimal hintereinander unter 3,3 V, zeigt die Fernbedienung „Akku leer / Bitte ausschalten“, schaltet Display, LED und Rumble ab und geht in den Tiefschlaf. Nur Aus- und wieder Einschalten holt sie zurück.

## Sicherheit

Ein Auto, das von allein losfährt, ist das Schlimmste, was passieren kann. Deshalb gibt es mehrere Ebenen:

- **Keine Sticks, kein Gas:** Antwortet der ADS1115 nicht, sendet die Fernbedienung neutral.
- **Plausibilität:** Werte weit außerhalb der Kalibrierung oder drei exakt gleiche Kanäle gelten als Störung, dann wird neutral gesendet und der Bus neu gestartet.
- **Watchdog:** Hängt die Hauptschleife länger als 50 ms, greift ein Watchdog.
- **Auf der Gegenseite:** Bekommt das Auto 200 ms lang kein Paket, bleibt es stehen.

## Bauen und flashen

```bash
cd fb-firmware
pio run -e fb -t upload        # Fernbedienung V1
pio run -e fb_v2 -t upload     # Fernbedienung V2
pio device monitor
```

- In `platformio.ini` ist der USB-Port meiner Fernbedienung fest eingetragen. Für deine passt du `upload_port` und `monitor_port` an oder löschst die Zeilen.
- Die **Partitionstabelle** ist von Anfang an für Updates über WLAN ausgelegt (zwei App-Bereiche). Sie lässt sich nur per USB ändern. Wer einmal ohne sie flasht und das Gehäuse zuschraubt, kommt an Updates per WLAN nicht mehr heran.
- Die Varianten `fb_noi2c`, `fb_bare` und `fb_usbpower*` sind Testbuilds aus der Fehlersuche an V1.

> **Stand V2:** Die Variante `fb_v2` hat noch nicht die endgültige Pinbelegung. Maßgeblich ist der Schaltplan, siehe [[Fernbedienung]]. Die Firmware wird angepasst, bevor die V2-Platinen aufgebaut werden.
