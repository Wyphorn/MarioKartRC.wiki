Ich bin ohne Vorkenntnisse in KiCad und SMD-Löten in dieses Projekt gestartet. Entsprechend ist einiges schiefgegangen. Hier steht, was passiert ist, warum, und was ich daraus mitnehme. Vielleicht ersparst du dir damit den einen oder anderen Abend.

## Platinen und Löten

### Die geflickte Platine

**Was passiert ist:** Nach einem Umbau am Kart-Board V1 startete das Auto nicht mehr. Der 5-V-Regler hing in der Strombegrenzung. Beim Nachmessen rutschte mir die Messspitze zwischen zwei Pins des Reglers ab, genau zwischen Ausgang und Enable. Ein Funke, und die Leiterbahn zum Enable-Pin war durchgebrannt. Ich habe sie mit einem Draht geflickt.

**Warum:** Der eigentliche Fehler war ein neues, falsch verpresstes Flachbandkabel zum Motortreiber. Es hat die 5-V-Schiene belastet.

**Das Nachspiel:** Danach schaltete sich das Auto ab und zu von selbst ein, sogar direkt beim Einlegen der Akkus. Der Hauptschalter schaltete nur den Enable-Pin des Reglers, und neben dem geflickten Pin gab es offenbar einen Leckpfad über Lötrückstände.

**Was ich mitnehme:**
- **Neue Kabel vor dem Einstecken durchpiepen.**
- An engen Gehäusen mit Messklemmen statt freier Spitzen messen.
- Ein Hauptschalter sollte die Batterie wirklich trennen, nicht nur ein Steuersignal schalten. Daraus ist das [[Schalter-Platinchen]] entstanden.

### Dünner Lötdraht für SMD

Das Kart-Board V1 war meine erste SMD-Platine, und die Lötstellen sahen entsprechend aus.

**Was ich mitnehme:** **Nimm für SMD einen dünnen Lötdraht.** Mit dickem Draht landet viel zu viel Zinn auf den winzigen Pads, und benachbarte Pins verbinden sich. Mit dünnem Draht dosierst du viel feiner. Das erleichtert das Leben ungemein.

### Die verkehrt herum gezeichnete Diode

**Was passiert ist:** Auf der [Fernbedienung](Fernbedienung) V1 sitzt eine Freilaufdiode für die Vibrationsmotoren. Beim Durchsehen des fertigen Layouts fiel auf: Sie ist im Footprint genau falsch herum angeschlossen. Eingelötet wie auf dem Bestückungsdruck hätte sie beim Rumble leitend den Transistor überlastet und die Spannungsspitze beim Abschalten nicht abgefangen.

**Warum:** Bei Dioden hängt alles daran, welche Pin-Nummer im Symbol die Kathode ist und welches Pad im Footprint. Das war vertauscht, und KiCad warnt dabei nicht.

**Was ich mitnehme:** Bei jedem gepolten Bauteil (Diode, Elko, LED) im Layout einmal von Hand prüfen, welches Pad an welchem Netz hängt. Auf V1 lötet man die Diode einfach entgegen dem Bestückungsdruck ein. In V2 ist sie gedreht.

### Die Fernbedienung, die nachts den Akku leert

**Was passiert ist:** Eine fast volle Zelle war über Nacht fast leer, obwohl die Fernbedienung aus war: Display dunkel, LED aus.

**Warum:** Ganz geklärt ist das nicht. Gerechnet hätte V1 im ausgeschalteten Zustand nur gut 20 µA ziehen dürfen. Wie beim Kart schaltete der Schalter aber nur den Regler ab, die Zelle hing weiter an der Schaltung. Irgendwo gab es einen Leckpfad.

**Was ich mitnehme:** Dieselbe Lehre wie oben: Aus heißt Zelle trennen. In V2 machen das zwei MOSFETs. Und unabhängig davon gilt für ungeschützte 18650: **Nach dem Fahren kommen die Zellen raus.**

### Neustart nach jedem harten Crash

