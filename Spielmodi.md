Alles auf dieser Seite gilt für den **Game Mode**. Er braucht die Basisstation, und die ist noch in Planung. Hier sammle ich, was ich mit dem System spielen will. Wie die Technik dahinter funktioniert, steht im [[Systemüberblick]].

Allen Modi gemeinsam: Die Basisstation sitzt zwischen [[Fernbedienung]] und [[Auto|Kart-Board]] und kann jeden Steuerbefehl verändern, also Gas, Lenkung und Höchstgeschwindigkeit. Sie kann außerdem Rumble, Licht und Sound auslösen und dir Infos auf das Display der Fernbedienung schicken. Mehr braucht ein Spielmodus nicht.

## Rennen

Der Klassiker: Runden fahren, Items einsammeln, als Erster ins Ziel.

**So weiß das System, wer wo ist:** Jedes Auto sendet von unten eine Infrarot-Kennung. Auf der Strecke liegen Tore und Bodenplatten mit IR-Empfängern:

- **Start/Ziel-Tor:** zählt die Runden und misst die Rundenzeit
- **weitere Tore:** Zwischenzeiten, daraus ergibt sich die Platzierung
- **Itemboxen:** Bodenplatten an festen Stellen. Wer darüberfährt, bekommt ein Item.

Zwischen zwei Toren kennt das System die Position nicht genau, nur die Reihenfolge der letzten Durchfahrten. Für Mario Kart reicht das.

**Auf der Fernbedienung** siehst du deine Figur, deine Platzierung groß in der Mitte (z. B. „P1“), rechts die Runde („2/3“) und unten links dein Item als Bild.

### Items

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

## Hunter

Ein Auto ist Hunter, und wen es rammt, der wird neuer Hunter. Wer am Ende insgesamt am kürzesten Hunter war, gewinnt. Wen der Hunter getroffen hat, erkennen die Autos selbst: Beim Zusammenstoß sendet das gerammte Auto kurz ein Bluetooth-Signal. Der Hunter identifiziert das stärkste Signal und meldet es an die Basis. Die Basis entscheidet dann, ob der Hunter wechselt. Wer gerade Hunter ist, zeigt sein Auto mit Licht und Sound an.

In diesem Modus braucht es keine Tore und keine Bodenplatten. Gespielt werden kann also überall, wo die Autos fahren können.

**Auf der Fernbedienung** siehst du statt Runde und Platzierung eine Spielerliste. Der aktuelle Hunter ist markiert, deine eigene Zeile hervorgehoben, und die Hunter-Zeit zählt live mit.

## Weitere Ideen

Hier landet, was uns noch einfällt. Noch nichts davon ist ausgearbeitet.

- **Capture the Flag**
