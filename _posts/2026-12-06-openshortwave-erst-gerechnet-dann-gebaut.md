---
layout: beitrag
title: "OpenShortWave: Ein SSB-Transceiver, erst gerechnet, dann gebaut"
date: 2026-12-06 08:00:00 +0100
tags: [Amateurfunk, "Raspberry Pi"]
---

{% include hinweis-strom.html %}

Ich möchte einen Kurzwellen-Transceiver, den man selbst bauen, verstehen und
reparieren kann: SSB, 5 W, offene Hardware und Firmware, Bauteile, die es noch
lange gibt. Das Projekt heißt **OpenShortWave**. In vier Tagen sind daraus eine
Simulation des Senders, ein Schaltplan und eine platzierte Platine für 80, 40,
20 und 10 m geworden. Beim ersten Stand am 6. Dezember waren alle Kurven gerechnet. Der Beitrag erzählt der Reihe nach, wie es dazu kam, und fasst
die Updates der letzten Tage zusammen.

**[OpenShortWave auf GitHub](https://github.com/TechnikWeber/OpenShortWave)** – Simulation, Firmware, Hardware und Fahrplan

**[OpenShortWave auf Hackaday](https://hackaday.com/2026/12/08/an-ssb-transceiver-using-polar-modulation/)** – Artikel von Jenny List, 8. Dezember 2026 (englisch)

*Update 29.12.2026: Zwei Platinen mit 25 und 5 W samt Bestelldateien und einem Gehäuse aus dem 3D-Drucker – [zum Update](#update-2026-12-29).*

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/27-gehaeuse-25w.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/27-gehaeuse-25w.jpg"
         alt="3D-Ansicht des 25-W-Geräts im grauen Gehäuse schräg von vorn links: links die schräg abfallende Öffnung mit dem Display, das den Empfangsbildschirm zeigt, dahinter die Schlitze für den Lautsprecher und die Löcher für RESET und BOOTSEL, in der Mitte ein schwarzer Drehknopf mit Fingermulde und zwei orange Taster, rechts ein Fenster, aus dem die Kühlrippen ragen; vorn die Buchsen MIC, PHONES und KEY, daneben sieben kleine Löcher fürs Mikrofon und der Schriftzug OpenShortWave 25 W">
  </a>
  <figcaption>Stand am 29. Dezember: das 25-W-Gerät im Gehäuse, ein erster Entwurf.</figcaption>
</figure>

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/23-platine-v03-mit-bedienoberflaeche.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/23-platine-v03-mit-bedienoberflaeche.jpg"
         alt="3D-Ansicht von OSW v0.3 schräg von vorn links, alle Bänder bestückt, geroutet: links das 4″-Display auf vier Abstandsbolzen über dem Pico 2, es zeigt den Entwurf des Empfangsbildschirms mit Frequenz, Spektrum, Wasserfall und Softkeys; vorn Mikrofon, Klinkenbuchsen, Lautsprecherklemme, Drehgeber und zwei Taster; in der Mitte die Spulen und roten Folienkondensatoren der Hüllkurvenstufe; rechts vorn der schwarze Kühlkörper über den vier Endstufen, dahinter die vier liegenden Ringkerne der Endstufen-Netzwerke, hinten die stehenden Ringkerne der Tiefpässe und die BNC-Buchse">
  </a>
  <figcaption>Stand am 23. Dezember: OSW v0.3 mit 25 W, alle Bänder bestückt, geroutet; auf dem Display der Entwurf des Empfangsbildschirms.</figcaption>
</figure>

**[→ 3D-Modell im Browser drehen](https://technikweber.github.io/OpenShortWave/3d/)** – beide Platinen samt Display, Gehäuse und den geplanten Bildschirmen, auch am Handy

[2. Dezember: polar statt linear](#polar) ·
[3. Dezember: Schaltplan und Endstufe](#schaltplan) ·
[4. Dezember: vier Bänder](#vier-baender) ·
[5. Dezember: Bedienung, Zubehör, Review](#bedienung) ·
[6. Dezember: Review](#review) ·
[Updates ab 7. Dezember](#update-2026-12-07) ·
[Stand und nächste Schritte](#stand)

Wer mit dBc, IMD3 oder SWR wenig anfangen kann, liest zuerst die
[Begriffe](#begriffe) am Ende.

## Das Ziel
{: #ziel}

- **Kern:** Raspberry Pi Pico 2 (RP2350) und ein Si5351-Synthesizer, dazu
  74er-Logik, Operationsverstärker, ein 24-bit-Audio-Codec und BS170-MOSFETs.
  Ein fertiger Transceiver-Chip kommt nicht hinein.
- **Bedienung:** eigenständig mit Display, Drehknopf und Lautsprecher oder am
  Rechner über USB, mit Audio und CAT, also auch für FT8.
- **Leistung:** 5 W im Gerät; eine 25-W-Endstufe entsteht als eigenes Modul,
  das man unter das Gerät setzen kann.
- **Bänder:** zuerst nur 20 m, weitere über steckbare Bandmodule. Seit dem
  4\. Dezember sitzen 80, 40, 20 und 10 m auf der Platine.
- **Kosten:** geplant waren unter 50 € Material für ein Band. Mit vier Bändern
  schätze ich jetzt 60 bis 80 €.
- **Lizenzen:** CERN-OHL-P für die Hardware, MIT für die Firmware, CC BY für die
  Doku. Jeder darf alles nutzen, auch kommerziell.

## 2. Dezember: polar statt linear
{: #polar}

Am Anfang stand eine Recherche: Wie entsteht ein sauberes SSB-Signal mit 5 W,
mit wenig Teilen und ohne Kühlkörper? Dazu kam eine Simulation in Python, die
den ganzen Sender nachbildet.

### Drei Wege zum SSB-Signal
{: #drei-wege}

Ein SSB-Sender muss Amplitude und Phase des Sinus im Takt der Sprache genau
treffen, und das mit 5 W. Dafür gibt es drei Wege:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 374" role="img"
         aria-label="Blockschaltbild der drei Wege zum SSB-Signal, untereinander. Linear, nicht gebaut: Codec-DAC mit I und Q, QSE als I/Q-Mischer, Treiber mit zwei BD139, Endstufe Klasse AB mit Kühlkörper, Tiefpass, Antenne. Polar, der Standard: Der Si5351 liefert die Phase als Takt direkt an die Endstufe Klasse E aus drei BS170, ohne Kühlkörper. Darunter erzeugt der Pico 2 eine PWM mit 384 Kilohertz, ein Abwärtswandler mit LC-Filter macht daraus die Versorgungsspannung V_ENV der Endstufe. Dann Tiefpass und Antenne. Hybrid, die Option: Codec-DAC, QSE und Begrenzer liefern den Takt für dieselbe Endstufe, die Versorgung kommt wie bei Polar vom Abwärtswandler.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="46.0" text-anchor="start" font-size="13" fill="#333" font-weight="600">Linear</text>
        <text x="10.0" y="61.0" text-anchor="start" font-size="11">nicht gebaut</text>
        <rect x="88.0" y="26.0" width="86.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="131.0" y="46.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Codec-DAC</text>
        <text x="131.0" y="61.0" text-anchor="middle" font-size="11.5">I und Q</text>
        <rect x="190.0" y="26.0" width="80.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="230.0" y="46.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">QSE</text>
        <text x="230.0" y="61.0" text-anchor="middle" font-size="11.5">I/Q-Mischer</text>
        <rect x="286.0" y="26.0" width="80.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="326.0" y="46.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Treiber</text>
        <text x="326.0" y="61.0" text-anchor="middle" font-size="11.5">2 × BD139</text>
        <rect x="382.0" y="26.0" width="88.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="426.0" y="46.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Endstufe</text>
        <text x="426.0" y="61.0" text-anchor="middle" font-size="11.5">Klasse AB</text>
        <path d="M174.0 49.0L190.0 49.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M190.0 49.0L182.0 53.0L182.0 45.0Z" fill="#333"/>
        <path d="M270.0 49.0L286.0 49.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M286.0 49.0L278.0 53.0L278.0 45.0Z" fill="#333"/>
        <path d="M366.0 49.0L382.0 49.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M382.0 49.0L374.0 53.0L374.0 45.0Z" fill="#333"/>
        <text x="426.0" y="88.0" text-anchor="middle" font-size="11" fill="#8a8a85">mit Kühlkörper</text>
        <rect x="486.0" y="26.0" width="52.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="512.0" y="46.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Tief-</text>
        <text x="512.0" y="61.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">pass</text>
        <path d="M470.0 49.0L486.0 49.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M486.0 49.0L478.0 53.0L478.0 45.0Z" fill="#333"/>
        <line x1="538.0" y1="49.0" x2="560.0" y2="49.0" stroke="#333" stroke-width="1.6"/>
        <line x1="560.0" y1="49.0" x2="560.0" y2="19.0" stroke="#333" stroke-width="1.6"/>
        <path d="M551.0 19.0L569.0 19.0L560.0 33.0Z" fill="none" stroke="#333" stroke-width="1.6"/>
        <line x1="10" y1="100" x2="570" y2="100" stroke="#e8e5e0"/>
        <text x="10.0" y="164.0" text-anchor="start" font-size="13" fill="#b3541e" font-weight="600">Polar</text>
        <text x="10.0" y="179.0" text-anchor="start" font-size="11" fill="#b3541e">Standard</text>
        <rect x="88.0" y="114.0" width="86.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="131.0" y="134.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Si5351</text>
        <text x="131.0" y="149.0" text-anchor="middle" font-size="11.5">Phase per I²C</text>
        <path d="M174.0 137.0L382.0 137.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M382.0 137.0L374.0 141.0L374.0 133.0Z" fill="#333"/>
        <text x="278.0" y="131.0" text-anchor="middle" font-size="11">Takt</text>
        <rect x="88.0" y="174.0" width="86.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="131.0" y="194.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Pico 2</text>
        <text x="131.0" y="209.0" text-anchor="middle" font-size="11.5">PWM 384 kHz</text>
        <rect x="190.0" y="174.0" width="140.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="260.0" y="194.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Abwärtswandler</text>
        <text x="260.0" y="209.0" text-anchor="middle" font-size="11.5">mit LC-Filter</text>
        <path d="M174.0 197.0L190.0 197.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M190.0 197.0L182.0 201.0L182.0 193.0Z" fill="#333"/>
        <path d="M330.0 197.0L382.0 197.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M382.0 197.0L374.0 201.0L374.0 193.0Z" fill="#333"/>
        <text x="356.0" y="191.0" text-anchor="middle" font-size="11">V_ENV</text>
        <rect x="382.0" y="114.0" width="88.0" height="106.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="426.0" y="156.5" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Endstufe</text>
        <text x="426.0" y="171.5" text-anchor="middle" font-size="11.5">Klasse E</text>
        <text x="426.0" y="186.5" text-anchor="middle" font-size="11.5">3 × BS170</text>
        <text x="426.0" y="236.0" text-anchor="middle" font-size="11" fill="#8a8a85">ohne Kühlkörper</text>
        <rect x="486.0" y="144.0" width="52.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="512.0" y="164.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Tief-</text>
        <text x="512.0" y="179.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">pass</text>
        <path d="M470.0 167.0L486.0 167.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M486.0 167.0L478.0 171.0L478.0 163.0Z" fill="#333"/>
        <line x1="538.0" y1="167.0" x2="560.0" y2="167.0" stroke="#333" stroke-width="1.6"/>
        <line x1="560.0" y1="167.0" x2="560.0" y2="137.0" stroke="#333" stroke-width="1.6"/>
        <path d="M551.0 137.0L569.0 137.0L560.0 151.0Z" fill="none" stroke="#333" stroke-width="1.6"/>
        <line x1="10" y1="252" x2="570" y2="252" stroke="#e8e5e0"/>
        <text x="10.0" y="316.0" text-anchor="start" font-size="13" fill="#333" font-weight="600">Hybrid</text>
        <text x="10.0" y="331.0" text-anchor="start" font-size="11">Option</text>
        <rect x="88.0" y="266.0" width="86.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="131.0" y="286.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Codec-DAC</text>
        <text x="131.0" y="301.0" text-anchor="middle" font-size="11.5">I und Q</text>
        <rect x="190.0" y="266.0" width="80.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="230.0" y="286.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">QSE</text>
        <text x="230.0" y="301.0" text-anchor="middle" font-size="11.5">I/Q-Mischer</text>
        <rect x="286.0" y="266.0" width="80.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="326.0" y="286.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Begrenzer</text>
        <text x="326.0" y="301.0" text-anchor="middle" font-size="11.5">Komparator</text>
        <path d="M174.0 289.0L190.0 289.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M190.0 289.0L182.0 293.0L182.0 285.0Z" fill="#333"/>
        <path d="M270.0 289.0L286.0 289.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M286.0 289.0L278.0 293.0L278.0 285.0Z" fill="#333"/>
        <path d="M366.0 289.0L382.0 289.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M382.0 289.0L374.0 293.0L374.0 285.0Z" fill="#333"/>
        <rect x="88.0" y="326.0" width="86.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="131.0" y="346.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Pico 2</text>
        <text x="131.0" y="361.0" text-anchor="middle" font-size="11.5">PWM 384 kHz</text>
        <rect x="190.0" y="326.0" width="140.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="260.0" y="346.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Abwärtswandler</text>
        <text x="260.0" y="361.0" text-anchor="middle" font-size="11.5">mit LC-Filter</text>
        <path d="M174.0 349.0L190.0 349.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M190.0 349.0L182.0 353.0L182.0 345.0Z" fill="#333"/>
        <path d="M330.0 349.0L382.0 349.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M382.0 349.0L374.0 353.0L374.0 345.0Z" fill="#333"/>
        <text x="356.0" y="343.0" text-anchor="middle" font-size="11">V_ENV</text>
        <rect x="382.0" y="266.0" width="88.0" height="106.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="426.0" y="308.5" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Endstufe</text>
        <text x="426.0" y="323.5" text-anchor="middle" font-size="11.5">Klasse E</text>
        <text x="426.0" y="338.5" text-anchor="middle" font-size="11.5">3 × BS170</text>
        <rect x="486.0" y="296.0" width="52.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="512.0" y="316.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Tief-</text>
        <text x="512.0" y="331.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">pass</text>
        <path d="M470.0 319.0L486.0 319.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M486.0 319.0L478.0 323.0L478.0 315.0Z" fill="#333"/>
        <line x1="538.0" y1="319.0" x2="560.0" y2="319.0" stroke="#333" stroke-width="1.6"/>
        <line x1="560.0" y1="319.0" x2="560.0" y2="289.0" stroke="#333" stroke-width="1.6"/>
        <path d="M551.0 289.0L569.0 289.0L560.0 303.0Z" fill="none" stroke="#333" stroke-width="1.6"/>
      </g>
    </svg>
  </div>
  <figcaption>Drei Wege zum SSB-Signal; auf der Platine sind Polar und Hybrid.</figcaption>
</figure>

**Linear** ist der klassische Weg der meisten SDR-Transceiver. Der Pico
rechnet das SSB-Signal als zwei Tonfrequenzsignale I und Q aus, der DAC des
Codecs gibt sie aus, und ein QSE setzt sie auf die Sendefrequenz um. Heraus
kommt ein fertiges SSB-Signal mit 0,1 bis 1 mW, das jede weitere Stufe nur
größer machen darf, ohne es zu verformen: eine Vorstufe, ein Treiber aus zwei
BD139 und eine Endstufe aus zwei IRF510 im Gegentakt, Klasse AB, mit
Übertragern auf Ferritkernen. Die Transistoren arbeiten dabei wie veränderliche
Widerstände: etwa 50 % Wirkungsgrad bei voller Leistung, bei halber Amplitude
nur noch die Hälfte davon. Bei FT8 oder CW werden 5 bis 6 W zu Wärme, also
braucht es einen Kühlkörper. Dazu kommen ein Ruhestrom, den die Firmware
nachregeln muss, zwei bis drei Übertrager und 40 bis 50 dB Verstärkung auf
einer Platine, die gern schwingt. Ohne digitale Vorverzerrung erreicht so eine
Endstufe laut Recherche −30 bis −36 dBc IMD3; simuliert habe ich den linearen
Weg nicht. Dafür ist er breitbandig, nur die Filter hängen vom Band ab.

**Polar** zerlegt das Signal in Hüllkurve und Phase. Die Phase steckt im Takt:
Der Si5351 liefert ein Rechteck auf der Sendefrequenz, dessen Flanken dort
liegen, wo der Sinus durch null gehen soll. Damit schalten drei parallele BS170
in Klasse E. Ein Schwingkreis hinter dem Schalter formt aus dem Rechteck wieder
einen Sinus, mit 80 bis 85 % Wirkungsgrad bei jeder Aussteuerung. Die Amplitude
am Ausgang folgt der Versorgungsspannung der Endstufe, also steuert die
Hüllkurve die Versorgung: Der Pico erzeugt eine PWM mit 384 kHz, ein
Abwärtswandler macht daraus 0 bis 11 V, und ein LC-Filter 4. Ordnung glättet
sie. Im Schaltplan heißt sie V_ENV. Der Haken: Hüllkurve und Phase laufen
getrennt und müssen auf wenige Mikrosekunden genau zusammenpassen, und sauber
wird es nur mit einer Vorverzerrung, die das Gerät selbst einmisst. Die
Qualität steckt also in der Firmware.

**Hybrid** nimmt den Anfang des linearen Wegs und das Ende des polaren. DAC und
QSE erzeugen ein kleines, fertiges SSB-Signal, und ein schneller Komparator,
der Begrenzer, macht daraus ein Rechteck: Die Amplitude ist weg, die Phase
bleibt. Damit schaltet dieselbe Endstufe, die Hüllkurve kommt wie bei Polar vom
Abwärtswandler. Die Phase entsteht so ohne den Umweg über den Si5351.

| | linear | polar | hybrid |
|---|---|---|---|
| Phase aus | QSE | Si5351 | QSE und Begrenzer |
| Endstufe | 2 × IRF510, Klasse AB | 3 × BS170, Klasse E | 3 × BS170, Klasse E |
| Wirkungsgrad | ≈ 50 %, leise weniger | 80–85 % | 80–85 % |
| Kühlkörper | ja | nein | nein |
| IMD3 im Zweiton | −30 bis −36 dBc | −43 dBc | −51 dBc |
| Strom bei FT8 | 0,91 A | 0,56 A | wie polar |
| Strom bei Sprache | 0,31 A | 0,04 A | wie polar |
| Teile des Senders | 7–11 € | 3–5 € | 4–8 € |
| ganzes Gerät, ein Band | 45–60 € | 40–55 € | 42–57 € |
| heikel | Schwingneigung, Wärme | Updates des Si5351 | I/Q-Abgleich, Rückkopplung |
{: .messwerte}

IMD3 linear: Recherche, ohne Vorverzerrung. Polar und Hybrid: simuliert, mit
Vorverzerrung und angenommenen Werten der Endstufe. Strom des Senders bei 5 W
PEP an 12 V, Sprache unbearbeitet, abgeschätzt. Kosten grob zu LCSC- und
JLC-Preisen bei 10 bis 50 Stück, ±30 %; polar mit den Teilen für den Hybrid
43–58 €.
{: .legende}

### Die Phase kommt per I²C
{: #phase}

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 292" role="img"
         aria-label="Blockschaltbild: Der Pico 2 schreibt dem Si5351 per I²C laufend neue Frequenzen; dessen Takt treibt die Schaltendstufe aus drei BS170. Über PWM steuert der Pico den Hüllkurvenwandler, der die Versorgungsspannung der Endstufe liefert. Hinter dem Tiefpass geht es zur Antenne; ein Koppler führt einen kleinen Teil des Sendesignals in den Empfänger, mit dem der Pico den eigenen Sender vermisst. Gestrichelt die Hybrid-Option: Phase aus Codec-DAC, QSE und Begrenzer.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="150" y="10" width="250" height="46" rx="5" fill="#fff" stroke="#8a8a85" stroke-width="1.4" stroke-dasharray="5 4"/>
        <text x="275.0" y="29.5" text-anchor="middle" font-size="12">Hybrid-Option (bestückbar):</text>
        <text x="275.0" y="44.5" text-anchor="middle" font-size="12">Codec-DAC → QSE → Begrenzer</text>
        <path d="M120.0 33.0L150.0 33.0" fill="none" stroke="#8a8a85" stroke-width="1.6" stroke-dasharray="5 4"/>
        <path d="M150.0 33.0L142.0 29.0L142.0 37.0Z" fill="#8a8a85"/>
        <path d="M400.0 33.0L440.0 33.0L440.0 74.0" fill="none" stroke="#8a8a85" stroke-width="1.6" stroke-dasharray="5 4"/>
        <path d="M440.0 74.0L444.0 66.0L436.0 66.0Z" fill="#8a8a85"/>
        <rect x="10" y="22" width="110" height="196" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="65.0" y="86.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Pico 2</text>
        <text x="65.0" y="101.5" text-anchor="middle">RP2350</text>
        <text x="65.0" y="116.5" text-anchor="middle"></text>
        <text x="65.0" y="131.5" text-anchor="middle">DSP,</text>
        <text x="65.0" y="146.5" text-anchor="middle">Kalibrierung,</text>
        <text x="65.0" y="161.5" text-anchor="middle">USB, Bedienung</text>
        <rect x="172" y="80" width="90" height="46" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="217.0" y="99.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Si5351</text>
        <text x="217.0" y="114.5" text-anchor="middle">Phase als Takt</text>
        <path d="M120.0 103.0L172.0 103.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M172.0 103.0L164.0 99.0L164.0 107.0Z" fill="#333"/>
        <text x="146.0" y="96.0" text-anchor="middle" font-size="11">I²C</text>
        <rect x="172" y="150" width="90" height="46" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="217.0" y="169.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Hüllkurven-</text>
        <text x="217.0" y="184.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">wandler</text>
        <path d="M120.0 173.0L172.0 173.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M172.0 173.0L164.0 169.0L164.0 177.0Z" fill="#333"/>
        <text x="146.0" y="166.0" text-anchor="middle" font-size="11">PWM</text>
        <rect x="330" y="74" width="110" height="128" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="385.0" y="112.0" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Schalt-</text>
        <text x="385.0" y="127.0" text-anchor="middle" font-size="13" font-weight="600" fill="#333">endstufe</text>
        <text x="385.0" y="142.0" text-anchor="middle"></text>
        <text x="385.0" y="157.0" text-anchor="middle">3 × BS170</text>
        <text x="385.0" y="172.0" text-anchor="middle">Klasse E</text>
        <path d="M262.0 103.0L330.0 103.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M330.0 103.0L322.0 99.0L322.0 107.0Z" fill="#333"/>
        <path d="M262.0 173.0L330.0 173.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M330.0 173.0L322.0 169.0L322.0 177.0Z" fill="#333"/>
        <text x="296.0" y="96.0" text-anchor="middle" font-size="11">Takt</text>
        <text x="296.0" y="166.0" text-anchor="middle" font-size="11">Versorgung</text>
        <rect x="470" y="115" width="64" height="46" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="502.0" y="134.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Tief-</text>
        <text x="502.0" y="149.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">pass</text>
        <path d="M440.0 138.0L470.0 138.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M470.0 138.0L462.0 134.0L462.0 142.0Z" fill="#333"/>
        <line x1="534.0" y1="138.0" x2="556.0" y2="138.0" stroke="#333" stroke-width="1.6"/>
        <line x1="556.0" y1="138.0" x2="556.0" y2="96.0" stroke="#333" stroke-width="1.6"/>
        <path d="M546 96L566 96L556 112Z" fill="none" stroke="#333" stroke-width="1.6"/>
        <text x="556.0" y="86.0" text-anchor="middle" font-size="11">Antenne</text>
        <circle cx="548" cy="138" r="2.5" fill="#333"/>
        <path d="M548.0 138.0L548.0 255.0L442.0 255.0" fill="none" stroke="#b3541e" stroke-width="1.6"/>
        <path d="M442.0 255.0L450.0 259.0L450.0 251.0Z" fill="#b3541e"/>
        <rect x="260" y="234" width="182" height="42" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="351.0" y="251.5" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Empfänger</text>
        <text x="351.0" y="266.5" text-anchor="middle">QSD, OPV, Codec</text>
        <path d="M260.0 255.0L65.0 255.0L65.0 218.0" fill="none" stroke="#b3541e" stroke-width="1.6"/>
        <path d="M65.0 218.0L61.0 226.0L69.0 226.0Z" fill="#b3541e"/>
        <text x="162.0" y="249.0" text-anchor="middle" font-size="11" fill="#b3541e">misst den eigenen Sender</text>
        <text x="543.0" y="200.0" text-anchor="end" font-size="11" fill="#b3541e">Koppler</text>
      </g>
    </svg>
  </div>
  <figcaption>Polar-Sender; der Empfänger misst den eigenen Sender mit.</figcaption>
</figure>

Der Si5351 kennt keine Phase, nur Frequenzen. Die Firmware schreibt ihm per I²C
laufend eine neue Frequenz, so gewählt, dass er beim nächsten Update die
gewünschte Phase erreicht. Warum das schwierig ist, zeigt der Standardtest für
SSB-Sender, der Zweiton: zwei gleich laute Töne, hier 700 und 1900 Hz.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Zwei übereinanderliegende Diagramme über 2,5 Millisekunden. Oben die Hüllkurve des Zweitons: Bögen, die 1200-mal pro Sekunde auf null fallen. Unten die Phase: Sie springt an jeder Nullstelle zwischen 0 und 180 Grad.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="18.0" font-weight="600" fill="#333">Hüllkurve (1 = Spitze)</text>
        <text x="10.0" y="148.0" font-weight="600" fill="#333">Phase in Grad, ohne den gleichmäßigen Lauf mit 1300 Hz</text>
        <line x1="52.0" y1="112.0" x2="560.0" y2="112.0" stroke="#e8e5e0"/>
        <text x="45.0" y="116.0" text-anchor="end">0</text>
        <line x1="52.0" y1="71.0" x2="560.0" y2="71.0" stroke="#e8e5e0"/>
        <text x="45.0" y="75.0" text-anchor="end">0,5</text>
        <line x1="52.0" y1="30.0" x2="560.0" y2="30.0" stroke="#e8e5e0"/>
        <text x="45.0" y="34.0" text-anchor="end">1</text>
        <line x1="52.0" y1="242.0" x2="560.0" y2="242.0" stroke="#e8e5e0"/>
        <text x="45.0" y="246.0" text-anchor="end">0°</text>
        <line x1="52.0" y1="201.0" x2="560.0" y2="201.0" stroke="#e8e5e0"/>
        <text x="45.0" y="205.0" text-anchor="end">90°</text>
        <line x1="52.0" y1="160.0" x2="560.0" y2="160.0" stroke="#e8e5e0"/>
        <text x="45.0" y="164.0" text-anchor="end">180°</text>
        <line x1="136.7" y1="26.0" x2="136.7" y2="242.0" stroke="#8a8a85" stroke-dasharray="3 3"/>
        <line x1="306.0" y1="26.0" x2="306.0" y2="242.0" stroke="#8a8a85" stroke-dasharray="3 3"/>
        <line x1="475.3" y1="26.0" x2="475.3" y2="242.0" stroke="#8a8a85" stroke-dasharray="3 3"/>
        <path d="M52.0 30.0L60.0 30.9L68.5 33.8L77.8 39.2L88.0 47.6L99.8 60.2L114.7 79.4L136.7 112.0L160.4 77.1L174.8 58.7L186.2 46.8L196.4 38.6L205.7 33.4L214.1 30.7L222.2 30.0L230.6 31.2L239.1 34.4L248.4 40.1L259.0 49.2L271.3 62.8L287.0 83.6L306.0 112.0L329.7 77.1L344.1 58.7L355.5 46.8L365.7 38.6L375.0 33.4L383.5 30.7L391.5 30.0L400.0 31.2L408.4 34.4L417.8 40.1L428.3 49.2L440.6 62.8L456.3 83.6L475.3 112.0L499.0 77.1L513.4 58.7L524.9 46.8L535.0 38.6L544.3 33.4L552.8 30.7L560.0 30.0L560.0 112.0L52.0 112.0Z" fill="#f6e6da"/>
        <path d="M52.0 30.0L60.0 30.9L68.5 33.8L77.8 39.2L88.0 47.6L99.8 60.2L114.7 79.4L136.7 112.0L160.4 77.1L174.8 58.7L186.2 46.8L196.4 38.6L205.7 33.4L214.1 30.7L222.2 30.0L230.6 31.2L239.1 34.4L248.4 40.1L259.0 49.2L271.3 62.8L287.0 83.6L306.0 112.0L329.7 77.1L344.1 58.7L355.5 46.8L365.7 38.6L375.0 33.4L383.5 30.7L391.5 30.0L400.0 31.2L408.4 34.4L417.8 40.1L428.3 49.2L440.6 62.8L456.3 83.6L475.3 112.0L499.0 77.1L513.4 58.7L524.9 46.8L535.0 38.6L544.3 33.4L552.8 30.7L560.0 30.0" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <path d="M52.0 242.0L136.7 242.0L136.7 160.0L306.0 160.0L306.0 242.0L475.3 242.0L475.3 160.0L560.0 160.0" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <line x1="52.0" y1="112.0" x2="560.0" y2="112.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="112.0" x2="52.0" y2="116.0" stroke="#b8b5ae"/>
        <line x1="153.6" y1="112.0" x2="153.6" y2="116.0" stroke="#b8b5ae"/>
        <line x1="255.2" y1="112.0" x2="255.2" y2="116.0" stroke="#b8b5ae"/>
        <line x1="356.8" y1="112.0" x2="356.8" y2="116.0" stroke="#b8b5ae"/>
        <line x1="458.4" y1="112.0" x2="458.4" y2="116.0" stroke="#b8b5ae"/>
        <line x1="560.0" y1="112.0" x2="560.0" y2="116.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="242.0" x2="560.0" y2="242.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="242.0" x2="52.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="52.0" y="259.0" text-anchor="middle">0</text>
        <line x1="153.6" y1="242.0" x2="153.6" y2="246.0" stroke="#b8b5ae"/>
        <text x="153.6" y="259.0" text-anchor="middle">0,5</text>
        <line x1="255.2" y1="242.0" x2="255.2" y2="246.0" stroke="#b8b5ae"/>
        <text x="255.2" y="259.0" text-anchor="middle">1</text>
        <line x1="356.8" y1="242.0" x2="356.8" y2="246.0" stroke="#b8b5ae"/>
        <text x="356.8" y="259.0" text-anchor="middle">1,5</text>
        <line x1="458.4" y1="242.0" x2="458.4" y2="246.0" stroke="#b8b5ae"/>
        <text x="458.4" y="259.0" text-anchor="middle">2</text>
        <line x1="560.0" y1="242.0" x2="560.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="560.0" y="259.0" text-anchor="middle">2,5</text>
        <text x="306.0" y="278.0" text-anchor="middle">Zeit in ms</text>
        <text x="312.0" y="38.0" font-size="11" fill="#8a8a85">Nullstelle</text>
      </g>
    </svg>
  </div>
  <figcaption>Zweiton aus 700 und 1900 Hz, zerlegt in Hüllkurve und Phase.</figcaption>
</figure>

Die Hüllkurve fällt 1200-mal pro Sekunde auf null, und an jeder Nullstelle
springt die Phase um 180°. Der Si5351 macht aus dem Sprung eine Rampe über ein
ganzes Update-Intervall. Dagegen helfen zwei Kniffe:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 336" role="img"
         aria-label="Vergrößert: 80 Mikrosekunden vor und nach einer Nullstelle. Unten die Phase: Die Soll-Phase springt um 180 Grad; der Si5351 läuft diesen Sprung als Rampe über ein Update-Intervall von 62,5 Mikrosekunden. Standard: Die Rampe liegt zufällig zur Nullstelle. Nullsynchron: Die Rampe liegt mittig auf der Nullstelle. Oben der Fehler, also der Abstand zwischen gesendetem und idealem Signal: Mit der nullsynchronen Rampe und der Projektion ist er etwa halb so groß und liegt dort, wo die Hüllkurve am kleinsten ist.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="38.0" y="16.0">Soll / Hüllkurve</text>
        <line x1="165.4" y1="12.0" x2="187.4" y2="12.0" stroke="#333" stroke-width="2"/>
        <circle cx="176.4" cy="12.0" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <text x="193.4" y="16.0">Standard</text>
        <line x1="265.0" y1="12.0" x2="287.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <path d="M276.0 6.6L281.4 12.0L276.0 17.4L270.6 12.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="293.0" y="16.0">nullsynchron + Projektion</text>
        <text x="10.0" y="44.0" font-weight="600" fill="#333">Amplitude (1 = Spitze): Fehler als Linie, Hüllkurve als Fläche</text>
        <text x="10.0" y="184.0" font-weight="600" fill="#333">Phase in Grad</text>
        <line x1="52.0" y1="144.0" x2="560.0" y2="144.0" stroke="#e8e5e0"/>
        <text x="45.0" y="148.0" text-anchor="end">0</text>
        <line x1="52.0" y1="114.0" x2="560.0" y2="114.0" stroke="#e8e5e0"/>
        <text x="45.0" y="118.0" text-anchor="end">0,1</text>
        <line x1="52.0" y1="84.0" x2="560.0" y2="84.0" stroke="#e8e5e0"/>
        <text x="45.0" y="88.0" text-anchor="end">0,2</text>
        <line x1="52.0" y1="54.0" x2="560.0" y2="54.0" stroke="#e8e5e0"/>
        <text x="45.0" y="58.0" text-anchor="end">0,3</text>
        <line x1="52.0" y1="284.0" x2="560.0" y2="284.0" stroke="#e8e5e0"/>
        <text x="45.0" y="288.0" text-anchor="end">0°</text>
        <line x1="52.0" y1="239.0" x2="560.0" y2="239.0" stroke="#e8e5e0"/>
        <text x="45.0" y="243.0" text-anchor="end">90°</text>
        <line x1="52.0" y1="194.0" x2="560.0" y2="194.0" stroke="#e8e5e0"/>
        <text x="45.0" y="198.0" text-anchor="end">180°</text>
        <path d="M52.0 54.9L206.6 108.7L306.3 143.9L508.2 72.6L560.0 54.9L560.0 144.0L52.0 144.0Z" fill="#f6e6da"/>
        <path d="M52.0 54.9L206.6 108.7L306.3 143.9L508.2 72.6L560.0 54.9" fill="none" stroke="#8a8a85" stroke-width="1.5" stroke-linejoin="round"/>
        <path d="M52.0 144.0L257.1 143.8L270.4 141.2L283.5 140.6L296.8 141.9L306.0 144.0L326.3 131.7L343.1 123.5L358.1 118.3L372.0 115.4L385.4 114.5L398.4 115.6L411.4 118.8L424.4 124.0L438.1 131.6L452.7 142.2L455.2 144.0L560.0 144.0" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <path d="M52.0 144.0L206.9 143.9L220.3 137.5L233.0 133.5L245.4 131.6L258.4 131.6L272.7 133.7L290.8 138.7L306.3 143.9L331.1 135.8L346.6 132.4L360.0 131.4L372.7 132.3L385.1 135.2L398.1 140.3L405.7 144.0L560.0 144.0" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <path d="M52.0 284.0L306.0 284.0L306.0 194.0L560.0 194.0" fill="none" stroke="#8a8a85" stroke-width="3" stroke-linejoin="round"/>
        <path d="M52.0 284.0L256.8 283.8L455.2 194.0L560.0 194.0" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <path d="M52.0 284.0L207.3 283.8L405.7 194.0L560.0 194.0" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="58.0" cy="284.0" r="3.6" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="256.4" cy="284.0" r="3.6" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="454.8" cy="194.0" r="3.6" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M206.8 279.1L211.6 284.0L206.8 288.9L201.9 284.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M405.2 189.1L410.1 194.0L405.2 198.9L400.4 194.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="144.0" x2="560.0" y2="144.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="144.0" x2="52.0" y2="148.0" stroke="#b8b5ae"/>
        <line x1="115.5" y1="144.0" x2="115.5" y2="148.0" stroke="#b8b5ae"/>
        <line x1="179.0" y1="144.0" x2="179.0" y2="148.0" stroke="#b8b5ae"/>
        <line x1="242.5" y1="144.0" x2="242.5" y2="148.0" stroke="#b8b5ae"/>
        <line x1="306.0" y1="144.0" x2="306.0" y2="148.0" stroke="#b8b5ae"/>
        <line x1="369.5" y1="144.0" x2="369.5" y2="148.0" stroke="#b8b5ae"/>
        <line x1="433.0" y1="144.0" x2="433.0" y2="148.0" stroke="#b8b5ae"/>
        <line x1="496.5" y1="144.0" x2="496.5" y2="148.0" stroke="#b8b5ae"/>
        <line x1="560.0" y1="144.0" x2="560.0" y2="148.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="284.0" x2="560.0" y2="284.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="284.0" x2="52.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="52.0" y="301.0" text-anchor="middle">−80</text>
        <line x1="115.5" y1="284.0" x2="115.5" y2="288.0" stroke="#b8b5ae"/>
        <text x="115.5" y="301.0" text-anchor="middle">−60</text>
        <line x1="179.0" y1="284.0" x2="179.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="179.0" y="301.0" text-anchor="middle">−40</text>
        <line x1="242.5" y1="284.0" x2="242.5" y2="288.0" stroke="#b8b5ae"/>
        <text x="242.5" y="301.0" text-anchor="middle">−20</text>
        <line x1="306.0" y1="284.0" x2="306.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="306.0" y="301.0" text-anchor="middle">0</text>
        <line x1="369.5" y1="284.0" x2="369.5" y2="288.0" stroke="#b8b5ae"/>
        <text x="369.5" y="301.0" text-anchor="middle">20</text>
        <line x1="433.0" y1="284.0" x2="433.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="433.0" y="301.0" text-anchor="middle">40</text>
        <line x1="496.5" y1="284.0" x2="496.5" y2="288.0" stroke="#b8b5ae"/>
        <text x="496.5" y="301.0" text-anchor="middle">60</text>
        <line x1="560.0" y1="284.0" x2="560.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="560.0" y="301.0" text-anchor="middle">80</text>
        <text x="306.0" y="320.0" text-anchor="middle">Zeit ab der Nullstelle in µs</text>
        <line x1="206.8" y1="182.0" x2="405.2" y2="182.0" stroke="#b3541e"/>
        <line x1="206.8" y1="179.0" x2="206.8" y2="185.0" stroke="#b3541e"/>
        <line x1="405.2" y1="179.0" x2="405.2" y2="185.0" stroke="#b3541e"/>
        <text x="306.0" y="177.0" text-anchor="middle" font-size="11" fill="#b3541e">ein Intervall, 62,5 µs</text>
      </g>
    </svg>
  </div>
  <figcaption>Eine Nullstelle, vergrößert; 16 000 Updates pro Sekunde.</figcaption>
</figure>

- **Nullsynchron:** Die Firmware sieht die Nullstelle kommen und legt zwei
  Updates symmetrisch darum.
- **Projektion:** Die Firmware weiß, welche Phase der Si5351 gerade tatsächlich
  hat, und gibt als Hüllkurve nur den Teil des Signals aus, der in diese
  Richtung zeigt.

Zusammen wird der Fehler, der Abstand zwischen gesendetem und idealem Signal,
weniger als halb so groß und fällt dorthin, wo die Hüllkurve am kleinsten ist.
Ob es diese Kniffe schon irgendwo gibt, habe ich nicht geprüft.

### Der Engpass ist die Update-Rate
{: #update-rate}

Die Simulation bildet die ganze Kette nach: Si5351, Hüllkurve per PWM mit
LC-Filter, Endstufe mit ihren Fehlern, Vorverzerrung. Bewertet wird wie am
echten Sender, mit der Intermodulation im Zweiton und der Leistung im
Nachbarkanal. Zum Vergleich dient der QMX von QRP Labs, der SSB ebenfalls polar
erzeugt, mit 12 000 Updates pro Sekunde.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: IMD3 über der Update-Rate des Si5351 von 4,8 bis 48 000 pro Sekunde, logarithmisch. Drei fallende Linien: Standard, mit Projektion und zusätzlich nullsynchron; bei 16 000 Updates pro Sekunde minus 42,5, minus 46,7 und minus 50,0 dBc. Der QMX liegt gemessen bei minus 34 dBc und 12 000 Updates. Senkrechte Marken: I²C mit 400 kHz erlaubt etwa 8000, mit 1 MHz etwa 16 000 Updates. Waagrechte Linie bei minus 78 dBc: der Phasenpfad des Hybrids.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2"/>
        <circle cx="21.0" cy="12.0" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <text x="38.0" y="16.0">Standard</text>
        <line x1="109.7" y1="12.0" x2="131.7" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <rect x="117.3" y="8.6" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <text x="137.7" y="16.0">+ Projektion</text>
        <line x1="237.2" y1="12.0" x2="259.2" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <path d="M248.2 6.6L253.6 12.0L248.2 17.4L242.8 12.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="265.2" y="16.0">+ nullsynchron</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">IMD3 in dBc, tiefer ist besser</text>
        <line x1="52.0" y1="247.0" x2="560.0" y2="247.0" stroke="#e8e5e0"/>
        <text x="45.0" y="251.0" text-anchor="end">−80</text>
        <line x1="52.0" y1="217.0" x2="560.0" y2="217.0" stroke="#e8e5e0"/>
        <text x="45.0" y="221.0" text-anchor="end">−70</text>
        <line x1="52.0" y1="187.0" x2="560.0" y2="187.0" stroke="#e8e5e0"/>
        <text x="45.0" y="191.0" text-anchor="end">−60</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <text x="45.0" y="161.0" text-anchor="end">−50</text>
        <line x1="52.0" y1="127.0" x2="560.0" y2="127.0" stroke="#e8e5e0"/>
        <text x="45.0" y="131.0" text-anchor="end">−40</text>
        <line x1="52.0" y1="97.0" x2="560.0" y2="97.0" stroke="#e8e5e0"/>
        <text x="45.0" y="101.0" text-anchor="end">−30</text>
        <line x1="52.0" y1="67.0" x2="560.0" y2="67.0" stroke="#e8e5e0"/>
        <text x="45.0" y="71.0" text-anchor="end">−20</text>
        <line x1="69.9" y1="52.0" x2="69.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="175.0" y1="52.0" x2="175.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="258.4" y1="52.0" x2="258.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="317.6" y1="52.0" x2="317.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="401.0" y1="52.0" x2="401.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="460.1" y1="52.0" x2="460.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="543.5" y1="52.0" x2="543.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="175.0" y1="52.0" x2="175.0" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="180.0" y="208.0" font-size="11" fill="#555">I²C 400 kHz</text>
        <line x1="317.6" y1="52.0" x2="317.6" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="322.6" y="208.0" font-size="11" fill="#555">I²C 1 MHz</text>
        <line x1="52.0" y1="241.9" x2="560.0" y2="241.9" stroke="#8a8a85" stroke-width="1.2"/>
        <text x="556.0" y="236.9" text-anchor="end" font-size="11">Phasenpfad des Hybrids (DAC 96 kHz): −78 dBc</text>
        <path d="M69.9 67.7L115.8 78.8L175.0 98.9L212.5 103.1L258.4 114.8L317.6 134.5L355.1 139.4L401.0 151.2L460.1 171.2L543.5 187.5" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="69.9" cy="67.7" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.8" cy="78.8" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="175.0" cy="98.9" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="212.5" cy="103.1" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="258.4" cy="114.8" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="317.6" cy="134.5" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="355.1" cy="139.4" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="401.0" cy="151.2" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="460.1" cy="171.2" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="543.5" cy="187.5" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M69.9 74.3L115.8 85.9L175.0 108.7L212.5 110.6L258.4 122.4L317.6 147.0L355.1 147.3L401.0 159.1L460.1 185.4L543.5 195.5" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <rect x="66.5" y="70.9" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="112.4" y="82.5" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="171.6" y="105.3" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="209.1" y="107.2" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="255.0" y="119.0" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="314.2" y="143.6" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="351.7" y="143.9" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="397.6" y="155.7" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="456.7" y="182.0" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="540.1" y="192.1" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M69.9 92.8L115.8 104.2L175.0 119.5L212.5 129.4L258.4 141.5L317.6 157.1L355.1 167.0L401.0 179.1L460.1 194.5L543.5 216.1" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <path d="M69.9 87.4L75.3 92.8L69.9 98.2L64.5 92.8Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M115.8 98.8L121.2 104.2L115.8 109.6L110.4 104.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M175.0 114.1L180.4 119.5L175.0 124.9L169.6 119.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M212.5 124.0L217.9 129.4L212.5 134.8L207.1 129.4Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M258.4 136.1L263.8 141.5L258.4 146.9L253.0 141.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M317.6 151.7L323.0 157.1L317.6 162.5L312.2 157.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M355.1 161.6L360.5 167.0L355.1 172.4L349.7 167.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M401.0 173.7L406.4 179.1L401.0 184.5L395.6 179.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M460.1 189.1L465.5 194.5L460.1 199.9L454.7 194.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M543.5 210.7L548.9 216.1L543.5 221.5L538.1 216.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M258.4 101.8L260.2 106.5L265.2 106.8L261.4 110.0L262.6 114.8L258.4 112.2L254.1 114.8L255.4 110.0L251.5 106.8L256.5 106.5Z" fill="#fff" stroke="#333" stroke-width="1.5"/>
        <text x="267.4" y="97.0" font-size="11">QMX, gemessen</text>
        <text x="324.6" y="128.5" font-size="11">−42,5</text>
        <text x="310.6" y="172.1" text-anchor="end" font-size="11" fill="#b3541e">−50,0</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="69.9" y1="262.0" x2="69.9" y2="266.0" stroke="#b8b5ae"/>
        <text x="69.9" y="279.0" text-anchor="middle">4,8</text>
        <line x1="175.0" y1="262.0" x2="175.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="175.0" y="279.0" text-anchor="middle">8</text>
        <line x1="258.4" y1="262.0" x2="258.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="258.4" y="279.0" text-anchor="middle">12</text>
        <line x1="317.6" y1="262.0" x2="317.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="317.6" y="279.0" text-anchor="middle">16</text>
        <line x1="401.0" y1="262.0" x2="401.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="401.0" y="279.0" text-anchor="middle">24</text>
        <line x1="460.1" y1="262.0" x2="460.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="460.1" y="279.0" text-anchor="middle">32</text>
        <line x1="543.5" y1="262.0" x2="543.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="543.5" y="279.0" text-anchor="middle">48</text>
        <text x="306.0" y="298.0" text-anchor="middle">Updates pro Sekunde, in Tausend</text>
      </g>
    </svg>
  </div>
  <figcaption>Nur der Phasenpfad; Hüllkurve und Endstufe ideal.</figcaption>
</figure>

Jede Verdopplung der Update-Rate bringt etwa 12 dB, weil der Fehler zwischen
zwei Updates mit dem Quadrat ihres Abstands wächst. Mit I²C nach Datenblatt
(400 kHz) schafft der Si5351 nur rund 8000 Updates pro Sekunde, mit 1 MHz,
außerhalb des Datenblatts, aber oft so betrieben, 16 000. Der Phasenpfad des
Hybrids hat diesen Engpass nicht, sein DAC liefert 96 000 Werte pro Sekunde: Er
kommt auf −78 dBc. Mit einem sprachähnlichen Signal, Rauschen zwischen 300 und
2700 Hz, sieht es so aus:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Leistung im Nachbarkanal mit dem sprachähnlichen Signal über der Update-Rate des Si5351 von 4800 bis 48 000 pro Sekunde, logarithmisch. Drei fast gleiche, fallende Linien: Standard, mit Projektion und zusätzlich nullsynchron; bei 16 000 Updates pro Sekunde −45,2 und −47,3 dB. Die Kniffe bringen hier nur etwa 2 dB. Waagrechte Linie bei −92 dB: der Phasenpfad des Hybrids.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">Standard</text>
        <line x1="109.9" y1="12.0" x2="131.9" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="137.9" y="16.0">+ Projektion</text>
        <line x1="234.8" y1="12.0" x2="256.8" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.8" y="16.0">+ nullsynchron</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Nachbarkanal in dB, tiefer ist besser</text>
        <line x1="52.0" y1="249.6" x2="560.0" y2="249.6" stroke="#e8e5e0"/>
        <text x="45.0" y="253.6" text-anchor="end">−90</text>
        <line x1="52.0" y1="224.9" x2="560.0" y2="224.9" stroke="#e8e5e0"/>
        <text x="45.0" y="228.9" text-anchor="end">−80</text>
        <line x1="52.0" y1="200.2" x2="560.0" y2="200.2" stroke="#e8e5e0"/>
        <text x="45.0" y="204.2" text-anchor="end">−70</text>
        <line x1="52.0" y1="175.5" x2="560.0" y2="175.5" stroke="#e8e5e0"/>
        <text x="45.0" y="179.5" text-anchor="end">−60</text>
        <line x1="52.0" y1="150.8" x2="560.0" y2="150.8" stroke="#e8e5e0"/>
        <text x="45.0" y="154.8" text-anchor="end">−50</text>
        <line x1="52.0" y1="126.1" x2="560.0" y2="126.1" stroke="#e8e5e0"/>
        <text x="45.0" y="130.1" text-anchor="end">−40</text>
        <line x1="52.0" y1="101.4" x2="560.0" y2="101.4" stroke="#e8e5e0"/>
        <text x="45.0" y="105.4" text-anchor="end">−30</text>
        <line x1="52.0" y1="76.7" x2="560.0" y2="76.7" stroke="#e8e5e0"/>
        <text x="45.0" y="80.7" text-anchor="end">−20</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">−10</text>
        <line x1="69.9" y1="52.0" x2="69.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="175.0" y1="52.0" x2="175.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="258.4" y1="52.0" x2="258.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="317.6" y1="52.0" x2="317.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="401.0" y1="52.0" x2="401.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="460.1" y1="52.0" x2="460.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="543.5" y1="52.0" x2="543.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="255.8" x2="560.0" y2="255.8" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="556.0" y="250.8" text-anchor="end" font-size="11">Phasenpfad des Hybrids (DAC 96 kHz): −92 dB</text>
        <path d="M69.9 60.9L115.8 81.7L175.0 101.2L212.5 112.3L258.4 124.9L317.6 138.9L355.1 147.9L401.0 157.4L460.1 168.7L543.5 187.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="69.9" cy="60.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.8" cy="81.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="175.0" cy="101.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="212.5" cy="112.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="258.4" cy="124.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="317.6" cy="138.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="355.1" cy="147.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="401.0" cy="157.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="460.1" cy="168.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="543.5" cy="187.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M69.9 74.5L115.8 90.2L175.0 106.8L212.5 116.0L258.4 127.8L317.6 141.0L355.1 149.7L401.0 159.1L460.1 170.4L543.5 188.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="69.9" cy="74.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.8" cy="90.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="175.0" cy="106.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="212.5" cy="116.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="258.4" cy="127.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="317.6" cy="141.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="355.1" cy="149.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="401.0" cy="159.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="460.1" cy="170.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="543.5" cy="188.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M69.9 66.6L115.8 86.4L175.0 105.9L212.5 118.1L258.4 130.8L317.6 144.1L355.1 151.9L401.0 161.0L460.1 172.6L543.5 188.8" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="69.9" cy="66.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.8" cy="86.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="175.0" cy="105.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="212.5" cy="118.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="258.4" cy="130.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="317.6" cy="144.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="355.1" cy="151.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="401.0" cy="161.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="460.1" cy="172.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="543.5" cy="188.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="329.5" y="135.2" text-anchor="start" font-size="11">−45,2</text>
        <text x="307.0" y="152.7" text-anchor="end" font-size="11" fill="#b3541e">−47,3</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="69.9" y1="262.0" x2="69.9" y2="266.0" stroke="#b8b5ae"/>
        <text x="69.9" y="279.0" text-anchor="middle">4,8</text>
        <line x1="175.0" y1="262.0" x2="175.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="175.0" y="279.0" text-anchor="middle">8</text>
        <line x1="258.4" y1="262.0" x2="258.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="258.4" y="279.0" text-anchor="middle">12</text>
        <line x1="317.6" y1="262.0" x2="317.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="317.6" y="279.0" text-anchor="middle">16</text>
        <line x1="401.0" y1="262.0" x2="401.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="401.0" y="279.0" text-anchor="middle">24</text>
        <line x1="460.1" y1="262.0" x2="460.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="460.1" y="279.0" text-anchor="middle">32</text>
        <line x1="543.5" y1="262.0" x2="543.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="543.5" y="279.0" text-anchor="middle">48</text>
        <text x="306.0" y="298.0" text-anchor="middle">Updates pro Sekunde, in Tausend, logarithmisch</text>
      </g>
    </svg>
  </div>
  <figcaption>Nur der Phasenpfad, sprachähnliches Signal.</figcaption>
</figure>

Wieder bringt jede Verdopplung 12 dB und mehr. Die Kniffe helfen hier aber nur
etwa 2 dB: Sprache hat statt echter Nullstellen viele flache Einbrüche, bei
denen sich die Phase schnell dreht, aber ohne Sprung. Mit 16 000 Updates pro
Sekunde liegt der Nachbarkanal bei −47 dB.

### Timing
{: #timing}

Hüllkurve und Phase laufen durch verschiedene Wege. Kommt die Hüllkurve um eine
Zeit τ zu spät, passen Amplitude und Phase an jeder Nullstelle nicht mehr
zusammen:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Intermodulation über dem Zeitversatz zwischen Hüllkurve und Phase von 1 bis 100 Mikrosekunden, logarithmisch. Die simulierten Punkte liegen genau auf der Geraden der Formel: minus 101 dBc bei 1 µs, −60,9 bei 10 µs, −48,8 bei 20 µs, −21,1 bei 100 µs. Jede Verdopplung kostet 12 dB. IMD5 und IMD9 liegen auf denselben Punkten. Markiert sind das Ziel von minus 60 dBc und die 11 Mikrosekunden Laufzeit des LC-Filters, die die Firmware ausgleicht.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2" stroke-dasharray="4 3"/>
        <text x="38.0" y="16.0">Formel</text>
        <line x1="97.4" y1="12.0" x2="119.4" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="125.4" y="16.0">IMD3, simuliert</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">IMD in dBc, tiefer ist besser</text>
        <line x1="52.0" y1="250.3" x2="560.0" y2="250.3" stroke="#e8e5e0"/>
        <text x="45.0" y="254.3" text-anchor="end">−100</text>
        <line x1="52.0" y1="203.7" x2="560.0" y2="203.7" stroke="#e8e5e0"/>
        <text x="45.0" y="207.7" text-anchor="end">−80</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <text x="45.0" y="161.0" text-anchor="end">−60</text>
        <line x1="52.0" y1="110.3" x2="560.0" y2="110.3" stroke="#e8e5e0"/>
        <text x="45.0" y="114.3" text-anchor="end">−40</text>
        <line x1="52.0" y1="63.7" x2="560.0" y2="63.7" stroke="#e8e5e0"/>
        <text x="45.0" y="67.7" text-anchor="end">−20</text>
        <line x1="63.1" y1="52.0" x2="63.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="136.4" y1="52.0" x2="136.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="233.3" y1="52.0" x2="233.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.5" y1="52.0" x2="306.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="379.8" y1="52.0" x2="379.8" y2="262.0" stroke="#e8e5e0"/>
        <line x1="476.7" y1="52.0" x2="476.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="549.9" y1="52.0" x2="549.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="549.9" y="171.0" text-anchor="end" font-size="11">Ziel des Projekts: −60 dBc</text>
        <line x1="316.6" y1="52.0" x2="316.6" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="320.6" y="70.7" text-anchor="start" font-size="11">11 µs: Laufzeit des LC-Filters</text>
        <path d="M63.1 252.4L106.0 235.9L136.4 224.3L179.3 207.8L233.3 187.1L268.8 173.5L306.5 159.0L349.4 142.6L379.8 130.9L422.7 114.5L476.7 93.8L512.2 80.2L549.9 65.7" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="round" stroke-dasharray="4 3"/>
        <path d="M63.1 252.0L106.0 235.7L136.4 224.1L179.3 207.7L233.3 187.0L268.8 173.4L306.5 159.0L349.4 142.6L379.8 130.9L422.7 114.6L476.7 94.0L512.2 80.5L549.9 66.3" fill="none" stroke="#b3541e" stroke-width="0" stroke-linejoin="round"/>
        <circle cx="63.1" cy="252.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="106.0" cy="235.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.4" cy="224.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.3" cy="207.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="233.3" cy="187.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="268.8" cy="173.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.5" cy="159.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="349.4" cy="142.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="379.8" cy="130.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="422.7" cy="114.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="476.7" cy="94.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="512.2" cy="80.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="549.9" cy="66.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
      </g>
    </svg>
  </div>
  <figcaption>Zeitversatz zwischen Hüllkurve und Phase.</figcaption>
</figure>

Die Simulation trifft hier genau eine Formel: Jede Verdopplung des Versatzes
kostet 12 dB, und IMD3, IMD5 und IMD9 liegen aufeinander. Die Verzerrung reicht
also weit über den Nachbarkanal hinaus. Für −60 dBc darf der Versatz höchstens
10 µs betragen. Das LC-Filter der Hüllkurve allein verzögert schon um gut
11 µs; die Firmware verzögert die Phase um genauso viel, den Rest stellt die
Selbstkalibrierung ein. Das Filter selbst ist ein Kompromiss:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 340" role="img"
         aria-label="Liniendiagramm über der Grenzfrequenz des LC-Filters der Hüllkurve von 5 bis 80 Kilohertz, logarithmisch. Die IMD3 fällt mit steigender Grenzfrequenz stetig, beim Filter 4. Ordnung von −44,6 dBc bei 5 kHz auf −80,2 bei 40 kHz. Die stärkste Linie mehr als 20 Kilohertz neben dem Signal hat ein Optimum: beim Filter 2. Ordnung −68,4 dBc bei 15 kHz, darüber steigt sie bis −40,1 dBc bei 80 kHz; beim Filter 4. Ordnung −79,3 dBc bei 40 kHz, der Wert auf der Platine.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="38.0" y="16.0">IMD3, LC 4. Ordnung</text>
        <line x1="178.6" y1="12.0" x2="200.6" y2="12.0" stroke="#333" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="206.6" y="16.0">IMD3, LC 2. Ordnung</text>
        <line x1="10.0" y1="30.0" x2="32.0" y2="30.0" stroke="#b3541e" stroke-width="2"/>
        <text x="38.0" y="34.0">stärkste Linie mehr als 20 kHz daneben, 4. Ordnung</text>
        <line x1="372.0" y1="30.0" x2="394.0" y2="30.0" stroke="#b3541e" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="400.0" y="34.0">2. Ordnung</text>
        <text x="10.0" y="60.0" font-weight="600" fill="#333">Verzerrung in dBc, tiefer ist besser</text>
        <line x1="52.0" y1="284.0" x2="560.0" y2="284.0" stroke="#e8e5e0"/>
        <text x="45.0" y="288.0" text-anchor="end">−90</text>
        <line x1="52.0" y1="245.1" x2="560.0" y2="245.1" stroke="#e8e5e0"/>
        <text x="45.0" y="249.1" text-anchor="end">−80</text>
        <line x1="52.0" y1="206.2" x2="560.0" y2="206.2" stroke="#e8e5e0"/>
        <text x="45.0" y="210.2" text-anchor="end">−70</text>
        <line x1="52.0" y1="167.3" x2="560.0" y2="167.3" stroke="#e8e5e0"/>
        <text x="45.0" y="171.3" text-anchor="end">−60</text>
        <line x1="52.0" y1="128.4" x2="560.0" y2="128.4" stroke="#e8e5e0"/>
        <text x="45.0" y="132.4" text-anchor="end">−50</text>
        <line x1="52.0" y1="89.5" x2="560.0" y2="89.5" stroke="#e8e5e0"/>
        <text x="45.0" y="93.5" text-anchor="end">−40</text>
        <line x1="66.4" y1="70.0" x2="66.4" y2="284.0" stroke="#e8e5e0"/>
        <line x1="136.5" y1="70.0" x2="136.5" y2="284.0" stroke="#e8e5e0"/>
        <line x1="186.2" y1="70.0" x2="186.2" y2="284.0" stroke="#e8e5e0"/>
        <line x1="256.2" y1="70.0" x2="256.2" y2="284.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="70.0" x2="306.0" y2="284.0" stroke="#e8e5e0"/>
        <line x1="376.0" y1="70.0" x2="376.0" y2="284.0" stroke="#e8e5e0"/>
        <line x1="425.7" y1="70.0" x2="425.7" y2="284.0" stroke="#e8e5e0"/>
        <line x1="495.8" y1="70.0" x2="495.8" y2="284.0" stroke="#e8e5e0"/>
        <line x1="545.5" y1="70.0" x2="545.5" y2="284.0" stroke="#e8e5e0"/>
        <line x1="425.7" y1="70.0" x2="425.7" y2="284.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="421.7" y="81.7" text-anchor="end" font-size="11">auf der Platine: 40 kHz</text>
        <path d="M66.4 124.3L136.5 149.3L186.2 168.0L256.2 194.7L306.0 213.4L376.0 238.2L425.7 253.0L495.8 263.6L545.5 265.2" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M66.4 107.5L136.5 135.2L186.2 154.8L256.2 182.3L306.0 201.7L376.0 228.3L425.7 246.0L495.8 262.3L545.5 264.8" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="66.4" cy="107.4" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.5" cy="135.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="186.2" cy="154.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="256.2" cy="182.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="201.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="376.0" cy="228.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="425.7" cy="246.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="495.8" cy="262.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="545.5" cy="264.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M66.4 139.7L136.5 162.0L186.2 181.2L256.2 199.9L306.0 182.3L376.0 155.8L425.7 136.5L495.8 109.1L545.5 89.7" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M66.4 137.2L136.5 155.2L186.2 171.9L256.2 199.3L306.0 209.9L376.0 226.5L425.7 242.4L495.8 232.3L545.5 195.4" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="66.4" cy="137.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.5" cy="155.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="186.2" cy="171.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="256.2" cy="199.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="210.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="376.0" cy="226.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="425.7" cy="243.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="495.8" cy="232.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="545.5" cy="195.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="284.0" x2="560.0" y2="284.0" stroke="#b8b5ae"/>
        <line x1="66.4" y1="284.0" x2="66.4" y2="288.0" stroke="#b8b5ae"/>
        <text x="66.4" y="301.0" text-anchor="middle">5</text>
        <line x1="136.5" y1="284.0" x2="136.5" y2="288.0" stroke="#b8b5ae"/>
        <text x="136.5" y="301.0" text-anchor="middle">7,5</text>
        <line x1="186.2" y1="284.0" x2="186.2" y2="288.0" stroke="#b8b5ae"/>
        <text x="186.2" y="301.0" text-anchor="middle">10</text>
        <line x1="256.2" y1="284.0" x2="256.2" y2="288.0" stroke="#b8b5ae"/>
        <text x="256.2" y="301.0" text-anchor="middle">15</text>
        <line x1="306.0" y1="284.0" x2="306.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="306.0" y="301.0" text-anchor="middle">20</text>
        <line x1="376.0" y1="284.0" x2="376.0" y2="288.0" stroke="#b8b5ae"/>
        <text x="376.0" y="301.0" text-anchor="middle">30</text>
        <line x1="425.7" y1="284.0" x2="425.7" y2="288.0" stroke="#b8b5ae"/>
        <text x="425.7" y="301.0" text-anchor="middle">40</text>
        <line x1="495.8" y1="284.0" x2="495.8" y2="288.0" stroke="#b8b5ae"/>
        <text x="495.8" y="301.0" text-anchor="middle">60</text>
        <line x1="545.5" y1="284.0" x2="545.5" y2="288.0" stroke="#b8b5ae"/>
        <text x="545.5" y="301.0" text-anchor="middle">80</text>
        <text x="306.0" y="320.0" text-anchor="middle">Grenzfrequenz des LC-Filters in kHz, logarithmisch</text>
      </g>
    </svg>
  </div>
  <figcaption>Grenzfrequenz des LC-Filters der Hüllkurve.</figcaption>
</figure>

Die IMD3 wird mit höherer Grenzfrequenz immer besser, weil das Filter die
Hüllkurve weniger verformt. Die stärkste Linie mehr als 20 kHz neben dem Signal
hat dagegen ein Optimum: Bei zu niedriger Grenzfrequenz reichen die
Verzerrungen der verformten Hüllkurve weit hinaus, bei zu hoher kommt der Rest
der PWM durch. Ein Filter 2. Ordnung schafft im besten Fall −68 dBc, eines
4. Ordnung um 40 kHz −79 dBc. Das sitzt auf der Platine. Die PWM muss dazu
mittenzentriert laufen, symmetrisch um die Mitte jeder Periode, sonst sind es
nur −53 dBc. Eine fehlangepasste Antenne, die die Last der Endstufe halbiert
oder verdoppelt, kostet höchstens 9 dB.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Liniendiagramm: Leistung im Nachbarkanal mit dem sprachähnlichen Signal über dem Zeitfehler der I²C-Updates von 0 bis 3 Mikrosekunden. Für OpenShortWave mit 16 000 Updates pro Sekunde, nullsynchron: −47,3 dB ohne Zeitfehler, −47,1 bei 0,3 µs, −45,5 bei 1 µs, −39,8 bei 3 µs. Mit 12 000 Updates im Standardverfahren liegt die Kurve höher, bei −39,5 bis −37,8 dB, dort überwiegt der Fehler zwischen den Updates. Der Bereich bis 0,3 µs ist als unkritisch markiert.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="38.0" y="16.0">OpenShortWave: 16 kS/s, nullsynchron</text>
        <line x1="284.6" y1="12.0" x2="306.6" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="312.6" y="16.0">12 kS/s, Standard</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Nachbarkanal in dB, tiefer ist besser</text>
        <rect x="52.0" y="52.0" width="50.8" height="192.0" fill="#f6e6da"/>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#e8e5e0"/>
        <text x="45.0" y="248.0" text-anchor="end">−50</text>
        <line x1="52.0" y1="180.0" x2="560.0" y2="180.0" stroke="#e8e5e0"/>
        <text x="45.0" y="184.0" text-anchor="end">−45</text>
        <line x1="52.0" y1="116.0" x2="560.0" y2="116.0" stroke="#e8e5e0"/>
        <text x="45.0" y="120.0" text-anchor="end">−40</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">−35</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="136.7" y1="52.0" x2="136.7" y2="244.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="52.0" x2="221.3" y2="244.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="52.0" x2="390.7" y2="244.0" stroke="#e8e5e0"/>
        <line x1="475.3" y1="52.0" x2="475.3" y2="244.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="244.0" stroke="#e8e5e0"/>
        <text x="60.5" y="231.2" text-anchor="start" font-size="11">unkritisch</text>
        <path d="M52.0 209.1L68.9 208.9L85.9 208.1L102.8 206.8L136.7 202.7L221.3 186.5L390.7 147.2L560.0 113.2" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="209.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="68.9" cy="208.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="85.9" cy="208.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="102.8" cy="206.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="202.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="186.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="147.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="113.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 109.7L68.9 109.6L85.9 109.4L102.8 109.2L136.7 108.6L221.3 106.4L390.7 99.1L560.0 87.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="109.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="68.9" cy="109.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="85.9" cy="109.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="102.8" cy="109.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="108.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="106.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="99.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="87.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="244.0" x2="52.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="52.0" y="261.0" text-anchor="middle">0</text>
        <line x1="136.7" y1="244.0" x2="136.7" y2="248.0" stroke="#b8b5ae"/>
        <text x="136.7" y="261.0" text-anchor="middle">0,5</text>
        <line x1="221.3" y1="244.0" x2="221.3" y2="248.0" stroke="#b8b5ae"/>
        <text x="221.3" y="261.0" text-anchor="middle">1</text>
        <line x1="306.0" y1="244.0" x2="306.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="306.0" y="261.0" text-anchor="middle">1,5</text>
        <line x1="390.7" y1="244.0" x2="390.7" y2="248.0" stroke="#b8b5ae"/>
        <text x="390.7" y="261.0" text-anchor="middle">2</text>
        <line x1="475.3" y1="244.0" x2="475.3" y2="248.0" stroke="#b8b5ae"/>
        <text x="475.3" y="261.0" text-anchor="middle">2,5</text>
        <line x1="560.0" y1="244.0" x2="560.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="560.0" y="261.0" text-anchor="middle">3</text>
        <text x="306.0" y="280.0" text-anchor="middle">Zeitfehler der Updates (Effektivwert) in µs</text>
      </g>
    </svg>
  </div>
  <figcaption>Zeitfehler der I²C-Updates, sprachähnliches Signal.</figcaption>
</figure>

Die Firmware rechnet damit, dass jedes Update zu einem festen Zeitpunkt wirkt.
Bis 0,3 µs Streuung ändert sich kaum etwas, bei 1 µs verliert der Sender knapp
2 dB, bei 3 µs 7,5 dB. Ein Interrupt in Software kann sich leicht um eine
Mikrosekunde verspäten. Deshalb schickt die PIO des RP2350 die I²C-Daten, eine
kleine Zustandsmaschine mit festem Takt; dort sind etwa 20 ns realistisch.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Liniendiagramm: IMD3 über der Regelbandbreite der PLL im Si5351 von 20 Kilohertz bis 2 Megahertz, logarithmisch. OpenShortWave mit 16 000 Updates pro Sekunde: −45,0 dBc bei 20 kHz, am besten −55,5 bei 30 kHz, ab 200 kHz gleichbleibend −50,2. Mit 12 000 Updates im Standardverfahren fast unabhängig von der Bandbreite um −35,9 dBc.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="38.0" y="16.0">OpenShortWave: 16 kS/s, nullsynchron</text>
        <line x1="284.6" y1="12.0" x2="306.6" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="312.6" y="16.0">12 kS/s, Standard</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">IMD3 in dBc, tiefer ist besser</text>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#e8e5e0"/>
        <text x="45.0" y="248.0" text-anchor="end">−60</text>
        <line x1="52.0" y1="212.0" x2="560.0" y2="212.0" stroke="#e8e5e0"/>
        <text x="45.0" y="216.0" text-anchor="end">−55</text>
        <line x1="52.0" y1="180.0" x2="560.0" y2="180.0" stroke="#e8e5e0"/>
        <text x="45.0" y="184.0" text-anchor="end">−50</text>
        <line x1="52.0" y1="148.0" x2="560.0" y2="148.0" stroke="#e8e5e0"/>
        <text x="45.0" y="152.0" text-anchor="end">−45</text>
        <line x1="52.0" y1="116.0" x2="560.0" y2="116.0" stroke="#e8e5e0"/>
        <text x="45.0" y="120.0" text-anchor="end">−40</text>
        <line x1="52.0" y1="84.0" x2="560.0" y2="84.0" stroke="#e8e5e0"/>
        <text x="45.0" y="88.0" text-anchor="end">−35</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">−30</text>
        <line x1="63.1" y1="52.0" x2="63.1" y2="244.0" stroke="#e8e5e0"/>
        <line x1="106.0" y1="52.0" x2="106.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="160.0" y1="52.0" x2="160.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="233.3" y1="52.0" x2="233.3" y2="244.0" stroke="#e8e5e0"/>
        <line x1="306.5" y1="52.0" x2="306.5" y2="244.0" stroke="#e8e5e0"/>
        <line x1="403.4" y1="52.0" x2="403.4" y2="244.0" stroke="#e8e5e0"/>
        <line x1="476.7" y1="52.0" x2="476.7" y2="244.0" stroke="#e8e5e0"/>
        <line x1="549.9" y1="52.0" x2="549.9" y2="244.0" stroke="#e8e5e0"/>
        <path d="M63.1 148.0L106.0 215.2L160.0 201.5L233.3 185.5L306.5 181.6L403.4 180.5L476.7 180.3L549.9 180.3" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="63.1" cy="148.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="106.0" cy="215.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="160.0" cy="201.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="233.3" cy="185.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.5" cy="181.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="403.4" cy="180.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="476.7" cy="180.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="549.9" cy="180.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M63.1 98.1L106.0 98.4L160.0 93.3L233.3 90.7L306.5 90.1L403.4 89.9L476.7 89.9L549.9 89.9" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="63.1" cy="98.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="106.0" cy="98.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="160.0" cy="93.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="233.3" cy="90.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.5" cy="90.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="403.4" cy="89.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="476.7" cy="89.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="549.9" cy="89.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#b8b5ae"/>
        <line x1="63.1" y1="244.0" x2="63.1" y2="248.0" stroke="#b8b5ae"/>
        <text x="63.1" y="261.0" text-anchor="middle">20</text>
        <line x1="106.0" y1="244.0" x2="106.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="106.0" y="261.0" text-anchor="middle">30</text>
        <line x1="160.0" y1="244.0" x2="160.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="160.0" y="261.0" text-anchor="middle">50</text>
        <line x1="233.3" y1="244.0" x2="233.3" y2="248.0" stroke="#b8b5ae"/>
        <text x="233.3" y="261.0" text-anchor="middle">100</text>
        <line x1="306.5" y1="244.0" x2="306.5" y2="248.0" stroke="#b8b5ae"/>
        <text x="306.5" y="261.0" text-anchor="middle">200</text>
        <line x1="403.4" y1="244.0" x2="403.4" y2="248.0" stroke="#b8b5ae"/>
        <text x="403.4" y="261.0" text-anchor="middle">500</text>
        <line x1="476.7" y1="244.0" x2="476.7" y2="248.0" stroke="#b8b5ae"/>
        <text x="476.7" y="261.0" text-anchor="middle">1000</text>
        <line x1="549.9" y1="244.0" x2="549.9" y2="248.0" stroke="#b8b5ae"/>
        <text x="549.9" y="261.0" text-anchor="middle">2000</text>
        <text x="306.0" y="280.0" text-anchor="middle">Bandbreite der PLL im Si5351 in kHz, logarithmisch</text>
      </g>
    </svg>
  </div>
  <figcaption>Bandbreite der PLL im Si5351.</figcaption>
</figure>

Nach einer Frequenzänderung folgt der Ausgang des Si5351 mit der Bandbreite
seiner PLL, der internen Regelschleife. Ab etwa 30 kHz ist sie unkritisch,
zwischen 30 und 50 kHz glättet sie die Ecken der Phase sogar und bringt 3 bis
5 dB, bei 20 kHz kostet sie 5 dB. Den echten Wert kenne ich nicht, der
Schnelltest misst ihn.

| Größe | Grenze |
|---|---|
| Laufzeit zwischen Hüllkurve und Phase | höchstens 10 µs für −60 dBc |
| Zeitfehler der I²C-Updates | höchstens 0,1 bis 0,3 µs, also Timing per PIO |
| PWM für die Hüllkurve | mittenzentriert, ab 384 kHz, LC-Tiefpass 4. Ordnung |
| PLL-Bandbreite des Si5351 | ab 30 kHz unkritisch |

### Die Endstufe im Modell
{: #endstufe-modell}

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Liniendiagramm: IMD3 über der AM-PM der Endstufe von 0 bis 40 Grad. Unkorrigiert steigt die IMD3 schnell auf minus 39 dBc bei 20 Grad. Mit einer Vorverzerrung, deren Modell 25 Prozent daneben liegt, sind es minus 51 dBc, mit 10 Prozent minus 58 dBc.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2"/>
        <circle cx="21.0" cy="12.0" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <text x="38.0" y="16.0">unkorrigiert</text>
        <line x1="137.5" y1="12.0" x2="159.5" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <rect x="145.1" y="8.6" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <text x="165.5" y="16.0">Modell 25 % daneben</text>
        <line x1="313.8" y1="12.0" x2="335.8" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <path d="M324.8 6.6L330.2 12.0L324.8 17.4L319.4 12.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="341.8" y="16.0">Modell 10 % daneben</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">IMD3 in dBc, tiefer ist besser</text>
        <line x1="52.0" y1="242.0" x2="560.0" y2="242.0" stroke="#e8e5e0"/>
        <text x="45.0" y="246.0" text-anchor="end">−80</text>
        <line x1="52.0" y1="204.0" x2="560.0" y2="204.0" stroke="#e8e5e0"/>
        <text x="45.0" y="208.0" text-anchor="end">−70</text>
        <line x1="52.0" y1="166.0" x2="560.0" y2="166.0" stroke="#e8e5e0"/>
        <text x="45.0" y="170.0" text-anchor="end">−60</text>
        <line x1="52.0" y1="128.0" x2="560.0" y2="128.0" stroke="#e8e5e0"/>
        <text x="45.0" y="132.0" text-anchor="end">−50</text>
        <line x1="52.0" y1="90.0" x2="560.0" y2="90.0" stroke="#e8e5e0"/>
        <text x="45.0" y="94.0" text-anchor="end">−40</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">−30</text>
        <line x1="306.0" y1="52.0" x2="306.0" y2="242.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="311.0" y="230.6" font-size="11">Annahme im Modell</text>
        <path d="M52.0 235.5L115.5 130.2L179.0 107.7L242.5 94.5L306.0 85.1L433.0 71.8L560.0 62.4" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="52.0" cy="235.5" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="130.2" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="107.7" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="242.5" cy="94.5" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="85.1" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="433.0" cy="71.8" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="62.4" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 235.5L115.5 173.2L179.0 152.2L242.5 139.4L306.0 130.2L433.0 117.2L560.0 107.8" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <rect x="48.6" y="232.1" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="112.1" y="169.8" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="175.6" y="148.8" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="239.1" y="136.0" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="302.6" y="126.8" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="429.6" y="113.8" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <rect x="556.6" y="104.4" width="6.8" height="6.8" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 235.5L115.5 198.0L179.0 179.7L242.5 167.9L306.0 159.2L433.0 146.6L560.0 137.4" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <path d="M52.0 230.1L57.4 235.5L52.0 240.9L46.6 235.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M115.5 192.6L120.9 198.0L115.5 203.4L110.1 198.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M179.0 174.3L184.4 179.7L179.0 185.1L173.6 179.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M242.5 162.5L247.9 167.9L242.5 173.3L237.1 167.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M306.0 153.8L311.4 159.2L306.0 164.6L300.6 159.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M433.0 141.2L438.4 146.6L433.0 152.0L427.6 146.6Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 132.0L565.4 137.4L560.0 142.8L554.6 137.4Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="299.0" y="78.1" text-anchor="end" font-size="11" fill="#555">−38,7</text>
        <text x="299.0" y="175.2" text-anchor="end" font-size="11" fill="#b3541e">−58,2</text>
        <line x1="52.0" y1="242.0" x2="560.0" y2="242.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="242.0" x2="52.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="52.0" y="259.0" text-anchor="middle">0°</text>
        <line x1="115.5" y1="242.0" x2="115.5" y2="246.0" stroke="#b8b5ae"/>
        <text x="115.5" y="259.0" text-anchor="middle">5°</text>
        <line x1="179.0" y1="242.0" x2="179.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="179.0" y="259.0" text-anchor="middle">10°</text>
        <line x1="242.5" y1="242.0" x2="242.5" y2="246.0" stroke="#b8b5ae"/>
        <text x="242.5" y="259.0" text-anchor="middle">15°</text>
        <line x1="306.0" y1="242.0" x2="306.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="306.0" y="259.0" text-anchor="middle">20°</text>
        <line x1="369.5" y1="242.0" x2="369.5" y2="246.0" stroke="#b8b5ae"/>
        <text x="369.5" y="259.0" text-anchor="middle">25°</text>
        <line x1="433.0" y1="242.0" x2="433.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="433.0" y="259.0" text-anchor="middle">30°</text>
        <line x1="496.5" y1="242.0" x2="496.5" y2="246.0" stroke="#b8b5ae"/>
        <text x="496.5" y="259.0" text-anchor="middle">35°</text>
        <line x1="560.0" y1="242.0" x2="560.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="560.0" y="259.0" text-anchor="middle">40°</text>
        <text x="306.0" y="278.0" text-anchor="middle">AM-PM: Phasendrehung der Endstufe bei kleiner Versorgungsspannung</text>
      </g>
    </svg>
  </div>
  <figcaption>AM-PM der Endstufe, ohne und mit Vorverzerrung.</figcaption>
</figure>

Der größte Fehler der Endstufe ist ihre **AM-PM**: Die Kapazitäten der MOSFETs
hängen von der Spannung ab, also dreht sich die Phase, wenn die Versorgung
sinkt. Abhilfe ist eine Vorverzerrung nach einem Modell, das sich das Gerät
über den eigenen Empfänger einmisst. Stimmt es auf 10 %, holt sie fast 20 dB
zurück. Ohne Selbstkalibrierung wird Polar also nicht sauber. Dazu kommt der
**Durchgriff**: Auch bei 0 V Versorgung kommt etwas vom Ansteuertakt am Ausgang
an, über die Kapazität zwischen Gate und Drain.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: IMD3 über dem Durchgriff der Endstufe bei 0 Volt Versorgung, von minus 60 bis minus 25 dB unter PEP. Ohne Korrektur steigt die IMD3 gleichmäßig von −65,8 auf −32,4 dBc, bei minus 40 dB sind es −47,3. Vorverzerrt liegt sie 10 bis 18 dB tiefer, bei minus 40 dB −64,5 dBc. Am unteren Rand markiert: der simulierte Durchgriff der Endstufe auf 80 Meter −51,6, 40 Meter −49,0, 20 Meter −44,7 und 10 Meter −42,1 dB.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="38.0" y="16.0">ohne Korrektur</text>
        <line x1="147.4" y1="12.0" x2="169.4" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="175.4" y="16.0">vorverzerrt, Modellfehler 10 %</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">IMD3 in dBc, tiefer ist besser</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">−80</text>
        <line x1="52.0" y1="220.0" x2="560.0" y2="220.0" stroke="#e8e5e0"/>
        <text x="45.0" y="224.0" text-anchor="end">−70</text>
        <line x1="52.0" y1="178.0" x2="560.0" y2="178.0" stroke="#e8e5e0"/>
        <text x="45.0" y="182.0" text-anchor="end">−60</text>
        <line x1="52.0" y1="136.0" x2="560.0" y2="136.0" stroke="#e8e5e0"/>
        <text x="45.0" y="140.0" text-anchor="end">−50</text>
        <line x1="52.0" y1="94.0" x2="560.0" y2="94.0" stroke="#e8e5e0"/>
        <text x="45.0" y="98.0" text-anchor="end">−40</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">−30</text>
        <line x1="65.7" y1="52.0" x2="65.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="134.4" y1="52.0" x2="134.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="203.0" y1="52.0" x2="203.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="271.7" y1="52.0" x2="271.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="340.3" y1="52.0" x2="340.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="409.0" y1="52.0" x2="409.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="477.6" y1="52.0" x2="477.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="546.3" y1="52.0" x2="546.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="181.1" y1="262.0" x2="181.1" y2="252.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="181.1" y="248.0" text-anchor="middle" font-size="11">80 m</text>
        <line x1="216.8" y1="262.0" x2="216.8" y2="252.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="216.8" y="248.0" text-anchor="middle" font-size="11">40 m</text>
        <line x1="275.8" y1="262.0" x2="275.8" y2="252.0" stroke="#333" stroke-width="2"/>
        <text x="275.8" y="248.0" text-anchor="middle" font-size="11">20 m</text>
        <line x1="311.5" y1="262.0" x2="311.5" y2="252.0" stroke="#b3541e" stroke-width="2"/>
        <text x="311.5" y="248.0" text-anchor="middle" font-size="11">10 m</text>
        <path d="M65.7 202.3L134.4 184.3L203.0 165.0L271.7 145.0L340.3 124.5L409.0 103.8L477.6 83.0L546.3 62.2" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="65.7" cy="202.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="134.4" cy="184.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="203.0" cy="165.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="271.7" cy="145.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="340.3" cy="124.5" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="409.0" cy="103.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="477.6" cy="83.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="546.3" cy="62.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M65.7 244.4L134.4 237.9L203.0 231.1L271.7 216.9L340.3 197.1L409.0 175.0L477.6 156.8L546.3 137.9" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="65.7" cy="244.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="134.4" cy="237.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="203.0" cy="231.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="271.7" cy="216.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="340.3" cy="197.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="409.0" cy="175.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="477.6" cy="156.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="546.3" cy="137.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="65.7" y1="262.0" x2="65.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="65.7" y="279.0" text-anchor="middle">−60</text>
        <line x1="134.4" y1="262.0" x2="134.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="134.4" y="279.0" text-anchor="middle">−55</text>
        <line x1="203.0" y1="262.0" x2="203.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="203.0" y="279.0" text-anchor="middle">−50</text>
        <line x1="271.7" y1="262.0" x2="271.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="271.7" y="279.0" text-anchor="middle">−45</text>
        <line x1="340.3" y1="262.0" x2="340.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="340.3" y="279.0" text-anchor="middle">−40</text>
        <line x1="409.0" y1="262.0" x2="409.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="409.0" y="279.0" text-anchor="middle">−35</text>
        <line x1="477.6" y1="262.0" x2="477.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="477.6" y="279.0" text-anchor="middle">−30</text>
        <line x1="546.3" y1="262.0" x2="546.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="546.3" y="279.0" text-anchor="middle">−25</text>
        <text x="306.0" y="298.0" text-anchor="middle">Durchgriff bei 0 V Versorgung in dB unter PEP</text>
      </g>
    </svg>
  </div>
  <figcaption>Durchgriff der Endstufe; unten der simulierte Wert je Band.</figcaption>
</figure>

Ohne Korrektur kosten 5 dB mehr Durchgriff knapp 5 dB IMD3, die Vorverzerrung
holt 10 bis 18 dB zurück. Die Schaltungssimulation der Endstufe ergab später
−52 dB auf 80 m bis −42 dB auf 10 m, unten markiert. Für den Zweiton reicht das,
bei echter Sprache wird der Durchgriff zum größten Fehler.

### Alles zusammen
{: #alles-zusammen}

Jeder Punkt ist ein kompletter Sender mit allen Fehlern gleichzeitig, mit
angenommenen Werten für die Endstufe und einer Laufzeitkalibrierung:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Punktdiagramm der IMD3 je Szenario: 12 kS/s ohne Kalibrierung minus 29,6 dBc; kalibriert (QMX-Klasse) minus 34,4; OSW polar mit nur 8 kS/s minus 34,1; OSW polar mit 16 kS/s, nullsynchron, minus 43,3; OSW hybrid grob kalibriert minus 43,9; gut kalibriert minus 51,4 dBc.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <circle cx="15.0" cy="12.0" r="4.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <text x="26.0" y="16.0">Vergleich: Si5351 wie im QMX</text>
        <circle cx="241.9" cy="12.0" r="4.0" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="252.9" y="16.0">OpenShortWave</text>
        <line x1="262.0" y1="40.0" x2="262.0" y2="256.0" stroke="#e8e5e0"/>
        <line x1="311.7" y1="40.0" x2="311.7" y2="256.0" stroke="#e8e5e0"/>
        <line x1="361.3" y1="40.0" x2="361.3" y2="256.0" stroke="#e8e5e0"/>
        <line x1="411.0" y1="40.0" x2="411.0" y2="256.0" stroke="#e8e5e0"/>
        <line x1="460.7" y1="40.0" x2="460.7" y2="256.0" stroke="#e8e5e0"/>
        <line x1="510.3" y1="40.0" x2="510.3" y2="256.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="40.0" x2="560.0" y2="256.0" stroke="#e8e5e0"/>
        <text x="10.0" y="62.0">12 kS/s, ohne Kalibrierung</text>
        <line x1="262.0" y1="58.0" x2="514.3" y2="58.0" stroke="#e8e5e0"/>
        <circle cx="514.3" cy="58.0" r="5.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <text x="524.3" y="62.0" font-size="11">−29,6</text>
        <text x="10.0" y="98.0">12 kS/s, kalibriert (QMX-Klasse)</text>
        <line x1="262.0" y1="94.0" x2="466.8" y2="94.0" stroke="#e8e5e0"/>
        <circle cx="466.8" cy="94.0" r="5.0" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <text x="476.8" y="98.0" font-size="11">−34,4</text>
        <text x="10.0" y="134.0">OSW polar, nur 8 kS/s (I²C 400 kHz)</text>
        <line x1="262.0" y1="130.0" x2="469.6" y2="130.0" stroke="#e8e5e0"/>
        <circle cx="469.6" cy="130.0" r="5.0" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="479.6" y="134.0" font-size="11">−34,1</text>
        <text x="10.0" y="170.0" font-weight="600" fill="#333">OSW polar, 16 kS/s, nullsynchron</text>
        <line x1="262.0" y1="166.0" x2="378.5" y2="166.0" stroke="#e8e5e0"/>
        <circle cx="378.5" cy="166.0" r="5.0" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="388.5" y="170.0" font-size="11">−43,3</text>
        <text x="10.0" y="206.0">OSW hybrid, grob kalibriert</text>
        <line x1="262.0" y1="202.0" x2="372.6" y2="202.0" stroke="#e8e5e0"/>
        <circle cx="372.6" cy="202.0" r="5.0" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="382.6" y="206.0" font-size="11">−43,9</text>
        <text x="10.0" y="242.0" font-weight="600" fill="#333">OSW hybrid, gut kalibriert</text>
        <line x1="262.0" y1="238.0" x2="297.5" y2="238.0" stroke="#e8e5e0"/>
        <circle cx="297.5" cy="238.0" r="5.0" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="307.5" y="242.0" font-size="11">−51,4</text>
        <line x1="262.0" y1="256.0" x2="560.0" y2="256.0" stroke="#b8b5ae"/>
        <line x1="262.0" y1="256.0" x2="262.0" y2="260.0" stroke="#b8b5ae"/>
        <text x="262.0" y="273.0" text-anchor="middle">−55</text>
        <line x1="311.7" y1="256.0" x2="311.7" y2="260.0" stroke="#b8b5ae"/>
        <text x="311.7" y="273.0" text-anchor="middle">−50</text>
        <line x1="361.3" y1="256.0" x2="361.3" y2="260.0" stroke="#b8b5ae"/>
        <text x="361.3" y="273.0" text-anchor="middle">−45</text>
        <line x1="411.0" y1="256.0" x2="411.0" y2="260.0" stroke="#b8b5ae"/>
        <text x="411.0" y="273.0" text-anchor="middle">−40</text>
        <line x1="460.7" y1="256.0" x2="460.7" y2="260.0" stroke="#b8b5ae"/>
        <text x="460.7" y="273.0" text-anchor="middle">−35</text>
        <line x1="510.3" y1="256.0" x2="510.3" y2="260.0" stroke="#b8b5ae"/>
        <text x="510.3" y="273.0" text-anchor="middle">−30</text>
        <line x1="560.0" y1="256.0" x2="560.0" y2="260.0" stroke="#b8b5ae"/>
        <text x="560.0" y="273.0" text-anchor="middle">−25</text>
        <text x="411.0" y="292.0" text-anchor="middle">IMD3 in dBc, weiter links ist besser</text>
      </g>
    </svg>
  </div>
  <figcaption>Alle Fehler zusammen; Endstufe mit angenommenen Werten.</figcaption>
</figure>

OpenShortWave polar (S3, 16 000 Updates, nullsynchron) liegt rund 9 dB besser
als die QMX-Klasse (S2), der gut kalibrierte Hybrid (S4) noch einmal 8 dB. Mit
I²C nach Datenblatt bleibt auch die eigene Firmware auf QMX-Niveau. S1 ist die
QMX-Klasse mit unkalibrierter Endstufe.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 338" role="img"
         aria-label="Zwei Spektren übereinander, Abstand vom Träger minus 10 bis plus 12,5 kHz. Oben die QMX-Klasse mit 12 000 Updates: Die Intermodulationslinien links und rechts der beiden Töne liegen bei etwa minus 30 bis minus 50 dBc. Unten OpenShortWave polar mit 16 000 Updates, nullsynchron: Die Linien liegen etwa 9 dB tiefer; um die Töne herum ein flacher Rauschsockel.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="24.0" font-weight="600" fill="#333">QMX-Klasse: 12 kS/s, kalibriert</text>
        <text x="560.0" y="24.0" text-anchor="end" font-weight="600" fill="#333">IMD3 −34 dBc</text>
        <line x1="52.0" y1="142.0" x2="560.0" y2="142.0" stroke="#e8e5e0"/>
        <text x="45.0" y="146.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="120.8" x2="560.0" y2="120.8" stroke="#e8e5e0"/>
        <text x="45.0" y="124.8" text-anchor="end">−80</text>
        <line x1="52.0" y1="99.6" x2="560.0" y2="99.6" stroke="#e8e5e0"/>
        <text x="45.0" y="103.6" text-anchor="end">−60</text>
        <line x1="52.0" y1="78.4" x2="560.0" y2="78.4" stroke="#e8e5e0"/>
        <text x="45.0" y="82.4" text-anchor="end">−40</text>
        <line x1="52.0" y1="57.2" x2="560.0" y2="57.2" stroke="#e8e5e0"/>
        <text x="45.0" y="61.2" text-anchor="end">−20</text>
        <line x1="52.0" y1="36.0" x2="560.0" y2="36.0" stroke="#e8e5e0"/>
        <text x="45.0" y="40.0" text-anchor="end">0</text>
        <path d="M54.2 142.0V141.8M58.5 142.0V81.9M84.7 142.0V81.4M89.1 142.0V133.8M100.0 142.0V141.1M110.9 142.0V83.5M115.2 142.0V135.5M126.1 142.0V139.4M132.7 142.0V139.7M137.0 142.0V91.3M158.8 142.0V139.2M163.2 142.0V86.8M189.4 142.0V77.8M215.5 142.0V73.0M219.9 142.0V139.0M241.7 142.0V70.2M267.8 142.0V68.2M294.0 142.0V36.3M320.2 142.0V35.8M346.3 142.0V73.3M372.5 142.0V78.1M398.7 142.0V88.0M424.8 142.0V79.8M451.0 142.0V74.8M455.3 142.0V138.9M477.2 142.0V72.6M481.5 142.0V141.0M503.3 142.0V72.1M525.1 142.0V138.7M529.5 142.0V72.9M540.4 142.0V141.2M551.3 142.0V137.6M555.6 142.0V74.9M557.8 142.0V141.1M560.0 142.0V139.5" stroke="#333" stroke-width="1.6" fill="none"/>
        <line x1="52.0" y1="142.0" x2="560.0" y2="142.0" stroke="#b8b5ae"/>
        <line x1="60.7" y1="142.0" x2="60.7" y2="146.0" stroke="#b8b5ae"/>
        <line x1="115.2" y1="142.0" x2="115.2" y2="146.0" stroke="#b8b5ae"/>
        <line x1="169.7" y1="142.0" x2="169.7" y2="146.0" stroke="#b8b5ae"/>
        <line x1="224.2" y1="142.0" x2="224.2" y2="146.0" stroke="#b8b5ae"/>
        <line x1="278.7" y1="142.0" x2="278.7" y2="146.0" stroke="#b8b5ae"/>
        <line x1="333.3" y1="142.0" x2="333.3" y2="146.0" stroke="#b8b5ae"/>
        <line x1="387.8" y1="142.0" x2="387.8" y2="146.0" stroke="#b8b5ae"/>
        <line x1="442.3" y1="142.0" x2="442.3" y2="146.0" stroke="#b8b5ae"/>
        <line x1="496.8" y1="142.0" x2="496.8" y2="146.0" stroke="#b8b5ae"/>
        <line x1="551.3" y1="142.0" x2="551.3" y2="146.0" stroke="#b8b5ae"/>
        <text x="10.0" y="172.0" font-weight="600" fill="#333">OSW polar: 16 kS/s, nullsynchron</text>
        <text x="560.0" y="172.0" text-anchor="end" font-weight="600" fill="#b3541e">IMD3 −43 dBc</text>
        <line x1="52.0" y1="290.0" x2="560.0" y2="290.0" stroke="#e8e5e0"/>
        <text x="45.0" y="294.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="268.8" x2="560.0" y2="268.8" stroke="#e8e5e0"/>
        <text x="45.0" y="272.8" text-anchor="end">−80</text>
        <line x1="52.0" y1="247.6" x2="560.0" y2="247.6" stroke="#e8e5e0"/>
        <text x="45.0" y="251.6" text-anchor="end">−60</text>
        <line x1="52.0" y1="226.4" x2="560.0" y2="226.4" stroke="#e8e5e0"/>
        <text x="45.0" y="230.4" text-anchor="end">−40</text>
        <line x1="52.0" y1="205.2" x2="560.0" y2="205.2" stroke="#e8e5e0"/>
        <text x="45.0" y="209.2" text-anchor="end">−20</text>
        <line x1="52.0" y1="184.0" x2="560.0" y2="184.0" stroke="#e8e5e0"/>
        <text x="45.0" y="188.0" text-anchor="end">0</text>
        <path d="M56.4 290.0V288.3M58.5 290.0V238.5M80.3 290.0V286.3M82.5 290.0V285.6M84.7 290.0V239.7M86.9 290.0V285.3M110.9 290.0V241.1M137.0 290.0V243.1M141.4 290.0V288.4M161.0 290.0V287.5M163.2 290.0V245.1M165.4 290.0V288.7M189.4 290.0V246.4M215.5 290.0V245.1M237.3 290.0V285.0M239.5 290.0V286.0M241.7 290.0V241.6M243.9 290.0V288.3M246.0 290.0V286.9M256.9 290.0V288.0M259.1 290.0V284.3M261.3 290.0V288.3M263.5 290.0V278.5M265.7 290.0V278.9M267.8 290.0V240.4M270.0 290.0V278.0M272.2 290.0V275.4M274.4 290.0V282.9M276.6 290.0V276.9M278.7 290.0V278.8M280.9 290.0V278.7M283.1 290.0V274.5M285.3 290.0V268.2M287.5 290.0V270.3M289.6 290.0V255.9M291.8 290.0V249.6M294.0 290.0V184.0M296.2 290.0V248.1M298.4 290.0V253.0M300.5 290.0V265.6M302.7 290.0V262.3M304.9 290.0V266.2M307.1 290.0V268.8M309.3 290.0V266.4M311.5 290.0V262.4M313.6 290.0V265.7M315.8 290.0V253.1M318.0 290.0V248.2M320.2 290.0V184.0M322.4 290.0V249.7M324.5 290.0V256.1M326.7 290.0V270.2M328.9 290.0V268.5M331.1 290.0V274.3M333.3 290.0V278.8M335.4 290.0V279.2M337.6 290.0V276.3M339.8 290.0V283.4M342.0 290.0V273.7M344.2 290.0V274.9M346.3 290.0V229.9M348.5 290.0V279.3M350.7 290.0V280.1M355.1 290.0V285.8M363.8 290.0V288.3M368.1 290.0V283.8M370.3 290.0V285.1M372.5 290.0V232.1M389.9 290.0V289.7M394.3 290.0V287.7M396.5 290.0V284.7M398.7 290.0V233.4M424.8 290.0V234.5M451.0 290.0V235.4M477.2 290.0V236.1M479.3 290.0V285.2M501.1 290.0V285.7M503.3 290.0V236.9M505.5 290.0V283.9M527.3 290.0V286.5M529.5 290.0V237.6M531.7 290.0V284.5M533.8 290.0V287.2M555.6 290.0V238.4" stroke="#b3541e" stroke-width="1.6" fill="none"/>
        <line x1="52.0" y1="290.0" x2="560.0" y2="290.0" stroke="#b8b5ae"/>
        <line x1="60.7" y1="290.0" x2="60.7" y2="294.0" stroke="#b8b5ae"/>
        <text x="60.7" y="307.0" text-anchor="middle">−10</text>
        <line x1="115.2" y1="290.0" x2="115.2" y2="294.0" stroke="#b8b5ae"/>
        <text x="115.2" y="307.0" text-anchor="middle">−7,5</text>
        <line x1="169.7" y1="290.0" x2="169.7" y2="294.0" stroke="#b8b5ae"/>
        <text x="169.7" y="307.0" text-anchor="middle">−5</text>
        <line x1="224.2" y1="290.0" x2="224.2" y2="294.0" stroke="#b8b5ae"/>
        <text x="224.2" y="307.0" text-anchor="middle">−2,5</text>
        <line x1="278.7" y1="290.0" x2="278.7" y2="294.0" stroke="#b8b5ae"/>
        <text x="278.7" y="307.0" text-anchor="middle">0</text>
        <line x1="333.3" y1="290.0" x2="333.3" y2="294.0" stroke="#b8b5ae"/>
        <text x="333.3" y="307.0" text-anchor="middle">2,5</text>
        <line x1="387.8" y1="290.0" x2="387.8" y2="294.0" stroke="#b8b5ae"/>
        <text x="387.8" y="307.0" text-anchor="middle">5</text>
        <line x1="442.3" y1="290.0" x2="442.3" y2="294.0" stroke="#b8b5ae"/>
        <text x="442.3" y="307.0" text-anchor="middle">7,5</text>
        <line x1="496.8" y1="290.0" x2="496.8" y2="294.0" stroke="#b8b5ae"/>
        <text x="496.8" y="307.0" text-anchor="middle">10</text>
        <line x1="551.3" y1="290.0" x2="551.3" y2="294.0" stroke="#b8b5ae"/>
        <text x="551.3" y="307.0" text-anchor="middle">12,5</text>
        <text x="306.0" y="326.0" text-anchor="middle">Abstand vom unterdrückten Träger in kHz</text>
        <text x="327.2" y="52.0" font-size="11">die beiden Töne</text>
      </g>
    </svg>
  </div>
  <figcaption>Zweiton-Spektren am Senderausgang: QMX-Klasse und OSW polar.</figcaption>
</figure>

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 338" role="img"
         aria-label="Zwei Spektren übereinander, Abstand vom Träger minus 10 bis plus 12,5 kHz, im Stil der Zweiton-Spektren weiter oben. Oben 12 000 Updates ohne Kalibrierung der Endstufe: IMD3 −30 dBc, die Intermodulationslinien links und rechts der Töne liegen zwischen minus 28 und minus 47 dBc. Unten der gut kalibrierte Hybrid: IMD3 −51 dBc, viele kleinere Linien zwischen minus 55 und minus 100 dBc, auch zwischen den Intermodulationslinien.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="24.0" font-weight="600" fill="#333">12 kS/s, Endstufe unkalibriert</text>
        <text x="560.0" y="24.0" text-anchor="end" font-weight="600" fill="#333">IMD3 −30 dBc</text>
        <line x1="52.0" y1="142.0" x2="560.0" y2="142.0" stroke="#e8e5e0"/>
        <text x="45.0" y="146.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="120.8" x2="560.0" y2="120.8" stroke="#e8e5e0"/>
        <text x="45.0" y="124.8" text-anchor="end">−80</text>
        <line x1="52.0" y1="99.6" x2="560.0" y2="99.6" stroke="#e8e5e0"/>
        <text x="45.0" y="103.6" text-anchor="end">−60</text>
        <line x1="52.0" y1="78.4" x2="560.0" y2="78.4" stroke="#e8e5e0"/>
        <text x="45.0" y="82.4" text-anchor="end">−40</text>
        <line x1="52.0" y1="57.2" x2="560.0" y2="57.2" stroke="#e8e5e0"/>
        <text x="45.0" y="61.2" text-anchor="end">−20</text>
        <line x1="52.0" y1="36.0" x2="560.0" y2="36.0" stroke="#e8e5e0"/>
        <text x="45.0" y="40.0" text-anchor="end">0</text>
        <path d="M52.0 142.0V141.0M58.5 142.0V72.5M65.1 142.0V142.0M67.3 142.0V140.3M84.7 142.0V71.0M93.4 142.0V140.9M95.6 142.0V139.5M100.0 142.0V139.8M102.1 142.0V141.9M104.3 142.0V141.6M110.9 142.0V69.9M137.0 142.0V69.1M163.2 142.0V68.6M189.4 142.0V68.6M215.5 142.0V69.2M241.7 142.0V70.0M267.8 142.0V66.4M294.0 142.0V35.7M320.2 142.0V36.3M346.3 142.0V70.4M372.5 142.0V69.4M398.7 142.0V71.0M407.4 142.0V142.0M424.8 142.0V72.6M451.0 142.0V74.2M459.7 142.0V136.6M461.9 142.0V139.2M477.2 142.0V76.2M483.7 142.0V138.2M485.9 142.0V139.1M503.3 142.0V78.5M514.2 142.0V139.3M516.4 142.0V141.1M518.6 142.0V135.5M522.9 142.0V141.9M529.5 142.0V81.5M538.2 142.0V139.8M546.9 142.0V140.0M553.5 142.0V140.1M555.6 142.0V85.3" stroke="#333" stroke-width="1.6" fill="none"/>
        <line x1="52.0" y1="142.0" x2="560.0" y2="142.0" stroke="#b8b5ae"/>
        <line x1="60.7" y1="142.0" x2="60.7" y2="146.0" stroke="#b8b5ae"/>
        <line x1="115.2" y1="142.0" x2="115.2" y2="146.0" stroke="#b8b5ae"/>
        <line x1="169.7" y1="142.0" x2="169.7" y2="146.0" stroke="#b8b5ae"/>
        <line x1="224.2" y1="142.0" x2="224.2" y2="146.0" stroke="#b8b5ae"/>
        <line x1="278.7" y1="142.0" x2="278.7" y2="146.0" stroke="#b8b5ae"/>
        <line x1="333.3" y1="142.0" x2="333.3" y2="146.0" stroke="#b8b5ae"/>
        <line x1="387.8" y1="142.0" x2="387.8" y2="146.0" stroke="#b8b5ae"/>
        <line x1="442.3" y1="142.0" x2="442.3" y2="146.0" stroke="#b8b5ae"/>
        <line x1="496.8" y1="142.0" x2="496.8" y2="146.0" stroke="#b8b5ae"/>
        <line x1="551.3" y1="142.0" x2="551.3" y2="146.0" stroke="#b8b5ae"/>
        <text x="10.0" y="172.0" font-weight="600" fill="#333">OSW hybrid: QSE und Begrenzer, gut kalibriert</text>
        <text x="560.0" y="172.0" text-anchor="end" font-weight="600" fill="#b3541e">IMD3 −51 dBc</text>
        <line x1="52.0" y1="290.0" x2="560.0" y2="290.0" stroke="#e8e5e0"/>
        <text x="45.0" y="294.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="268.8" x2="560.0" y2="268.8" stroke="#e8e5e0"/>
        <text x="45.0" y="272.8" text-anchor="end">−80</text>
        <line x1="52.0" y1="247.6" x2="560.0" y2="247.6" stroke="#e8e5e0"/>
        <text x="45.0" y="251.6" text-anchor="end">−60</text>
        <line x1="52.0" y1="226.4" x2="560.0" y2="226.4" stroke="#e8e5e0"/>
        <text x="45.0" y="230.4" text-anchor="end">−40</text>
        <line x1="52.0" y1="205.2" x2="560.0" y2="205.2" stroke="#e8e5e0"/>
        <text x="45.0" y="209.2" text-anchor="end">−20</text>
        <line x1="52.0" y1="184.0" x2="560.0" y2="184.0" stroke="#e8e5e0"/>
        <text x="45.0" y="188.0" text-anchor="end">0</text>
        <path d="M52.0 290.0V287.0M58.5 290.0V257.4M65.1 290.0V283.4M69.4 290.0V289.3M71.6 290.0V286.8M73.8 290.0V288.6M78.2 290.0V286.1M84.7 290.0V256.9M95.6 290.0V288.5M100.0 290.0V284.2M102.1 290.0V288.7M104.3 290.0V285.9M106.5 290.0V288.4M108.7 290.0V289.7M110.9 290.0V256.1M117.4 290.0V284.6M121.8 290.0V287.6M123.9 290.0V287.2M132.7 290.0V284.4M137.0 290.0V254.9M143.6 290.0V289.0M147.9 290.0V282.0M150.1 290.0V289.3M156.7 290.0V289.8M158.8 290.0V282.1M163.2 290.0V253.2M174.1 290.0V280.8M178.5 290.0V284.1M182.8 290.0V285.2M185.0 290.0V278.2M189.4 290.0V250.9M200.3 290.0V274.0M204.6 290.0V282.2M211.2 290.0V273.6M215.5 290.0V247.9M219.9 290.0V287.6M226.4 290.0V266.2M230.8 290.0V278.2M237.3 290.0V243.4M241.7 290.0V244.4M246.0 290.0V283.9M252.6 290.0V251.2M256.9 290.0V273.6M263.5 290.0V243.4M267.8 290.0V238.2M272.2 290.0V280.7M278.7 290.0V241.2M283.1 290.0V265.8M289.6 290.0V274.2M294.0 290.0V184.0M298.4 290.0V276.7M304.9 290.0V251.2M309.3 290.0V251.2M315.8 290.0V277.4M320.2 290.0V184.0M324.5 290.0V272.9M331.1 290.0V266.2M335.4 290.0V241.2M342.0 290.0V281.7M346.3 290.0V240.6M350.7 290.0V243.4M357.2 290.0V273.7M361.6 290.0V251.2M368.1 290.0V286.5M372.5 290.0V248.2M376.9 290.0V243.4M383.4 290.0V279.9M387.8 290.0V265.7M392.1 290.0V285.9M398.7 290.0V254.1M403.0 290.0V273.4M409.6 290.0V284.2M413.9 290.0V273.3M424.8 290.0V261.5M429.2 290.0V275.7M431.4 290.0V286.6M435.7 290.0V289.6M440.1 290.0V277.4M451.0 290.0V272.6M455.3 290.0V279.8M461.9 290.0V287.2M466.2 290.0V284.0M470.6 290.0V286.7M477.2 290.0V272.5M481.5 290.0V285.0M488.1 290.0V290.0M492.4 290.0V283.4M496.8 290.0V286.8M499.0 290.0V289.4M503.3 290.0V267.4M507.7 290.0V287.1M509.9 290.0V284.7M516.4 290.0V289.8M518.6 290.0V289.1M529.5 290.0V264.6M533.8 290.0V287.3M536.0 290.0V287.7M540.4 290.0V286.1M549.1 290.0V282.8M555.6 290.0V262.8M557.8 290.0V288.7M560.0 290.0V287.2" stroke="#b3541e" stroke-width="1.6" fill="none"/>
        <line x1="52.0" y1="290.0" x2="560.0" y2="290.0" stroke="#b8b5ae"/>
        <line x1="60.7" y1="290.0" x2="60.7" y2="294.0" stroke="#b8b5ae"/>
        <text x="60.7" y="307.0" text-anchor="middle">−10</text>
        <line x1="115.2" y1="290.0" x2="115.2" y2="294.0" stroke="#b8b5ae"/>
        <text x="115.2" y="307.0" text-anchor="middle">−7,5</text>
        <line x1="169.7" y1="290.0" x2="169.7" y2="294.0" stroke="#b8b5ae"/>
        <text x="169.7" y="307.0" text-anchor="middle">−5</text>
        <line x1="224.2" y1="290.0" x2="224.2" y2="294.0" stroke="#b8b5ae"/>
        <text x="224.2" y="307.0" text-anchor="middle">−2,5</text>
        <line x1="278.7" y1="290.0" x2="278.7" y2="294.0" stroke="#b8b5ae"/>
        <text x="278.7" y="307.0" text-anchor="middle">0</text>
        <line x1="333.3" y1="290.0" x2="333.3" y2="294.0" stroke="#b8b5ae"/>
        <text x="333.3" y="307.0" text-anchor="middle">2,5</text>
        <line x1="387.8" y1="290.0" x2="387.8" y2="294.0" stroke="#b8b5ae"/>
        <text x="387.8" y="307.0" text-anchor="middle">5</text>
        <line x1="442.3" y1="290.0" x2="442.3" y2="294.0" stroke="#b8b5ae"/>
        <text x="442.3" y="307.0" text-anchor="middle">7,5</text>
        <line x1="496.8" y1="290.0" x2="496.8" y2="294.0" stroke="#b8b5ae"/>
        <text x="496.8" y="307.0" text-anchor="middle">10</text>
        <line x1="551.3" y1="290.0" x2="551.3" y2="294.0" stroke="#b8b5ae"/>
        <text x="551.3" y="307.0" text-anchor="middle">12,5</text>
        <text x="306.0" y="326.0" text-anchor="middle">Abstand vom unterdrückten Träger in kHz</text>
      </g>
    </svg>
  </div>
  <figcaption>Die übrigen Zweiton-Spektren: unkalibriert und Hybrid.</figcaption>
</figure>

Die beiden hohen Linien sind die Töne, alles daneben ist Verzerrung im Abstand
der Töne, 1200 Hz. Der flache Sockel um die Töne von S3 kommt vom verbleibenden
Zeitfehler der Updates. Ohne Kalibrierung liegen die Linien zwischen −28 und
−47 dBc und fallen nach außen kaum ab. Der Hybrid hat viel kleinere Linien,
dafür mehr davon: das Spiegelbild der Töne links vom Träger bei etwa −56 dBc
und Mischprodukte, die der Begrenzer aus Spiegel, Trägerrest und Tönen macht.
Beim Weg über den Si5351 gibt es beides nicht.

Mit dem sprachähnlichen Signal zeigen die Spektren die Leistung in Schritten
von 100 Hz. Hinterlegt ist der eigene Kanal, alles daneben stört andere:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 344" role="img"
         aria-label="Spektren mit dem sprachähnlichen Signal von minus 15 bis plus 18 kHz um den unterdrückten Träger, für vier Varianten. Im eigenen Kanal von 0 bis 3 kHz liegen alle bei 0 dB. Daneben fallen die drei Si5351-Varianten nur langsam ab: 12 000 Updates ohne Kalibrierung und die QMX-Klasse liegen 10 kHz neben dem Träger bei etwa −45 dB, OSW polar bei −51 dB. Der Hybrid fällt am schnellsten, auf −72 dB bei 10 kHz und etwa minus 80 dB am Rand. Dafür zeigt nur er links vom Träger ein Gegenseitenband bei etwa minus 55 dB.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">S1: 12 kS/s, unkalibriert</text>
        <line x1="216.0" y1="12.0" x2="238.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="244.0" y="16.0">S2: QMX-Klasse</text>
        <line x1="10.0" y1="30.0" x2="32.0" y2="30.0" stroke="#333" stroke-width="2"/>
        <text x="38.0" y="34.0">S3: OSW polar, 16 kS/s</text>
        <line x1="197.3" y1="30.0" x2="219.3" y2="30.0" stroke="#b3541e" stroke-width="2"/>
        <text x="225.3" y="34.0">S4: OSW hybrid</text>
        <text x="10.0" y="60.0" font-weight="600" fill="#333">Leistung je 100 Hz in dB, bezogen auf den eigenen Kanal</text>
        <rect x="282.9" y="70.0" width="46.2" height="218.0" fill="#f6e6da"/>
        <line x1="52.0" y1="288.0" x2="560.0" y2="288.0" stroke="#e8e5e0"/>
        <text x="45.0" y="292.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="246.5" x2="560.0" y2="246.5" stroke="#e8e5e0"/>
        <text x="45.0" y="250.5" text-anchor="end">−80</text>
        <line x1="52.0" y1="205.0" x2="560.0" y2="205.0" stroke="#e8e5e0"/>
        <text x="45.0" y="209.0" text-anchor="end">−60</text>
        <line x1="52.0" y1="163.4" x2="560.0" y2="163.4" stroke="#e8e5e0"/>
        <text x="45.0" y="167.4" text-anchor="end">−40</text>
        <line x1="52.0" y1="121.9" x2="560.0" y2="121.9" stroke="#e8e5e0"/>
        <text x="45.0" y="125.9" text-anchor="end">−20</text>
        <line x1="52.0" y1="80.4" x2="560.0" y2="80.4" stroke="#e8e5e0"/>
        <text x="45.0" y="84.4" text-anchor="end">0</text>
        <line x1="52.0" y1="70.0" x2="52.0" y2="288.0" stroke="#e8e5e0"/>
        <line x1="129.0" y1="70.0" x2="129.0" y2="288.0" stroke="#e8e5e0"/>
        <line x1="205.9" y1="70.0" x2="205.9" y2="288.0" stroke="#e8e5e0"/>
        <line x1="282.9" y1="70.0" x2="282.9" y2="288.0" stroke="#e8e5e0"/>
        <line x1="359.9" y1="70.0" x2="359.9" y2="288.0" stroke="#e8e5e0"/>
        <line x1="436.8" y1="70.0" x2="436.8" y2="288.0" stroke="#e8e5e0"/>
        <line x1="513.8" y1="70.0" x2="513.8" y2="288.0" stroke="#e8e5e0"/>
        <text x="306.0" y="279.7" text-anchor="middle" font-size="11">eigener Kanal</text>
        <path d="M52.8 187.9L54.3 187.5L55.8 186.8L57.4 186.6L58.9 187.3L60.5 187.7L62.0 186.9L63.5 183.9L65.1 187.5L66.6 185.1L68.2 184.7L69.7 187.1L71.2 184.9L72.8 183.6L74.3 181.2L75.9 186.0L77.4 183.8L78.9 185.3L80.5 189.4L82.0 185.8L83.6 182.3L85.1 185.0L86.6 184.1L88.2 181.2L89.7 182.1L91.3 181.8L92.8 181.3L94.3 180.9L95.9 182.9L97.4 180.8L99.0 180.6L100.5 180.2L102.0 180.9L103.6 180.1L105.1 176.9L106.6 178.6L108.2 182.6L109.7 175.9L111.3 177.2L112.8 178.2L114.3 176.8L115.9 177.6L117.4 174.9L119.0 172.5L120.5 175.2L122.0 175.3L123.6 172.8L125.1 172.4L126.7 170.5L128.2 172.8L129.7 169.9L131.3 172.1L132.8 170.8L134.4 173.9L135.9 172.2L137.4 168.2L139.0 168.2L140.5 174.6L142.1 176.6L143.6 175.4L145.1 176.0L146.7 172.1L148.2 174.0L149.8 170.6L151.3 173.1L152.8 169.5L154.4 170.0L155.9 168.1L157.4 172.6L159.0 168.2L160.5 170.1L162.1 172.5L163.6 169.1L165.1 170.3L166.7 171.7L168.2 171.8L169.8 170.5L171.3 167.9L172.8 169.2L174.4 169.0L175.9 168.4L177.5 170.4L179.0 167.4L180.5 166.2L182.1 168.8L183.6 169.0L185.2 169.7L186.7 169.8L188.2 170.3L189.8 168.2L191.3 168.5L192.9 169.0L194.4 167.4L195.9 168.7L197.5 168.1L199.0 166.9L200.6 165.0L202.1 168.0L203.6 167.4L205.2 164.2L206.7 167.0L208.2 167.1L209.8 168.3L211.3 165.1L212.9 169.0L214.4 169.3L215.9 164.4L217.5 168.5L219.0 166.1L220.6 167.5L222.1 167.1L223.6 166.4L225.2 163.0L226.7 163.5L228.3 164.9L229.8 165.1L231.3 163.3L232.9 165.7L234.4 165.1L236.0 162.9L237.5 168.4L239.0 165.8L240.6 164.0L242.1 164.5L243.7 166.0L245.2 163.7L246.7 158.4L248.3 163.5L249.8 162.3L251.4 159.4L252.9 162.7L254.4 160.8L256.0 162.5L257.5 161.3L259.0 160.1L260.6 160.4L262.1 156.4L263.7 158.8L265.2 156.3L266.7 152.0L268.3 151.1L269.8 151.9L271.4 151.9L272.9 149.7L274.4 150.3L276.0 148.5L277.5 148.1L279.1 147.8L280.6 144.5L282.1 141.5L283.7 141.5L285.2 145.9L286.8 140.5L288.3 81.9L289.8 79.5L291.4 80.8L292.9 80.9L294.5 76.8L296.0 84.3L297.5 81.6L299.1 77.4L300.6 82.1L302.2 81.2L303.7 78.5L305.2 81.1L306.8 81.4L308.3 81.9L309.8 81.8L311.4 82.0L312.9 78.8L314.5 79.8L316.0 81.9L317.5 82.9L319.1 80.0L320.6 82.5L322.2 78.6L323.7 76.7L325.2 113.7L326.8 136.7L328.3 142.7L329.9 140.5L331.4 137.5L332.9 138.7L334.5 140.3L336.0 142.1L337.6 139.6L339.1 144.1L340.6 140.9L342.2 146.5L343.7 144.1L345.3 145.0L346.8 148.2L348.3 149.1L349.9 149.0L351.4 151.7L353.0 154.0L354.5 153.3L356.0 153.6L357.6 152.7L359.1 153.5L360.6 154.7L362.2 158.2L363.7 153.8L365.3 155.6L366.8 158.1L368.3 157.9L369.9 159.2L371.4 161.6L373.0 157.9L374.5 158.7L376.0 162.0L377.6 161.6L379.1 160.5L380.7 161.3L382.2 159.7L383.7 165.5L385.3 164.2L386.8 163.4L388.4 165.8L389.9 166.1L391.4 165.2L393.0 165.6L394.5 165.9L396.1 168.1L397.6 167.4L399.1 164.4L400.7 162.9L402.2 166.8L403.8 165.9L405.3 166.4L406.8 169.5L408.4 168.3L409.9 166.5L411.4 167.5L413.0 165.8L414.5 169.4L416.1 169.5L417.6 172.2L419.1 170.1L420.7 168.6L422.2 172.2L423.8 169.8L425.3 168.6L426.8 167.7L428.4 169.8L429.9 172.4L431.5 167.6L433.0 174.1L434.5 172.4L436.1 170.6L437.6 173.6L439.2 171.3L440.7 174.3L442.2 171.7L443.8 172.8L445.3 172.2L446.9 172.4L448.4 174.2L449.9 172.7L451.5 170.8L453.0 172.6L454.6 171.7L456.1 173.0L457.6 175.0L459.2 170.4L460.7 173.7L462.2 172.4L463.8 173.9L465.3 178.6L466.9 172.5L468.4 176.6L469.9 176.5L471.5 174.3L473.0 173.6L474.6 176.5L476.1 175.5L477.6 171.1L479.2 178.1L480.7 174.7L482.3 173.8L483.8 172.0L485.3 176.4L486.9 174.7L488.4 173.7L490.0 174.7L491.5 181.5L493.0 179.1L494.6 180.1L496.1 177.9L497.7 181.7L499.2 179.4L500.7 183.6L502.3 179.8L503.8 181.7L505.4 184.1L506.9 180.0L508.4 177.3L510.0 189.8L511.5 190.0L513.0 192.1L514.6 194.3L516.1 190.1L517.7 190.0L519.2 193.6L520.7 192.5L522.3 194.2L523.8 194.6L525.4 190.8L526.9 193.1L528.4 192.0L530.0 193.7L531.5 193.0L533.1 195.5L534.6 192.9L536.1 193.6L537.7 194.9L539.2 193.2L540.8 194.3L542.3 194.8L543.8 195.0L545.4 199.0L546.9 198.9L548.5 198.4L550.0 197.1L551.5 198.2L553.1 196.7L554.6 196.3L556.2 195.7L557.7 194.7L559.2 198.1" fill="none" stroke="#8a8a85" stroke-width="1.4" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.8 187.8L54.3 187.7L55.8 185.3L57.4 187.0L58.9 187.7L60.5 185.1L62.0 188.9L63.5 184.6L65.1 186.6L66.6 184.0L68.2 186.0L69.7 187.7L71.2 183.2L72.8 182.6L74.3 184.2L75.9 184.5L77.4 183.9L78.9 183.8L80.5 186.7L82.0 185.6L83.6 183.5L85.1 181.2L86.6 184.0L88.2 182.6L89.7 182.9L91.3 181.4L92.8 181.1L94.3 183.4L95.9 179.7L97.4 181.9L99.0 181.3L100.5 180.5L102.0 178.9L103.6 181.5L105.1 177.0L106.6 179.4L108.2 181.9L109.7 177.0L111.3 176.4L112.8 176.7L114.3 176.9L115.9 177.3L117.4 173.3L119.0 173.7L120.5 174.5L122.0 173.8L123.6 175.7L125.1 173.2L126.7 169.2L128.2 171.8L129.7 171.3L131.3 171.8L132.8 169.5L134.4 172.1L135.9 171.9L137.4 167.1L139.0 167.3L140.5 175.6L142.1 177.0L143.6 174.7L145.1 174.1L146.7 172.0L148.2 170.5L149.8 170.4L151.3 173.2L152.8 169.2L154.4 168.1L155.9 168.1L157.4 172.9L159.0 168.8L160.5 172.4L162.1 170.1L163.6 167.3L165.1 169.7L166.7 171.8L168.2 170.8L169.8 168.9L171.3 166.1L172.8 168.1L174.4 168.1L175.9 171.7L177.5 167.7L179.0 167.9L180.5 166.6L182.1 169.0L183.6 167.5L185.2 168.7L186.7 170.9L188.2 167.3L189.8 168.0L191.3 167.3L192.9 168.6L194.4 167.2L195.9 168.9L197.5 169.0L199.0 166.2L200.6 165.4L202.1 168.2L203.6 167.4L205.2 165.3L206.7 168.3L208.2 166.2L209.8 168.2L211.3 165.5L212.9 166.4L214.4 170.1L215.9 164.6L217.5 166.1L219.0 167.7L220.6 168.3L222.1 167.6L223.6 166.6L225.2 162.4L226.7 166.8L228.3 165.3L229.8 165.5L231.3 166.9L232.9 169.0L234.4 164.7L236.0 164.6L237.5 168.1L239.0 164.3L240.6 164.8L242.1 163.2L243.7 167.6L245.2 166.6L246.7 163.1L248.3 165.0L249.8 165.2L251.4 164.9L252.9 165.1L254.4 165.5L256.0 168.6L257.5 163.1L259.0 167.1L260.6 163.6L262.1 164.5L263.7 164.2L265.2 162.8L266.7 162.5L268.3 161.4L269.8 162.3L271.4 161.3L272.9 163.4L274.4 159.0L276.0 163.4L277.5 159.9L279.1 161.0L280.6 162.0L282.1 160.8L283.7 161.4L285.2 160.8L286.8 159.9L288.3 81.8L289.8 79.7L291.4 80.9L292.9 80.9L294.5 76.8L296.0 84.3L297.5 81.6L299.1 77.4L300.6 82.3L302.2 81.2L303.7 78.4L305.2 81.1L306.8 81.3L308.3 82.1L309.8 81.8L311.4 81.9L312.9 78.7L314.5 79.7L316.0 81.9L317.5 82.7L319.1 79.9L320.6 82.7L322.2 78.5L323.7 76.7L325.2 114.3L326.8 163.6L328.3 164.9L329.9 162.8L331.4 157.8L332.9 160.8L334.5 160.5L336.0 157.5L337.6 158.4L339.1 158.9L340.6 158.7L342.2 162.1L343.7 159.6L345.3 161.8L346.8 162.4L348.3 160.2L349.9 160.8L351.4 161.9L353.0 164.6L354.5 160.1L356.0 162.5L357.6 161.9L359.1 163.2L360.6 165.5L362.2 163.2L363.7 164.7L365.3 162.5L366.8 163.0L368.3 164.9L369.9 164.9L371.4 168.0L373.0 163.7L374.5 164.5L376.0 167.0L377.6 165.3L379.1 164.7L380.7 166.4L382.2 165.5L383.7 167.9L385.3 166.6L386.8 167.4L388.4 168.2L389.9 167.3L391.4 167.2L393.0 167.3L394.5 169.6L396.1 168.5L397.6 166.1L399.1 169.6L400.7 166.0L402.2 168.5L403.8 169.3L405.3 169.0L406.8 171.6L408.4 170.1L409.9 167.6L411.4 169.1L413.0 168.2L414.5 169.6L416.1 171.3L417.6 173.7L419.1 170.8L420.7 170.2L422.2 172.8L423.8 170.0L425.3 171.2L426.8 168.5L428.4 170.1L429.9 173.7L431.5 168.8L433.0 172.5L434.5 174.3L436.1 173.8L437.6 172.5L439.2 172.0L440.7 177.2L442.2 171.2L443.8 174.5L445.3 172.3L446.9 173.9L448.4 174.8L449.9 173.6L451.5 173.3L453.0 173.6L454.6 173.9L456.1 174.2L457.6 175.0L459.2 170.3L460.7 174.8L462.2 173.3L463.8 173.9L465.3 178.0L466.9 175.7L468.4 175.8L469.9 176.3L471.5 176.1L473.0 174.3L474.6 174.9L476.1 176.4L477.6 172.6L479.2 179.1L480.7 174.8L482.3 175.6L483.8 172.4L485.3 176.4L486.9 175.6L488.4 175.2L490.0 175.7L491.5 182.3L493.0 180.5L494.6 179.6L496.1 178.5L497.7 181.8L499.2 180.1L500.7 182.9L502.3 180.0L503.8 182.9L505.4 182.0L506.9 180.4L508.4 177.8L510.0 192.7L511.5 191.8L513.0 193.1L514.6 193.1L516.1 188.8L517.7 192.1L519.2 191.5L520.7 191.5L522.3 194.1L523.8 194.7L525.4 193.8L526.9 194.9L528.4 192.8L530.0 194.2L531.5 194.7L533.1 195.1L534.6 191.5L536.1 193.5L537.7 195.1L539.2 195.2L540.8 194.7L542.3 194.3L543.8 195.5L545.4 198.4L546.9 198.6L548.5 198.4L550.0 197.9L551.5 196.7L553.1 197.3L554.6 194.9L556.2 196.6L557.7 195.0L559.2 198.6" fill="none" stroke="#8a8a85" stroke-width="1.4" stroke-linejoin="round"/>
        <path d="M52.8 197.9L54.3 190.3L55.8 196.3L57.4 195.6L58.9 189.9L60.5 189.9L62.0 190.5L63.5 190.4L65.1 192.6L66.6 187.2L68.2 188.8L69.7 189.6L71.2 191.5L72.8 187.1L74.3 186.1L75.9 186.9L77.4 185.4L78.9 188.4L80.5 190.6L82.0 186.4L83.6 191.0L85.1 186.9L86.6 192.8L88.2 187.7L89.7 187.2L91.3 187.6L92.8 188.5L94.3 188.3L95.9 186.1L97.4 187.9L99.0 195.8L100.5 189.9L102.0 188.7L103.6 190.6L105.1 191.4L106.6 189.8L108.2 190.5L109.7 187.8L111.3 188.8L112.8 193.6L114.3 188.8L115.9 192.1L117.4 193.6L119.0 193.1L120.5 191.7L122.0 192.3L123.6 194.1L125.1 192.8L126.7 189.4L128.2 190.4L129.7 189.4L131.3 189.7L132.8 192.2L134.4 192.0L135.9 192.6L137.4 189.7L139.0 194.2L140.5 191.5L142.1 191.6L143.6 188.4L145.1 193.7L146.7 188.4L148.2 191.6L149.8 193.3L151.3 193.3L152.8 189.6L154.4 187.8L155.9 189.9L157.4 189.0L159.0 188.6L160.5 189.9L162.1 189.0L163.6 191.9L165.1 191.2L166.7 192.5L168.2 190.3L169.8 191.9L171.3 187.3L172.8 192.8L174.4 188.6L175.9 190.8L177.5 188.3L179.0 186.8L180.5 187.5L182.1 184.8L183.6 187.5L185.2 186.5L186.7 187.5L188.2 189.5L189.8 189.5L191.3 186.1L192.9 190.1L194.4 189.8L195.9 189.9L197.5 187.1L199.0 188.5L200.6 186.5L202.1 184.8L203.6 187.1L205.2 184.9L206.7 184.9L208.2 184.3L209.8 182.2L211.3 185.9L212.9 187.0L214.4 187.9L215.9 186.7L217.5 182.2L219.0 184.0L220.6 184.2L222.1 182.6L223.6 185.1L225.2 182.6L226.7 184.5L228.3 182.3L229.8 188.9L231.3 185.8L232.9 186.7L234.4 184.1L236.0 181.8L237.5 183.9L239.0 180.1L240.6 183.2L242.1 181.7L243.7 181.8L245.2 181.5L246.7 179.4L248.3 182.7L249.8 180.4L251.4 184.1L252.9 180.9L254.4 180.7L256.0 183.1L257.5 181.1L259.0 180.1L260.6 181.5L262.1 177.4L263.7 177.3L265.2 175.8L266.7 176.0L268.3 174.3L269.8 178.1L271.4 173.1L272.9 174.6L274.4 172.6L276.0 176.2L277.5 175.8L279.1 174.3L280.6 173.2L282.1 173.2L283.7 174.4L285.2 174.1L286.8 172.9L288.3 81.8L289.8 79.7L291.4 80.9L292.9 80.9L294.5 76.8L296.0 84.3L297.5 81.6L299.1 77.5L300.6 82.3L302.2 81.2L303.7 78.5L305.2 81.2L306.8 81.3L308.3 82.0L309.8 81.8L311.4 81.9L312.9 78.7L314.5 79.8L316.0 81.9L317.5 82.7L319.1 79.9L320.6 82.6L322.2 78.4L323.7 76.6L325.2 114.3L326.8 168.1L328.3 172.3L329.9 173.4L331.4 166.0L332.9 168.0L334.5 170.1L336.0 168.1L337.6 169.3L339.1 171.1L340.6 168.7L342.2 173.6L343.7 168.8L345.3 171.9L346.8 173.9L348.3 172.4L349.9 171.9L351.4 172.9L353.0 173.6L354.5 172.6L356.0 174.8L357.6 173.8L359.1 175.6L360.6 175.6L362.2 178.0L363.7 177.1L365.3 175.6L366.8 177.1L368.3 177.5L369.9 177.2L371.4 181.5L373.0 176.2L374.5 175.6L376.0 179.2L377.6 179.0L379.1 177.8L380.7 179.2L382.2 178.8L383.7 181.4L385.3 183.7L386.8 181.2L388.4 182.7L389.9 182.1L391.4 180.3L393.0 178.1L394.5 180.6L396.1 181.6L397.6 180.4L399.1 179.7L400.7 178.8L402.2 181.3L403.8 182.0L405.3 180.7L406.8 184.6L408.4 185.5L409.9 181.5L411.4 184.2L413.0 184.0L414.5 185.2L416.1 185.3L417.6 186.1L419.1 185.9L420.7 186.5L422.2 185.6L423.8 186.7L425.3 185.2L426.8 185.6L428.4 184.7L429.9 185.3L431.5 183.0L433.0 186.8L434.5 187.0L436.1 185.9L437.6 187.1L439.2 189.3L440.7 186.6L442.2 190.8L443.8 187.9L445.3 191.5L446.9 188.7L448.4 188.7L449.9 192.2L451.5 187.7L453.0 189.1L454.6 190.4L456.1 193.7L457.6 190.3L459.2 188.9L460.7 190.9L462.2 187.3L463.8 190.9L465.3 192.1L466.9 190.1L468.4 188.9L469.9 193.4L471.5 191.9L473.0 193.1L474.6 191.8L476.1 194.8L477.6 191.5L479.2 193.4L480.7 196.4L482.3 189.5L483.8 191.4L485.3 193.4L486.9 192.8L488.4 191.8L490.0 194.6L491.5 194.2L493.0 191.8L494.6 191.5L496.1 196.9L497.7 191.4L499.2 192.3L500.7 193.3L502.3 194.3L503.8 190.9L505.4 192.3L506.9 192.2L508.4 189.6L510.0 191.3L511.5 192.5L513.0 191.9L514.6 193.4L516.1 194.1L517.7 191.0L519.2 194.0L520.7 189.7L522.3 188.5L523.8 189.5L525.4 189.4L526.9 188.2L528.4 189.3L530.0 189.4L531.5 190.1L533.1 190.1L534.6 188.3L536.1 188.5L537.7 190.6L539.2 189.5L540.8 188.9L542.3 188.9L543.8 188.6L545.4 192.0L546.9 192.3L548.5 191.6L550.0 192.7L551.5 195.5L553.1 196.4L554.6 195.1L556.2 193.1L557.7 192.9L559.2 196.6" fill="none" stroke="#333" stroke-width="1.4" stroke-linejoin="round"/>
        <path d="M52.8 243.1L54.3 239.4L55.8 239.7L57.4 242.2L58.9 244.4L60.5 244.4L62.0 243.1L63.5 243.1L65.1 245.6L66.6 240.1L68.2 241.9L69.7 242.2L71.2 240.9L72.8 243.2L74.3 243.1L75.9 244.7L77.4 245.1L78.9 243.3L80.5 241.6L82.0 246.9L83.6 243.1L85.1 242.6L86.6 244.6L88.2 244.9L89.7 243.2L91.3 245.3L92.8 245.3L94.3 240.7L95.9 244.4L97.4 246.9L99.0 245.4L100.5 241.6L102.0 245.8L103.6 246.2L105.1 241.9L106.6 241.6L108.2 243.2L109.7 241.4L111.3 243.8L112.8 242.3L114.3 242.9L115.9 242.8L117.4 247.2L119.0 241.4L120.5 244.0L122.0 243.7L123.6 243.3L125.1 246.8L126.7 244.8L128.2 242.5L129.7 243.7L131.3 242.7L132.8 244.2L134.4 245.2L135.9 247.2L137.4 241.9L139.0 246.5L140.5 245.6L142.1 245.8L143.6 241.0L145.1 245.8L146.7 243.6L148.2 243.7L149.8 244.4L151.3 244.6L152.8 243.8L154.4 244.8L155.9 242.7L157.4 243.1L159.0 241.3L160.5 243.8L162.1 244.9L163.6 244.2L165.1 244.2L166.7 242.1L168.2 241.3L169.8 246.7L171.3 241.6L172.8 242.6L174.4 246.2L175.9 241.2L177.5 245.9L179.0 243.6L180.5 242.9L182.1 241.9L183.6 239.0L185.2 240.0L186.7 244.6L188.2 239.2L189.8 242.4L191.3 240.5L192.9 241.1L194.4 241.0L195.9 239.3L197.5 236.7L199.0 236.3L200.6 236.8L202.1 236.2L203.6 235.8L205.2 234.1L206.7 235.1L208.2 231.0L209.8 234.0L211.3 230.6L212.9 230.7L214.4 234.9L215.9 228.8L217.5 227.3L219.0 228.1L220.6 229.9L222.1 228.2L223.6 225.9L225.2 225.0L226.7 226.0L228.3 223.1L229.8 224.7L231.3 220.9L232.9 217.3L234.4 218.2L236.0 219.0L237.5 218.0L239.0 216.9L240.6 215.2L242.1 193.0L243.7 193.7L245.2 195.6L246.7 194.6L248.3 197.2L249.8 196.1L251.4 192.1L252.9 193.6L254.4 199.4L256.0 196.1L257.5 195.3L259.0 193.6L260.6 191.6L262.1 187.7L263.7 192.6L265.2 191.9L266.7 185.0L268.3 187.6L269.8 190.0L271.4 185.7L272.9 183.6L274.4 187.1L276.0 183.7L277.5 185.0L279.1 188.9L280.6 185.6L282.1 181.3L283.7 166.9L285.2 183.8L286.8 181.5L288.3 81.7L289.8 79.6L291.4 80.8L292.9 80.8L294.5 76.8L296.0 84.3L297.5 81.7L299.1 77.5L300.6 82.3L302.2 81.2L303.7 78.5L305.2 81.2L306.8 81.4L308.3 82.1L309.8 81.8L311.4 82.0L312.9 78.7L314.5 79.8L316.0 81.9L317.5 82.8L319.1 79.9L320.6 82.5L322.2 78.4L323.7 76.5L325.2 114.1L326.8 177.9L328.3 183.6L329.9 181.4L331.4 177.3L332.9 180.7L334.5 181.1L336.0 179.3L337.6 179.1L339.1 182.5L340.6 181.9L342.2 187.2L343.7 184.3L345.3 184.5L346.8 186.1L348.3 190.5L349.9 186.4L351.4 187.8L353.0 192.3L354.5 189.0L356.0 190.2L357.6 194.1L359.1 189.9L360.6 193.2L362.2 194.7L363.7 194.7L365.3 193.1L366.8 198.4L368.3 195.5L369.9 199.3L371.4 201.4L373.0 199.3L374.5 200.4L376.0 201.4L377.6 202.1L379.1 203.2L380.7 205.7L382.2 204.1L383.7 209.6L385.3 208.0L386.8 205.9L388.4 205.5L389.9 206.5L391.4 207.5L393.0 209.4L394.5 210.6L396.1 212.9L397.6 212.0L399.1 213.8L400.7 216.9L402.2 216.6L403.8 218.3L405.3 217.3L406.8 218.3L408.4 222.0L409.9 219.1L411.4 220.0L413.0 217.8L414.5 224.0L416.1 222.4L417.6 224.3L419.1 222.6L420.7 226.0L422.2 229.3L423.8 227.3L425.3 226.1L426.8 229.5L428.4 227.5L429.9 227.4L431.5 227.4L433.0 228.8L434.5 229.0L436.1 229.1L437.6 229.2L439.2 229.6L440.7 233.7L442.2 228.0L443.8 233.2L445.3 235.2L446.9 233.0L448.4 232.6L449.9 236.2L451.5 232.3L453.0 235.1L454.6 231.9L456.1 237.1L457.6 230.9L459.2 234.0L460.7 237.7L462.2 235.5L463.8 236.8L465.3 235.1L466.9 235.9L468.4 234.5L469.9 237.9L471.5 236.8L473.0 237.9L474.6 238.1L476.1 237.7L477.6 239.0L479.2 236.0L480.7 236.2L482.3 234.9L483.8 235.5L485.3 237.2L486.9 238.1L488.4 236.2L490.0 241.3L491.5 240.8L493.0 239.7L494.6 235.7L496.1 239.9L497.7 238.4L499.2 238.1L500.7 239.8L502.3 242.6L503.8 239.7L505.4 239.3L506.9 241.3L508.4 236.8L510.0 238.6L511.5 242.1L513.0 240.0L514.6 238.0L516.1 238.5L517.7 241.7L519.2 237.5L520.7 241.7L522.3 237.0L523.8 238.6L525.4 241.1L526.9 242.4L528.4 239.4L530.0 237.8L531.5 237.3L533.1 242.2L534.6 239.3L536.1 241.2L537.7 241.1L539.2 240.7L540.8 238.7L542.3 240.9L543.8 238.9L545.4 237.3L546.9 235.7L548.5 239.2L550.0 240.8L551.5 240.1L553.1 242.1L554.6 240.5L556.2 241.2L557.7 239.1L559.2 239.2" fill="none" stroke="#b3541e" stroke-width="1.4" stroke-linejoin="round"/>
        <line x1="52.0" y1="288.0" x2="560.0" y2="288.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="288.0" x2="52.0" y2="292.0" stroke="#b8b5ae"/>
        <text x="52.0" y="305.0" text-anchor="middle">−15</text>
        <line x1="129.0" y1="288.0" x2="129.0" y2="292.0" stroke="#b8b5ae"/>
        <text x="129.0" y="305.0" text-anchor="middle">−10</text>
        <line x1="205.9" y1="288.0" x2="205.9" y2="292.0" stroke="#b8b5ae"/>
        <text x="205.9" y="305.0" text-anchor="middle">−5</text>
        <line x1="282.9" y1="288.0" x2="282.9" y2="292.0" stroke="#b8b5ae"/>
        <text x="282.9" y="305.0" text-anchor="middle">0</text>
        <line x1="359.9" y1="288.0" x2="359.9" y2="292.0" stroke="#b8b5ae"/>
        <text x="359.9" y="305.0" text-anchor="middle">5</text>
        <line x1="436.8" y1="288.0" x2="436.8" y2="292.0" stroke="#b8b5ae"/>
        <text x="436.8" y="305.0" text-anchor="middle">10</text>
        <line x1="513.8" y1="288.0" x2="513.8" y2="292.0" stroke="#b8b5ae"/>
        <text x="513.8" y="305.0" text-anchor="middle">15</text>
        <text x="306.0" y="324.0" text-anchor="middle">Abstand vom unterdrückten Träger in kHz</text>
      </g>
    </svg>
  </div>
  <figcaption>Spektren mit dem sprachähnlichen Signal.</figcaption>
</figure>

Die drei Varianten mit dem Si5351 verteilen ihre Fehler breit: 10 kHz neben dem
Signal liegen sie noch bei −43 bis −51 dB, S3 am tiefsten. Der Hybrid fällt
außerhalb des Kanals am schnellsten ab, bis auf −80 dB. Dafür hat nur er links
vom Träger ein Gegenseitenband bei etwa −55 dB, das Spiegelbild aus dem
I/Q-Mischer.

### Echte Sprache ist anders
{: #echte-sprache}

Zum Schluss lief eine echte, unbearbeitete Sprachaufnahme durch die Simulation.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Kurven: Anteil der Zeit, in dem die Leistung unter einem Pegel liegt, von minus 50 dB bis zur Spitzenleistung. Echte Sprache liegt 48 Prozent der Zeit mehr als 30 dB unter der Spitze, das sprachähnliche Rauschen nur 1 Prozent, der Zweiton 2 Prozent.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="38.0" y="16.0">echte Sprache (16,4 dB)</text>
        <line x1="214.1" y1="12.0" x2="236.1" y2="12.0" stroke="#333" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="242.1" y="16.0">Rauschmodell (8,9 dB)</text>
        <line x1="404.2" y1="12.0" x2="426.2" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="432.2" y="16.0">Zweiton (3,0 dB)</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Anteil der Zeit unter diesem Pegel</text>
        <line x1="52.0" y1="242.0" x2="560.0" y2="242.0" stroke="#e8e5e0"/>
        <text x="45.0" y="246.0" text-anchor="end">0 %</text>
        <line x1="52.0" y1="194.5" x2="560.0" y2="194.5" stroke="#e8e5e0"/>
        <text x="45.0" y="198.5" text-anchor="end">25 %</text>
        <line x1="52.0" y1="147.0" x2="560.0" y2="147.0" stroke="#e8e5e0"/>
        <text x="45.0" y="151.0" text-anchor="end">50 %</text>
        <line x1="52.0" y1="99.5" x2="560.0" y2="99.5" stroke="#e8e5e0"/>
        <text x="45.0" y="103.5" text-anchor="end">75 %</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">100 %</text>
        <line x1="153.6" y1="52.0" x2="153.6" y2="242.0" stroke="#e8e5e0"/>
        <line x1="255.2" y1="52.0" x2="255.2" y2="242.0" stroke="#e8e5e0"/>
        <line x1="356.8" y1="52.0" x2="356.8" y2="242.0" stroke="#e8e5e0"/>
        <line x1="458.4" y1="52.0" x2="458.4" y2="242.0" stroke="#e8e5e0"/>
        <path d="M52.0 241.6L62.2 241.6L72.3 241.5L82.5 241.4L92.6 241.4L102.8 241.3L113.0 241.2L123.1 241.1L133.3 241.1L143.4 240.9L153.6 240.8L163.8 240.6L173.9 240.5L184.1 240.3L194.2 240.1L204.4 239.9L214.6 239.6L224.7 239.3L234.9 239.0L245.0 238.6L255.2 238.2L265.4 237.7L275.5 237.2L285.7 236.6L295.8 236.0L306.0 235.2L316.2 234.4L326.3 233.4L336.5 232.4L346.6 231.2L356.8 229.9L367.0 228.4L377.1 226.7L387.3 224.9L397.4 222.7L407.6 220.4L417.8 217.7L427.9 214.7L438.1 211.3L448.2 207.5L458.4 203.1L468.6 198.1L478.7 192.5L488.9 186.0L499.0 178.5L509.2 169.7L519.4 159.4L529.5 146.9L539.7 131.0L549.8 109.0L560.0 52.0" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round"/>
        <path d="M52.0 242.0L62.2 242.0L72.3 242.0L82.5 242.0L92.6 241.9L102.8 241.9L113.0 241.9L123.1 241.9L133.3 241.9L143.4 241.8L153.6 241.8L163.8 241.7L173.9 241.7L184.1 241.6L194.2 241.5L204.4 241.4L214.6 241.2L224.7 241.1L234.9 240.9L245.0 240.7L255.2 240.4L265.4 240.0L275.5 239.5L285.7 238.8L295.8 238.0L306.0 237.1L316.2 235.9L326.3 234.2L336.5 232.2L346.6 229.8L356.8 226.8L367.0 223.0L377.1 218.3L387.3 212.6L397.4 205.7L407.6 197.6L417.8 187.7L427.9 176.5L438.1 165.0L448.2 151.8L458.4 137.2L468.6 121.5L478.7 106.8L488.9 92.9L499.0 79.6L509.2 69.2L519.4 61.4L529.5 56.2L539.7 53.8L549.8 52.6L560.0 52.0" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 230.3L62.2 228.0L72.3 225.5L82.5 222.7L92.6 220.0L102.8 217.2L113.0 214.0L123.1 210.5L133.3 206.9L143.4 202.8L153.6 198.6L163.8 194.1L173.9 189.6L184.1 184.8L194.2 180.0L204.4 175.2L214.6 170.4L224.7 165.5L234.9 160.6L245.0 155.8L255.2 151.0L265.4 146.4L275.5 142.0L285.7 137.6L295.8 133.4L306.0 129.2L316.2 124.7L326.3 120.2L336.5 115.5L346.6 110.9L356.8 106.5L367.0 102.5L377.1 98.6L387.3 94.7L397.4 90.8L407.6 86.5L417.8 82.3L427.9 77.8L438.1 73.4L448.2 69.2L458.4 65.4L468.6 61.9L478.7 58.9L488.9 56.4L499.0 54.5L509.2 53.4L519.4 52.6L529.5 52.2L539.7 52.1L549.8 52.0L560.0 52.0" fill="none" stroke="#b3541e" stroke-width="2.4" stroke-linejoin="round"/>
        <circle cx="255.2" cy="151.0" r="4.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="245.2" y="125.0" text-anchor="end" font-size="11">48 % der Zeit mehr als</text>
        <text x="245.2" y="140.0" text-anchor="end" font-size="11">30 dB unter der Spitze</text>
        <line x1="52.0" y1="242.0" x2="560.0" y2="242.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="242.0" x2="52.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="52.0" y="259.0" text-anchor="middle">−50</text>
        <line x1="153.6" y1="242.0" x2="153.6" y2="246.0" stroke="#b8b5ae"/>
        <text x="153.6" y="259.0" text-anchor="middle">−40</text>
        <line x1="255.2" y1="242.0" x2="255.2" y2="246.0" stroke="#b8b5ae"/>
        <text x="255.2" y="259.0" text-anchor="middle">−30</text>
        <line x1="356.8" y1="242.0" x2="356.8" y2="246.0" stroke="#b8b5ae"/>
        <text x="356.8" y="259.0" text-anchor="middle">−20</text>
        <line x1="458.4" y1="242.0" x2="458.4" y2="246.0" stroke="#b8b5ae"/>
        <text x="458.4" y="259.0" text-anchor="middle">−10</text>
        <line x1="560.0" y1="242.0" x2="560.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="560.0" y="259.0" text-anchor="middle">0</text>
        <text x="306.0" y="278.0" text-anchor="middle">Momentanleistung relativ zur Spitzenleistung (PEP) in dB</text>
      </g>
    </svg>
  </div>
  <figcaption>Pegelstatistik; in Klammern der Crestfaktor, also Spitze zu Mittelwert.</figcaption>
</figure>

Unbearbeitete Sprache ist fast die Hälfte der Zeit mehr als 30 dB leiser als
ihre Spitze. Dann überwiegt der Durchgriff der Endstufe:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 344" role="img"
         aria-label="Spektren mit einer echten, unbearbeiteten Sprachaufnahme, von minus 15 bis plus 18 kHz um den unterdrückten Träger, für vier Varianten. Im eigenen Kanal ein unruhiges Sprachspektrum. Daneben liegen alle vier Varianten dicht beieinander und fallen von etwa minus 40 dB direkt am Kanal auf minus 63 bis minus 71 dB am Rand; nur die Variante ohne Kalibrierung liegt direkt links vom Kanal höher. Die beiden Varianten mit 12 000 Updates zeigen zwei einzelne Spitzen bei minus 9,5 und plus 14,5 kHz.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">S1: 12 kS/s, unkalibriert</text>
        <line x1="216.0" y1="12.0" x2="238.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="244.0" y="16.0">S2: QMX-Klasse</text>
        <line x1="10.0" y1="30.0" x2="32.0" y2="30.0" stroke="#333" stroke-width="2"/>
        <text x="38.0" y="34.0">S3: OSW polar, 16 kS/s</text>
        <line x1="197.3" y1="30.0" x2="219.3" y2="30.0" stroke="#b3541e" stroke-width="2"/>
        <text x="225.3" y="34.0">S4: OSW hybrid</text>
        <text x="10.0" y="60.0" font-weight="600" fill="#333">Leistung je 100 Hz in dB, bezogen auf den eigenen Kanal</text>
        <rect x="282.9" y="70.0" width="46.2" height="218.0" fill="#f6e6da"/>
        <line x1="52.0" y1="288.0" x2="560.0" y2="288.0" stroke="#e8e5e0"/>
        <text x="45.0" y="292.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="248.4" x2="560.0" y2="248.4" stroke="#e8e5e0"/>
        <text x="45.0" y="252.4" text-anchor="end">−80</text>
        <line x1="52.0" y1="208.7" x2="560.0" y2="208.7" stroke="#e8e5e0"/>
        <text x="45.0" y="212.7" text-anchor="end">−60</text>
        <line x1="52.0" y1="169.1" x2="560.0" y2="169.1" stroke="#e8e5e0"/>
        <text x="45.0" y="173.1" text-anchor="end">−40</text>
        <line x1="52.0" y1="129.5" x2="560.0" y2="129.5" stroke="#e8e5e0"/>
        <text x="45.0" y="133.5" text-anchor="end">−20</text>
        <line x1="52.0" y1="89.8" x2="560.0" y2="89.8" stroke="#e8e5e0"/>
        <text x="45.0" y="93.8" text-anchor="end">0</text>
        <line x1="52.0" y1="70.0" x2="52.0" y2="288.0" stroke="#e8e5e0"/>
        <line x1="129.0" y1="70.0" x2="129.0" y2="288.0" stroke="#e8e5e0"/>
        <line x1="205.9" y1="70.0" x2="205.9" y2="288.0" stroke="#e8e5e0"/>
        <line x1="282.9" y1="70.0" x2="282.9" y2="288.0" stroke="#e8e5e0"/>
        <line x1="359.9" y1="70.0" x2="359.9" y2="288.0" stroke="#e8e5e0"/>
        <line x1="436.8" y1="70.0" x2="436.8" y2="288.0" stroke="#e8e5e0"/>
        <line x1="513.8" y1="70.0" x2="513.8" y2="288.0" stroke="#e8e5e0"/>
        <text x="306.0" y="280.1" text-anchor="middle" font-size="11">eigener Kanal</text>
        <path d="M52.8 217.7L54.3 218.3L55.8 216.6L57.4 212.6L58.9 213.3L60.5 214.7L62.0 216.8L63.5 216.6L65.1 216.2L66.6 214.3L68.2 209.8L69.7 209.6L71.2 204.2L72.8 202.3L74.3 201.2L75.9 204.6L77.4 207.1L78.9 208.0L80.5 208.9L82.0 210.6L83.6 212.2L85.1 212.8L86.6 210.7L88.2 209.7L89.7 209.1L91.3 209.4L92.8 210.5L94.3 209.8L95.9 209.8L97.4 208.9L99.0 207.5L100.5 208.9L102.0 208.0L103.6 208.0L105.1 208.7L106.6 206.5L108.2 205.5L109.7 205.0L111.3 205.3L112.8 204.1L114.3 204.5L115.9 201.0L117.4 200.9L119.0 200.4L120.5 199.2L122.0 199.8L123.6 200.5L125.1 200.4L126.7 200.8L128.2 200.9L129.7 202.2L131.3 200.7L132.8 199.0L134.4 192.4L135.9 186.1L137.4 181.1L139.0 186.9L140.5 197.3L142.1 200.6L143.6 201.8L145.1 203.3L146.7 201.3L148.2 201.2L149.8 200.1L151.3 198.9L152.8 196.7L154.4 196.3L155.9 196.4L157.4 196.1L159.0 196.2L160.5 199.2L162.1 200.6L163.6 199.0L165.1 197.4L166.7 195.8L168.2 194.8L169.8 195.8L171.3 196.3L172.8 195.8L174.4 194.3L175.9 193.2L177.5 195.9L179.0 197.1L180.5 198.6L182.1 197.4L183.6 194.0L185.2 192.7L186.7 193.5L188.2 194.7L189.8 194.8L191.3 194.5L192.9 194.2L194.4 195.2L195.9 195.1L197.5 194.5L199.0 195.2L200.6 195.8L202.1 193.8L203.6 191.9L205.2 190.0L206.7 190.8L208.2 191.7L209.8 191.9L211.3 190.7L212.9 190.4L214.4 189.9L215.9 190.5L217.5 191.8L219.0 190.2L220.6 190.4L222.1 188.8L223.6 189.0L225.2 186.9L226.7 186.7L228.3 187.1L229.8 185.9L231.3 186.3L232.9 186.9L234.4 186.1L236.0 185.5L237.5 186.4L239.0 185.6L240.6 183.8L242.1 182.5L243.7 180.7L245.2 182.0L246.7 180.3L248.3 178.6L249.8 176.6L251.4 173.1L252.9 173.7L254.4 172.8L256.0 172.4L257.5 172.1L259.0 171.5L260.6 172.4L262.1 171.4L263.7 170.7L265.2 170.7L266.7 167.7L268.3 166.5L269.8 164.7L271.4 162.0L272.9 160.0L274.4 159.1L276.0 159.3L277.5 157.4L279.1 155.2L280.6 153.0L282.1 148.0L283.7 142.8L285.2 136.9L286.8 123.0L288.3 72.6L289.8 74.5L291.4 75.1L292.9 82.1L294.5 92.3L296.0 99.5L297.5 105.0L299.1 106.9L300.6 102.5L302.2 102.4L303.7 109.4L305.2 107.0L306.8 105.4L308.3 108.2L309.8 109.3L311.4 118.5L312.9 129.1L314.5 133.8L316.0 133.1L317.5 130.8L319.1 123.9L320.6 118.3L322.2 113.2L323.7 119.6L325.2 147.6L326.8 162.0L328.3 166.5L329.9 167.9L331.4 170.9L332.9 171.5L334.5 173.2L336.0 174.3L337.6 172.9L339.1 173.2L340.6 173.5L342.2 174.7L343.7 178.4L345.3 179.2L346.8 179.7L348.3 181.5L349.9 181.0L351.4 182.1L353.0 181.6L354.5 182.2L356.0 182.8L357.6 183.5L359.1 182.4L360.6 183.9L362.2 185.7L363.7 188.6L365.3 190.3L366.8 189.9L368.3 189.0L369.9 188.5L371.4 190.8L373.0 191.6L374.5 193.6L376.0 193.2L377.6 193.2L379.1 194.2L380.7 194.2L382.2 195.3L383.7 196.1L385.3 196.4L386.8 196.8L388.4 194.3L389.9 193.6L391.4 194.7L393.0 196.1L394.5 199.4L396.1 197.6L397.6 197.6L399.1 197.7L400.7 198.6L402.2 200.3L403.8 199.5L405.3 200.8L406.8 198.7L408.4 197.6L409.9 196.0L411.4 198.3L413.0 198.8L414.5 201.7L416.1 200.9L417.6 199.3L419.1 197.5L420.7 199.7L422.2 202.2L423.8 203.7L425.3 202.5L426.8 198.5L428.4 197.9L429.9 199.4L431.5 201.0L433.0 202.2L434.5 201.4L436.1 199.5L437.6 196.2L439.2 195.7L440.7 192.1L442.2 193.3L443.8 192.1L445.3 195.9L446.9 198.1L448.4 199.0L449.9 200.5L451.5 203.8L453.0 204.9L454.6 203.9L456.1 201.7L457.6 201.4L459.2 200.1L460.7 200.7L462.2 202.3L463.8 203.8L465.3 203.1L466.9 205.4L468.4 205.5L469.9 205.3L471.5 205.2L473.0 204.3L474.6 205.3L476.1 202.9L477.6 202.7L479.2 203.2L480.7 206.3L482.3 205.7L483.8 206.3L485.3 204.7L486.9 204.4L488.4 204.9L490.0 203.5L491.5 204.7L493.0 206.7L494.6 208.4L496.1 210.1L497.7 212.0L499.2 213.6L500.7 213.2L502.3 211.9L503.8 205.9L505.4 198.6L506.9 193.5L508.4 199.8L510.0 214.6L511.5 218.5L513.0 222.3L514.6 223.8L516.1 224.7L517.7 223.7L519.2 222.2L520.7 222.4L522.3 222.4L523.8 221.9L525.4 223.2L526.9 223.2L528.4 224.6L530.0 224.8L531.5 226.6L533.1 228.1L534.6 227.6L536.1 228.0L537.7 226.3L539.2 226.5L540.8 227.8L542.3 227.8L543.8 227.7L545.4 228.7L546.9 230.1L548.5 229.3L550.0 230.2L551.5 229.9L553.1 231.1L554.6 232.3L556.2 231.2L557.7 228.9L559.2 229.5" fill="none" stroke="#8a8a85" stroke-width="1.4" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.8 218.4L54.3 218.3L55.8 217.6L57.4 214.0L58.9 213.9L60.5 215.6L62.0 216.3L63.5 215.3L65.1 213.8L66.6 214.2L68.2 210.9L69.7 208.8L71.2 204.3L72.8 202.9L74.3 202.4L75.9 204.5L77.4 207.2L78.9 209.7L80.5 210.6L82.0 210.7L83.6 211.1L85.1 211.1L86.6 209.1L88.2 209.5L89.7 208.5L91.3 208.6L92.8 209.4L94.3 209.7L95.9 209.5L97.4 209.5L99.0 209.6L100.5 209.7L102.0 208.2L103.6 206.8L105.1 207.6L106.6 207.1L108.2 206.6L109.7 204.3L111.3 204.4L112.8 205.0L114.3 202.7L115.9 201.5L117.4 201.0L119.0 201.8L120.5 197.9L122.0 196.8L123.6 198.3L125.1 199.0L126.7 200.1L128.2 201.0L129.7 202.4L131.3 201.6L132.8 198.5L134.4 193.1L135.9 186.5L137.4 181.2L139.0 187.4L140.5 198.1L142.1 197.5L143.6 197.2L145.1 197.4L146.7 196.9L148.2 198.8L149.8 198.6L151.3 198.9L152.8 195.7L154.4 197.1L155.9 197.5L157.4 198.5L159.0 197.9L160.5 197.8L162.1 197.5L163.6 195.7L165.1 195.9L166.7 195.3L168.2 192.8L169.8 194.5L171.3 196.0L172.8 195.4L174.4 194.5L175.9 193.2L177.5 195.1L179.0 194.2L180.5 194.6L182.1 195.7L183.6 192.6L185.2 191.7L186.7 193.1L188.2 194.9L189.8 195.4L191.3 193.4L192.9 193.4L194.4 193.4L195.9 192.0L197.5 191.6L199.0 192.4L200.6 192.3L202.1 191.8L203.6 192.2L205.2 191.0L206.7 191.5L208.2 192.3L209.8 191.1L211.3 188.6L212.9 188.2L214.4 188.3L215.9 187.4L217.5 188.1L219.0 186.9L220.6 187.4L222.1 187.2L223.6 188.1L225.2 186.7L226.7 185.8L228.3 186.0L229.8 184.9L231.3 185.3L232.9 185.8L234.4 185.5L236.0 184.3L237.5 184.3L239.0 184.0L240.6 183.2L242.1 181.6L243.7 181.6L245.2 182.6L246.7 181.1L248.3 179.3L249.8 176.4L251.4 172.7L252.9 174.0L254.4 174.4L256.0 172.4L257.5 172.0L259.0 171.4L260.6 173.7L262.1 173.9L263.7 175.1L265.2 175.3L266.7 174.5L268.3 172.9L269.8 172.7L271.4 172.8L272.9 171.6L274.4 172.3L276.0 171.9L277.5 170.4L279.1 171.0L280.6 170.2L282.1 167.7L283.7 166.2L285.2 163.1L286.8 148.5L288.3 72.8L289.8 74.3L291.4 75.0L292.9 82.3L294.5 92.6L296.0 99.7L297.5 105.1L299.1 106.6L300.6 101.9L302.2 102.4L303.7 109.1L305.2 107.0L306.8 105.1L308.3 107.7L309.8 109.2L311.4 118.4L312.9 127.4L314.5 132.8L316.0 133.9L317.5 131.9L319.1 124.8L320.6 118.2L322.2 112.7L323.7 119.6L325.2 150.4L326.8 174.2L328.3 176.9L329.9 177.6L331.4 179.1L332.9 179.3L334.5 180.7L336.0 180.0L337.6 180.0L339.1 180.3L340.6 182.4L342.2 182.6L343.7 184.8L345.3 183.8L346.8 184.2L348.3 185.5L349.9 185.4L351.4 185.8L353.0 184.2L354.5 185.9L356.0 187.0L357.6 187.2L359.1 187.6L360.6 187.8L362.2 189.8L363.7 190.7L365.3 191.7L366.8 191.7L368.3 190.5L369.9 190.4L371.4 192.4L373.0 193.3L374.5 193.7L376.0 193.4L377.6 193.5L379.1 196.3L380.7 194.7L382.2 195.6L383.7 196.2L385.3 194.8L386.8 195.8L388.4 195.9L389.9 196.5L391.4 197.8L393.0 197.9L394.5 197.6L396.1 196.9L397.6 197.6L399.1 198.8L400.7 198.5L402.2 199.0L403.8 197.0L405.3 197.2L406.8 196.2L408.4 198.3L409.9 198.6L411.4 200.0L413.0 199.4L414.5 199.3L416.1 197.8L417.6 198.3L419.1 198.9L420.7 201.3L422.2 201.0L423.8 200.6L425.3 199.3L426.8 196.2L428.4 198.3L429.9 201.2L431.5 203.1L433.0 201.7L434.5 198.1L436.1 197.1L437.6 195.4L439.2 196.5L440.7 192.8L442.2 191.8L443.8 191.2L445.3 194.2L446.9 196.2L448.4 198.7L449.9 202.0L451.5 203.8L453.0 203.0L454.6 201.5L456.1 199.7L457.6 200.8L459.2 200.9L460.7 202.6L462.2 202.1L463.8 201.1L465.3 200.3L466.9 201.8L468.4 204.2L469.9 206.7L471.5 207.8L473.0 205.8L474.6 203.1L476.1 201.0L477.6 202.3L479.2 203.8L480.7 207.3L482.3 205.3L483.8 203.1L485.3 201.6L486.9 202.6L488.4 204.6L490.0 203.9L491.5 204.4L493.0 205.9L494.6 207.6L496.1 209.4L497.7 211.4L499.2 214.5L500.7 214.7L502.3 211.4L503.8 205.9L505.4 198.6L506.9 193.1L508.4 200.6L510.0 216.7L511.5 220.9L513.0 220.9L514.6 219.2L516.1 219.1L517.7 220.8L519.2 223.2L520.7 223.3L522.3 222.0L523.8 220.8L525.4 220.9L526.9 222.1L528.4 224.5L530.0 226.7L531.5 225.6L533.1 223.6L534.6 222.9L536.1 223.9L537.7 224.8L539.2 226.1L540.8 225.4L542.3 224.5L543.8 223.5L545.4 224.0L546.9 226.5L548.5 227.8L550.0 227.7L551.5 226.2L553.1 226.6L554.6 226.9L556.2 228.5L557.7 230.3L559.2 228.9" fill="none" stroke="#8a8a85" stroke-width="1.4" stroke-linejoin="round"/>
        <path d="M52.8 215.5L54.3 214.5L55.8 215.4L57.4 214.7L58.9 211.6L60.5 209.2L62.0 210.3L63.5 210.4L65.1 210.2L66.6 209.7L68.2 209.7L69.7 209.8L71.2 209.6L72.8 207.0L74.3 205.0L75.9 201.2L77.4 200.1L78.9 202.9L80.5 204.7L82.0 204.8L83.6 205.2L85.1 204.6L86.6 204.9L88.2 205.6L89.7 206.1L91.3 204.6L92.8 207.5L94.3 206.0L95.9 206.7L97.4 206.4L99.0 207.7L100.5 205.1L102.0 205.6L103.6 206.5L105.1 205.8L106.6 206.4L108.2 207.9L109.7 207.4L111.3 207.2L112.8 206.7L114.3 206.9L115.9 206.2L117.4 207.6L119.0 207.3L120.5 206.8L122.0 207.4L123.6 207.4L125.1 206.7L126.7 205.5L128.2 205.8L129.7 207.3L131.3 205.2L132.8 205.6L134.4 204.4L135.9 203.8L137.4 204.1L139.0 205.9L140.5 204.6L142.1 205.6L143.6 204.6L145.1 204.0L146.7 203.6L148.2 204.1L149.8 203.1L151.3 203.3L152.8 203.5L154.4 203.5L155.9 203.5L157.4 202.6L159.0 201.7L160.5 202.1L162.1 202.0L163.6 201.1L165.1 201.8L166.7 201.6L168.2 202.3L169.8 201.4L171.3 200.0L172.8 201.2L174.4 199.6L175.9 199.5L177.5 199.7L179.0 199.4L180.5 198.5L182.1 200.0L183.6 198.1L185.2 197.4L186.7 196.9L188.2 197.6L189.8 198.1L191.3 196.8L192.9 198.4L194.4 197.4L195.9 196.5L197.5 196.3L199.0 195.6L200.6 196.4L202.1 195.8L203.6 196.2L205.2 195.0L206.7 194.8L208.2 194.9L209.8 193.4L211.3 192.1L212.9 190.8L214.4 190.3L215.9 190.9L217.5 190.7L219.0 190.9L220.6 190.3L222.1 190.5L223.6 190.8L225.2 190.1L226.7 188.7L228.3 188.3L229.8 187.1L231.3 187.5L232.9 187.7L234.4 187.7L236.0 187.6L237.5 187.4L239.0 186.8L240.6 185.6L242.1 186.0L243.7 185.0L245.2 184.4L246.7 182.9L248.3 181.3L249.8 177.8L251.4 173.9L252.9 175.5L254.4 176.7L256.0 176.2L257.5 176.2L259.0 175.8L260.6 177.2L262.1 176.9L263.7 177.8L265.2 177.3L266.7 175.7L268.3 174.2L269.8 174.1L271.4 174.5L272.9 173.0L274.4 173.8L276.0 173.7L277.5 171.7L279.1 172.1L280.6 171.7L282.1 168.4L283.7 166.7L285.2 163.5L286.8 148.7L288.3 72.8L289.8 74.3L291.4 75.0L292.9 82.3L294.5 92.6L296.0 99.7L297.5 105.1L299.1 106.6L300.6 101.9L302.2 102.3L303.7 109.1L305.2 107.0L306.8 105.0L308.3 107.7L309.8 109.2L311.4 118.4L312.9 127.4L314.5 132.9L316.0 133.9L317.5 131.9L319.1 124.6L320.6 118.0L322.2 112.4L323.7 119.4L325.2 150.1L326.8 175.7L328.3 178.7L329.9 179.4L331.4 181.0L332.9 181.1L334.5 182.2L336.0 181.4L337.6 182.2L339.1 182.0L340.6 184.1L342.2 183.7L343.7 185.7L345.3 184.8L346.8 184.9L348.3 187.2L349.9 187.0L351.4 187.9L353.0 187.0L354.5 187.8L356.0 188.4L357.6 187.9L359.1 188.9L360.6 188.4L362.2 191.0L363.7 193.1L365.3 193.7L366.8 194.1L368.3 193.1L369.9 193.0L371.4 195.0L373.0 195.2L374.5 196.8L376.0 194.9L377.6 195.0L379.1 197.5L380.7 197.3L382.2 197.4L383.7 198.1L385.3 198.1L386.8 198.7L388.4 200.0L389.9 199.2L391.4 199.7L393.0 199.8L394.5 200.1L396.1 200.9L397.6 201.9L399.1 202.6L400.7 201.8L402.2 203.7L403.8 203.4L405.3 202.9L406.8 203.4L408.4 203.7L409.9 204.3L411.4 206.6L413.0 206.1L414.5 205.8L416.1 205.7L417.6 205.4L419.1 206.4L420.7 207.4L422.2 207.5L423.8 208.4L425.3 207.7L426.8 206.8L428.4 207.5L429.9 208.2L431.5 209.3L433.0 209.1L434.5 208.0L436.1 208.4L437.6 209.2L439.2 209.6L440.7 210.2L442.2 209.1L443.8 209.4L445.3 210.3L446.9 210.7L448.4 209.9L449.9 209.6L451.5 211.7L453.0 210.7L454.6 210.3L456.1 209.7L457.6 209.9L459.2 211.8L460.7 210.5L462.2 209.9L463.8 209.6L465.3 209.9L466.9 210.6L468.4 209.5L469.9 211.7L471.5 210.1L473.0 210.1L474.6 209.8L476.1 209.2L477.6 209.4L479.2 209.4L480.7 209.8L482.3 210.6L483.8 210.4L485.3 210.2L486.9 209.8L488.4 208.4L490.0 208.0L491.5 209.4L493.0 209.3L494.6 208.5L496.1 208.0L497.7 209.5L499.2 208.3L500.7 206.0L502.3 204.0L503.8 207.1L505.4 208.0L506.9 210.9L508.4 212.0L510.0 212.1L511.5 213.6L513.0 213.4L514.6 213.6L516.1 212.8L517.7 213.7L519.2 214.8L520.7 215.0L522.3 214.6L523.8 215.7L525.4 215.7L526.9 216.3L528.4 215.7L530.0 216.6L531.5 215.8L533.1 215.6L534.6 214.6L536.1 213.6L537.7 215.6L539.2 215.2L540.8 215.1L542.3 215.6L543.8 213.2L545.4 214.1L546.9 214.3L548.5 214.2L550.0 216.6L551.5 214.3L553.1 215.2L554.6 215.3L556.2 214.9L557.7 214.7L559.2 214.3" fill="none" stroke="#333" stroke-width="1.4" stroke-linejoin="round"/>
        <path d="M52.8 220.9L54.3 220.6L55.8 222.0L57.4 220.5L58.9 219.8L60.5 219.1L62.0 220.8L63.5 220.0L65.1 220.3L66.6 219.5L68.2 218.7L69.7 219.4L71.2 219.6L72.8 220.0L74.3 219.7L75.9 218.3L77.4 218.0L78.9 219.2L80.5 216.9L82.0 216.9L83.6 218.0L85.1 217.5L86.6 218.4L88.2 219.3L89.7 217.1L91.3 216.5L92.8 217.8L94.3 215.6L95.9 215.9L97.4 216.0L99.0 216.5L100.5 215.0L102.0 214.6L103.6 214.8L105.1 215.5L106.6 214.9L108.2 215.1L109.7 215.2L111.3 214.2L112.8 214.0L114.3 213.3L115.9 213.3L117.4 213.8L119.0 212.4L120.5 213.5L122.0 214.8L123.6 213.9L125.1 212.1L126.7 211.0L128.2 211.6L129.7 213.1L131.3 210.9L132.8 212.1L134.4 210.4L135.9 209.6L137.4 209.8L139.0 211.0L140.5 209.7L142.1 211.3L143.6 210.1L145.1 208.8L146.7 207.6L148.2 209.1L149.8 207.9L151.3 207.9L152.8 208.5L154.4 208.1L155.9 208.4L157.4 207.1L159.0 207.1L160.5 207.1L162.1 205.8L163.6 206.2L165.1 206.2L166.7 205.5L168.2 206.5L169.8 205.7L171.3 203.6L172.8 204.7L174.4 203.2L175.9 202.6L177.5 203.3L179.0 203.7L180.5 202.1L182.1 203.2L183.6 201.3L185.2 201.1L186.7 201.4L188.2 200.7L189.8 201.2L191.3 199.4L192.9 201.7L194.4 200.7L195.9 200.0L197.5 199.5L199.0 198.2L200.6 199.0L202.1 198.0L203.6 198.6L205.2 198.2L206.7 197.5L208.2 197.5L209.8 195.6L211.3 195.2L212.9 192.2L214.4 191.9L215.9 194.1L217.5 192.8L219.0 192.9L220.6 192.2L222.1 193.6L223.6 193.2L225.2 192.3L226.7 191.6L228.3 190.7L229.8 189.2L231.3 189.8L232.9 189.7L234.4 189.8L236.0 188.8L237.5 188.6L239.0 187.9L240.6 187.8L242.1 188.5L243.7 187.2L245.2 186.3L246.7 184.3L248.3 182.6L249.8 178.2L251.4 174.2L252.9 176.5L254.4 178.3L256.0 179.5L257.5 179.8L259.0 179.8L260.6 180.0L262.1 178.6L263.7 178.9L265.2 178.3L266.7 176.5L268.3 174.8L269.8 174.7L271.4 175.2L272.9 173.0L274.4 173.1L276.0 172.4L277.5 170.0L279.1 172.4L280.6 171.5L282.1 167.8L283.7 165.4L285.2 163.6L286.8 148.9L288.3 72.8L289.8 74.3L291.4 75.0L292.9 82.3L294.5 92.6L296.0 99.7L297.5 105.1L299.1 106.6L300.6 101.9L302.2 102.3L303.7 109.0L305.2 106.9L306.8 105.0L308.3 107.6L309.8 109.2L311.4 118.3L312.9 127.4L314.5 133.0L316.0 133.8L317.5 131.7L319.1 124.4L320.6 117.7L322.2 112.1L323.7 119.1L325.2 149.8L326.8 176.6L328.3 179.3L329.9 179.7L331.4 181.3L332.9 181.1L334.5 181.8L336.0 181.6L337.6 182.8L339.1 182.6L340.6 184.7L342.2 183.2L343.7 185.4L345.3 184.1L346.8 184.5L348.3 186.7L349.9 186.7L351.4 186.9L353.0 186.5L354.5 187.0L356.0 188.0L357.6 187.0L359.1 187.4L360.6 186.9L362.2 189.6L363.7 191.6L365.3 192.1L366.8 194.5L368.3 192.3L369.9 192.2L371.4 193.4L373.0 194.4L374.5 195.3L376.0 193.3L377.6 193.2L379.1 195.5L380.7 195.1L382.2 195.6L383.7 195.7L385.3 196.6L386.8 197.1L388.4 198.5L389.9 197.2L391.4 196.7L393.0 197.6L394.5 197.4L396.1 198.5L397.6 198.6L399.1 199.4L400.7 198.7L402.2 202.0L403.8 201.0L405.3 200.9L406.8 201.6L408.4 202.4L409.9 202.2L411.4 203.6L413.0 202.1L414.5 202.6L416.1 204.4L417.6 203.3L419.1 204.0L420.7 204.3L422.2 205.7L423.8 205.3L425.3 204.5L426.8 205.8L428.4 205.9L429.9 205.6L431.5 205.7L433.0 207.1L434.5 205.8L436.1 206.7L437.6 207.9L439.2 208.0L440.7 207.8L442.2 207.7L443.8 208.0L445.3 209.0L446.9 208.8L448.4 210.0L449.9 209.2L451.5 210.8L453.0 210.6L454.6 210.8L456.1 211.6L457.6 212.0L459.2 211.7L460.7 211.5L462.2 210.6L463.8 211.5L465.3 211.7L466.9 212.4L468.4 212.5L469.9 212.8L471.5 212.0L473.0 213.3L474.6 212.7L476.1 212.0L477.6 213.8L479.2 213.9L480.7 215.8L482.3 214.7L483.8 214.3L485.3 214.8L486.9 215.4L488.4 215.8L490.0 216.3L491.5 216.4L493.0 216.4L494.6 215.5L496.1 217.3L497.7 216.4L499.2 216.3L500.7 216.8L502.3 216.6L503.8 215.6L505.4 217.7L506.9 217.4L508.4 218.3L510.0 218.4L511.5 219.3L513.0 217.9L514.6 219.1L516.1 217.0L517.7 219.3L519.2 219.3L520.7 218.5L522.3 219.7L523.8 219.3L525.4 219.5L526.9 220.3L528.4 220.6L530.0 221.3L531.5 219.1L533.1 219.9L534.6 221.2L536.1 221.9L537.7 220.3L539.2 221.3L540.8 221.5L542.3 221.7L543.8 221.7L545.4 222.0L546.9 222.2L548.5 222.0L550.0 221.7L551.5 222.3L553.1 221.6L554.6 224.0L556.2 222.5L557.7 222.9L559.2 223.5" fill="none" stroke="#b3541e" stroke-width="1.4" stroke-linejoin="round"/>
        <line x1="52.0" y1="288.0" x2="560.0" y2="288.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="288.0" x2="52.0" y2="292.0" stroke="#b8b5ae"/>
        <text x="52.0" y="305.0" text-anchor="middle">−15</text>
        <line x1="129.0" y1="288.0" x2="129.0" y2="292.0" stroke="#b8b5ae"/>
        <text x="129.0" y="305.0" text-anchor="middle">−10</text>
        <line x1="205.9" y1="288.0" x2="205.9" y2="292.0" stroke="#b8b5ae"/>
        <text x="205.9" y="305.0" text-anchor="middle">−5</text>
        <line x1="282.9" y1="288.0" x2="282.9" y2="292.0" stroke="#b8b5ae"/>
        <text x="282.9" y="305.0" text-anchor="middle">0</text>
        <line x1="359.9" y1="288.0" x2="359.9" y2="292.0" stroke="#b8b5ae"/>
        <text x="359.9" y="305.0" text-anchor="middle">5</text>
        <line x1="436.8" y1="288.0" x2="436.8" y2="292.0" stroke="#b8b5ae"/>
        <text x="436.8" y="305.0" text-anchor="middle">10</text>
        <line x1="513.8" y1="288.0" x2="513.8" y2="292.0" stroke="#b8b5ae"/>
        <text x="513.8" y="305.0" text-anchor="middle">15</text>
        <text x="306.0" y="324.0" text-anchor="middle">Abstand vom unterdrückten Träger in kHz</text>
      </g>
    </svg>
  </div>
  <figcaption>Spektren mit echter Sprache.</figcaption>
</figure>

Die Varianten rücken zusammen: direkt am Kanal etwa −40 dB, am Rand −63 bis
−71 dB. Im unteren Nachbarkanal landen S2, S3 und S4 alle bei etwa −42 dB, denn
der Durchgriff ist bei allen gleich. Rechnet man ihn heraus, kehrt die
Reihenfolge aus dem Zweiton zurück: S2 −45 dB, S3 −50 dB, S4 −54 dB. Den
Durchgriff klein zu halten, wird eine Hauptaufgabe beim Entwurf der Endstufe.
S1 und S2 zeigen außerdem zwei einzelne Spitzen bei −9,5 und +14,5 kHz, genau
12 kHz unter und über derselben Stelle im Kanal: Abbilder ihrer Update-Rate.

### Was der Hybrid braucht
{: #hybrid}

Beim Hybrid erzeugt der I/Q-Mischer die Phase. Sind seine beiden Zweige nicht
genau gleich stark und nicht genau 90° versetzt, entsteht ein Spiegelbild im
anderen Seitenband. Wie tief es liegt, sagt die Spiegelunterdrückung. Dazu
kommt ein Rest des Trägers:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Leistung im Nachbarkanal des Hybrids mit dem sprachähnlichen Signal über der Spiegelunterdrückung des I/Q-Mischers von 30 bis 60 dB, für einen Trägerrest von minus 40, 50 und 60 dB. Bei 30 dB liegen alle bei −36 dB. Jedes dB besserer Abgleich bringt zunächst ein dB, dann begrenzt der Trägerrest: bei minus 40 dB auf −49,0 dB, bei minus 50 dB auf −58,5 dB, bei minus 60 dB erreicht die Kurve −65,2 dB. Markiert ist das Ziel der Kalibrierung, 50 dB Spiegelunterdrückung.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">Trägerrest −40 dB</text>
        <line x1="166.1" y1="12.0" x2="188.1" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="194.1" y="16.0">−50 dB</text>
        <line x1="253.5" y1="12.0" x2="275.5" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="281.5" y="16.0">−60 dB</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Nachbarkanal in dB, tiefer ist besser</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">−70</text>
        <line x1="52.0" y1="209.5" x2="560.0" y2="209.5" stroke="#e8e5e0"/>
        <text x="45.0" y="213.5" text-anchor="end">−60</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <text x="45.0" y="161.0" text-anchor="end">−50</text>
        <line x1="52.0" y1="104.5" x2="560.0" y2="104.5" stroke="#e8e5e0"/>
        <text x="45.0" y="108.5" text-anchor="end">−40</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">−30</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="136.7" y1="52.0" x2="136.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="52.0" x2="221.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="52.0" x2="390.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="475.3" y1="52.0" x2="475.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="52.0" x2="390.7" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="386.7" y="67.8" text-anchor="end" font-size="11">Ziel der Kalibrierung: 50 dB</text>
        <path d="M52.0 83.4L136.7 109.2L221.3 131.9L306.0 143.7L390.7 149.2L475.3 151.3L560.0 151.9" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="52.0" cy="83.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="109.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="131.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="143.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="149.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="151.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="151.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 83.6L136.7 109.8L221.3 136.0L306.0 161.7L390.7 184.5L475.3 196.3L560.0 201.7" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="83.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="109.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="136.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="161.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="184.5" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="196.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="201.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 83.6L136.7 109.9L221.3 136.1L306.0 162.3L390.7 188.5L475.3 214.2L560.0 237.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="83.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="109.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="136.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="162.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="188.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="214.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="237.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">30</text>
        <line x1="136.7" y1="262.0" x2="136.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="136.7" y="279.0" text-anchor="middle">35</text>
        <line x1="221.3" y1="262.0" x2="221.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="221.3" y="279.0" text-anchor="middle">40</text>
        <line x1="306.0" y1="262.0" x2="306.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="306.0" y="279.0" text-anchor="middle">45</text>
        <line x1="390.7" y1="262.0" x2="390.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="390.7" y="279.0" text-anchor="middle">50</text>
        <line x1="475.3" y1="262.0" x2="475.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="475.3" y="279.0" text-anchor="middle">55</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">60</text>
        <text x="306.0" y="298.0" text-anchor="middle">Spiegelunterdrückung des I/Q-Mischers in dB</text>
      </g>
    </svg>
  </div>
  <figcaption>Hybrid: I/Q-Abgleich und Trägerrest, sprachähnliches Signal.</figcaption>
</figure>

Jedes dB besserer Abgleich bringt zunächst ein dB, bis der Trägerrest
begrenzt. Der Hybrid braucht also mindestens 50 dB Spiegelunterdrückung und
höchstens −50 dB Trägerrest. Das soll eine automatische I/Q-Kalibrierung über
den eigenen Empfänger leisten. Selbst bei perfektem Abgleich bleibt eine Linie
bei ±45 kHz mit −60 dBc, aus dem Filter, das im DAC die 96 000 Werte pro
Sekunde glättet. Mit 192 000 Werten fiele sie auf −77 dBc. Das braucht eigene
Takte für den DAC und kommt erst mit der nächsten Platine.

### Strom
{: #strom}

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 262" role="img"
         aria-label="Balkendiagramm der Stromaufnahme beim Senden mit 5 Watt PEP an 12 Volt: FT8 oder CW linear 0,91 A, polar 0,56 A; Zweiton 0,67 und 0,30 A; Rauschmodell 0,46 und 0,10 A; echte Sprache 0,31 und 0,04 A.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="10.0" y="6.0" width="14" height="11" rx="2" fill="#8a8a85"/>
        <text x="30.0" y="16.0">linear (Klasse AB)</text>
        <rect x="171.3" y="6.0" width="14" height="11" rx="2" fill="#b3541e"/>
        <text x="191.3" y="16.0">polar</text>
        <line x1="150.0" y1="36.0" x2="150.0" y2="224.0" stroke="#e8e5e0"/>
        <line x1="245.0" y1="36.0" x2="245.0" y2="224.0" stroke="#e8e5e0"/>
        <line x1="340.0" y1="36.0" x2="340.0" y2="224.0" stroke="#e8e5e0"/>
        <line x1="435.0" y1="36.0" x2="435.0" y2="224.0" stroke="#e8e5e0"/>
        <line x1="530.0" y1="36.0" x2="530.0" y2="224.0" stroke="#e8e5e0"/>
        <text x="10.0" y="64.0">FT8 / CW (konstant)</text>
        <path d="M150.0 44.5H491.9Q494.9 44.5 494.9 47.5V55.5Q494.9 58.5 491.9 58.5H150.0Z" fill="#8a8a85"/>
        <text x="499.9" y="55.5" font-size="11">0,91 A</text>
        <path d="M150.0 61.5H360.6Q363.6 61.5 363.6 64.5V72.5Q363.6 75.5 360.6 75.5H150.0Z" fill="#b3541e"/>
        <text x="368.6" y="72.5" font-size="11">0,56 A</text>
        <text x="10.0" y="110.0">Zweiton</text>
        <path d="M150.0 90.5H401.1Q404.1 90.5 404.1 93.5V101.5Q404.1 104.5 401.1 104.5H150.0Z" fill="#8a8a85"/>
        <text x="409.1" y="101.5" font-size="11">0,67 A</text>
        <path d="M150.0 107.5H259.3Q262.3 107.5 262.3 110.5V118.5Q262.3 121.5 259.3 121.5H150.0Z" fill="#b3541e"/>
        <text x="267.3" y="118.5" font-size="11">0,30 A</text>
        <text x="10.0" y="156.0">Rauschmodell</text>
        <path d="M150.0 136.5H320.7Q323.7 136.5 323.7 139.5V147.5Q323.7 150.5 320.7 150.5H150.0Z" fill="#8a8a85"/>
        <text x="328.7" y="147.5" font-size="11">0,46 A</text>
        <path d="M150.0 153.5H184.1Q187.1 153.5 187.1 156.5V164.5Q187.1 167.5 184.1 167.5H150.0Z" fill="#b3541e"/>
        <text x="192.1" y="164.5" font-size="11">0,10 A</text>
        <text x="10.0" y="202.0">echte Sprache</text>
        <path d="M150.0 182.5H264.7Q267.7 182.5 267.7 185.5V193.5Q267.7 196.5 264.7 196.5H150.0Z" fill="#8a8a85"/>
        <text x="272.7" y="193.5" font-size="11">0,31 A</text>
        <path d="M150.0 199.5H162.7Q165.7 199.5 165.7 202.5V210.5Q165.7 213.5 162.7 213.5H150.0Z" fill="#b3541e"/>
        <text x="170.7" y="210.5" font-size="11">0,04 A</text>
        <line x1="150.0" y1="224.0" x2="530.0" y2="224.0" stroke="#b8b5ae"/>
        <line x1="150.0" y1="224.0" x2="150.0" y2="228.0" stroke="#b8b5ae"/>
        <text x="150.0" y="241.0" text-anchor="middle">0</text>
        <line x1="245.0" y1="224.0" x2="245.0" y2="228.0" stroke="#b8b5ae"/>
        <text x="245.0" y="241.0" text-anchor="middle">0,25</text>
        <line x1="340.0" y1="224.0" x2="340.0" y2="228.0" stroke="#b8b5ae"/>
        <text x="340.0" y="241.0" text-anchor="middle">0,50</text>
        <line x1="435.0" y1="224.0" x2="435.0" y2="228.0" stroke="#b8b5ae"/>
        <text x="435.0" y="241.0" text-anchor="middle">0,75</text>
        <line x1="530.0" y1="224.0" x2="530.0" y2="228.0" stroke="#b8b5ae"/>
        <text x="530.0" y="241.0" text-anchor="middle">1</text>
        <text x="340.0" y="260.0" text-anchor="middle">Strom in A bei 12 V</text>
      </g>
    </svg>
  </div>
  <figcaption>Stromaufnahme des Senders mit 5 W PEP an 12 V, abgeschätzt.</figcaption>
</figure>

Polar spart Strom, und zwar umso mehr, je leiser das Signal im Mittel ist: Beim
Sprechen braucht der Sender ein Fünftel bis ein Achtel des Stroms. Abgeschätzt
ist das aus den Wirkungsgraden, nicht simuliert.

### Entschieden
{: #entschieden}

Am Abend des 2. Dezember stand fest:

1. **Polar, mit dem Si5351 als Phasenquelle:** kein Kühlkörper, keine
   Übertrager, keine 40 bis 50 dB lineare Verstärkung, die schwingen kann. Der
   Senderteil kostet 3 bis 5 € statt 7 bis 11 €.
2. **Die Qualität steckt in der Firmware:** Gerechnet sind −43 dBc mit dem
   Si5351 und −51 dBc mit dem Hybrid. Ein linearer Sender ohne Vorverzerrung
   liegt bei −30 bis −36 dBc, der QMX bei etwa −34 dBc. Was die Firmware besser
   macht, bekommt jedes gebaute Gerät mit einem Update.
3. **Der Hybrid als Rückfallebene:** Seine Teile kommen als Bestückungsoption
   auf dieselbe Platine. Macht der Si5351 die schnellen Updates nicht mit,
   schaltet die Firmware um, ohne neue Platine.

Der Preis: Polar hat mehr Fehlerquellen als linear, die Endstufe muss für jedes
Band abgestimmt werden, und ohne Selbstkalibrierung über den Empfänger wird das
Signal nicht sauber.

### In der Nacht: der Si5351-Schnelltest
{: #schnelltest}

Die Simulation behandelt den Si5351 als ideales Bauteil. Ob der echte Chip
16 000 Updates pro Sekunde mitmacht, muss eine Messung zeigen. Dafür reichen
ein Abend, ein Pico 2, ein Si5351-Modul und ein paar Widerstände. Ein
Oszilloskop braucht es nicht: Der Pico spielt die I²C-Updates mit festem Timing
ab und tastet gleichzeitig den Ausgang des Si5351 mit 150 Millionen Werten pro
Sekunde ab. Ein Python-Programm macht daraus die Phase und vergleicht sie mit
der Soll-Phase. Es beantwortet vier Fragen:

1. Bis zu welchem I²C-Takt nimmt der Si5351 Updates fehlerfrei an?
2. Übernimmt er ein Update aus mehreren Bytes auf einmal oder Byte für Byte?
3. Wie schnell folgt sein Ausgang nach dem letzten Byte?
4. Welche IMD ergibt die gemessene Phase, verglichen mit der Simulation?

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 312" role="img"
         aria-label="Schaltplan des Schnelltests: links der Raspberry Pi Pico 2, rechts das Si5351-Modul. 3,3 Volt und Masse vom Pico zum Modul. SDA an GP2 und SCL an GP3, beide mit 2,2 Kiloohm nach 3,3 Volt. Der Ausgang CLK0 geht über 100 Ohm an GP4; an GP4 liegen je 4,7 Kiloohm nach 3,3 Volt und nach Masse.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="10" y="22" width="130" height="270" rx="6" fill="#fff" stroke="#333" stroke-width="1.6"/>
        <text x="75.0" y="44.0" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Pico 2</text>
        <rect x="440" y="22" width="130" height="270" rx="6" fill="#fff" stroke="#333" stroke-width="1.6"/>
        <text x="505.0" y="44.0" text-anchor="middle" font-size="13" font-weight="600" fill="#333">Si5351-Modul</text>
        <text x="132.0" y="74.0" text-anchor="end">3V3 (36)</text>
        <text x="448.0" y="74.0">VIN</text>
        <circle cx="140" cy="70" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <circle cx="440" cy="70" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="132.0" y="134.0" text-anchor="end">GP2 (4)</text>
        <text x="448.0" y="134.0">SDA</text>
        <circle cx="140" cy="130" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <circle cx="440" cy="130" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="132.0" y="166.0" text-anchor="end">GP3 (5)</text>
        <text x="448.0" y="166.0">SCL</text>
        <circle cx="140" cy="162" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <circle cx="440" cy="162" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="132.0" y="236.0" text-anchor="end">GP4 (6)</text>
        <text x="448.0" y="236.0">CLK0</text>
        <circle cx="140" cy="232" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <circle cx="440" cy="232" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="132.0" y="276.0" text-anchor="end">GND (38)</text>
        <text x="448.0" y="276.0">GND</text>
        <circle cx="140" cy="272" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <circle cx="440" cy="272" r="3" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <line x1="143.0" y1="70.0" x2="437.0" y2="70.0" stroke="#333" stroke-width="1.6"/>
        <line x1="143.0" y1="272.0" x2="437.0" y2="272.0" stroke="#333" stroke-width="1.6"/>
        <text x="250.0" y="64.0" text-anchor="middle" font-size="11">3,3 V</text>
        <text x="290.0" y="266.0" text-anchor="middle" font-size="11">Masse</text>
        <line x1="143.0" y1="130.0" x2="437.0" y2="130.0" stroke="#333" stroke-width="1.6"/>
        <line x1="143.0" y1="162.0" x2="437.0" y2="162.0" stroke="#333" stroke-width="1.6"/>
        <circle cx="330" cy="70" r="2.8" fill="#333"/>
        <line x1="330.0" y1="70.0" x2="330.0" y2="130.0" stroke="#333" stroke-width="1.6"/>
        <rect x="325.0" y="87.0" width="10" height="26" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="339.0" y="104.0" font-size="11">2,2 k</text>
        <circle cx="330" cy="130" r="2.8" fill="#333"/>
        <circle cx="380" cy="70" r="2.8" fill="#333"/>
        <line x1="380.0" y1="70.0" x2="380.0" y2="162.0" stroke="#333" stroke-width="1.6"/>
        <rect x="375.0" y="87.0" width="10" height="26" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="389.0" y="104.0" font-size="11">2,2 k</text>
        <circle cx="380" cy="162" r="2.8" fill="#333"/>
        <text x="205.0" y="124.0" text-anchor="middle" font-size="11">SDA</text>
        <text x="205.0" y="156.0" text-anchor="middle" font-size="11">SCL</text>
        <line x1="143.0" y1="232.0" x2="437.0" y2="232.0" stroke="#b3541e" stroke-width="1.8"/>
        <rect x="287.0" y="227.0" width="26" height="10" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="300.0" y="223.0" text-anchor="middle" font-size="11">100 Ω</text>
        <circle cx="200" cy="232" r="2.8" fill="#b3541e"/>
        <line x1="200.0" y1="232.0" x2="200.0" y2="196.0" stroke="#333" stroke-width="1.6"/>
        <rect x="195.0" y="197.0" width="10" height="26" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="191.0" y="214.0" text-anchor="end" font-size="11">4,7 k</text>
        <line x1="191.0" y1="196.0" x2="209.0" y2="196.0" stroke="#333" stroke-width="1.6"/>
        <text x="200.0" y="191.0" text-anchor="middle" font-size="11"></text>
        <text x="212.0" y="200.0" font-size="11">3,3 V</text>
        <line x1="200.0" y1="232.0" x2="200.0" y2="272.0" stroke="#333" stroke-width="1.6"/>
        <rect x="195.0" y="239.0" width="10" height="26" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="191.0" y="256.0" text-anchor="end" font-size="11">4,7 k</text>
        <circle cx="200" cy="272" r="2.8" fill="#333"/>
        <text x="368.0" y="226.0" text-anchor="middle" font-size="11" fill="#b3541e">CLK0, 14,2 MHz</text>
      </g>
    </svg>
  </div>
  <figcaption>Verdrahtung auf dem Steckbrett.</figcaption>
</figure>

Die beiden 4,7-k-Widerstände halten den Eingang auf halber Spannung. So
funktionieren auch Module, deren Ausgang über einen Kondensator gekoppelt ist.

| Teil | Preis etwa |
|---|---|
| Raspberry Pi Pico 2 mit Stiftleisten | 5–8 € |
| Si5351A-Modul, 25 oder 27 MHz, besser zwei verschiedene | je 2–6 € |
| Steckbrett und Drahtbrücken | 5–8 € |
| Widerstände 2 × 2,2 k, 2 × 4,7 k, 1 × 100 Ω | unter 1 € |
| Micro-USB-Kabel mit Datenleitungen | 3 € |
{: .messwerte}

Zusammen 15 bis 25 €, Stand Dezember 2026. Ein Pico 2 W geht für den Test auch,
die Platine braucht aber den ohne W, etwa den Pico 2 H mit fertigen
Stiftleisten. Ein Empfänger ist nur zum Mithören nötig.
{: .legende}

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 310" role="img"
         aria-label="Treppendiagramm der Frequenzänderung während einer I²C-Übertragung mit 1 MHz: Auf einmal übernommen springt die Frequenz nach dem letzten Byte um plus 977 Hz. Byteweise übernommen springt sie nach dem ersten Datenbyte auf plus 3255 Hz, liegt also für 9 Mikrosekunden 2,3 kHz über dem Ziel, und nähert sich danach in Stufen dem Ziel.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">auf einmal übernommen</text>
        <line x1="200.2" y1="12.0" x2="222.2" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="228.2" y="16.0">byteweise übernommen</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Frequenzänderung in Hz</text>
        <line x1="60.0" y1="196.6" x2="560.0" y2="196.6" stroke="#e8e5e0"/>
        <text x="53.0" y="200.6" text-anchor="end">0</text>
        <line x1="60.0" y1="155.3" x2="560.0" y2="155.3" stroke="#e8e5e0"/>
        <text x="53.0" y="159.3" text-anchor="end">1000</text>
        <line x1="60.0" y1="114.0" x2="560.0" y2="114.0" stroke="#e8e5e0"/>
        <text x="53.0" y="118.0" text-anchor="end">2000</text>
        <line x1="60.0" y1="72.7" x2="560.0" y2="72.7" stroke="#e8e5e0"/>
        <text x="53.0" y="76.7" text-anchor="end">3000</text>
        <line x1="60.0" y1="156.2" x2="560.0" y2="156.2" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="560.0" y="150.2" text-anchor="end" font-size="11">Ziel: +977 Hz</text>
        <rect x="60.0" y="223.0" width="401.4" height="10" rx="3" fill="#f6e6da" stroke="#8a8a85"/>
        <text x="467.4" y="232.0" font-size="11">I²C-Übertragung</text>
        <line x1="255.7" y1="223.0" x2="255.7" y2="233.0" stroke="#b3541e" stroke-width="1.4"/>
        <text x="255.7" y="219.0" text-anchor="middle" font-size="10">Reg. 30</text>
        <line x1="320.0" y1="223.0" x2="320.0" y2="233.0" stroke="#b3541e" stroke-width="1.4"/>
        <text x="320.0" y="219.0" text-anchor="middle" font-size="10">Reg. 31</text>
        <line x1="384.3" y1="223.0" x2="384.3" y2="233.0" stroke="#b3541e" stroke-width="1.4"/>
        <text x="384.3" y="219.0" text-anchor="middle" font-size="10">Reg. 32</text>
        <line x1="448.6" y1="223.0" x2="448.6" y2="233.0" stroke="#b3541e" stroke-width="1.4"/>
        <text x="448.6" y="219.0" text-anchor="middle" font-size="10">Reg. 33</text>
        <path d="M60.0 196.6L448.6 196.6L448.6 156.2L560.0 156.2" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M60.0 196.6L255.7 196.6L255.7 62.1L320.0 62.1L320.0 154.5L384.3 154.5L384.3 156.2L448.6 156.2L448.6 156.2L560.0 156.2" fill="none" stroke="#b3541e" stroke-width="2.2" stroke-linejoin="round"/>
        <text x="259.7" y="55.1" font-size="11" fill="#b3541e">+3255 Hz: 2,3 kHz zu viel</text>
        <line x1="60.0" y1="242.0" x2="560.0" y2="242.0" stroke="#b8b5ae"/>
        <line x1="60.0" y1="242.0" x2="60.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="60.0" y="259.0" text-anchor="middle">0</text>
        <line x1="131.4" y1="242.0" x2="131.4" y2="246.0" stroke="#b8b5ae"/>
        <text x="131.4" y="259.0" text-anchor="middle">10</text>
        <line x1="202.9" y1="242.0" x2="202.9" y2="246.0" stroke="#b8b5ae"/>
        <text x="202.9" y="259.0" text-anchor="middle">20</text>
        <line x1="274.3" y1="242.0" x2="274.3" y2="246.0" stroke="#b8b5ae"/>
        <text x="274.3" y="259.0" text-anchor="middle">30</text>
        <line x1="345.7" y1="242.0" x2="345.7" y2="246.0" stroke="#b8b5ae"/>
        <text x="345.7" y="259.0" text-anchor="middle">40</text>
        <line x1="417.1" y1="242.0" x2="417.1" y2="246.0" stroke="#b8b5ae"/>
        <text x="417.1" y="259.0" text-anchor="middle">50</text>
        <line x1="488.6" y1="242.0" x2="488.6" y2="246.0" stroke="#b8b5ae"/>
        <text x="488.6" y="259.0" text-anchor="middle">60</text>
        <line x1="560.0" y1="242.0" x2="560.0" y2="246.0" stroke="#b8b5ae"/>
        <text x="560.0" y="259.0" text-anchor="middle">70</text>
        <text x="310.0" y="278.0" text-anchor="middle">Zeit ab Beginn der Übertragung in µs</text>
      </g>
    </svg>
  </div>
  <figcaption>Gerechnet, nicht gemessen: Schritt über eine P1-Grenze bei 1 MHz I²C.</figcaption>
</figure>

Frage 2 ist die spannendste. Ein Frequenzschritt ändert mehrere Register.
Übernimmt der Chip jedes Byte sofort, gilt für die Dauer eines Bytes eine
falsche Zwischenfrequenz. Ändert sich dabei der ganzzahlige Anteil P1 der
Register, liegt sie im gerechneten Beispiel 2,3 kHz daneben. Die Auswertung
erkennt das an zwei gleich großen Schritten, einem innerhalb und einem über
eine solche Grenze. Für Polar wäre das kein Aus: Die Firmware kann die
Zwischenstufen einrechnen.

Seit dem 3. Dezember kommt die Firmware direkt aus dem Browser auf den Pico:
Pico mit gedrückter BOOTSEL-Taste anstecken, den
[Web-Flasher](https://technikweber.github.io/OpenShortWave/flash/) in Chrome
oder Edge öffnen und das Laufwerk des Pico auswählen. Wer die Datei lieber
selbst kopiert, findet sie im
[Release 0.1.0](https://github.com/TechnikWeber/OpenShortWave/releases/tag/si5351-quicktest-v0.1.0).
Dann am Rechner:

```sh
python3 -m venv .venv
.venv/bin/pip install numpy matplotlib pyserial
.venv/bin/python tools/osw_quicktest.py
```

Nach ein paar Minuten liegt ein Bericht mit Diagrammen im Ordner
`measurements/`. Ausprobiert ist das mangels Hardware noch nicht.

## 3. Dezember: Schaltplan und Endstufe
{: #schaltplan}

### Rückkopplung in den Begrenzer
{: #rueckkopplung}

Der Begrenzer des Hybrids arbeitet mit einem halben Volt, hinter ihm folgen 40
bis 50 dB Verstärkung bis zur Antenne. Was vom Ausgang an seinen Eingang
zurückkoppelt, addiert sich zur Ansteuerung:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: IMD3 über der Rückkopplung vom Ausgang in den Begrenzereingang, von minus 50 bis minus 6 dB bezogen auf dessen Ansteuerung, in der ungünstigsten Phase. Ohne Korrektur steigt die IMD3 von −64,1 auf −20,7 dBc, um 10 dB je 10 dB Rückkopplung. Kalibriert liegt sie 12 bis 20 dB tiefer, −75,8 bis −40,6 dBc. Der ganze Hybrid bleibt bis minus 30 dB nah an seinen −51,3 dBc (−50,2 bei minus 30 dB) und erreicht −42,3 dBc bei minus 10 dB. Gleichphasige Rückkopplung ändert nichts, die Linie bei minus 78 dBc. Markiert ist die Vorgabe fürs Layout bei minus 30 dB.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="38.0" y="16.0">ohne Korrektur</text>
        <line x1="147.4" y1="12.0" x2="169.4" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="175.4" y="16.0">kalibriert, Modellfehler 10 %</text>
        <line x1="378.3" y1="12.0" x2="400.3" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="406.3" y="16.0">ganzer Hybrid</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">IMD3 in dBc, ungünstigste Phase, tiefer ist besser</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">−80</text>
        <line x1="52.0" y1="229.7" x2="560.0" y2="229.7" stroke="#e8e5e0"/>
        <text x="45.0" y="233.7" text-anchor="end">−70</text>
        <line x1="52.0" y1="197.4" x2="560.0" y2="197.4" stroke="#e8e5e0"/>
        <text x="45.0" y="201.4" text-anchor="end">−60</text>
        <line x1="52.0" y1="165.1" x2="560.0" y2="165.1" stroke="#e8e5e0"/>
        <text x="45.0" y="169.1" text-anchor="end">−50</text>
        <line x1="52.0" y1="132.8" x2="560.0" y2="132.8" stroke="#e8e5e0"/>
        <text x="45.0" y="136.8" text-anchor="end">−40</text>
        <line x1="52.0" y1="100.5" x2="560.0" y2="100.5" stroke="#e8e5e0"/>
        <text x="45.0" y="104.5" text-anchor="end">−30</text>
        <line x1="52.0" y1="68.2" x2="560.0" y2="68.2" stroke="#e8e5e0"/>
        <text x="45.0" y="72.2" text-anchor="end">−20</text>
        <line x1="63.0" y1="52.0" x2="63.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="118.3" y1="52.0" x2="118.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="173.5" y1="52.0" x2="173.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="228.7" y1="52.0" x2="228.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="283.9" y1="52.0" x2="283.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="339.1" y1="52.0" x2="339.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="394.3" y1="52.0" x2="394.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="449.6" y1="52.0" x2="449.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="504.8" y1="52.0" x2="504.8" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="283.9" y1="52.0" x2="283.9" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="287.9" y="61.7" text-anchor="start" font-size="11">Vorgabe fürs Layout: −30 dB</text>
        <line x1="52.0" y1="256.5" x2="560.0" y2="256.5" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="556.0" y="251.5" text-anchor="end" font-size="11">gleichphasig: kein Einfluss</text>
        <path d="M63.0 210.6L173.5 181.2L283.9 149.8L339.1 133.8L394.3 117.7L449.6 101.4L504.8 84.7L549.0 70.4" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="63.0" cy="210.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.5" cy="181.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="283.9" cy="149.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="339.1" cy="133.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="394.3" cy="117.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="449.6" cy="101.4" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="504.8" cy="84.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="549.0" cy="70.4" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M63.0 248.4L173.5 234.4L283.9 210.6L339.1 196.2L394.3 181.1L449.6 165.4L504.8 149.0L549.0 134.8" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="63.0" cy="248.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.5" cy="234.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="283.9" cy="210.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="339.1" cy="196.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="394.3" cy="181.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="449.6" cy="165.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="504.8" cy="149.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="549.0" cy="134.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M63.0 169.3L173.5 168.5L283.9 165.9L339.1 163.0L394.3 158.2L449.6 150.7L504.8 140.3" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="63.0" cy="169.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.5" cy="168.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="283.9" cy="165.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="339.1" cy="163.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="394.3" cy="158.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="449.6" cy="150.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="504.8" cy="140.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="63.0" y1="262.0" x2="63.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="63.0" y="279.0" text-anchor="middle">−50</text>
        <line x1="118.3" y1="262.0" x2="118.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="118.3" y="279.0" text-anchor="middle">−45</text>
        <line x1="173.5" y1="262.0" x2="173.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="173.5" y="279.0" text-anchor="middle">−40</text>
        <line x1="228.7" y1="262.0" x2="228.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="228.7" y="279.0" text-anchor="middle">−35</text>
        <line x1="283.9" y1="262.0" x2="283.9" y2="266.0" stroke="#b8b5ae"/>
        <text x="283.9" y="279.0" text-anchor="middle">−30</text>
        <line x1="339.1" y1="262.0" x2="339.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="339.1" y="279.0" text-anchor="middle">−25</text>
        <line x1="394.3" y1="262.0" x2="394.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="394.3" y="279.0" text-anchor="middle">−20</text>
        <line x1="449.6" y1="262.0" x2="449.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="449.6" y="279.0" text-anchor="middle">−15</text>
        <line x1="504.8" y1="262.0" x2="504.8" y2="266.0" stroke="#b8b5ae"/>
        <text x="504.8" y="279.0" text-anchor="middle">−10</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">−5</text>
        <text x="306.0" y="298.0" text-anchor="middle">Rückkopplung bei PEP, bezogen auf die Ansteuerung des Begrenzers, in dB</text>
      </g>
    </svg>
  </div>
  <figcaption>Hybrid: Rückkopplung vom Ausgang in den Begrenzer.</figcaption>
</figure>

Kommt sie in Phase zurück, schadet sie nicht, die Amplitude nimmt der Begrenzer
ohnehin heraus. Um 90° versetzt verbiegt sie die Phase, und zwar umso mehr, je
größer die Hüllkurve, wie eine AM-PM. Ohne Korrektur kosten 10 dB mehr
Rückkopplung 10 dB IMD3, die Kalibrierung holt 12 bis 20 dB zurück. Der ganze
Hybrid verliert bis −30 dB weniger als 1,5 dB. Bei 5 W hat der Ausgang 22 V
Spitze, am Begrenzer liegt ein halbes Volt: −30 dB verlangen also mindestens
63 dB Entkopplung zwischen Ausgang und Begrenzereingang, bei 25 W etwa 70 dB.
Das ist eine Vorgabe fürs Layout. Mit dem Si5351 als Taktquelle ist das kein
Thema, sein Takt ist rund 35 dB unempfindlicher.

### Der Schaltplan
{: #schaltplan-v01}

Am Morgen fiel die nächste Entscheidung: gleich eine Entwicklungsplatine statt
Steckbrett und Testplatinen, mit Empfänger, Sender und Hybrid-Option,
Trennstellen und Messpunkten. Eine zweite Runde ist eingeplant. Gezeichnet ist
sie in KiCad, damals auf zehn Blättern von der Stromversorgung über Empfänger,
Codec und Hüllkurvenmodulator bis zur Endstufe. Die elektrische Regelprüfung
läuft ohne Fehler durch. Die Werte waren erste Ansätze; nachgerechnet habe ich
sie in den Tagen danach. Recherche und Architektur gibt es seitdem auch auf
Englisch im Repository.

### Der Empfänger
{: #empfaenger}

Der Empfänger ist ein Direktmischer: Er setzt das Signal von der Antenne in
einem Schritt auf Tonfrequenz um, ohne Zwischenfrequenz. Filter, Demodulation
und Lautstärkeregelung rechnet der Pico 2.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 362" role="img"
         aria-label="Blockschaltbild des Empfängers. Oben die Kette: Antenne, Tiefpass des Bandes, Bandpass des Bandes, Tayloe-Detektor, zwei Operationsverstärker für I und Q, 24-bit-Codec, Pico 2. Darunter vergrößert der Tayloe-Detektor: Ein Umschalter 74CBT3253 verbindet den Eingang reihum mit vier Kondensatoren von 33 Nanofarad für 0, 90, 180 und 270 Grad. Den Takt liefert der Si5351 mit der vierfachen Empfangsfrequenz, ein Teiler durch vier (74LVC74A) schaltet den Umschalter weiter. Zwei Differenzverstärker bilden aus 0 und 180 Grad das Signal I und aus 90 und 270 Grad das Signal Q, beide gehen zum Codec.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="24.0" y1="63.0" x2="24.0" y2="63.0" stroke="#333" stroke-width="1.6"/>
        <line x1="24.0" y1="63.0" x2="24.0" y2="33.0" stroke="#333" stroke-width="1.6"/>
        <path d="M15.0 33.0L33.0 33.0L24.0 47.0Z" fill="none" stroke="#333" stroke-width="1.6"/>
        <text x="24.0" y="81.0" text-anchor="middle" font-size="11">Antenne</text>
        <path d="M24.0 63.0L52.0 63.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M52.0 63.0L44.0 67.0L44.0 59.0Z" fill="#333"/>
        <rect x="52.0" y="40.0" width="72.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="88.0" y="60.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Tiefpass</text>
        <text x="88.0" y="75.0" text-anchor="middle" font-size="11.5">des Bandes</text>
        <rect x="140.0" y="40.0" width="72.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="176.0" y="60.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Bandpass</text>
        <text x="176.0" y="75.0" text-anchor="middle" font-size="11.5">des Bandes</text>
        <path d="M124.0 63.0L140.0 63.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M140.0 63.0L132.0 67.0L132.0 59.0Z" fill="#333"/>
        <rect x="228.0" y="40.0" width="72.0" height="46.0" rx="5" fill="#fff" stroke="#b3541e" stroke-width="1.4"/>
        <text x="264.0" y="60.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Tayloe-</text>
        <text x="264.0" y="75.0" text-anchor="middle" font-size="11.5">Detektor</text>
        <path d="M212.0 63.0L228.0 63.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M228.0 63.0L220.0 67.0L220.0 59.0Z" fill="#333"/>
        <rect x="316.0" y="40.0" width="72.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="352.0" y="60.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">2 × OPV</text>
        <text x="352.0" y="75.0" text-anchor="middle" font-size="11.5">I und Q</text>
        <path d="M300.0 63.0L316.0 63.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M316.0 63.0L308.0 67.0L308.0 59.0Z" fill="#333"/>
        <rect x="404.0" y="40.0" width="72.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="440.0" y="60.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Codec</text>
        <text x="440.0" y="75.0" text-anchor="middle" font-size="11.5">24 bit</text>
        <path d="M388.0 63.0L404.0 63.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M404.0 63.0L396.0 67.0L396.0 59.0Z" fill="#333"/>
        <rect x="492.0" y="40.0" width="72.0" height="46.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="528.0" y="60.0" text-anchor="middle" font-size="12.5" font-weight="600" fill="#333">Pico 2</text>
        <text x="528.0" y="75.0" text-anchor="middle" font-size="11.5">Software</text>
        <path d="M476.0 63.0L492.0 63.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M492.0 63.0L484.0 67.0L484.0 59.0Z" fill="#333"/>
        <path d="M228.0 86.0L20.0 108.0M300.0 86.0L560.0 108.0" fill="none" stroke="#b3541e" stroke-width="1" stroke-dasharray="3 3"/>
        <rect x="20.0" y="108.0" width="540.0" height="244.0" rx="6" fill="none" stroke="#b3541e" stroke-width="1.2" stroke-dasharray="5 4"/>
        <text x="30.0" y="126.0" text-anchor="start" font-size="12" fill="#333" font-weight="600">Tayloe-Detektor, vergrößert</text>
        <text x="200.0" y="149.0" text-anchor="middle" font-size="11">Umschalter 74CBT3253</text>
        <rect x="160" y="156" width="80" height="116" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="40.0" y="206.0" text-anchor="start" font-size="11">vom Bandpass</text>
        <line x1="30.0" y1="214.0" x2="180.0" y2="214.0" stroke="#333" stroke-width="1.6"/>
        <circle cx="180.0" cy="214.0" r="3" fill="#333"/>
        <line x1="180.0" y1="214.0" x2="226.0" y2="170.0" stroke="#b3541e" stroke-width="2"/>
        <circle cx="228.0" cy="170.0" r="2.6" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <line x1="230.6" y1="170.0" x2="380.0" y2="170.0" stroke="#333" stroke-width="1.6"/>
        <text x="246.0" y="166.0" text-anchor="start" font-size="11">0°</text>
        <circle cx="292" cy="170.0" r="2.2" fill="#333"/>
        <path d="M292 170.0V177.0M284 177.0H300M284 181.0H300M292 181.0V186.0M285 186.0H299M287.5 189.0H296.5M290 192.0H294" fill="none" stroke="#333" stroke-width="1.4"/>
        <circle cx="228.0" cy="198.0" r="2.6" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <line x1="230.6" y1="198.0" x2="380.0" y2="198.0" stroke="#333" stroke-width="1.6"/>
        <text x="246.0" y="194.0" text-anchor="start" font-size="11">180°</text>
        <circle cx="292" cy="198.0" r="2.2" fill="#333"/>
        <path d="M292 198.0V205.0M284 205.0H300M284 209.0H300M292 209.0V214.0M285 214.0H299M287.5 217.0H296.5M290 220.0H294" fill="none" stroke="#333" stroke-width="1.4"/>
        <circle cx="228.0" cy="226.0" r="2.6" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <line x1="230.6" y1="226.0" x2="380.0" y2="226.0" stroke="#333" stroke-width="1.6"/>
        <text x="246.0" y="222.0" text-anchor="start" font-size="11">90°</text>
        <circle cx="292" cy="226.0" r="2.2" fill="#333"/>
        <path d="M292 226.0V233.0M284 233.0H300M284 237.0H300M292 237.0V242.0M285 242.0H299M287.5 245.0H296.5M290 248.0H294" fill="none" stroke="#333" stroke-width="1.4"/>
        <circle cx="228.0" cy="254.0" r="2.6" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <line x1="230.6" y1="254.0" x2="380.0" y2="254.0" stroke="#333" stroke-width="1.6"/>
        <text x="246.0" y="250.0" text-anchor="start" font-size="11">270°</text>
        <circle cx="292" cy="254.0" r="2.2" fill="#333"/>
        <path d="M292 254.0V261.0M284 261.0H300M284 265.0H300M292 265.0V270.0M285 270.0H299M287.5 273.0H296.5M290 276.0H294" fill="none" stroke="#333" stroke-width="1.4"/>
        <text x="292.0" y="296.0" text-anchor="middle" font-size="11">4 × 33 nF</text>
        <path d="M380.0 158.0L380.0 210.0L428.0 184.0Z" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="388.0" y="174.0" text-anchor="start" font-size="12">−</text>
        <text x="388.0" y="202.0" text-anchor="start" font-size="12">+</text>
        <path d="M428.0 184.0L470.0 184.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M470.0 184.0L462.0 188.0L462.0 180.0Z" fill="#333"/>
        <text x="478.0" y="189.0" text-anchor="start" font-size="13" fill="#333" font-weight="600">I</text>
        <path d="M380.0 214.0L380.0 266.0L428.0 240.0Z" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="388.0" y="230.0" text-anchor="start" font-size="12">−</text>
        <text x="388.0" y="258.0" text-anchor="start" font-size="12">+</text>
        <path d="M428.0 240.0L470.0 240.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M470.0 240.0L462.0 244.0L462.0 236.0Z" fill="#333"/>
        <text x="478.0" y="245.0" text-anchor="start" font-size="13" fill="#333" font-weight="600">Q</text>
        <text x="404.0" y="296.0" text-anchor="middle" font-size="11">2 × Differenzverstärker</text>
        <text x="404.0" y="310.0" text-anchor="middle" font-size="11">LT6231, Verstärkung 100</text>
        <text x="478.0" y="216.0" text-anchor="start" font-size="11">zum Codec</text>
        <rect x="30.0" y="302.0" width="110.0" height="40.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="85.0" y="319.0" text-anchor="middle" font-size="12" font-weight="600" fill="#333">Si5351</text>
        <text x="85.0" y="334.0" text-anchor="middle" font-size="11">4-fache Frequenz</text>
        <rect x="160.0" y="302.0" width="80.0" height="40.0" rx="5" fill="#fff" stroke="#333" stroke-width="1.4"/>
        <text x="200.0" y="319.0" text-anchor="middle" font-size="12" font-weight="600" fill="#333">÷ 4</text>
        <text x="200.0" y="334.0" text-anchor="middle" font-size="11">74LVC74A</text>
        <path d="M140.0 322.0L160.0 322.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M160.0 322.0L152.0 326.0L152.0 318.0Z" fill="#333"/>
        <path d="M200.0 302.0L200.0 272.0" fill="none" stroke="#333" stroke-width="1.6"/>
        <path d="M200.0 272.0L204.0 280.0L196.0 280.0Z" fill="#333"/>
        <text x="194.0" y="290.0" text-anchor="end" font-size="11">schaltet reihum weiter</text>
      </g>
    </svg>
  </div>
  <figcaption>Empfänger; vergrößert der Tayloe-Detektor.</figcaption>
</figure>

Herz des Empfängers ist der Tayloe-Detektor, ein Umschalter mit vier
Stellungen. Er verbindet den Eingang reihum mit vier Kondensatoren, jeden für
ein Viertel der HF-Periode. Den Takt liefert der Si5351 mit der vierfachen
Empfangsfrequenz, ein Teiler aus zwei Flipflops macht daraus die vier
Schaltstellungen. Liegt ein Sender genau auf der Empfangsfrequenz, sieht jeder
Kondensator immer dasselbe Stück der Sinuswelle und lädt sich auf eine
Gleichspannung auf. Liegt er 1 kHz daneben, wandert dieses Stück langsam
weiter, und die Spannung schwankt mit 1 kHz: An den Kondensatoren liegt das
Signal, auf Tonfrequenz heruntergesetzt. 0° und 180° sehen dasselbe Signal mit
umgekehrtem Vorzeichen, ein Differenzverstärker macht daraus I, aus 90° und
270° entsteht Q. Mit I und Q unterscheidet die Software Signale oberhalb und
unterhalb der Empfangsfrequenz und unterdrückt das unerwünschte Seitenband.

Warum so: Der Detektor besteht aus zwei billigen Logikbausteinen, es gibt
nichts zu wickeln, er verliert wenig und verträgt starke Signale. Mit dem
Widerstand der Quelle bilden die Kondensatoren außerdem ein schmales Filter,
±24 kHz um die Empfangsfrequenz. Rückwärts betrieben wird dieselbe Schaltung
zum QSE des Hybrids.

Die beiden Tonfrequenzsignale digitalisiert ein 24-bit-Audio-Codec mit 96 000
Werten pro Sekunde. Der eingebaute Wandler des Pico schafft effektiv nur etwa
9 bit: Neben einem starken Sender ginge ein schwacher im Rauschen unter. Der
Codec schafft rund 95 bis 100 dB Dynamik und bringt den DAC für den Hybrid
mit. Beim Senden schützen zwei Dioden den Detektor, und der Empfänger hört
über einen Abgriff 65 dB unter der Antennenleitung mit. Daraus berechnet die
Firmware die Vorverzerrung.

### Die Endstufe, nachgerechnet
{: #endstufe}

Am Nachmittag habe ich die Endstufe mit den Bauteilwerten der Platine
simuliert, als Schaltung, Periode für Periode. Die Kurven hier gelten für das
20-m-Netzwerk, wie es seit der Umstellung auf vier Bänder aussieht. Das erste
Netzwerk vom 3. Dezember brachte bei 11 V 4,9 statt 5,5 W, sonst war es
ähnlich.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Drainspannung der Klasse-E-Stufe über eine HF-Periode von 70 Nanosekunden, für 4, 8 und 12 Volt Versorgung. Solange der Schalter geschlossen ist, die erste Hälfte der Periode, liegt die Spannung bei null. Danach steigt sie in einem Bogen bis 15, 32 und 49 Volt und fällt wieder fast auf null, bevor der Schalter schließt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">4 V</text>
        <line x1="77.2" y1="12.0" x2="99.2" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="105.2" y="16.0">8 V</text>
        <line x1="144.4" y1="12.0" x2="166.4" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="172.4" y="16.0">12 V Versorgung</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Drainspannung in V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="227.0" x2="560.0" y2="227.0" stroke="#e8e5e0"/>
        <text x="45.0" y="231.0" text-anchor="end">10</text>
        <line x1="52.0" y1="192.0" x2="560.0" y2="192.0" stroke="#e8e5e0"/>
        <text x="45.0" y="196.0" text-anchor="end">20</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <text x="45.0" y="161.0" text-anchor="end">30</text>
        <line x1="52.0" y1="122.0" x2="560.0" y2="122.0" stroke="#e8e5e0"/>
        <text x="45.0" y="126.0" text-anchor="end">40</text>
        <line x1="52.0" y1="87.0" x2="560.0" y2="87.0" stroke="#e8e5e0"/>
        <text x="45.0" y="91.0" text-anchor="end">50</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">60</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="124.0" y1="52.0" x2="124.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="196.0" y1="52.0" x2="196.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="268.0" y1="52.0" x2="268.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="340.0" y1="52.0" x2="340.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="412.0" y1="52.0" x2="412.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="484.1" y1="52.0" x2="484.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="556.1" y1="52.0" x2="556.1" y2="262.0" stroke="#e8e5e0"/>
        <rect x="52.0" y="52.0" width="254.0" height="210.0" fill="#f6e6da"/>
        <text x="179.0" y="66.0" text-anchor="middle" font-size="11">Schalter zu</text>
        <path d="M52.0 260.7L54.5 261.1L57.1 261.3L59.6 261.4L62.2 261.4L64.7 261.6L67.2 261.6L69.8 261.6L72.3 261.6L74.9 261.6L77.4 261.5L79.9 261.5L82.5 261.5L85.0 261.5L87.6 261.4L90.1 261.4L92.6 261.4L95.2 261.4L97.7 261.3L100.3 261.3L102.8 261.3L105.3 261.3L107.9 261.2L110.4 261.2L113.0 261.2L115.5 261.2L118.0 261.1L120.6 261.1L123.1 261.1L125.7 261.1L128.2 261.1L130.7 261.0L133.3 261.0L135.8 261.0L138.4 261.0L140.9 261.0L143.4 260.9L146.0 260.9L148.5 260.9L151.1 260.9L153.6 260.9L156.1 260.9L158.7 260.8L161.2 260.8L163.8 260.8L166.3 260.8L168.8 260.8L171.4 260.8L173.9 260.8L176.5 260.8L179.0 260.8L181.5 260.8L184.1 260.7L186.6 260.7L189.2 260.7L191.7 260.7L194.2 260.7L196.8 260.7L199.3 260.7L201.9 260.7L204.4 260.7L206.9 260.7L209.5 260.7L212.0 260.7L214.6 260.7L217.1 260.7L219.6 260.7L222.2 260.7L224.7 260.7L227.3 260.7L229.8 260.7L232.3 260.7L234.9 260.7L237.4 260.7L240.0 260.7L242.5 260.7L245.0 260.8L247.6 260.8L250.1 260.8L252.7 260.8L255.2 260.8L257.7 260.8L260.3 260.8L262.8 260.8L265.4 260.8L267.9 260.8L270.4 260.9L273.0 260.9L275.5 260.9L278.1 260.9L280.6 260.9L283.1 260.9L285.7 260.9L288.2 261.0L290.8 261.0L293.3 261.0L295.8 261.1L298.4 261.1L300.9 261.0L303.5 260.9L306.0 260.7L308.5 260.5L311.1 260.1L313.6 259.5L316.2 258.4L318.7 256.2L321.2 253.9L323.8 251.5L326.3 249.1L328.9 246.7L331.4 244.3L333.9 242.0L336.5 239.6L339.0 237.4L341.6 235.1L344.1 233.0L346.6 230.9L349.2 228.8L351.7 226.9L354.3 225.0L356.8 223.2L359.3 221.5L361.9 220.0L364.4 218.5L367.0 217.1L369.5 215.8L372.0 214.6L374.6 213.6L377.1 212.6L379.7 211.8L382.2 211.0L384.7 210.4L387.3 209.9L389.8 209.5L392.4 209.2L394.9 209.0L397.4 208.9L400.0 208.9L402.5 209.1L405.1 209.3L407.6 209.6L410.1 210.0L412.7 210.5L415.2 211.1L417.8 211.8L420.3 212.6L422.8 213.4L425.4 214.3L427.9 215.3L430.5 216.3L433.0 217.4L435.5 218.5L438.1 219.7L440.6 221.0L443.2 222.2L445.7 223.5L448.2 224.9L450.8 226.2L453.3 227.6L455.9 229.0L458.4 230.4L460.9 231.8L463.5 233.2L466.0 234.6L468.6 236.0L471.1 237.3L473.6 238.7L476.2 240.0L478.7 241.3L481.3 242.5L483.8 243.8L486.3 244.9L488.9 246.1L491.4 247.2L494.0 248.2L496.5 249.3L499.0 250.2L501.6 251.1L504.1 252.0L506.7 252.8L509.2 253.5L511.7 254.2L514.3 254.8L516.8 255.3L519.4 255.8L521.9 256.3L524.4 256.7L527.0 257.0L529.5 257.2L532.1 257.4L534.6 257.6L537.1 257.6L539.7 257.7L542.2 257.6L544.8 257.5L547.3 257.3L549.8 257.0L552.4 257.4L554.9 258.7L557.5 260.0L560.0 260.7" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 259.8L54.5 260.4L57.1 260.7L59.6 260.8L62.2 260.9L64.7 261.1L67.2 261.1L69.8 261.1L72.3 261.0L74.9 261.0L77.4 260.9L79.9 260.9L82.5 260.8L85.0 260.8L87.6 260.7L90.1 260.7L92.6 260.6L95.2 260.6L97.7 260.5L100.3 260.5L102.8 260.4L105.3 260.4L107.9 260.3L110.4 260.3L113.0 260.2L115.5 260.2L118.0 260.1L120.6 260.1L123.1 260.0L125.7 260.0L128.2 260.0L130.7 259.9L133.3 259.9L135.8 259.9L138.4 259.8L140.9 259.8L143.4 259.7L146.0 259.7L148.5 259.7L151.1 259.7L153.6 259.6L156.1 259.6L158.7 259.6L161.2 259.6L163.8 259.5L166.3 259.5L168.8 259.5L171.4 259.5L173.9 259.4L176.5 259.4L179.0 259.4L181.5 259.4L184.1 259.4L186.6 259.4L189.2 259.4L191.7 259.4L194.2 259.4L196.8 259.4L199.3 259.3L201.9 259.3L204.4 259.3L206.9 259.3L209.5 259.3L212.0 259.3L214.6 259.3L217.1 259.4L219.6 259.4L222.2 259.4L224.7 259.4L227.3 259.4L229.8 259.4L232.3 259.4L234.9 259.4L237.4 259.4L240.0 259.5L242.5 259.5L245.0 259.5L247.6 259.5L250.1 259.5L252.7 259.5L255.2 259.6L257.7 259.6L260.3 259.6L262.8 259.6L265.4 259.7L267.9 259.7L270.4 259.7L273.0 259.7L275.5 259.8L278.1 259.8L280.6 259.8L283.1 259.9L285.7 259.9L288.2 259.9L290.8 260.0L293.3 260.0L295.8 260.1L298.4 260.0L300.9 259.8L303.5 259.5L306.0 259.1L308.5 258.5L311.1 257.6L313.6 256.1L316.2 253.5L318.7 248.7L321.2 243.5L323.8 238.3L326.3 232.9L328.9 227.6L331.4 222.4L333.9 217.1L336.5 212.0L339.0 207.0L341.6 202.2L344.1 197.5L346.6 192.9L349.2 188.6L351.7 184.4L354.3 180.5L356.8 176.7L359.3 173.2L361.9 170.0L364.4 166.9L367.0 164.1L369.5 161.6L372.0 159.3L374.6 157.2L377.1 155.5L379.7 153.9L382.2 152.6L384.7 151.6L387.3 150.8L389.8 150.3L392.4 150.0L394.9 150.0L397.4 150.2L400.0 150.6L402.5 151.3L405.1 152.1L407.6 153.2L410.1 154.5L412.7 156.0L415.2 157.6L417.8 159.5L420.3 161.5L422.8 163.6L425.4 166.0L427.9 168.4L430.5 171.0L433.0 173.7L435.5 176.4L438.1 179.3L440.6 182.3L443.2 185.3L445.7 188.4L448.2 191.5L450.8 194.6L453.3 197.8L455.9 201.0L458.4 204.1L460.9 207.3L463.5 210.4L466.0 213.5L468.6 216.5L471.1 219.5L473.6 222.4L476.2 225.2L478.7 228.0L481.3 230.6L483.8 233.1L486.3 235.6L488.9 237.9L491.4 240.1L494.0 242.1L496.5 244.1L499.0 245.9L501.6 247.5L504.1 249.1L506.7 250.4L509.2 251.7L511.7 252.8L514.3 253.8L516.8 254.6L519.4 255.3L521.9 255.9L524.4 256.4L527.0 256.7L529.5 256.9L532.1 256.9L534.6 256.8L537.1 256.6L539.7 256.3L542.2 255.8L544.8 255.1L547.3 254.3L549.8 253.4L552.4 254.0L554.9 256.3L557.5 258.4L560.0 259.8" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 258.7L54.5 259.6L57.1 260.0L59.6 260.2L62.2 260.4L64.7 260.6L67.2 260.6L69.8 260.5L72.3 260.4L74.9 260.3L77.4 260.2L79.9 260.2L82.5 260.1L85.0 260.0L87.6 259.9L90.1 259.8L92.6 259.8L95.2 259.7L97.7 259.6L100.3 259.5L102.8 259.5L105.3 259.4L107.9 259.3L110.4 259.3L113.0 259.2L115.5 259.1L118.0 259.1L120.6 259.0L123.1 258.9L125.7 258.9L128.2 258.8L130.7 258.8L133.3 258.7L135.8 258.7L138.4 258.6L140.9 258.6L143.4 258.5L146.0 258.5L148.5 258.4L151.1 258.4L153.6 258.3L156.1 258.3L158.7 258.3L161.2 258.2L163.8 258.2L166.3 258.2L168.8 258.1L171.4 258.1L173.9 258.1L176.5 258.1L179.0 258.0L181.5 258.0L184.1 258.0L186.6 258.0L189.2 258.0L191.7 258.0L194.2 258.0L196.8 258.0L199.3 258.0L201.9 258.0L204.4 258.0L206.9 258.0L209.5 258.0L212.0 258.0L214.6 258.0L217.1 258.0L219.6 258.0L222.2 258.0L224.7 258.0L227.3 258.0L229.8 258.1L232.3 258.1L234.9 258.1L237.4 258.1L240.0 258.2L242.5 258.2L245.0 258.2L247.6 258.2L250.1 258.3L252.7 258.3L255.2 258.3L257.7 258.4L260.3 258.4L262.8 258.5L265.4 258.5L267.9 258.5L270.4 258.6L273.0 258.6L275.5 258.7L278.1 258.7L280.6 258.8L283.1 258.8L285.7 258.9L288.2 258.9L290.8 259.0L293.3 259.0L295.8 259.1L298.4 259.0L300.9 258.6L303.5 258.1L306.0 257.5L308.5 256.6L311.1 255.1L313.6 252.8L316.2 248.4L318.7 240.7L321.2 232.5L323.8 224.1L326.3 215.6L328.9 207.1L331.4 198.7L333.9 190.5L336.5 182.4L339.0 174.6L341.6 166.9L344.1 159.6L346.6 152.5L349.2 145.8L351.7 139.4L354.3 133.3L356.8 127.6L359.3 122.2L361.9 117.3L364.4 112.7L367.0 108.5L369.5 104.7L372.0 101.4L374.6 98.4L377.1 95.8L379.7 93.7L382.2 92.0L384.7 90.6L387.3 89.7L389.8 89.2L392.4 89.0L394.9 89.2L397.4 89.9L400.0 90.8L402.5 92.2L405.1 93.8L407.6 95.8L410.1 98.1L412.7 100.8L415.2 103.7L417.8 106.8L420.3 110.3L422.8 113.9L425.4 117.8L427.9 121.9L430.5 126.2L433.0 130.7L435.5 135.3L438.1 140.0L440.6 144.8L443.2 149.7L445.7 154.7L448.2 159.8L450.8 164.9L453.3 169.9L455.9 175.0L458.4 180.1L460.9 185.1L463.5 190.0L466.0 194.9L468.6 199.6L471.1 204.2L473.6 208.8L476.2 213.1L478.7 217.3L481.3 221.3L483.8 225.2L486.3 228.8L488.9 232.3L491.4 235.5L494.0 238.5L496.5 241.3L499.0 243.8L501.6 246.2L504.1 248.3L506.7 250.1L509.2 251.8L511.7 253.2L514.3 254.4L516.8 255.4L519.4 256.2L521.9 256.8L524.4 257.2L527.0 257.3L529.5 257.3L532.1 257.1L534.6 256.7L537.1 256.0L539.7 255.2L542.2 254.1L544.8 252.7L547.3 251.1L549.8 249.3L552.4 250.1L554.9 253.6L557.5 256.8L560.0 258.7" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <text x="397.9" y="202.9" text-anchor="middle" font-size="11" fill="#555">15 V</text>
        <text x="393.9" y="144.0" text-anchor="middle" font-size="11" fill="#555">32 V</text>
        <text x="391.9" y="83.0" text-anchor="middle" font-size="11" fill="#555">49 V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0</text>
        <line x1="124.0" y1="262.0" x2="124.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="124.0" y="279.0" text-anchor="middle">10</text>
        <line x1="196.0" y1="262.0" x2="196.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="196.0" y="279.0" text-anchor="middle">20</text>
        <line x1="268.0" y1="262.0" x2="268.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="268.0" y="279.0" text-anchor="middle">30</text>
        <line x1="340.0" y1="262.0" x2="340.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="340.0" y="279.0" text-anchor="middle">40</text>
        <line x1="412.0" y1="262.0" x2="412.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="412.0" y="279.0" text-anchor="middle">50</text>
        <line x1="484.1" y1="262.0" x2="484.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="484.1" y="279.0" text-anchor="middle">60</text>
        <line x1="556.1" y1="262.0" x2="556.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="556.1" y="279.0" text-anchor="middle">70</text>
        <text x="306.0" y="298.0" text-anchor="middle">Zeit in ns</text>
      </g>
    </svg>
  </div>
  <figcaption>Eine HF-Periode bei 14,2 MHz; hinterlegt: Transistoren leiten.</figcaption>
</figure>

Die drei BS170 arbeiten als Schalter. Der Schwingkreis dahinter ist so
abgestimmt, dass die Drainspannung genau dann wieder bei null ankommt, wenn
die Transistoren einschalten. Strom und Spannung treffen so kaum zusammen, der
Wirkungsgrad liegt bei 84 %. Der Preis ist eine Spitze vom Vierfachen der
Versorgungsspannung, 49 V bei 12 V. Der BS170 verträgt 60 V.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Ausgangsleistung auf 20 m über der Versorgungsspannung von 0 bis 14 Volt. Die simulierte Kurve steigt quadratisch und liegt fast genau auf der idealen Parabel: 5,5 Watt bei 11 Volt, 6,5 Watt bei 12 Volt, 9,0 Watt bei 14 Volt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <path d="M21.0 6.6L26.4 12.0L21.0 17.4L15.6 12.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="38.0" y="16.0">simuliert</text>
        <line x1="115.6" y1="12.0" x2="137.6" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="143.6" y="16.0">ideal: ∝ U²</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Ausgangsleistung in W</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="220.0" x2="560.0" y2="220.0" stroke="#e8e5e0"/>
        <text x="45.0" y="224.0" text-anchor="end">2</text>
        <line x1="52.0" y1="178.0" x2="560.0" y2="178.0" stroke="#e8e5e0"/>
        <text x="45.0" y="182.0" text-anchor="end">4</text>
        <line x1="52.0" y1="136.0" x2="560.0" y2="136.0" stroke="#e8e5e0"/>
        <text x="45.0" y="140.0" text-anchor="end">6</text>
        <line x1="52.0" y1="94.0" x2="560.0" y2="94.0" stroke="#e8e5e0"/>
        <text x="45.0" y="98.0" text-anchor="end">8</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">10</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="124.6" y1="52.0" x2="124.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="197.1" y1="52.0" x2="197.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="269.7" y1="52.0" x2="269.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="342.3" y1="52.0" x2="342.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="414.9" y1="52.0" x2="414.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="487.4" y1="52.0" x2="487.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <path d="M52.0 262.0L55.6 262.0L59.3 262.0L62.9 261.9L66.5 261.8L70.1 261.8L73.8 261.7L77.4 261.5L81.0 261.4L84.7 261.2L88.3 261.0L91.9 260.8L95.5 260.6L99.2 260.4L102.8 260.1L106.4 259.9L110.1 259.6L113.7 259.2L117.3 258.9L120.9 258.6L124.6 258.2L128.2 257.8L131.8 257.4L135.5 257.0L139.1 256.5L142.7 256.0L146.3 255.6L150.0 255.1L153.6 254.5L157.2 254.0L160.9 253.4L164.5 252.8L168.1 252.2L171.7 251.6L175.4 251.0L179.0 250.3L182.6 249.6L186.3 248.9L189.9 248.2L193.5 247.5L197.1 246.7L200.8 246.0L204.4 245.2L208.0 244.4L211.7 243.5L215.3 242.7L218.9 241.8L222.5 240.9L226.2 240.0L229.8 239.1L233.4 238.2L237.1 237.2L240.7 236.2L244.3 235.2L247.9 234.2L251.6 233.2L255.2 232.1L258.8 231.0L262.5 229.9L266.1 228.8L269.7 227.7L273.3 226.5L277.0 225.4L280.6 224.2L284.2 223.0L287.9 221.7L291.5 220.5L295.1 219.2L298.7 217.9L302.4 216.6L306.0 215.3L309.6 213.9L313.3 212.6L316.9 211.2L320.5 209.8L324.1 208.4L327.8 206.9L331.4 205.5L335.0 204.0L338.7 202.5L342.3 201.0L345.9 199.5L349.5 197.9L353.2 196.3L356.8 194.7L360.4 193.1L364.1 191.5L367.7 189.8L371.3 188.2L374.9 186.5L378.6 184.8L382.2 183.1L385.8 181.3L389.5 179.6L393.1 177.8L396.7 176.0L400.3 174.1L404.0 172.3L407.6 170.4L411.2 168.6L414.9 166.7L418.5 164.8L422.1 162.8L425.7 160.9L429.4 158.9L433.0 156.9L436.6 154.9L440.3 152.9L443.9 150.8L447.5 148.7L451.1 146.7L454.8 144.5L458.4 142.4L462.0 140.3L465.7 138.1L469.3 135.9L472.9 133.7L476.5 131.5L480.2 129.3L483.8 127.0L487.4 124.7L491.1 122.4L494.7 120.1L498.3 117.8L501.9 115.4L505.6 113.0L509.2 110.7L512.8 108.2L516.5 105.8L520.1 103.4L523.7 100.9L527.3 98.4L531.0 95.9L534.6 93.4L538.2 90.8L541.9 88.3L545.5 85.7L549.1 83.1L552.7 80.5L556.4 77.8L560.0 75.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 262.0L70.1 261.8L88.3 261.1L106.4 260.1L124.6 258.5L142.7 256.5L160.9 254.0L179.0 251.0L197.1 247.6L215.3 243.6L233.4 239.2L251.6 234.3L269.7 228.9L287.9 223.0L306.0 216.5L324.1 209.6L342.3 202.2L360.4 194.3L378.6 185.9L396.7 176.9L414.9 167.5L433.0 157.6L451.1 147.1L469.3 136.2L487.4 124.7L505.6 112.8L523.7 100.3L541.9 87.3L560.0 73.8" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 256.6L57.4 262.0L52.0 267.4L46.6 262.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M88.3 255.7L93.7 261.1L88.3 266.5L82.9 261.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M124.6 253.1L130.0 258.5L124.6 263.9L119.2 258.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M160.9 248.6L166.3 254.0L160.9 259.4L155.5 254.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M197.1 242.2L202.5 247.6L197.1 253.0L191.7 247.6Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M233.4 233.8L238.8 239.2L233.4 244.6L228.0 239.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M269.7 223.5L275.1 228.9L269.7 234.3L264.3 228.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M306.0 211.1L311.4 216.5L306.0 221.9L300.6 216.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M342.3 196.8L347.7 202.2L342.3 207.6L336.9 202.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M378.6 180.5L384.0 185.9L378.6 191.3L373.2 185.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M414.9 162.1L420.3 167.5L414.9 172.9L409.5 167.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M451.1 141.7L456.5 147.1L451.1 152.5L445.7 147.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M487.4 119.3L492.8 124.7L487.4 130.1L482.0 124.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M523.7 94.9L529.1 100.3L523.7 105.7L518.3 100.3Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 68.4L565.4 73.8L560.0 79.2L554.6 73.8Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="442.1" y="144.1" text-anchor="end" font-size="11">5,5 W bei 11 V</text>
        <text x="478.4" y="119.7" text-anchor="end" font-size="11">6,5 W bei 12 V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0</text>
        <line x1="124.6" y1="262.0" x2="124.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="124.6" y="279.0" text-anchor="middle">2</text>
        <line x1="197.1" y1="262.0" x2="197.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="197.1" y="279.0" text-anchor="middle">4</text>
        <line x1="269.7" y1="262.0" x2="269.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="269.7" y="279.0" text-anchor="middle">6</text>
        <line x1="342.3" y1="262.0" x2="342.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="342.3" y="279.0" text-anchor="middle">8</text>
        <line x1="414.9" y1="262.0" x2="414.9" y2="266.0" stroke="#b8b5ae"/>
        <text x="414.9" y="279.0" text-anchor="middle">10</text>
        <line x1="487.4" y1="262.0" x2="487.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="487.4" y="279.0" text-anchor="middle">12</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">14</text>
        <text x="306.0" y="298.0" text-anchor="middle">Versorgungsspannung der Endstufe in V</text>
      </g>
    </svg>
  </div>
  <figcaption>Ausgangsleistung auf 20 m, simuliert in 0,5-V-Schritten an 50 Ω.</figcaption>
</figure>

Die Leistung steigt mit dem Quadrat der Versorgung, die Amplitude also linear,
auf 0,5 dB genau. Darauf baut der Polar-Sender: Die Hüllkurve muss nur die
Versorgung steuern.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 292" role="img"
         aria-label="Liniendiagramm: Phasenverschiebung des Ausgangssignals auf 20 m über der Versorgungsspannung, bezogen auf 12 Volt. Bei 10 Volt minus 0,9 Grad, bei 5 Volt minus 4,7 Grad, bei 1 Volt minus 15,3 Grad, bei 0,5 Volt minus 21,5 Grad. Die Kurve fällt also zu kleinen Spannungen hin immer steiler ab.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="16.0" font-weight="600" fill="#333">Phasenverschiebung in Grad, bezogen auf 12 V</text>
        <line x1="52.0" y1="236.0" x2="560.0" y2="236.0" stroke="#e8e5e0"/>
        <text x="45.0" y="240.0" text-anchor="end">−25</text>
        <line x1="52.0" y1="201.0" x2="560.0" y2="201.0" stroke="#e8e5e0"/>
        <text x="45.0" y="205.0" text-anchor="end">−20</text>
        <line x1="52.0" y1="166.0" x2="560.0" y2="166.0" stroke="#e8e5e0"/>
        <text x="45.0" y="170.0" text-anchor="end">−15</text>
        <line x1="52.0" y1="131.0" x2="560.0" y2="131.0" stroke="#e8e5e0"/>
        <text x="45.0" y="135.0" text-anchor="end">−10</text>
        <line x1="52.0" y1="96.0" x2="560.0" y2="96.0" stroke="#e8e5e0"/>
        <text x="45.0" y="100.0" text-anchor="end">−5</text>
        <line x1="52.0" y1="61.0" x2="560.0" y2="61.0" stroke="#e8e5e0"/>
        <text x="45.0" y="65.0" text-anchor="end">0</text>
        <line x1="52.0" y1="26.0" x2="560.0" y2="26.0" stroke="#e8e5e0"/>
        <text x="45.0" y="30.0" text-anchor="end">5</text>
        <line x1="52.0" y1="26.0" x2="52.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="124.6" y1="26.0" x2="124.6" y2="236.0" stroke="#e8e5e0"/>
        <line x1="197.1" y1="26.0" x2="197.1" y2="236.0" stroke="#e8e5e0"/>
        <line x1="269.7" y1="26.0" x2="269.7" y2="236.0" stroke="#e8e5e0"/>
        <line x1="342.3" y1="26.0" x2="342.3" y2="236.0" stroke="#e8e5e0"/>
        <line x1="414.9" y1="26.0" x2="414.9" y2="236.0" stroke="#e8e5e0"/>
        <line x1="487.4" y1="26.0" x2="487.4" y2="236.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="26.0" x2="560.0" y2="236.0" stroke="#e8e5e0"/>
        <path d="M70.1 211.2L88.3 168.1L106.4 147.5L124.6 133.9L142.7 123.7L160.9 115.6L179.0 108.9L197.1 103.2L215.3 98.2L233.4 93.9L251.6 90.0L269.7 86.6L287.9 83.4L306.0 80.5L324.1 77.9L342.3 75.5L360.4 73.2L378.6 71.1L396.7 69.1L414.9 67.3L433.0 65.6L451.1 64.0L469.3 62.5L487.4 61.0L505.6 59.6L523.7 58.3L541.9 57.1L560.0 55.9" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M70.1 205.8L75.5 211.2L70.1 216.6L64.7 211.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M88.3 162.7L93.7 168.1L88.3 173.5L82.9 168.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M124.6 128.5L130.0 133.9L124.6 139.3L119.2 133.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M233.4 88.5L238.8 93.9L233.4 99.3L228.0 93.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M414.9 61.9L420.3 67.3L414.9 72.7L409.5 67.3Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 50.5L565.4 55.9L560.0 61.3L554.6 55.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="79.1" y="215.2" font-size="11">−21,5°</text>
        <text x="97.3" y="172.1" font-size="11">−15,3°</text>
        <text x="233.4" y="112.9" text-anchor="middle" font-size="11">−4,7°</text>
        <text x="414.9" y="86.3" text-anchor="middle" font-size="11">−0,9°</text>
        <line x1="52.0" y1="236.0" x2="560.0" y2="236.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="236.0" x2="52.0" y2="240.0" stroke="#b8b5ae"/>
        <text x="52.0" y="253.0" text-anchor="middle">0</text>
        <line x1="124.6" y1="236.0" x2="124.6" y2="240.0" stroke="#b8b5ae"/>
        <text x="124.6" y="253.0" text-anchor="middle">2</text>
        <line x1="197.1" y1="236.0" x2="197.1" y2="240.0" stroke="#b8b5ae"/>
        <text x="197.1" y="253.0" text-anchor="middle">4</text>
        <line x1="269.7" y1="236.0" x2="269.7" y2="240.0" stroke="#b8b5ae"/>
        <text x="269.7" y="253.0" text-anchor="middle">6</text>
        <line x1="342.3" y1="236.0" x2="342.3" y2="240.0" stroke="#b8b5ae"/>
        <text x="342.3" y="253.0" text-anchor="middle">8</text>
        <line x1="414.9" y1="236.0" x2="414.9" y2="240.0" stroke="#b8b5ae"/>
        <text x="414.9" y="253.0" text-anchor="middle">10</text>
        <line x1="487.4" y1="236.0" x2="487.4" y2="240.0" stroke="#b8b5ae"/>
        <text x="487.4" y="253.0" text-anchor="middle">12</text>
        <line x1="560.0" y1="236.0" x2="560.0" y2="240.0" stroke="#b8b5ae"/>
        <text x="560.0" y="253.0" text-anchor="middle">14</text>
        <text x="306.0" y="272.0" text-anchor="middle">Versorgungsspannung der Endstufe in V</text>
      </g>
    </svg>
  </div>
  <figcaption>AM-PM auf 20 m: Die Phase hängt von der Amplitude ab, vor allem bei kleiner Spannung.</figcaption>
</figure>

Die AM-PM bleibt im Rahmen der Annahme aus der Simulation (Abb. 12). Unter
1 V überwiegt der Durchgriff des Ansteuertakts. Er liegt bei −45 dB,
angenommen waren −40 dB. Mit den simulierten Kurven kommt die Polar-Simulation
im Zweiton auf −32,4 dBc IMD3 ohne und −52,2 dBc mit Vorverzerrung; angenommen
waren −32,7 und −52,0 dBc, jeweils mit idealem Phasenpfad. Die Ergebnisse vom
Vortag gelten also weiter.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 292" role="img"
         aria-label="Liniendiagramm: Spitze der Drainspannung auf 20 m bei SWR 2 über der Phasenlage der Reflexion von 0 bis 360 Grad, bei 12 Volt Versorgung. Die Kurve schwankt zwischen 34,7 und 60,2 Volt; das Maximum liegt bei 180 Grad und erreicht die Grenze des BS170 von 60 Volt. Bei Anpassung sind es 49,4 Volt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="16.0" font-weight="600" fill="#333">Spitze der Drainspannung in V, bei SWR 2 und 12 V</text>
        <line x1="52.0" y1="236.0" x2="560.0" y2="236.0" stroke="#e8e5e0"/>
        <text x="45.0" y="240.0" text-anchor="end">30</text>
        <line x1="52.0" y1="183.5" x2="560.0" y2="183.5" stroke="#e8e5e0"/>
        <text x="45.0" y="187.5" text-anchor="end">40</text>
        <line x1="52.0" y1="131.0" x2="560.0" y2="131.0" stroke="#e8e5e0"/>
        <text x="45.0" y="135.0" text-anchor="end">50</text>
        <line x1="52.0" y1="78.5" x2="560.0" y2="78.5" stroke="#e8e5e0"/>
        <text x="45.0" y="82.5" text-anchor="end">60</text>
        <line x1="52.0" y1="26.0" x2="560.0" y2="26.0" stroke="#e8e5e0"/>
        <text x="45.0" y="30.0" text-anchor="end">70</text>
        <line x1="52.0" y1="26.0" x2="52.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="136.7" y1="26.0" x2="136.7" y2="236.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="26.0" x2="221.3" y2="236.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="26.0" x2="306.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="26.0" x2="390.7" y2="236.0" stroke="#e8e5e0"/>
        <line x1="475.3" y1="26.0" x2="475.3" y2="236.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="26.0" x2="560.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="78.5" x2="560.0" y2="78.5" stroke="#333" stroke-width="1.2"/>
        <text x="556.0" y="73.5" text-anchor="end" font-size="11">Grenze des BS170: 60 V</text>
        <line x1="52.0" y1="134.0" x2="560.0" y2="134.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="556.0" y="148.0" text-anchor="end" font-size="11">angepasst (SWR 1): 49,4 V</text>
        <path d="M52.0 180.7L94.3 148.6L136.7 122.4L179.0 103.1L221.3 88.1L263.7 78.0L306.0 77.3L348.3 99.5L390.7 149.5L433.0 192.9L475.3 211.5L517.7 204.3L560.0 180.7" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 175.3L57.4 180.7L52.0 186.1L46.6 180.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M94.3 143.2L99.7 148.6L94.3 154.0L88.9 148.6Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M136.7 117.0L142.1 122.4L136.7 127.8L131.3 122.4Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M179.0 97.7L184.4 103.1L179.0 108.5L173.6 103.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M221.3 82.7L226.7 88.1L221.3 93.5L215.9 88.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M263.7 72.6L269.1 78.0L263.7 83.4L258.3 78.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M306.0 71.9L311.4 77.3L306.0 82.7L300.6 77.3Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M348.3 94.1L353.7 99.5L348.3 104.9L342.9 99.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M390.7 144.1L396.1 149.5L390.7 154.9L385.3 149.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M433.0 187.5L438.4 192.9L433.0 198.3L427.6 192.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M475.3 206.1L480.7 211.5L475.3 216.9L469.9 211.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M517.7 198.9L523.1 204.3L517.7 209.7L512.3 204.3Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 175.3L565.4 180.7L560.0 186.1L554.6 180.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="306.0" y="66.3" text-anchor="middle" font-size="11">60,2 V</text>
        <line x1="52.0" y1="236.0" x2="560.0" y2="236.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="236.0" x2="52.0" y2="240.0" stroke="#b8b5ae"/>
        <text x="52.0" y="253.0" text-anchor="middle">0</text>
        <line x1="136.7" y1="236.0" x2="136.7" y2="240.0" stroke="#b8b5ae"/>
        <text x="136.7" y="253.0" text-anchor="middle">60</text>
        <line x1="221.3" y1="236.0" x2="221.3" y2="240.0" stroke="#b8b5ae"/>
        <text x="221.3" y="253.0" text-anchor="middle">120</text>
        <line x1="306.0" y1="236.0" x2="306.0" y2="240.0" stroke="#b8b5ae"/>
        <text x="306.0" y="253.0" text-anchor="middle">180</text>
        <line x1="390.7" y1="236.0" x2="390.7" y2="240.0" stroke="#b8b5ae"/>
        <text x="390.7" y="253.0" text-anchor="middle">240</text>
        <line x1="475.3" y1="236.0" x2="475.3" y2="240.0" stroke="#b8b5ae"/>
        <text x="475.3" y="253.0" text-anchor="middle">300</text>
        <line x1="560.0" y1="236.0" x2="560.0" y2="240.0" stroke="#b8b5ae"/>
        <text x="560.0" y="253.0" text-anchor="middle">360</text>
        <text x="306.0" y="272.0" text-anchor="middle">Phasenlage der Reflexion in Grad</text>
      </g>
    </svg>
  </div>
  <figcaption>Fehlangepasste Antenne auf 20 m, simuliert in 30-Grad-Schritten.</figcaption>
</figure>

Knapp wird es an einer fehlangepassten Antenne. Bei SWR 2 hängt die
Drainspitze davon ab, mit welcher Phase die Reflexion zurückkommt, also von der
Kabellänge. Bei 12 V erreicht sie im ungünstigsten Fall die 60 V. Deshalb hält
die Firmware die Versorgung bei höchstens 11 V, auf 20 m sind das 5,5 W, und
nimmt sie zurück, sobald sie ein höheres SWR misst. Die genauen Grenzen kamen
am 4. Dezember dazu (Abb. 43).

### Das Filter der Hüllkurve
{: #huellkurvenfilter}

Zwischen dem Abwärtswandler und der Endstufe sitzt das LC-Filter 4. Ordnung.
Es soll den 384-kHz-Takt des Wandlers um mehr als 80 dB dämpfen, es schafft
84 dB, und die Hüllkurve bis 20 kHz möglichst unverändert durchlassen. Wie
flach es dabei bleibt, hängt von der Last ab: Die Endstufe wirkt auf ihre
Versorgung wie ein Widerstand von 18,5 Ω auf 20 m, über alle Bänder 16,5 bis
18,6 Ω. Mein erster Entwurf war für 24 Ω gerechnet.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Verstärkung des Hüllkurvenfilters von 100 Hertz bis 40 Kilohertz, bezogen auf Gleichspannung, an der Last der Endstufe auf 20 m von 18,5 Ohm. Der erste Entwurf fällt bis 20 Kilohertz auf minus 2,0 dB ab, die Werte auf der Platine höchstens auf minus 0,46 dB. Darüber fallen beide weiter, um 3 dB bei 39 Kilohertz.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="38.0" y="16.0">nachgestimmt (auf der Platine)</text>
        <line x1="250.0" y1="12.0" x2="272.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="278.0" y="16.0">erster Entwurf</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Verstärkung in dB</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="235.8" x2="560.0" y2="235.8" stroke="#e8e5e0"/>
        <text x="45.0" y="239.8" text-anchor="end">−3</text>
        <line x1="52.0" y1="209.5" x2="560.0" y2="209.5" stroke="#e8e5e0"/>
        <line x1="52.0" y1="183.2" x2="560.0" y2="183.2" stroke="#e8e5e0"/>
        <text x="45.0" y="187.2" text-anchor="end">−2</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="130.8" x2="560.0" y2="130.8" stroke="#e8e5e0"/>
        <text x="45.0" y="134.8" text-anchor="end">−1</text>
        <line x1="52.0" y1="104.5" x2="560.0" y2="104.5" stroke="#e8e5e0"/>
        <line x1="52.0" y1="78.2" x2="560.0" y2="78.2" stroke="#e8e5e0"/>
        <text x="45.0" y="82.2" text-anchor="end">0</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="145.1" y1="52.0" x2="145.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="247.2" y1="52.0" x2="247.2" y2="262.0" stroke="#e8e5e0"/>
        <line x1="340.4" y1="52.0" x2="340.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="442.5" y1="52.0" x2="442.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="501.2" y1="52.0" x2="501.2" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="501.2" y1="52.0" x2="501.2" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="496.2" y="66.0" text-anchor="end" font-size="11">Hüllkurve bis 20 kHz</text>
        <path d="M52.0 78.2L52.5 78.3L53.0 78.3L53.5 78.3L54.0 78.3L54.4 78.3L54.9 78.3L55.4 78.3L55.9 78.3L56.4 78.3L56.9 78.3L57.4 78.3L57.9 78.3L58.4 78.3L58.8 78.3L59.3 78.3L59.8 78.3L60.3 78.3L60.8 78.3L61.3 78.3L61.8 78.3L62.3 78.3L62.7 78.3L63.2 78.3L63.7 78.3L64.2 78.3L64.7 78.3L65.2 78.3L65.7 78.3L66.2 78.3L66.7 78.3L67.1 78.3L67.6 78.3L68.1 78.3L68.6 78.3L69.1 78.3L69.6 78.3L70.1 78.3L70.6 78.3L71.1 78.3L71.5 78.3L72.0 78.3L72.5 78.3L73.0 78.3L73.5 78.3L74.0 78.3L74.5 78.3L75.0 78.3L75.4 78.3L75.9 78.3L76.4 78.3L76.9 78.3L77.4 78.3L77.9 78.3L78.4 78.3L78.9 78.3L79.4 78.3L79.8 78.3L80.3 78.3L80.8 78.3L81.3 78.3L81.8 78.3L82.3 78.3L82.8 78.3L83.3 78.3L83.8 78.3L84.2 78.3L84.7 78.3L85.2 78.3L85.7 78.3L86.2 78.3L86.7 78.3L87.2 78.3L87.7 78.3L88.1 78.3L88.6 78.3L89.1 78.3L89.6 78.3L90.1 78.3L90.6 78.3L91.1 78.3L91.6 78.3L92.1 78.3L92.5 78.3L93.0 78.3L93.5 78.3L94.0 78.3L94.5 78.3L95.0 78.3L95.5 78.3L96.0 78.3L96.5 78.3L96.9 78.3L97.4 78.3L97.9 78.3L98.4 78.3L98.9 78.3L99.4 78.3L99.9 78.3L100.4 78.3L100.8 78.3L101.3 78.3L101.8 78.3L102.3 78.3L102.8 78.3L103.3 78.3L103.8 78.3L104.3 78.3L104.8 78.3L105.2 78.3L105.7 78.3L106.2 78.3L106.7 78.3L107.2 78.3L107.7 78.3L108.2 78.3L108.7 78.3L109.2 78.3L109.6 78.3L110.1 78.3L110.6 78.3L111.1 78.3L111.6 78.3L112.1 78.3L112.6 78.3L113.1 78.3L113.5 78.3L114.0 78.3L114.5 78.3L115.0 78.3L115.5 78.3L116.0 78.3L116.5 78.3L117.0 78.3L117.5 78.3L117.9 78.3L118.4 78.3L118.9 78.3L119.4 78.3L119.9 78.3L120.4 78.3L120.9 78.3L121.4 78.3L121.9 78.3L122.3 78.3L122.8 78.3L123.3 78.3L123.8 78.3L124.3 78.3L124.8 78.3L125.3 78.3L125.8 78.3L126.2 78.3L126.7 78.3L127.2 78.3L127.7 78.3L128.2 78.3L128.7 78.3L129.2 78.3L129.7 78.3L130.2 78.3L130.6 78.3L131.1 78.3L131.6 78.3L132.1 78.3L132.6 78.3L133.1 78.3L133.6 78.3L134.1 78.3L134.6 78.3L135.0 78.3L135.5 78.3L136.0 78.3L136.5 78.3L137.0 78.3L137.5 78.3L138.0 78.3L138.5 78.3L138.9 78.3L139.4 78.3L139.9 78.3L140.4 78.3L140.9 78.3L141.4 78.3L141.9 78.3L142.4 78.3L142.9 78.3L143.3 78.3L143.8 78.3L144.3 78.3L144.8 78.3L145.3 78.3L145.8 78.3L146.3 78.3L146.8 78.3L147.3 78.3L147.7 78.3L148.2 78.3L148.7 78.3L149.2 78.3L149.7 78.3L150.2 78.3L150.7 78.3L151.2 78.3L151.7 78.3L152.1 78.3L152.6 78.3L153.1 78.3L153.6 78.3L154.1 78.3L154.6 78.3L155.1 78.3L155.6 78.3L156.0 78.3L156.5 78.3L157.0 78.3L157.5 78.3L158.0 78.3L158.5 78.3L159.0 78.3L159.5 78.3L160.0 78.3L160.4 78.3L160.9 78.3L161.4 78.3L161.9 78.3L162.4 78.3L162.9 78.3L163.4 78.3L163.9 78.3L164.4 78.3L164.8 78.3L165.3 78.3L165.8 78.4L166.3 78.4L166.8 78.4L167.3 78.4L167.8 78.4L168.3 78.4L168.7 78.4L169.2 78.4L169.7 78.4L170.2 78.4L170.7 78.4L171.2 78.4L171.7 78.4L172.2 78.4L172.7 78.4L173.1 78.4L173.6 78.4L174.1 78.4L174.6 78.4L175.1 78.4L175.6 78.4L176.1 78.4L176.6 78.4L177.1 78.4L177.5 78.4L178.0 78.4L178.5 78.4L179.0 78.4L179.5 78.4L180.0 78.4L180.5 78.4L181.0 78.4L181.4 78.4L181.9 78.4L182.4 78.4L182.9 78.4L183.4 78.4L183.9 78.4L184.4 78.4L184.9 78.4L185.4 78.4L185.8 78.4L186.3 78.4L186.8 78.4L187.3 78.4L187.8 78.4L188.3 78.4L188.8 78.4L189.3 78.4L189.8 78.4L190.2 78.4L190.7 78.4L191.2 78.4L191.7 78.4L192.2 78.4L192.7 78.4L193.2 78.4L193.7 78.5L194.1 78.5L194.6 78.5L195.1 78.5L195.6 78.5L196.1 78.5L196.6 78.5L197.1 78.5L197.6 78.5L198.1 78.5L198.5 78.5L199.0 78.5L199.5 78.5L200.0 78.5L200.5 78.5L201.0 78.5L201.5 78.5L202.0 78.5L202.5 78.5L202.9 78.5L203.4 78.5L203.9 78.5L204.4 78.5L204.9 78.5L205.4 78.5L205.9 78.5L206.4 78.5L206.8 78.5L207.3 78.5L207.8 78.5L208.3 78.5L208.8 78.5L209.3 78.5L209.8 78.5L210.3 78.6L210.8 78.6L211.2 78.6L211.7 78.6L212.2 78.6L212.7 78.6L213.2 78.6L213.7 78.6L214.2 78.6L214.7 78.6L215.2 78.6L215.6 78.6L216.1 78.6L216.6 78.6L217.1 78.6L217.6 78.6L218.1 78.6L218.6 78.6L219.1 78.6L219.5 78.6L220.0 78.6L220.5 78.6L221.0 78.6L221.5 78.6L222.0 78.6L222.5 78.7L223.0 78.7L223.5 78.7L223.9 78.7L224.4 78.7L224.9 78.7L225.4 78.7L225.9 78.7L226.4 78.7L226.9 78.7L227.4 78.7L227.9 78.7L228.3 78.7L228.8 78.7L229.3 78.7L229.8 78.7L230.3 78.7L230.8 78.7L231.3 78.7L231.8 78.8L232.2 78.8L232.7 78.8L233.2 78.8L233.7 78.8L234.2 78.8L234.7 78.8L235.2 78.8L235.7 78.8L236.2 78.8L236.6 78.8L237.1 78.8L237.6 78.8L238.1 78.8L238.6 78.8L239.1 78.9L239.6 78.9L240.1 78.9L240.6 78.9L241.0 78.9L241.5 78.9L242.0 78.9L242.5 78.9L243.0 78.9L243.5 78.9L244.0 78.9L244.5 78.9L245.0 78.9L245.4 78.9L245.9 79.0L246.4 79.0L246.9 79.0L247.4 79.0L247.9 79.0L248.4 79.0L248.9 79.0L249.3 79.0L249.8 79.0L250.3 79.0L250.8 79.0L251.3 79.1L251.8 79.1L252.3 79.1L252.8 79.1L253.3 79.1L253.7 79.1L254.2 79.1L254.7 79.1L255.2 79.1L255.7 79.1L256.2 79.2L256.7 79.2L257.2 79.2L257.7 79.2L258.1 79.2L258.6 79.2L259.1 79.2L259.6 79.2L260.1 79.2L260.6 79.2L261.1 79.3L261.6 79.3L262.0 79.3L262.5 79.3L263.0 79.3L263.5 79.3L264.0 79.3L264.5 79.3L265.0 79.4L265.5 79.4L266.0 79.4L266.4 79.4L266.9 79.4L267.4 79.4L267.9 79.4L268.4 79.5L268.9 79.5L269.4 79.5L269.9 79.5L270.4 79.5L270.8 79.5L271.3 79.5L271.8 79.6L272.3 79.6L272.8 79.6L273.3 79.6L273.8 79.6L274.3 79.6L274.7 79.6L275.2 79.7L275.7 79.7L276.2 79.7L276.7 79.7L277.2 79.7L277.7 79.7L278.2 79.8L278.7 79.8L279.1 79.8L279.6 79.8L280.1 79.8L280.6 79.9L281.1 79.9L281.6 79.9L282.1 79.9L282.6 79.9L283.1 79.9L283.5 80.0L284.0 80.0L284.5 80.0L285.0 80.0L285.5 80.0L286.0 80.1L286.5 80.1L287.0 80.1L287.4 80.1L287.9 80.2L288.4 80.2L288.9 80.2L289.4 80.2L289.9 80.2L290.4 80.3L290.9 80.3L291.4 80.3L291.8 80.3L292.3 80.4L292.8 80.4L293.3 80.4L293.8 80.4L294.3 80.5L294.8 80.5L295.3 80.5L295.8 80.5L296.2 80.6L296.7 80.6L297.2 80.6L297.7 80.6L298.2 80.7L298.7 80.7L299.2 80.7L299.7 80.8L300.1 80.8L300.6 80.8L301.1 80.8L301.6 80.9L302.1 80.9L302.6 80.9L303.1 81.0L303.6 81.0L304.1 81.0L304.5 81.1L305.0 81.1L305.5 81.1L306.0 81.2L306.5 81.2L307.0 81.2L307.5 81.3L308.0 81.3L308.5 81.3L308.9 81.4L309.4 81.4L309.9 81.4L310.4 81.5L310.9 81.5L311.4 81.5L311.9 81.6L312.4 81.6L312.8 81.7L313.3 81.7L313.8 81.7L314.3 81.8L314.8 81.8L315.3 81.9L315.8 81.9L316.3 81.9L316.8 82.0L317.2 82.0L317.7 82.1L318.2 82.1L318.7 82.2L319.2 82.2L319.7 82.2L320.2 82.3L320.7 82.3L321.2 82.4L321.6 82.4L322.1 82.5L322.6 82.5L323.1 82.6L323.6 82.6L324.1 82.7L324.6 82.7L325.1 82.8L325.5 82.8L326.0 82.9L326.5 82.9L327.0 83.0L327.5 83.0L328.0 83.1L328.5 83.2L329.0 83.2L329.5 83.3L329.9 83.3L330.4 83.4L330.9 83.4L331.4 83.5L331.9 83.6L332.4 83.6L332.9 83.7L333.4 83.7L333.9 83.8L334.3 83.9L334.8 83.9L335.3 84.0L335.8 84.1L336.3 84.1L336.8 84.2L337.3 84.3L337.8 84.3L338.3 84.4L338.7 84.5L339.2 84.5L339.7 84.6L340.2 84.7L340.7 84.7L341.2 84.8L341.7 84.9L342.2 85.0L342.6 85.0L343.1 85.1L343.6 85.2L344.1 85.3L344.6 85.4L345.1 85.4L345.6 85.5L346.1 85.6L346.6 85.7L347.0 85.8L347.5 85.8L348.0 85.9L348.5 86.0L349.0 86.1L349.5 86.2L350.0 86.3L350.5 86.4L351.0 86.5L351.4 86.5L351.9 86.6L352.4 86.7L352.9 86.8L353.4 86.9L353.9 87.0L354.4 87.1L354.9 87.2L355.3 87.3L355.8 87.4L356.3 87.5L356.8 87.6L357.3 87.7L357.8 87.8L358.3 87.9L358.8 88.0L359.3 88.2L359.7 88.3L360.2 88.4L360.7 88.5L361.2 88.6L361.7 88.7L362.2 88.8L362.7 88.9L363.2 89.1L363.7 89.2L364.1 89.3L364.6 89.4L365.1 89.6L365.6 89.7L366.1 89.8L366.6 89.9L367.1 90.1L367.6 90.2L368.0 90.3L368.5 90.4L369.0 90.6L369.5 90.7L370.0 90.9L370.5 91.0L371.0 91.1L371.5 91.3L372.0 91.4L372.4 91.6L372.9 91.7L373.4 91.8L373.9 92.0L374.4 92.1L374.9 92.3L375.4 92.4L375.9 92.6L376.4 92.8L376.8 92.9L377.3 93.1L377.8 93.2L378.3 93.4L378.8 93.6L379.3 93.7L379.8 93.9L380.3 94.1L380.7 94.2L381.2 94.4L381.7 94.6L382.2 94.7L382.7 94.9L383.2 95.1L383.7 95.3L384.2 95.5L384.7 95.7L385.1 95.8L385.6 96.0L386.1 96.2L386.6 96.4L387.1 96.6L387.6 96.8L388.1 97.0L388.6 97.2L389.1 97.4L389.5 97.6L390.0 97.8L390.5 98.0L391.0 98.2L391.5 98.4L392.0 98.6L392.5 98.8L393.0 99.1L393.4 99.3L393.9 99.5L394.4 99.7L394.9 99.9L395.4 100.2L395.9 100.4L396.4 100.6L396.9 100.9L397.4 101.1L397.8 101.3L398.3 101.6L398.8 101.8L399.3 102.1L399.8 102.3L400.3 102.5L400.8 102.8L401.3 103.1L401.8 103.3L402.2 103.6L402.7 103.8L403.2 104.1L403.7 104.3L404.2 104.6L404.7 104.9L405.2 105.1L405.7 105.4L406.1 105.7L406.6 106.0L407.1 106.3L407.6 106.5L408.1 106.8L408.6 107.1L409.1 107.4L409.6 107.7L410.1 108.0L410.5 108.3L411.0 108.6L411.5 108.9L412.0 109.2L412.5 109.5L413.0 109.8L413.5 110.1L414.0 110.4L414.5 110.7L414.9 111.1L415.4 111.4L415.9 111.7L416.4 112.0L416.9 112.4L417.4 112.7L417.9 113.0L418.4 113.4L418.8 113.7L419.3 114.0L419.8 114.4L420.3 114.7L420.8 115.1L421.3 115.4L421.8 115.8L422.3 116.1L422.8 116.5L423.2 116.9L423.7 117.2L424.2 117.6L424.7 118.0L425.2 118.3L425.7 118.7L426.2 119.1L426.7 119.5L427.2 119.9L427.6 120.3L428.1 120.6L428.6 121.0L429.1 121.4L429.6 121.8L430.1 122.2L430.6 122.6L431.1 123.0L431.6 123.4L432.0 123.8L432.5 124.3L433.0 124.7L433.5 125.1L434.0 125.5L434.5 125.9L435.0 126.3L435.5 126.8L435.9 127.2L436.4 127.6L436.9 128.1L437.4 128.5L437.9 128.9L438.4 129.4L438.9 129.8L439.4 130.3L439.9 130.7L440.3 131.2L440.8 131.6L441.3 132.1L441.8 132.5L442.3 133.0L442.8 133.5L443.3 133.9L443.8 134.4L444.3 134.8L444.7 135.3L445.2 135.8L445.7 136.3L446.2 136.7L446.7 137.2L447.2 137.7L447.7 138.2L448.2 138.7L448.6 139.1L449.1 139.6L449.6 140.1L450.1 140.6L450.6 141.1L451.1 141.6L451.6 142.1L452.1 142.6L452.6 143.1L453.0 143.6L453.5 144.1L454.0 144.6L454.5 145.1L455.0 145.6L455.5 146.1L456.0 146.6L456.5 147.1L457.0 147.6L457.4 148.1L457.9 148.6L458.4 149.2L458.9 149.7L459.4 150.2L459.9 150.7L460.4 151.2L460.9 151.7L461.3 152.2L461.8 152.8L462.3 153.3L462.8 153.8L463.3 154.3L463.8 154.8L464.3 155.3L464.8 155.8L465.3 156.4L465.7 156.9L466.2 157.4L466.7 157.9L467.2 158.4L467.7 158.9L468.2 159.4L468.7 159.9L469.2 160.4L469.7 161.0L470.1 161.5L470.6 162.0L471.1 162.5L471.6 163.0L472.1 163.5L472.6 164.0L473.1 164.5L473.6 165.0L474.0 165.4L474.5 165.9L475.0 166.4L475.5 166.9L476.0 167.4L476.5 167.9L477.0 168.3L477.5 168.8L478.0 169.3L478.4 169.8L478.9 170.2L479.4 170.7L479.9 171.1L480.4 171.6L480.9 172.0L481.4 172.5L481.9 172.9L482.4 173.3L482.8 173.8L483.3 174.2L483.8 174.6L484.3 175.0L484.8 175.4L485.3 175.8L485.8 176.2L486.3 176.6L486.7 177.0L487.2 177.4L487.7 177.7L488.2 178.1L488.7 178.4L489.2 178.8L489.7 179.1L490.2 179.5L490.7 179.8L491.1 180.1L491.6 180.4L492.1 180.7L492.6 181.0L493.1 181.3L493.6 181.6L494.1 181.8L494.6 182.1L495.1 182.3L495.5 182.5L496.0 182.8L496.5 183.0L497.0 183.2L497.5 183.4L498.0 183.5L498.5 183.7L499.0 183.9L499.4 184.0L499.9 184.1L500.4 184.2L500.9 184.4L501.4 184.4L501.9 184.5L502.4 184.6L502.9 184.6L503.4 184.7L503.8 184.7L504.3 184.7L504.8 184.7L505.3 184.7L505.8 184.6L506.3 184.6L506.8 184.5L507.3 184.4L507.8 184.3L508.2 184.2L508.7 184.0L509.2 183.9L509.7 183.7L510.2 183.5L510.7 183.3L511.2 183.1L511.7 182.8L512.1 182.6L512.6 182.3L513.1 182.0L513.6 181.6L514.1 181.3L514.6 180.9L515.1 180.6L515.6 180.2L516.1 179.7L516.5 179.3L517.0 178.8L517.5 178.3L518.0 177.8L518.5 177.3L519.0 176.8L519.5 176.2L520.0 175.6L520.5 175.0L520.9 174.4L521.4 173.8L521.9 173.1L522.4 172.4L522.9 171.7L523.4 171.0L523.9 170.3L524.4 169.5L524.9 168.8L525.3 168.0L525.8 167.2L526.3 166.4L526.8 165.6L527.3 164.7L527.8 163.9L528.3 163.0L528.8 162.2L529.2 161.3L529.7 160.5L530.2 159.6L530.7 158.7L531.2 157.8L531.7 157.0L532.2 156.1L532.7 155.2L533.2 154.4L533.6 153.6L534.1 152.8L534.6 152.0L535.1 151.2L535.6 150.5L536.1 149.8L536.6 149.1L537.1 148.5L537.6 147.9L538.0 147.4L538.5 146.9L539.0 146.5L539.5 146.2L540.0 145.9L540.5 145.7L541.0 145.6L541.5 145.6L541.9 145.8L542.4 146.0L542.9 146.3L543.4 146.8L543.9 147.4L544.4 148.1L544.9 149.0L545.4 150.1L545.9 151.3L546.3 152.7L546.8 154.3L547.3 156.0L547.8 158.0L548.3 160.2L548.8 162.6L549.3 165.2L549.8 168.0L550.3 171.0L550.7 174.3L551.2 177.9L551.7 181.6L552.2 185.7L552.7 189.9L553.2 194.5L553.7 199.2L554.2 204.2L554.6 209.5L555.1 215.0L555.6 220.8L556.1 226.8L556.6 233.1L557.1 239.6L557.6 246.3L558.1 253.2L558.6 260.4L559.0 262.0L559.5 262.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 78.2L52.5 78.3L53.0 78.3L53.5 78.3L54.0 78.3L54.4 78.3L54.9 78.3L55.4 78.3L55.9 78.3L56.4 78.3L56.9 78.3L57.4 78.3L57.9 78.3L58.4 78.3L58.8 78.3L59.3 78.3L59.8 78.3L60.3 78.3L60.8 78.3L61.3 78.3L61.8 78.3L62.3 78.3L62.7 78.3L63.2 78.3L63.7 78.3L64.2 78.3L64.7 78.3L65.2 78.3L65.7 78.3L66.2 78.3L66.7 78.3L67.1 78.3L67.6 78.3L68.1 78.3L68.6 78.3L69.1 78.3L69.6 78.3L70.1 78.3L70.6 78.3L71.1 78.3L71.5 78.3L72.0 78.3L72.5 78.3L73.0 78.3L73.5 78.3L74.0 78.3L74.5 78.3L75.0 78.3L75.4 78.3L75.9 78.3L76.4 78.3L76.9 78.3L77.4 78.3L77.9 78.3L78.4 78.3L78.9 78.3L79.4 78.3L79.8 78.3L80.3 78.3L80.8 78.3L81.3 78.3L81.8 78.3L82.3 78.3L82.8 78.3L83.3 78.3L83.8 78.3L84.2 78.3L84.7 78.3L85.2 78.3L85.7 78.3L86.2 78.3L86.7 78.3L87.2 78.3L87.7 78.3L88.1 78.3L88.6 78.3L89.1 78.3L89.6 78.3L90.1 78.3L90.6 78.3L91.1 78.3L91.6 78.3L92.1 78.3L92.5 78.3L93.0 78.3L93.5 78.3L94.0 78.3L94.5 78.3L95.0 78.3L95.5 78.3L96.0 78.3L96.5 78.3L96.9 78.3L97.4 78.3L97.9 78.3L98.4 78.3L98.9 78.3L99.4 78.3L99.9 78.3L100.4 78.3L100.8 78.3L101.3 78.3L101.8 78.3L102.3 78.3L102.8 78.3L103.3 78.3L103.8 78.3L104.3 78.3L104.8 78.3L105.2 78.3L105.7 78.3L106.2 78.3L106.7 78.3L107.2 78.3L107.7 78.3L108.2 78.3L108.7 78.3L109.2 78.3L109.6 78.3L110.1 78.3L110.6 78.3L111.1 78.3L111.6 78.3L112.1 78.3L112.6 78.3L113.1 78.3L113.5 78.3L114.0 78.3L114.5 78.3L115.0 78.3L115.5 78.3L116.0 78.3L116.5 78.3L117.0 78.3L117.5 78.3L117.9 78.3L118.4 78.3L118.9 78.3L119.4 78.3L119.9 78.3L120.4 78.3L120.9 78.3L121.4 78.3L121.9 78.3L122.3 78.3L122.8 78.3L123.3 78.3L123.8 78.3L124.3 78.3L124.8 78.3L125.3 78.3L125.8 78.3L126.2 78.3L126.7 78.3L127.2 78.3L127.7 78.3L128.2 78.3L128.7 78.3L129.2 78.3L129.7 78.3L130.2 78.3L130.6 78.3L131.1 78.3L131.6 78.3L132.1 78.3L132.6 78.3L133.1 78.3L133.6 78.3L134.1 78.3L134.6 78.3L135.0 78.3L135.5 78.3L136.0 78.3L136.5 78.3L137.0 78.3L137.5 78.3L138.0 78.3L138.5 78.3L138.9 78.3L139.4 78.3L139.9 78.3L140.4 78.3L140.9 78.3L141.4 78.3L141.9 78.3L142.4 78.3L142.9 78.3L143.3 78.3L143.8 78.3L144.3 78.3L144.8 78.3L145.3 78.3L145.8 78.3L146.3 78.3L146.8 78.3L147.3 78.3L147.7 78.3L148.2 78.3L148.7 78.3L149.2 78.3L149.7 78.3L150.2 78.3L150.7 78.3L151.2 78.3L151.7 78.3L152.1 78.3L152.6 78.3L153.1 78.3L153.6 78.3L154.1 78.3L154.6 78.3L155.1 78.3L155.6 78.3L156.0 78.3L156.5 78.3L157.0 78.3L157.5 78.3L158.0 78.3L158.5 78.3L159.0 78.3L159.5 78.3L160.0 78.3L160.4 78.3L160.9 78.3L161.4 78.3L161.9 78.3L162.4 78.3L162.9 78.3L163.4 78.3L163.9 78.3L164.4 78.3L164.8 78.3L165.3 78.3L165.8 78.3L166.3 78.3L166.8 78.3L167.3 78.3L167.8 78.3L168.3 78.3L168.7 78.3L169.2 78.3L169.7 78.3L170.2 78.3L170.7 78.3L171.2 78.3L171.7 78.3L172.2 78.3L172.7 78.3L173.1 78.3L173.6 78.3L174.1 78.3L174.6 78.3L175.1 78.3L175.6 78.3L176.1 78.3L176.6 78.3L177.1 78.3L177.5 78.3L178.0 78.3L178.5 78.3L179.0 78.3L179.5 78.3L180.0 78.3L180.5 78.3L181.0 78.3L181.4 78.3L181.9 78.3L182.4 78.3L182.9 78.3L183.4 78.3L183.9 78.3L184.4 78.3L184.9 78.3L185.4 78.3L185.8 78.3L186.3 78.3L186.8 78.3L187.3 78.3L187.8 78.3L188.3 78.3L188.8 78.3L189.3 78.3L189.8 78.3L190.2 78.3L190.7 78.3L191.2 78.3L191.7 78.3L192.2 78.3L192.7 78.3L193.2 78.3L193.7 78.3L194.1 78.3L194.6 78.3L195.1 78.3L195.6 78.3L196.1 78.3L196.6 78.3L197.1 78.3L197.6 78.3L198.1 78.3L198.5 78.3L199.0 78.3L199.5 78.3L200.0 78.3L200.5 78.3L201.0 78.3L201.5 78.3L202.0 78.3L202.5 78.3L202.9 78.3L203.4 78.3L203.9 78.3L204.4 78.3L204.9 78.3L205.4 78.3L205.9 78.3L206.4 78.3L206.8 78.3L207.3 78.3L207.8 78.3L208.3 78.3L208.8 78.3L209.3 78.3L209.8 78.3L210.3 78.3L210.8 78.3L211.2 78.3L211.7 78.3L212.2 78.3L212.7 78.3L213.2 78.3L213.7 78.3L214.2 78.3L214.7 78.3L215.2 78.3L215.6 78.3L216.1 78.3L216.6 78.4L217.1 78.4L217.6 78.4L218.1 78.4L218.6 78.4L219.1 78.4L219.5 78.4L220.0 78.4L220.5 78.4L221.0 78.4L221.5 78.4L222.0 78.4L222.5 78.4L223.0 78.4L223.5 78.4L223.9 78.4L224.4 78.4L224.9 78.4L225.4 78.4L225.9 78.4L226.4 78.4L226.9 78.4L227.4 78.4L227.9 78.4L228.3 78.4L228.8 78.4L229.3 78.4L229.8 78.4L230.3 78.4L230.8 78.4L231.3 78.4L231.8 78.4L232.2 78.4L232.7 78.4L233.2 78.4L233.7 78.4L234.2 78.4L234.7 78.4L235.2 78.4L235.7 78.4L236.2 78.4L236.6 78.4L237.1 78.4L237.6 78.4L238.1 78.4L238.6 78.4L239.1 78.4L239.6 78.4L240.1 78.4L240.6 78.4L241.0 78.4L241.5 78.4L242.0 78.4L242.5 78.4L243.0 78.4L243.5 78.4L244.0 78.4L244.5 78.4L245.0 78.4L245.4 78.4L245.9 78.5L246.4 78.5L246.9 78.5L247.4 78.5L247.9 78.5L248.4 78.5L248.9 78.5L249.3 78.5L249.8 78.5L250.3 78.5L250.8 78.5L251.3 78.5L251.8 78.5L252.3 78.5L252.8 78.5L253.3 78.5L253.7 78.5L254.2 78.5L254.7 78.5L255.2 78.5L255.7 78.5L256.2 78.5L256.7 78.5L257.2 78.5L257.7 78.5L258.1 78.5L258.6 78.5L259.1 78.5L259.6 78.5L260.1 78.5L260.6 78.5L261.1 78.5L261.6 78.5L262.0 78.5L262.5 78.5L263.0 78.6L263.5 78.6L264.0 78.6L264.5 78.6L265.0 78.6L265.5 78.6L266.0 78.6L266.4 78.6L266.9 78.6L267.4 78.6L267.9 78.6L268.4 78.6L268.9 78.6L269.4 78.6L269.9 78.6L270.4 78.6L270.8 78.6L271.3 78.6L271.8 78.6L272.3 78.6L272.8 78.6L273.3 78.6L273.8 78.6L274.3 78.6L274.7 78.6L275.2 78.7L275.7 78.7L276.2 78.7L276.7 78.7L277.2 78.7L277.7 78.7L278.2 78.7L278.7 78.7L279.1 78.7L279.6 78.7L280.1 78.7L280.6 78.7L281.1 78.7L281.6 78.7L282.1 78.7L282.6 78.7L283.1 78.7L283.5 78.7L284.0 78.7L284.5 78.8L285.0 78.8L285.5 78.8L286.0 78.8L286.5 78.8L287.0 78.8L287.4 78.8L287.9 78.8L288.4 78.8L288.9 78.8L289.4 78.8L289.9 78.8L290.4 78.8L290.9 78.8L291.4 78.8L291.8 78.8L292.3 78.9L292.8 78.9L293.3 78.9L293.8 78.9L294.3 78.9L294.8 78.9L295.3 78.9L295.8 78.9L296.2 78.9L296.7 78.9L297.2 78.9L297.7 78.9L298.2 78.9L298.7 78.9L299.2 79.0L299.7 79.0L300.1 79.0L300.6 79.0L301.1 79.0L301.6 79.0L302.1 79.0L302.6 79.0L303.1 79.0L303.6 79.0L304.1 79.0L304.5 79.1L305.0 79.1L305.5 79.1L306.0 79.1L306.5 79.1L307.0 79.1L307.5 79.1L308.0 79.1L308.5 79.1L308.9 79.1L309.4 79.1L309.9 79.2L310.4 79.2L310.9 79.2L311.4 79.2L311.9 79.2L312.4 79.2L312.8 79.2L313.3 79.2L313.8 79.2L314.3 79.3L314.8 79.3L315.3 79.3L315.8 79.3L316.3 79.3L316.8 79.3L317.2 79.3L317.7 79.3L318.2 79.4L318.7 79.4L319.2 79.4L319.7 79.4L320.2 79.4L320.7 79.4L321.2 79.4L321.6 79.4L322.1 79.5L322.6 79.5L323.1 79.5L323.6 79.5L324.1 79.5L324.6 79.5L325.1 79.5L325.5 79.6L326.0 79.6L326.5 79.6L327.0 79.6L327.5 79.6L328.0 79.6L328.5 79.7L329.0 79.7L329.5 79.7L329.9 79.7L330.4 79.7L330.9 79.7L331.4 79.7L331.9 79.8L332.4 79.8L332.9 79.8L333.4 79.8L333.9 79.8L334.3 79.9L334.8 79.9L335.3 79.9L335.8 79.9L336.3 79.9L336.8 79.9L337.3 80.0L337.8 80.0L338.3 80.0L338.7 80.0L339.2 80.0L339.7 80.1L340.2 80.1L340.7 80.1L341.2 80.1L341.7 80.1L342.2 80.2L342.6 80.2L343.1 80.2L343.6 80.2L344.1 80.3L344.6 80.3L345.1 80.3L345.6 80.3L346.1 80.4L346.6 80.4L347.0 80.4L347.5 80.4L348.0 80.4L348.5 80.5L349.0 80.5L349.5 80.5L350.0 80.5L350.5 80.6L351.0 80.6L351.4 80.6L351.9 80.7L352.4 80.7L352.9 80.7L353.4 80.7L353.9 80.8L354.4 80.8L354.9 80.8L355.3 80.8L355.8 80.9L356.3 80.9L356.8 80.9L357.3 81.0L357.8 81.0L358.3 81.0L358.8 81.1L359.3 81.1L359.7 81.1L360.2 81.2L360.7 81.2L361.2 81.2L361.7 81.2L362.2 81.3L362.7 81.3L363.2 81.3L363.7 81.4L364.1 81.4L364.6 81.5L365.1 81.5L365.6 81.5L366.1 81.6L366.6 81.6L367.1 81.6L367.6 81.7L368.0 81.7L368.5 81.7L369.0 81.8L369.5 81.8L370.0 81.9L370.5 81.9L371.0 81.9L371.5 82.0L372.0 82.0L372.4 82.1L372.9 82.1L373.4 82.1L373.9 82.2L374.4 82.2L374.9 82.3L375.4 82.3L375.9 82.4L376.4 82.4L376.8 82.5L377.3 82.5L377.8 82.5L378.3 82.6L378.8 82.6L379.3 82.7L379.8 82.7L380.3 82.8L380.7 82.8L381.2 82.9L381.7 82.9L382.2 83.0L382.7 83.0L383.2 83.1L383.7 83.1L384.2 83.2L384.7 83.2L385.1 83.3L385.6 83.4L386.1 83.4L386.6 83.5L387.1 83.5L387.6 83.6L388.1 83.6L388.6 83.7L389.1 83.7L389.5 83.8L390.0 83.9L390.5 83.9L391.0 84.0L391.5 84.0L392.0 84.1L392.5 84.2L393.0 84.2L393.4 84.3L393.9 84.4L394.4 84.4L394.9 84.5L395.4 84.5L395.9 84.6L396.4 84.7L396.9 84.7L397.4 84.8L397.8 84.9L398.3 84.9L398.8 85.0L399.3 85.1L399.8 85.2L400.3 85.2L400.8 85.3L401.3 85.4L401.8 85.4L402.2 85.5L402.7 85.6L403.2 85.7L403.7 85.7L404.2 85.8L404.7 85.9L405.2 86.0L405.7 86.1L406.1 86.1L406.6 86.2L407.1 86.3L407.6 86.4L408.1 86.5L408.6 86.5L409.1 86.6L409.6 86.7L410.1 86.8L410.5 86.9L411.0 87.0L411.5 87.1L412.0 87.1L412.5 87.2L413.0 87.3L413.5 87.4L414.0 87.5L414.5 87.6L414.9 87.7L415.4 87.8L415.9 87.9L416.4 88.0L416.9 88.0L417.4 88.1L417.9 88.2L418.4 88.3L418.8 88.4L419.3 88.5L419.8 88.6L420.3 88.7L420.8 88.8L421.3 88.9L421.8 89.0L422.3 89.1L422.8 89.2L423.2 89.3L423.7 89.4L424.2 89.5L424.7 89.6L425.2 89.8L425.7 89.9L426.2 90.0L426.7 90.1L427.2 90.2L427.6 90.3L428.1 90.4L428.6 90.5L429.1 90.6L429.6 90.7L430.1 90.8L430.6 91.0L431.1 91.1L431.6 91.2L432.0 91.3L432.5 91.4L433.0 91.5L433.5 91.6L434.0 91.8L434.5 91.9L435.0 92.0L435.5 92.1L435.9 92.2L436.4 92.4L436.9 92.5L437.4 92.6L437.9 92.7L438.4 92.8L438.9 93.0L439.4 93.1L439.9 93.2L440.3 93.3L440.8 93.5L441.3 93.6L441.8 93.7L442.3 93.8L442.8 94.0L443.3 94.1L443.8 94.2L444.3 94.3L444.7 94.5L445.2 94.6L445.7 94.7L446.2 94.8L446.7 95.0L447.2 95.1L447.7 95.2L448.2 95.3L448.6 95.5L449.1 95.6L449.6 95.7L450.1 95.9L450.6 96.0L451.1 96.1L451.6 96.2L452.1 96.4L452.6 96.5L453.0 96.6L453.5 96.7L454.0 96.9L454.5 97.0L455.0 97.1L455.5 97.2L456.0 97.4L456.5 97.5L457.0 97.6L457.4 97.7L457.9 97.9L458.4 98.0L458.9 98.1L459.4 98.2L459.9 98.4L460.4 98.5L460.9 98.6L461.3 98.7L461.8 98.8L462.3 98.9L462.8 99.1L463.3 99.2L463.8 99.3L464.3 99.4L464.8 99.5L465.3 99.6L465.7 99.7L466.2 99.8L466.7 100.0L467.2 100.1L467.7 100.2L468.2 100.3L468.7 100.4L469.2 100.5L469.7 100.6L470.1 100.6L470.6 100.7L471.1 100.8L471.6 100.9L472.1 101.0L472.6 101.1L473.1 101.2L473.6 101.3L474.0 101.3L474.5 101.4L475.0 101.5L475.5 101.5L476.0 101.6L476.5 101.7L477.0 101.7L477.5 101.8L478.0 101.9L478.4 101.9L478.9 102.0L479.4 102.0L479.9 102.0L480.4 102.1L480.9 102.1L481.4 102.1L481.9 102.2L482.4 102.2L482.8 102.2L483.3 102.2L483.8 102.2L484.3 102.2L484.8 102.3L485.3 102.2L485.8 102.2L486.3 102.2L486.7 102.2L487.2 102.2L487.7 102.2L488.2 102.1L488.7 102.1L489.2 102.1L489.7 102.0L490.2 102.0L490.7 101.9L491.1 101.8L491.6 101.8L492.1 101.7L492.6 101.6L493.1 101.5L493.6 101.4L494.1 101.3L494.6 101.2L495.1 101.1L495.5 101.0L496.0 100.9L496.5 100.7L497.0 100.6L497.5 100.4L498.0 100.3L498.5 100.1L499.0 100.0L499.4 99.8L499.9 99.6L500.4 99.4L500.9 99.2L501.4 99.0L501.9 98.8L502.4 98.6L502.9 98.3L503.4 98.1L503.8 97.8L504.3 97.6L504.8 97.3L505.3 97.1L505.8 96.8L506.3 96.5L506.8 96.2L507.3 95.9L507.8 95.6L508.2 95.3L508.7 95.0L509.2 94.6L509.7 94.3L510.2 93.9L510.7 93.6L511.2 93.2L511.7 92.9L512.1 92.5L512.6 92.1L513.1 91.7L513.6 91.3L514.1 90.9L514.6 90.5L515.1 90.1L515.6 89.7L516.1 89.3L516.5 88.9L517.0 88.4L517.5 88.0L518.0 87.6L518.5 87.2L519.0 86.7L519.5 86.3L520.0 85.9L520.5 85.4L520.9 85.0L521.4 84.6L521.9 84.2L522.4 83.8L522.9 83.4L523.4 83.0L523.9 82.6L524.4 82.2L524.9 81.9L525.3 81.5L525.8 81.2L526.3 80.9L526.8 80.6L527.3 80.3L527.8 80.0L528.3 79.8L528.8 79.6L529.2 79.4L529.7 79.3L530.2 79.2L530.7 79.1L531.2 79.1L531.7 79.1L532.2 79.2L532.7 79.3L533.2 79.5L533.6 79.7L534.1 80.0L534.6 80.3L535.1 80.7L535.6 81.2L536.1 81.7L536.6 82.4L537.1 83.1L537.6 83.9L538.0 84.7L538.5 85.7L539.0 86.8L539.5 88.0L540.0 89.3L540.5 90.7L541.0 92.2L541.5 93.8L541.9 95.6L542.4 97.5L542.9 99.5L543.4 101.6L543.9 103.9L544.4 106.4L544.9 109.0L545.4 111.7L545.9 114.6L546.3 117.6L546.8 120.8L547.3 124.2L547.8 127.7L548.3 131.4L548.8 135.3L549.3 139.3L549.8 143.5L550.3 147.8L550.7 152.4L551.2 157.1L551.7 161.9L552.2 167.0L552.7 172.2L553.2 177.5L553.7 183.1L554.2 188.8L554.6 194.6L555.1 200.6L555.6 206.8L556.1 213.1L556.6 219.5L557.1 226.1L557.6 232.9L558.1 239.7L558.6 246.7L559.0 253.9L559.5 261.1" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <text x="63.9" y="187.2" font-size="11">erster Entwurf: −2,0 dB bei 20 kHz</text>
        <text x="63.9" y="118.3" font-size="11">nachgestimmt: höchstens −0,46 dB bis 20 kHz</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0,1</text>
        <line x1="145.1" y1="262.0" x2="145.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="145.1" y="279.0" text-anchor="middle">0,3</text>
        <line x1="247.2" y1="262.0" x2="247.2" y2="266.0" stroke="#b8b5ae"/>
        <text x="247.2" y="279.0" text-anchor="middle">1</text>
        <line x1="340.4" y1="262.0" x2="340.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="340.4" y="279.0" text-anchor="middle">3</text>
        <line x1="442.5" y1="262.0" x2="442.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="442.5" y="279.0" text-anchor="middle">10</text>
        <line x1="501.2" y1="262.0" x2="501.2" y2="266.0" stroke="#b8b5ae"/>
        <text x="501.2" y="279.0" text-anchor="middle">20</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">40</text>
        <text x="306.0" y="298.0" text-anchor="middle">Frequenz der Hüllkurve in kHz</text>
      </g>
    </svg>
  </div>
  <figcaption>Durchlass des Hüllkurvenfilters auf 20 m, bezogen auf Gleichspannung.</figcaption>
</figure>

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Laufzeit der Hüllkurve durch das LC-Filter über der Frequenz von 0,1 bis 100 Kilohertz, logarithmisch, an der Last der Endstufe auf 20 m von 18,5 Ohm. Der erste Entwurf, für 24 Ohm gerechnet, beginnt bei 14,0 Mikrosekunden und schwankt bis 20 Kilohertz um 4,4 µs. Die Werte auf der Platine beginnen bei 11,6 µs und schwanken nur um 0,9 µs, nah am idealen Butterworth-Filter mit 10,4 µs. Die Spitzen knapp unter 40 Kilohertz liegen außerhalb der Hüllkurve.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="38.0" y="16.0">erster Entwurf (für 24 Ω)</text>
        <line x1="218.0" y1="12.0" x2="240.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="246.0" y="16.0">Werte der Platine</text>
        <line x1="374.8" y1="12.0" x2="396.8" y2="12.0" stroke="#333" stroke-width="2" stroke-dasharray="4 3"/>
        <text x="402.8" y="16.0">ideal (Butterworth)</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Laufzeit in µs</text>
        <rect x="52.0" y="52.0" width="389.6" height="210.0" fill="#f6e6da"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="214.3" x2="560.0" y2="214.3" stroke="#e8e5e0"/>
        <text x="45.0" y="218.3" text-anchor="end">5</text>
        <line x1="52.0" y1="166.5" x2="560.0" y2="166.5" stroke="#e8e5e0"/>
        <text x="45.0" y="170.5" text-anchor="end">10</text>
        <line x1="52.0" y1="118.8" x2="560.0" y2="118.8" stroke="#e8e5e0"/>
        <text x="45.0" y="122.8" text-anchor="end">15</text>
        <line x1="52.0" y1="71.1" x2="560.0" y2="71.1" stroke="#e8e5e0"/>
        <text x="45.0" y="75.1" text-anchor="end">20</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="103.0" y1="52.0" x2="103.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="170.4" y1="52.0" x2="170.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="52.0" x2="221.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="272.3" y1="52.0" x2="272.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="339.7" y1="52.0" x2="339.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="52.0" x2="390.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="441.6" y1="52.0" x2="441.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="509.0" y1="52.0" x2="509.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="71.3" y="241.0" font-size="11">Hüllkurve: bis 20 kHz</text>
        <path d="M52.0 162.8L52.4 162.8L52.8 162.8L53.3 162.8L53.7 162.8L54.1 162.8L54.5 162.8L55.0 162.8L55.4 162.8L55.8 162.8L56.2 162.8L56.7 162.8L57.1 162.8L57.5 162.8L57.9 162.8L58.4 162.8L58.8 162.8L59.2 162.8L59.6 162.8L60.1 162.8L60.5 162.8L60.9 162.8L61.3 162.8L61.7 162.8L62.2 162.8L62.6 162.8L63.0 162.8L63.4 162.8L63.9 162.8L64.3 162.8L64.7 162.8L65.1 162.8L65.6 162.8L66.0 162.8L66.4 162.8L66.8 162.8L67.3 162.8L67.7 162.8L68.1 162.8L68.5 162.8L68.9 162.8L69.4 162.8L69.8 162.8L70.2 162.8L70.6 162.8L71.1 162.8L71.5 162.8L71.9 162.8L72.3 162.8L72.8 162.8L73.2 162.8L73.6 162.8L74.0 162.8L74.5 162.8L74.9 162.8L75.3 162.8L75.7 162.8L76.2 162.8L76.6 162.8L77.0 162.8L77.4 162.8L77.8 162.8L78.3 162.8L78.7 162.8L79.1 162.8L79.5 162.8L80.0 162.8L80.4 162.8L80.8 162.8L81.2 162.8L81.7 162.8L82.1 162.8L82.5 162.8L82.9 162.8L83.4 162.8L83.8 162.8L84.2 162.8L84.6 162.8L85.0 162.8L85.5 162.8L85.9 162.8L86.3 162.8L86.7 162.8L87.2 162.8L87.6 162.8L88.0 162.8L88.4 162.8L88.9 162.8L89.3 162.8L89.7 162.8L90.1 162.8L90.6 162.8L91.0 162.8L91.4 162.8L91.8 162.8L92.3 162.8L92.7 162.8L93.1 162.8L93.5 162.8L93.9 162.8L94.4 162.8L94.8 162.8L95.2 162.8L95.6 162.8L96.1 162.8L96.5 162.8L96.9 162.8L97.3 162.8L97.8 162.8L98.2 162.8L98.6 162.8L99.0 162.8L99.5 162.8L99.9 162.8L100.3 162.8L100.7 162.8L101.1 162.8L101.6 162.8L102.0 162.8L102.4 162.8L102.8 162.8L103.3 162.8L103.7 162.8L104.1 162.8L104.5 162.8L105.0 162.8L105.4 162.8L105.8 162.8L106.2 162.8L106.7 162.8L107.1 162.8L107.5 162.8L107.9 162.8L108.4 162.8L108.8 162.8L109.2 162.8L109.6 162.8L110.0 162.8L110.5 162.8L110.9 162.8L111.3 162.8L111.7 162.8L112.2 162.8L112.6 162.8L113.0 162.8L113.4 162.8L113.9 162.8L114.3 162.8L114.7 162.8L115.1 162.8L115.6 162.8L116.0 162.8L116.4 162.8L116.8 162.8L117.2 162.8L117.7 162.8L118.1 162.8L118.5 162.8L118.9 162.8L119.4 162.8L119.8 162.8L120.2 162.8L120.6 162.8L121.1 162.8L121.5 162.8L121.9 162.8L122.3 162.8L122.8 162.8L123.2 162.8L123.6 162.8L124.0 162.8L124.5 162.8L124.9 162.8L125.3 162.8L125.7 162.8L126.1 162.8L126.6 162.8L127.0 162.8L127.4 162.8L127.8 162.8L128.3 162.8L128.7 162.8L129.1 162.8L129.5 162.8L130.0 162.8L130.4 162.8L130.8 162.8L131.2 162.8L131.7 162.8L132.1 162.8L132.5 162.8L132.9 162.8L133.3 162.8L133.8 162.8L134.2 162.8L134.6 162.8L135.0 162.8L135.5 162.8L135.9 162.8L136.3 162.8L136.7 162.8L137.2 162.8L137.6 162.8L138.0 162.8L138.4 162.8L138.9 162.8L139.3 162.8L139.7 162.8L140.1 162.8L140.6 162.8L141.0 162.8L141.4 162.8L141.8 162.8L142.2 162.8L142.7 162.8L143.1 162.8L143.5 162.7L143.9 162.7L144.4 162.7L144.8 162.7L145.2 162.7L145.6 162.7L146.1 162.7L146.5 162.7L146.9 162.7L147.3 162.7L147.8 162.7L148.2 162.7L148.6 162.7L149.0 162.7L149.4 162.7L149.9 162.7L150.3 162.7L150.7 162.7L151.1 162.7L151.6 162.7L152.0 162.7L152.4 162.7L152.8 162.7L153.3 162.7L153.7 162.7L154.1 162.7L154.5 162.7L155.0 162.7L155.4 162.7L155.8 162.7L156.2 162.7L156.7 162.7L157.1 162.7L157.5 162.7L157.9 162.7L158.3 162.7L158.8 162.7L159.2 162.7L159.6 162.7L160.0 162.7L160.5 162.7L160.9 162.7L161.3 162.7L161.7 162.7L162.2 162.7L162.6 162.7L163.0 162.7L163.4 162.7L163.9 162.7L164.3 162.7L164.7 162.7L165.1 162.7L165.5 162.7L166.0 162.7L166.4 162.7L166.8 162.7L167.2 162.7L167.7 162.7L168.1 162.7L168.5 162.7L168.9 162.7L169.4 162.7L169.8 162.7L170.2 162.7L170.6 162.7L171.1 162.7L171.5 162.7L171.9 162.7L172.3 162.7L172.8 162.7L173.2 162.7L173.6 162.7L174.0 162.7L174.4 162.7L174.9 162.7L175.3 162.7L175.7 162.7L176.1 162.7L176.6 162.7L177.0 162.7L177.4 162.7L177.8 162.7L178.3 162.7L178.7 162.7L179.1 162.7L179.5 162.7L180.0 162.7L180.4 162.7L180.8 162.7L181.2 162.7L181.6 162.7L182.1 162.7L182.5 162.7L182.9 162.7L183.3 162.7L183.8 162.7L184.2 162.7L184.6 162.7L185.0 162.7L185.5 162.7L185.9 162.7L186.3 162.7L186.7 162.7L187.2 162.7L187.6 162.7L188.0 162.7L188.4 162.7L188.9 162.7L189.3 162.7L189.7 162.7L190.1 162.7L190.5 162.7L191.0 162.7L191.4 162.7L191.8 162.7L192.2 162.7L192.7 162.7L193.1 162.7L193.5 162.7L193.9 162.7L194.4 162.7L194.8 162.7L195.2 162.7L195.6 162.7L196.1 162.7L196.5 162.7L196.9 162.7L197.3 162.7L197.7 162.7L198.2 162.7L198.6 162.7L199.0 162.7L199.4 162.7L199.9 162.7L200.3 162.7L200.7 162.7L201.1 162.7L201.6 162.7L202.0 162.7L202.4 162.7L202.8 162.7L203.3 162.7L203.7 162.7L204.1 162.7L204.5 162.7L205.0 162.7L205.4 162.7L205.8 162.7L206.2 162.7L206.6 162.7L207.1 162.7L207.5 162.7L207.9 162.7L208.3 162.7L208.8 162.7L209.2 162.7L209.6 162.7L210.0 162.7L210.5 162.7L210.9 162.7L211.3 162.7L211.7 162.7L212.2 162.7L212.6 162.7L213.0 162.7L213.4 162.7L213.8 162.7L214.3 162.7L214.7 162.7L215.1 162.7L215.5 162.7L216.0 162.7L216.4 162.7L216.8 162.7L217.2 162.7L217.7 162.7L218.1 162.7L218.5 162.7L218.9 162.7L219.4 162.7L219.8 162.7L220.2 162.7L220.6 162.7L221.1 162.7L221.5 162.7L221.9 162.7L222.3 162.7L222.7 162.7L223.2 162.7L223.6 162.7L224.0 162.7L224.4 162.7L224.9 162.7L225.3 162.7L225.7 162.7L226.1 162.7L226.6 162.7L227.0 162.7L227.4 162.7L227.8 162.7L228.3 162.7L228.7 162.7L229.1 162.7L229.5 162.7L229.9 162.7L230.4 162.7L230.8 162.7L231.2 162.7L231.6 162.7L232.1 162.7L232.5 162.7L232.9 162.7L233.3 162.7L233.8 162.7L234.2 162.7L234.6 162.7L235.0 162.7L235.5 162.7L235.9 162.7L236.3 162.7L236.7 162.7L237.2 162.7L237.6 162.7L238.0 162.7L238.4 162.7L238.8 162.7L239.3 162.7L239.7 162.7L240.1 162.7L240.5 162.7L241.0 162.7L241.4 162.7L241.8 162.7L242.2 162.7L242.7 162.7L243.1 162.7L243.5 162.7L243.9 162.7L244.4 162.7L244.8 162.7L245.2 162.7L245.6 162.7L246.0 162.7L246.5 162.7L246.9 162.7L247.3 162.7L247.7 162.7L248.2 162.7L248.6 162.7L249.0 162.7L249.4 162.7L249.9 162.7L250.3 162.7L250.7 162.7L251.1 162.7L251.6 162.7L252.0 162.7L252.4 162.7L252.8 162.7L253.3 162.7L253.7 162.7L254.1 162.7L254.5 162.7L254.9 162.7L255.4 162.7L255.8 162.7L256.2 162.7L256.6 162.7L257.1 162.7L257.5 162.7L257.9 162.7L258.3 162.7L258.8 162.7L259.2 162.7L259.6 162.7L260.0 162.7L260.5 162.7L260.9 162.7L261.3 162.7L261.7 162.7L262.1 162.7L262.6 162.7L263.0 162.7L263.4 162.7L263.8 162.7L264.3 162.7L264.7 162.7L265.1 162.7L265.5 162.7L266.0 162.7L266.4 162.7L266.8 162.7L267.2 162.7L267.7 162.7L268.1 162.7L268.5 162.7L268.9 162.7L269.4 162.7L269.8 162.7L270.2 162.7L270.6 162.7L271.0 162.7L271.5 162.7L271.9 162.7L272.3 162.7L272.7 162.6L273.2 162.6L273.6 162.6L274.0 162.6L274.4 162.6L274.9 162.6L275.3 162.6L275.7 162.6L276.1 162.6L276.6 162.6L277.0 162.6L277.4 162.6L277.8 162.6L278.2 162.6L278.7 162.6L279.1 162.6L279.5 162.6L279.9 162.6L280.4 162.6L280.8 162.6L281.2 162.6L281.6 162.6L282.1 162.6L282.5 162.6L282.9 162.6L283.3 162.6L283.8 162.6L284.2 162.6L284.6 162.6L285.0 162.6L285.5 162.6L285.9 162.6L286.3 162.6L286.7 162.6L287.1 162.6L287.6 162.6L288.0 162.6L288.4 162.6L288.8 162.6L289.3 162.6L289.7 162.6L290.1 162.6L290.5 162.6L291.0 162.6L291.4 162.6L291.8 162.6L292.2 162.6L292.7 162.6L293.1 162.6L293.5 162.6L293.9 162.6L294.3 162.6L294.8 162.6L295.2 162.6L295.6 162.6L296.0 162.6L296.5 162.6L296.9 162.6L297.3 162.5L297.7 162.5L298.2 162.5L298.6 162.5L299.0 162.5L299.4 162.5L299.9 162.5L300.3 162.5L300.7 162.5L301.1 162.5L301.6 162.5L302.0 162.5L302.4 162.5L302.8 162.5L303.2 162.5L303.7 162.5L304.1 162.5L304.5 162.5L304.9 162.5L305.4 162.5L305.8 162.5L306.2 162.5L306.6 162.5L307.1 162.5L307.5 162.5L307.9 162.5L308.3 162.5L308.8 162.5L309.2 162.5L309.6 162.5L310.0 162.5L310.4 162.5L310.9 162.5L311.3 162.5L311.7 162.5L312.1 162.4L312.6 162.4L313.0 162.4L313.4 162.4L313.8 162.4L314.3 162.4L314.7 162.4L315.1 162.4L315.5 162.4L316.0 162.4L316.4 162.4L316.8 162.4L317.2 162.4L317.7 162.4L318.1 162.4L318.5 162.4L318.9 162.4L319.3 162.4L319.8 162.4L320.2 162.4L320.6 162.4L321.0 162.4L321.5 162.4L321.9 162.4L322.3 162.3L322.7 162.3L323.2 162.3L323.6 162.3L324.0 162.3L324.4 162.3L324.9 162.3L325.3 162.3L325.7 162.3L326.1 162.3L326.5 162.3L327.0 162.3L327.4 162.3L327.8 162.3L328.2 162.3L328.7 162.3L329.1 162.3L329.5 162.3L329.9 162.3L330.4 162.2L330.8 162.2L331.2 162.2L331.6 162.2L332.1 162.2L332.5 162.2L332.9 162.2L333.3 162.2L333.8 162.2L334.2 162.2L334.6 162.2L335.0 162.2L335.4 162.2L335.9 162.2L336.3 162.2L336.7 162.2L337.1 162.1L337.6 162.1L338.0 162.1L338.4 162.1L338.8 162.1L339.3 162.1L339.7 162.1L340.1 162.1L340.5 162.1L341.0 162.1L341.4 162.1L341.8 162.1L342.2 162.1L342.6 162.0L343.1 162.0L343.5 162.0L343.9 162.0L344.3 162.0L344.8 162.0L345.2 162.0L345.6 162.0L346.0 162.0L346.5 162.0L346.9 162.0L347.3 161.9L347.7 161.9L348.2 161.9L348.6 161.9L349.0 161.9L349.4 161.9L349.9 161.9L350.3 161.9L350.7 161.9L351.1 161.9L351.5 161.8L352.0 161.8L352.4 161.8L352.8 161.8L353.2 161.8L353.7 161.8L354.1 161.8L354.5 161.8L354.9 161.8L355.4 161.7L355.8 161.7L356.2 161.7L356.6 161.7L357.1 161.7L357.5 161.7L357.9 161.7L358.3 161.7L358.7 161.6L359.2 161.6L359.6 161.6L360.0 161.6L360.4 161.6L360.9 161.6L361.3 161.6L361.7 161.5L362.1 161.5L362.6 161.5L363.0 161.5L363.4 161.5L363.8 161.5L364.3 161.5L364.7 161.4L365.1 161.4L365.5 161.4L366.0 161.4L366.4 161.4L366.8 161.4L367.2 161.3L367.6 161.3L368.1 161.3L368.5 161.3L368.9 161.3L369.3 161.3L369.8 161.2L370.2 161.2L370.6 161.2L371.0 161.2L371.5 161.2L371.9 161.1L372.3 161.1L372.7 161.1L373.2 161.1L373.6 161.1L374.0 161.0L374.4 161.0L374.8 161.0L375.3 161.0L375.7 161.0L376.1 160.9L376.5 160.9L377.0 160.9L377.4 160.9L377.8 160.9L378.2 160.8L378.7 160.8L379.1 160.8L379.5 160.8L379.9 160.7L380.4 160.7L380.8 160.7L381.2 160.7L381.6 160.6L382.1 160.6L382.5 160.6L382.9 160.6L383.3 160.5L383.7 160.5L384.2 160.5L384.6 160.4L385.0 160.4L385.4 160.4L385.9 160.4L386.3 160.3L386.7 160.3L387.1 160.3L387.6 160.2L388.0 160.2L388.4 160.2L388.8 160.1L389.3 160.1L389.7 160.1L390.1 160.0L390.5 160.0L390.9 160.0L391.4 159.9L391.8 159.9L392.2 159.9L392.6 159.8L393.1 159.8L393.5 159.8L393.9 159.7L394.3 159.7L394.8 159.6L395.2 159.6L395.6 159.6L396.0 159.5L396.5 159.5L396.9 159.4L397.3 159.4L397.7 159.4L398.2 159.3L398.6 159.3L399.0 159.2L399.4 159.2L399.8 159.1L400.3 159.1L400.7 159.1L401.1 159.0L401.5 159.0L402.0 158.9L402.4 158.9L402.8 158.8L403.2 158.8L403.7 158.7L404.1 158.7L404.5 158.6L404.9 158.5L405.4 158.5L405.8 158.4L406.2 158.4L406.6 158.3L407.0 158.3L407.5 158.2L407.9 158.1L408.3 158.1L408.7 158.0L409.2 158.0L409.6 157.9L410.0 157.8L410.4 157.8L410.9 157.7L411.3 157.6L411.7 157.6L412.1 157.5L412.6 157.4L413.0 157.4L413.4 157.3L413.8 157.2L414.3 157.1L414.7 157.1L415.1 157.0L415.5 156.9L415.9 156.8L416.4 156.8L416.8 156.7L417.2 156.6L417.6 156.5L418.1 156.4L418.5 156.3L418.9 156.3L419.3 156.2L419.8 156.1L420.2 156.0L420.6 155.9L421.0 155.8L421.5 155.7L421.9 155.6L422.3 155.5L422.7 155.4L423.1 155.3L423.6 155.2L424.0 155.1L424.4 155.0L424.8 154.9L425.3 154.8L425.7 154.7L426.1 154.6L426.5 154.4L427.0 154.3L427.4 154.2L427.8 154.1L428.2 154.0L428.7 153.8L429.1 153.7L429.5 153.6L429.9 153.4L430.4 153.3L430.8 153.2L431.2 153.0L431.6 152.9L432.0 152.8L432.5 152.6L432.9 152.5L433.3 152.3L433.7 152.2L434.2 152.0L434.6 151.8L435.0 151.7L435.4 151.5L435.9 151.4L436.3 151.2L436.7 151.0L437.1 150.8L437.6 150.7L438.0 150.5L438.4 150.3L438.8 150.1L439.2 149.9L439.7 149.7L440.1 149.5L440.5 149.3L440.9 149.1L441.4 148.9L441.8 148.7L442.2 148.5L442.6 148.3L443.1 148.1L443.5 147.8L443.9 147.6L444.3 147.4L444.8 147.2L445.2 146.9L445.6 146.7L446.0 146.4L446.5 146.2L446.9 145.9L447.3 145.7L447.7 145.4L448.1 145.1L448.6 144.8L449.0 144.6L449.4 144.3L449.8 144.0L450.3 143.7L450.7 143.4L451.1 143.1L451.5 142.8L452.0 142.5L452.4 142.2L452.8 141.8L453.2 141.5L453.7 141.2L454.1 140.8L454.5 140.5L454.9 140.1L455.3 139.8L455.8 139.4L456.2 139.1L456.6 138.7L457.0 138.3L457.5 137.9L457.9 137.6L458.3 137.2L458.7 136.8L459.2 136.4L459.6 136.0L460.0 135.5L460.4 135.1L460.9 134.7L461.3 134.3L461.7 133.8L462.1 133.4L462.6 133.0L463.0 132.5L463.4 132.1L463.8 131.6L464.2 131.1L464.7 130.7L465.1 130.2L465.5 129.7L465.9 129.2L466.4 128.8L466.8 128.3L467.2 127.8L467.6 127.3L468.1 126.8L468.5 126.3L468.9 125.8L469.3 125.3L469.8 124.9L470.2 124.4L470.6 123.9L471.0 123.4L471.4 122.9L471.9 122.4L472.3 121.9L472.7 121.5L473.1 121.0L473.6 120.5L474.0 120.1L474.4 119.6L474.8 119.2L475.3 118.7L475.7 118.3L476.1 117.9L476.5 117.5L477.0 117.1L477.4 116.7L477.8 116.3L478.2 116.0L478.7 115.7L479.1 115.4L479.5 115.1L479.9 114.8L480.3 114.6L480.8 114.3L481.2 114.1L481.6 114.0L482.0 113.8L482.5 113.7L482.9 113.6L483.3 113.6L483.7 113.5L484.2 113.5L484.6 113.6L485.0 113.6L485.4 113.8L485.9 113.9L486.3 114.1L486.7 114.3L487.1 114.6L487.5 114.9L488.0 115.2L488.4 115.6L488.8 116.0L489.2 116.5L489.7 117.0L490.1 117.5L490.5 118.1L490.9 118.8L491.4 119.4L491.8 120.1L492.2 120.9L492.6 121.7L493.1 122.5L493.5 123.4L493.9 124.3L494.3 125.2L494.8 126.2L495.2 127.2L495.6 128.3L496.0 129.3L496.4 130.4L496.9 131.6L497.3 132.7L497.7 133.9L498.1 135.1L498.6 136.4L499.0 137.6L499.4 138.9L499.8 140.2L500.3 141.5L500.7 142.8L501.1 144.1L501.5 145.5L502.0 146.8L502.4 148.2L502.8 149.6L503.2 151.0L503.6 152.3L504.1 153.7L504.5 155.1L504.9 156.5L505.3 157.9L505.8 159.3L506.2 160.6L506.6 162.0L507.0 163.4L507.5 164.7L507.9 166.1L508.3 167.4L508.7 168.8L509.2 170.1L509.6 171.4L510.0 172.7L510.4 174.0L510.9 175.3L511.3 176.6L511.7 177.8L512.1 179.1L512.5 180.3L513.0 181.5L513.4 182.7L513.8 183.9L514.2 185.0L514.7 186.2L515.1 187.3L515.5 188.4L515.9 189.5L516.4 190.6L516.8 191.7L517.2 192.8L517.6 193.8L518.1 194.8L518.5 195.8L518.9 196.8L519.3 197.8L519.7 198.8L520.2 199.7L520.6 200.7L521.0 201.6L521.4 202.5L521.9 203.4L522.3 204.2L522.7 205.1L523.1 205.9L523.6 206.8L524.0 207.6L524.4 208.4L524.8 209.2L525.3 210.0L525.7 210.7L526.1 211.5L526.5 212.2L527.0 212.9L527.4 213.7L527.8 214.4L528.2 215.1L528.6 215.7L529.1 216.4L529.5 217.1L529.9 217.7L530.3 218.3L530.8 219.0L531.2 219.6L531.6 220.2L532.0 220.8L532.5 221.3L532.9 221.9L533.3 222.5L533.7 223.0L534.2 223.6L534.6 224.1L535.0 224.7L535.4 225.2L535.8 225.7L536.3 226.2L536.7 226.7L537.1 227.2L537.5 227.6L538.0 228.1L538.4 228.6L538.8 229.0L539.2 229.5L539.7 229.9L540.1 230.4L540.5 230.8L540.9 231.2L541.4 231.6L541.8 232.0L542.2 232.4L542.6 232.8L543.1 233.2L543.5 233.6L543.9 234.0L544.3 234.3L544.7 234.7L545.2 235.1L545.6 235.4L546.0 235.8L546.4 236.1L546.9 236.5L547.3 236.8L547.7 237.1L548.1 237.4L548.6 237.8L549.0 238.1L549.4 238.4L549.8 238.7L550.3 239.0L550.7 239.3L551.1 239.6L551.5 239.9L551.9 240.2L552.4 240.4L552.8 240.7L553.2 241.0L553.6 241.3L554.1 241.5L554.5 241.8L554.9 242.0L555.3 242.3L555.8 242.5L556.2 242.8L556.6 243.0L557.0 243.3L557.5 243.5L557.9 243.7L558.3 244.0L558.7 244.2L559.2 244.4L559.6 244.6L560.0 244.7" fill="none" stroke="#333" stroke-width="1.6" stroke-linejoin="round" stroke-dasharray="4 3"/>
        <path d="M52.0 128.8L52.4 128.8L52.8 128.8L53.3 128.8L53.7 128.8L54.1 128.8L54.5 128.8L55.0 128.8L55.4 128.8L55.8 128.8L56.2 128.8L56.7 128.8L57.1 128.8L57.5 128.8L57.9 128.8L58.4 128.8L58.8 128.8L59.2 128.8L59.6 128.8L60.1 128.8L60.5 128.8L60.9 128.8L61.3 128.8L61.7 128.8L62.2 128.8L62.6 128.8L63.0 128.8L63.4 128.8L63.9 128.8L64.3 128.8L64.7 128.8L65.1 128.8L65.6 128.8L66.0 128.8L66.4 128.8L66.8 128.8L67.3 128.8L67.7 128.8L68.1 128.8L68.5 128.8L68.9 128.8L69.4 128.8L69.8 128.8L70.2 128.8L70.6 128.8L71.1 128.8L71.5 128.8L71.9 128.8L72.3 128.8L72.8 128.8L73.2 128.8L73.6 128.8L74.0 128.8L74.5 128.8L74.9 128.8L75.3 128.8L75.7 128.8L76.2 128.8L76.6 128.8L77.0 128.8L77.4 128.8L77.8 128.8L78.3 128.8L78.7 128.8L79.1 128.8L79.5 128.8L80.0 128.8L80.4 128.8L80.8 128.8L81.2 128.8L81.7 128.8L82.1 128.8L82.5 128.8L82.9 128.8L83.4 128.8L83.8 128.8L84.2 128.8L84.6 128.8L85.0 128.8L85.5 128.8L85.9 128.8L86.3 128.8L86.7 128.8L87.2 128.8L87.6 128.8L88.0 128.8L88.4 128.8L88.9 128.8L89.3 128.8L89.7 128.8L90.1 128.8L90.6 128.8L91.0 128.8L91.4 128.8L91.8 128.8L92.3 128.8L92.7 128.8L93.1 128.8L93.5 128.8L93.9 128.8L94.4 128.8L94.8 128.8L95.2 128.8L95.6 128.8L96.1 128.8L96.5 128.8L96.9 128.8L97.3 128.8L97.8 128.8L98.2 128.8L98.6 128.8L99.0 128.8L99.5 128.8L99.9 128.8L100.3 128.8L100.7 128.8L101.1 128.8L101.6 128.8L102.0 128.8L102.4 128.8L102.8 128.8L103.3 128.8L103.7 128.8L104.1 128.8L104.5 128.8L105.0 128.8L105.4 128.8L105.8 128.8L106.2 128.8L106.7 128.8L107.1 128.8L107.5 128.8L107.9 128.8L108.4 128.8L108.8 128.8L109.2 128.8L109.6 128.8L110.0 128.8L110.5 128.8L110.9 128.8L111.3 128.8L111.7 128.8L112.2 128.8L112.6 128.8L113.0 128.8L113.4 128.8L113.9 128.8L114.3 128.8L114.7 128.8L115.1 128.8L115.6 128.8L116.0 128.8L116.4 128.8L116.8 128.8L117.2 128.8L117.7 128.8L118.1 128.8L118.5 128.8L118.9 128.8L119.4 128.8L119.8 128.8L120.2 128.8L120.6 128.8L121.1 128.8L121.5 128.8L121.9 128.8L122.3 128.8L122.8 128.8L123.2 128.8L123.6 128.8L124.0 128.8L124.5 128.8L124.9 128.8L125.3 128.8L125.7 128.8L126.1 128.8L126.6 128.8L127.0 128.8L127.4 128.8L127.8 128.8L128.3 128.8L128.7 128.8L129.1 128.8L129.5 128.8L130.0 128.8L130.4 128.8L130.8 128.8L131.2 128.8L131.7 128.8L132.1 128.8L132.5 128.8L132.9 128.8L133.3 128.8L133.8 128.8L134.2 128.8L134.6 128.8L135.0 128.8L135.5 128.8L135.9 128.8L136.3 128.8L136.7 128.8L137.2 128.8L137.6 128.8L138.0 128.8L138.4 128.8L138.9 128.8L139.3 128.8L139.7 128.8L140.1 128.8L140.6 128.8L141.0 128.8L141.4 128.8L141.8 128.8L142.2 128.8L142.7 128.8L143.1 128.8L143.5 128.8L143.9 128.8L144.4 128.8L144.8 128.8L145.2 128.8L145.6 128.8L146.1 128.8L146.5 128.8L146.9 128.8L147.3 128.8L147.8 128.8L148.2 128.8L148.6 128.8L149.0 128.8L149.4 128.8L149.9 128.8L150.3 128.8L150.7 128.8L151.1 128.8L151.6 128.8L152.0 128.8L152.4 128.8L152.8 128.8L153.3 128.8L153.7 128.8L154.1 128.8L154.5 128.8L155.0 128.8L155.4 128.8L155.8 128.8L156.2 128.8L156.7 128.8L157.1 128.8L157.5 128.8L157.9 128.8L158.3 128.8L158.8 128.8L159.2 128.8L159.6 128.8L160.0 128.9L160.5 128.9L160.9 128.9L161.3 128.9L161.7 128.9L162.2 128.9L162.6 128.9L163.0 128.9L163.4 128.9L163.9 128.9L164.3 128.9L164.7 128.9L165.1 128.9L165.5 128.9L166.0 128.9L166.4 128.9L166.8 128.9L167.2 128.9L167.7 128.9L168.1 128.9L168.5 128.9L168.9 128.9L169.4 128.9L169.8 128.9L170.2 128.9L170.6 128.9L171.1 128.9L171.5 128.9L171.9 128.9L172.3 128.9L172.8 128.9L173.2 128.9L173.6 128.9L174.0 128.9L174.4 128.9L174.9 128.9L175.3 128.9L175.7 128.9L176.1 128.9L176.6 128.9L177.0 128.9L177.4 128.9L177.8 128.9L178.3 128.9L178.7 128.9L179.1 128.9L179.5 128.9L180.0 128.9L180.4 128.9L180.8 128.9L181.2 128.9L181.6 128.9L182.1 128.9L182.5 128.9L182.9 128.9L183.3 128.9L183.8 128.9L184.2 128.9L184.6 128.9L185.0 128.9L185.5 128.9L185.9 128.9L186.3 128.9L186.7 128.9L187.2 128.9L187.6 128.9L188.0 128.9L188.4 128.9L188.9 128.9L189.3 128.9L189.7 129.0L190.1 129.0L190.5 129.0L191.0 129.0L191.4 129.0L191.8 129.0L192.2 129.0L192.7 129.0L193.1 129.0L193.5 129.0L193.9 129.0L194.4 129.0L194.8 129.0L195.2 129.0L195.6 129.0L196.1 129.0L196.5 129.0L196.9 129.0L197.3 129.0L197.7 129.0L198.2 129.0L198.6 129.0L199.0 129.0L199.4 129.0L199.9 129.0L200.3 129.0L200.7 129.0L201.1 129.0L201.6 129.0L202.0 129.0L202.4 129.0L202.8 129.0L203.3 129.0L203.7 129.0L204.1 129.0L204.5 129.0L205.0 129.0L205.4 129.0L205.8 129.0L206.2 129.1L206.6 129.1L207.1 129.1L207.5 129.1L207.9 129.1L208.3 129.1L208.8 129.1L209.2 129.1L209.6 129.1L210.0 129.1L210.5 129.1L210.9 129.1L211.3 129.1L211.7 129.1L212.2 129.1L212.6 129.1L213.0 129.1L213.4 129.1L213.8 129.1L214.3 129.1L214.7 129.1L215.1 129.1L215.5 129.1L216.0 129.1L216.4 129.1L216.8 129.1L217.2 129.1L217.7 129.2L218.1 129.2L218.5 129.2L218.9 129.2L219.4 129.2L219.8 129.2L220.2 129.2L220.6 129.2L221.1 129.2L221.5 129.2L221.9 129.2L222.3 129.2L222.7 129.2L223.2 129.2L223.6 129.2L224.0 129.2L224.4 129.2L224.9 129.2L225.3 129.2L225.7 129.2L226.1 129.3L226.6 129.3L227.0 129.3L227.4 129.3L227.8 129.3L228.3 129.3L228.7 129.3L229.1 129.3L229.5 129.3L229.9 129.3L230.4 129.3L230.8 129.3L231.2 129.3L231.6 129.3L232.1 129.3L232.5 129.3L232.9 129.3L233.3 129.4L233.8 129.4L234.2 129.4L234.6 129.4L235.0 129.4L235.5 129.4L235.9 129.4L236.3 129.4L236.7 129.4L237.2 129.4L237.6 129.4L238.0 129.4L238.4 129.4L238.8 129.5L239.3 129.5L239.7 129.5L240.1 129.5L240.5 129.5L241.0 129.5L241.4 129.5L241.8 129.5L242.2 129.5L242.7 129.5L243.1 129.5L243.5 129.5L243.9 129.6L244.4 129.6L244.8 129.6L245.2 129.6L245.6 129.6L246.0 129.6L246.5 129.6L246.9 129.6L247.3 129.6L247.7 129.6L248.2 129.6L248.6 129.7L249.0 129.7L249.4 129.7L249.9 129.7L250.3 129.7L250.7 129.7L251.1 129.7L251.6 129.7L252.0 129.7L252.4 129.8L252.8 129.8L253.3 129.8L253.7 129.8L254.1 129.8L254.5 129.8L254.9 129.8L255.4 129.8L255.8 129.8L256.2 129.9L256.6 129.9L257.1 129.9L257.5 129.9L257.9 129.9L258.3 129.9L258.8 129.9L259.2 129.9L259.6 130.0L260.0 130.0L260.5 130.0L260.9 130.0L261.3 130.0L261.7 130.0L262.1 130.0L262.6 130.1L263.0 130.1L263.4 130.1L263.8 130.1L264.3 130.1L264.7 130.1L265.1 130.1L265.5 130.2L266.0 130.2L266.4 130.2L266.8 130.2L267.2 130.2L267.7 130.2L268.1 130.3L268.5 130.3L268.9 130.3L269.4 130.3L269.8 130.3L270.2 130.3L270.6 130.4L271.0 130.4L271.5 130.4L271.9 130.4L272.3 130.4L272.7 130.5L273.2 130.5L273.6 130.5L274.0 130.5L274.4 130.5L274.9 130.6L275.3 130.6L275.7 130.6L276.1 130.6L276.6 130.6L277.0 130.7L277.4 130.7L277.8 130.7L278.2 130.7L278.7 130.7L279.1 130.8L279.5 130.8L279.9 130.8L280.4 130.8L280.8 130.9L281.2 130.9L281.6 130.9L282.1 130.9L282.5 131.0L282.9 131.0L283.3 131.0L283.8 131.0L284.2 131.1L284.6 131.1L285.0 131.1L285.5 131.1L285.9 131.2L286.3 131.2L286.7 131.2L287.1 131.2L287.6 131.3L288.0 131.3L288.4 131.3L288.8 131.4L289.3 131.4L289.7 131.4L290.1 131.4L290.5 131.5L291.0 131.5L291.4 131.5L291.8 131.6L292.2 131.6L292.7 131.6L293.1 131.7L293.5 131.7L293.9 131.7L294.3 131.8L294.8 131.8L295.2 131.8L295.6 131.9L296.0 131.9L296.5 131.9L296.9 132.0L297.3 132.0L297.7 132.0L298.2 132.1L298.6 132.1L299.0 132.1L299.4 132.2L299.9 132.2L300.3 132.3L300.7 132.3L301.1 132.3L301.6 132.4L302.0 132.4L302.4 132.5L302.8 132.5L303.2 132.5L303.7 132.6L304.1 132.6L304.5 132.7L304.9 132.7L305.4 132.8L305.8 132.8L306.2 132.8L306.6 132.9L307.1 132.9L307.5 133.0L307.9 133.0L308.3 133.1L308.8 133.1L309.2 133.2L309.6 133.2L310.0 133.3L310.4 133.3L310.9 133.4L311.3 133.4L311.7 133.5L312.1 133.5L312.6 133.6L313.0 133.6L313.4 133.7L313.8 133.7L314.3 133.8L314.7 133.8L315.1 133.9L315.5 133.9L316.0 134.0L316.4 134.1L316.8 134.1L317.2 134.2L317.7 134.2L318.1 134.3L318.5 134.3L318.9 134.4L319.3 134.5L319.8 134.5L320.2 134.6L320.6 134.7L321.0 134.7L321.5 134.8L321.9 134.8L322.3 134.9L322.7 135.0L323.2 135.0L323.6 135.1L324.0 135.2L324.4 135.2L324.9 135.3L325.3 135.4L325.7 135.5L326.1 135.5L326.5 135.6L327.0 135.7L327.4 135.7L327.8 135.8L328.2 135.9L328.7 136.0L329.1 136.0L329.5 136.1L329.9 136.2L330.4 136.3L330.8 136.4L331.2 136.4L331.6 136.5L332.1 136.6L332.5 136.7L332.9 136.8L333.3 136.8L333.8 136.9L334.2 137.0L334.6 137.1L335.0 137.2L335.4 137.3L335.9 137.4L336.3 137.5L336.7 137.5L337.1 137.6L337.6 137.7L338.0 137.8L338.4 137.9L338.8 138.0L339.3 138.1L339.7 138.2L340.1 138.3L340.5 138.4L341.0 138.5L341.4 138.6L341.8 138.7L342.2 138.8L342.6 138.9L343.1 139.0L343.5 139.1L343.9 139.2L344.3 139.3L344.8 139.4L345.2 139.5L345.6 139.6L346.0 139.7L346.5 139.8L346.9 139.9L347.3 140.1L347.7 140.2L348.2 140.3L348.6 140.4L349.0 140.5L349.4 140.6L349.9 140.7L350.3 140.9L350.7 141.0L351.1 141.1L351.5 141.2L352.0 141.3L352.4 141.5L352.8 141.6L353.2 141.7L353.7 141.8L354.1 142.0L354.5 142.1L354.9 142.2L355.4 142.4L355.8 142.5L356.2 142.6L356.6 142.7L357.1 142.9L357.5 143.0L357.9 143.1L358.3 143.3L358.7 143.4L359.2 143.6L359.6 143.7L360.0 143.8L360.4 144.0L360.9 144.1L361.3 144.3L361.7 144.4L362.1 144.5L362.6 144.7L363.0 144.8L363.4 145.0L363.8 145.1L364.3 145.3L364.7 145.4L365.1 145.6L365.5 145.7L366.0 145.9L366.4 146.1L366.8 146.2L367.2 146.4L367.6 146.5L368.1 146.7L368.5 146.8L368.9 147.0L369.3 147.2L369.8 147.3L370.2 147.5L370.6 147.6L371.0 147.8L371.5 148.0L371.9 148.1L372.3 148.3L372.7 148.5L373.2 148.6L373.6 148.8L374.0 149.0L374.4 149.2L374.8 149.3L375.3 149.5L375.7 149.7L376.1 149.9L376.5 150.0L377.0 150.2L377.4 150.4L377.8 150.6L378.2 150.7L378.7 150.9L379.1 151.1L379.5 151.3L379.9 151.5L380.4 151.6L380.8 151.8L381.2 152.0L381.6 152.2L382.1 152.4L382.5 152.6L382.9 152.8L383.3 152.9L383.7 153.1L384.2 153.3L384.6 153.5L385.0 153.7L385.4 153.9L385.9 154.1L386.3 154.3L386.7 154.5L387.1 154.7L387.6 154.8L388.0 155.0L388.4 155.2L388.8 155.4L389.3 155.6L389.7 155.8L390.1 156.0L390.5 156.2L390.9 156.4L391.4 156.6L391.8 156.8L392.2 157.0L392.6 157.2L393.1 157.4L393.5 157.6L393.9 157.8L394.3 158.0L394.8 158.2L395.2 158.4L395.6 158.6L396.0 158.8L396.5 159.0L396.9 159.2L397.3 159.4L397.7 159.6L398.2 159.7L398.6 159.9L399.0 160.1L399.4 160.3L399.8 160.5L400.3 160.7L400.7 160.9L401.1 161.1L401.5 161.3L402.0 161.5L402.4 161.7L402.8 161.9L403.2 162.1L403.7 162.3L404.1 162.5L404.5 162.7L404.9 162.8L405.4 163.0L405.8 163.2L406.2 163.4L406.6 163.6L407.0 163.8L407.5 164.0L407.9 164.1L408.3 164.3L408.7 164.5L409.2 164.7L409.6 164.9L410.0 165.0L410.4 165.2L410.9 165.4L411.3 165.6L411.7 165.7L412.1 165.9L412.6 166.1L413.0 166.2L413.4 166.4L413.8 166.6L414.3 166.7L414.7 166.9L415.1 167.0L415.5 167.2L415.9 167.3L416.4 167.5L416.8 167.6L417.2 167.8L417.6 167.9L418.1 168.1L418.5 168.2L418.9 168.4L419.3 168.5L419.8 168.6L420.2 168.7L420.6 168.9L421.0 169.0L421.5 169.1L421.9 169.2L422.3 169.3L422.7 169.5L423.1 169.6L423.6 169.7L424.0 169.8L424.4 169.9L424.8 169.9L425.3 170.0L425.7 170.1L426.1 170.2L426.5 170.3L427.0 170.3L427.4 170.4L427.8 170.5L428.2 170.5L428.7 170.6L429.1 170.6L429.5 170.7L429.9 170.7L430.4 170.8L430.8 170.8L431.2 170.8L431.6 170.8L432.0 170.8L432.5 170.8L432.9 170.8L433.3 170.8L433.7 170.8L434.2 170.8L434.6 170.8L435.0 170.7L435.4 170.7L435.9 170.7L436.3 170.6L436.7 170.5L437.1 170.5L437.6 170.4L438.0 170.3L438.4 170.2L438.8 170.1L439.2 170.0L439.7 169.9L440.1 169.8L440.5 169.6L440.9 169.5L441.4 169.3L441.8 169.2L442.2 169.0L442.6 168.8L443.1 168.6L443.5 168.4L443.9 168.2L444.3 167.9L444.8 167.7L445.2 167.4L445.6 167.2L446.0 166.9L446.5 166.6L446.9 166.3L447.3 166.0L447.7 165.6L448.1 165.3L448.6 164.9L449.0 164.5L449.4 164.1L449.8 163.7L450.3 163.3L450.7 162.9L451.1 162.4L451.5 161.9L452.0 161.4L452.4 160.9L452.8 160.4L453.2 159.8L453.7 159.2L454.1 158.6L454.5 158.0L454.9 157.4L455.3 156.7L455.8 156.0L456.2 155.3L456.6 154.6L457.0 153.8L457.5 153.1L457.9 152.2L458.3 151.4L458.7 150.6L459.2 149.7L459.6 148.7L460.0 147.8L460.4 146.8L460.9 145.8L461.3 144.8L461.7 143.7L462.1 142.6L462.6 141.5L463.0 140.3L463.4 139.1L463.8 137.9L464.2 136.6L464.7 135.3L465.1 134.0L465.5 132.6L465.9 131.2L466.4 129.8L466.8 128.3L467.2 126.8L467.6 125.3L468.1 123.7L468.5 122.1L468.9 120.5L469.3 118.8L469.8 117.1L470.2 115.3L470.6 113.6L471.0 111.8L471.4 110.0L471.9 108.1L472.3 106.3L472.7 104.4L473.1 102.5L473.6 100.6L474.0 98.7L474.4 96.7L474.8 94.8L475.3 92.9L475.7 91.0L476.1 89.1L476.5 87.3L477.0 85.4L477.4 83.6L477.8 81.9L478.2 80.2L478.7 78.6L479.1 77.0L479.5 75.5L479.9 74.1L480.3 72.8L480.8 71.6L481.2 70.5L481.6 69.5L482.0 68.6L482.5 67.9L482.9 67.4L483.3 66.9L483.7 66.7L484.2 66.6L484.6 66.6L485.0 66.8L485.4 67.2L485.9 67.8L486.3 68.5L486.7 69.5L487.1 70.5L487.5 71.8L488.0 73.2L488.4 74.8L488.8 76.5L489.2 78.4L489.7 80.4L490.1 82.5L490.5 84.8L490.9 87.1L491.4 89.6L491.8 92.2L492.2 94.8L492.6 97.5L493.1 100.3L493.5 103.1L493.9 106.0L494.3 108.9L494.8 111.8L495.2 114.7L495.6 117.6L496.0 120.6L496.4 123.5L496.9 126.4L497.3 129.3L497.7 132.1L498.1 135.0L498.6 137.8L499.0 140.5L499.4 143.2L499.8 145.9L500.3 148.5L500.7 151.0L501.1 153.6L501.5 156.0L502.0 158.4L502.4 160.8L502.8 163.0L503.2 165.3L503.6 167.4L504.1 169.6L504.5 171.6L504.9 173.6L505.3 175.6L505.8 177.5L506.2 179.3L506.6 181.1L507.0 182.8L507.5 184.5L507.9 186.2L508.3 187.7L508.7 189.3L509.2 190.8L509.6 192.2L510.0 193.6L510.4 195.0L510.9 196.3L511.3 197.6L511.7 198.8L512.1 200.1L512.5 201.2L513.0 202.4L513.4 203.4L513.8 204.5L514.2 205.5L514.7 206.5L515.1 207.5L515.5 208.4L515.9 209.4L516.4 210.2L516.8 211.1L517.2 211.9L517.6 212.7L518.1 213.5L518.5 214.3L518.9 215.0L519.3 215.7L519.7 216.4L520.2 217.1L520.6 217.7L521.0 218.4L521.4 219.0L521.9 219.6L522.3 220.1L522.7 220.7L523.1 221.2L523.6 221.8L524.0 222.3L524.4 222.8L524.8 223.3L525.3 223.7L525.7 224.2L526.1 224.6L526.5 225.1L527.0 225.5L527.4 225.9L527.8 226.3L528.2 226.7L528.6 227.0L529.1 227.4L529.5 227.7L529.9 228.1L530.3 228.4L530.8 228.7L531.2 229.0L531.6 229.3L532.0 229.6L532.5 229.9L532.9 230.2L533.3 230.5L533.7 230.7L534.2 231.0L534.6 231.2L535.0 231.5L535.4 231.7L535.8 231.9L536.3 232.1L536.7 232.3L537.1 232.5L537.5 232.7L538.0 232.9L538.4 233.1L538.8 233.3L539.2 233.5L539.7 233.7L540.1 233.8L540.5 234.0L540.9 234.1L541.4 234.3L541.8 234.4L542.2 234.6L542.6 234.7L543.1 234.9L543.5 235.0L543.9 235.1L544.3 235.2L544.7 235.3L545.2 235.5L545.6 235.6L546.0 235.7L546.4 235.8L546.9 235.9L547.3 236.0L547.7 236.1L548.1 236.1L548.6 236.2L549.0 236.3L549.4 236.4L549.8 236.5L550.3 236.5L550.7 236.6L551.1 236.7L551.5 236.7L551.9 236.8L552.4 236.9L552.8 236.9L553.2 237.0L553.6 237.0L554.1 237.1L554.5 237.1L554.9 237.2L555.3 237.2L555.8 237.2L556.2 237.3L556.6 237.3L557.0 237.3L557.5 237.4L557.9 237.4L558.3 237.4L558.7 237.5L559.2 237.5L559.6 237.5L560.0 237.5" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 151.7L52.4 151.7L52.8 151.7L53.3 151.7L53.7 151.7L54.1 151.7L54.5 151.7L55.0 151.7L55.4 151.7L55.8 151.7L56.2 151.7L56.7 151.7L57.1 151.7L57.5 151.7L57.9 151.7L58.4 151.7L58.8 151.7L59.2 151.7L59.6 151.7L60.1 151.7L60.5 151.7L60.9 151.7L61.3 151.7L61.7 151.7L62.2 151.7L62.6 151.7L63.0 151.7L63.4 151.7L63.9 151.7L64.3 151.7L64.7 151.7L65.1 151.7L65.6 151.7L66.0 151.7L66.4 151.7L66.8 151.7L67.3 151.7L67.7 151.7L68.1 151.7L68.5 151.7L68.9 151.7L69.4 151.7L69.8 151.7L70.2 151.7L70.6 151.7L71.1 151.7L71.5 151.7L71.9 151.7L72.3 151.7L72.8 151.7L73.2 151.7L73.6 151.7L74.0 151.7L74.5 151.7L74.9 151.7L75.3 151.7L75.7 151.7L76.2 151.7L76.6 151.7L77.0 151.7L77.4 151.7L77.8 151.7L78.3 151.7L78.7 151.7L79.1 151.7L79.5 151.7L80.0 151.7L80.4 151.7L80.8 151.7L81.2 151.7L81.7 151.7L82.1 151.7L82.5 151.7L82.9 151.7L83.4 151.7L83.8 151.7L84.2 151.7L84.6 151.7L85.0 151.7L85.5 151.7L85.9 151.7L86.3 151.7L86.7 151.7L87.2 151.7L87.6 151.7L88.0 151.7L88.4 151.7L88.9 151.7L89.3 151.7L89.7 151.7L90.1 151.7L90.6 151.7L91.0 151.7L91.4 151.7L91.8 151.7L92.3 151.7L92.7 151.7L93.1 151.7L93.5 151.7L93.9 151.7L94.4 151.7L94.8 151.7L95.2 151.7L95.6 151.7L96.1 151.7L96.5 151.7L96.9 151.7L97.3 151.7L97.8 151.7L98.2 151.7L98.6 151.7L99.0 151.7L99.5 151.7L99.9 151.7L100.3 151.7L100.7 151.7L101.1 151.7L101.6 151.7L102.0 151.7L102.4 151.7L102.8 151.7L103.3 151.7L103.7 151.7L104.1 151.7L104.5 151.7L105.0 151.7L105.4 151.7L105.8 151.7L106.2 151.7L106.7 151.7L107.1 151.7L107.5 151.7L107.9 151.7L108.4 151.7L108.8 151.7L109.2 151.7L109.6 151.7L110.0 151.7L110.5 151.7L110.9 151.7L111.3 151.7L111.7 151.7L112.2 151.7L112.6 151.7L113.0 151.7L113.4 151.7L113.9 151.7L114.3 151.7L114.7 151.7L115.1 151.7L115.6 151.7L116.0 151.7L116.4 151.7L116.8 151.7L117.2 151.7L117.7 151.7L118.1 151.7L118.5 151.7L118.9 151.7L119.4 151.7L119.8 151.7L120.2 151.7L120.6 151.7L121.1 151.7L121.5 151.7L121.9 151.7L122.3 151.7L122.8 151.7L123.2 151.7L123.6 151.7L124.0 151.7L124.5 151.7L124.9 151.7L125.3 151.7L125.7 151.7L126.1 151.7L126.6 151.7L127.0 151.7L127.4 151.7L127.8 151.7L128.3 151.7L128.7 151.7L129.1 151.7L129.5 151.7L130.0 151.7L130.4 151.7L130.8 151.7L131.2 151.7L131.7 151.7L132.1 151.7L132.5 151.7L132.9 151.7L133.3 151.7L133.8 151.7L134.2 151.7L134.6 151.7L135.0 151.7L135.5 151.7L135.9 151.7L136.3 151.7L136.7 151.7L137.2 151.7L137.6 151.7L138.0 151.7L138.4 151.7L138.9 151.7L139.3 151.7L139.7 151.7L140.1 151.7L140.6 151.7L141.0 151.7L141.4 151.7L141.8 151.7L142.2 151.7L142.7 151.7L143.1 151.7L143.5 151.7L143.9 151.7L144.4 151.7L144.8 151.7L145.2 151.7L145.6 151.7L146.1 151.7L146.5 151.7L146.9 151.7L147.3 151.7L147.8 151.7L148.2 151.7L148.6 151.7L149.0 151.7L149.4 151.7L149.9 151.7L150.3 151.7L150.7 151.7L151.1 151.7L151.6 151.7L152.0 151.7L152.4 151.7L152.8 151.7L153.3 151.7L153.7 151.7L154.1 151.7L154.5 151.7L155.0 151.7L155.4 151.7L155.8 151.7L156.2 151.7L156.7 151.7L157.1 151.7L157.5 151.7L157.9 151.7L158.3 151.7L158.8 151.7L159.2 151.7L159.6 151.7L160.0 151.7L160.5 151.7L160.9 151.7L161.3 151.7L161.7 151.7L162.2 151.7L162.6 151.7L163.0 151.7L163.4 151.7L163.9 151.7L164.3 151.7L164.7 151.7L165.1 151.7L165.5 151.7L166.0 151.7L166.4 151.7L166.8 151.7L167.2 151.8L167.7 151.8L168.1 151.8L168.5 151.8L168.9 151.8L169.4 151.8L169.8 151.8L170.2 151.8L170.6 151.8L171.1 151.8L171.5 151.8L171.9 151.8L172.3 151.8L172.8 151.8L173.2 151.8L173.6 151.8L174.0 151.8L174.4 151.8L174.9 151.8L175.3 151.8L175.7 151.8L176.1 151.8L176.6 151.8L177.0 151.8L177.4 151.8L177.8 151.8L178.3 151.8L178.7 151.8L179.1 151.8L179.5 151.8L180.0 151.8L180.4 151.8L180.8 151.8L181.2 151.8L181.6 151.8L182.1 151.8L182.5 151.8L182.9 151.8L183.3 151.8L183.8 151.8L184.2 151.8L184.6 151.8L185.0 151.8L185.5 151.8L185.9 151.8L186.3 151.8L186.7 151.8L187.2 151.8L187.6 151.8L188.0 151.8L188.4 151.8L188.9 151.8L189.3 151.8L189.7 151.8L190.1 151.8L190.5 151.8L191.0 151.8L191.4 151.8L191.8 151.8L192.2 151.8L192.7 151.8L193.1 151.8L193.5 151.8L193.9 151.8L194.4 151.8L194.8 151.8L195.2 151.8L195.6 151.8L196.1 151.8L196.5 151.8L196.9 151.8L197.3 151.8L197.7 151.8L198.2 151.8L198.6 151.8L199.0 151.8L199.4 151.8L199.9 151.8L200.3 151.8L200.7 151.8L201.1 151.8L201.6 151.8L202.0 151.8L202.4 151.8L202.8 151.8L203.3 151.8L203.7 151.8L204.1 151.8L204.5 151.8L205.0 151.8L205.4 151.8L205.8 151.8L206.2 151.8L206.6 151.8L207.1 151.8L207.5 151.8L207.9 151.8L208.3 151.8L208.8 151.8L209.2 151.8L209.6 151.8L210.0 151.8L210.5 151.8L210.9 151.8L211.3 151.8L211.7 151.8L212.2 151.8L212.6 151.8L213.0 151.8L213.4 151.8L213.8 151.8L214.3 151.8L214.7 151.8L215.1 151.8L215.5 151.8L216.0 151.8L216.4 151.8L216.8 151.8L217.2 151.8L217.7 151.8L218.1 151.8L218.5 151.8L218.9 151.8L219.4 151.8L219.8 151.8L220.2 151.8L220.6 151.8L221.1 151.8L221.5 151.8L221.9 151.8L222.3 151.8L222.7 151.8L223.2 151.8L223.6 151.8L224.0 151.8L224.4 151.8L224.9 151.8L225.3 151.8L225.7 151.8L226.1 151.8L226.6 151.8L227.0 151.8L227.4 151.9L227.8 151.9L228.3 151.9L228.7 151.9L229.1 151.9L229.5 151.9L229.9 151.9L230.4 151.9L230.8 151.9L231.2 151.9L231.6 151.9L232.1 151.9L232.5 151.9L232.9 151.9L233.3 151.9L233.8 151.9L234.2 151.9L234.6 151.9L235.0 151.9L235.5 151.9L235.9 151.9L236.3 151.9L236.7 151.9L237.2 151.9L237.6 151.9L238.0 151.9L238.4 151.9L238.8 151.9L239.3 151.9L239.7 151.9L240.1 151.9L240.5 151.9L241.0 151.9L241.4 151.9L241.8 151.9L242.2 151.9L242.7 151.9L243.1 151.9L243.5 151.9L243.9 151.9L244.4 151.9L244.8 151.9L245.2 151.9L245.6 151.9L246.0 151.9L246.5 151.9L246.9 151.9L247.3 151.9L247.7 151.9L248.2 151.9L248.6 151.9L249.0 152.0L249.4 152.0L249.9 152.0L250.3 152.0L250.7 152.0L251.1 152.0L251.6 152.0L252.0 152.0L252.4 152.0L252.8 152.0L253.3 152.0L253.7 152.0L254.1 152.0L254.5 152.0L254.9 152.0L255.4 152.0L255.8 152.0L256.2 152.0L256.6 152.0L257.1 152.0L257.5 152.0L257.9 152.0L258.3 152.0L258.8 152.0L259.2 152.0L259.6 152.0L260.0 152.0L260.5 152.0L260.9 152.0L261.3 152.0L261.7 152.0L262.1 152.0L262.6 152.0L263.0 152.1L263.4 152.1L263.8 152.1L264.3 152.1L264.7 152.1L265.1 152.1L265.5 152.1L266.0 152.1L266.4 152.1L266.8 152.1L267.2 152.1L267.7 152.1L268.1 152.1L268.5 152.1L268.9 152.1L269.4 152.1L269.8 152.1L270.2 152.1L270.6 152.1L271.0 152.1L271.5 152.1L271.9 152.1L272.3 152.1L272.7 152.2L273.2 152.2L273.6 152.2L274.0 152.2L274.4 152.2L274.9 152.2L275.3 152.2L275.7 152.2L276.1 152.2L276.6 152.2L277.0 152.2L277.4 152.2L277.8 152.2L278.2 152.2L278.7 152.2L279.1 152.2L279.5 152.2L279.9 152.2L280.4 152.2L280.8 152.3L281.2 152.3L281.6 152.3L282.1 152.3L282.5 152.3L282.9 152.3L283.3 152.3L283.8 152.3L284.2 152.3L284.6 152.3L285.0 152.3L285.5 152.3L285.9 152.3L286.3 152.3L286.7 152.3L287.1 152.4L287.6 152.4L288.0 152.4L288.4 152.4L288.8 152.4L289.3 152.4L289.7 152.4L290.1 152.4L290.5 152.4L291.0 152.4L291.4 152.4L291.8 152.4L292.2 152.4L292.7 152.4L293.1 152.5L293.5 152.5L293.9 152.5L294.3 152.5L294.8 152.5L295.2 152.5L295.6 152.5L296.0 152.5L296.5 152.5L296.9 152.5L297.3 152.5L297.7 152.6L298.2 152.6L298.6 152.6L299.0 152.6L299.4 152.6L299.9 152.6L300.3 152.6L300.7 152.6L301.1 152.6L301.6 152.6L302.0 152.7L302.4 152.7L302.8 152.7L303.2 152.7L303.7 152.7L304.1 152.7L304.5 152.7L304.9 152.7L305.4 152.7L305.8 152.7L306.2 152.8L306.6 152.8L307.1 152.8L307.5 152.8L307.9 152.8L308.3 152.8L308.8 152.8L309.2 152.8L309.6 152.9L310.0 152.9L310.4 152.9L310.9 152.9L311.3 152.9L311.7 152.9L312.1 152.9L312.6 152.9L313.0 153.0L313.4 153.0L313.8 153.0L314.3 153.0L314.7 153.0L315.1 153.0L315.5 153.0L316.0 153.1L316.4 153.1L316.8 153.1L317.2 153.1L317.7 153.1L318.1 153.1L318.5 153.1L318.9 153.2L319.3 153.2L319.8 153.2L320.2 153.2L320.6 153.2L321.0 153.2L321.5 153.3L321.9 153.3L322.3 153.3L322.7 153.3L323.2 153.3L323.6 153.3L324.0 153.4L324.4 153.4L324.9 153.4L325.3 153.4L325.7 153.4L326.1 153.5L326.5 153.5L327.0 153.5L327.4 153.5L327.8 153.5L328.2 153.5L328.7 153.6L329.1 153.6L329.5 153.6L329.9 153.6L330.4 153.6L330.8 153.7L331.2 153.7L331.6 153.7L332.1 153.7L332.5 153.8L332.9 153.8L333.3 153.8L333.8 153.8L334.2 153.8L334.6 153.9L335.0 153.9L335.4 153.9L335.9 153.9L336.3 154.0L336.7 154.0L337.1 154.0L337.6 154.0L338.0 154.0L338.4 154.1L338.8 154.1L339.3 154.1L339.7 154.1L340.1 154.2L340.5 154.2L341.0 154.2L341.4 154.3L341.8 154.3L342.2 154.3L342.6 154.3L343.1 154.4L343.5 154.4L343.9 154.4L344.3 154.4L344.8 154.5L345.2 154.5L345.6 154.5L346.0 154.6L346.5 154.6L346.9 154.6L347.3 154.6L347.7 154.7L348.2 154.7L348.6 154.7L349.0 154.8L349.4 154.8L349.9 154.8L350.3 154.9L350.7 154.9L351.1 154.9L351.5 154.9L352.0 155.0L352.4 155.0L352.8 155.0L353.2 155.1L353.7 155.1L354.1 155.1L354.5 155.2L354.9 155.2L355.4 155.2L355.8 155.3L356.2 155.3L356.6 155.4L357.1 155.4L357.5 155.4L357.9 155.5L358.3 155.5L358.7 155.5L359.2 155.6L359.6 155.6L360.0 155.6L360.4 155.7L360.9 155.7L361.3 155.8L361.7 155.8L362.1 155.8L362.6 155.9L363.0 155.9L363.4 156.0L363.8 156.0L364.3 156.0L364.7 156.1L365.1 156.1L365.5 156.2L366.0 156.2L366.4 156.2L366.8 156.3L367.2 156.3L367.6 156.4L368.1 156.4L368.5 156.4L368.9 156.5L369.3 156.5L369.8 156.6L370.2 156.6L370.6 156.7L371.0 156.7L371.5 156.7L371.9 156.8L372.3 156.8L372.7 156.9L373.2 156.9L373.6 157.0L374.0 157.0L374.4 157.1L374.8 157.1L375.3 157.2L375.7 157.2L376.1 157.2L376.5 157.3L377.0 157.3L377.4 157.4L377.8 157.4L378.2 157.5L378.7 157.5L379.1 157.6L379.5 157.6L379.9 157.7L380.4 157.7L380.8 157.8L381.2 157.8L381.6 157.9L382.1 157.9L382.5 158.0L382.9 158.0L383.3 158.1L383.7 158.1L384.2 158.1L384.6 158.2L385.0 158.2L385.4 158.3L385.9 158.3L386.3 158.4L386.7 158.4L387.1 158.5L387.6 158.5L388.0 158.6L388.4 158.6L388.8 158.7L389.3 158.7L389.7 158.8L390.1 158.8L390.5 158.9L390.9 158.9L391.4 159.0L391.8 159.0L392.2 159.1L392.6 159.1L393.1 159.2L393.5 159.2L393.9 159.3L394.3 159.3L394.8 159.3L395.2 159.4L395.6 159.4L396.0 159.5L396.5 159.5L396.9 159.6L397.3 159.6L397.7 159.7L398.2 159.7L398.6 159.7L399.0 159.8L399.4 159.8L399.8 159.9L400.3 159.9L400.7 159.9L401.1 160.0L401.5 160.0L402.0 160.1L402.4 160.1L402.8 160.1L403.2 160.2L403.7 160.2L404.1 160.2L404.5 160.3L404.9 160.3L405.4 160.3L405.8 160.4L406.2 160.4L406.6 160.4L407.0 160.5L407.5 160.5L407.9 160.5L408.3 160.5L408.7 160.5L409.2 160.6L409.6 160.6L410.0 160.6L410.4 160.6L410.9 160.6L411.3 160.7L411.7 160.7L412.1 160.7L412.6 160.7L413.0 160.7L413.4 160.7L413.8 160.7L414.3 160.7L414.7 160.7L415.1 160.7L415.5 160.7L415.9 160.7L416.4 160.7L416.8 160.7L417.2 160.7L417.6 160.7L418.1 160.6L418.5 160.6L418.9 160.6L419.3 160.6L419.8 160.6L420.2 160.5L420.6 160.5L421.0 160.5L421.5 160.4L421.9 160.4L422.3 160.3L422.7 160.3L423.1 160.2L423.6 160.2L424.0 160.1L424.4 160.1L424.8 160.0L425.3 159.9L425.7 159.9L426.1 159.8L426.5 159.7L427.0 159.6L427.4 159.5L427.8 159.4L428.2 159.3L428.7 159.2L429.1 159.1L429.5 159.0L429.9 158.9L430.4 158.8L430.8 158.7L431.2 158.5L431.6 158.4L432.0 158.2L432.5 158.1L432.9 157.9L433.3 157.8L433.7 157.6L434.2 157.4L434.6 157.3L435.0 157.1L435.4 156.9L435.9 156.7L436.3 156.5L436.7 156.3L437.1 156.0L437.6 155.8L438.0 155.6L438.4 155.3L438.8 155.1L439.2 154.8L439.7 154.5L440.1 154.3L440.5 154.0L440.9 153.7L441.4 153.4L441.8 153.1L442.2 152.7L442.6 152.4L443.1 152.1L443.5 151.7L443.9 151.3L444.3 150.9L444.8 150.6L445.2 150.2L445.6 149.7L446.0 149.3L446.5 148.9L446.9 148.4L447.3 148.0L447.7 147.5L448.1 147.0L448.6 146.5L449.0 146.0L449.4 145.5L449.8 144.9L450.3 144.4L450.7 143.8L451.1 143.2L451.5 142.6L452.0 142.0L452.4 141.3L452.8 140.7L453.2 140.0L453.7 139.4L454.1 138.7L454.5 137.9L454.9 137.2L455.3 136.5L455.8 135.7L456.2 134.9L456.6 134.1L457.0 133.3L457.5 132.5L457.9 131.6L458.3 130.7L458.7 129.8L459.2 128.9L459.6 128.0L460.0 127.1L460.4 126.1L460.9 125.1L461.3 124.1L461.7 123.1L462.1 122.1L462.6 121.1L463.0 120.0L463.4 118.9L463.8 117.8L464.2 116.7L464.7 115.6L465.1 114.5L465.5 113.4L465.9 112.2L466.4 111.1L466.8 109.9L467.2 108.8L467.6 107.6L468.1 106.5L468.5 105.3L468.9 104.1L469.3 103.0L469.8 101.8L470.2 100.7L470.6 99.6L471.0 98.5L471.4 97.4L471.9 96.3L472.3 95.2L472.7 94.2L473.1 93.2L473.6 92.3L474.0 91.3L474.4 90.5L474.8 89.6L475.3 88.8L475.7 88.1L476.1 87.4L476.5 86.8L477.0 86.2L477.4 85.8L477.8 85.3L478.2 85.0L478.7 84.7L479.1 84.5L479.5 84.4L479.9 84.4L480.3 84.5L480.8 84.6L481.2 84.9L481.6 85.2L482.0 85.6L482.5 86.2L482.9 86.8L483.3 87.5L483.7 88.3L484.2 89.2L484.6 90.2L485.0 91.2L485.4 92.4L485.9 93.6L486.3 95.0L486.7 96.4L487.1 97.9L487.5 99.4L488.0 101.0L488.4 102.7L488.8 104.4L489.2 106.2L489.7 108.1L490.1 110.0L490.5 111.9L490.9 113.9L491.4 115.9L491.8 117.9L492.2 119.9L492.6 122.0L493.1 124.1L493.5 126.2L493.9 128.2L494.3 130.3L494.8 132.4L495.2 134.5L495.6 136.6L496.0 138.7L496.4 140.8L496.9 142.8L497.3 144.8L497.7 146.8L498.1 148.8L498.6 150.8L499.0 152.7L499.4 154.6L499.8 156.5L500.3 158.4L500.7 160.2L501.1 162.0L501.5 163.7L502.0 165.5L502.4 167.2L502.8 168.8L503.2 170.4L503.6 172.0L504.1 173.6L504.5 175.1L504.9 176.6L505.3 178.1L505.8 179.5L506.2 180.9L506.6 182.3L507.0 183.6L507.5 184.9L507.9 186.2L508.3 187.4L508.7 188.7L509.2 189.8L509.6 191.0L510.0 192.1L510.4 193.2L510.9 194.3L511.3 195.3L511.7 196.3L512.1 197.3L512.5 198.3L513.0 199.2L513.4 200.2L513.8 201.1L514.2 201.9L514.7 202.8L515.1 203.6L515.5 204.4L515.9 205.2L516.4 206.0L516.8 206.7L517.2 207.4L517.6 208.1L518.1 208.8L518.5 209.5L518.9 210.2L519.3 210.8L519.7 211.4L520.2 212.0L520.6 212.6L521.0 213.2L521.4 213.7L521.9 214.3L522.3 214.8L522.7 215.3L523.1 215.8L523.6 216.3L524.0 216.8L524.4 217.3L524.8 217.7L525.3 218.2L525.7 218.6L526.1 219.0L526.5 219.4L527.0 219.8L527.4 220.2L527.8 220.6L528.2 221.0L528.6 221.3L529.1 221.7L529.5 222.0L529.9 222.4L530.3 222.7L530.8 223.0L531.2 223.3L531.6 223.6L532.0 223.9L532.5 224.2L532.9 224.4L533.3 224.7L533.7 225.0L534.2 225.2L534.6 225.5L535.0 225.7L535.4 226.0L535.8 226.2L536.3 226.4L536.7 226.6L537.1 226.9L537.5 227.1L538.0 227.3L538.4 227.5L538.8 227.7L539.2 227.8L539.7 228.0L540.1 228.2L540.5 228.4L540.9 228.5L541.4 228.7L541.8 228.9L542.2 229.0L542.6 229.2L543.1 229.3L543.5 229.4L543.9 229.6L544.3 229.7L544.7 229.9L545.2 230.0L545.6 230.1L546.0 230.2L546.4 230.3L546.9 230.5L547.3 230.6L547.7 230.7L548.1 230.8L548.6 230.9L549.0 231.0L549.4 231.1L549.8 231.2L550.3 231.3L550.7 231.4L551.1 231.5L551.5 231.6L551.9 231.6L552.4 231.7L552.8 231.8L553.2 231.9L553.6 232.0L554.1 232.0L554.5 232.1L554.9 232.2L555.3 232.3L555.8 232.3L556.2 232.4L556.6 232.5L557.0 232.6L557.5 232.6L557.9 232.7L558.3 232.8L558.7 232.8L559.2 232.9L559.6 233.0L560.0 233.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0,1</text>
        <line x1="103.0" y1="262.0" x2="103.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="103.0" y="279.0" text-anchor="middle">0,2</text>
        <line x1="170.4" y1="262.0" x2="170.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="170.4" y="279.0" text-anchor="middle">0,5</text>
        <line x1="221.3" y1="262.0" x2="221.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="221.3" y="279.0" text-anchor="middle">1</text>
        <line x1="272.3" y1="262.0" x2="272.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="272.3" y="279.0" text-anchor="middle">2</text>
        <line x1="339.7" y1="262.0" x2="339.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="339.7" y="279.0" text-anchor="middle">5</text>
        <line x1="390.7" y1="262.0" x2="390.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="390.7" y="279.0" text-anchor="middle">10</text>
        <line x1="441.6" y1="262.0" x2="441.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="441.6" y="279.0" text-anchor="middle">20</text>
        <line x1="509.0" y1="262.0" x2="509.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="509.0" y="279.0" text-anchor="middle">50</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">100</text>
        <text x="306.0" y="298.0" text-anchor="middle">Frequenz der Hüllkurve in kHz, logarithmisch</text>
      </g>
    </svg>
  </div>
  <figcaption>Laufzeit der Hüllkurve durch das LC-Filter.</figcaption>
</figure>

Mit neuen Werten weicht die Verstärkung bis 20 kHz auf 20 m höchstens 0,46 dB
ab, auf 10 m 1,35 dB; das kostet höchstens 0,5 dB IMD3. Wichtiger ist die
Laufzeit: 11,6 µs, und bis 20 kHz schwankt sie nur um 0,9 µs, beim ersten
Entwurf waren es 4,4 µs. Die Firmware kann die Phase nur um eine feste Zeit
verzögern, deshalb zählt die Schwankung. Die Spitze knapp unter 40 kHz liegt
außerhalb der Hüllkurve.

### Die erste Platzierung
{: #erste-platzierung}

Am späten Nachmittag war die Platine vorbereitet: vier Lagen, 180 × 120 mm,
269 Bauteile nach Funktionsgruppen platziert, Leiterbahnklassen und
Designregeln eingerichtet.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/02-platine-3d-erster-stand.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/02-platine-3d-erster-stand.jpg"
         alt="3D-Ansicht der ersten Platzierung von oben: links unten der Pico 2, vorne drei Klinkenbuchsen und Bedienelemente, hinten rechts die BNC-Buchse, rechts Ringkerne und die drei Endstufentransistoren, links der Rahmen für das Abschirmblech des Begrenzers">
  </a>
  <figcaption>Der erste Stand vom 3. Dezember: ein Band, 180 × 120 mm.</figcaption>
</figure>

Dazu kam ein Layout-Leitfaden mit neun Stellen, an denen das Layout
entscheidet, ob die Schaltung so arbeitet wie gerechnet; sie stehen beim
heutigen Grundriss (Abb. 45). Neu waren außerdem vier 1-nF-Kondensatoren
direkt an den Kontakten der Buchsen für Mikrofon und Taste. Sie leiten HF, die
die Kabel einfangen, schon an der Buchse nach Masse ab.

## 4. Dezember: vier Bänder
{: #vier-baender}

Zuerst bekam die Stückliste Teilenummern, mit Würth Elektronik als erster
Quelle, wo Würth das Teil herstellt. Die Drossel der Endstufe wurde ein
FT50-61: Mit dem zuerst geplanten FT37-43 lag der Wirkungsgrad zwei Punkte
tiefer. Danach wurden aus einem Band vier.

### Relais statt Bandmodule
{: #relais}

Statt steckbarer Bandmodule hat jedes Band sein eigenes Klasse-E-Netzwerk,
einen Tiefpass und einen Bandpass, jeweils hinter einem Relais. Im HF-Weg gibt
es damit keine Steckverbinder, und jedes Band lässt sich auf derselben Platine
testen. Jedes Netzwerk ist so ausgelegt, dass die Transistoren auf allen
Bändern dieselbe Last sehen und die Stufe bei 11 V über das ganze Band
mindestens 5 W bringt. Bestückt werden zuerst 20 und 10 m, denn 10 m ist das
anspruchsvollste Band. 11 m empfängt das Gerät über die Filter von 10 m, Senden
ist dort per Lötbrücke und in der Firmware gesperrt.

| Band | Leistung bei 11 V | Wirkungsgrad | IMD3 nach Vorverzerrung |
|---|---|---|---|
| 80 m | 5,0–5,6 W | 80–83 % | −62,9 dBc |
| 40 m | 5,0–6,0 W | 82–83 % | −61,0 dBc |
| 20 m | 5,2–5,6 W | 83–84 % | −52,1 dBc |
| 10 m | 5,4–6,2 W | 81–84 % | −47,2 dBc |
{: .messwerte}

Leistung und Wirkungsgrad vom unteren bis zum oberen Bandende, IMD3 in der
Bandmitte mit idealem Phasenpfad und 10 % Modellfehler.
{: .legende}

Die unteren Bänder sind die saubereren: Je höher das Band, desto stärker wirkt
die spannungsabhängige Kapazität der Transistoren. Auch 10 m bleibt nach der
Vorverzerrung 53 dB unter der Spitzenleistung. Was hinter der Tabelle steckt,
zeigen drei Kurven, jeweils in der Mitte des Bandes:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Liniendiagramm: Wirkungsgrad der Endstufe in der Bandmitte über der Versorgungsspannung von 1 bis 12 Volt, für 80, 40, 20 und 10 Meter. Alle Linien verlaufen fast waagrecht: 80 Meter 81,4 bis 82,3 Prozent, 40 Meter 82,8 bis 83,7, 20 Meter 83,9 bis 84,8, 10 Meter 79,6 bis 82,8 Prozent, dort am niedrigsten bei kleiner Spannung.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Wirkungsgrad der Endstufe in %</text>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#e8e5e0"/>
        <text x="45.0" y="248.0" text-anchor="end">75</text>
        <line x1="52.0" y1="180.0" x2="560.0" y2="180.0" stroke="#e8e5e0"/>
        <text x="45.0" y="184.0" text-anchor="end">80</text>
        <line x1="52.0" y1="116.0" x2="560.0" y2="116.0" stroke="#e8e5e0"/>
        <text x="45.0" y="120.0" text-anchor="end">85</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">90</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="133.3" y1="52.0" x2="133.3" y2="244.0" stroke="#e8e5e0"/>
        <line x1="214.6" y1="52.0" x2="214.6" y2="244.0" stroke="#e8e5e0"/>
        <line x1="295.8" y1="52.0" x2="295.8" y2="244.0" stroke="#e8e5e0"/>
        <line x1="377.1" y1="52.0" x2="377.1" y2="244.0" stroke="#e8e5e0"/>
        <line x1="458.4" y1="52.0" x2="458.4" y2="244.0" stroke="#e8e5e0"/>
        <line x1="539.7" y1="52.0" x2="539.7" y2="244.0" stroke="#e8e5e0"/>
        <path d="M92.6 150.6L133.3 154.4L173.9 157.0L214.6 158.2L295.8 159.5L377.1 160.8L458.4 160.8L499.0 162.1L539.7 162.1" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="92.6" cy="150.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="154.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="157.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="158.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="159.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="160.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="160.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="162.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="162.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 132.6L133.3 137.8L173.9 140.3L214.6 140.3L295.8 141.6L377.1 142.9L458.4 142.9L499.0 144.2L539.7 144.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="132.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="137.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="140.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="140.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="141.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="142.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="142.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="144.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="144.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 118.6L133.3 123.7L173.9 125.0L214.6 126.2L295.8 127.5L377.1 128.8L458.4 130.1L499.0 130.1L539.7 130.1" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="118.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="123.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="125.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="126.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="127.5" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="128.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="130.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="130.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="130.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 185.1L133.3 167.2L173.9 157.0L214.6 151.8L295.8 146.7L377.1 144.2L458.4 144.2L499.0 144.2L539.7 144.2" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="185.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="167.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="157.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="151.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="146.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="144.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="144.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="144.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="144.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="244.0" x2="52.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="52.0" y="261.0" text-anchor="middle">0</text>
        <line x1="133.3" y1="244.0" x2="133.3" y2="248.0" stroke="#b8b5ae"/>
        <text x="133.3" y="261.0" text-anchor="middle">2</text>
        <line x1="214.6" y1="244.0" x2="214.6" y2="248.0" stroke="#b8b5ae"/>
        <text x="214.6" y="261.0" text-anchor="middle">4</text>
        <line x1="295.8" y1="244.0" x2="295.8" y2="248.0" stroke="#b8b5ae"/>
        <text x="295.8" y="261.0" text-anchor="middle">6</text>
        <line x1="377.1" y1="244.0" x2="377.1" y2="248.0" stroke="#b8b5ae"/>
        <text x="377.1" y="261.0" text-anchor="middle">8</text>
        <line x1="458.4" y1="244.0" x2="458.4" y2="248.0" stroke="#b8b5ae"/>
        <text x="458.4" y="261.0" text-anchor="middle">10</text>
        <line x1="539.7" y1="244.0" x2="539.7" y2="248.0" stroke="#b8b5ae"/>
        <text x="539.7" y="261.0" text-anchor="middle">12</text>
        <text x="306.0" y="280.0" text-anchor="middle">Versorgungsspannung V_ENV in V</text>
      </g>
    </svg>
  </div>
  <figcaption>Wirkungsgrad über der Versorgung, Mitte jedes Bandes.</figcaption>
</figure>

Zwischen 1 und 12 V ändert sich der Wirkungsgrad auf 80, 40 und 20 m um weniger
als einen Prozentpunkt, auf 10 m um gut drei. Ein linearer Verstärker erreicht
etwa 50 % nur bei voller Leistung. Weil Sprache die meiste Zeit leise ist,
spart Polar beim Sprechen so viel Strom (Abb. 21).

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Liniendiagramm: Abweichung der Ausgangsamplitude von der idealen Geraden durch den Wert bei 12 Volt, über der Versorgungsspannung von 1 bis 12 Volt. 80 Meter bleibt innerhalb von 0,2 Prozent, 40 Meter liegt bis zu 1,6 Prozent darüber, 20 und 10 Meter fallen zu kleiner Spannung hin auf −5,5 und −4,8 Prozent.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Abweichung der Amplitude von der Geraden in %</text>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#e8e5e0"/>
        <text x="45.0" y="248.0" text-anchor="end">−6</text>
        <line x1="52.0" y1="196.0" x2="560.0" y2="196.0" stroke="#e8e5e0"/>
        <text x="45.0" y="200.0" text-anchor="end">−4</text>
        <line x1="52.0" y1="148.0" x2="560.0" y2="148.0" stroke="#e8e5e0"/>
        <text x="45.0" y="152.0" text-anchor="end">−2</text>
        <line x1="52.0" y1="100.0" x2="560.0" y2="100.0" stroke="#e8e5e0"/>
        <text x="45.0" y="104.0" text-anchor="end">0</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">2</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="133.3" y1="52.0" x2="133.3" y2="244.0" stroke="#e8e5e0"/>
        <line x1="214.6" y1="52.0" x2="214.6" y2="244.0" stroke="#e8e5e0"/>
        <line x1="295.8" y1="52.0" x2="295.8" y2="244.0" stroke="#e8e5e0"/>
        <line x1="377.1" y1="52.0" x2="377.1" y2="244.0" stroke="#e8e5e0"/>
        <line x1="458.4" y1="52.0" x2="458.4" y2="244.0" stroke="#e8e5e0"/>
        <line x1="539.7" y1="52.0" x2="539.7" y2="244.0" stroke="#e8e5e0"/>
        <path d="M92.6 102.4L133.3 104.8L173.9 104.8L214.6 102.4L295.8 102.4L377.1 100.0L458.4 100.0L499.0 100.0L539.7 100.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="92.6" cy="102.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="104.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="104.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="102.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="102.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 76.0L133.3 61.6L173.9 73.6L214.6 80.8L295.8 90.4L377.1 95.2L458.4 97.6L499.0 100.0L539.7 100.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="76.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="61.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="73.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="80.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="90.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="95.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="97.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 232.0L133.3 205.6L173.9 184.0L214.6 167.2L295.8 143.2L377.1 124.0L458.4 109.6L499.0 104.8L539.7 100.0" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="232.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="205.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="184.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="167.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="143.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="124.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="109.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="104.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="100.0" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 215.2L133.3 212.8L173.9 196.0L214.6 181.6L295.8 155.2L377.1 133.6L458.4 114.4L499.0 107.2L539.7 100.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="215.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="212.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="196.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="181.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="155.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="133.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="114.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="107.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="100.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="244.0" x2="52.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="52.0" y="261.0" text-anchor="middle">0</text>
        <line x1="133.3" y1="244.0" x2="133.3" y2="248.0" stroke="#b8b5ae"/>
        <text x="133.3" y="261.0" text-anchor="middle">2</text>
        <line x1="214.6" y1="244.0" x2="214.6" y2="248.0" stroke="#b8b5ae"/>
        <text x="214.6" y="261.0" text-anchor="middle">4</text>
        <line x1="295.8" y1="244.0" x2="295.8" y2="248.0" stroke="#b8b5ae"/>
        <text x="295.8" y="261.0" text-anchor="middle">6</text>
        <line x1="377.1" y1="244.0" x2="377.1" y2="248.0" stroke="#b8b5ae"/>
        <text x="377.1" y="261.0" text-anchor="middle">8</text>
        <line x1="458.4" y1="244.0" x2="458.4" y2="248.0" stroke="#b8b5ae"/>
        <text x="458.4" y="261.0" text-anchor="middle">10</text>
        <line x1="539.7" y1="244.0" x2="539.7" y2="248.0" stroke="#b8b5ae"/>
        <text x="539.7" y="261.0" text-anchor="middle">12</text>
        <text x="306.0" y="280.0" text-anchor="middle">Versorgungsspannung V_ENV in V</text>
      </g>
    </svg>
  </div>
  <figcaption>AM-AM: Abweichung von der idealen Geraden.</figcaption>
</figure>

Wie genau die Ausgangsamplitude der Versorgung folgt: auf 80 und 40 m auf 2 %,
auf 20 und 10 m fehlen bei kleiner Spannung bis zu 5,5 %. Wichtiger ist die
Phase:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 300" role="img"
         aria-label="Liniendiagramm: Phasenverschiebung des Ausgangssignals über der Versorgungsspannung, bezogen auf 12 Volt. Alle Kurven fallen zu kleinen Spannungen hin ab, umso stärker, je höher das Band: bei 1 Volt −4,5 Grad auf 80 Meter, −6,2 auf 40 Meter, −15,5 auf 20 Meter und −22,7 Grad auf 10 Meter.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Phase in Grad, bezogen auf 12 V</text>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#e8e5e0"/>
        <text x="45.0" y="248.0" text-anchor="end">−25</text>
        <line x1="52.0" y1="208.4" x2="560.0" y2="208.4" stroke="#e8e5e0"/>
        <text x="45.0" y="212.4" text-anchor="end">−20</text>
        <line x1="52.0" y1="172.9" x2="560.0" y2="172.9" stroke="#e8e5e0"/>
        <text x="45.0" y="176.9" text-anchor="end">−15</text>
        <line x1="52.0" y1="137.3" x2="560.0" y2="137.3" stroke="#e8e5e0"/>
        <text x="45.0" y="141.3" text-anchor="end">−10</text>
        <line x1="52.0" y1="101.8" x2="560.0" y2="101.8" stroke="#e8e5e0"/>
        <text x="45.0" y="105.8" text-anchor="end">−5</text>
        <line x1="52.0" y1="66.2" x2="560.0" y2="66.2" stroke="#e8e5e0"/>
        <text x="45.0" y="70.2" text-anchor="end">0</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="244.0" stroke="#e8e5e0"/>
        <line x1="133.3" y1="52.0" x2="133.3" y2="244.0" stroke="#e8e5e0"/>
        <line x1="214.6" y1="52.0" x2="214.6" y2="244.0" stroke="#e8e5e0"/>
        <line x1="295.8" y1="52.0" x2="295.8" y2="244.0" stroke="#e8e5e0"/>
        <line x1="377.1" y1="52.0" x2="377.1" y2="244.0" stroke="#e8e5e0"/>
        <line x1="458.4" y1="52.0" x2="458.4" y2="244.0" stroke="#e8e5e0"/>
        <line x1="539.7" y1="52.0" x2="539.7" y2="244.0" stroke="#e8e5e0"/>
        <path d="M92.6 98.2L133.3 86.1L173.9 80.4L214.6 76.9L295.8 72.6L377.1 69.8L458.4 67.6L499.0 66.9L539.7 66.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="92.6" cy="98.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="86.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="80.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="76.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="72.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="69.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="67.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="66.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="66.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 110.3L133.3 90.4L173.9 84.0L214.6 79.7L295.8 74.0L377.1 70.5L458.4 68.4L499.0 66.9L539.7 66.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="110.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="90.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="84.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="79.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="74.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="70.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="68.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="66.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="66.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 176.4L133.3 140.9L173.9 121.7L214.6 109.6L295.8 92.5L377.1 81.2L458.4 72.6L499.0 69.1L539.7 66.2" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="176.4" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="140.9" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="121.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="109.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="92.5" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="81.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="72.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="69.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="66.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M92.6 227.6L133.3 183.6L173.9 158.0L214.6 139.5L295.8 112.4L377.1 93.2L458.4 78.3L499.0 71.9L539.7 66.2" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="92.6" cy="227.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="133.3" cy="183.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="173.9" cy="158.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="214.6" cy="139.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="295.8" cy="112.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="377.1" cy="93.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="458.4" cy="78.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="499.0" cy="71.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="539.7" cy="66.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="244.0" x2="560.0" y2="244.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="244.0" x2="52.0" y2="248.0" stroke="#b8b5ae"/>
        <text x="52.0" y="261.0" text-anchor="middle">0</text>
        <line x1="133.3" y1="244.0" x2="133.3" y2="248.0" stroke="#b8b5ae"/>
        <text x="133.3" y="261.0" text-anchor="middle">2</text>
        <line x1="214.6" y1="244.0" x2="214.6" y2="248.0" stroke="#b8b5ae"/>
        <text x="214.6" y="261.0" text-anchor="middle">4</text>
        <line x1="295.8" y1="244.0" x2="295.8" y2="248.0" stroke="#b8b5ae"/>
        <text x="295.8" y="261.0" text-anchor="middle">6</text>
        <line x1="377.1" y1="244.0" x2="377.1" y2="248.0" stroke="#b8b5ae"/>
        <text x="377.1" y="261.0" text-anchor="middle">8</text>
        <line x1="458.4" y1="244.0" x2="458.4" y2="248.0" stroke="#b8b5ae"/>
        <text x="458.4" y="261.0" text-anchor="middle">10</text>
        <line x1="539.7" y1="244.0" x2="539.7" y2="248.0" stroke="#b8b5ae"/>
        <text x="539.7" y="261.0" text-anchor="middle">12</text>
        <text x="306.0" y="280.0" text-anchor="middle">Versorgungsspannung V_ENV in V</text>
      </g>
    </svg>
  </div>
  <figcaption>AM-PM: Phasendrehung bei sinkender Versorgung.</figcaption>
</figure>

Die Ausgangskapazität der BS170 gehört zum Schwingkreis und wächst, wenn die
Drainspannung sinkt. Je höher das Band, desto größer ihr Anteil an der
Kapazität des Kreises: Auf 80 m dreht die Phase bei 1 V um 4,5°, auf 10 m um
23°. Beides gleicht die Vorverzerrung aus, so gut das eingemessene Modell
stimmt; was übrig bleibt, steht in der Tabelle. Auch der Durchgriff wächst mit
dem Band, von −52 dB auf 80 m bis −42 dB auf 10 m (Abb. 13).

### Kopplung am Tiefpass
{: #kopplung-am-tiefpass}

Eine Schaltendstufe erzeugt neben der Sendefrequenz auch deren Vielfache, die
Oberwellen. Hinter dem Klasse-E-Netzwerk rechne ich vorsichtig mit −25 dBc für
die zweite Oberwelle. An der Antenne erlaubt sind bei 5 W −50 dBc, mein Ziel
sind −60 dBc. Den Rest erledigt je Band ein Tiefpass 7. Ordnung:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 330" role="img"
         aria-label="Liniendiagramm: Durchlass der Sende-Tiefpässe über der Frequenz von 0,5 bis 200 Megahertz, logarithmisch, für 80, 40, 20 und 10 Meter. Jede Kurve ist bis knapp über ihr Band flach bei 0 dB und fällt dann steil ab. Auf der doppelten Frequenz liegt sie je nach Band mindestens 40,5 bis 48,4 dB tiefer, auf der dreifachen 69,8 bis 81 dB, markiert als Balken.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Durchlass in dB</text>
        <rect x="217.0" y="52.0" width="7.0" height="222.0" fill="#f6e6da"/>
        <rect x="275.8" y="52.0" width="2.4" height="222.0" fill="#f6e6da"/>
        <rect x="334.5" y="52.0" width="2.1" height="222.0" fill="#f6e6da"/>
        <rect x="393.3" y="52.0" width="5.0" height="222.0" fill="#f6e6da"/>
        <line x1="52.0" y1="274.0" x2="560.0" y2="274.0" stroke="#e8e5e0"/>
        <text x="45.0" y="278.0" text-anchor="end">−140</text>
        <line x1="52.0" y1="243.4" x2="560.0" y2="243.4" stroke="#e8e5e0"/>
        <text x="45.0" y="247.4" text-anchor="end">−120</text>
        <line x1="52.0" y1="212.8" x2="560.0" y2="212.8" stroke="#e8e5e0"/>
        <text x="45.0" y="216.8" text-anchor="end">−100</text>
        <line x1="52.0" y1="182.1" x2="560.0" y2="182.1" stroke="#e8e5e0"/>
        <text x="45.0" y="186.1" text-anchor="end">−80</text>
        <line x1="52.0" y1="151.5" x2="560.0" y2="151.5" stroke="#e8e5e0"/>
        <text x="45.0" y="155.5" text-anchor="end">−60</text>
        <line x1="52.0" y1="120.9" x2="560.0" y2="120.9" stroke="#e8e5e0"/>
        <text x="45.0" y="124.9" text-anchor="end">−40</text>
        <line x1="52.0" y1="90.3" x2="560.0" y2="90.3" stroke="#e8e5e0"/>
        <text x="45.0" y="94.3" text-anchor="end">−20</text>
        <line x1="52.0" y1="59.7" x2="560.0" y2="59.7" stroke="#e8e5e0"/>
        <text x="45.0" y="63.7" text-anchor="end">0</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="274.0" stroke="#e8e5e0"/>
        <line x1="110.8" y1="52.0" x2="110.8" y2="274.0" stroke="#e8e5e0"/>
        <line x1="169.5" y1="52.0" x2="169.5" y2="274.0" stroke="#e8e5e0"/>
        <line x1="217.0" y1="52.0" x2="217.0" y2="274.0" stroke="#e8e5e0"/>
        <line x1="275.8" y1="52.0" x2="275.8" y2="274.0" stroke="#e8e5e0"/>
        <line x1="334.5" y1="52.0" x2="334.5" y2="274.0" stroke="#e8e5e0"/>
        <line x1="393.3" y1="52.0" x2="393.3" y2="274.0" stroke="#e8e5e0"/>
        <line x1="442.5" y1="52.0" x2="442.5" y2="274.0" stroke="#e8e5e0"/>
        <line x1="501.2" y1="52.0" x2="501.2" y2="274.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="274.0" stroke="#e8e5e0"/>
        <path d="M52.0 59.8L53.8 59.8L55.6 59.8L57.5 59.8L59.3 59.8L61.1 59.8L62.9 59.8L64.7 59.8L66.6 59.8L68.4 59.8L70.2 59.8L72.0 59.8L73.8 59.8L75.7 59.8L77.5 59.8L79.3 59.8L81.1 59.8L83.0 59.8L84.8 59.8L86.6 59.8L88.4 59.8L90.2 59.8L92.1 59.8L93.9 59.8L95.7 59.8L97.5 59.8L99.3 59.8L101.2 59.8L103.0 59.8L104.8 59.9L106.6 59.9L108.4 59.9L110.3 59.9L112.1 59.9L113.9 59.9L115.7 59.9L117.5 59.9L119.4 59.9L121.2 59.9L123.0 59.9L124.8 59.9L126.7 59.9L128.5 59.9L130.3 59.9L132.1 59.9L133.9 59.9L135.8 59.8L137.6 59.8L139.4 59.8L141.2 59.8L143.0 59.8L144.9 59.8L146.7 59.8L148.5 59.8L150.3 59.8L152.1 59.8L154.0 59.8L155.8 59.8L157.6 59.8L159.4 59.8L161.2 59.8L163.1 59.8L164.9 59.8L166.7 59.8L168.5 59.8L170.4 59.8L172.2 59.8L174.0 59.8L175.8 59.8L177.6 59.8L179.5 59.8L181.3 59.9L183.1 59.9L184.9 59.9L186.7 59.9L188.6 59.9L190.4 59.9L192.2 59.9L194.0 59.9L195.8 60.0L197.7 60.0L199.5 60.0L201.3 60.0L203.1 60.0L204.9 60.0L206.8 60.0L208.6 60.0L210.4 60.0L212.2 60.0L214.1 60.0L215.9 60.0L217.7 60.0L219.5 60.1L221.3 60.1L223.2 60.1L225.0 60.2L226.8 60.2L228.6 60.2L230.4 60.3L232.3 60.2L234.1 60.3L235.9 60.5L237.7 61.0L239.5 62.1L241.4 64.0L243.2 66.7L245.0 69.9L246.8 73.4L248.6 77.0L250.5 80.5L252.3 84.0L254.1 87.4L255.9 90.6L257.7 93.8L259.6 96.9L261.4 99.9L263.2 102.8L265.0 105.7L266.9 108.5L268.7 111.3L270.5 114.0L272.3 116.7L274.1 119.3L276.0 121.9L277.8 124.5L279.6 127.0L281.4 129.5L283.2 132.0L285.1 134.4L286.9 136.9L288.7 139.3L290.5 141.7L292.3 144.0L294.2 146.4L296.0 148.7L297.8 151.1L299.6 153.4L301.4 155.7L303.3 158.0L305.1 160.3L306.9 162.5L308.7 164.8L310.6 167.1L312.4 169.3L314.2 171.5L316.0 173.8L317.8 176.0L319.7 178.2L321.5 180.5L323.3 182.7L325.1 184.9L326.9 187.1L328.8 189.3L330.6 191.5L332.4 193.7L334.2 195.9L336.0 198.1L337.9 200.3L339.7 202.5L341.5 204.7L343.3 206.9L345.1 209.1L347.0 211.4L348.8 213.6L350.6 215.8L352.4 218.0L354.3 220.2L356.1 222.5L357.9 224.7L359.7 226.9L361.5 229.2L363.4 231.4L365.2 233.7L367.0 235.9L368.8 238.2L370.6 240.5L372.5 242.8L374.3 245.1L376.1 247.4L377.9 249.7L379.7 252.0L381.6 254.4L383.4 256.8L385.2 259.1L387.0 261.5L388.8 263.9L390.7 266.4L392.5 268.8L394.3 271.3L396.1 273.8L396.3 274.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <line x1="275.8" y1="121.6" x2="282.7" y2="121.6" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="310.1" y1="166.5" x2="317.1" y2="166.5" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="334.5" y1="196.3" x2="341.5" y2="196.3" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="353.4" y1="219.2" x2="360.4" y2="219.2" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <path d="M52.0 59.7L53.8 59.7L55.6 59.7L57.5 59.7L59.3 59.7L61.1 59.7L62.9 59.7L64.7 59.7L66.6 59.7L68.4 59.7L70.2 59.7L72.0 59.7L73.8 59.7L75.7 59.7L77.5 59.7L79.3 59.7L81.1 59.7L83.0 59.7L84.8 59.7L86.6 59.7L88.4 59.7L90.2 59.7L92.1 59.7L93.9 59.7L95.7 59.7L97.5 59.7L99.3 59.8L101.2 59.8L103.0 59.8L104.8 59.8L106.6 59.8L108.4 59.8L110.3 59.8L112.1 59.8L113.9 59.8L115.7 59.8L117.5 59.8L119.4 59.8L121.2 59.8L123.0 59.8L124.8 59.8L126.7 59.8L128.5 59.8L130.3 59.8L132.1 59.8L133.9 59.8L135.8 59.8L137.6 59.8L139.4 59.8L141.2 59.8L143.0 59.8L144.9 59.8L146.7 59.8L148.5 59.8L150.3 59.8L152.1 59.9L154.0 59.9L155.8 59.9L157.6 59.9L159.4 59.9L161.2 59.9L163.1 59.9L164.9 59.9L166.7 59.9L168.5 59.9L170.4 59.9L172.2 59.9L174.0 59.9L175.8 59.9L177.6 59.9L179.5 59.9L181.3 59.9L183.1 59.8L184.9 59.8L186.7 59.8L188.6 59.8L190.4 59.8L192.2 59.8L194.0 59.8L195.8 59.8L197.7 59.8L199.5 59.8L201.3 59.8L203.1 59.8L204.9 59.8L206.8 59.8L208.6 59.8L210.4 59.8L212.2 59.8L214.1 59.8L215.9 59.8L217.7 59.8L219.5 59.8L221.3 59.8L223.2 59.8L225.0 59.8L226.8 59.8L228.6 59.8L230.4 59.8L232.3 59.9L234.1 59.9L235.9 59.9L237.7 59.9L239.5 59.9L241.4 59.9L243.2 60.0L245.0 60.0L246.8 60.0L248.6 60.0L250.5 60.0L252.3 60.0L254.1 60.0L255.9 60.0L257.7 60.0L259.6 59.9L261.4 59.9L263.2 59.9L265.0 59.9L266.9 59.9L268.7 59.9L270.5 60.0L272.3 60.0L274.1 60.0L276.0 60.1L277.8 60.1L279.6 60.2L281.4 60.2L283.2 60.2L285.1 60.2L286.9 60.2L288.7 60.6L290.5 61.5L292.3 63.2L294.2 65.8L296.0 69.1L297.8 72.7L299.6 76.4L301.4 80.1L303.3 83.7L305.1 87.2L306.9 90.5L308.7 93.8L310.6 97.0L312.4 100.1L314.2 103.1L316.0 106.0L317.8 108.9L319.7 111.7L321.5 114.5L323.3 117.2L325.1 119.9L326.9 122.5L328.8 125.1L330.6 127.7L332.4 130.2L334.2 132.8L336.0 135.3L337.9 137.7L339.7 140.2L341.5 142.6L343.3 145.0L345.1 147.4L347.0 149.8L348.8 152.2L350.6 154.5L352.4 156.9L354.3 159.2L356.1 161.6L357.9 163.9L359.7 166.2L361.5 168.5L363.4 170.8L365.2 173.1L367.0 175.4L368.8 177.7L370.6 180.0L372.5 182.3L374.3 184.6L376.1 186.8L377.9 189.1L379.7 191.4L381.6 193.7L383.4 196.0L385.2 198.3L387.0 200.6L388.8 202.9L390.7 205.2L392.5 207.5L394.3 209.8L396.1 212.1L397.9 214.4L399.8 216.8L401.6 219.1L403.4 221.5L405.2 223.8L407.1 226.2L408.9 228.6L410.7 231.0L412.5 233.4L414.3 235.9L416.2 238.3L418.0 240.8L419.8 243.3L421.6 245.8L423.4 248.3L425.3 250.8L427.1 253.4L428.9 256.0L430.7 258.7L432.5 261.3L434.4 264.0L436.2 266.8L438.0 269.5L439.8 272.3L440.9 274.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="334.5" y1="133.2" x2="337.5" y2="133.2" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="368.9" y1="177.8" x2="371.9" y2="177.8" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="393.3" y1="208.5" x2="396.3" y2="208.5" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="412.2" y1="233.0" x2="415.2" y2="233.0" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <path d="M52.0 59.7L53.8 59.7L55.6 59.7L57.5 59.7L59.3 59.7L61.1 59.7L62.9 59.7L64.7 59.7L66.6 59.7L68.4 59.7L70.2 59.7L72.0 59.7L73.8 59.7L75.7 59.7L77.5 59.7L79.3 59.7L81.1 59.7L83.0 59.7L84.8 59.7L86.6 59.7L88.4 59.7L90.2 59.7L92.1 59.7L93.9 59.7L95.7 59.7L97.5 59.7L99.3 59.7L101.2 59.7L103.0 59.7L104.8 59.7L106.6 59.7L108.4 59.7L110.3 59.7L112.1 59.7L113.9 59.7L115.7 59.7L117.5 59.7L119.4 59.7L121.2 59.7L123.0 59.7L124.8 59.7L126.7 59.7L128.5 59.7L130.3 59.7L132.1 59.7L133.9 59.7L135.8 59.7L137.6 59.7L139.4 59.7L141.2 59.7L143.0 59.7L144.9 59.7L146.7 59.7L148.5 59.7L150.3 59.7L152.1 59.7L154.0 59.7L155.8 59.7L157.6 59.7L159.4 59.7L161.2 59.7L163.1 59.7L164.9 59.7L166.7 59.8L168.5 59.8L170.4 59.8L172.2 59.8L174.0 59.8L175.8 59.8L177.6 59.8L179.5 59.8L181.3 59.8L183.1 59.8L184.9 59.8L186.7 59.8L188.6 59.8L190.4 59.8L192.2 59.8L194.0 59.8L195.8 59.8L197.7 59.8L199.5 59.8L201.3 59.8L203.1 59.8L204.9 59.8L206.8 59.8L208.6 59.8L210.4 59.8L212.2 59.8L214.1 59.8L215.9 59.8L217.7 59.8L219.5 59.8L221.3 59.8L223.2 59.8L225.0 59.8L226.8 59.8L228.6 59.8L230.4 59.8L232.3 59.8L234.1 59.8L235.9 59.8L237.7 59.8L239.5 59.8L241.4 59.8L243.2 59.8L245.0 59.8L246.8 59.8L248.6 59.8L250.5 59.8L252.3 59.8L254.1 59.8L255.9 59.8L257.7 59.8L259.6 59.8L261.4 59.8L263.2 59.8L265.0 59.8L266.9 59.8L268.7 59.8L270.5 59.8L272.3 59.8L274.1 59.8L276.0 59.8L277.8 59.8L279.6 59.8L281.4 59.8L283.2 59.8L285.1 59.8L286.9 59.8L288.7 59.8L290.5 59.8L292.3 59.8L294.2 59.8L296.0 59.8L297.8 59.9L299.6 59.9L301.4 59.9L303.3 59.9L305.1 59.9L306.9 59.9L308.7 59.9L310.6 59.9L312.4 60.0L314.2 60.0L316.0 59.9L317.8 59.9L319.7 59.9L321.5 59.9L323.3 59.9L325.1 59.9L326.9 59.9L328.8 59.9L330.6 59.9L332.4 60.0L334.2 60.0L336.0 60.0L337.9 60.1L339.7 60.1L341.5 60.1L343.3 60.1L345.1 60.1L347.0 60.1L348.8 60.2L350.6 60.6L352.4 61.5L354.3 63.2L356.1 65.8L357.9 69.0L359.7 72.6L361.5 76.3L363.4 79.9L365.2 83.5L367.0 87.0L368.8 90.3L370.6 93.6L372.5 96.8L374.3 99.9L376.1 102.9L377.9 105.9L379.7 108.8L381.6 111.6L383.4 114.4L385.2 117.2L387.0 119.9L388.8 122.6L390.7 125.3L392.5 127.9L394.3 130.5L396.1 133.0L397.9 135.6L399.8 138.1L401.6 140.6L403.4 143.1L405.2 145.6L407.1 148.1L408.9 150.6L410.7 153.0L412.5 155.5L414.3 157.9L416.2 160.3L418.0 162.8L419.8 165.2L421.6 167.6L423.4 170.0L425.3 172.4L427.1 174.9L428.9 177.3L430.7 179.7L432.5 182.2L434.4 184.6L436.2 187.0L438.0 189.5L439.8 192.0L441.6 194.4L443.5 196.9L445.3 199.4L447.1 201.9L448.9 204.4L450.8 207.0L452.6 209.5L454.4 212.1L456.2 214.7L458.0 217.3L459.9 220.0L461.7 222.7L463.5 225.4L465.3 228.1L467.1 230.9L469.0 233.7L470.8 236.5L472.6 239.4L474.4 242.3L476.2 245.3L478.1 248.3L479.9 251.4L481.7 254.6L483.5 257.8L485.3 261.1L487.2 264.5L489.0 267.9L490.8 271.5L492.0 274.0" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="393.3" y1="129.0" x2="396.3" y2="129.0" stroke="#333" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="427.7" y1="175.7" x2="430.7" y2="175.7" stroke="#333" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="452.1" y1="208.8" x2="455.1" y2="208.8" stroke="#333" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="471.0" y1="236.8" x2="474.0" y2="236.8" stroke="#333" stroke-width="4" stroke-opacity="0.6"/>
        <path d="M52.0 59.7L53.8 59.7L55.6 59.7L57.5 59.7L59.3 59.7L61.1 59.7L62.9 59.7L64.7 59.7L66.6 59.7L68.4 59.7L70.2 59.7L72.0 59.7L73.8 59.7L75.7 59.7L77.5 59.7L79.3 59.7L81.1 59.7L83.0 59.7L84.8 59.7L86.6 59.7L88.4 59.7L90.2 59.7L92.1 59.7L93.9 59.7L95.7 59.7L97.5 59.7L99.3 59.7L101.2 59.7L103.0 59.7L104.8 59.7L106.6 59.7L108.4 59.7L110.3 59.7L112.1 59.7L113.9 59.7L115.7 59.7L117.5 59.7L119.4 59.7L121.2 59.7L123.0 59.7L124.8 59.7L126.7 59.7L128.5 59.7L130.3 59.7L132.1 59.7L133.9 59.7L135.8 59.7L137.6 59.7L139.4 59.7L141.2 59.7L143.0 59.7L144.9 59.7L146.7 59.7L148.5 59.7L150.3 59.7L152.1 59.7L154.0 59.7L155.8 59.7L157.6 59.7L159.4 59.7L161.2 59.7L163.1 59.7L164.9 59.7L166.7 59.7L168.5 59.7L170.4 59.7L172.2 59.7L174.0 59.7L175.8 59.7L177.6 59.7L179.5 59.7L181.3 59.7L183.1 59.7L184.9 59.7L186.7 59.7L188.6 59.7L190.4 59.7L192.2 59.7L194.0 59.7L195.8 59.7L197.7 59.7L199.5 59.7L201.3 59.7L203.1 59.7L204.9 59.7L206.8 59.7L208.6 59.7L210.4 59.7L212.2 59.7L214.1 59.7L215.9 59.7L217.7 59.7L219.5 59.7L221.3 59.7L223.2 59.7L225.0 59.7L226.8 59.8L228.6 59.8L230.4 59.8L232.3 59.8L234.1 59.8L235.9 59.8L237.7 59.8L239.5 59.8L241.4 59.8L243.2 59.8L245.0 59.8L246.8 59.8L248.6 59.8L250.5 59.8L252.3 59.8L254.1 59.8L255.9 59.8L257.7 59.8L259.6 59.8L261.4 59.8L263.2 59.8L265.0 59.8L266.9 59.8L268.7 59.8L270.5 59.8L272.3 59.8L274.1 59.8L276.0 59.8L277.8 59.8L279.6 59.8L281.4 59.8L283.2 59.8L285.1 59.8L286.9 59.8L288.7 59.8L290.5 59.8L292.3 59.8L294.2 59.8L296.0 59.8L297.8 59.8L299.6 59.8L301.4 59.8L303.3 59.8L305.1 59.8L306.9 59.8L308.7 59.8L310.6 59.8L312.4 59.8L314.2 59.8L316.0 59.8L317.8 59.8L319.7 59.8L321.5 59.8L323.3 59.8L325.1 59.8L326.9 59.8L328.8 59.8L330.6 59.8L332.4 59.8L334.2 59.8L336.0 59.8L337.9 59.8L339.7 59.8L341.5 59.8L343.3 59.8L345.1 59.8L347.0 59.8L348.8 59.8L350.6 59.8L352.4 59.8L354.3 59.8L356.1 59.8L357.9 59.9L359.7 59.9L361.5 59.9L363.4 59.9L365.2 59.9L367.0 59.9L368.8 59.9L370.6 59.9L372.5 59.9L374.3 59.9L376.1 59.9L377.9 59.9L379.7 59.9L381.6 59.9L383.4 59.9L385.2 59.9L387.0 59.9L388.8 59.9L390.7 60.0L392.5 60.0L394.3 60.0L396.1 60.0L397.9 60.1L399.8 60.1L401.6 60.1L403.4 60.2L405.2 60.4L407.1 61.0L408.9 62.2L410.7 64.1L412.5 66.8L414.3 70.1L416.2 73.6L418.0 77.2L419.8 80.8L421.6 84.3L423.4 87.7L425.3 91.1L427.1 94.3L428.9 97.5L430.7 100.7L432.5 103.7L434.4 106.7L436.2 109.7L438.0 112.5L439.8 115.4L441.6 118.2L443.5 121.0L445.3 123.8L447.1 126.5L448.9 129.2L450.8 131.9L452.6 134.6L454.4 137.2L456.2 139.9L458.0 142.5L459.9 145.1L461.7 147.8L463.5 150.4L465.3 153.0L467.1 155.6L469.0 158.2L470.8 160.8L472.6 163.4L474.4 166.1L476.2 168.7L478.1 171.3L479.9 174.0L481.7 176.6L483.5 179.3L485.3 182.0L487.2 184.7L489.0 187.5L490.8 190.2L492.6 193.0L494.5 195.8L496.3 198.7L498.1 201.6L499.9 204.5L501.7 207.5L503.6 210.5L505.4 213.5L507.2 216.6L509.0 219.8L510.8 223.0L512.7 226.3L514.5 229.7L516.3 233.1L518.1 236.7L519.9 240.3L521.8 244.1L523.6 247.9L525.4 252.0L527.2 256.2L529.0 260.5L530.9 265.1L532.7 269.9L534.2 274.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="452.1" y1="133.8" x2="457.1" y2="133.8" stroke="#b3541e" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="486.4" y1="183.7" x2="491.4" y2="183.7" stroke="#b3541e" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="510.8" y1="223.0" x2="515.8" y2="223.0" stroke="#b3541e" stroke-width="4" stroke-opacity="0.6"/>
        <line x1="529.8" y1="262.3" x2="534.8" y2="262.3" stroke="#b3541e" stroke-width="4" stroke-opacity="0.6"/>
        <text x="60.1" y="255.6" text-anchor="start" font-size="11">Balken: Oberwellen 2f bis 5f jedes Bandes</text>
        <line x1="52.0" y1="274.0" x2="560.0" y2="274.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="274.0" x2="52.0" y2="278.0" stroke="#b8b5ae"/>
        <text x="52.0" y="291.0" text-anchor="middle">0,5</text>
        <line x1="110.8" y1="274.0" x2="110.8" y2="278.0" stroke="#b8b5ae"/>
        <text x="110.8" y="291.0" text-anchor="middle">1</text>
        <line x1="169.5" y1="274.0" x2="169.5" y2="278.0" stroke="#b8b5ae"/>
        <text x="169.5" y="291.0" text-anchor="middle">2</text>
        <line x1="217.0" y1="274.0" x2="217.0" y2="278.0" stroke="#b8b5ae"/>
        <text x="217.0" y="291.0" text-anchor="middle">3,5</text>
        <line x1="275.8" y1="274.0" x2="275.8" y2="278.0" stroke="#b8b5ae"/>
        <text x="275.8" y="291.0" text-anchor="middle">7</text>
        <line x1="334.5" y1="274.0" x2="334.5" y2="278.0" stroke="#b8b5ae"/>
        <text x="334.5" y="291.0" text-anchor="middle">14</text>
        <line x1="393.3" y1="274.0" x2="393.3" y2="278.0" stroke="#b8b5ae"/>
        <text x="393.3" y="291.0" text-anchor="middle">28</text>
        <line x1="442.5" y1="274.0" x2="442.5" y2="278.0" stroke="#b8b5ae"/>
        <text x="442.5" y="291.0" text-anchor="middle">50</text>
        <line x1="501.2" y1="274.0" x2="501.2" y2="278.0" stroke="#b8b5ae"/>
        <text x="501.2" y="291.0" text-anchor="middle">100</text>
        <line x1="560.0" y1="274.0" x2="560.0" y2="278.0" stroke="#b8b5ae"/>
        <text x="560.0" y="291.0" text-anchor="middle">200</text>
        <text x="306.0" y="310.0" text-anchor="middle">Frequenz in MHz, logarithmisch</text>
      </g>
    </svg>
  </div>
  <figcaption>Sende-Tiefpass jedes Bandes, allein an 50 Ω.</figcaption>
</figure>

Im eigenen Band, hinterlegt, kostet er 0,2 bis 0,3 dB. Die zweite Oberwelle
dämpft er je nach Band um mindestens 40 bis 48 dB, die dritte um mindestens 70
bis 81 dB. An der Antenne liegt die zweite Oberwelle damit bei −65 bis
−73 dBc. Das gilt aber nur, wenn nichts am Tiefpass vorbei koppelt, und genau
das tun die Relais: Ihre Kontakte für Eingang und Ausgang liegen dicht
beieinander.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: zweite Oberwelle an der Antenne über der Kapazität, die vom Eingang zum Ausgang des Tiefpasses am Filter vorbei koppelt, von 0 bis 3 Picofarad, für 80, 40, 20 und 10 Meter. Ohne Kopplung liegen alle Bänder zwischen −65,5 und −73,4 dBc. Bis 1 Picofarad bleiben sie innerhalb von etwa 3 dB davon oder werden sogar besser, weil sich die Wege teilweise aufheben. Bei 3 Picofarad erreicht 10 Meter −58,2 dBc und überschreitet damit das Ziel von minus 60 dBc. Die vier Relais zusammen bringen 0,35 Picofarad, markiert als Fläche am linken Rand.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">2. Oberwelle an der Antenne in dBc</text>
        <rect x="52.0" y="52.0" width="61.0" height="210.0" fill="#f6e6da"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="223.8" x2="560.0" y2="223.8" stroke="#e8e5e0"/>
        <text x="45.0" y="227.8" text-anchor="end">−90</text>
        <line x1="52.0" y1="185.6" x2="560.0" y2="185.6" stroke="#e8e5e0"/>
        <text x="45.0" y="189.6" text-anchor="end">−80</text>
        <line x1="52.0" y1="147.5" x2="560.0" y2="147.5" stroke="#e8e5e0"/>
        <text x="45.0" y="151.5" text-anchor="end">−70</text>
        <line x1="52.0" y1="109.3" x2="560.0" y2="109.3" stroke="#e8e5e0"/>
        <text x="45.0" y="113.3" text-anchor="end">−60</text>
        <line x1="52.0" y1="71.1" x2="560.0" y2="71.1" stroke="#e8e5e0"/>
        <text x="45.0" y="75.1" text-anchor="end">−50</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="136.7" y1="52.0" x2="136.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="52.0" x2="221.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="52.0" x2="390.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="475.3" y1="52.0" x2="475.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="118.0" y="246.7" font-size="11">vier Relais</text>
        <line x1="52.0" y1="109.3" x2="560.0" y2="109.3" stroke="#333" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="322.9" y="104.3" text-anchor="end" font-size="11">Ziel des Projekts: −60 dBc</text>
        <line x1="52.0" y1="71.1" x2="560.0" y2="71.1" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="556.0" y="66.1" text-anchor="end" font-size="11">Grenzwert bei 5 W: −50 dBc</text>
        <path d="M52.0 130.2L56.2 130.3L60.5 130.5L64.7 130.6L68.9 130.8L73.2 130.9L77.4 131.1L81.6 131.2L85.9 131.4L90.1 131.5L94.3 131.7L98.6 131.8L102.8 132.0L107.0 132.1L111.3 132.3L115.5 132.4L119.7 132.6L124.0 132.7L128.2 132.9L132.4 133.0L136.7 133.2L140.9 133.3L145.1 133.5L149.4 133.7L153.6 133.8L157.8 134.0L162.1 134.1L166.3 134.3L170.5 134.5L174.8 134.6L179.0 134.8L183.2 135.0L187.5 135.1L191.7 135.3L195.9 135.5L200.2 135.6L204.4 135.8L208.6 136.0L212.9 136.1L217.1 136.3L221.3 136.5L225.6 136.6L229.8 136.8L234.0 137.0L238.3 137.2L242.5 137.3L246.7 137.5L251.0 137.7L255.2 137.9L259.4 138.1L263.7 138.2L267.9 138.4L272.1 138.6L276.4 138.8L280.6 139.0L284.8 139.2L289.1 139.3L293.3 139.5L297.5 139.7L301.8 139.9L306.0 140.1L310.2 140.3L314.5 140.5L318.7 140.7L322.9 140.9L327.2 141.1L331.4 141.3L335.6 141.5L339.9 141.7L344.1 141.9L348.3 142.1L352.6 142.3L356.8 142.5L361.0 142.7L365.3 142.9L369.5 143.1L373.7 143.3L378.0 143.5L382.2 143.7L386.4 144.0L390.7 144.2L394.9 144.4L399.1 144.6L403.4 144.8L407.6 145.0L411.8 145.3L416.1 145.5L420.3 145.7L424.5 145.9L428.8 146.2L433.0 146.4L437.2 146.6L441.5 146.9L445.7 147.1L449.9 147.3L454.2 147.6L458.4 147.8L462.6 148.1L466.9 148.3L471.1 148.5L475.3 148.8L479.6 149.0L483.8 149.3L488.0 149.5L492.3 149.8L496.5 150.1L500.7 150.3L505.0 150.6L509.2 150.8L513.4 151.1L517.7 151.4L521.9 151.6L526.1 151.9L530.4 152.2L534.6 152.5L538.8 152.7L543.1 153.0L547.3 153.3L551.5 153.6L555.8 153.9L560.0 154.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 159.0L56.2 159.5L60.5 160.0L64.7 160.5L68.9 161.0L73.2 161.5L77.4 162.1L81.6 162.6L85.9 163.1L90.1 163.7L94.3 164.3L98.6 164.8L102.8 165.4L107.0 166.0L111.3 166.6L115.5 167.3L119.7 167.9L124.0 168.5L128.2 169.2L132.4 169.8L136.7 170.5L140.9 171.2L145.1 171.9L149.4 172.7L153.6 173.4L157.8 174.2L162.1 174.9L166.3 175.7L170.5 176.5L174.8 177.4L179.0 178.2L183.2 179.1L187.5 180.0L191.7 180.9L195.9 181.9L200.2 182.9L204.4 183.9L208.6 184.9L212.9 186.0L217.1 187.1L221.3 188.3L225.6 189.4L229.8 190.7L234.0 192.0L238.3 193.3L242.5 194.7L246.7 196.1L251.0 197.6L255.2 199.2L259.4 200.9L263.7 202.6L267.9 204.5L272.1 206.4L276.4 208.5L280.6 210.7L284.8 213.1L289.1 215.6L293.3 218.4L297.5 221.4L301.8 224.6L306.0 228.3L310.2 232.3L314.5 236.9L318.7 235.2L322.9 231.0L327.2 227.2L331.4 223.8L335.6 220.7L339.9 217.9L344.1 215.3L348.3 212.9L352.6 210.6L356.8 208.5L361.0 206.6L365.3 204.7L369.5 202.9L373.7 201.2L378.0 199.6L382.2 198.1L386.4 196.6L390.7 195.3L394.9 193.9L399.1 192.6L403.4 191.4L407.6 190.2L411.8 189.0L416.1 187.9L420.3 186.8L424.5 185.8L428.8 184.8L433.0 183.8L437.2 182.8L441.5 181.9L445.7 181.0L449.9 180.1L454.2 179.3L458.4 178.4L462.6 177.6L466.9 176.8L471.1 176.1L475.3 175.3L479.6 174.6L483.8 173.8L488.0 173.1L492.3 172.4L496.5 171.8L500.7 171.1L505.0 170.5L509.2 169.8L513.4 169.2L517.7 168.6L521.9 168.0L526.1 167.4L530.4 166.8L534.6 166.2L538.8 165.7L543.1 165.1L547.3 164.6L551.5 164.0L555.8 163.5L560.0 163.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 148.7L56.2 149.5L60.5 150.3L64.7 151.1L68.9 152.0L73.2 152.8L77.4 153.7L81.6 154.7L85.9 155.6L90.1 156.6L94.3 157.6L98.6 158.6L102.8 159.7L107.0 160.8L111.3 162.0L115.5 163.1L119.7 164.4L124.0 165.7L128.2 167.0L132.4 168.4L136.7 169.8L140.9 171.3L145.1 172.9L149.4 174.5L153.6 176.3L157.8 178.1L162.1 180.1L166.3 182.1L170.5 184.3L174.8 186.7L179.0 189.2L183.2 191.9L187.5 194.9L191.7 198.2L195.9 201.8L200.2 205.8L204.4 210.4L208.6 215.7L212.9 222.0L217.1 229.7L221.3 224.8L225.6 218.2L229.8 212.8L234.0 208.1L238.3 203.9L242.5 200.2L246.7 196.9L251.0 193.9L255.2 191.2L259.4 188.6L263.7 186.3L267.9 184.1L272.1 182.0L276.4 180.0L280.6 178.2L284.8 176.5L289.1 174.8L293.3 173.2L297.5 171.7L301.8 170.3L306.0 168.9L310.2 167.6L314.5 166.3L318.7 165.1L322.9 163.9L327.2 162.8L331.4 161.7L335.6 160.6L339.9 159.6L344.1 158.6L348.3 157.6L352.6 156.7L356.8 155.7L361.0 154.9L365.3 154.0L369.5 153.1L373.7 152.3L378.0 151.5L382.2 150.7L386.4 150.0L390.7 149.2L394.9 148.5L399.1 147.8L403.4 147.1L407.6 146.4L411.8 145.7L416.1 145.1L420.3 144.4L424.5 143.8L428.8 143.2L433.0 142.6L437.2 142.0L441.5 141.4L445.7 140.8L449.9 140.2L454.2 139.7L458.4 139.1L462.6 138.6L466.9 138.1L471.1 137.5L475.3 137.0L479.6 136.5L483.8 136.0L488.0 135.5L492.3 135.1L496.5 134.6L500.7 134.1L505.0 133.7L509.2 133.2L513.4 132.8L517.7 132.3L521.9 131.9L526.1 131.4L530.4 131.0L534.6 130.6L538.8 130.2L543.1 129.8L547.3 129.4L551.5 129.0L555.8 128.6L560.0 128.2" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 160.6L56.2 162.6L60.5 164.8L64.7 167.1L68.9 169.5L73.2 172.2L77.4 175.1L81.6 178.3L85.9 181.7L90.1 185.6L94.3 190.0L98.6 195.1L102.8 201.1L107.0 208.4L111.3 217.7L115.5 214.5L119.7 206.8L124.0 200.6L128.2 195.4L132.4 190.9L136.7 186.9L140.9 183.3L145.1 180.1L149.4 177.2L153.6 174.5L157.8 172.1L162.1 169.8L166.3 167.6L170.5 165.6L174.8 163.7L179.0 161.9L183.2 160.2L187.5 158.6L191.7 157.0L195.9 155.5L200.2 154.1L204.4 152.8L208.6 151.5L212.9 150.2L217.1 149.0L221.3 147.9L225.6 146.8L229.8 145.7L234.0 144.6L238.3 143.6L242.5 142.6L246.7 141.7L251.0 140.8L255.2 139.8L259.4 139.0L263.7 138.1L267.9 137.3L272.1 136.4L276.4 135.6L280.6 134.8L284.8 134.1L289.1 133.3L293.3 132.5L297.5 131.8L301.8 131.1L306.0 130.4L310.2 129.7L314.5 129.0L318.7 128.3L322.9 127.6L327.2 127.0L331.4 126.3L335.6 125.7L339.9 125.1L344.1 124.5L348.3 123.9L352.6 123.3L356.8 122.7L361.0 122.1L365.3 121.5L369.5 121.0L373.7 120.4L378.0 119.9L382.2 119.3L386.4 118.8L390.7 118.3L394.9 117.8L399.1 117.3L403.4 116.8L407.6 116.3L411.8 115.8L416.1 115.3L420.3 114.9L424.5 114.4L428.8 114.0L433.0 113.5L437.2 113.1L441.5 112.6L445.7 112.2L449.9 111.8L454.2 111.4L458.4 111.0L462.6 110.6L466.9 110.2L471.1 109.8L475.3 109.4L479.6 109.0L483.8 108.6L488.0 108.2L492.3 107.9L496.5 107.5L500.7 107.1L505.0 106.8L509.2 106.4L513.4 106.1L517.7 105.7L521.9 105.4L526.1 105.0L530.4 104.7L534.6 104.4L538.8 104.0L543.1 103.7L547.3 103.4L551.5 103.1L555.8 102.8L560.0 102.5" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0</text>
        <line x1="136.7" y1="262.0" x2="136.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="136.7" y="279.0" text-anchor="middle">0,5</text>
        <line x1="221.3" y1="262.0" x2="221.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="221.3" y="279.0" text-anchor="middle">1</text>
        <line x1="306.0" y1="262.0" x2="306.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="306.0" y="279.0" text-anchor="middle">1,5</text>
        <line x1="390.7" y1="262.0" x2="390.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="390.7" y="279.0" text-anchor="middle">2</text>
        <line x1="475.3" y1="262.0" x2="475.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="475.3" y="279.0" text-anchor="middle">2,5</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">3</text>
        <text x="306.0" y="298.0" text-anchor="middle">Kapazität vom Eingang zum Ausgang des Tiefpasses in pF</text>
      </g>
    </svg>
  </div>
  <figcaption>Zweite Oberwelle an der Antenne, ungünstigster Punkt im Band.</figcaption>
</figure>

Bis etwa 1 pF ändert sich wenig, bei 2 pF erreicht 10 m −62 dBc, knapp am Ziel.
Nach der Isolationskurve im Datenblatt koppelt ein Relais mit etwa 0,09 pF von
Kontakt zu Kontakt, alle vier zusammen mit 0,35 pF. Ein Relais je Filter reicht
also, den Rest des Budgets bekommt das Kupfer. Die Täler entstehen, wo sich der
Weg am Filter vorbei und der Weg durchs Filter teilweise aufheben; darauf
verlassen kann man sich nicht.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: zweite Oberwelle an der Antenne über dem Kopplungsfaktor zwischen den beiden äußeren Ringkernen eines Tiefpasses, von minus 0,05 bis plus 0,05, für 80, 40, 20 und 10 Meter. Ohne Kopplung liegen die Bänder bei −73,4 bis −65,5 dBc. Zu negativen Werten steigen alle Kurven an, 80 Meter überschreitet minus 60 dBc bei etwa minus 0,02. Zu positiven Werten fallen sie erst in ein tiefes Tal und steigen dann wieder. Hinterlegt ist die Vorgabe von höchstens 0,015, schmal in der Mitte der Bereich unter 0,001, den die stehenden Ringkerne erreichen.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">2. Oberwelle an der Antenne in dBc</text>
        <rect x="229.8" y="52.0" width="152.4" height="210.0" fill="#f6e6da"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">−100</text>
        <line x1="52.0" y1="223.8" x2="560.0" y2="223.8" stroke="#e8e5e0"/>
        <text x="45.0" y="227.8" text-anchor="end">−90</text>
        <line x1="52.0" y1="185.6" x2="560.0" y2="185.6" stroke="#e8e5e0"/>
        <text x="45.0" y="189.6" text-anchor="end">−80</text>
        <line x1="52.0" y1="147.5" x2="560.0" y2="147.5" stroke="#e8e5e0"/>
        <text x="45.0" y="151.5" text-anchor="end">−70</text>
        <line x1="52.0" y1="109.3" x2="560.0" y2="109.3" stroke="#e8e5e0"/>
        <text x="45.0" y="113.3" text-anchor="end">−60</text>
        <line x1="52.0" y1="71.1" x2="560.0" y2="71.1" stroke="#e8e5e0"/>
        <text x="45.0" y="75.1" text-anchor="end">−50</text>
        <line x1="102.8" y1="52.0" x2="102.8" y2="262.0" stroke="#e8e5e0"/>
        <line x1="204.4" y1="52.0" x2="204.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="407.6" y1="52.0" x2="407.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="509.2" y1="52.0" x2="509.2" y2="262.0" stroke="#e8e5e0"/>
        <rect x="300.9" y="52.0" width="10.2" height="210.0" fill="#b8b5ae"/>
        <text x="232.3" y="62.7" text-anchor="start" font-size="11">Vorgabe: |k| unter 0,015</text>
        <text x="297.9" y="250.5" text-anchor="end" font-size="11">stehend: |k| unter 0,001</text>
        <line x1="52.0" y1="109.3" x2="560.0" y2="109.3" stroke="#333" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="556.0" y="104.3" text-anchor="end" font-size="11">Ziel des Projekts: −60 dBc</text>
        <line x1="52.0" y1="71.1" x2="560.0" y2="71.1" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="556.0" y="66.1" text-anchor="end" font-size="11">Grenzwert bei 5 W: −50 dBc</text>
        <path d="M52.0 89.0L54.5 89.3L57.1 89.5L59.6 89.8L62.2 90.0L64.7 90.3L67.2 90.5L69.8 90.8L72.3 91.0L74.9 91.3L77.4 91.5L79.9 91.8L82.5 92.1L85.0 92.3L87.6 92.6L90.1 92.8L92.6 93.1L95.2 93.4L97.7 93.7L100.3 93.9L102.8 94.2L105.3 94.5L107.9 94.8L110.4 95.0L113.0 95.3L115.5 95.6L118.0 95.9L120.6 96.2L123.1 96.5L125.7 96.8L128.2 97.1L130.7 97.4L133.3 97.7L135.8 98.0L138.4 98.3L140.9 98.6L143.4 99.0L146.0 99.3L148.5 99.6L151.1 99.9L153.6 100.3L156.1 100.6L158.7 100.9L161.2 101.3L163.8 101.6L166.3 102.0L168.8 102.3L171.4 102.7L173.9 103.0L176.5 103.4L179.0 103.7L181.5 104.1L184.1 104.5L186.6 104.9L189.2 105.2L191.7 105.6L194.2 106.0L196.8 106.4L199.3 106.8L201.9 107.2L204.4 107.6L206.9 108.0L209.5 108.5L212.0 108.9L214.6 109.3L217.1 109.7L219.6 110.2L222.2 110.6L224.7 111.1L227.3 111.5L229.8 112.0L232.3 112.5L234.9 113.0L237.4 113.4L240.0 113.9L242.5 114.4L245.0 114.9L247.6 115.5L250.1 116.0L252.7 116.5L255.2 117.0L257.7 117.6L260.3 118.2L262.8 118.7L265.4 119.3L267.9 119.9L270.4 120.5L273.0 121.1L275.5 121.7L278.1 122.3L280.6 123.0L283.1 123.6L285.7 124.3L288.2 125.0L290.8 125.7L293.3 126.4L295.8 127.1L298.4 127.9L300.9 128.6L303.5 129.4L306.0 130.2L308.5 131.0L311.1 131.8L313.6 132.7L316.2 133.6L318.7 134.5L321.2 135.4L323.8 136.4L326.3 137.4L328.9 138.4L331.4 139.4L333.9 140.5L336.5 141.6L339.0 142.8L341.6 144.0L344.1 145.2L346.6 146.5L349.2 147.8L351.7 149.2L354.3 150.7L356.8 152.2L359.3 153.8L361.9 155.5L364.4 157.3L367.0 159.1L369.5 161.1L372.0 163.2L374.6 165.5L377.1 167.9L379.7 170.5L382.2 173.3L384.7 176.4L387.3 179.8L389.8 183.6L392.4 187.9L394.9 192.8L397.4 196.4L400.0 192.4L402.5 188.9L405.1 185.7L407.6 182.8L410.1 180.1L412.7 177.7L415.2 175.4L417.8 173.2L420.3 171.2L422.8 169.3L425.4 167.5L427.9 165.8L430.5 164.1L433.0 162.6L435.5 161.1L438.1 159.7L440.6 158.3L443.2 157.0L445.7 155.8L448.2 154.5L450.8 153.4L453.3 152.2L455.9 151.2L458.4 150.1L460.9 149.1L463.5 148.1L466.0 147.1L468.6 146.1L471.1 145.1L473.6 144.2L476.2 143.2L478.7 142.3L481.3 141.4L483.8 140.5L486.3 139.6L488.9 138.7L491.4 137.8L494.0 137.0L496.5 136.2L499.0 135.3L501.6 134.5L504.1 133.7L506.7 132.9L509.2 132.1L511.7 131.3L514.3 130.5L516.8 129.8L519.4 129.0L521.9 128.2L524.4 127.5L527.0 126.7L529.5 126.0L532.1 125.3L534.6 124.6L537.1 124.0L539.7 123.3L542.2 122.6L544.8 122.0L547.3 121.4L549.8 120.8L552.4 120.2L554.9 119.6L557.5 119.0L560.0 118.4" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 107.1L54.5 107.3L57.1 107.6L59.6 107.9L62.2 108.1L64.7 108.4L67.2 108.7L69.8 109.0L72.3 109.2L74.9 109.5L77.4 109.8L79.9 110.1L82.5 110.4L85.0 110.7L87.6 111.0L90.1 111.3L92.6 111.6L95.2 111.9L97.7 112.2L100.3 112.5L102.8 112.8L105.3 113.1L107.9 113.5L110.4 113.8L113.0 114.1L115.5 114.4L118.0 114.8L120.6 115.1L123.1 115.4L125.7 115.8L128.2 116.1L130.7 116.5L133.3 116.8L135.8 117.2L138.4 117.5L140.9 117.9L143.4 118.3L146.0 118.6L148.5 119.0L151.1 119.4L153.6 119.8L156.1 120.2L158.7 120.6L161.2 121.0L163.8 121.4L166.3 121.8L168.8 122.2L171.4 122.6L173.9 123.0L176.5 123.4L179.0 123.9L181.5 124.3L184.1 124.8L186.6 125.2L189.2 125.7L191.7 126.1L194.2 126.6L196.8 127.1L199.3 127.5L201.9 128.0L204.4 128.5L206.9 129.0L209.5 129.5L212.0 130.1L214.6 130.6L217.1 131.1L219.6 131.7L222.2 132.2L224.7 132.8L227.3 133.4L229.8 133.9L232.3 134.5L234.9 135.1L237.4 135.8L240.0 136.4L242.5 137.0L245.0 137.7L247.6 138.3L250.1 139.0L252.7 139.7L255.2 140.4L257.7 141.1L260.3 141.9L262.8 142.6L265.4 143.4L267.9 144.2L270.4 145.0L273.0 145.8L275.5 146.7L278.1 147.5L280.6 148.4L283.1 149.3L285.7 150.3L288.2 151.3L290.8 152.3L293.3 153.3L295.8 154.4L298.4 155.5L300.9 156.6L303.5 157.8L306.0 159.0L308.5 160.3L311.1 161.6L313.6 163.0L316.2 164.4L318.7 165.9L321.2 167.5L323.8 169.1L326.3 170.8L328.9 172.7L331.4 174.6L333.9 176.7L336.5 178.9L339.0 181.2L341.6 183.7L344.1 186.5L346.6 189.4L349.2 192.7L351.7 196.3L354.3 200.4L356.8 205.1L359.3 210.5L361.9 216.9L364.4 224.9L367.0 235.5L369.5 251.1L372.0 239.4L374.6 228.8L377.1 220.7L379.7 214.3L382.2 208.9L384.7 204.2L387.3 200.1L389.8 196.5L392.4 193.2L394.9 190.2L397.4 187.5L400.0 185.0L402.5 182.6L405.1 180.4L407.6 178.4L410.1 176.5L412.7 174.6L415.2 172.9L417.8 171.2L420.3 169.7L422.8 168.2L425.4 166.7L427.9 165.4L430.5 164.0L433.0 162.8L435.5 161.6L438.1 160.4L440.6 159.2L443.2 158.0L445.7 156.9L448.2 155.8L450.8 154.7L453.3 153.6L455.9 152.5L458.4 151.5L460.9 150.6L463.5 149.6L466.0 148.7L468.6 147.8L471.1 146.9L473.6 146.0L476.2 145.2L478.7 144.4L481.3 143.6L483.8 142.8L486.3 142.1L488.9 141.3L491.4 140.6L494.0 139.9L496.5 139.2L499.0 138.5L501.6 137.9L504.1 137.2L506.7 136.6L509.2 135.9L511.7 135.3L514.3 134.7L516.8 134.1L519.4 133.5L521.9 133.0L524.4 132.4L527.0 131.8L529.5 131.3L532.1 130.7L534.6 130.2L537.1 129.7L539.7 129.2L542.2 128.7L544.8 128.2L547.3 127.7L549.8 127.2L552.4 126.7L554.9 126.3L557.5 125.8L560.0 125.3" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 99.6L54.5 99.9L57.1 100.2L59.6 100.4L62.2 100.7L64.7 101.0L67.2 101.2L69.8 101.5L72.3 101.8L74.9 102.1L77.4 102.3L79.9 102.6L82.5 102.9L85.0 103.2L87.6 103.5L90.1 103.8L92.6 104.1L95.2 104.4L97.7 104.7L100.3 105.0L102.8 105.3L105.3 105.6L107.9 105.9L110.4 106.2L113.0 106.5L115.5 106.8L118.0 107.2L120.6 107.5L123.1 107.8L125.7 108.1L128.2 108.5L130.7 108.8L133.3 109.1L135.8 109.5L138.4 109.8L140.9 110.2L143.4 110.5L146.0 110.9L148.5 111.3L151.1 111.6L153.6 112.0L156.1 112.4L158.7 112.8L161.2 113.1L163.8 113.5L166.3 113.9L168.8 114.3L171.4 114.7L173.9 115.1L176.5 115.5L179.0 115.9L181.5 116.4L184.1 116.8L186.6 117.2L189.2 117.7L191.7 118.1L194.2 118.5L196.8 119.0L199.3 119.5L201.9 119.9L204.4 120.4L206.9 120.9L209.5 121.4L212.0 121.9L214.6 122.4L217.1 122.9L219.6 123.4L222.2 123.9L224.7 124.5L227.3 125.0L229.8 125.5L232.3 126.1L234.9 126.7L237.4 127.3L240.0 127.9L242.5 128.5L245.0 129.1L247.6 129.7L250.1 130.3L252.7 131.0L255.2 131.6L257.7 132.3L260.3 133.0L262.8 133.7L265.4 134.4L267.9 135.1L270.4 135.9L273.0 136.7L275.5 137.4L278.1 138.2L280.6 139.1L283.1 139.9L285.7 140.8L288.2 141.7L290.8 142.6L293.3 143.5L295.8 144.5L298.4 145.5L300.9 146.5L303.5 147.6L306.0 148.7L308.5 149.8L311.1 151.0L313.6 152.2L316.2 153.4L318.7 154.7L321.2 156.1L323.8 157.5L326.3 159.0L328.9 160.6L331.4 162.2L333.9 163.9L336.5 165.7L339.0 167.6L341.6 169.7L344.1 171.8L346.6 174.1L349.2 176.6L351.7 179.3L354.3 182.2L356.8 185.4L359.3 189.0L361.9 192.9L364.4 197.4L367.0 202.7L369.5 208.8L372.0 216.5L374.6 226.3L377.1 240.4L379.7 233.7L382.2 222.8L384.7 214.5L387.3 207.9L389.8 202.4L392.4 197.7L394.9 193.6L397.4 189.9L400.0 186.6L402.5 183.6L405.1 180.9L407.6 178.3L410.1 175.9L412.7 173.7L415.2 171.7L417.8 169.7L420.3 167.9L422.8 166.1L425.4 164.5L427.9 162.9L430.5 161.4L433.0 160.0L435.5 158.6L438.1 157.3L440.6 156.0L443.2 154.8L445.7 153.6L448.2 152.4L450.8 151.3L453.3 150.3L455.9 149.2L458.4 148.2L460.9 147.2L463.5 146.2L466.0 145.2L468.6 144.2L471.1 143.3L473.6 142.3L476.2 141.4L478.7 140.5L481.3 139.7L483.8 138.8L486.3 138.0L488.9 137.2L491.4 136.4L494.0 135.7L496.5 134.9L499.0 134.2L501.6 133.5L504.1 132.8L506.7 132.1L509.2 131.4L511.7 130.8L514.3 130.1L516.8 129.5L519.4 128.9L521.9 128.3L524.4 127.7L527.0 127.1L529.5 126.5L532.1 126.0L534.6 125.4L537.1 124.8L539.7 124.3L542.2 123.8L544.8 123.3L547.3 122.7L549.8 122.2L552.4 121.7L554.9 121.2L557.5 120.8L560.0 120.3" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 103.8L54.5 104.1L57.1 104.4L59.6 104.7L62.2 105.0L64.7 105.2L67.2 105.5L69.8 105.8L72.3 106.1L74.9 106.4L77.4 106.7L79.9 107.0L82.5 107.3L85.0 107.6L87.6 107.9L90.1 108.2L92.6 108.5L95.2 108.9L97.7 109.2L100.3 109.5L102.8 109.8L105.3 110.2L107.9 110.5L110.4 110.8L113.0 111.2L115.5 111.5L118.0 111.9L120.6 112.2L123.1 112.6L125.7 112.9L128.2 113.3L130.7 113.6L133.3 114.0L135.8 114.4L138.4 114.8L140.9 115.1L143.4 115.5L146.0 115.9L148.5 116.3L151.1 116.7L153.6 117.1L156.1 117.5L158.7 117.9L161.2 118.4L163.8 118.8L166.3 119.2L168.8 119.6L171.4 120.1L173.9 120.5L176.5 121.0L179.0 121.4L181.5 121.9L184.1 122.4L186.6 122.9L189.2 123.3L191.7 123.8L194.2 124.3L196.8 124.8L199.3 125.4L201.9 125.9L204.4 126.4L206.9 127.0L209.5 127.5L212.0 128.1L214.6 128.6L217.1 129.2L219.6 129.8L222.2 130.4L224.7 131.0L227.3 131.6L229.8 132.2L232.3 132.9L234.9 133.5L237.4 134.2L240.0 134.9L242.5 135.6L245.0 136.3L247.6 137.0L250.1 137.8L252.7 138.5L255.2 139.3L257.7 140.1L260.3 140.9L262.8 141.8L265.4 142.6L267.9 143.5L270.4 144.4L273.0 145.3L275.5 146.3L278.1 147.3L280.6 148.3L283.1 149.3L285.7 150.4L288.2 151.5L290.8 152.7L293.3 153.9L295.8 155.1L298.4 156.4L300.9 157.8L303.5 159.2L306.0 160.6L308.5 162.2L311.1 163.8L313.6 165.4L316.2 167.2L318.7 169.1L321.2 171.1L323.8 173.2L326.3 175.4L328.9 177.9L331.4 180.5L333.9 183.3L336.5 186.4L339.0 189.8L341.6 193.6L344.1 197.9L346.6 202.9L349.2 208.7L351.7 215.8L354.3 224.7L356.8 228.1L359.3 220.2L361.9 213.7L364.4 208.4L367.0 203.7L369.5 199.7L372.0 196.1L374.6 192.8L377.1 189.8L379.7 187.1L382.2 184.6L384.7 182.3L387.3 180.1L389.8 178.0L392.4 176.1L394.9 174.3L397.4 172.5L400.0 170.9L402.5 169.3L405.1 167.8L407.6 166.3L410.1 164.9L412.7 163.5L415.2 162.1L417.8 160.7L420.3 159.4L422.8 158.1L425.4 156.9L427.9 155.6L430.5 154.4L433.0 153.2L435.5 152.0L438.1 150.9L440.6 149.8L443.2 148.7L445.7 147.7L448.2 146.7L450.8 145.7L453.3 144.8L455.9 143.9L458.4 143.0L460.9 142.1L463.5 141.3L466.0 140.5L468.6 139.6L471.1 138.9L473.6 138.1L476.2 137.3L478.7 136.6L481.3 135.9L483.8 135.2L486.3 134.5L488.9 133.8L491.4 133.2L494.0 132.5L496.5 131.9L499.0 131.3L501.6 130.6L504.1 130.0L506.7 129.5L509.2 128.9L511.7 128.3L514.3 127.7L516.8 127.2L519.4 126.6L521.9 126.1L524.4 125.6L527.0 125.1L529.5 124.6L532.1 124.1L534.6 123.6L537.1 123.1L539.7 122.6L542.2 122.1L544.8 121.7L547.3 121.2L549.8 120.7L552.4 120.3L554.9 119.8L557.5 119.4L560.0 119.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="102.8" y1="262.0" x2="102.8" y2="266.0" stroke="#b8b5ae"/>
        <text x="102.8" y="279.0" text-anchor="middle">−0,04</text>
        <line x1="204.4" y1="262.0" x2="204.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="204.4" y="279.0" text-anchor="middle">−0,02</text>
        <line x1="306.0" y1="262.0" x2="306.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="306.0" y="279.0" text-anchor="middle">0,00</text>
        <line x1="407.6" y1="262.0" x2="407.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="407.6" y="279.0" text-anchor="middle">0,02</text>
        <line x1="509.2" y1="262.0" x2="509.2" y2="266.0" stroke="#b8b5ae"/>
        <text x="509.2" y="279.0" text-anchor="middle">0,04</text>
        <text x="306.0" y="298.0" text-anchor="middle">Kopplungsfaktor k der beiden äußeren Ringkerne (Vorzeichen: Wickelsinn)</text>
      </g>
    </svg>
  </div>
  <figcaption>Kopplung zwischen den äußeren Ringkernen eines Tiefpasses.</figcaption>
</figure>

Auch die Ringkerne eines Filters dürfen sich kaum sehen. Der Kopplungsfaktor k
sagt, welcher Teil des Magnetfelds der einen Spule auch die andere durchsetzt,
sein Vorzeichen hängt vom Wickelsinn ab. Für die beiden äußeren Kerne muss er
unter 0,015 bleiben: In der einen Richtung wird es schnell schlechter, auf 80 m
verfehlt die zweite Oberwelle ab k = −0,019 das Ziel. Stehend, mit dem
mittleren Kern quer dazwischen, kommen sie auf etwa 0,0001.

Beim Sende-Empfangs-Relais liegt der Abgriff für die Selbstkalibrierung 65 dB
unter der Antennenleitung. Das Relais selbst lässt das Sendesignal 1,5 dB
(10 m) bis 20 dB (80 m) unter diesem Abgriff zum Empfänger durch. Das stört
nicht: Diese Kopplung ist linear und bleibt während des Sendens gleich, die
Kalibrierung rechnet sie heraus.

### Filter vor dem Empfänger
{: #empfangsfilter}

Der Tayloe-Detektor schaltet hart um und empfängt deshalb auch auf der
dreifachen und fünffachen Frequenz: Auf 20 m würde man sonst einen Sender bei
42 MHz mithören. Davor sitzen der Tiefpass des Bandes, derselbe wie beim
Senden, und ein Bandpass:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 330" role="img"
         aria-label="Liniendiagramm: Durchlass von Tiefpass und Bandpass im Empfangsweg über der Frequenz von 0,5 bis 200 Megahertz, logarithmisch, für 80, 40, 20 und 10 Meter. Jede Kurve hat ihren Gipfel im eigenen Band mit etwa 1 dB Verlust und fällt zu beiden Seiten ab, nach oben steil. Auf der dreifachen Frequenz, als Balken markiert, liegt sie 105,3 bis 119,6 dB tiefer. Das 11-Meter-Band liegt im Durchlass des 10-Meter-Filters, der UKW-Rundfunk mindestens 124,1 dB darunter.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Durchlass in dB</text>
        <rect x="217.0" y="52.0" width="7.0" height="222.0" fill="#f6e6da"/>
        <rect x="275.8" y="52.0" width="2.4" height="222.0" fill="#f6e6da"/>
        <rect x="334.5" y="52.0" width="2.1" height="222.0" fill="#f6e6da"/>
        <rect x="393.3" y="52.0" width="5.0" height="222.0" fill="#f6e6da"/>
        <rect x="390.1" y="52.0" width="1.4" height="222.0" fill="#e8e5e0"/>
        <rect x="489.9" y="52.0" width="17.8" height="222.0" fill="#e8e5e0"/>
        <line x1="52.0" y1="274.0" x2="560.0" y2="274.0" stroke="#e8e5e0"/>
        <text x="45.0" y="278.0" text-anchor="end">−140</text>
        <line x1="52.0" y1="243.4" x2="560.0" y2="243.4" stroke="#e8e5e0"/>
        <text x="45.0" y="247.4" text-anchor="end">−120</text>
        <line x1="52.0" y1="212.8" x2="560.0" y2="212.8" stroke="#e8e5e0"/>
        <text x="45.0" y="216.8" text-anchor="end">−100</text>
        <line x1="52.0" y1="182.1" x2="560.0" y2="182.1" stroke="#e8e5e0"/>
        <text x="45.0" y="186.1" text-anchor="end">−80</text>
        <line x1="52.0" y1="151.5" x2="560.0" y2="151.5" stroke="#e8e5e0"/>
        <text x="45.0" y="155.5" text-anchor="end">−60</text>
        <line x1="52.0" y1="120.9" x2="560.0" y2="120.9" stroke="#e8e5e0"/>
        <text x="45.0" y="124.9" text-anchor="end">−40</text>
        <line x1="52.0" y1="90.3" x2="560.0" y2="90.3" stroke="#e8e5e0"/>
        <text x="45.0" y="94.3" text-anchor="end">−20</text>
        <line x1="52.0" y1="59.7" x2="560.0" y2="59.7" stroke="#e8e5e0"/>
        <text x="45.0" y="63.7" text-anchor="end">0</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="274.0" stroke="#e8e5e0"/>
        <line x1="110.8" y1="52.0" x2="110.8" y2="274.0" stroke="#e8e5e0"/>
        <line x1="169.5" y1="52.0" x2="169.5" y2="274.0" stroke="#e8e5e0"/>
        <line x1="217.0" y1="52.0" x2="217.0" y2="274.0" stroke="#e8e5e0"/>
        <line x1="275.8" y1="52.0" x2="275.8" y2="274.0" stroke="#e8e5e0"/>
        <line x1="334.5" y1="52.0" x2="334.5" y2="274.0" stroke="#e8e5e0"/>
        <line x1="393.3" y1="52.0" x2="393.3" y2="274.0" stroke="#e8e5e0"/>
        <line x1="442.5" y1="52.0" x2="442.5" y2="274.0" stroke="#e8e5e0"/>
        <line x1="501.2" y1="52.0" x2="501.2" y2="274.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="274.0" stroke="#e8e5e0"/>
        <text x="390.8" y="47.0" text-anchor="middle" font-size="11">11 m</text>
        <text x="498.6" y="47.0" text-anchor="middle" font-size="11">UKW</text>
        <path d="M52.0 135.1L53.8 134.5L55.6 134.0L57.5 133.4L59.3 132.9L61.1 132.3L62.9 131.7L64.7 131.2L66.6 130.6L68.4 130.0L70.2 129.5L72.0 128.9L73.8 128.3L75.7 127.8L77.5 127.2L79.3 126.6L81.1 126.0L83.0 125.5L84.8 124.9L86.6 124.3L88.4 123.7L90.2 123.1L92.1 122.5L93.9 121.9L95.7 121.3L97.5 120.7L99.3 120.1L101.2 119.5L103.0 118.9L104.8 118.3L106.6 117.7L108.4 117.0L110.3 116.4L112.1 115.7L113.9 115.1L115.7 114.4L117.5 113.7L119.4 113.1L121.2 112.4L123.0 111.7L124.8 111.0L126.7 110.2L128.5 109.5L130.3 108.8L132.1 108.0L133.9 107.2L135.8 106.5L137.6 105.7L139.4 104.8L141.2 104.0L143.0 103.2L144.9 102.3L146.7 101.4L148.5 100.5L150.3 99.6L152.1 98.7L154.0 97.8L155.8 96.8L157.6 95.9L159.4 94.9L161.2 93.9L163.1 92.9L164.9 91.9L166.7 90.9L168.5 89.9L170.4 88.9L172.2 87.8L174.0 86.8L175.8 85.8L177.6 84.8L179.5 83.7L181.3 82.7L183.1 81.6L184.9 80.5L186.7 79.4L188.6 78.3L190.4 77.1L192.2 75.8L194.0 74.5L195.8 73.2L197.7 71.8L199.5 70.3L201.3 68.9L203.1 67.4L204.9 66.1L206.8 64.8L208.6 63.8L210.4 63.0L212.2 62.4L214.1 62.1L215.9 61.8L217.7 61.7L219.5 61.7L221.3 61.7L223.2 61.7L225.0 61.7L226.8 61.8L228.6 62.0L230.4 62.2L232.3 62.6L234.1 63.3L235.9 64.7L237.7 66.6L239.5 68.8L241.4 71.0L243.2 72.9L245.0 74.0L246.8 74.0L248.6 72.6L250.5 72.3L252.3 80.5L254.1 90.4L255.9 98.8L257.7 106.1L259.6 112.6L261.4 118.5L263.2 124.0L265.0 129.2L266.9 134.1L268.7 138.8L270.5 143.3L272.3 147.6L274.1 151.8L276.0 155.9L277.8 159.9L279.6 163.8L281.4 167.6L283.2 171.3L285.1 175.0L286.9 178.6L288.7 182.1L290.5 185.6L292.3 189.1L294.2 192.5L296.0 195.8L297.8 199.2L299.6 202.5L301.4 205.7L303.3 209.0L305.1 212.2L306.9 215.3L308.7 218.5L310.6 221.7L312.4 224.8L314.2 227.9L316.0 231.0L317.8 234.1L319.7 237.1L321.5 240.2L323.3 243.2L325.1 246.3L326.9 249.3L328.8 252.3L330.6 255.3L332.4 258.4L334.2 261.4L336.0 264.4L337.9 267.4L339.7 270.4L341.5 273.4L341.8 274.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <line x1="310.1" y1="220.9" x2="317.1" y2="220.9" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <path d="M52.0 152.8L53.8 152.2L55.6 151.6L57.5 151.1L59.3 150.5L61.1 149.9L62.9 149.4L64.7 148.8L66.6 148.3L68.4 147.7L70.2 147.1L72.0 146.6L73.8 146.0L75.7 145.5L77.5 144.9L79.3 144.4L81.1 143.8L83.0 143.2L84.8 142.7L86.6 142.1L88.4 141.6L90.2 141.0L92.1 140.5L93.9 139.9L95.7 139.3L97.5 138.8L99.3 138.2L101.2 137.7L103.0 137.1L104.8 136.6L106.6 136.0L108.4 135.5L110.3 134.9L112.1 134.3L113.9 133.8L115.7 133.2L117.5 132.7L119.4 132.1L121.2 131.5L123.0 131.0L124.8 130.4L126.7 129.9L128.5 129.3L130.3 128.7L132.1 128.2L133.9 127.6L135.8 127.0L137.6 126.4L139.4 125.9L141.2 125.3L143.0 124.7L144.9 124.1L146.7 123.5L148.5 122.9L150.3 122.3L152.1 121.7L154.0 121.1L155.8 120.5L157.6 119.9L159.4 119.3L161.2 118.6L163.1 118.0L164.9 117.4L166.7 116.7L168.5 116.1L170.4 115.4L172.2 114.7L174.0 114.0L175.8 113.3L177.6 112.6L179.5 111.9L181.3 111.2L183.1 110.4L184.9 109.7L186.7 108.9L188.6 108.2L190.4 107.4L192.2 106.6L194.0 105.7L195.8 104.9L197.7 104.0L199.5 103.2L201.3 102.3L203.1 101.4L204.9 100.5L206.8 99.6L208.6 98.7L210.4 97.7L212.2 96.8L214.1 95.8L215.9 94.9L217.7 93.9L219.5 93.0L221.3 92.0L223.2 91.1L225.0 90.2L226.8 89.2L228.6 88.3L230.4 87.4L232.3 86.5L234.1 85.6L235.9 84.6L237.7 83.7L239.5 82.7L241.4 81.7L243.2 80.6L245.0 79.5L246.8 78.3L248.6 77.0L250.5 75.7L252.3 74.3L254.1 72.8L255.9 71.2L257.7 69.6L259.6 68.1L261.4 66.6L263.2 65.2L265.0 64.1L266.9 63.3L268.7 62.7L270.5 62.3L272.3 62.1L274.1 61.9L276.0 61.8L277.8 61.8L279.6 61.8L281.4 61.9L283.2 62.0L285.1 62.3L286.9 62.9L288.7 64.0L290.5 65.6L292.3 67.5L294.2 69.3L296.0 70.6L297.8 71.2L299.6 71.0L301.4 72.4L303.3 79.3L305.1 88.3L306.9 96.4L308.7 103.7L310.6 110.3L312.4 116.3L314.2 122.0L316.0 127.3L317.8 132.3L319.7 137.1L321.5 141.8L323.3 146.2L325.1 150.6L326.9 154.8L328.8 158.9L330.6 162.9L332.4 166.8L334.2 170.6L336.0 174.4L337.9 178.1L339.7 181.8L341.5 185.4L343.3 188.9L345.1 192.5L347.0 195.9L348.8 199.4L350.6 202.8L352.4 206.2L354.3 209.5L356.1 212.9L357.9 216.2L359.7 219.5L361.5 222.8L363.4 226.0L365.2 229.3L367.0 232.6L368.8 235.8L370.6 239.0L372.5 242.3L374.3 245.5L376.1 248.8L377.9 252.0L379.7 255.3L381.6 258.5L383.4 261.8L385.2 265.0L387.0 268.3L388.8 271.6L390.1 274.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="368.9" y1="236.0" x2="371.9" y2="236.0" stroke="#8a8a85" stroke-width="4" stroke-opacity="0.6"/>
        <path d="M52.0 170.4L53.8 169.8L55.6 169.2L57.5 168.7L59.3 168.1L61.1 167.5L62.9 167.0L64.7 166.4L66.6 165.8L68.4 165.3L70.2 164.7L72.0 164.1L73.8 163.5L75.7 163.0L77.5 162.4L79.3 161.8L81.1 161.3L83.0 160.7L84.8 160.1L86.6 159.6L88.4 159.0L90.2 158.4L92.1 157.9L93.9 157.3L95.7 156.7L97.5 156.2L99.3 155.6L101.2 155.1L103.0 154.5L104.8 153.9L106.6 153.4L108.4 152.8L110.3 152.2L112.1 151.7L113.9 151.1L115.7 150.5L117.5 150.0L119.4 149.4L121.2 148.8L123.0 148.3L124.8 147.7L126.7 147.2L128.5 146.6L130.3 146.0L132.1 145.5L133.9 144.9L135.8 144.4L137.6 143.8L139.4 143.2L141.2 142.7L143.0 142.1L144.9 141.5L146.7 141.0L148.5 140.4L150.3 139.9L152.1 139.3L154.0 138.7L155.8 138.2L157.6 137.6L159.4 137.1L161.2 136.5L163.1 135.9L164.9 135.4L166.7 134.8L168.5 134.3L170.4 133.7L172.2 133.1L174.0 132.6L175.8 132.0L177.6 131.5L179.5 130.9L181.3 130.3L183.1 129.8L184.9 129.2L186.7 128.6L188.6 128.1L190.4 127.5L192.2 126.9L194.0 126.3L195.8 125.8L197.7 125.2L199.5 124.6L201.3 124.0L203.1 123.4L204.9 122.8L206.8 122.2L208.6 121.6L210.4 121.0L212.2 120.4L214.1 119.8L215.9 119.2L217.7 118.6L219.5 118.0L221.3 117.3L223.2 116.7L225.0 116.1L226.8 115.4L228.6 114.7L230.4 114.1L232.3 113.4L234.1 112.7L235.9 112.0L237.7 111.3L239.5 110.6L241.4 109.8L243.2 109.1L245.0 108.4L246.8 107.6L248.6 106.8L250.5 106.0L252.3 105.2L254.1 104.4L255.9 103.5L257.7 102.7L259.6 101.8L261.4 100.9L263.2 100.0L265.0 99.1L266.9 98.2L268.7 97.2L270.5 96.2L272.3 95.3L274.1 94.3L276.0 93.3L277.8 92.3L279.6 91.3L281.4 90.3L283.2 89.3L285.1 88.3L286.9 87.3L288.7 86.3L290.5 85.2L292.3 84.2L294.2 83.2L296.0 82.2L297.8 81.1L299.6 80.1L301.4 78.9L303.3 77.8L305.1 76.6L306.9 75.3L308.7 74.0L310.6 72.6L312.4 71.2L314.2 69.8L316.0 68.3L317.8 66.8L319.7 65.5L321.5 64.3L323.3 63.4L325.1 62.7L326.9 62.2L328.8 61.9L330.6 61.7L332.4 61.6L334.2 61.6L336.0 61.6L337.9 61.6L339.7 61.7L341.5 61.8L343.3 62.0L345.1 62.3L347.0 62.9L348.8 64.1L350.6 65.8L352.4 67.8L354.3 70.0L356.1 71.8L357.9 72.8L359.7 72.8L361.5 71.2L363.4 71.8L365.2 80.8L367.0 90.7L368.8 99.1L370.6 106.3L372.5 112.8L374.3 118.8L376.1 124.4L377.9 129.6L379.7 134.5L381.6 139.3L383.4 143.9L385.2 148.3L387.0 152.6L388.8 156.7L390.7 160.8L392.5 164.8L394.3 168.7L396.1 172.5L397.9 176.2L399.8 179.9L401.6 183.6L403.4 187.2L405.2 190.7L407.1 194.2L408.9 197.7L410.7 201.2L412.5 204.6L414.3 208.0L416.2 211.4L418.0 214.7L419.8 218.0L421.6 221.4L423.4 224.7L425.3 228.0L427.1 231.3L428.9 234.5L430.7 237.8L432.5 241.1L434.4 244.4L436.2 247.6L438.0 250.9L439.8 254.2L441.6 257.5L443.5 260.8L445.3 264.1L447.1 267.4L448.9 270.7L450.7 274.0" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="427.7" y1="232.3" x2="430.7" y2="232.3" stroke="#333" stroke-width="4" stroke-opacity="0.6"/>
        <path d="M52.0 187.9L53.8 187.3L55.6 186.7L57.5 186.1L59.3 185.6L61.1 185.0L62.9 184.4L64.7 183.9L66.6 183.3L68.4 182.7L70.2 182.1L72.0 181.6L73.8 181.0L75.7 180.4L77.5 179.9L79.3 179.3L81.1 178.7L83.0 178.2L84.8 177.6L86.6 177.0L88.4 176.4L90.2 175.9L92.1 175.3L93.9 174.7L95.7 174.2L97.5 173.6L99.3 173.0L101.2 172.5L103.0 171.9L104.8 171.3L106.6 170.7L108.4 170.2L110.3 169.6L112.1 169.0L113.9 168.5L115.7 167.9L117.5 167.3L119.4 166.8L121.2 166.2L123.0 165.6L124.8 165.1L126.7 164.5L128.5 163.9L130.3 163.4L132.1 162.8L133.9 162.2L135.8 161.7L137.6 161.1L139.4 160.5L141.2 159.9L143.0 159.4L144.9 158.8L146.7 158.2L148.5 157.7L150.3 157.1L152.1 156.5L154.0 156.0L155.8 155.4L157.6 154.9L159.4 154.3L161.2 153.7L163.1 153.2L164.9 152.6L166.7 152.0L168.5 151.5L170.4 150.9L172.2 150.3L174.0 149.8L175.8 149.2L177.6 148.6L179.5 148.1L181.3 147.5L183.1 146.9L184.9 146.4L186.7 145.8L188.6 145.3L190.4 144.7L192.2 144.1L194.0 143.6L195.8 143.0L197.7 142.5L199.5 141.9L201.3 141.3L203.1 140.8L204.9 140.2L206.8 139.6L208.6 139.1L210.4 138.5L212.2 138.0L214.1 137.4L215.9 136.8L217.7 136.3L219.5 135.7L221.3 135.2L223.2 134.6L225.0 134.0L226.8 133.5L228.6 132.9L230.4 132.3L232.3 131.8L234.1 131.2L235.9 130.7L237.7 130.1L239.5 129.5L241.4 129.0L243.2 128.4L245.0 127.8L246.8 127.2L248.6 126.7L250.5 126.1L252.3 125.5L254.1 124.9L255.9 124.3L257.7 123.8L259.6 123.2L261.4 122.6L263.2 122.0L265.0 121.4L266.9 120.8L268.7 120.2L270.5 119.6L272.3 119.0L274.1 118.3L276.0 117.7L277.8 117.1L279.6 116.4L281.4 115.8L283.2 115.1L285.1 114.5L286.9 113.8L288.7 113.1L290.5 112.4L292.3 111.7L294.2 111.0L296.0 110.3L297.8 109.6L299.6 108.8L301.4 108.1L303.3 107.3L305.1 106.5L306.9 105.7L308.7 104.9L310.6 104.1L312.4 103.2L314.2 102.4L316.0 101.5L317.8 100.6L319.7 99.7L321.5 98.8L323.3 97.8L325.1 96.9L326.9 95.9L328.8 94.9L330.6 93.9L332.4 92.9L334.2 91.9L336.0 90.9L337.9 89.8L339.7 88.8L341.5 87.8L343.3 86.7L345.1 85.7L347.0 84.6L348.8 83.5L350.6 82.5L352.4 81.4L354.3 80.3L356.1 79.1L357.9 78.0L359.7 76.7L361.5 75.5L363.4 74.1L365.2 72.7L367.0 71.3L368.8 69.8L370.6 68.3L372.5 66.7L374.3 65.3L376.1 64.0L377.9 62.9L379.7 62.1L381.6 61.5L383.4 61.2L385.2 61.0L387.0 61.0L388.8 60.9L390.7 60.9L392.5 61.0L394.3 61.0L396.1 61.1L397.9 61.2L399.8 61.4L401.6 61.9L403.4 62.8L405.2 64.3L407.1 66.5L408.9 69.0L410.7 71.5L412.5 73.6L414.3 75.0L416.2 75.2L418.0 73.3L419.8 69.9L421.6 77.7L423.4 89.4L425.3 98.8L427.1 106.5L428.9 113.4L430.7 119.6L432.5 125.3L434.4 130.7L436.2 135.8L438.0 140.7L439.8 145.4L441.6 149.9L443.5 154.3L445.3 158.6L447.1 162.8L448.9 166.9L450.8 170.9L452.6 174.9L454.4 178.8L456.2 182.6L458.0 186.4L459.9 190.2L461.7 193.9L463.5 197.6L465.3 201.2L467.1 204.8L469.0 208.5L470.8 212.1L472.6 215.6L474.4 219.2L476.2 222.8L478.1 226.4L479.9 229.9L481.7 233.5L483.5 237.1L485.3 240.7L487.2 244.3L489.0 247.9L490.8 251.5L492.6 255.2L494.5 258.8L496.3 262.6L498.1 266.3L499.9 270.1L501.7 273.9L501.8 274.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <line x1="486.4" y1="242.8" x2="491.4" y2="242.8" stroke="#b3541e" stroke-width="4" stroke-opacity="0.6"/>
        <text x="60.1" y="255.6" text-anchor="start" font-size="11">Balken: Empfang auf der dreifachen Frequenz</text>
        <line x1="52.0" y1="274.0" x2="560.0" y2="274.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="274.0" x2="52.0" y2="278.0" stroke="#b8b5ae"/>
        <text x="52.0" y="291.0" text-anchor="middle">0,5</text>
        <line x1="110.8" y1="274.0" x2="110.8" y2="278.0" stroke="#b8b5ae"/>
        <text x="110.8" y="291.0" text-anchor="middle">1</text>
        <line x1="169.5" y1="274.0" x2="169.5" y2="278.0" stroke="#b8b5ae"/>
        <text x="169.5" y="291.0" text-anchor="middle">2</text>
        <line x1="217.0" y1="274.0" x2="217.0" y2="278.0" stroke="#b8b5ae"/>
        <text x="217.0" y="291.0" text-anchor="middle">3,5</text>
        <line x1="275.8" y1="274.0" x2="275.8" y2="278.0" stroke="#b8b5ae"/>
        <text x="275.8" y="291.0" text-anchor="middle">7</text>
        <line x1="334.5" y1="274.0" x2="334.5" y2="278.0" stroke="#b8b5ae"/>
        <text x="334.5" y="291.0" text-anchor="middle">14</text>
        <line x1="393.3" y1="274.0" x2="393.3" y2="278.0" stroke="#b8b5ae"/>
        <text x="393.3" y="291.0" text-anchor="middle">28</text>
        <line x1="442.5" y1="274.0" x2="442.5" y2="278.0" stroke="#b8b5ae"/>
        <text x="442.5" y="291.0" text-anchor="middle">50</text>
        <line x1="501.2" y1="274.0" x2="501.2" y2="278.0" stroke="#b8b5ae"/>
        <text x="501.2" y="291.0" text-anchor="middle">100</text>
        <line x1="560.0" y1="274.0" x2="560.0" y2="278.0" stroke="#b8b5ae"/>
        <text x="560.0" y="291.0" text-anchor="middle">200</text>
        <text x="306.0" y="310.0" text-anchor="middle">Frequenz in MHz, logarithmisch</text>
      </g>
    </svg>
  </div>
  <figcaption>Empfangsweg: Tiefpass und Bandpass jedes Bandes.</figcaption>
</figure>

Im eigenen Band verliert das Signal 0,9 bis 1,4 dB. Auf der dreifachen
Frequenz, den Balken, dämpfen die Filter um mindestens 105 dB, auf der
fünffachen um mehr als 150 dB, das liegt unter dem Bildrand. UKW-Rundfunk
kommt beim 10-m-Filter mit mindestens 124 dB Dämpfung an. 11 m liegt im
Durchlass des 10-m-Filters, dort kann das Gerät also empfangen.

### Kühlkörper? Nein
{: #kuehlkoerper}

Die drei BS170 sitzen ohne Kühlkörper auf der Platine. Ob das reicht, habe ich
für jedes Band durchgerechnet, an 50 Ω und an Fehlanpassung bis SWR 3, mit
Dauerträger und heißem Transistor. Fehlanpassung heißt: Ein Teil der Leistung
läuft von der Antenne zurück, bei SWR 2 sind es 11 %. Was dann passiert, hängt
von der Phase der Reflexion ab, also auch von der Länge des Kabels:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Spitze der Drainspannung bei 11 Volt und SWR 2 über der Phase der Reflexion von 0 bis 360 Grad, in der Mitte jedes Bandes. Alle Kurven bilden einen Bogen mit dem Maximum zwischen 120 und 210 Grad: 80 Meter 28,9 bis 53,4 Volt, 40 Meter 36,4 bis 58,9, 20 Meter 31,6 bis 55, 10 Meter 30,9 bis 59,2 Volt. Markiert sind die 60 Volt, die der BS170 verträgt, und die Grenze der Firmware bei 54 Volt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Drainspitze in V, bei 11 V und SWR 2</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">25</text>
        <line x1="52.0" y1="209.5" x2="560.0" y2="209.5" stroke="#e8e5e0"/>
        <text x="45.0" y="213.5" text-anchor="end">35</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <text x="45.0" y="161.0" text-anchor="end">45</text>
        <line x1="52.0" y1="104.5" x2="560.0" y2="104.5" stroke="#e8e5e0"/>
        <text x="45.0" y="108.5" text-anchor="end">55</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">65</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="136.7" y1="52.0" x2="136.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="52.0" x2="221.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="52.0" x2="390.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="475.3" y1="52.0" x2="475.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="78.2" x2="560.0" y2="78.2" stroke="#333" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="556.0" y="73.2" text-anchor="end" font-size="11">Grenze des BS170: 60 V</text>
        <line x1="52.0" y1="109.8" x2="560.0" y2="109.8" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="210.0" y="104.8" text-anchor="end" font-size="11">Grenze der Firmware: 54 V</text>
        <path d="M52.0 190.6L94.3 156.7L136.7 135.6L179.0 120.5L221.3 112.7L263.7 119.3L306.0 146.8L348.3 189.5L390.7 197.8L433.0 216.4L475.3 241.7L517.7 221.8L560.0 190.6" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="52.0" cy="190.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="94.3" cy="156.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="135.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="120.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="112.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="263.7" cy="119.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="146.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="348.3" cy="189.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="197.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="433.0" cy="216.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="241.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="517.7" cy="221.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="190.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 202.1L94.3 181.7L136.7 149.8L179.0 128.9L221.3 112.9L263.7 100.0L306.0 90.0L348.3 84.2L390.7 89.6L433.0 117.9L475.3 161.2L517.7 196.0L560.0 202.1" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="202.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="94.3" cy="181.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="149.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="128.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="112.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="263.7" cy="100.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="90.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="348.3" cy="84.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="89.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="433.0" cy="117.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="161.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="517.7" cy="196.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="202.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 199.2L94.3 170.3L136.7 146.2L179.0 128.4L221.3 114.6L263.7 105.3L306.0 104.6L348.3 124.7L390.7 170.5L433.0 210.1L475.3 227.1L517.7 220.6L560.0 199.2" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="199.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="94.3" cy="170.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="146.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="128.4" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="114.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="263.7" cy="105.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="104.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="348.3" cy="124.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="170.5" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="433.0" cy="210.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="227.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="517.7" cy="220.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="199.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 212.0L94.3 183.8L136.7 150.5L179.0 121.0L221.3 100.3L263.7 86.4L306.0 82.4L348.3 99.9L390.7 151.3L433.0 202.0L475.3 215.3L517.7 231.2L560.0 212.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="212.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="94.3" cy="183.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="136.7" cy="150.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="121.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="221.3" cy="100.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="263.7" cy="86.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="82.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="348.3" cy="99.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="390.7" cy="151.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="433.0" cy="202.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="475.3" cy="215.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="517.7" cy="231.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="212.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0</text>
        <line x1="136.7" y1="262.0" x2="136.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="136.7" y="279.0" text-anchor="middle">60</text>
        <line x1="221.3" y1="262.0" x2="221.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="221.3" y="279.0" text-anchor="middle">120</text>
        <line x1="306.0" y1="262.0" x2="306.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="306.0" y="279.0" text-anchor="middle">180</text>
        <line x1="390.7" y1="262.0" x2="390.7" y2="266.0" stroke="#b8b5ae"/>
        <text x="390.7" y="279.0" text-anchor="middle">240</text>
        <line x1="475.3" y1="262.0" x2="475.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="475.3" y="279.0" text-anchor="middle">300</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">360</text>
        <text x="306.0" y="298.0" text-anchor="middle">Phase der Reflexion in Grad</text>
      </g>
    </svg>
  </div>
  <figcaption>Drainspitze bei 11 V und SWR 2, je nach Phase der Reflexion.</figcaption>
</figure>

Je nach Phase liegt die Spitze zwischen 29 und 59 V. Für die Firmware zählt
der ungünstigste Fall über alle Phasen und das ganze Band:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: höchste Spitze der Drainspannung bei 11 Volt über dem SWR von 1 bis 3, über alle Phasen und Frequenzen des Bandes. An 50 Ohm liegen 80 Meter bei 45,6, 20 Meter bei 46,4, 10 Meter bei 48,3 und 40 Meter bei 51,3 Volt. Mit dem SWR steigen alle an, bei SWR 3 auf 57,7 bis 64,5 Volt. Die Grenze der Firmware von 54 Volt kreuzen sie bei SWR 1,3 (40 Meter), 1,4 (10 Meter), 1,8 (20 Meter) und 2,0 (80 Meter).">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Drainspitze in V, ungünstigste Phase, bei 11 V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">40</text>
        <line x1="52.0" y1="221.6" x2="560.0" y2="221.6" stroke="#e8e5e0"/>
        <text x="45.0" y="225.6" text-anchor="end">45</text>
        <line x1="52.0" y1="181.2" x2="560.0" y2="181.2" stroke="#e8e5e0"/>
        <text x="45.0" y="185.2" text-anchor="end">50</text>
        <line x1="52.0" y1="140.8" x2="560.0" y2="140.8" stroke="#e8e5e0"/>
        <text x="45.0" y="144.8" text-anchor="end">55</text>
        <line x1="52.0" y1="100.5" x2="560.0" y2="100.5" stroke="#e8e5e0"/>
        <text x="45.0" y="104.5" text-anchor="end">60</text>
        <line x1="52.0" y1="60.1" x2="560.0" y2="60.1" stroke="#e8e5e0"/>
        <text x="45.0" y="64.1" text-anchor="end">65</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="115.5" y1="52.0" x2="115.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="179.0" y1="52.0" x2="179.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="433.0" y1="52.0" x2="433.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="100.5" x2="560.0" y2="100.5" stroke="#333" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="209.5" y="95.5" text-anchor="end" font-size="11">Grenze des BS170: 60 V</text>
        <line x1="52.0" y1="148.9" x2="560.0" y2="148.9" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="556.0" y="162.9" text-anchor="end" font-size="11">Grenze der Firmware: 54 V</text>
        <path d="M52.0 216.8L115.5 190.9L179.0 173.2L306.0 148.9L560.0 119.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="52.0" cy="216.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="190.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="173.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="148.9" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="119.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 170.7L115.5 150.5L179.0 133.6L306.0 108.5L560.0 75.4" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="170.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="150.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="133.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="108.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="75.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 210.3L115.5 184.5L179.0 165.9L306.0 139.2L560.0 103.7" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="210.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="184.5" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="165.9" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="139.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="103.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 195.0L115.5 161.8L179.0 139.2L306.0 106.9L560.0 64.1" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="195.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="161.8" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="139.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="106.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="64.1" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">1</text>
        <line x1="115.5" y1="262.0" x2="115.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="115.5" y="279.0" text-anchor="middle">1,25</text>
        <line x1="179.0" y1="262.0" x2="179.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="179.0" y="279.0" text-anchor="middle">1,5</text>
        <line x1="306.0" y1="262.0" x2="306.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="306.0" y="279.0" text-anchor="middle">2</text>
        <line x1="433.0" y1="262.0" x2="433.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="433.0" y="279.0" text-anchor="middle">2,5</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">3</text>
        <text x="306.0" y="298.0" text-anchor="middle">SWR</text>
      </g>
    </svg>
  </div>
  <figcaption>Höchste Drainspitze über dem SWR.</figcaption>
</figure>

An 50 Ω bleiben alle Bänder unter 52 V. Wo eine Kurve die 54-V-Linie kreuzt,
muss die Firmware die Versorgung zurücknehmen. Dann die Wärme:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Verlustleistung je Transistor bei Dauerträger und 11 Volt über dem SWR von 1 bis 3, für 80, 40, 20 und 10 Meter, mit heißem Transistor gerechnet. An 50 Ohm liegen alle Bänder zwischen 0,28 und 0,40 Watt, unter der Grenze von 0,5 Watt. Mit dem SWR steigt der Verlust fast linear, bei SWR 2 auf 0,79 bis 1,08 Watt, bei SWR 3 auf bis zu 1,71 Watt. Ab etwa 0,73 Watt würde die Sperrschicht bei 40 Grad Umgebung 150 Grad erreichen. 10 Meter liegt am höchsten, 20 Meter am niedrigsten.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Verlust je BS170 in W, Dauerträger bei 11 V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="232.8" x2="560.0" y2="232.8" stroke="#e8e5e0"/>
        <text x="45.0" y="236.8" text-anchor="end">0,25</text>
        <line x1="52.0" y1="203.7" x2="560.0" y2="203.7" stroke="#e8e5e0"/>
        <text x="45.0" y="207.7" text-anchor="end">0,5</text>
        <line x1="52.0" y1="174.5" x2="560.0" y2="174.5" stroke="#e8e5e0"/>
        <text x="45.0" y="178.5" text-anchor="end">0,75</text>
        <line x1="52.0" y1="145.3" x2="560.0" y2="145.3" stroke="#e8e5e0"/>
        <text x="45.0" y="149.3" text-anchor="end">1</text>
        <line x1="52.0" y1="116.2" x2="560.0" y2="116.2" stroke="#e8e5e0"/>
        <text x="45.0" y="120.2" text-anchor="end">1,25</text>
        <line x1="52.0" y1="87.0" x2="560.0" y2="87.0" stroke="#e8e5e0"/>
        <text x="45.0" y="91.0" text-anchor="end">1,5</text>
        <line x1="52.0" y1="57.8" x2="560.0" y2="57.8" stroke="#e8e5e0"/>
        <text x="45.0" y="61.8" text-anchor="end">1,75</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="115.5" y1="52.0" x2="115.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="179.0" y1="52.0" x2="179.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="52.0" x2="306.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="433.0" y1="52.0" x2="433.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="176.4" x2="560.0" y2="176.4" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="556.0" y="190.4" text-anchor="end" font-size="11">150 °C Sperrschicht bei 40 °C Umgebung</text>
        <line x1="52.0" y1="203.7" x2="560.0" y2="203.7" stroke="#333" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="556.0" y="217.7" text-anchor="end" font-size="11">Grenze der Firmware: 0,5 W</text>
        <path d="M52.0 221.4L115.5 203.8L179.0 185.5L306.0 148.8L560.0 83.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="52.0" cy="221.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="203.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="185.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="148.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="83.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 222.3L115.5 208.0L179.0 193.5L306.0 163.1L560.0 109.3" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="222.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="208.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="193.5" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="163.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="109.3" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 229.2L115.5 215.6L179.0 200.8L306.0 169.6L560.0 109.1" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="229.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="215.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="200.8" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="169.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="109.1" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 215.4L115.5 196.4L179.0 176.5L306.0 136.5L560.0 62.7" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="215.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="115.5" cy="196.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="179.0" cy="176.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="306.0" cy="136.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="62.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">1</text>
        <line x1="115.5" y1="262.0" x2="115.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="115.5" y="279.0" text-anchor="middle">1,25</text>
        <line x1="179.0" y1="262.0" x2="179.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="179.0" y="279.0" text-anchor="middle">1,5</text>
        <line x1="306.0" y1="262.0" x2="306.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="306.0" y="279.0" text-anchor="middle">2</text>
        <line x1="433.0" y1="262.0" x2="433.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="433.0" y="279.0" text-anchor="middle">2,5</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">3</text>
        <text x="306.0" y="298.0" text-anchor="middle">SWR</text>
      </g>
    </svg>
  </div>
  <figcaption>Verlust je Transistor, ungünstigster Fall über Frequenz und Phase.</figcaption>
</figure>

An einer passenden Antenne verliert jeder Transistor höchstens 0,4 W. Die
Sperrschicht erreicht bei 40 °C Umgebung etwa 100 °C, erlaubt sind 150 °C. Ein
Kühlkörper ist also nicht nötig. Bei einem langen Träger in eine schlechte
Antenne wird es aber zu warm, bei SWR 2 sind es bis zu 1,1 W je Transistor.
Dafür bekommt die Firmware zwei Grenzen:

- **Spannung:** Die Drainspitze bleibt unter 54 V, 90 % der 60 V, die der BS170
  verträgt. Volle Leistung gibt es bis SWR 2,0 auf 80 m, 1,8 auf 20 m, 1,4 auf
  10 m und 1,3 auf 40 m. Darüber nimmt die Firmware die Hüllkurvenspannung
  zurück, über SWR 3 bis auf etwa 1 W.
- **Wärme:** Die Firmware misst Strom und Spannung der Endstufe sowie Vor- und
  Rücklauf und hält den Verlust im Mittel unter 1,5 W, 0,5 W je Transistor. SSB
  erreicht diese Grenze nicht, CW, FT8, AM oder FM an einer schlechten Antenne
  schon. Ein Temperatursensor an den Transistoren passt zusätzlich auf.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Zwei Liniendiagramme nebeneinander: die höchste Versorgungsspannung, die die Firmware über dem SWR von 1 bis 3 erlaubt, für 80, 40, 20 und 10 Meter. Links die Grenze für die Spannung, die immer gilt: 11 Volt bis SWR 1,25 auf allen Bändern, bei SWR 3 noch 9,2 bis 10,3 Volt. Rechts die Grenze für die Wärme bei langen Trägern: Sie sinkt früher, bei SWR 2 auf 7,5 bis 8,7 Volt, bei SWR 3 auf 6 bis 6,8 Volt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">80 m</text>
        <line x1="85.0" y1="12.0" x2="107.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <text x="113.0" y="16.0">40 m</text>
        <line x1="159.9" y1="12.0" x2="181.9" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="187.9" y="16.0">20 m</text>
        <line x1="234.9" y1="12.0" x2="256.9" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="262.9" y="16.0">10 m</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">erlaubte Versorgung V_ENV in V</text>
        <text x="52.0" y="64.0" font-size="12" fill="#333">Spannung: gilt immer</text>
        <line x1="52.0" y1="262.0" x2="290.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">5</text>
        <line x1="52.0" y1="232.8" x2="290.0" y2="232.8" stroke="#e8e5e0"/>
        <text x="45.0" y="236.8" text-anchor="end">6</text>
        <line x1="52.0" y1="203.5" x2="290.0" y2="203.5" stroke="#e8e5e0"/>
        <text x="45.0" y="207.5" text-anchor="end">7</text>
        <line x1="52.0" y1="174.3" x2="290.0" y2="174.3" stroke="#e8e5e0"/>
        <text x="45.0" y="178.3" text-anchor="end">8</text>
        <line x1="52.0" y1="145.1" x2="290.0" y2="145.1" stroke="#e8e5e0"/>
        <text x="45.0" y="149.1" text-anchor="end">9</text>
        <line x1="52.0" y1="115.8" x2="290.0" y2="115.8" stroke="#e8e5e0"/>
        <text x="45.0" y="119.8" text-anchor="end">10</text>
        <line x1="52.0" y1="86.6" x2="290.0" y2="86.6" stroke="#e8e5e0"/>
        <text x="45.0" y="90.6" text-anchor="end">11</text>
        <line x1="52.0" y1="72.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="111.5" y1="72.0" x2="111.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="171.0" y1="72.0" x2="171.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="230.5" y1="72.0" x2="230.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="290.0" y1="72.0" x2="290.0" y2="262.0" stroke="#e8e5e0"/>
        <path d="M52.0 86.6L81.8 86.6L111.5 86.6L171.0 86.6L290.0 107.4" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="52.0" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="81.8" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="111.5" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="171.0" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="290.0" cy="107.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 86.6L81.8 86.6L111.5 97.7L171.0 113.8L290.0 133.1" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="52.0" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="81.8" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="111.5" cy="97.7" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="171.0" cy="113.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="290.0" cy="133.1" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 86.6L81.8 86.6L111.5 86.6L171.0 93.3L290.0 116.7" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="52.0" cy="86.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="81.8" cy="86.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="111.5" cy="86.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="171.0" cy="93.3" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="290.0" cy="116.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 86.6L81.8 86.6L111.5 93.3L171.0 115.0L290.0 138.9" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="52.0" cy="86.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="81.8" cy="86.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="111.5" cy="93.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="171.0" cy="115.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="290.0" cy="138.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="52.0" y1="262.0" x2="290.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">1</text>
        <line x1="111.5" y1="262.0" x2="111.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="111.5" y="279.0" text-anchor="middle">1,5</text>
        <line x1="171.0" y1="262.0" x2="171.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="171.0" y="279.0" text-anchor="middle">2</text>
        <line x1="230.5" y1="262.0" x2="230.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="230.5" y="279.0" text-anchor="middle">2,5</text>
        <line x1="290.0" y1="262.0" x2="290.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="290.0" y="279.0" text-anchor="middle">3</text>
        <text x="171.0" y="298.0" text-anchor="middle">SWR</text>
        <text x="330.0" y="64.0" font-size="12" fill="#333">Wärme: bei langen Trägern</text>
        <line x1="330.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="323.0" y="266.0" text-anchor="end">5</text>
        <line x1="330.0" y1="232.8" x2="560.0" y2="232.8" stroke="#e8e5e0"/>
        <text x="323.0" y="236.8" text-anchor="end">6</text>
        <line x1="330.0" y1="203.5" x2="560.0" y2="203.5" stroke="#e8e5e0"/>
        <text x="323.0" y="207.5" text-anchor="end">7</text>
        <line x1="330.0" y1="174.3" x2="560.0" y2="174.3" stroke="#e8e5e0"/>
        <text x="323.0" y="178.3" text-anchor="end">8</text>
        <line x1="330.0" y1="145.1" x2="560.0" y2="145.1" stroke="#e8e5e0"/>
        <text x="323.0" y="149.1" text-anchor="end">9</text>
        <line x1="330.0" y1="115.8" x2="560.0" y2="115.8" stroke="#e8e5e0"/>
        <text x="323.0" y="119.8" text-anchor="end">10</text>
        <line x1="330.0" y1="86.6" x2="560.0" y2="86.6" stroke="#e8e5e0"/>
        <text x="323.0" y="90.6" text-anchor="end">11</text>
        <line x1="330.0" y1="72.0" x2="330.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="387.5" y1="72.0" x2="387.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="445.0" y1="72.0" x2="445.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="502.5" y1="72.0" x2="502.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="72.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <path d="M330.0 86.6L358.8 86.6L387.5 127.2L445.0 177.2L560.0 224.6" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="330.0" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="358.8" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="387.5" cy="127.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="445.0" cy="177.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="224.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M330.0 86.6L358.8 86.6L387.5 111.2L445.0 161.2L560.0 209.4" fill="none" stroke="#8a8a85" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="330.0" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="358.8" cy="86.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="387.5" cy="111.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="445.0" cy="161.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="209.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M330.0 86.6L358.8 86.6L387.5 94.2L445.0 152.7L560.0 209.7" fill="none" stroke="#333" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="330.0" cy="86.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="358.8" cy="86.6" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="387.5" cy="94.2" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="445.0" cy="152.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="209.7" r="4.2" fill="#333" stroke="#fff" stroke-width="1.5"/>
        <path d="M330.0 86.6L358.8 104.7L387.5 142.4L445.0 188.9L560.0 234.2" fill="none" stroke="#b3541e" stroke-width="2" stroke-linejoin="round"/>
        <circle cx="330.0" cy="86.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="358.8" cy="104.7" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="387.5" cy="142.4" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="445.0" cy="188.9" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="234.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <line x1="330.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="330.0" y1="262.0" x2="330.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="330.0" y="279.0" text-anchor="middle">1</text>
        <line x1="387.5" y1="262.0" x2="387.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="387.5" y="279.0" text-anchor="middle">1,5</text>
        <line x1="445.0" y1="262.0" x2="445.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="445.0" y="279.0" text-anchor="middle">2</text>
        <line x1="502.5" y1="262.0" x2="502.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="502.5" y="279.0" text-anchor="middle">2,5</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">3</text>
        <text x="445.0" y="298.0" text-anchor="middle">SWR</text>
      </g>
    </svg>
  </div>
  <figcaption>Höchste Versorgung, die die Firmware zulässt.</figcaption>
</figure>

Links die Grenze für die Spannung: bis SWR 1,25 überall 11 V, bei SWR 3 noch
9,2 bis 10,3 V, also 70 bis 88 % der Leistung. Rechts die Grenze für die Wärme
bei langen Trägern. Sie greift früher, bei SWR 2 mit 7,5 bis 8,7 V und bei
SWR 3 mit 6,0 bis 6,8 V, etwa einem Drittel der Leistung.

### Neu platziert
{: #neu-platziert}

Alle Ringkerne stehen jetzt, beide Drahtenden auf Pads unter dem Kern. So
passen die Tiefpässe über die Netzwerke der Endstufe, und die Platine wächst
für die drei zusätzlichen Bänder nur von 180 × 120 auf 225 × 120 mm, mit 331
Bauteilen. Die von 80 und 40 m bleiben vorerst unbestückt. Alle 3D-Modelle
liegen im Repository, auch die der Würth-Teile und für jeden Ringkern eines mit
seiner Windungszahl. Wer das KiCad-Projekt öffnet, sieht die ganze Platine.

## 5. Dezember: Bedienung, Zubehör, Review
{: #bedienung}

Bevor ich route, kam alles hinein, was das Gerät allein bedienbar macht und was
eine größere Endstufe braucht. Danach will ich an der Hardware möglichst nichts
mehr ändern.

### Display und Bedienung
{: #display-und-bedienung}

- **Keine eigene Bedienteil-Platine.** Über der Hauptplatine liegt der
  Gehäusedeckel, darauf sitzt das Display. Drehgeber und Taster ragen hindurch.
  Der Drehgeber bekommt eine Achsverlängerung, oder ich drucke das Gehäuse an
  dieser Stelle abgesenkt.
- **Display:** die verbreiteten roten SPI-Module mit ILI9341 oder ST7789, 2,4
  bis 4 Zoll, 320 × 240 Punkte. Die Stiftleiste hat genau deren Pinfolge, ein
  kurzes Kabel reicht.
- **Flanken bremsen:** Die SPI-Leitungen laufen knapp 18 cm quer über die
  Platine. Je ein 33-Ω-Widerstand direkt am Pico macht die Flanken flacher und
  dämpft Reflexionen, damit der Takt des Displays nicht im Empfänger landet.
- **Pins:** Das Display braucht vier Pins des Pico. Drei langsame Signale sind
  dafür an den Portexpander gewandert: die Sende-Empfangs-Umschaltung, der
  Umschalter der Ansteuerung und der Taster des Drehgebers. Je ein
  10-kΩ-Widerstand hält die beiden Umschalter beim Einschalten auf low, sonst
  gingen das Relais und eine externe Endstufe kurz auf Senden. Damit ist jeder
  Pin des Pico belegt.
- **Touch, kapazitiv:** Der Controller dieser Module (FT6336) spricht I²C, und
  der Bus endet ohnehin gleich daneben am OLED-Anschluss. Zwei Widerstände
  verbinden ihn mit der Stiftleiste, bestückt nur, wenn so ein Modul dran ist.
- **Touch, resistiv:** Die Module mit kapazitivem Touch sind neu kaum zu
  bekommen, die mit resistivem gibt es überall. Ihr Controller (XPT2046)
  spricht aber SPI und hätte drei bis vier weitere Pins gebraucht. Statt eines
  zweiten Portexpanders sitzt eine kleine Brücke von I²C auf SPI auf der
  Platine, ein SC18IS606 von NXP. Eine dreipolige Lötbrücke legt Pin 11 der
  Stiftleiste entweder auf den Reset des Displays, so kommt die Platine, oder
  auf den Chip-Select der Brücke. Die Brücke bleibt auf der ersten Platine
  unbestückt.
- **Welche Module passen:** jedes ohne Touch, in jeder Größe, und die mit
  Touch, ob kapazitiv oder resistiv. Vor dem Kauf prüfe ich die Pins 10 bis 14
  und ob das Modul an 3,3 V läuft.

### Lautsprecher
{: #lautsprecher}

- **Klasse AB statt Klasse D:** Ein Klasse-D-Verstärker schaltet mit einigen
  hundert Kilohertz, seine steilen Flanken hätten Oberwellen in der Kurzwelle.
  Der LM4871 arbeitet linear und bringt etwa 0,6 W an 8 Ω. Er treibt beide
  Anschlüsse des Lautsprechers gegenläufig, also darf keiner der beiden Drähte
  an Masse.
- **Kopfhörer:** Steckt einer, trennt der Schaltkontakt der Buchse den
  Lautsprecher ab.
- **Internes Mikrofon:** Eine Elektretkapsel am Schaltkontakt der
  Mikrofonbuchse ist vorgesehen, auf der ersten Platine unbestückt.
- **Eigene Versorgung:** Lautsprecher und Hintergrundbeleuchtung ziehen zusammen
  einige hundert Milliampere. Der 5-V-Linearregler setzt beim Empfang schon
  ohne Front 1,3 W in Wärme um. Über eine Lötbrücke mitversorgt wären es etwa
  2 W bei gedimmtem Display und Zimmerlautstärke und 2,8 W bei hellem Display
  und lauter Sprache. Mehr verträgt er auf seiner Kupferfläche nicht. Ein
  Dauerton bei voller Lautstärke brächte 4,6 W: Dann schaltet sein
  Überhitzungsschutz ab, und das ganze Gerät startet neu. Deshalb bekommt die
  Front eigene Regler; die Lötbrücke ist für erste Tests. Auf der ersten
  Platine bleibt beides offen: erst das Funkgerät, dann die Bedienung.

### Zubehörbuchse
{: #zubehoerbuchse}

An der Rückkante sitzen zwei Anschlüsse für eine externe Endstufe:

- **Cinch-Buchse zum Tasten:** Beim Senden zieht ein MOSFET sie nach Masse, bis
  50 V und 0,2 A (seit dem 6. Dezember mit einer Schutzdiode an der Buchse bis
  24 V). Die Firmware schaltet zuerst die Endstufe auf Senden und gibt
  erst danach HF, am Ende umgekehrt. So schaltet kein Relais unter Leistung.
- **Vierpolige Klemme:** Masse, SDA, SCL und +5 V. Darüber erfährt die Endstufe
  das Band und meldet Leistung und Temperatur zurück.
- **Schutz für den Bus:** Am I²C-Bus im Gerät hängen Relais, Taster und die
  Sende-Empfangs-Umschaltung. Ein TCA4307 trennt das Kabel davon: Ein
  Kurzschluss oder ein hängendes Gerät am Kabel legt das Funkgerät nicht lahm.
  Dazu kommen Schutzdioden, Serienwiderstände und eine selbstrückstellende
  Sicherung für die 5 V, an denen höchstens 50 mA hängen sollen.
- **Andere Endstufen:** Tasten über Cinch nach Masse passt zu den meisten;
  ältere Röhrenendstufen mit hoher oder negativer Spannung auf der Tastleitung
  brauchen ein Relais dazwischen. Das I²C-Format ist mein eigenes, gedacht für
  meine 25-W-Endstufe. Fremde Endstufen schalten ihre Filter per HF-Erkennung,
  von Hand oder nach dem Format ihres Herstellers: BCD-Leitungen bei Yaesu,
  eine Bandspannung bei Icom, serielle Daten bei Elecraft. Das kann ein kleiner
  Adapter an der Klemme erzeugen.

### Teilenummern und TCXO
{: #tcxo}

Wo Würth Elektronik das Teil herstellt, steht Würth in der Stückliste vorne und
das Standardteil daneben. ICs, Transistoren, Dioden, Relais und Buchsen tragen
die Nummer ihres Herstellers. 62 Widerstände und Kondensatoren ohne Würth-Teil
bleiben generisch, die meisten davon C0G-Kondensatoren der Filter und der
Endstufe: Wert, Bauform und Spannung stehen im Schaltplan, das konkrete Teil
wähle ich beim Bestellen.

Der Si5351 leitet seine Frequenzen von einem 25-MHz-Referenzoszillator ab. Ein
TCXO gleicht den Temperaturgang seines Quarzes aus und bleibt auf ±0,5 ppm
genau, auf 14 MHz also auf 7 Hz. Die Wahl fiel auf den IQXT-602 von IQD, den
Würth unter der Nummer 830410004801 führt: Clipped-Sine-Ausgang, also ein
begrenzter Sinus mit wenig Oberwellen, und nur 2,0 × 1,6 mm groß. Als zweite
Quelle steht der Epson TG2016SMN in der Stückliste, mit derselben Pinbelegung;
jeder passt auf die Lötflächen des anderen. Für den Epson nennt das Datenblatt
typisch −142 dBc/Hz Phasenrauschen bei 1 kHz Abstand, für den IQD gibt es noch
keine Werte, danach frage ich bei Würth. Ein zweiter Footprint mit 3,2 × 2,5 mm
sitzt unbestückt direkt darunter, etwa für den spannungsgesteuerten TAITIEN
TXEAADSANF; zwei Widerstände halten dann dessen Steuereingang auf 1,5 V.

### Was bestücke ich wann?
{: #bestueckung}

Die Platine kann mehr, als der erste Aufbau braucht. Für jeden Anwendungsfall
stehen in den
[Bestückungsoptionen](https://github.com/TechnikWeber/OpenShortWave/blob/devboard-v0.1/hardware/BUILD-OPTIONS.md)
(englisch) die Teile, die hinein müssen, und wie die sechs Lötbrücken stehen.

- **Der erste Aufbau:** alles, was die Stückliste nicht als DNP markiert, die
  Lötbrücken so, wie die Platine kommt. Das ergibt ein Funkgerät für 20 und
  10 m mit Kopfhörer, OLED, Drehgeber, Tastern, Mikrofon, Taste und
  Zubehörbuchse. Display und Lautsprecher haben dann noch keinen Strom, und auf
  11 m wird nicht gesendet.
- **Lötbrücken:** Eine offene schließt ein Klecks Lötzinn. Bei einer
  geschlossenen trennt man die dünne Kupferbrücke mit einem scharfen Messer und
  prüft mit dem Ohmmeter nach.
- **Erweitern:** zuerst das Display (Regler U106 bestücken, Lötbrücke JP102
  schließen), dann der Lautsprecher, dann Touch und zuletzt 40 und 80 m. Wird
  der 5-V-Regler zu heiß, bekommt die Front ihren eigenen Regler U105, und
  JP102 wird wieder geöffnet.
- **Nie zusammen:** etwa U105 und eine geschlossene JP102, oder die
  Widerstände für kapazitiven und für resistiven Touch.

### Review vor dem Routing
{: #review-vor-dem-routing}

Bevor ich route, habe ich alles geprüft, was den Betrieb betrifft: jeden Pin
der ICs gegen sein Netz, die Zustände beim Einschalten und die Hüllkurvenstufe.
Zwei Fehler steckten in der Hüllkurvenstufe:

- **Beim Einschalten war die Halbbrücke nicht sicher aus.** Ein Widerstand
  sollte den Eingang für den P-FET hoch und den FET damit aus halten. Der
  RP2350 schaltet nach dem Reset aber an jedem Pin einen Pull-down ein, und
  beide zusammen ergaben eine Spannung zwischen den Schaltschwellen, auch
  solange ein neuer Pico ohne Firmware wartet. Ohne Last wäre die
  Hüllkurvenspannung dann bis etwa 29 V übergeschwungen, die Strommessung
  verträgt 26 V. Jetzt invertiert der Treiber selbst (TC4428 statt TC4427,
  gleiche Pins), und beide Eingänge liegen über 4,7 kΩ an Masse. Ohne Signal
  sind beide FETs aus.
- **Fällt beim Senden die Last weg,** etwa durch einen Reset oder beim Flashen,
  lädt der Strom der Filterspule die Kondensatoren bis etwa 29 V auf. Eine
  Schottky-Diode leitet ihn jetzt in die Eingangsspannung ab, die Spitze bleibt
  bei etwa 14 V. Im Betrieb sperrt sie, denn die Hüllkurve bleibt unter 11 V.
- **Dazu:** 50 V für die Kondensatoren des Filters, und ein Widerstand hält die
  Eingänge des Endstufentreibers auf low, solange der Si5351 nichts liefert.

Für die Firmware heißt das: beim Senden erst die Relais, 5 ms warten, dann die
Endstufe freigeben und zuletzt die Hüllkurve hochfahren, beim Abschalten
umgekehrt. Alles andere passte: Pinbelegungen, Relais, Taktphasen,
I²C-Adressen und die Pegel zwischen den Versorgungen.

Beim Nachrechnen fiel noch etwas auf: Die mittenzentrierte PWM des RP2350 zählt
hinauf und wieder herunter, bei 150 MHz und 384 kHz hat sie also nur etwa 195
Stufen, nicht 391. Mit Noise-Shaping erster Ordnung bleibt der Hüllkurvenpfad
trotzdem bei −80,5 dBc. Alle Kurven in diesem Beitrag sind damit gerechnet, an
den Ergebnissen hat sich kaum etwas geändert.

### Fernbetrieb und Pico 2 W
{: #fernbetrieb}

Fernbetrieb läuft über USB: Das Gerät meldet sich am Rechner als Soundkarte und
als serielle Schnittstelle für CAT, und ein kleiner Rechner daneben, etwa ein
Raspberry Pi, bringt beides ins Netz. Ein Pico 2 W brächte WLAN gleich mit, aber
dann säße ein 2,4-GHz-Sender mitten im Empfänger, der mit Mikrovolt arbeitet.
Der Funkchip sendet stoßweise, und seine Stromstöße laufen über Versorgung und
Masse. Seine Antenne will an den Rand der Platine, mit nichts in der Nähe; bei
mir liegt sie 50 mm weiter innen. Die Platine nimmt deshalb den Pico 2 ohne W.
Dessen GPIO23 schaltet den Spannungswandler des Pico in den PWM-Betrieb mit
festem Takt, beim W schaltet derselbe Pin den Funkchip.

Der W bleibt ein Experiment, aber die Tür bleibt offen: Hinter dem Ende des
Pico bleibt eine Fläche frei, ohne Kupfer und ohne Bauteile. Unter der Antenne
selbst hält schon der Footprint das Kupfer fern. Ob WLAN den Empfang stört,
höre ich, wenn ich einen W einstecke und auf allen Bändern WLAN ein- und
ausschalte.

### Die Platine heute
{: #platine-heute}

Jetzt sind es 394 Bauteile auf 225 × 120 mm, alle platziert. Die Prüfung der
elektrischen Regeln (ERC) ist sauber, die der Layoutregeln (DRC) ohne Fehler.
Geroutet ist die Platine noch nicht.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/03-platine-3d-alle-teile.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/03-platine-3d-alle-teile.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben mit allen Teilen, auch den unbestückten: vier Bänder, rechts unten zusätzlich die Lautsprecherklemme und die beiden Regler der Front-Versorgung, am rechten Rand die Touch-Brücke">
  </a>
  <figcaption>Mit allen Teilen, auch den zunächst unbestückten.</figcaption>
</figure>

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 372" role="img"
         aria-label="Grundriss der Entwicklungsplatine, 225 mal 120 Millimeter, von oben. Hinten von links nach rechts: Stromversorgung, die Zubehörbuchse mit Klemme und Cinch-Buchse, darunter der Codec, Empfänger, Bandpass, HF-Ausgang mit Relais und Antennenbuchse, ganz rechts der Tiefpass. In der Mitte: links der Begrenzer im Rahmen des Abschirmblechs, daneben der Hybrid, in der Mitte Synthesizer und Hüllkurve, rechts die Endstufe mit dem Relaistreiber darüber und den Netzwerken der vier Bänder daneben. Vorne: Pico 2, Mikrofon, Kopfhörer, Taste und Bedienung, rechts unten der Display-Anschluss mit der Touch-Brücke am rechten Rand, die Versorgung für Display und Lautsprecher und der Lautsprecherverstärker. Zwischen Begrenzer und Endstufe liegen 142 Millimeter. Die Teile von 80 und 40 Meter sind gestrichelt, sie werden zunächst nicht bestückt, ebenso die beiden Regler der Front-Versorgung und die Touch-Brücke. Neun nummerierte Punkte markieren die kritischen Stellen.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="20.0" y="34.0" width="540.0" height="288.0" rx="7.2" fill="#fff" stroke="#333" stroke-width="1.5"/>
        <rect x="21.6" y="35.6" width="107.2" height="83.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="21.6" y="126.8" width="59.2" height="97.6" fill="#f6e6da" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="21.6" y="232.4" width="145.6" height="88.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="84.0" y="126.8" width="73.6" height="97.6" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="132.0" y="64.4" width="59.2" height="16.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="132.0" y="83.6" width="59.2" height="40.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="170.4" y="256.4" width="64.0" height="64.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="194.4" y="35.6" width="116.8" height="78.4" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="194.4" y="119.6" width="64.0" height="47.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="237.6" y="172.4" width="73.6" height="80.8" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="237.6" y="256.4" width="40.0" height="64.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="280.8" y="256.4" width="35.2" height="64.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="314.4" y="35.6" width="64.0" height="88.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="314.4" y="126.8" width="64.0" height="30.4" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="314.4" y="160.4" width="83.2" height="92.8" fill="#f6e6da" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="319.2" y="256.4" width="112.0" height="64.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="381.6" y="35.6" width="56.8" height="131.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="400.8" y="170.0" width="126.4" height="83.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="434.4" y="280.4" width="59.2" height="40.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="439.2" y="256.4" width="100.0" height="20.8" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="441.6" y="35.6" width="116.8" height="131.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="496.8" y="280.4" width="42.4" height="40.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="534.0" y="210.8" width="23.2" height="42.4" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <path d="M138.8 86.7L138.8 78.5L143.6 78.5L143.6 86.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M327.9 188.0L327.9 180.0L332.5 180.0L332.5 188.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M159.2 94.5L159.2 86.3L164.0 86.3L164.0 94.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M206.8 101.3L214.8 101.3L214.8 105.9L206.8 105.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M96.9 144.5L114.7 144.5L114.7 169.5L96.9 169.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M199.3 91.8L210.3 91.8L210.3 97.4L199.3 97.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M276.2 86.1L276.2 77.9L281.0 77.9L281.0 86.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M225.4 86.9L233.4 86.9L233.4 91.5L225.4 91.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M491.1 280.4L491.1 272.4L495.7 272.4L495.7 280.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M302.0 182.1L302.0 173.9L306.8 173.9L306.8 182.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M308.8 35.8L331.2 35.8L331.2 61.0L308.8 61.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M163.0 67.6L178.2 67.6L178.2 76.0L163.0 76.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M485.2 134.0L496.3 134.0L496.3 139.6L485.2 139.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M34.4 188.7L34.4 180.5L39.2 180.5L39.2 188.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M251.5 132.9L260.1 132.9L260.1 141.5L251.5 141.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M432.3 43.4L432.3 35.4L436.9 35.4L436.9 43.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M226.0 284.9L226.0 273.9L231.6 273.9L231.6 284.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M49.4 143.1L49.4 134.9L54.2 134.9L54.2 143.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M228.3 109.4L228.3 101.4L232.9 101.4L232.9 109.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M502.5 280.4L502.5 272.4L507.1 272.4L507.1 280.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M238.0 263.3L246.0 263.3L246.0 267.9L238.0 267.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M204.4 130.1L212.4 130.1L212.4 137.1L204.4 137.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.5 111.2L376.9 111.2L376.9 117.6L367.5 117.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M344.0 71.7L344.0 63.5L348.8 63.5L348.8 71.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M252.9 49.6L261.1 49.6L261.1 54.4L252.9 54.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M502.6 293.9L502.6 282.9L508.2 282.9L508.2 293.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M145.0 100.1L145.0 89.1L150.6 89.1L150.6 100.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M133.5 136.7L151.3 136.7L151.3 149.7L133.5 149.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M521.1 274.7L538.9 274.7L538.9 287.7L521.1 287.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M47.8 232.1L55.8 232.1L55.8 236.7L47.8 236.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M370.0 142.7L370.0 131.7L375.6 131.7L375.6 142.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M64.4 104.7L64.4 96.5L69.2 96.5L69.2 104.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M53.1 182.0L53.1 174.0L57.7 174.0L57.7 182.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M241.0 147.5L249.0 147.5L249.0 152.1L241.0 152.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M194.7 264.8L194.7 256.8L199.3 256.8L199.3 264.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.6 176.1L146.6 167.9L151.4 167.9L151.4 176.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.3 304.1L37.9 304.1L37.9 320.7L21.3 320.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M93.1 85.7L102.9 85.7L102.9 93.9L93.1 93.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M47.8 239.3L55.8 239.3L55.8 243.9L47.8 243.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M301.9 194.3L311.7 194.3L311.7 202.5L301.9 202.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M192.9 84.2L192.9 76.2L197.5 76.2L197.5 84.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M261.4 242.9L270.6 242.9L270.6 251.1L261.4 251.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M142.5 110.6L142.5 102.6L147.1 102.6L147.1 110.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M433.6 302.2L441.6 302.2L441.6 308.2L433.6 308.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M232.5 231.2L232.5 223.2L237.1 223.2L237.1 231.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M74.8 308.8L82.8 308.8L82.8 314.8L74.8 314.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M71.6 115.5L71.6 107.3L76.4 107.3L76.4 115.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M58.0 228.5L66.0 228.5L66.0 233.1L58.0 233.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M245.2 165.5L253.2 165.5L253.2 170.1L245.2 170.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M321.3 90.2L330.7 90.2L330.7 96.6L321.3 96.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M241.4 278.7L241.4 270.5L246.2 270.5L246.2 278.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M56.8 319.1L56.8 308.1L62.4 308.1L62.4 319.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M408.3 276.2L408.3 268.2L412.9 268.2L412.9 276.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M197.6 291.0L197.6 282.9L202.4 282.9L202.4 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M384.4 163.8L384.4 152.6L390.0 152.6L390.0 163.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M186.4 58.7L194.4 58.7L194.4 63.3L186.4 63.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M426.9 114.2L426.9 106.2L431.5 106.2L431.5 114.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.6 222.9L146.6 214.7L151.4 214.7L151.4 222.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M29.6 101.0L38.0 101.0L38.0 105.0L29.6 105.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M317.6 207.9L317.6 199.7L322.4 199.7L322.4 207.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M132.7 34.0L183.9 34.0L183.9 64.1L132.7 64.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M263.7 46.7L281.5 46.7L281.5 71.7L263.7 71.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M162.3 309.2L162.3 301.2L166.9 301.2L166.9 309.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M235.6 51.5L243.6 51.5L243.6 56.1L235.6 56.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M525.4 124.6L536.4 124.6L536.4 130.2L525.4 130.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M510.3 109.7L538.2 109.7L538.2 122.5L510.3 122.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M83.3 66.4L109.9 66.4L109.9 83.2L83.3 83.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M206.7 127.4L206.7 119.4L211.3 119.4L211.3 127.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M395.5 199.0L382.4 199.0L382.4 187.6L395.5 187.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M133.5 182.9L151.3 182.9L151.3 195.9L133.5 195.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M395.5 227.8L382.4 227.8L382.4 216.4L395.5 216.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M495.4 69.4L495.4 41.5L508.2 41.5L508.2 69.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M395.5 213.4L382.4 213.4L382.4 202.0L395.5 202.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M405.4 133.7L413.4 133.7L413.4 138.3L405.4 138.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M259.4 181.5L259.4 173.3L264.2 173.3L264.2 181.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.6 84.9L425.6 76.7L430.4 76.7L430.4 84.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M135.2 109.5L135.2 101.3L140.0 101.3L140.0 109.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M541.8 160.6L552.9 160.6L552.9 166.1L541.8 166.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M219.3 274.4L219.3 266.4L223.9 266.4L223.9 274.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M26.8 134.4L46.8 134.4L46.8 154.4L26.8 154.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M446.7 280.4L446.7 272.4L451.3 272.4L451.3 280.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M134.7 75.8L134.7 67.8L139.3 67.8L139.3 75.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M64.4 85.6L81.2 85.6L81.2 94.0L64.4 94.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M296.7 80.6L314.5 80.6L314.5 102.6L296.7 102.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 203.0L453.4 191.9L459.0 191.9L459.0 203.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M222.1 50.4L233.1 50.4L233.1 56.0L222.1 56.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.5 104.2L375.7 104.2L375.7 109.0L367.5 109.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M157.6 311.8L165.6 311.8L165.6 317.8L157.6 317.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M410.8 62.3L418.8 62.3L418.8 66.9L410.8 66.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M419.7 120.2L419.7 112.2L424.3 112.2L424.3 120.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M239.7 218.3L257.5 218.3L257.5 231.3L239.7 231.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M181.0 68.3L190.2 68.3L190.2 76.5L181.0 76.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M92.7 317.6L92.7 309.6L97.3 309.6L97.3 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M115.9 36.9L124.5 36.9L124.5 45.5L115.9 45.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M99.8 136.5L99.8 128.3L104.6 128.3L104.6 136.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.6 51.3L333.6 41.9L340.0 41.9L340.0 51.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M412.5 131.0L412.5 123.0L417.1 123.0L417.1 131.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M284.1 70.4L284.1 62.4L288.7 62.4L288.7 70.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M445.3 269.8L445.3 261.4L533.1 261.4L533.1 269.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M341.7 92.8L349.9 92.8L349.9 97.6L341.7 97.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.8 129.3L367.8 119.9L374.2 119.9L374.2 129.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M337.5 266.0L337.5 258.0L342.1 258.0L342.1 266.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M51.4 127.7L59.4 127.7L59.4 132.3L51.4 132.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M173.0 292.1L203.0 292.1L203.0 322.0L173.0 322.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 170.3L516.1 170.3L516.1 186.9L469.0 186.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M116.2 58.7L116.2 47.7L121.8 47.7L121.8 58.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M412.5 113.0L412.5 105.0L417.1 105.0L417.1 113.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M301.9 231.7L312.9 231.7L312.9 237.1L301.9 237.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M371.8 230.3L381.0 230.3L381.0 238.5L371.8 238.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M541.6 218.3L549.6 218.3L549.6 222.9L541.6 222.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M542.1 35.3L558.7 35.3L558.7 51.9L542.1 51.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M343.0 35.8L365.4 35.8L365.4 61.0L343.0 61.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M365.4 302.7L323.8 302.7L323.8 271.7L365.4 271.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.5 154.5L257.1 154.5L257.1 163.1L248.5 163.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M63.9 71.9L78.1 71.9L78.1 81.3L63.9 81.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.1 43.4L425.1 35.4L429.7 35.4L429.7 43.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M341.8 171.5L341.8 160.5L347.4 160.5L347.4 171.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 221.8L453.4 210.8L459.0 210.8L459.0 221.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M212.5 90.3L221.1 90.3L221.1 98.9L212.5 98.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M274.0 259.7L282.0 259.7L282.0 264.3L274.0 264.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M238.0 256.1L246.0 256.1L246.0 260.7L238.0 260.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M405.2 289.6L428.0 289.6L428.0 307.6L405.2 307.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M166.4 86.7L166.4 78.5L171.2 78.5L171.2 86.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.6 94.5L242.6 86.3L247.4 86.3L247.4 94.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.3 35.3L37.9 35.3L37.9 51.9L21.3 51.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 184.1L453.4 173.1L459.0 173.1L459.0 184.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M470.1 258.8L470.1 250.8L474.7 250.8L474.7 258.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M147.9 317.6L147.9 309.6L152.5 309.6L152.5 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M376.4 289.6L399.2 289.6L399.2 307.6L376.4 307.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M212.7 58.1L230.5 58.1L230.5 71.1L212.7 71.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M370.3 205.5L378.9 205.5L378.9 214.1L370.3 214.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M85.4 317.7L85.4 309.5L90.2 309.5L90.2 317.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M64.6 308.8L72.6 308.8L72.6 314.8L64.6 314.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.0 212.9L162.0 212.9L162.0 217.5L154.0 217.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M421.4 260.2L429.8 260.2L429.8 286.9L421.4 286.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M503.0 167.8L503.0 132.3L519.8 132.3L519.8 167.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M234.0 136.6L248.8 136.6L248.8 145.0L234.0 145.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 240.6L461.2 229.6L466.8 229.6L466.8 240.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M480.3 102.0L491.4 102.0L491.4 107.5L480.3 107.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M526.5 160.6L537.5 160.6L537.5 166.1L526.5 166.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M308.2 134.1L336.6 134.1L336.6 163.1L308.2 163.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.6 292.1L272.6 292.1L272.6 322.0L242.6 322.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M213.8 285.3L213.8 277.1L218.6 277.1L218.6 285.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 221.8L518.4 210.8L523.9 210.8L523.9 221.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M512.2 94.3L523.2 94.3L523.2 99.8L512.2 99.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M53.2 203.9L61.2 203.9L61.2 208.5L53.2 208.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M57.8 147.9L57.8 139.7L62.6 139.7L62.6 147.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M495.4 99.7L495.4 71.8L508.2 71.8L508.2 99.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M284.0 291.0L284.0 282.9L288.8 282.9L288.8 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.9 58.6L261.1 58.6L261.1 63.4L252.9 63.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M284.1 44.2L292.3 44.2L292.3 49.0L284.1 49.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.3 79.3L493.2 79.3L493.2 92.2L465.3 92.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M41.5 100.1L51.3 100.1L51.3 108.3L41.5 108.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M477.4 250.7L486.6 250.7L486.6 258.9L477.4 258.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M233.2 58.7L241.2 58.7L241.2 63.3L233.2 63.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.8 58.5L367.8 49.1L374.2 49.1L374.2 58.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M510.3 79.3L538.2 79.3L538.2 92.2L510.3 92.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M480.3 71.7L491.4 71.7L491.4 77.2L480.3 77.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.8 88.1L433.8 88.1L433.8 92.7L425.8 92.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M257.7 90.8L257.7 82.8L262.3 82.8L262.3 90.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M126.2 147.9L126.2 139.7L131.0 139.7L131.0 147.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M371.7 224.6L371.7 216.6L376.3 216.6L376.3 224.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.0 86.7L146.0 78.5L150.8 78.5L150.8 86.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M140.6 312.3L140.6 304.1L145.4 304.1L145.4 312.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M260.0 209.2L291.2 209.2L291.2 240.4L260.0 240.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M105.4 96.5L105.4 85.5L111.0 85.5L111.0 96.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M428.8 207.6L451.2 207.6L451.2 232.8L428.8 232.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M293.8 241.1L293.8 230.1L299.4 230.1L299.4 241.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M83.8 96.5L83.8 85.5L89.4 85.5L89.4 96.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M153.1 78.7L164.1 78.7L164.1 84.1L153.1 84.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M467.1 41.3L478.2 41.3L478.2 46.8L467.1 46.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.0 189.5L162.0 189.5L162.0 194.1L154.0 194.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M25.8 75.4L38.0 75.4L38.0 87.4L25.8 87.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M287.8 51.5L297.0 51.5L297.0 59.7L287.8 59.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.8 97.4L173.2 97.4L173.2 121.8L154.8 121.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M196.5 152.0L196.5 144.0L201.1 144.0L201.1 152.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M173.6 291.0L173.6 282.9L178.4 282.9L178.4 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 240.6L453.4 229.6L459.0 229.6L459.0 240.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M419.6 131.1L419.6 122.9L424.4 122.9L424.4 131.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M426.8 131.1L426.8 122.9L431.6 122.9L431.6 131.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M500.2 296.3L508.2 296.3L508.2 300.9L500.2 300.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 203.0L518.4 191.9L523.9 191.9L523.9 203.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M267.2 44.1L267.2 35.9L272.0 35.9L272.0 44.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M376.4 128.1L376.4 119.9L381.2 119.9L381.2 128.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M223.5 305.6L223.5 297.6L228.1 297.6L228.1 305.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.8 193.5L252.8 185.3L257.6 185.3L257.6 193.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M114.3 317.6L114.3 309.6L118.9 309.6L118.9 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M53.5 99.9L62.1 99.9L62.1 108.5L53.5 108.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M521.9 141.7L557.4 141.7L557.4 158.5L521.9 158.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M525.4 64.0L536.4 64.0L536.4 69.5L525.4 69.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M131.6 242.1L131.6 233.9L136.4 233.9L136.4 242.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.5 40.4L376.9 40.4L376.9 46.8L367.5 46.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M469.0 226.8L516.1 226.8L516.1 243.4L469.0 243.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M437.2 267.5L437.2 256.5L442.8 256.5L442.8 267.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M227.6 131.7L227.6 123.5L232.4 123.5L232.4 131.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M492.9 305.6L492.9 297.6L497.5 297.6L497.5 305.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M293.6 227.8L293.6 211.0L302.0 211.0L302.0 227.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M503.6 318.9L503.6 310.7L508.4 310.7L508.4 318.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 221.8L461.2 210.8L466.8 210.8L466.8 221.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M317.1 284.0L317.1 276.0L321.7 276.0L321.7 284.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M75.1 34.1L102.7 34.1L102.7 64.2L75.1 64.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M525.4 94.3L536.4 94.3L536.4 99.8L525.4 99.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M304.3 220.5L312.9 220.5L312.9 229.1L304.3 229.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M477.8 302.1L477.8 293.9L482.6 293.9L482.6 302.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M105.1 47.7L113.7 47.7L113.7 56.3L105.1 56.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M61.9 235.5L70.5 235.5L70.5 244.1L61.9 244.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M308.0 291.0L308.0 282.9L312.8 282.9L312.8 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M223.4 317.7L223.4 309.5L228.2 309.5L228.2 317.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M105.3 59.2L113.5 59.2L113.5 64.0L105.3 64.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M396.8 72.5L423.2 72.5L423.2 96.3L396.8 96.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M363.4 166.0L399.0 166.0L399.0 182.8L363.4 182.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M106.9 133.5L115.5 133.5L115.5 142.1L106.9 142.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M483.7 282.9L492.3 282.9L492.3 291.5L483.7 291.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M44.5 308.9L54.3 308.9L54.3 317.1L44.5 317.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M180.4 270.5L180.4 259.5L186.0 259.5L186.0 270.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M463.2 68.0L440.8 68.0L440.8 42.8L463.2 42.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M215.7 126.8L215.7 118.8L220.3 118.8L220.3 126.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M463.2 128.7L440.8 128.7L440.8 103.5L463.2 103.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M113.2 95.3L113.2 84.3L118.8 84.3L118.8 95.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M461.2 184.1L461.2 173.1L466.8 173.1L466.8 184.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M256.6 198.5L265.8 198.5L265.8 206.7L256.6 206.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M309.2 120.9L309.2 112.7L314.0 112.7L314.0 120.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M221.4 143.8L231.4 143.8L231.4 152.2L221.4 152.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M31.5 201.8L31.5 193.8L36.1 193.8L36.1 201.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M440.9 283.0L467.5 283.0L467.5 299.8L440.9 299.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M467.1 102.0L478.2 102.0L478.2 107.5L467.1 107.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M303.2 251.7L303.2 243.5L308.0 243.5L308.0 251.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M245.2 125.9L253.2 125.9L253.2 130.5L245.2 130.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M228.4 73.7L236.4 73.7L236.4 78.3L228.4 78.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M533.4 244.5L533.4 236.3L538.1 236.3L538.1 244.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M22.4 226.0L45.2 226.0L45.2 244.0L22.4 244.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M273.9 257.2L273.9 242.8L283.3 242.8L283.3 257.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M117.3 164.6L117.3 156.6L121.9 156.6L121.9 164.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M119.2 97.6L127.2 97.6L127.2 103.6L119.2 103.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M217.5 73.6L225.7 73.6L225.7 78.4L217.5 78.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M379.4 46.5L379.4 38.3L384.2 38.3L384.2 46.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M495.4 130.0L495.4 102.1L508.2 102.1L508.2 130.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M333.0 96.3L333.0 86.9L339.4 86.9L339.4 96.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M228.4 94.1L236.4 94.1L236.4 98.7L228.4 98.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M201.1 141.4L192.9 141.4L192.9 136.6L201.1 136.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M43.6 121.7L43.6 110.7L49.2 110.7L49.2 121.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.4 100.7L21.4 89.7L27.0 89.7L27.0 100.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M446.2 254.3L454.2 254.3L454.2 258.9L446.2 258.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M68.6 204.9L68.6 196.7L73.4 196.7L73.4 204.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M26.0 161.2L78.8 161.2L78.8 214.0L26.0 214.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M322.4 269.1L322.4 260.9L327.2 260.9L327.2 269.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M275.0 318.9L275.0 310.7L279.8 310.7L279.8 318.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M398.5 236.1L407.1 236.1L407.1 244.7L398.5 244.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M64.4 115.5L64.4 107.3L69.2 107.3L69.2 115.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M402.6 101.9L410.2 101.9L410.2 106.5L402.6 106.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M538.5 320.4L510.9 320.4L510.9 290.3L538.5 290.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M192.9 74.0L192.9 66.0L197.5 66.0L197.5 74.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M22.4 109.0L39.2 109.0L39.2 117.4L22.4 117.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M463.2 98.3L440.8 98.3L440.8 73.1L463.2 73.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M173.7 277.4L173.7 269.4L178.3 269.4L178.3 277.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M78.8 107.1L78.8 98.9L83.6 98.9L83.6 107.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M91.5 104.6L91.5 96.6L96.1 96.6L96.1 104.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M249.1 233.7L257.7 233.7L257.7 242.3L249.1 242.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M205.4 320.3L205.4 304.7L221.0 304.7L221.0 320.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M467.1 71.7L478.2 71.7L478.2 77.2L467.1 77.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M315.9 305.6L315.9 297.6L320.5 297.6L320.5 305.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M532.0 249.5L540.0 249.5L540.0 254.1L532.0 254.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M463.2 162.7L440.8 162.7L440.8 137.5L463.2 137.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M108.2 99.2L116.6 99.2L116.6 103.2L108.2 103.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M141.7 67.7L151.5 67.7L151.5 75.9L141.7 75.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M316.6 98.8L339.0 98.8L339.0 124.0L316.6 124.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M315.7 176.3L325.5 176.3L325.5 184.5L315.7 184.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M34.5 177.8L34.5 169.8L39.1 169.8L39.1 177.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M373.4 193.5L373.4 185.3L378.2 185.3L378.2 193.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M283.4 292.1L313.4 292.1L313.4 322.0L283.4 322.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M153.0 228.0L171.4 228.0L171.4 248.0L153.0 248.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M513.9 280.4L513.9 272.4L518.5 272.4L518.5 280.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M155.1 309.2L155.1 301.2L159.7 301.2L159.7 309.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M99.9 317.6L99.9 309.6L104.5 309.6L104.5 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.5 253.5L271.5 253.5L271.5 270.5L248.5 270.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M173.6 86.7L173.6 78.5L178.4 78.5L178.4 86.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M475.4 318.9L475.4 310.7L480.2 310.7L480.2 318.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.3 63.4L341.5 63.4L341.5 68.2L333.3 68.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M47.5 216.3L56.1 216.3L56.1 224.9L47.5 224.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M480.3 41.3L491.4 41.3L491.4 46.8L480.3 46.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M296.1 251.6L296.1 243.6L300.7 243.6L300.7 251.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M260.2 194.9L260.2 183.9L265.8 183.9L265.8 194.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M364.4 234.9L364.4 226.7L369.2 226.7L369.2 234.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.9 134.0L480.9 134.0L480.9 139.6L469.9 139.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M542.1 304.1L558.7 304.1L558.7 320.7L542.1 320.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.3 49.0L493.2 49.0L493.2 61.8L465.3 61.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M383.7 246.2L383.7 238.2L388.3 238.2L388.3 246.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M124.4 56.1L124.4 47.9L129.2 47.9L129.2 56.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M29.5 89.7L38.1 89.7L38.1 98.3L29.5 98.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M558.4 247.0L540.0 247.0L540.0 233.8L558.4 233.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M234.8 131.7L234.8 123.5L239.6 123.5L239.6 131.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M186.2 34.0L219.6 34.0L219.6 55.7L186.2 55.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M251.5 143.7L260.1 143.7L260.1 152.3L251.5 152.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M196.0 122.9L204.0 122.9L204.0 127.5L196.0 127.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.2 70.1L425.2 59.1L430.8 59.1L430.8 70.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M200.0 77.1L200.0 68.9L204.8 68.9L204.8 77.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M126.2 194.7L126.2 186.5L131.0 186.5L131.0 194.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M215.8 136.7L223.8 136.7L223.8 141.3L215.8 141.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M419.6 107.1L419.6 98.9L424.4 98.9L424.4 107.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M202.0 260.3L210.0 260.3L210.0 264.9L202.0 264.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 208.0L516.1 208.0L516.1 224.6L469.0 224.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M376.5 49.0L384.7 49.0L384.7 53.8L376.5 53.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M415.8 133.7L433.2 133.7L433.2 158.9L415.8 158.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M316.4 294.9L316.4 286.7L321.2 286.7L321.2 294.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M98.7 104.6L98.7 96.6L103.3 96.6L103.3 104.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M155.6 74.7L155.6 66.5L160.4 66.5L160.4 74.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.3 56.9L425.3 45.9L430.7 45.9L430.7 56.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M181.0 97.1L181.0 86.1L186.6 86.1L186.6 97.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.9 67.0L261.1 67.0L261.1 71.8L252.9 71.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M268.4 175.6L299.6 175.6L299.6 206.8L268.4 206.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M357.3 233.0L357.3 225.0L361.9 225.0L361.9 233.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M40.6 97.6L40.6 72.4L61.8 72.4L61.8 97.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M512.2 64.0L523.2 64.0L523.2 69.5L512.2 69.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M512.2 124.6L523.2 124.6L523.2 130.2L512.2 130.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M257.7 101.0L257.7 93.0L262.3 93.0L262.3 101.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M500.1 303.4L508.3 303.4L508.3 308.2L500.1 308.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M27.2 71.6L27.2 54.0L38.0 54.0L38.0 71.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M402.6 126.5L410.2 126.5L410.2 131.1L402.6 131.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.3 109.7L493.2 109.7L493.2 122.5L465.3 122.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M248.6 281.1L248.6 272.9L253.4 272.9L253.4 281.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M121.0 95.3L121.0 84.3L126.6 84.3L126.6 95.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M334.4 173.7L334.4 165.5L339.2 165.5L339.2 173.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M205.6 302.3L205.6 291.3L211.2 291.3L211.2 302.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.6 206.7L146.6 198.5L151.4 198.5L151.4 206.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M56.1 166.6L64.3 166.6L64.3 171.4L56.1 171.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M255.9 75.4L264.1 75.4L264.1 80.2L255.9 80.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M436.4 318.9L436.4 310.7L441.2 310.7L441.2 318.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M343.0 100.0L365.4 100.0L365.4 125.2L343.0 125.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M401.2 179.8L423.6 179.8L423.6 205.0L401.2 205.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M303.3 266.0L303.3 258.0L307.9 258.0L307.9 266.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M201.7 57.9L210.3 57.9L210.3 66.5L201.7 66.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M153.8 152.7L153.8 144.5L158.6 144.5L158.6 152.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 189.1L516.1 189.1L516.1 205.8L469.0 205.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M112.4 66.4L129.2 66.4L129.2 82.0L112.4 82.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M541.6 210.5L549.6 210.5L549.6 215.1L541.6 215.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M456.8 258.9L456.8 250.7L461.6 250.7L461.6 258.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M483.7 308.1L492.3 308.1L492.3 316.7L483.7 316.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 240.6L518.4 229.6L523.9 229.6L523.9 240.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M321.3 63.2L330.7 63.2L330.7 69.6L321.3 69.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M212.2 259.1L220.2 259.1L220.2 263.7L212.2 263.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.3 302.0L21.3 246.6L150.5 246.6L150.5 302.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M137.6 97.5L137.6 89.3L142.4 89.3L142.4 97.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M221.7 295.4L221.7 287.4L226.3 287.4L226.3 295.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M182.8 123.5L182.8 112.5L188.4 112.5L188.4 123.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M203.4 140.2L213.4 140.2L213.4 148.6L203.4 148.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M51.8 119.1L51.8 110.9L56.6 110.9L56.6 119.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M432.9 59.6L432.9 51.6L437.5 51.6L437.5 59.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M104.7 188.0L122.5 188.0L122.5 210.0L104.7 210.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M428.8 179.8L451.2 179.8L451.2 205.0L428.8 205.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M105.1 36.9L113.7 36.9L113.7 45.5L105.1 45.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M71.6 104.7L71.6 96.5L76.4 96.5L76.4 104.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M433.4 292.5L433.4 284.3L438.2 284.3L438.2 292.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M426.8 103.5L426.8 95.3L431.6 95.3L431.6 103.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M148.0 160.7L156.0 160.7L156.0 165.3L148.0 165.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M193.5 267.5L211.3 267.5L211.3 280.5L193.5 280.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M540.1 225.4L551.1 225.4L551.1 231.4L540.1 231.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M238.0 154.7L246.0 154.7L246.0 159.3L238.0 159.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M44.1 185.6L44.1 177.6L48.7 177.6L48.7 185.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M443.8 303.2L465.0 303.2L465.0 320.4L443.8 320.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M123.5 304.6L138.5 304.6L138.5 313.0L123.5 313.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M180.9 289.4L180.9 281.4L185.5 281.4L185.5 289.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M107.1 317.6L107.1 309.6L111.7 309.6L111.7 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M496.5 318.8L496.5 310.8L501.1 310.8L501.1 318.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.1 242.0L242.1 234.0L246.7 234.0L246.7 242.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M310.5 247.4L310.5 239.4L315.1 239.4L315.1 247.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M383.8 122.3L393.0 122.3L393.0 130.5L383.8 130.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M510.3 49.0L538.2 49.0L538.2 61.8L510.3 61.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 203.0L461.2 191.9L466.8 191.9L466.8 203.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M510.4 283.1L518.4 283.1L518.4 287.7L510.4 287.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 184.1L518.4 173.1L523.9 173.1L523.9 184.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M129.2 92.7L129.2 84.5L134.0 84.5L134.0 92.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M216.3 129.4L224.5 129.4L224.5 134.2L216.3 134.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.6 293.9L469.6 282.9L475.2 282.9L475.2 293.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M175.4 122.1L175.4 113.9L180.2 113.9L180.2 122.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M394.5 235.5L383.5 235.5L383.5 230.0L394.5 230.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M397.3 34.0L422.7 34.0L422.7 59.8L397.3 59.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M217.5 106.0L225.7 106.0L225.7 110.8L217.5 110.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M250.0 95.9L250.0 84.9L255.6 84.9L255.6 95.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M52.3 189.5L62.1 189.5L62.1 197.7L52.3 197.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M213.3 296.0L213.3 288.0L217.9 288.0L217.9 296.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.0 137.3L162.0 137.3L162.0 141.9L154.0 141.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M224.7 48.2L224.7 40.2L229.3 40.2L229.3 48.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M68.0 69.8L41.1 69.8L41.1 34.0L68.0 34.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M170.2 259.7L178.2 259.7L178.2 264.3L170.2 264.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M339.4 190.8L367.8 190.8L367.8 222.8L339.4 222.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M181.0 79.1L189.0 79.1L189.0 83.7L181.0 83.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M182.7 274.0L190.9 274.0L190.9 278.8L182.7 278.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M401.2 207.6L423.6 207.6L423.6 232.8L401.2 232.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M465.3 141.7L500.8 141.7L500.8 158.5L465.3 158.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M495.2 291.3L495.2 283.1L500.0 283.1L500.0 291.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M87.2 190.5L87.2 182.3L92.0 182.3L92.0 190.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.8 280.5L453.8 272.3L458.6 272.3L458.6 280.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M467.2 320.3L467.2 309.3L472.8 309.3L472.8 320.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <text x="23.1" y="47.3" font-size="10.5" font-weight="600" fill="#333">Stromversorgung</text>
        <text x="23.1" y="138.5" font-size="10.5" font-weight="600" fill="#333">Begrenzer</text>
        <text x="23.1" y="244.1" font-size="10.5" font-weight="600" fill="#333">Pico 2</text>
        <text x="85.5" y="138.5" font-size="10.5" font-weight="600" fill="#333">Hybrid</text>
        <text x="133.5" y="76.1" font-size="10.5" font-weight="600" fill="#333">Zubehör</text>
        <text x="133.5" y="95.3" font-size="10.5" font-weight="600" fill="#333">Codec</text>
        <text x="171.9" y="268.1" font-size="10.5" font-weight="600" fill="#333">Mikrofon</text>
        <text x="195.9" y="47.3" font-size="10.5" font-weight="600" fill="#333">Empfänger</text>
        <text x="195.9" y="131.3" font-size="9.5" font-weight="600" fill="#333">Synthesizer</text>
        <text x="239.1" y="184.1" font-size="10.5" font-weight="600" fill="#333">Hüllkurve</text>
        <text x="239.1" y="268.1" font-size="7.5" font-weight="600" fill="#333">Kopfhörer</text>
        <text x="282.3" y="268.1" font-size="10.5" font-weight="600" fill="#333">Taste</text>
        <text x="315.9" y="47.3" font-size="10.5" font-weight="600" fill="#333">Bandpass</text>
        <text x="315.9" y="138.5" font-size="8" font-weight="600" fill="#333">Relaistreiber</text>
        <text x="315.9" y="172.1" font-size="10.5" font-weight="600" fill="#333">Endstufe</text>
        <text x="320.7" y="268.1" font-size="10.5" font-weight="600" fill="#333">Bedienung</text>
        <text x="383.1" y="47.3" font-size="9.5" font-weight="600" fill="#333">HF-Ausgang</text>
        <text x="402.3" y="181.7" font-size="10.5" font-weight="600" fill="#333">Netzwerke</text>
        <text x="435.9" y="292.1" font-size="9.5" font-weight="600" fill="#333">Versorgung</text>
        <text x="440.7" y="268.1" font-size="10.5" font-weight="600" fill="#333">Display</text>
        <text x="443.1" y="47.3" font-size="10.5" font-weight="600" fill="#333">Tiefpass</text>
        <text x="498.3" y="292.1" font-size="8.5" font-weight="600" fill="#333">Lautsprecher</text>
        <text x="535.5" y="222.5" font-size="7.5" font-weight="600" fill="#333">Touch</text>
        <line x1="52.4" y1="187.6" x2="392.0" y2="206.8" stroke="#b3541e" stroke-width="1.6"/>
        <path d="M392.0 206.8L382.8 210.3L383.2 202.3Z" fill="#b3541e"/>
        <path d="M52.4 187.6L61.2 192.1L61.6 184.1Z" fill="#b3541e"/>
        <rect x="136.2" y="170.9" width="92.1" height="17" rx="3" fill="#fff"/>
        <text x="182.2" y="182.9" text-anchor="middle" font-size="11" fill="#333">142 mm Abstand</text>
        <circle cx="26.0" cy="161.2" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="26.0" y="165.2" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">1</text>
        <circle cx="382.4" cy="202.0" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="382.4" y="206.0" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">2</text>
        <circle cx="261.4" cy="242.9" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="261.4" y="246.9" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">3</text>
        <circle cx="301.9" cy="231.7" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="301.9" y="235.7" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">4</text>
        <circle cx="263.7" cy="46.7" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="263.7" y="50.7" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">5</text>
        <circle cx="241.4" cy="140.8" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="241.4" y="144.8" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">6</text>
        <circle cx="495.4" cy="71.8" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="495.4" y="75.8" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">7</text>
        <circle cx="98.6" cy="74.8" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="98.6" y="78.8" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">8</text>
        <circle cx="415.8" cy="133.7" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="415.8" y="137.7" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">9</text>
        <text x="20.0" y="24.0" font-size="11">hinten: Stromanschluss, Zubehörbuchse (Klemme, Cinch), Antenne (BNC)</text>
        <text x="20.0" y="344.0" font-size="11">vorne: Mikrofon, Kopfhörer, Taste, Drehgeber und Tasten · rechts unten: Display-Anschluss, Lautsprecher</text>
        <text x="20.0" y="360.0" font-size="11">links: USB des Pico 2 · gestrichelt: nicht bestückt</text>
      </g>
    </svg>
  </div>
  <figcaption>Grundriss: Funktionsgruppen und die neun kritischen Stellen.</figcaption>
</figure>

Gestrichelte Kästen sind die Funktionsgruppen, gestrichelte Umrisse
unbestückte Teile. Die Nummern markieren die Stellen, an denen das Layout
entscheidet, ob die Schaltung so arbeitet wie gerechnet:

1. **Begrenzer:** An seinem Eingang dürfen bei 5 W höchstens 16 mV vom
   Sendesignal ankommen, das am Ausgang 22 V Spitze hat. Er sitzt am linken
   Rand, im Rahmen für ein Abschirmblech, 142 mm von der Endstufe entfernt.
2. **Endstufe und Bandrelais:** Beim Abschalten springt ein Strom von bis zu
   1,5 A in wenigen Nanosekunden vom Transistor in den Kondensator C805. Die
   Schleife dazwischen muss klein sein, der Drainknoten mit den vier Relais
   auch: Jeder Quadratzentimeter Kupfer bringt 20 pF dazu, und auf 10 m
   verträgt das Netzwerk insgesamt nur etwa 10 pF Streukapazität.
3. **Hüllkurvenwandler:** Er schaltet mit 384 kHz und steilen Flanken. Seine
   37. Oberwelle liegt bei 14,208 MHz, mitten im 20-m-Band, andere fallen in 10
   und 11 m.
4. **Strommessung:** Der 0,1-Ω-Shunt bekommt eigene Messleitungen direkt von
   seinen Pads, sonst misst der Widerstand der Leiterbahn mit.
5. **Empfänger:** Mischer und I/Q-Verstärker arbeiten mit Mikrovolt. Takte und
   Digitalleitungen bleiben fern.
6. **Si5351 und Takte:** Die längsten Taktleitungen werden 115 mm und länger
   und sind bei diesen Flanken schon HF-Leitungen: über durchgehender Masse,
   ohne Abzweige, nie parallel zu empfindlichen Signalen.
7. **Tiefpässe:** Sie dämpfen die Oberwellen nur, wenn vom Eingang eines
   Filters höchstens etwa 1 pF an ihm vorbei zum Ausgang koppelt (Abb. 37).
   Die beiden Seiten jedes Relais bleiben deshalb auseinander.
8. **Stromversorgung:** Der 5-V-Regler setzt beim Empfang 1,3 W und beim
   Senden bis 2,3 W in Wärme um und kühlt über mindestens 6 cm² Kupfer, zum
   Teil auf der Unterseite (seit dem 6. Dezember, vorher 4 cm²).
9. **Sende-Empfangs-Relais:** Beim Senden hört der Empfänger über den Abgriff
   85 dB unter der Antennenleitung mit (seit dem 6. Dezember, vorher 65 dB).
   Das Kupfer darf keinen weiteren Weg dazubauen.

Wie das Layout an den einzelnen Stellen aussehen muss, steht im
[Layout-Leitfaden](https://github.com/TechnikWeber/OpenShortWave/blob/devboard-v0.1/hardware/LAYOUT.md)
(englisch).

## 6. Dezember: Review
{: #review}

Vor dem Routing habe ich das ganze Projekt noch einmal durchgerechnet: jede
Zahl, das Konzept als Ganzes und was fehlt. Das meiste hielt, ein Fehler hätte
die Selbstkalibrierung lahmgelegt.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/01-platine-3d-20-und-10-m.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/01-platine-3d-20-und-10-m.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben, bestückt für 20 und 10 m: links unten der Pico 2, an der Rückkante Stromklemme, Zubehörbuchse und BNC-Buchse, rechts die stehenden Ringkerne der Tiefpässe und Endstufen-Netzwerke mit den weißen Relais, in den Reihen von 80 und 40 m nur leere Pads, rechts unten die Stiftleiste für das Display und der Lautsprecherverstärker">
  </a>
  <figcaption>Stand am 6. Dezember: 394 Bauteile platziert, bestückt für 20 und 10 m, noch ohne Leiterbahnen.</figcaption>
</figure>

### Zu viel Pegel am Empfänger
{: #pegel}

Beim Senden misst der Empfänger den eigenen Sender über den Abgriff. Der lag
65 dB unter der Antennenleitung: Bei 5 W kamen etwa −30 dBm am Detektor an,
auf 10 m mit dem Übersprechen des Relais bis −24 dBm. Voll ausgesteuert ist
der Codec aber schon bei etwa −38 dBm (ADC 1,5 V Spitze, Detektor 3,6-fach,
Verstärker 100-fach). Die Kalibrierung hätte um 9 bis 13 dB übersteuert.

Die Abhilfe ist ein anderer Widerstandswert: R911 hat jetzt 2,7 statt 51 Ω,
der Abgriff liegt 85 dB unter der Antennenleitung. R911 bestimmt auch die
Impedanz dort, wo das Relais einkoppelt, also sinkt dessen Übersprechen um
dieselben knapp 20 dB.

| Bei 5 W | 80 m | 40 m | 20 m | 10 m |
|---|---|---|---|---|
| Pegel am Detektor | −48,8 dBm | −48,4 dBm | −46,9 dBm | −44,3 dBm |
| Abstand zur Vollaussteuerung | 11,2 dB | 10,8 dB | 9,3 dB | 6,7 dB |

Mein erster Gedanke waren 5,6 Ω, doch damit blieben auf 10 m nur 0,8 dB bis zur
Vollaussteuerung. Das Rauschen des Empfängers liegt in 2,4 kHz bei etwa
−120 dBm, auch mit 2,7 Ω weit darunter.

### Was sonst noch auffiel
{: #review-rest}

- **Rauschzahl:** etwa 20 dB, bestimmt von den 4,7-kΩ-Eingängen der
  Differenzverstärker. Auf 80 bis 20 m liegt das Bandrauschen darüber, auf
  10 m kostet es an einem ruhigen Standort Empfindlichkeit. Erst messen, dann
  entscheiden: Instrumentenverstärker oder Vorverstärker für 10 m.
- **5-V-Regler:** beim Empfang 1,3 W, beim Senden mit zwei Relais mehr und dem
  Endstufentreiber bis 2,3 W (10 m). Mit der Front an der Lötbrücke und hellem
  Display erreicht er die Grenze seiner Kupferfläche. Er bekommt deshalb
  mindestens 6 cm² Kupfer; oben ist neben ihm nur Platz für gut 1 cm², der Rest
  kommt als Massefläche auf die Unterseite.
- **Akku:** Der Empfänger zieht etwa 0,2 A, bei 12 V also 2,4 W statt der
  angenommenen 1 bis 1,5 W. 50 Wh reichen für etwa 21 Stunden Empfang, 19 SSB
  oder 8 bis 9 FT8. Ein 3S-Akku gibt bei Nennspannung nur 3,7 bis 3,9 W, die
  vollen 5 W brauchen etwa 12,5 V. Empfohlen ist deshalb ein 4S-LiFePO4-Akku:
  Er hält über den größten Teil seiner Ladung etwa 13 V.
- **Nur USB gesteckt:** Die Pull-ups am Bus des Si5351 hingen an den 3,3 V des
  Pico und hätten den unversorgten Si5351 über seine Schutzdioden gespeist.
  Sie hängen jetzt an seiner eigenen Versorgung.
- **Si5351 auf 10 m:** Über 112,5 MHz teilt er nur ganzzahlig. Der
  Empfangs-LO (112,5 bis 118,8 MHz) teilt deshalb durch 6, abgestimmt wird
  über die PLL; Empfänger und Sender bekommen getrennte PLLs. Reine Firmware.
- **Takt des Codecs:** 24,576 MHz gehen aus 150 MHz nicht glatt auf, und ein
  gebrochener Teiler bringt Jitter. Die 24 MHz für 93,75 kS/s kommen jetzt aus
  der USB-PLL des Pico, die ohnehin mit 48 MHz läuft. Der Systemtakt bleibt bei
  150 MHz, die Hüllkurven-PWM bei 195 Stufen, und am Hybrid ändern die
  93,75 statt 96 kS/s praktisch nichts, das habe ich nachgerechnet. Der Preis: Codec und
  PWM laufen aus zwei PLLs, gleich schnell, aber mit einer Phase, die nach
  jedem Start neu ist. Die Firmware misst sie einmal.
- **Kleinkram:** Den 330-nF-C0G-Kondensator im Hüllkurvenfilter gibt es nur im
  Gehäuse 2220, nicht in 1812; er bekommt den größeren Footprint. Den BS170
  kaufe ich von onsemi, andere geben 350 statt 830 mW an. Die Schutzdiode am
  Eingang leitet jetzt schon ab etwa 18 V (SMBJ16A) und schützt so den TC4428,
  der nur 22 V verträgt.
- **Tastausgang:** Hat das Relais einer externen Endstufe keine Freilaufdiode,
  springt beim Abschalten die Spannung über die 50 V des MOSFETs. Eine
  Schutzdiode (SMAJ24A) direkt an der Cinch-Buchse fängt das ab, auch ESD vom
  Kabel. Tasten geht damit bis 24 V.

Schaltplan, Simulation und Doku auf GitHub sind nachgezogen.

### Am Abend: eine Endstufe darunter
{: #endstufe-darunter}

Zum Schluss ein Gedankenspiel: eine Endstufe im selben Format, die einfach
unter das Funkgerät kommt. Für 25 W passt das, und so lege ich es fest:

- **Gleiches Format:** 225 × 120 mm mit denselben vier Befestigungslöchern,
  auf Abstandsbolzen unter dem Gerät. Dieselbe Platine passt auch in ein
  eigenes Gehäuse.
- **Verbindungen:** Ein kurzes BNC-Kabel an der Rückseite führt vom Gerät zum
  Eingang der Endstufe, die Antenne kommt an deren Buchse. Getastet und
  gesteuert wird über die Zubehörbuchse. Am Gerät ändert sich nichts.
- **Strom und Wärme:** Die Endstufe ist der Stromeingang und versorgt das Gerät
  mit. Ihr Kühlkörper sitzt hinten, damit die Wärme nicht in die Platine
  darüber steigt.
- **Abstand:** Ihr Ausgang liegt unter der rechten hinteren Ecke, wo auch die
  Tiefpässe des Geräts sitzen, etwa 15 cm vom Begrenzer. Der braucht bei 25 W
  etwa 70 dB Entkopplung vom Ausgang.

100 W wären schön, aber 15 bis 20 A, ein Lüfter, ein schwieriger
Ausgangsübertrager für 10 m und etwa der vierfache Preis sind mir zu viel.
Elecraft hat es beim K2 übrigens genauso gemacht: Dort ersetzte das
100-W-Modul den Deckel.

## Die wichtigsten Begriffe
{: #begriffe}

- **dB:** ein Verhältnis zweier Leistungen, logarithmisch. 3 dB sind etwa
  Faktor 2, 10 dB Faktor 10, 20 dB Faktor 100, 60 dB Faktor eine Million.
  Negative Werte heißen: so viel weniger.
- **dBc:** dB bezogen auf das eigentliche Signal. Beim Zweiton ist das einer der
  beiden Töne: −40 dBc ist ein Zehntausendstel von dessen Leistung.
- **PEP:** die Spitzenleistung, also die Leistung im lautesten Moment. »5 W«
  heißt bei SSB immer 5 W PEP. Beim Zweiton liegt jeder Ton 6 dB darunter.
- **Hüllkurve und Phase:** Das Sendesignal ist ein Sinus, auf 20 m mit 14 MHz. Seine
  Amplitude, die Hüllkurve, und seine Phase, also wo er gerade steht, ändern
  sich im Takt der Sprache. SSB ist nichts anderes als das Sprachsignal, auf
  die Sendefrequenz verschoben: Ein Ton mit 1 kHz wird im oberen Seitenband zu
  einem Sinus 1 kHz über der eingestellten Frequenz.
- **Träger und Seitenband:** Der Träger ist die eingestellte Frequenz. SSB
  sendet ihn nicht mit, nur ein Seitenband daneben, das obere oder das untere.
  In den Spektren ist der unterdrückte Träger der Nullpunkt der Achse.
- **I und Q:** zwei Tonfrequenzsignale, um eine Viertelperiode gegeneinander
  versetzt. Zusammen beschreiben sie Amplitude und Phase des HF-Signals
  vollständig. Nur so kann die Software Signale über und unter der
  eingestellten Frequenz auseinanderhalten.
- **QSD und QSE:** Quadrature Sampling Detector und Quadrature Sampling
  Exciter. Der QSD ist der Tayloe-Detektor im Empfänger: Er tastet das
  HF-Signal mit vier Kondensatoren ab und liefert I und Q als Tonfrequenz. Der
  QSE ist dieselbe Schaltung, rückwärts betrieben: Er bekommt I und Q vom DAC
  des Codecs und macht daraus ein kleines, fertiges SSB-Signal auf der
  Sendefrequenz. Der lineare Sender und der Hybrid brauchen ihn.
- **Oberwellen:** Vielfache der Sendefrequenz, bei 14 MHz also 28, 42 und
  56 MHz. Jede Schaltendstufe erzeugt sie, ein Tiefpass entfernt sie.
- **Zweiton und IMD3:** Der Sender bekommt zwei gleich laute Töne, hier 700 und
  1900 Hz. Ein idealer Sender gibt genau diese beiden aus. Jede Verzerrung
  erzeugt daneben neue Linien im Abstand der Töne, die Intermodulation (IMD).
  Die nächsten beiden heißen IMD3, die übernächsten IMD5. Sie liegen so dicht
  am Signal, dass kein Filter sie entfernen kann, und landen bei den Nachbarn.
  In den Zweiton-Spektren (Abb. 15) sind das alle Linien neben den beiden
  hohen. Je tiefer, desto besser.
- **Nachbarkanal:** die Leistung in den 3 kHz breiten Kanälen links und rechts
  des eigenen, bezogen auf den eigenen. Das Maß für Sprache: Wie viel hört der
  Nachbar?
- **Update-Rate:** wie oft pro Sekunde die Firmware dem Si5351 eine neue
  Frequenz schreibt. Die Diagramme geben sie in kS/s an, in tausend pro
  Sekunde: 16 kS/s sind 16 000 Updates.
- **Crestfaktor:** Spitze zu Mittelwert der Leistung. Ein Dauerträger hat 0 dB,
  der Zweiton 3 dB, unbearbeitete Sprache 16 dB (Abb. 18).
- **AM-AM und AM-PM:** wie Amplitude und Phase am Ausgang von der Aussteuerung
  abhängen, beim Polar-Sender also von der Versorgungsspannung der Endstufe.
  Ideal ist die Amplitude proportional zur Spannung und die Phase fest.
- **Durchgriff:** was bei 0 V Versorgung trotzdem am Ausgang ankommt. Der
  Ansteuertakt koppelt über die Kapazität zwischen Gate und Drain durch.
- **Vorverzerrung:** Die Firmware kennt die Fehler der Endstufe aus einer
  Messung und verbiegt das Signal vorher in die Gegenrichtung. »Modellfehler
  10 %« heißt: Die Messung trifft die Fehler auf 10 % genau, es bleibt etwa ein
  Zehntel übrig, und die Verzerrung sinkt um rund 20 dB.
- **SWR:** das Stehwellenverhältnis, ein Maß dafür, wie gut die Antenne zu den
  50 Ω passt. 1 ist perfekt, bei 2 laufen 11 % der Leistung zurück, bei 3 sind
  es 25 %.
- **Laufzeit:** wie lange ein Signal durch ein Filter braucht. Ist sie für alle
  Frequenzen gleich, kommt es verzögert an, aber unverzerrt.
- **SDR:** Software Defined Radio. Filter, Demodulation und Modulation rechnet
  ein Prozessor, die Hardware setzt nur um und wandelt.
- **CW und FT8:** Betriebsarten. CW ist Morsetelegrafie, FT8 eine digitale
  Betriebsart über den Rechner. Beide senden mit konstanter Amplitude, also mit
  voller Leistung, solange gesendet wird. Deshalb zählen sie bei Strom und
  Wärme.
- **OSW:** kurz für OpenShortWave, so steht es in den Diagrammen.

## Update vom 07.12.2026
{: .update #update-2026-12-07}

Beim Bestellen fielen zwei Bauteile auf, die es nicht mehr gibt:

- **Relaistreiber:** TI hat den ULN2803A im 18-poligen Gehäuse abgekündigt,
  sein Nachfolger braucht 20 Pins. Der TBD62083A von Toshiba passt dagegen auf
  denselben Footprint, und der Tausch repariert nebenbei etwas: Der Darlington
  im ULN2803A verliert 0,8 bis 1 V, an den Relaisspulen blieben typisch 4,2 V,
  im ungünstigsten Fall 3,8 V. Die Relais brauchen aber 4,0 V, um sicher
  anzuziehen. Der DMOS-Schalter im TBD62083A verliert nur etwa 0,2 V, die
  Spulen bekommen 4,6 V oder mehr. Dafür braucht er acht Pull-downs mit
  10 kΩ, sonst lägen seine Eingänge nach dem Einschalten im undefinierten
  Bereich.
- **Analogschalter:** Auch der SN74CBT3253 im Tayloe-Detektor ist
  abgekündigt. Der SN74CBT3253C ist pingleich, hat aber 4 pF mehr am Eingang.
  Das kostet auf 10 m am oberen Bandende 0,02 dB, auf den anderen Bändern
  nichts.

Der Si5351 ist knapp, aber zu haben. Er bleibt genau der Si5351A-B-GTR, ein
Nachbau wie der MS5351M wäre nur die Notlösung. Beim Rest kommt es auf die
Endungen der Teilenummern an, und die Relais kommen mit bis zu 32 Wochen
Lieferzeit zuerst in den Warenkorb. Schaltplan, Platine und Stückliste auf
GitHub sind angepasst, die Bestellhinweise stehen in der
[Hardware-Doku](https://github.com/TechnikWeber/OpenShortWave/blob/devboard-v0.1/hardware/README.md#bill-of-materials)
(englisch).

## Update vom 08.12.2026
{: .update #update-2026-12-08}

Würth hat mir die Datenblätter seiner drei TCXOs mit 25 MHz geschickt. Alle
drei kommen von IQD und haben dieselben Daten, nur die Größe unterscheidet
sich:

- **2,0 × 1,6 mm** (IQXT-602, Würth 830410004801): bleibt die erste Wahl.
- **3,2 × 2,5 mm** (IQXT-604, Würth 830410011101): hat jetzt eine Teilenummer
  und kommt auf den zweiten, unbestückten Footprint. Seine Anschlüsse liegen
  ganz auf dessen Lötflächen. So tragen beide Footprints ein Würth-Teil, und
  ich kann die beiden vergleichen.
- **2,5 × 2,0 mm** (IQXT-601): ab Lager zu haben, aber ohne Footprint auf der
  Platine.

Muster der beiden ersten sind angefragt, beide warten noch auf Ware. Bis dahin
passt der Epson.

Beim Phasenrauschen nennen die Datenblätter jetzt Werte, aber als Höchstwerte:
−135 dBc/Hz bei 1 kHz Abstand. Die −142 dBc/Hz des Epson sind typische Werte,
direkt vergleichen lässt sich das nicht; Würth schaut nach Messwerten. Selbst
mit dem Höchstwert bliebe der Beitrag des TCXO auf 10 m bei etwa −134 dBc/Hz.

Dazu eine kleine Änderung: Der TCXO speist den Si5351 jetzt über 100 nF statt
10 nF, wie in der Beispielschaltung im Datenblatt des Si5351 und wie Würth es
empfiehlt. Bei 25 MHz wären beide gegangen. Die Datenblätter liegen im
[Repository](https://github.com/TechnikWeber/OpenShortWave/tree/main/hardware/datasheets),
Schaltplan und Stückliste sind angepasst.

Für den ersten Test auf 20 und 10 m lasse ich außerdem alles weg, was er nicht
braucht: den Anschluss für eine externe Endstufe (Cinch- und Zubehörbuchse),
Lautsprecherverstärker und Display-Beschaltung samt ihrer Versorgung und den
Hybrid-Pfad. Gehört wird mit Kopfhörer, angezeigt auf dem OLED. Den Hybrid
bestücke ich nur, wenn der Si5351 die Phase nicht gut genug liefert; das zeigt
der Schnelltest. So sind 248 statt 326 Bauteile zu löten. Bestellt wird
trotzdem gleich alles für die volle Bestückung. Was wann dazukommt, steht in den
[Bestückungsoptionen](https://github.com/TechnikWeber/OpenShortWave/blob/devboard-v0.1/hardware/BUILD-OPTIONS.md#first-build)
(englisch).

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/04-platine-3d-erster-test.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/04-platine-3d-erster-test.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben, bestückt für den ersten Test: 20 und 10 m mit Relais und Ringkernen; der Hybrid-Bereich links, die Zubehörbuchse an der Rückkante sowie Display-Anschluss und Lautsprecherverstärker rechts unten nur als leere Pads">
  </a>
  <figcaption>Bestückt für den ersten Test: 248 Bauteile.</figcaption>
</figure>

### Ein Tuner darunter
{: #tuner}

Lohnt sich bei 5 W ein automatischer Tuner wie der ATU-100 von N7DDC? Bei
dieser Endstufe ja. Die Firmware nimmt die Leistung zurück, sobald das SWR
steigt, damit am Drain höchstens 54 V anliegen: Volle 5 W gibt es nur bis
SWR 2,0 auf 80 m, 1,8 auf 20 m, 1,4 auf 10 m und 1,3 auf 40 m, über SWR 3 nur
noch etwa 1 W. Dort holt ein Tuner mehr als 6 dB zurück, fast so viel, wie die
PA25 dazulegt. Und portabel hängt oft ein Draht dran, der auf keinem Band
50 Ω hat.

Der Tuner wird die dritte Etage: oben das Funkgerät, darunter die PA25, ganz
unten der Tuner. Jedes Modul geht auch allein unter das Gerät.

- **Schaltung:** ein L-Glied aus Spulen und Kondensatoren in Stufen, jede über
  ein Relais geschaltet, wie beim ATU-100. Ausgelegt für 25 W, damit derselbe
  Tuner auch unter der PA25 arbeitet. Bistabile Relais wie in seiner
  QRP-Version ATU-10 halten ihre Stellung ohne Strom.
- **Abstimmen:** Einen eigenen Prozessor und eine eigene SWR-Brücke braucht der
  Tuner nicht. Das Funkgerät stimmt mit etwa 1 W ab und misst mit seinem
  Richtkoppler, die PA25 bleibt dabei auf Durchgang. Zwischen zwei Schritten
  fährt die Hüllkurve auf null, damit die Relais nicht unter HF schalten. Die
  Einstellung merkt sich das Funkgerät je Band.
- **Anschlüsse:** Beide Module haben den HF-Eingang unter der BNC-Buchse des
  Funkgeräts und den Ausgang gleich daneben. So passt ein kurzes BNC-Kabel für
  jede Verbindung, und die Antenne kommt immer an dieselbe Stelle des untersten
  Moduls. I²C und 5 V kommen von der Zubehörbuchse; unter der PA25 reicht sie
  I²C durch und liefert die 5 V selbst.

Ein Tuner am Gerät passt die Leitung an, nicht die Antenne: Die Verluste im
Koax bei hohem SWR bleiben. Bei 10 m RG-58 und SWR 10 sind das 1 dB (80 m) bis
2 dB (10 m) zusätzlich. An der Platine v0.1 ändert sich nichts. Das Konzept
steht in der [Architektur](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/01-architecture.md#52-antenna-tuner)
(englisch).

### Nachgerechnet
{: #tuner-gerechnet}

Reicht die Zubehörbuchse, um den Tuner zu versorgen? Und was bringt er bei 5 W
wirklich? Beides habe ich gleich durchgerechnet, mit den Grenzen der Endstufe
aus der Simulation.

**Was er bringt.** Ohne Tuner nimmt die Firmware die Leistung zurück, sobald
das SWR steigt. Mit Tuner sieht die Endstufe 50 Ω und gibt volle Leistung, der
Tuner selbst verliert 0,1 bis 0,8 dB:

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Leistung an der Antenne auf 20 Meter über dem SWR von 1 bis 10, logarithmisch. Ohne Tuner fällt sie von 5,17 Watt an 50 Ohm auf 2,81 Watt bei SWR 2 und 1,68 Watt bei SWR 3, darüber setzt die Firmware etwa 1 Watt. Mit Tuner bleiben 5,08 Watt an 50 Ohm, 4,90 Watt bei SWR 3 und 4,44 Watt bei SWR 10.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2"/>
        <circle cx="21.0" cy="12.0" r="4.0" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <text x="38.0" y="16.0">ohne Tuner</text>
        <line x1="122.0" y1="12.0" x2="144.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="150.0" y="16.0">ohne Tuner über SWR 3: etwa 1 W</text>
        <line x1="372.0" y1="12.0" x2="394.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <circle cx="383.0" cy="12.0" r="4.0" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="400.0" y="16.0">mit Tuner</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Leistung an der Antenne in W, 20 m</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="227.0" x2="560.0" y2="227.0" stroke="#e8e5e0"/>
        <text x="45.0" y="231.0" text-anchor="end">1</text>
        <line x1="52.0" y1="192.0" x2="560.0" y2="192.0" stroke="#e8e5e0"/>
        <text x="45.0" y="196.0" text-anchor="end">2</text>
        <line x1="52.0" y1="157.0" x2="560.0" y2="157.0" stroke="#e8e5e0"/>
        <text x="45.0" y="161.0" text-anchor="end">3</text>
        <line x1="52.0" y1="122.0" x2="560.0" y2="122.0" stroke="#e8e5e0"/>
        <text x="45.0" y="126.0" text-anchor="end">4</text>
        <line x1="52.0" y1="87.0" x2="560.0" y2="87.0" stroke="#e8e5e0"/>
        <text x="45.0" y="91.0" text-anchor="end">5</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">6</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="141.5" y1="52.0" x2="141.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="204.9" y1="52.0" x2="204.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="294.4" y1="52.0" x2="294.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="407.1" y1="52.0" x2="407.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <path d="M52.0 81.0L101.2 109.4L141.5 130.8L204.9 163.6L294.4 203.2" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M294.4 227.0L560.0 227.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <circle cx="52.0" cy="81.0" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="101.2" cy="109.4" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="141.5" cy="130.8" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="204.9" cy="163.6" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <circle cx="294.4" cy="203.2" r="4.2" fill="#8a8a85" stroke="#fff" stroke-width="1.5"/>
        <path d="M52.0 84.2L101.2 85.2L141.5 85.6L204.9 87.3L294.4 90.5L357.8 93.3L447.3 100.0L560.0 106.6" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <circle cx="52.0" cy="84.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="101.2" cy="85.2" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="141.5" cy="85.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="204.9" cy="87.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="294.4" cy="90.5" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="357.8" cy="93.3" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="447.3" cy="100.0" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <circle cx="560.0" cy="106.6" r="4.2" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="204.9" y="75.3" text-anchor="middle" font-size="11" fill="#b3541e">+2,5 dB</text>
        <text x="294.4" y="78.5" text-anchor="middle" font-size="11" fill="#b3541e">+4,6 dB</text>
        <text x="556.0" y="94.6" text-anchor="end" font-size="11" fill="#b3541e">+6,5 dB</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">1</text>
        <line x1="141.5" y1="262.0" x2="141.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="141.5" y="279.0" text-anchor="middle">1,5</text>
        <line x1="204.9" y1="262.0" x2="204.9" y2="266.0" stroke="#b8b5ae"/>
        <text x="204.9" y="279.0" text-anchor="middle">2</text>
        <line x1="294.4" y1="262.0" x2="294.4" y2="266.0" stroke="#b8b5ae"/>
        <text x="294.4" y="279.0" text-anchor="middle">3</text>
        <line x1="407.1" y1="262.0" x2="407.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="407.1" y="279.0" text-anchor="middle">5</text>
        <line x1="560.0" y1="262.0" x2="560.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="560.0" y="279.0" text-anchor="middle">10</text>
        <text x="306.0" y="298.0" text-anchor="middle">SWR der Antenne</text>
      </g>
    </svg>
  </div>
  <figcaption>Leistung an der Antenne auf 20 m; die anderen Bänder sehen ähnlich aus.</figcaption>
</figure>

Bei SWR 2 kommen 2 bis 3 dB mehr an der Antenne an, bei SWR 3 4 bis 5 dB,
darüber mehr als 6 dB. Lange Träger wie FT8 profitieren genauso, dort greift
ohne Tuner zusätzlich die Wärmegrenze.

**Welche Werte.** Der ATU-100 stuft seine Spulen und Kondensatoren etwa um den
Faktor 2,2 statt 2. Das lässt Lücken: Die fünf kleinsten Spulen ergeben
zusammen 1,82 µH, die nächste hat 2,2 µH. Eine Last, die einen Wert
dazwischen braucht, bekommt er nicht auf SWR 1,3. Und seine 8,5 µH reichen auf
80 m nur bis etwa 930 Ω, ein endgespeister Draht hat 2 bis 4 kΩ. Binär
gestufte Werte, jeder doppelt so groß wie der vorige, haben keine Lücken: neun
Spulen von 0,035 bis 8,96 µH und neun Kondensatoren von 5 bis 1280 pF, mit dem
Seitenrelais 19 Relais statt 15.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 296" role="img"
         aria-label="Balkendiagramm: ohmsche Lasten von 1 Ohm bis 10 Kiloohm, logarithmisch, die der Tuner auf SWR 1,3 bringt, je Band mit den Werten des ATU-100 und mit binären Stufen. 80 Meter ATU-100: 6,3 Ohm bis 933 Ohm; 80 Meter binär: 3,1 Ohm bis 4,9 Kiloohm; 40 Meter ATU-100: 1,8 Ohm bis 912 Ohm, 977 Ohm bis 4,3 Kiloohm; 40 Meter binär: 1 Ohm bis 10 Kiloohm; 20 Meter ATU-100: 1 Ohm bis 2 Ohm, 2,6 Ohm bis 10 Ohm, 11 Ohm bis 720 Ohm, 1,1 Kiloohm bis 3,3 Kiloohm, 5 Kiloohm bis 7,8 Kiloohm; 20 Meter binär: 1 Ohm bis 10 Kiloohm; 10 Meter ATU-100: 1,8 Ohm bis 4 Ohm, 6,1 Ohm bis 9 Ohm, 9,4 Ohm bis 716 Ohm, 1,1 Kiloohm bis 1,9 Kiloohm; 10 Meter binär: 3,4 Ohm bis 4,7 Kiloohm. Der Bereich endgespeister Drähte von 2 bis 4 Kiloohm ist hinterlegt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="10.0" y="6.0" width="14" height="11" rx="2" fill="#8a8a85"/>
        <text x="30.0" y="16.0">Werte des ATU-100</text>
        <rect x="170.0" y="6.0" width="14" height="11" rx="2" fill="#b3541e"/>
        <text x="190.0" y="16.0">binäre Stufen</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Ohmsche Lasten, die der Tuner auf SWR 1,3 bringt</text>
        <rect x="474.4" y="72.0" width="36.9" height="196.0" fill="#f1ede6"/>
        <text x="492.8" y="68.0" text-anchor="middle" font-size="11">endgespeist</text>
        <line x1="70.0" y1="72.0" x2="70.0" y2="268.0" stroke="#e8e5e0"/>
        <line x1="192.5" y1="72.0" x2="192.5" y2="268.0" stroke="#e8e5e0"/>
        <line x1="315.0" y1="72.0" x2="315.0" y2="268.0" stroke="#e8e5e0"/>
        <line x1="437.5" y1="72.0" x2="437.5" y2="268.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="72.0" x2="560.0" y2="268.0" stroke="#e8e5e0"/>
        <line x1="278.1" y1="72.0" x2="278.1" y2="268.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="2 3"/>
        <text x="278.1" y="68.0" text-anchor="middle" font-size="11">50 Ω</text>
        <text x="10.0" y="98.0">80 m</text>
        <rect x="167.9" y="84.0" width="265.9" height="12" rx="2" fill="#8a8a85"/>
        <rect x="130.2" y="99.0" width="391.8" height="12" rx="2" fill="#b3541e"/>
        <text x="10.0" y="144.0">40 m</text>
        <rect x="101.3" y="130.0" width="331.3" height="12" rx="2" fill="#8a8a85"/>
        <rect x="436.3" y="130.0" width="78.4" height="12" rx="2" fill="#8a8a85"/>
        <rect x="70.0" y="145.0" width="490.0" height="12" rx="2" fill="#b3541e"/>
        <text x="10.0" y="190.0">20 m</text>
        <rect x="70.0" y="176.0" width="36.9" height="12" rx="2" fill="#8a8a85"/>
        <rect x="120.8" y="176.0" width="71.7" height="12" rx="2" fill="#8a8a85"/>
        <rect x="197.1" y="176.0" width="222.9" height="12" rx="2" fill="#8a8a85"/>
        <rect x="442.1" y="176.0" width="58.2" height="12" rx="2" fill="#8a8a85"/>
        <rect x="522.6" y="176.0" width="24.2" height="12" rx="2" fill="#8a8a85"/>
        <rect x="70.0" y="191.0" width="490.0" height="12" rx="2" fill="#b3541e"/>
        <text x="10.0" y="236.0">10 m</text>
        <rect x="101.3" y="222.0" width="42.5" height="12" rx="2" fill="#8a8a85"/>
        <rect x="166.2" y="222.0" width="20.7" height="12" rx="2" fill="#8a8a85"/>
        <rect x="189.2" y="222.0" width="230.5" height="12" rx="2" fill="#8a8a85"/>
        <rect x="440.3" y="222.0" width="31.2" height="12" rx="2" fill="#8a8a85"/>
        <rect x="135.1" y="237.0" width="384.8" height="12" rx="2" fill="#b3541e"/>
        <line x1="70.0" y1="268.0" x2="560.0" y2="268.0" stroke="#b8b5ae"/>
        <line x1="70.0" y1="268.0" x2="70.0" y2="272.0" stroke="#b8b5ae"/>
        <text x="70.0" y="285.0" text-anchor="middle">1 Ω</text>
        <line x1="192.5" y1="268.0" x2="192.5" y2="272.0" stroke="#b8b5ae"/>
        <text x="192.5" y="285.0" text-anchor="middle">10 Ω</text>
        <line x1="315.0" y1="268.0" x2="315.0" y2="272.0" stroke="#b8b5ae"/>
        <text x="315.0" y="285.0" text-anchor="middle">100 Ω</text>
        <line x1="437.5" y1="268.0" x2="437.5" y2="272.0" stroke="#b8b5ae"/>
        <text x="437.5" y="285.0" text-anchor="middle">1 kΩ</text>
        <line x1="560.0" y1="268.0" x2="560.0" y2="272.0" stroke="#b8b5ae"/>
        <text x="560.0" y="285.0" text-anchor="middle">10 kΩ</text>
      </g>
    </svg>
  </div>
  <figcaption>Ohmsche Lasten, die der Tuner auf SWR 1,3 bringt; die Werte des ATU-100 lassen Lücken.</figcaption>
</figure>

Innerhalb von SWR 10 bringt der Tuner damit auf 80 und 40 m jede Last auf
SWR 1,3, auf 20 m 99,7 % und auf 10 m 94,5 %; mit den Werten des ATU-100 sind es
88 bis 98 %. Auf 10 m stören die Relais selbst: Neun geschlossene Kontakte in
Reihe sind schon fast 0,1 µH.

**Belastung.** Unter der PA25 muss derselbe Tuner 25 W aushalten:

| | 5 W | 25 W |
|---|---|---|
| Strom durch ein Relais, bis SWR 10 | 1,1 A | 2,4 A |
| Spannung über einem offenen Kontakt, bis SWR 10 | 79 V Spitze | 177 V Spitze |
| dasselbe am endgespeisten Draht mit 2,5 kΩ | 152 V Spitze | 341 V Spitze |
| Verlust, bis SWR 10 | höchstens 0,8 W | höchstens 4,2 W |

Das schafft ein kleines Signalrelais wie das TE IM42C, wenn beide Kontakte
parallel liegen: 2 A je Kontakt, 1500 V eff. über offene Kontakte und
höchstens 1 pF. Unter HF schalten die Relais nie, das Gerät fährt dafür die
Hüllkurve auf null.

**Reicht die Zubehörbuchse?** Ja. Bistabile Relais ziehen nur Strom, während
sie umschalten, je 10 ms und eins nach dem anderen. Ein Abstimmen braucht etwa
190 solcher Pulse und dauert rund 3 s, eine gespeicherte Einstellung steht in
0,2 s.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 196" role="img"
         aria-label="Balkendiagramm: Strom aus der Zubehörbuchse, während der Tuner abstimmt. Mit bistabilen Relais TE IM42 24 Milliampere je Puls, mit Panasonic TQ2-L2 40 Milliampere, mit monostabilen Relais 532 Milliampere, solange eine Einstellung steht; dieser Balken ist abgeschnitten. Grenzen: dauerhaft 50 Milliampere wegen des Spannungsreglers, die Polyfuse hält 70 Milliampere bei 50 Grad und 100 Milliampere bei 23 Grad.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#333" stroke-width="1.6"/>
        <text x="38.0" y="16.0">dauerhaft 50 mA (U101)</text>
        <line x1="196.0" y1="12.0" x2="218.0" y2="12.0" stroke="#333" stroke-width="1.4" stroke-dasharray="2 3"/>
        <text x="224.0" y="16.0">F901 hält 70 mA bei 50 °C</text>
        <line x1="396.0" y1="12.0" x2="418.0" y2="12.0" stroke="#333" stroke-width="1.4" stroke-dasharray="6 3"/>
        <text x="424.0" y="16.0">100 mA bei 23 °C</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Strom aus der Zubehörbuchse beim Abstimmen in mA</text>
        <line x1="190.0" y1="54.0" x2="190.0" y2="168.0" stroke="#e8e5e0"/>
        <line x1="234.3" y1="54.0" x2="234.3" y2="168.0" stroke="#e8e5e0"/>
        <line x1="278.6" y1="54.0" x2="278.6" y2="168.0" stroke="#e8e5e0"/>
        <line x1="322.9" y1="54.0" x2="322.9" y2="168.0" stroke="#e8e5e0"/>
        <line x1="367.1" y1="54.0" x2="367.1" y2="168.0" stroke="#e8e5e0"/>
        <line x1="411.4" y1="54.0" x2="411.4" y2="168.0" stroke="#e8e5e0"/>
        <line x1="455.7" y1="54.0" x2="455.7" y2="168.0" stroke="#e8e5e0"/>
        <line x1="500.0" y1="54.0" x2="500.0" y2="168.0" stroke="#e8e5e0"/>
        <line x1="300.7" y1="54.0" x2="300.7" y2="168.0" stroke="#333" stroke-width="1.6"/>
        <line x1="345.0" y1="54.0" x2="345.0" y2="168.0" stroke="#333" stroke-width="1.4" stroke-dasharray="2 3"/>
        <line x1="411.4" y1="54.0" x2="411.4" y2="168.0" stroke="#333" stroke-width="1.4" stroke-dasharray="6 3"/>
        <text x="10.0" y="74.0">bistabil, TE IM42</text>
        <path d="M190.0 63.0H240.4Q243.4 63.0 243.4 66.0V74.0Q243.4 77.0 240.4 77.0H190.0Z" fill="#b3541e"/>
        <text x="248.4" y="74.0" font-size="11" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke">24 mA</text>
        <text x="10.0" y="110.0">bistabil, TQ2-L2</text>
        <path d="M190.0 99.0H275.8Q278.8 99.0 278.8 102.0V110.0Q278.8 113.0 275.8 113.0H190.0Z" fill="#b3541e"/>
        <text x="283.8" y="110.0" font-size="11" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke">40 mA</text>
        <text x="10.0" y="146.0">monostabil, 19 Relais</text>
        <path d="M190.0 135.0H519.0Q522.0 135.0 522.0 138.0V146.0Q522.0 149.0 519.0 149.0H190.0Z" fill="#8a8a85"/>
        <path d="M506.0 151.0L511.0 151.0L517.0 133.0L512.0 133.0Z" fill="#fff"/>
        <text x="527.0" y="146.0" font-size="11" stroke="#fff" stroke-width="4" stroke-linejoin="round" paint-order="stroke">532 mA</text>
        <line x1="190.0" y1="168.0" x2="500.0" y2="168.0" stroke="#b8b5ae"/>
        <line x1="190.0" y1="168.0" x2="190.0" y2="172.0" stroke="#b8b5ae"/>
        <text x="190.0" y="185.0" text-anchor="middle">0</text>
        <line x1="234.3" y1="168.0" x2="234.3" y2="172.0" stroke="#b8b5ae"/>
        <text x="234.3" y="185.0" text-anchor="middle">20</text>
        <line x1="278.6" y1="168.0" x2="278.6" y2="172.0" stroke="#b8b5ae"/>
        <text x="278.6" y="185.0" text-anchor="middle">40</text>
        <line x1="322.9" y1="168.0" x2="322.9" y2="172.0" stroke="#b8b5ae"/>
        <text x="322.9" y="185.0" text-anchor="middle">60</text>
        <line x1="367.1" y1="168.0" x2="367.1" y2="172.0" stroke="#b8b5ae"/>
        <text x="367.1" y="185.0" text-anchor="middle">80</text>
        <line x1="411.4" y1="168.0" x2="411.4" y2="172.0" stroke="#b8b5ae"/>
        <text x="411.4" y="185.0" text-anchor="middle">100</text>
        <line x1="455.7" y1="168.0" x2="455.7" y2="172.0" stroke="#b8b5ae"/>
        <text x="455.7" y="185.0" text-anchor="middle">120</text>
        <line x1="500.0" y1="168.0" x2="500.0" y2="172.0" stroke="#b8b5ae"/>
        <text x="500.0" y="185.0" text-anchor="middle">140</text>
      </g>
    </svg>
  </div>
  <figcaption>Strom aus der Zubehörbuchse: bistabile Relais je 10 ms, monostabile dauerhaft.</figcaption>
</figure>

Mit 24 mA je Puls (IM42) oder 40 mA (Panasonic TQ2-L2 mit zwei Spulen) bleibt
der Tuner unter den 70 mA, die die Polyfuse F901 bei 50 °C hält, und unter den
50 mA, die U101 dauerhaft abgeben soll. Der 5-V-Regler setzt für die paar
Sekunden 0,2 bis 0,35 W mehr um, danach zieht der Tuner nichts mehr.
Monostabile Relais bräuchten bis 0,53 A, solange eine Einstellung steht; das
ginge nicht. Unter der PA25 versorgt die PA25 den Tuner mit, sie hat ohnehin
eine eigene Versorgung.

Skript, Smith-Diagramme und alle Tabellen stehen in
[sim/tuner](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/tuner)
(englisch).

## Update vom 09.12.2026
{: .update #update-2026-12-09}

**Hackaday hat über OpenShortWave geschrieben:** Jenny List stellt das Projekt
in [An SSB Transceiver Using Polar Modulation](https://hackaday.com/2026/12/08/an-ssb-transceiver-using-polar-modulation/) vor, Fazit: „perhaps one
to watch“. Darüber freue ich mich sehr, gebaut ist ja noch nichts. Leser haben
in den Kommentaren auf weitere Vorarbeiten hingewiesen, etwa Karl Meinzers
HELAPS für den Transponder von AO-7; sie stehen jetzt mit Kahn und Hans
Summers im README. Wer heute schon ein funktionierendes Polar-Gerät will, ist
mit dem QMX von QRP Labs gut bedient.

### Sechs Befestigungslöcher
{: #befestigungsloecher}

Drehgeber und Taster drückt man von oben, durch den Gehäusedeckel. Hält nur
je ein Abstandsbolzen in den vier Ecken die Platine, gibt sie unter dem
Drehgeber spürbar nach. Gerechnet habe ich das als Platte aus FR4, 1,6 mm,
gehalten an den Löchern, mit 10 N auf dem Drehgeber und 5 N auf einem Taster:

| Durchbiegung am Drehgeber, 10 N | Schrauben fest | Schrauben lose |
|---|---|---|
| vier Ecklöcher | 1,2 mm | 3,0 mm |
| + H5 in der Mitte | 0,52 mm | 1,0 mm |
| + H6 vor dem Drehgeber | 0,007 mm | 0,04 mm |

Die Platine hat deshalb jetzt sechs Löcher: H5 bei 112,5 / 50 mm auf einer
freien Fläche zwischen Synthesizer und Relaistreiber, H6 bei 135,5 / 116 mm,
4 mm vor der Vorderkante wie die Ecklöcher. Kein Bauteil musste dafür weichen.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/05-platine-3d-sechs-loecher.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/05-platine-3d-sechs-loecher.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben mit sechs Befestigungslöchern: vier in den Ecken, H5 in der Mitte zwischen Synthesizer und Relaistreiber, H6 an der Vorderkante direkt vor dem Drehgeber">
  </a>
  <figcaption>Sechs Löcher: H5 in der Mitte, H6 vor dem Drehgeber.</figcaption>
</figure>

Die PA25 und der Tuner bekommen dieselben sechs Löcher an denselben Stellen,
die Abstandsbolzen gehen als Säulen bis zum Gehäuseboden. Mit H6 bleiben auch
die Taster unter 0,11 mm. Skript und Abbildungen stehen in
[sim/mech](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/mech)
(englisch).

## Update vom 10.12.2026
{: .update #update-2026-12-10}

Aus der Entwicklungsplatine wird das Gerät: **OSW v0.2**. Statt erst 20 und
10 m zu bestücken, baue ich gleich alles für die vier Bänder, und was nur zum
Ausprobieren da war, fliegt raus:

- **Nur noch polar.** Der Hybrid-Pfad ist weg, die Endstufe bekommt die Phase
  direkt vom Si5351. Ist der Si5351 in echt schlechter als gerechnet, liegt die
  Entwicklungsplatine mit Hybrid als
  [devboard-v0.1](https://github.com/TechnikWeber/OpenShortWave/tree/devboard-v0.1) auf GitHub.
- **Ton aus dem Codec.** Kopfhörer und Lautsprecher hängen am DAC des Codecs
  statt an einem PWM-Pin des Pico.
- **Ein Schaltregler, der zwischen die Bänder taktet.** Lautsprecher und
  Display bekommen ihre 5 V aus einem eigenen Schaltregler. Der Pico taktet
  ihn mit 150 MHz ÷ 70 = 2,1429 MHz, damit seine Oberwellen zwischen den
  Bändern liegen. Am knappsten ist es auf 10 m: 143 kHz unter und 300 kHz über
  dem Band.
- **Ein 4″-Display mit Touch** (480 × 320, ST7796S) steckt in einer
  Buchsenleiste und steht auf Abstandsbolzen über der Platine.
- **Das eingebaute Elektretmikrofon kommt drauf,** weil ich kein Mikrofon mit
  Klinkenstecker habe. Die Frontplatte bekommt dafür ein Schallloch.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/06-platine-3d-osw-v02.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/06-platine-3d-osw-v02.jpg"
         alt="3D-Ansicht von OSW v0.2 schräg von vorn links: vorne links das 4″-Display mit roter Platine auf vier Abstandsbolzen aus Messing, an seiner linken Kante die Stiftleiste, unter ihm Elektretmikrofon und Klinkenbuchsen an der Vorderkante; an der Rückkante Stromanschluss, Zubehörbuchsen und BNC-Buchse, rechts vorne Drehgeber und zwei Taster, dahinter die Relais und die stehenden Ringkerne der Tiefpässe und Endstufen-Netzwerke">
  </a>
  <figcaption>Stand am 10. Dezember: 328 von 333 Bauteilen bestückt, das Display auf seinen Abstandsbolzen, noch ohne Leiterbahnen.</figcaption>
</figure>

### Platziert für das Display
{: #grundriss}

Das Display liegt vorne links über der Platine, darunter sitzen nur Bauteile
bis 7 mm Höhe. Der Pico sitzt direkt dahinter, der Empfänger an der
Rückkante, 95 mm vom Schaltregler entfernt. Mit getauschten Pins am Pico sind
die Displayleitungen jetzt etwa 33 statt 175 mm lang, der Bus zum Si5351 etwa
55 statt 100 mm.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/07-grundriss-osw-v02.png">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/07-grundriss-osw-v02.png"
         alt="Grundriss von OSW v0.2 mit den Baugruppen als Kästen: vorne links der gestrichelte Umriss des 4-Zoll-Displays über Frontregler, Lautsprecher, Hüllkurve, Touch, Mikrofon, Kopfhörer und Taste, dahinter der Pico; an der Rückkante Versorgung, Zubehör, Empfänger, Bandpässe, HF-Ausgang und Tiefpässe; rechts Endstufe und Endstufen-Netzwerke; ein Pfeil zeigt 95 mm vom Frontregler zum Empfänger, neun Ziffern markieren die kritischen Stellen">
  </a>
  <figcaption>Grundriss von OSW v0.2, die Ziffern markieren die kritischen Stellen des Layouts.</figcaption>
</figure>

Ein neues Skript prüft bei jedem Push auf GitHub, was die Regelprüfung von
KiCad nicht sieht: die Länge der kritischen Leitungen, den Abstand zwischen
Schaltregler und Empfänger und die Höhe jedes Bauteils unter dem Display. Zu
lang ist bisher nur der Drain-Knoten der Endstufe, 63 statt 55 mm; bei der
Feinplatzierung rücken zwei Bauteile näher heran.

### Sieben Befestigungslöcher
{: #sieben-loecher}

H5 ist unter die hintere rechte Ecke des Displays gewandert, H7 sitzt unter
der hinteren linken und ist die siebte Säule des Stapels. Drückt man mit 5 N
auf den Touch über dieser Ecke, gab die Platine dort 0,17 bis 0,37 mm nach,
jetzt nichts mehr. Am Drehgeber bleibt es bei 0,007 bis 0,04 mm. Ein achtes
Loch, H8, hält nur das Display. Die PA25 und der Tuner bekommen dieselben
sieben Löcher.

## Update vom 11.12.2026
{: .update #update-2026-12-11}

Die Frontplatte soll eben werden; ein erhöhtes Gehäuse über den Ringkernen
ist vom Tisch. Also muss das Display höher stehen als alles, was unter der
Platte bleibt:

- **Eine erhöhte Buchsenleiste und längere Bolzen.** Das Display steckt in
  einer 13,59 mm hohen Buchsenleiste von Samtec (so hohe hat Würth nicht)
  und steht auf 17 statt 11 mm langen Abstandsbolzen von Würth. Sein Glas
  liegt jetzt 3,9 mm über den höchsten Ringkernen. Sitzt das Display bündig
  in einer 2 mm starken Platte, bleiben zwischen Platte und Ringkernen 1,9 mm.
- **Niedrige Klemmen.** Die grünen Schraubklemmen für Strom, Zubehör und
  Lautsprecher waren bis 18 mm hoch; die neuen, wieder von Würth, sind 8,5 mm.
- **Drehgeber und Taster** ragen durch die Platte: der Drehgeber mit
  Achsverlängerung und Knopf, jeder Taster mit Stößel und Kappe.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/08-platine-3d-von-vorn.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/08-platine-3d-von-vorn.jpg"
         alt="3D-Ansicht der rechten Hälfte von OSW v0.2 genau von vorn, ohne Perspektive: links das Ende des Displays auf seinem Abstandsbolzen, daneben die niedrige grüne Lautsprecherklemme, der Drehgeber mit seiner Achse, die beiden Taster und Relais, rechts die gelben T68-Ringkerne der Tiefpässe; zwei gestrichelte Linien markieren die Oberkante des Displayglases bei 22,65 mm und den höchsten Ringkern bei 18,8 mm, dazwischen 3,9 mm">
  </a>
  <figcaption>OSW v0.2 genau von vorn: das Displayglas über den Ringkernen.</figcaption>
</figure>

## Update vom 14.12.2026
{: .update #update-2026-12-14}

**Das Routing läuft.** Am Wochenende sind die kritischen Wege entstanden:
Endstufe, Hüllkurve, Schaltregler, Takte, Tiefpässe, Empfänger und Display.
Jetzt kommen die Versorgungen dazu, jeweils in der vorgesehenen Breite und mit
einem eigenen Masse-Via an jedem Regler und Abblockkondensator. Offen sind nur
noch die langsamen Signale. Die Regelprüfung von KiCad und das eigene
Prüfskript sind ohne Fehler.

**Zubehörbuchse: minimalistisch.** Die Cinch-Buchse zum Tasten und die Klemme
an der Rückkante sind weg. Vorne rechts, wo bisher Platz frei war, sitzt jetzt
ein 2 × 5-Wannenstecker für ein Flachbandkabel zur Endstufe: +5 V, I²C und die
Sendeleitung TR, jede Signalader zwischen zwei Masseadern. Die HF geht weiter
über ein eigenes BNC-Kabel. TR ist ein 3,3-V-Logikpegel; eine fremde Endstufe,
die einen Kontakt nach Masse erwartet, braucht einen kleinen Adapter.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/09-platine-3d-geroutet.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/09-platine-3d-geroutet.jpg"
         alt="3D-Ansicht von OSW v0.2 von oben ohne Display, mit den ersten Leiterbahnen; vorne rechts der neue schwarze Wannenstecker der Zubehörbuchse, an der Rückkante nur noch Stromanschluss und BNC-Buchse">
  </a>
  <figcaption>Stand am 14. Dezember: kritische Wege und Versorgungen geroutet, vorne rechts der Wannenstecker.</figcaption>
</figure>

## Update vom 15.12.2026
{: .update #update-2026-12-15}

**Die Platine ist fertig geroutet.** Alle Verbindungen liegen, dazu Masse-Vias
entlang der Kante, neben den Takt- und HF-Leitungen und in den Masseflächen.
KiCads Regelprüfung meldet weder Fehler noch Warnungen, und das eigene
Prüfskript findet jeden kritischen Weg innerhalb seines Ziels.

**Durchgesehen.** Ich bin das Routing in KiCad von Hand durchgegangen und habe
an vier Leitungen nachgebessert. Beim Blick auf die Fertigung fielen 23 Vias
auf, deren Bohrung in einem SMD-Pad saß: Beim Löten liefe das Zinn ins Loch.
Sie sitzen jetzt neben ihren Pads. Nur die Wärme-Vias unter den beiden Reglern
bleiben, und eines im großen Pad der Eingangsdiode.

**Beschriftet.** Auf dem Bestückungsdruck stehen jetzt Name, Version, Bänder
und Betriebsarten, die Anschlüsse, Bedienelemente und Lötbrücken, dazu die
Polarität von Versorgung und Lautsprecher.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/10-platine-3d-fertig.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/10-platine-3d-fertig.jpg"
         alt="3D-Ansicht von OSW v0.2 von oben ohne Display, fertig geroutet: links der Pico 2, in der Mitte Codec, Synthesizer und Portexpander, rechts die Relais und die stehenden Ringkerne der Tiefpässe und Endstufen-Netzwerke, vorne Klinkenbuchsen, Drehgeber, zwei Taster und rechts der Wannenstecker der Zubehörbuchse">
  </a>
  <figcaption>Stand am 15. Dezember: fertig geroutet und beschriftet.</figcaption>
</figure>

**Die vier Lagen zum Draufschauen,** ohne KiCad: oben die Bauteilseite, darunter
die durchgehende Massefläche, dann die Lage mit den Versorgungen und unten die
Rückseite, von oben gesehen. Wer drüberschaut und etwas findet: gern als
[Issue auf GitHub](https://github.com/TechnikWeber/OpenShortWave/issues).

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/11-lagen.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/11-lagen.jpg"
         alt="Die vier Kupferlagen von OSW v0.2 nebeneinander: Lage 1 oben in Rot mit den meisten Leiterbahnen, Lage 2 als fast geschlossene grüne Massefläche mit den Bohrungen, Lage 3 in Orange mit den Versorgungsleitungen in einer Massefläche, Lage 4 unten in Blau mit weiteren Signalleitungen">
  </a>
  <figcaption>Die vier Kupferlagen; in voller Größe im <a href="https://github.com/TechnikWeber/OpenShortWave/tree/osw-v0.2#the-pcb">README von v0.2</a>.</figcaption>
</figure>

**Die Gerber-Dateien liegen bereit:** [als Zip zum Hochladen](https://github.com/TechnikWeber/OpenShortWave/releases/download/osw-v0.2/osw-v0.2-gerbers.zip), für
JLCPCB mit 4 Lagen, 1,6 mm und dem Lagenaufbau JLC04161H-7628, auf den die
Leiterbahnbreiten gerechnet sind. Gebaut und gemessen ist noch nichts: Wer eine
bestellt, baut und testet mit.

## Update vom 16.12.2026
{: .update #update-2026-12-16}

**Was die Platine kostet:** Fünf Stück kosten bei JLCPCB 41 $, dazu 12 $
Versand mit Global Standard Direct Line und 15 $ Zoll bei Lieferung nach
Deutschland, zusammen 68 $.

**Vier zu vergeben.** Bestellt habe ich noch nicht. Sofern ich bestelle,
hätte ich vier Platinen übrig. Wer eine haben möchte, meldet sich gern
[per E-Mail](/impressum/#kontakt) oder als
[Issue auf GitHub](https://github.com/TechnikWeber/OpenShortWave/issues).

## Update vom 20.12.2026
{: .update #update-2026-12-20}

Jetzt gibt es die ersten Messungen auf dem Steckbrett. Beim ersten Si5351-Modul rastete die PLL nicht ein. Mit dem Ersatzmodul konnte der Pico 2 die Phase direkt am Taktausgang CLK0 messen. Für den Zweitontest habe ich diese Phase mit der berechneten Hüllkurve kombiniert. Die Verzerrung am Antennenausgang messe ich später mit der Endstufe.

Auf 20 m sank die so ermittelte IMD3 von −50,1 dBc bei 15.600 Updates pro Sekunde auf −57,2 dBc bei 24.000. Mit einem kürzeren Testmuster waren sogar 66.250 Updates/s möglich. Bei 67.500 passte der nächste Schreibzugriff nicht mehr ins Zeitfenster.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/13-updaterate-20m.png">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/13-updaterate-20m.png" alt="Zweiton auf 20 m. Mit steigender Updaterate sinkt die aus der gemessenen Phase abgeleitete IMD3 von rund −50 auf −70 dBc. Die gestrichelte Kurve zeigt die Rechnung.">
  </a>
  <figcaption>Gleicher Zweiton bei 700 und 1.900 Hz. Je tiefer der Punkt liegt, desto schwächer sind die unerwünschten Mischprodukte.</figcaption>
</figure>

Für den Vergleich auf allen vier Bändern blieb die Rate bei **24.000 Updates/s**. Ich habe einmal nach knapp fünf Stunden ohne USB-Strom gemessen und einmal nach einem Warmlauf mit je 150 Sekunden pro Band. In beiden Fällen lagen die Mittelwerte um −57 dBc. Der größte Unterschied zwischen kalt und warm betrug 0,28 dB.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/14-zweiton-vier-baender.png">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/14-zweiton-vier-baender.png" alt="Vergleich auf 80, 40, 20 und 10 m. Blaue Kreise zeigen den Kaltstart, orange Quadrate die Messung nach dem Warmlauf. Die Mittelwerte liegen auf allen vier Bändern um −57 dBc.">
  </a>
  <figcaption>Die Punkte zeigen das Leistungsmittel, die Striche die Spannweite über acht Zeitlagen des Zweitons zwischen den Updates.</figcaption>
</figure>

Für die Platine teste ich mit 24.000 Updates/s weiter. Alle 10.000 separat kontrollierten Schreibzugriffe stimmten beim Rücklesen. Auf 40 m meldete der Chip in zwei Warmläufen bei derselben Zeitlage eine laufende Initialisierung (`SYS_INIT`). Bei der Nachmessung 50 ms später war das Bit wieder gelöscht. Der Bus lief beim Schreiben mit 2 MHz, spezifiziert sind 400 kHz. Als Nächstes will ich mir genau diese Stelle mit dem Oszilloskop ansehen. [Messprotokoll und Rohdaten](https://github.com/TechnikWeber/OpenShortWave/blob/d795591/measurements/four-band-20261220/report.md) · [Test der maximalen Rate](https://github.com/TechnikWeber/OpenShortWave/blob/d795591/measurements/rate-sweep-20261219-195511/report.md)

## Update vom 21.12.2026
{: .update #update-2026-12-21}

So sieht der Aufbau aus, mit dem die Messungen der letzten Tage entstanden sind.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/15-si5351-testaufbau.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/15-si5351-testaufbau.jpg" alt="Ein Raspberry Pi Pico 2, darunter ein lila Si5351-Modul mit 25-MHz-Quarz. Beide sind frei mit Silberdraht verbunden, die Widerstände hängen in den Drähten, rechts steckt das USB-Kabel.">
  </a>
  <figcaption>Pico 2 und Si5351-Modul, frei verdrahtet.</figcaption>
</figure>

**Die Statusmeldung ist geklärt.** `SYS_INIT` auf 40 m kam von der zweiten PLL des Si5351, die die Testfirmware nie einrichtet. Solange sie nicht eingerastet ist, setzt sie das Bit alle 9,74 ms für etwa 0,19 ms. Mit eingerichteter PLL kam die Meldung in 4.500 Abfragen kein einziges Mal. Der Bus war in Ordnung, das Oszilloskop brauche ich dafür nicht mehr. [Messprotokoll](https://github.com/TechnikWeber/OpenShortWave/blob/f09f722/measurements/sys-init-20261220/report.md)

**Vier Fehler vor der Bestellung.** Vor dem Bestellen bin ich Netzliste und Stückliste noch einmal mit den Datenblättern durchgegangen. Dabei fielen vier Fehler auf, die keine automatische Prüfung findet:

1. **Der Richtkoppler hätte nichts angezeigt.** Seinen beiden Messdioden fehlte der Gleichstromweg nach Masse: Bei 5 W wären 6 mV herausgekommen statt rund 2 V. Eine Drossel mit 100 µH schließt die Lücke.
2. **Das Sende-Empfangs-Relais passte nicht in seine Löcher.** Der Footprint gehörte zu einer Variante mit anderem Pinabstand. Jetzt hat es einen eigenen.
3. **Drei Schottky-Dioden hatten die Bestellnummer eines größeren Gehäuses.**
4. **Die Strommessung der Endstufe wäre bei 0,66 A am Anschlag gewesen.** Mit kleinerer Verstärkung reicht sie jetzt bis etwa 1,6 A.

Alle vier sind in Schaltplan und Platine behoben, die Prüfungen laufen ohne Fehler, die Gerber-Dateien sind neu. Damit ist die Platine bestellbar. [Die Änderungen im Detail](https://github.com/TechnikWeber/OpenShortWave/blob/f09f722/hardware/README.md#open-points) (englisch)

## Update vom 22.12.2026
{: .update #update-2026-12-22}

**25 W statt 5 W.** Ich bestelle nicht OSW v0.2, sondern gleich die nächste Platine: OSW v0.3 sendet mit 25 W, weiter polar und auf der Platine selbst statt in einer eigenen Endstufen-Etage. Jedes Band bekommt seine eigene Endstufe aus einem GaN-Transistor EPC2052 und einem Treiber LMG1020. GaN-Transistoren schalten schneller und mit weniger Verlust als die drei BS170 von v0.2. Die vier Endstufen sitzen unter einem gemeinsamen Kühlkörper, dessen Rippen später durch den Deckel ragen. Die Hüllkurvenstufe liefert jetzt bis 3 A, und die Platine wächst auf 275 × 150 mm.

**Gerechnet:** In der Simulation gibt die Endstufe auf 80, 40 und 20 m mindestens 25 W ab, auf 11 m und bis 29,0 MHz 25 bis 30 W, an der oberen Kante von 10 m noch 20 W, bei 82 bis 91 % Wirkungsgrad. Mit einem Dauerträger von 25 W und 40 °C Raumtemperatur wird der heißeste Transistor 118 °C warm. Reißt die Antennenleitung ab oder ist sie kurzgeschlossen, regelt die Firmware die Hüllkurve nach etwa 35 µs ab, und der Transistor erreicht höchstens 135 °C.

**Zuerst zwei Sendebänder:** Bestückt werden die Endstufen für 20 m und für 11 und 10 m; empfangen wird auf allen Bändern. Die Endstufen für 80 und 40 m sind platziert und kommen später dazu. Auch die Zubehörbuchse für Tuner oder externe Endstufe bleibt vorerst leer; sie sitzt jetzt auf der Unterseite, damit das Flachbandkabel direkt nach unten zum Tuner gehen kann. Auf 11 m sendet das Gerät nur in eine Kunstantenne, freigeschaltet über eine Lötbrücke.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/17-platine-v03-erste-bestueckung.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/17-platine-v03-erste-bestueckung.jpg"
         alt="3D-Ansicht von OSW v0.3 von oben ohne Display, platziert: links der Pico 2, in der Mitte die grauen Spulen und roten Folienkondensatoren der Hüllkurvenstufe, rechts unten der Kühlkörper über den Endstufen, darüber die Netzwerke mit einem blauen und einem gelben liegenden Ringkern und zwei leeren Plätzen, oben rechts die Relais und die stehenden Ringkerne der Tiefpässe, oben die BNC-Buchse">
  </a>
  <figcaption>Erste Bestückung von oben; die beiden leeren Kreise sind die Plätze für 80 und 40 m.</figcaption>
</figure>

**Der Kühlkörper schaut oben heraus.** Er ist 26 mm hoch, 3,4 mm höher als das Display. Das Display bleibt, wo es ist, bündig in der ebenen Frontplatte; die Rippen ragen durch einen Ausschnitt von etwa 99 × 40 mm, ohne Gitter. Schlitze in der Vorderwand direkt davor lassen kühle Raumluft in die Rippen, und die erwärmte Luft steigt oben hinaus wie in einem Kamin. So stehen die Rippen in Raumluft, wie es die Rechnung annimmt; in einem geschlossenen Gehäuse würde der Transistor rund 11 °C heißer.

**Platziert, noch nicht geroutet.** Alle Bauteile sitzen, die Prüfungen laufen ohne Fehler. Als Nächstes kommen die Leiterbahnen, zuerst die Hochfrequenzwege.

**v0.2 ist archiviert.** Die geroutete 5-W-Platine habe ich nie gebaut. Sie bleibt als [Release OSW v0.2](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-v0.2) erhalten, mit Gerber-Dateien, Stückliste, Schaltplan, Bestückungsplan und 3D-Modell. Wer sie trotzdem baut, findet [drei offene Punkte](https://github.com/TechnikWeber/OpenShortWave/blob/osw-v0.2/NEXT.md) im Archiv. Jede neue Platine bekommt ein eigenes Release.

## Update vom 23.12.2026
{: .update #update-2026-12-23}

**Geroutet.** Alle Leiterbahnen von OSW v0.3 liegen: 12,3 m auf vier Lagen und 1.370 Durchkontaktierungen, 840 davon auf Masse; sie verbinden die Masseflächen der Lagen dicht miteinander. Zuerst kamen die Hochfrequenzwege an die Reihe: die Gate-Schleifen der Endstufen, die Drains bis zu den Relais, Tiefpässe, Richtkoppler und Antennenweg; danach Hüllkurvenstufe, Takte, Versorgung und der Rest. KiCads Regelprüfung meldet keine Fehler, Platine und Schaltplan stimmen überein. Nur der Bestückungsdruck in den engen Gate-Schleifen wirft noch Warnungen.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/19-platine-v03-lagen.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/19-platine-v03-lagen.jpg"
         alt="Die vier Kupferlagen von OSW v0.3 nebeneinander: Lage 1 oben in Rot mit den meisten Bauteilanschlüssen und kurzen Leiterbahnen, Lage 2 in Grün als fast geschlossene Massefläche mit den Bohrungen, Lage 3 in Orange mit langen Versorgungsleitungen und einer winkelförmigen Aussparung unter der Ausgangsleitung der Endstufen, Lage 4 unten in Blau mit weiteren Signalleitungen und der breiten Ausgangsleitung">
  </a>
  <figcaption>Die vier Kupferlagen; jede in voller Größe im <a href="https://github.com/TechnikWeber/OpenShortWave/tree/main/hardware/osw-25w/images">Repository</a>.</figcaption>
</figure>

**Mit dem echten Kupfer nachgerechnet.** Jede Leiterbahn hat eine kleine Induktivität, und bei GaN-Transistoren, die in rund einer Nanosekunde schalten, zählt schon ein Nanohenry. Deshalb habe ich die Endstufe mit den Werten aus dem Layout neu gerechnet: 3,1 nH in der Gate-Schleife statt 1 nH und 1,1 nH zwischen Drain und den ersten Kondensatoren statt 0,3 nH. Damit das Gate unter den erlaubten 6 V bleibt, bekommen 80 und 40 m größere Gate-Widerstände, 4,7 und 3,9 Ω statt 2,7 Ω; die Spitze liegt jetzt bei 5,25 V. Bei Fehlanpassung bis SWR 3 erreicht der Drain bis zu 89 V statt 69 V, weiter unter den 100 V des Transistors. Am unteren Ende von 80 m wird der Transistor mit einem Dauerträger von 25 W bei 40 °C Raumtemperatur 122 °C warm statt 117 °C; einen langen Träger lässt die Firmware dort nur noch mit 23 W zu. Für SSB ändert sich nichts, und die Endstufe für 80 m kommt ohnehin erst später dazu. [Die Rechnung im Detail](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/pa#25-w-for-board-v03) (englisch)

**Die Firmware hat begonnen.** Eine einzige Firmware soll alles können: funken, testen, abgleichen und Fehler suchen. Was das Gerät an sich selbst prüfen kann, lässt sich auch vom PC aus über USB starten, Befehl für Befehl oder mit einem Testprogramm, das einen Bericht schreibt. Der erste Meilenstein steht: Konsole und CAT über USB, Synthesizer, Relais, Bedienelemente, Einstellungen und der Sendeschutz, dazu ein Simulator auf dem PC. Gesendet wird noch nicht. Auf dem Pico 2 des Si5351-Testaufbaus besteht die Firmware alle 26 Prüfungen; dabei fiel ein Fehler in der Anzeige des Selbsttests auf, der jetzt behoben ist. Die beiden Taster und der Druck auf den Drehgeber lassen sich frei belegen, auch mit PTT, damit das Gerät unterwegs ohne Mikrofontaste auskommt.

**Entwurf der Bedienoberfläche.** Das 4″-Display bekommt sechs Bildschirme, vom Empfang mit Spektrum und Wasserfall bis zum geführten Selbsttest. Unten liegen sechs Softkeys, groß genug für den Finger; alles geht auch mit Drehgeber und Tastern. Später zeichnet die Firmware die Bildschirme mit der Grafikbibliothek LVGL, bis dahin ist es ein Entwurf mit erfundenen Signalen.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/21-bedienoberflaeche-entwurf.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/21-bedienoberflaeche-entwurf.jpg"
         alt="Sechs Bildschirmentwürfe auf dunklem Grund: Empfang mit großer Frequenzanzeige 14.200.000, S-Meter, Spektrum und Wasserfall; Senden mit rotem Spektrum des eigenen Signals, Leistung, SWR und einem gelben Hinweis zur Leistungsbegrenzung; FT8 mit Wasserfall und einer Liste empfangener Stationen; CW mit Decoder-Text und Bildschirmtastatur; die Bandwahl mit Kacheln für 80, 40, 20, 11 und 10 m und für Rundfunk; der Selbsttest als Liste mit Häkchen und Messwerten">
  </a>
  <figcaption>Die sechs Bildschirme in echter Größe 480 × 320, hier doppelt groß; Signale und Werte sind erfunden.</figcaption>
</figure>

Im 3D-Modell sitzt der Empfangsbildschirm schon auf dem Display, und im [3D-Modell im Browser](https://technikweber.github.io/OpenShortWave/3d/) lassen sich alle sechs durchschalten.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/22-display-mit-bedienoberflaeche.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/22-display-mit-bedienoberflaeche.jpg"
         alt="Ausschnitt der 3D-Ansicht schräg von vorn links: Das 4″-Display auf seinen Abstandsbolzen zeigt den Empfangsbildschirm mit 14.200.000, Spektrum, Wasserfall und sechs Softkeys; dahinter der Pico 2, darunter die Klinkenbuchsen, rechts Drehgeber und Taster">
  </a>
  <figcaption>Der Empfangsbildschirm auf dem Display des 3D-Modells.</figcaption>
</figure>

**Der Empfangsbildschirm läuft.** Die Firmware zeichnet den ersten der sechs Bildschirme jetzt selbst: Tasten und Menüs mit LVGL, Spektrum und Wasserfall Pixel für Pixel. Ausprobieren lässt er sich schon ohne Platine, im [Simulator im Browser](https://technikweber.github.io/OpenShortWave/sim/). Dort läuft dieselbe Firmware; die Maus ist der Touchscreen, das Mausrad der Drehgeber. Ein Tipp in den Wasserfall stimmt auf das Signal ab, Ziehen verschiebt das Band. Der Empfänger hört ein erfundenes Band mit SSB, CW, FT8, Rundfunk und CB-Funk; die Rufzeichen gibt es nicht. Ton fehlt noch, er kommt mit der Signalverarbeitung.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/24-simulator-empfangsbildschirm.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/24-simulator-empfangsbildschirm.jpg"
         alt="Der Empfangsbildschirm aus dem Simulator: oben die Statuszeile mit RX, 20 m, USB und Uhrzeit, darunter groß 14.200.000 und ein S-Meter auf S9; das Spektrum zeigt zwei SSB-Stationen, eine CW-Station und einen Träger, der Wasserfall darunter ihre Spuren in Blau, Türkis und Gelb; unten sechs Tasten: BAND, MODE, FILTER, DSP, TX und MENU">
  </a>
  <figcaption>Der Empfangsbildschirm, wie die Firmware ihn zeichnet, im Simulator im Browser.</figcaption>
</figure>

**Mit Ton und allen sechs Bildschirmen.** Der Simulator spielt jetzt auch Ton: Die Firmware filtert, regelt und demoduliert SSB, CW, AM und FM selbst, genau so wie später auf dem Pico 2. Auch die übrigen fünf Bildschirme laufen: die Bandwahl mit Kacheln und einem Tastenfeld für jede Frequenz, Senden, FT8 mit einem echten Wasserfall, CW mit Bildschirmtastatur und der Selbsttest. Die Treiber für Codec, Display und Touch sind geschrieben; ob sie laufen, zeigt erst die Platine.

## Update vom 24.12.2026
{: .update #update-2026-12-24}

**Die Firmware für Version 1.0 ist geschrieben.** Seit gestern dazugekommen:

- **Senden:** Aus dem Mikrofonsignal rechnet der Pico 2 Hüllkurve und Phase. Ein PIO-Programm schreibt dem Si5351 alle 64 µs die neue Frequenz, die Hüllkurve steuert die Hüllkurvenstufe. Alle 8 µs vergleicht der Sendeschutz hin- und rücklaufende Leistung und schaltet ab, wenn zu viel zurückkommt. Dazu CW mit Keyer und aus Text, VOX, Kompressor, Equalizer und vier Sprachspeicher.
- **Ton über USB:** Am PC meldet sich das Gerät als Soundkarte; zusammen mit der CAT-Schnittstelle bedienen WSJT-X und andere Programme es vom PC aus.
- **Abgleich:** Beim Senden hört der Empfänger über einen Abgriff am Richtkoppler mit. So gleicht sich das Gerät an einer Kunstantenne selbst ab: die Spiegelunterdrückung des Empfängers, das S-Meter, Laufzeit und Verzerrung des Polarsenders. Den Quarz misst es an einem Normalfrequenzsender wie RWM. Ein geführter Selbsttest auf dem Display geht alles der Reihe nach durch.
- **Empfang:** Störaustaster, Rauschminderung, automatische Kerbe, Squelch, 16 Speicherkanäle mit Suchlauf, ein CW-Decoder und AM mit Synchrondetektor.
- **FT8 und FT4 ohne PC:** Das Gerät dekodiert beide selbst, ruft CQ oder antwortet auf einen Tipp in die Liste und führt das QSO bis zum 73. Die Verbindungen landen in einem Logbuch im Flash, als ADIF fürs Logprogramm. Im Simulator antwortet eine erfundene Station, sobald in der Konsole ein Rufzeichen gesetzt ist (`set callsign`).
- **WSPR-Bake und Antennenanalysator:** Die Bake sendet zu den geraden Minuten; der Analysator misst das SWR über ein Band, Punkt für Punkt mit 1 W.

Getestet ist das alles bisher nur am PC, mit einer nachgebildeten Platine; ob es auf der echten läuft, zeigt erst der Aufbau.

**Bedienpanel und Werkstatt im Browser.** Zwei neue Webseiten sprechen über USB mit dem Gerät (Web Serial, in Chrome oder Edge) oder mit dem Simulator. Das [Bedienpanel](https://technikweber.github.io/OpenShortWave/panel/) stimmt ab, wählt Band, Betriebsart und Filter und zeigt die Messwerte. Gesendet wird, solange die Leertaste gedrückt ist; den Ton legt die Seite auf ein Headset am PC. Die [Werkstatt](https://technikweber.github.io/OpenShortWave/workshop/) prüft das Gerät wie das Testprogramm, führt Schritt für Schritt durch den Abgleich und schreibt einen Bericht.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/25-bedienpanel-im-browser.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/25-bedienpanel-im-browser.jpg"
         alt="Das Bedienpanel im Browser auf dunklem Grund: oben die Knöpfe zum Verbinden mit dem Gerät oder dem Simulator, darunter die Anzeige mit VFO A, USB, 20 m und Filter 2,7 kHz, groß die Frequenz 14.074.000 Hz und rechts eine rote TX-Lampe; die Balken zeigen 15 W, SWR 1,00 und ALC 0 dB, das S-Meter ist beim Senden abgeblendet. Darunter Tasten für Band, Betriebsart und Filter, Einstellungen für AGC, Rauschminderung, Squelch und Lautsprecher, Frequenzeingabe, Abstimmschritt, VFO, RIT, die Leistung bis 25 W und eine große rote PTT-Taste">
  </a>
  <figcaption>Das Bedienpanel am Simulator, beim Senden.</figcaption>
</figure>

**Erster Fehler auf echter Hardware.** Auf dem Pico 2 im Testaufbau startete die Firmware alle ein, zwei Sekunden neu, sobald Windows die USB-Soundkarte einrichtete. Schuld war ein bekannter Fehler in TinyUSB, dem USB-Teil des Pico-SDK: Schaltet der PC den Mikrofonkanal aus und gleich wieder ein, bleibt ein Puffer belegt, und TinyUSB bricht ab. Ein paar Zeilen eigener Code geben ihn jetzt frei; seitdem läuft der Pico durch. Dabei fiel noch etwas auf: Windows 11 hängt an das „Mikrofon“ der Soundkarte seine Sprachaufbereitung, und ein Prüfton ist nach einer halben Sekunde weggeregelt – schlecht für FT8, das aus Dauertönen besteht. Jetzt meldet sich die Soundkarte als Line-Eingang und -Ausgang statt als Headset; daran hängt Windows nichts, und der Ton kommt in beiden Richtungen sauber an.

**Der zweite Fehler zeigte sich erst unter Last.** Der USB-Teil lief nur einmal pro Runde der Hauptschleife; dauerte eine Runde länger als eine Millisekunde, ging ein Tonpaket verloren, eine Millisekunde Stille. Jetzt bedient ihn ein eigener Interrupt, und ein Dauertest über eine Stunde in beiden Richtungen fand keine Lücke mehr.

## Update vom 25.12.2026
{: .update #update-2026-12-25}

**Erst gerechnet, dann gemessen: der Stack.** Jeder der beiden Kerne des Pico 2 legt seine Zwischenwerte auf einem
eigenen Stapel ab, dem Stack, bisher je 4 KB. Ein kleines Programm rechnet aus den Angaben des Compilers aus, wie tief
die Aufrufe im schlimmsten Fall werden: Beim Zeichnen des Displays, mit den USB-Interrupts obendrauf, reichten die
4 KB von Kern 0 nicht. Läuft der Stack über, startet das Gerät neu, auch mitten im QSO. Kern 0 bekommt jetzt beide
kleinen Speicherbänke des RP2350, 8 KB; der Stack von Kern 1 zieht in den normalen Arbeitsspeicher.

Damit es nicht bei der Rechnung bleibt, zeichnet der Pico 2 im Testaufbau jetzt alle Bildschirme, nur ohne Display.
Gemessen braucht Kern 0 beim Start 3932 Bytes, bei einem Bandwechsel 4516 und bei einem Screenshot 4744: Die alten
4 KB wären schon übergelaufen, wenn WSJT-X das Band wechselt. Mit 8 KB bleiben 3448 Bytes frei. Auch mit allen Bildschirmen kam der Ton über USB im zehnminütigen Dauertest ohne Lücke an.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/26-empfangsbildschirm-vom-pico.png">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/26-empfangsbildschirm-vom-pico.png"
         alt="Der Empfangsbildschirm der Firmware: oben RX, 20 m, USB, 2,7 kHz und AGC, groß die Frequenz 14.074.000, rechts das S-Meter auf S0; darunter das leere Spektrum von 14,060 bis 14,090 MHz und unten die Tasten Band, Mode, Filter, DSP, TX und Menü">
  </a>
  <figcaption>Vom Pico 2 im Testaufbau gezeichnet, ohne Display, per USB abgeholt.</figcaption>
</figure>

## Update vom 29.12.2026
{: .update #update-2026-12-29}

**Zwei Platinen, ein Gerät.** OpenShortWave gibt es jetzt mit 25 W und mit 5 W. Empfänger, Display, Bedienung und Firmware sind gleich, nur der Sender unterscheidet sich: Die 25-W-Platine (280 × 150 mm) hat für jedes Band eine eigene GaN-Endstufe unter einem gemeinsamen Kühlkörper, die 5-W-Platine (225 × 120 mm) drei BS170 für alle Bänder und keinen Kühlkörper. Bei der Arbeit an der großen fielen Fehler auf, die auch die alte 5-W-Platine v0.2 hatte. v0.3 behebt sie, v0.2 also bitte nicht mehr bestellen.

**Alles für den Nachbau in einem Paket:** Gerber-Dateien, Stückliste, Schaltplan, 3D-Modell und Gehäuse, für [25 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-25w-v0.3.1) und für [5 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-5w-v0.3.1). Zwei Dateien darin sind für die Bestellung bei JLCPCB: Dort kommen rund 200 Kleinteile samt den Relais auf die Platine; ICs, HF-Kondensatoren, Buchsen und Ringkerne lötet man selbst. Die Teile für ein einzelnes Gerät kosten rund 230 € (25 W) oder 195 € (5 W) ohne Mehrwertsteuer, dazu kommen die Platinen. Gebaut hat noch niemand eine, und mehrere Fachleute sind erst angefragt: also zum Mitbauen und Testen, nicht als fertiges Gerät.

**Ein Gehäuse aus dem 3D-Drucker.** Unterteil und Deckel, dazu zwei Taster und ein Drehknopf mit Mulde für den Finger. Die Öffnung fällt schräg zum Display ab, im Deckel ist Platz für einen Lautsprecher, und die Platine wird von oben ins Unterteil geschraubt. Ein Skript baut das Gehäuse aus der Platinendatei: Wandert eine Buchse, wandert ihr Ausschnitt mit. Alles druckt ohne Stützen, für kleine Drucker gibt es Unterteil und Deckel auch in Hälften. Gedruckt ist noch nichts.

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/29-gehaeuse-zerlegt.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/29-gehaeuse-zerlegt.jpg"
         alt="Das Gehäuse der 25-W-Platine in Einzelteilen übereinander: unten das dunkle Unterteil mit Schraubdomen und Lüftungsschlitzen, darüber die bestückte Platine mit Display und Kühlkörper, dann der Lautsprecher und zwei orange Taster, darüber der graue Deckel und oben die Kupplung und der schwarze Drehknopf">
  </a>
  <figcaption>Von unten: Unterteil, Platine mit Display, Lautsprecher und Taster, Deckel, Kupplung und Drehknopf.</figcaption>
</figure>

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/30-gehaeuse-innen.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/30-gehaeuse-innen.jpg"
         alt="Beschriftete Zeichnung des 25-W-Gehäuses: oben der Deckel von innen mit den Röhrchen über RESET und BOOTSEL, dem Kragen für den Lautsprecher, der Öffnung zum Display, den Löchern für das Mikrofon, der Kupplung zum Drehknopf, der Führung der Taster und dem Fenster für den Kühlkörper; darunter das Unterteil mit Schraubdomen, Ringen unter dem Display, Blöcken für die Deckelschrauben und Rasten an der Vorderkante">
  </a>
  <figcaption>Deckel von innen und Unterteil von oben, 25 W.</figcaption>
</figure>

<figure class="abb klein">
  <a href="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/28-gehaeuse-5w.jpg">
    <img src="/assets/2026-12-06-openshortwave-erst-gerechnet-dann-gebaut/28-gehaeuse-5w.jpg"
         alt="3D-Ansicht des 5-W-Geräts im grauen Gehäuse schräg von vorn links: Display, Drehknopf und Taster wie beim großen, rechts nur Lüftungsschlitze statt eines Fensters für den Kühlkörper, vorn der Schriftzug OpenShortWave 5 W">
  </a>
  <figcaption>Das 5-W-Gerät, ohne Kühlkörper.</figcaption>
</figure>

Im Browser lassen sich beide drehen und Teil für Teil ausblenden: [25 W](https://technikweber.github.io/OpenShortWave/3d/?case), [5 W](https://technikweber.github.io/OpenShortWave/3d/?board=5w&case).

**SSTV ohne PC** kann die Firmware jetzt auch: Bilder empfangen, auf dem Touchscreen bemalen, speichern und senden, bisher nur im [Simulator](https://technikweber.github.io/OpenShortWave/sim/).

## Stand und nächste Schritte
{: .update #stand}

Stand am 29. Dezember: Beide Platinen, 25 W und 5 W, sind geroutet, durchgerechnet und samt Bestelldateien und Gehäuse veröffentlicht, aber noch nicht gebaut. Im Testaufbau ist der Phasenpfad auf allen vier Bändern vermessen. Eine Firmware bedient beide; sie ist geschrieben und am PC getestet, mit Bedienpanel und Werkstatt im Browser. Ihr Grundgerüst läuft auf dem Pico 2, der Rest wartet auf die Platine.

1. **Fachleute schauen über Schaltplan und Platine,** mehrere sind angefragt.
2. **Footprints und Display prüfen:** die Platine im Maßstab 1:1 ausdrucken
   und die Teile darauflegen, auch den Kühlkörper auf seinen
   Abstandsbolzen, und das erste Displaymodul an seiner Zeichnung nachmessen,
   vor allem Stiftleiste und Löcher.
3. **Die erste Spule wickeln und nachmessen,** bevor die anderen drankommen;
   die [Wickelanleitung](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/WINDING.md) (englisch) steht.
4. **Die 25-W-Platine bestellen.** Kleinteile und Relais bestückt JLCPCB, die
   GaN-Transistoren und ihre Treiber kommen mit Heißluft dazu.
5. **Das Gehäuse drucken,** zuerst Taster, Kupplung und Drehknopf.
6. **Die Hüllkurvenstufe messen:** zuerst an einem Lastwiderstand von rund
   4 Ω (Sprungantwort, Restwelligkeit, Laufzeit, Wirkungsgrad), dann den
   Zweiton mit der Endstufe.
7. **Den Vierbandtest auf der Platine wiederholen,** mit ihrem eigenen Bus und
   Takt, bevor ich die Updaterate festlege.

Gesendet wird erst, wenn der Sendeschutz auf der Platine geprüft ist.

Später kommt der Tuner als Etage unter das Gerät; er ist schon durchgerechnet.

- [OpenShortWave auf GitHub](https://github.com/TechnikWeber/OpenShortWave) mit
  Simulation, Firmware, Hardware und Fahrplan
- [Artikel auf Hackaday](https://hackaday.com/2026/12/08/an-ssb-transceiver-using-polar-modulation/) (englisch)
- [Recherche und Konzept](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/00-research-and-concept.md),
  [Architektur](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/01-architecture.md)
  und [Bericht zur Polar-Simulation](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/02-polar-simulation.md) (englisch)
- [Simulation der Endstufe bei 25 W mit den Grenzen der Firmware](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/pa#25-w-for-board-v03),
  [der Bandfilter](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/filters),
  [des Tuners](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/tuner)
  und [der Platine unter Drehgeber und Touch](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/mech) (englisch)
- Alle Dateien für den Nachbau: [25 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-25w-v0.3.1),
  [5 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-5w-v0.3.1); Schaltplan als PDF
  ([25 W](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/osw-25w/osw.pdf),
  [5 W](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/osw-5w/osw.pdf)),
  [Vergleich der Platinen und Bestellhinweise](https://github.com/TechnikWeber/OpenShortWave/tree/main/hardware),
  [Gehäuse](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/CASE.md) (englisch)
- [Alle Rechnungen mit ihren Diagrammen](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim) und
  [alle Bilder der Platinen](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/06-pictures.md) (englisch)
- [3D-Modell beider Platinen](https://technikweber.github.io/OpenShortWave/3d/) zum Drehen im Browser; Platine, Bauteile,
  Display, Kühlkörper, die Endstufen für 80 und 40 m („Alle Bänder“), die Zubehörbuchse und das Gehäuse lassen sich
  einzeln ein- und ausblenden, auf dem Display die sechs geplanten Bildschirme durchschalten
- [Firmware von OSW v0.3](https://github.com/TechnikWeber/OpenShortWave/tree/main/firmware/osw) mit Konsole,
  Testprogramm, Abgleich und den [Bildschirmen](https://github.com/TechnikWeber/OpenShortWave/tree/main/firmware/osw#the-display) (englisch)
- [Simulator der Firmware im Browser](https://technikweber.github.io/OpenShortWave/sim/): alle sechs Bildschirme mit
  Ton, auf einem erfundenen Band, mit Konsole
- [Bedienpanel](https://technikweber.github.io/OpenShortWave/panel/) und
  [Werkstatt](https://technikweber.github.io/OpenShortWave/workshop/) im Browser, für das Gerät über USB oder den
  Simulator
- [OSW v0.2 im Archiv](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-v0.2) mit Gerber-Dateien, Stückliste, Schaltplan und 3D-Modell,
  [ihre vier Kupferlagen als Bild](https://github.com/TechnikWeber/OpenShortWave/tree/osw-v0.2#the-pcb)
  und [Bestellhinweise](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/README.md#fabrication-files) (englisch)
- [Anleitung zum Si5351-Schnelltest](https://github.com/TechnikWeber/OpenShortWave/tree/main/firmware/si5351-quicktest) (englisch)