**Was passiert ist:** Bei harten Zusammenstößen und beim Aufkommen nach Sprüngen ging das Auto kurz aus und startete neu.

**Warum:** Die Federkontakte im Akkuhalter heben bei einem Stoß für Millisekunden ab.

**Was ich mitnehme:** Erst mechanisch sichern (Klett- oder Gummiband, Schaumstoff), dann elektrisch puffern. Auf dem Schalter-Platinchen hält jetzt ein 2200-µF-Elko hinter einer Diode die Elektronik über solche Aussetzer.

### Die vergessenen Kondensatoren

**Was passiert ist:** Beim Kart-Board V1 hatte ich nur den Spannungsregler gegen sein Datenblatt geprüft. Stützkondensatoren an Servo, Soundmodul, LEDs und am C6 fehlten, ebenso der Kondensator an der Akku-Messung. Bei der Fernbedienung war genau dieser Kondensator längst dokumentiert.

**Was ich mitnehme:** Eine feste Checkliste für jedes Board, vor jeder Bestellung:
- jeder Versorgungspin eines Chips oder Moduls: 100 nF, bei Bedarf 10 µF, nah am Pin
- jede Last mit Stromspitzen (Servo, Audio, LED-Ketten, IR): ein Puffer
- jeder hochohmige ADC-Eingang: 100 nF
- Regler: Ein- und Ausgang laut Datenblatt

### Kurze Strecken lügen

**Was passiert ist:** Für den Modus-Schalter gab es kein Datenblatt, also habe ich ihn mit dem Messschieber vermessen. Mein erster Footprint war zu klein: Raster 1,5 statt 2,0 mm, Abstand der Haltelaschen 12 statt 14,6 mm.

**Was ich mitnehme:** Ein Zehntel Ablesefehler sind auf 3 mm schon 3 %. Besser über die **längste Strecke** messen, also vom ersten zum letzten Pin, und durch die Anzahl der Abstände teilen. Und jedes Maß direkt messen, statt es aus anderen Maßen abzuleiten, sonst addieren sich die Fehler.

## Störungen und Chips

### Die Störungsjagd an der Fernbedienung V1

**Was passiert ist:** Die Fernbedienung V1 hatte sporadische Aussetzer:
- Der ADS1115 antwortete am I²C-Bus nicht mehr.
- Das Display wurde schwarz oder fror ein.
- Ab und zu startete der C6 neu.

**Wie ich gesucht habe:** Systematisch, mit Fehlerzählern im Display und Testläufen von je 30 Minuten:
- Der C6 allein auf dem Tisch hatte in 86 Minuten keinen einzigen Fehler.
- Jeder zusätzlich verbundene Signalpin brachte Fehler zurück.
- Ausgeschlossen werden konnten nach und nach:
  - Akku und Regler (an USB genauso)
  - der einzelne Chip (Tausch brachte nichts)
  - die Steckverbinder
  - die Antenne (die ganze Platine per Draht abgesetzt brachte dieselben Fehler)

**Ergebnis:** Die Störungen kommen über die Signalleitungen, also vom Layout:
- alle Signale auf einer Seite
- die schnelle Display-Leitung lang und im Bündel mit Tasten und Stickleitungen
- die Massefläche zerstückelt und mit nur 7 Vias angebunden
- kein Stützkondensator direkt am C6

**Was ich mitnehme:** V2 hat kurze, getrennte SPI-Leitungen mit 33-Ω-Widerständen, eine durchgehende Masse mit vielen Vias und Kondensatoren am C6 und am Display. Und die Firmware ist misstrauisch geworden: Bei I²C-Fehlern setzt sie die Sticks auf neutral und startet den Bus neu, und ein Watchdog fängt Hänger ab.

### Der Durchgeher

**Was passiert ist:** Die Fernbedienung lag ruhig auf dem Tisch, und das Auto gab plötzlich Vollgas und lenkte voll ein. Stickbewegungen hatten keine Wirkung. Fernbedienung aus: Auto stand sofort. Wieder an: alles normal.

