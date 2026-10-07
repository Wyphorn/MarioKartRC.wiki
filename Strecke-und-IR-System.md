> **Planungsstand.** Auf dieser Seite ist noch nichts gebaut. Hier steht, wie die Strecke erkennen soll, welches Auto wo vorbeifährt, und wie die Basisstation das Spiel leitet. Für den Direct Mode braucht es nichts davon.

Im [Game Mode](Spielmodi) muss das System wissen, wer gerade über die Ziellinie fährt, wer eine Itembox erwischt und in welcher Reihenfolge die Autos liegen. Dafür sendet jedes Auto von unten eine **Infrarot-Kennung**, und in der Strecke liegen Empfänger.

## Der Weg eines Ereignisses

```mermaid
flowchart LR
    Auto -- "IR-Kennung, 38 kHz" --> TSOP[IR-Empfänger<br/>in Tor oder Bodenplatte]
    TSOP --> STM[STM32F103<br/>Tor-Knoten]
    STM -- CAN-Bus --> Pi[Raspberry Pi 5<br/>Basisstation]
    Pi --> Spiel[Spiellogik:<br/>Runde, Platz, Item]
```

1. Das Auto fährt über eine Bodenplatte oder durch ein Tor.
2. Ein IR-Empfänger (TSOP38238) erkennt die Kennung des Autos.
3. Ein kleiner Mikrocontroller (STM32F103) im Tor gibt sie über den **CAN-Bus** weiter.
4. Der Raspberry Pi weiß jetzt: Auto 3 hat um 14:02:31,415 die Ziellinie überquert.

**Warum CAN:** Die Strecke ist lang, draußen und voller Motoren. CAN ist genau für so etwas gemacht: zwei Adern, störfest über viele Meter, beliebig viele Teilnehmer an einer Leitung. Die STM32F103 und die Transceiver TJA1050 hatte ich noch auf Lager. Der Pi hängt über einen USB-CAN-Adapter am Bus.

## Was erkannt wird

| Ereignis | Wie | Wofür |
|---|---|---|
| Rundenzeit | Start/Ziel-Tor | Zeit, Rundenzähler |
| Zwischenzeit | weitere Tore auf der Strecke | Sektorzeiten, Platzierung |
| Itembox | Bodenplatte an fester Stelle | zufälliges Item |
| Reihenfolge | letzte Durchfahrt jedes Autos | Platzierung zwischen den Toren |

**Nicht erkannt** wird die genaue Position zwischen zwei Toren. Für Mario Kart reicht die Reihenfolge der Durchfahrten.

## Sender am Auto

Unter jedem Auto sitzen **drei IR-LEDs**: eine in der Mitte und je eine 8 cm links und rechts davon. Sie strahlen senkrecht nach unten. Das [[Kart-Board]] hat dafür schon einen Transistor-Ausgang. Die Basis schaltet die Kennung im Game Mode per Funk ein (`MSG_IR_CONFIG`, Kennung 1–8). Im Direct Mode bleibt sie aus.

**Anforderungen an die LED** (der Typ ist noch nicht ausgesucht):

| | Ziel |
|---|---|
| Wellenlänge | 940 nm, passend zum Empfänger |
| Abstrahlwinkel | ±40–45°. Breiter bringt nichts, der Empfänger sieht selbst nur ±45°. |
| Strom | ≥ 50 mA dauerhaft, ≥ 100 mA gepulst |
| Bauform | bedrahtet, 3 oder 5 mm, durch ein Loch im Chassis |

Die LEDs ragen 4 mm aus dem Chassis. Ihre Unterkante liegt damit **2,6 cm über dem Boden**.

## Die Geometrie

Eine LED mit ±40° in 2,6 cm Höhe beleuchtet am Boden einen Fleck mit **2,2 cm Radius** (2,6 cm × tan 40°). Ein Empfänger muss also höchstens gut 2 cm seitlich neben einer LED liegen.

**Der Trick mit den Abständen:** Die Empfänger liegen in einer Reihe quer zur Fahrtrichtung, **alle 5 cm** einer. Die LEDs am Auto haben **8 cm** Abstand. Weil 8 und 5 nicht zusammenpassen, liegen die drei LEDs immer unterschiedlich zum Raster: Wenn eine genau zwischen zwei Empfängern liegt, liegt eine andere fast genau über einem. Egal wie das Auto fährt, **mindestens eine LED ist höchstens 1 cm von einem Empfänger entfernt**, also klar innerhalb der 2,2 cm.

**Zwei Autos nebeneinander:** Ein Auto ist 26 cm breit, seine LEDs liegen auf 16 cm. Zwischen den äußeren LEDs zweier Autos, die sich berühren, bleiben 10 cm. Das ist mehr als ein Leuchtfleck mit 4,4 cm Durchmesser, die Kennungen können sich nicht überlagern.

**Zeit:** Bei 30 km/h legt ein Auto 8,3 mm pro Millisekunde zurück. Über einem Leuchtfleck von 4,4 cm bleibt es also rund **5 ms**. Ein Kennungspaket dauert etwa 2,4 ms, das passt zweimal hinein.

Die Empfänger einer Reihe arbeiten als **ODER**: Es reicht, wenn einer die Kennung sieht.

## Die Basisstation

Die Basisstation besteht aus einem **Raspberry Pi 5** mit der Spiellogik und vier **ESP32-S3** als Funkbrücken, alle per USB am Pi.

- **Drei S3 sind aktiv**, auf den Kanälen 1, 6 und 11, die sich im 2,4-GHz-Band nicht überlappen. Die bis zu acht Autos werden auf die drei verteilt.
- **Der vierte steht in Reserve.** Fällt einer aus, merkt der Pi das sofort am USB. Der Ersatz übernimmt Kanal, Funkadresse und alle zugeordneten Autos. Weil alle S3 dieselbe Funkadresse nutzen, merken Autos und Fernbedienungen nichts davon. Hängt ein S3 nur, ohne die USB-Verbindung zu verlieren, merkt das ein Lebenszeichen alle 500 ms.
- **Die S3 sind Mittelsmänner:** Sie empfangen die Steuerpakete der Fernbedienungen, verändern sie nach den Vorgaben des Pi (Items!) und schicken sie ans Auto weiter. Siehe [[Spielmodi]].
- Der Pi soll außerdem das WLAN „Mario Kart“ aufspannen, über das die Autos ihre Firmware-Updates holen.

Die technische Beschreibung mit dem USB-Protokoll zwischen Pi und S3 steht in [`docs/base-station.md`](https://github.com/Wyphorn/MarioKartRC/blob/main/docs/base-station.md).

## Was noch fehlt

- IR-LED aussuchen und einbauen
- 38-kHz-Modulation und Kodierung der Kennung in der Auto-Firmware (bisher schaltet sie die LEDs nur an)
- Tor-Knoten: Platine mit STM32F103, TJA1050 und Empfängerreihe
- Software für Pi und S3
- Mechanik von Toren und Bodenplatten
