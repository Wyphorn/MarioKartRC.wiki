# Mario Kart RC

https://github.com/user-attachments/assets/8145093d-6b52-427e-b976-827aad035321

*Aktueller Stand (Oktober 2026): ein Kart mit dem [Kart-Board](Kart-Board) V1 nachts auf der Straße.*

**Mario Kart auf der Straße:** Bis zu acht ferngesteuerte Autos fahren mit rund 30 km/h draußen gegeneinander, so wie im Spiel. Items, Zusammenstöße und Runden erkennt das System selbst. Jedes Auto hat eine Figur mit Licht und Sound, und auf der Fernbedienung brummt es, wenn du getroffen wirst.

> **Fan-Projekt.** Das hier ist ein privates, nicht-kommerzielles Bastelprojekt. Es hat nichts mit Nintendo zu tun und will auch nicht so wirken. „Mario Kart“ und alle Figuren sind Marken von Nintendo.

## Worum es geht

- **[[Autos|Kart-Board]]:** umgebaute Carrera-RC-Autos (Baujahr 2013) mit neuer Elektronik: ESP32-C6, Motortreiber, Lenkservo, Beschleunigungssensor für Zusammenstöße, Soundmodul, LEDs in der Figur.
- **[[Fernbedienung]]:** komplett selbst gebaut. Zwei Analogsticks, Display, Rumble, eine 18650-Zelle.
- **Funk:** ESP-NOW. Das ist schnell, kommt ohne WLAN-Router aus und hat genug Reichweite für eine Strecke auf der Straße.
- **Strecke** *(in Planung)*: Tore und Bodenplatten mit Infrarot-Empfängern erkennen, welches Auto vorbeifährt. Ein Raspberry Pi verteilt Items und zählt die Runden.

Es gibt zwei Spielarten. Im **Direct Mode** steuert die Fernbedienung ihr Auto direkt, ohne weitere Technik. Im **Game Mode** läuft alles über die Basisstation, die die Spielregeln durchsetzt.

## Stand (Oktober 2026)

| Teil | Stand |
|---|---|
| Firmware Auto | läuft: Fahren, Lenken, Licht, Sound, Zusammenstöße, Akkuschutz, Update über WLAN |
| Firmware Fernbedienung | läuft: Steuerung, Menü, Kalibrierung, Rumble, Akkuschutz |
| Platinen V1 (Auto, Fernbedienung) | gebaut und im Einsatz, mit Nacharbeiten |
| Platinen V2 + [[Schalter-Platinchen]] + [[Tasterplatine]] | bestellt |
| Strecke, IR-Erkennung, Basisstation | Planung |

## Wie das entsteht

Ich baue das Projekt zusammen mit einer KI, **Claude von Anthropic**. Claude hat Firmware geschrieben, Schaltungen nachgerechnet, Datenblätter gegengelesen und diese Doku mitverfasst. Gebaut, gelötet, gemessen und entschieden habe ich.

Von KiCad hatte ich zu Beginn **keine Ahnung**. Der allererste Schaltplan wurde noch per Python-Skript erzeugt (liegt im Repo unter `kicad/archive/`). Inzwischen gibt es vier eigene Platinen. Fehler gehören dazu. Unter [[Pannen und Lehren|Pannen-und-Lehren]] liest du, was schiefging und was ich daraus gelernt habe.

## Nachbauen

Du sollst das nachbauen können. Deshalb nehme ich, wo immer möglich, Bauteile mit fester Bestellnummer und Datenblatt, und alles lässt sich von Hand löten. Ganz ohne geht es nicht: Fertige Module wie das ESP32-Board, das Display oder der Motortreiber, dazu Kleinteile wie Schiebeschalter und Akkukontakte, gibt es nur als Handelsware ohne Herstellernummer. Schaltpläne, Platinen, Gerber-Dateien und Firmware findest du im [Repository](https://github.com/Wyphorn/MarioKartRC).

**Lizenz:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de). Du darfst alles nachbauen, verändern und weitergeben, gerne sogar. Nur Geld verdienen darfst du damit nicht.