**Warum:** Nicht sicher geklärt. Die Fernbedienung hat also aktiv falsche Werte gesendet. Am wahrscheinlichsten antwortete der ADS1115 zwar, lieferte aber Unsinn, vermutlich wegen der Störungen oben. Die bisherigen Prüfungen hatten das nicht abgefangen.

**Was ich mitnehme:** Sicherheit braucht mehrere Ebenen:
- Die Firmware verwirft jeden Stickwert, der deutlich außerhalb der Kalibrierung liegt.
- Sie liest jede Runde einen ungenutzten Kanal mit: Sind drei Kanäle exakt gleich, hängt der Wandler.
- In V2 halten 1-MΩ-Teiler jeden Eingang in der Mitte, falls ein Kabel abreißt.
- Auf der Gegenseite bleibt das Auto nach 200 ms ohne Steuerpakete stehen.

**Bewusst nicht eingebaut:** die Regel „Wert bleibt X Sekunden gleich = Fehler“. Ein Stick am Anschlag rauscht kaum, das gäbe Fehlalarm bei gehaltenem Vollgas.

### Die Uhr läuft rückwärts

**Was passiert ist:** Autos starteten scheinbar grundlos neu oder verloren die Verbindung.

**Warum:** Unsere ESP32-C6 sind **Revision v0.2**, und die hat einen Hardwarefehler. Die Systemuhr springt gelegentlich zurück, gemessen bis zu 516 Sekunden. Jede Zeitmessung mit `millis()` spielt dann verrückt, und Timeouts lösen aus, die gar nicht abgelaufen sind.

**Was ich mitnehme:** Nicht jeder Fehler steckt im eigenen Code. Beide Firmwares nutzen jetzt eine eigene Zeitbasis aus einem anderen Timer (`shared/mk_clock_guard.h`), dazu einen Wächter, der Sprünge erkennt und protokolliert.

### Der Chip, der nicht starten wollte

**Was passiert ist:** Nach dem Anschließen des Soundmoduls startete das Auto nicht mehr in seine Firmware.

**Warum:** Das Soundmodul hing an GPIO8/9. Das sind beim C6 **Strapping-Pins**: Ihr Pegel beim Einschalten entscheidet, ob der Chip die Firmware startet oder auf neue wartet. Das Modul zog sie in genau diesem Moment auf LOW.

**Was ich mitnehme:** Strapping-Pins (beim C6 GPIO8/9, eingeschränkt 4/5/15) nur für Dinge nutzen, die beim Einschalten nichts treiben. Inzwischen sind GPIO8/9 auf beiden Boards ganz frei.

### Nachbau-Module verhalten sich anders

**Was passiert ist:** Neue DFPlayer-Mini-Soundmodule blieben stumm, obwohl sie laut Diagnose spielten. Später liefen sie plötzlich doch, vermutlich war es ein Wackelkontakt am Lautsprecher. Außerdem melden sie das Ende eines Titels mit einem anderen Code als das Original.

**Was ich mitnehme:** Billige Module sind fast immer Nachbauten, und die verhalten sich im Detail anders als das Datenblatt des Originals. Die Firmware wertet deshalb beide Rückmeldungen aus.

## Software

### Das flackernde Display

**Was passiert ist:** Nach der Umstellung auf das Farbdisplay blitzte der Bildschirm im Wartebildschirm alle halbe Sekunde schwarz. Das sah nach einem Spannungseinbruch aus, und ich habe eine Weile an der falschen Stelle gesucht.

**Warum:** Das alte OLED hatte einen Bildspeicher, „Bildschirm löschen“ passierte dort nur im RAM. Das ST7789 zeichnet jeden Befehl sofort, auch das Löschen.

**Was ich mitnehme:** **Blinkt etwas sichtbar, aber das Log zeigt weder Neustart noch Stocken, ist es Zeichenlogik und keine Elektrik.** Neu gezeichnet wird nur noch, was sich geändert hat.

### Das verschluckte Funkpaket

**Was passiert ist:** Beim Koppeln zeigte die Fernbedienung kurz „verbunden“, dann startete das Auto neu, und alles ging von vorn los.

**Warum:** Die Fernbedienung, damals noch ein ESP8266, wechselte direkt vor dem Senden ihre Funkadresse. Dabei initialisierte sich der Funk neu, und das Paket ging verloren. Das Auto bekam nur den folgenden Kanalwechsel, sprang ungekoppelt auf den neuen Kanal, wartete dort vergeblich und setzte sich zurück.

**Was ich mitnehme:** ESP-NOW bestätigt auf dieser Ebene nichts, jedes Paket kann verloren gehen. Die Fernbedienung sendet das Koppelpaket jetzt doppelt. Das Auto kann sich aus dem Kanalwechsel selbst heilen, wechselt aber nie ungekoppelt den Kanal.

### Der Sensor, der überall Unfälle sah

**Was passiert ist:** Die erste Version der neuen Kollisionserkennung meldete beim normalen Fahren ständig Zusammenstöße.

**Warum:** Der Hochpassfilter im Sensor stand auf seinem Standardwert. Er ließ damit vor allem die Vibration von Motor und Getriebe durch.

**Was ich mitnehme:** Filter nie auf Standardwerten lassen, sondern zur Aufgabe passend einstellen. Jetzt: Hochpass bei 4 Hz gegen Schwerkraft und Kurven, Tiefpass bei 100 Hz gegen Vibration.

## Denkfehler in der Planung

### Ein Buck-Boost, der gar nicht nötig war

Ich habe lange einen Buck-Boost-Regler für die Fernbedienung gesucht, der aus jeder Zellspannung genau 3,3 V macht. Alle Kandidaten waren entweder nicht von Hand lötbar, zu schwach oder zu teuer. Die Lösung war, die Frage zu ändern: Die Schiene muss nicht genau 3,3 V haben, sie muss nur zwischen 3,0 und 3,6 V bleiben. Dafür reicht ein einfacher LDO. Details auf der Seite [[Fernbedienung]].

**Was ich mitnehme:** Wenn die Bauteilsuche ewig dauert, die Anforderung nochmal prüfen.

## Arbeiten mit KI

Dieses Projekt entsteht zusammen mit Claude. Das hat enorm geholfen: Datenblätter lesen, Schaltungen nachrechnen, Firmware schreiben, Fehlersuche strukturieren. Aber auch die KI lag daneben, und zwar so überzeugend, dass man es leicht glaubt:

- **Eine IR-LED, die es nicht gibt:** In einer frühen Recherche wurde eine „TSAL6200 mit 40°“ empfohlen. Die gibt es mit diesem Abstrahlwinkel nicht.
- **„Ratiometrisch“:** Die Sticks sollten „ratiometrisch zum ADS1115“ messen. Stimmt nicht, der ADS1115 misst gegen eine interne Referenz. Die Folge war die 3,4-V-Abschaltgrenze, siehe [[Fernbedienung]].
- **Falsche Pin-Notizen:** etwa, dass GPIO15 das Boot-Log abschaltet. Das stimmt nicht, GPIO15 wählt die JTAG-Quelle.
- **Ein Tippfehler:** Mitten in einer Erklärung zu Kondensatoren stand plötzlich „trtry“. Auf meine Nachfrage kam ganz entspannt: Tippfehler, gemeint war „trotzdem“. Eine KI, die sich vertippt. Seitdem habe ich den leisen Verdacht, dass irgendwo doch jemand sehr, sehr schnell tippt.
- **Beim Schreiben dieses Wikis:** Ein Satz behauptete, die Kühlflächen der MOSFETs lägen beidseitig mit vielen Vias. Das stand in der Planung, nicht im Layout. Ich habe nachgefragt, und es wurde korrigiert.

**Was ich mitnehme:** Die KI ist ein schneller und geduldiger Sparringspartner. Entscheiden müssen aber **Datenblatt und Messung**. Jeder Wert, der in die Hardware geht, wird gegen das Datenblatt geprüft.
