---
layout: beitrag
title: "OpenShortWave: Ein SSB-Transceiver, erst gerechnet, dann gebaut"
date: 2026-12-03 01:00:00 +0100
tags: [Amateurfunk, "Raspberry Pi"]
---

{% include hinweis-strom.html %}

Ich möchte einen Kurzwellen-Transceiver, den man selbst bauen, verstehen und
reparieren kann: SSB im 20-m-Band, 5 W, offene Hardware und Firmware, Bauteile,
die es noch lange gibt, und unter 50 € Material. Das Projekt heißt
**OpenShortWave**. Gebaut ist noch nichts. Es gibt eine Recherche, eine
Simulation des Senders und die Firmware für einen ersten Test auf dem
Steckbrett. Hier steht, was dabei herausgekommen ist. Neue Ergebnisse kommen
als Update.

*Update 03.12.2026: Web-Flasher für den Schnelltest, Schaltplan, simulierte Endstufe und die vorbereitete Platine – [zum Update](#update-2026-12-03).*

## Das Konzept

- **Kern:** Raspberry Pi Pico 2 (RP2350) und ein Si5351-Synthesizer, dazu
  74er-Logik, Operationsverstärker, ein 24-bit-Audio-Codec und BS170-MOSFETs.
  Ein fertiger Transceiver-Chip kommt nicht hinein.
- **Bedienung:** eigenständig mit Display, Drehknopf und Lautsprecher oder am
  Rechner über USB, mit Audio und CAT, also auch für FT8.
- **Leistung:** 5 W im Gerät; eine 25-W-Endstufe entsteht als eigenes Modul.
- **Weitere Bänder** über steckbare Bandmodule, zuerst 40 m und 10 m.
- **Lizenzen:** CERN-OHL-P für die Hardware, MIT für die Firmware, CC BY für die
  Doku. Jeder darf alles nutzen, auch kommerziell.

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
        <text x="553.0" y="200.0" text-anchor="end" font-size="11" fill="#b3541e">Koppler</text>
      </g>
    </svg>
  </div>
  <figcaption>Polar-Sender; der Empfänger misst den eigenen Sender mit.</figcaption>
</figure>

## Polar statt linear

Ein klassischer SDR-Sender erzeugt das Signal mit einem I/Q-Modulator und
verstärkt es linear. Dafür braucht er einen Kühlkörper, Übertrager und viel
HF-Verstärkung auf einer Platine. Ein **Polar-Sender** zerlegt das Signal
stattdessen in Hüllkurve und Phase. Der Si5351 liefert die Phase als
Rechtecktakt für eine Schaltendstufe, die Hüllkurve steuert deren
Versorgungsspannung. Das spart Teile und Strom. Der Haken: Sauber wird es nur
mit genauem Timing und einer Kalibrierung, für die das Gerät den eigenen
Sender über den eigenen Empfänger vermisst. Die Qualität steckt also in der
Firmware.

| Teilekosten | linear | polar | hybrid | polar + Hybrid-Option |
|---|---|---|---|---|
| Senderteil | 7–11 € | 3–5 € | 4–8 € | 5–9 € |
| ganzes 5-W-Gerät | 45–60 € | 40–55 € | 42–57 € | 43–58 € |
{: .messwerte}

Grob geschätzt zu LCSC- und JLC-Preisen bei 10 bis 50 Stück, ±30 %. Hybrid:
Die Phase kommt aus Codec, I/Q-Modulator und Begrenzer statt vom Si5351.
{: .legende}

## Ein Zweiton, zerlegt

Der Standardtest für SSB-Sender ist der Zweiton: zwei gleich laute Töne, hier
700 und 1900 Hz.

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
springt die Phase um 180°. Genau diese Sprünge sind das Problem: Der Si5351
kennt keine Phase, nur Frequenzen. Die Firmware schreibt ihm per I²C laufend
eine neue Frequenz, so gewählt, dass er beim nächsten Update die gewünschte
Phase erreicht. Aus dem Sprung wird eine Rampe über ein ganzes
Update-Intervall.

## Zwei Kniffe an der Nullstelle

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

Unten die Phase, oben der Fehler, also der Abstand zwischen gesendetem und
idealem Signal.

- **Standard:** Die Updates kommen in festem Takt, die Rampe liegt zufällig zur
  Nullstelle. Der Fehler reicht bis dorthin, wo die Hüllkurve schon wieder groß
  ist.
- **Nullsynchron:** Die Firmware sieht die Nullstelle kommen und legt zwei
  Updates symmetrisch darum.
- **Projektion:** Die Firmware weiß, welche Phase der Si5351 gerade tatsächlich
  hat, und gibt als Hüllkurve nur den Teil des Signals aus, der in diese
  Richtung zeigt.

Zusammen wird der Fehler weniger als halb so groß und fällt genau dorthin, wo
die Hüllkurve am kleinsten ist. Ob es diese Kniffe schon irgendwo gibt, habe
ich nicht geprüft.

## Was die Simulation sagt

Eine Simulation in Python bildet die ganze Kette nach: Si5351, Hüllkurve per
PWM mit LC-Filter, Endstufe mit ihren Fehlern, Vorverzerrung. Bewertet wird
wie am echten Sender: Intermodulation (IMD) im Zweiton, in dBc bezogen auf
einen der beiden Töne. Zum Vergleich dient der QMX von QRP Labs, der SSB
ebenfalls polar erzeugt, mit 12 000 Updates pro Sekunde.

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

Der Engpass ist der Weg über den Si5351: Jede Verdopplung der Update-Rate
bringt etwa 12 dB. Mit I²C nach Datenblatt (400 kHz) schafft er nur rund 8000
Updates pro Sekunde, mit 1 MHz – außerhalb des Datenblatts, aber oft so
betrieben – 16 000. Der Phasenpfad des Hybrids hat diesen Engpass nicht.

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
selbst einmisst. Stimmt es auf 10 %, holt sie fast 20 dB zurück. Ohne
Selbstkalibrierung wird Polar also nicht sauber. Dazu kommen einige
Toleranzen:

| Größe | Grenze |
|---|---|
| Laufzeit zwischen Hüllkurve und Phase | höchstens 10 µs für −60 dBc |
| Zeitfehler der I²C-Updates | höchstens 0,1 bis 0,3 µs, also Timing per PIO |
| PWM für die Hüllkurve | mittenzentriert, ab 384 kHz, LC-Tiefpass 4. Ordnung |
| PLL-Bandbreite des Si5351 | ab 30 kHz unkritisch |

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

Alles zusammen, mit angenommenen Werten für die Endstufe und einer
Laufzeitkalibrierung: OpenShortWave polar liegt rund 9 dB besser als die
QMX-Klasse, der gut kalibrierte Hybrid noch einmal 8 dB. Mit I²C nach
Datenblatt bleibt auch die eigene Firmware auf QMX-Niveau.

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
        <path d="M58.5 142.0V81.9M73.8 142.0V138.6M84.7 142.0V81.3M110.9 142.0V83.5M137.0 142.0V91.4M163.2 142.0V86.9M189.4 142.0V77.8M215.5 142.0V73.1M241.7 142.0V70.2M267.8 142.0V68.2M294.0 142.0V36.3M320.2 142.0V35.8M346.3 142.0V73.3M372.5 142.0V78.1M398.7 142.0V88.7M424.8 142.0V79.9M451.0 142.0V74.8M477.2 142.0V72.7M503.3 142.0V72.2M529.5 142.0V72.9M540.4 142.0V141.9M544.7 142.0V141.9M555.6 142.0V74.9" stroke="#333" stroke-width="1.6" fill="none"/>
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
        <path d="M54.2 290.0V288.8M58.5 290.0V238.5M62.9 290.0V289.7M84.7 290.0V239.7M110.9 290.0V241.2M137.0 290.0V243.1M163.2 290.0V245.0M189.4 290.0V246.4M211.2 290.0V288.5M215.5 290.0V245.1M237.3 290.0V288.3M239.5 290.0V286.5M241.7 290.0V241.6M243.9 290.0V288.3M246.0 290.0V286.3M256.9 290.0V288.2M259.1 290.0V284.3M263.5 290.0V279.1M265.7 290.0V278.4M267.8 290.0V240.4M270.0 290.0V276.9M272.2 290.0V274.8M274.4 290.0V282.9M276.6 290.0V276.7M278.7 290.0V279.2M280.9 290.0V278.7M283.1 290.0V274.0M285.3 290.0V268.3M287.5 290.0V270.5M289.6 290.0V256.0M291.8 290.0V249.6M294.0 290.0V184.0M296.2 290.0V248.1M298.4 290.0V253.0M300.5 290.0V265.7M302.7 290.0V262.3M304.9 290.0V266.3M307.1 290.0V268.8M309.3 290.0V266.5M311.5 290.0V262.4M313.6 290.0V265.5M315.8 290.0V253.1M318.0 290.0V248.2M320.2 290.0V184.0M322.4 290.0V249.6M324.5 290.0V256.0M326.7 290.0V270.2M328.9 290.0V268.5M331.1 290.0V274.6M333.3 290.0V278.6M335.4 290.0V278.2M337.6 290.0V276.5M339.8 290.0V284.1M342.0 290.0V274.0M344.2 290.0V275.9M346.3 290.0V229.9M348.5 290.0V280.0M350.7 290.0V279.0M352.9 290.0V288.7M355.1 290.0V285.6M357.2 290.0V289.9M361.6 290.0V289.2M363.8 290.0V288.3M368.1 290.0V283.4M370.3 290.0V284.9M372.5 290.0V232.1M374.7 290.0V289.3M376.9 290.0V287.0M394.3 290.0V285.8M396.5 290.0V288.9M398.7 290.0V233.4M420.5 290.0V289.6M422.6 290.0V290.0M424.8 290.0V234.5M446.6 290.0V289.5M451.0 290.0V235.4M472.8 290.0V287.4M477.2 290.0V236.1M499.0 290.0V288.2M503.3 290.0V236.9M525.1 290.0V288.5M529.5 290.0V237.6M551.3 290.0V284.0M555.6 290.0V238.4" stroke="#b3541e" stroke-width="1.6" fill="none"/>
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
  <figcaption>Zweiton-Spektren am Senderausgang.</figcaption>
</figure>

Die beiden hohen Linien sind die Töne, alles daneben ist Intermodulation. Der
flache Sockel unten um die Töne kommt vom verbleibenden Zeitfehler der
Updates.

## Echte Sprache ist anders

Zum Schluss lief eine echte, unbearbeitete Sprachaufnahme durch die
Simulation.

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

Unbearbeitete Sprache ist die meiste Zeit leise. Dann überwiegt der
**Durchgriff** der Endstufe: Ein kleiner Teil des Ansteuertakts kommt auch ohne
Versorgungsspannung am Ausgang an. Damit landen alle gut kalibrierten Varianten bei etwa −42 dB im
Nachbarkanal. Ohne Durchgriff kehrt die Reihenfolge zurück: QMX-Klasse −45 dB,
OpenShortWave polar −50 dB, Hybrid −54 dB. Den Durchgriff klein zu halten,
wird eine Hauptaufgabe beim Entwurf der Endstufe.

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
  <figcaption>Stromaufnahme beim Senden mit 5 W PEP an 12 V, abgeschätzt.</figcaption>
</figure>

Dafür spart Polar Strom, und zwar umso mehr, je leiser das Signal im Mittel
ist. Mit einem 50-Wh-Akku und 20 % Sendeanteil läuft das Gerät etwa 29 statt
19 Stunden.

## Entschieden

- **Polar**, mit dem Si5351 als Phasenquelle. Die Teile für den Hybrid kommen
  als Bestückungsoption auf dieselbe Platine. Hält der Si5351 nicht, was die
  Simulation verspricht, schaltet die Firmware um, ohne neue Platine.
- **Gleich eine Entwicklungsplatine** statt Steckbrett und Testplatinen:
  Empfänger, Sender und Hybrid-Option mit Trennstellen und Messpunkten. Eine
  zweite Runde ist eingeplant.

## Vorher: der Si5351-Schnelltest

Die Simulation behandelt den Si5351 als ideales Bauteil. Ob der echte Chip
16 000 Updates pro Sekunde mitmacht, muss eine Messung zeigen. Dafür reichen
ein Abend, ein Pico 2, ein Si5351-Modul und ein paar Widerstände. Ein
Oszilloskop braucht es nicht: Der Pico spielt die I²C-Updates mit festem
Timing ab und tastet gleichzeitig den Ausgang des Si5351 mit 150 Millionen
Werten pro Sekunde ab. Ein Python-Programm macht daraus die Phase und
vergleicht sie mit der Soll-Phase. Es beantwortet vier Fragen:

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
| Raspberry Pi Pico 2 mit Stiftleisten | 5–7 € |
| Si5351A-Modul, 25 oder 27 MHz, besser zwei verschiedene | je 2–6 € |
| Steckbrett und Drahtbrücken | 5–8 € |
| Widerstände 2 × 2,2 k, 2 × 4,7 k, 1 × 100 Ω | unter 1 € |
| Micro-USB-Kabel mit Datenleitungen | 3 € |
{: .messwerte}

Zusammen 15 bis 25 €, Stand Dezember 2026. Das Si5351-Modul von Adafruit kostet
etwa 11 €. Ein Empfänger ist nur zum Mithören nötig.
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
eine solche Grenze. Für Polar wäre
das kein Aus: Die Firmware kann die Zwischenstufen einrechnen.

Der Ablauf: Firmware per BOOTSEL-Taste auf den Pico kopieren, dann am Rechner:

```sh
python3 -m venv .venv
.venv/bin/pip install numpy matplotlib pyserial
.venv/bin/python tools/osw_quicktest.py
```

Nach ein paar Minuten liegt ein Bericht mit Diagrammen im Ordner
`measurements/`.

## Stand

Recherche und Simulation sind fertig, Firmware und Auswertung für den
Schnelltest geschrieben und am Rechner getestet. Auf echter Hardware lief noch
nichts. Als Nächstes bestelle ich die Teile, baue den Schnelltest auf und
messe. Die Ergebnisse kommen hier als Update.

- [OpenShortWave auf GitHub](https://github.com/TechnikWeber/OpenShortWave) mit
  Simulation, Firmware und Fahrplan
- [Forschungsbericht zur Simulation](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/02-polar-simulation.md) (englisch)
- [Anleitung zum Si5351-Schnelltest](https://github.com/TechnikWeber/OpenShortWave/tree/main/firmware/si5351-quicktest) (englisch)

## Update vom 03.12.2026
{: .update #update-2026-12-03}

Seit dem Beitrag ist einiges dazugekommen, gebaut ist aber noch nichts.

- **Web-Flasher:** Die Firmware für den Schnelltest kommt jetzt direkt aus dem
  Browser auf den Pico 2. Pico mit gedrückter BOOTSEL-Taste anstecken, den
  [Web-Flasher](https://technikweber.github.io/OpenShortWave/flash/) in Chrome
  oder Edge öffnen und das Laufwerk des Pico auswählen. Wer die Datei lieber
  selbst kopiert, findet sie im
  [Release 0.1.0](https://github.com/TechnikWeber/OpenShortWave/releases/tag/si5351-quicktest-v0.1.0).
  Ausprobiert ist beides mangels Hardware noch nicht.
- **Rückkopplung:** Ein kleiner Teil des Sendesignals gelangt immer zurück an
  den Begrenzer der Hybrid-Option. Die Simulation sagt, wie wenig es sein
  darf: Bei 5 W muss der Begrenzereingang mindestens 63 dB vom Ausgang
  entkoppelt sein, bei 25 W etwa 70 dB. Das ist eine Vorgabe fürs Layout. Mit
  dem Si5351 als Phasenquelle, der Standardbestückung, ist die Rückkopplung
  rund 35 dB weniger kritisch.
- **Schaltplan:** Die Entwicklungsplatine v0.1 ist in KiCad gezeichnet, auf
  zehn Blättern von der Stromversorgung über Empfänger, Codec und
  Hüllkurvenmodulator bis zur Endstufe. Die elektrische Regelprüfung läuft
  ohne Fehler durch. Die Werte sind erste Ansätze und noch nicht geprüft,
  bestellt wird davon noch nichts:
  [Schaltplan als PDF](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/osw-devboard/osw-devboard.pdf),
  [KiCad-Projekt](https://github.com/TechnikWeber/OpenShortWave/tree/main/hardware)
  (englisch).
- **Endstufe simuliert:** Die Klasse-E-Stufe mit drei BS170 und das
  Hüllkurvenfilter sind jetzt mit den echten Bauteilwerten gerechnet. Bei 12 V
  kommen 5,9 W bei 80 % Wirkungsgrad heraus, die Drainspannung erreicht 47 V.
  Das Filter musste ich auf die tatsächliche Last von 20 Ω nachstimmen. Die
  Intermodulation entspricht den Annahmen der Polar-Simulation, die
  Ergebnisse oben gelten also weiter
  ([Simulation](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/pa),
  englisch).
- **Platine vorbereitet:** vier Lagen, 180 × 120 mm, alle Bauteile nach
  Funktionsgruppen platziert, Leiterbahnklassen und Designregeln eingerichtet.
  Der Begrenzer sitzt am linken Rand, 137 mm von der Endstufe entfernt.
  Geroutet ist noch nichts. Worauf es dabei ankommt, steht im
  [Layout-Leitfaden](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/LAYOUT.md)
  (englisch).

<figure class="abb klein">
  <a href="/assets/2026-12-03-openshortwave-erst-gerechnet-dann-gebaut/01-platine-3d.jpg">
    <img src="/assets/2026-12-03-openshortwave-erst-gerechnet-dann-gebaut/01-platine-3d.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben: links unten der Pico 2,
              vorne drei Klinkenbuchsen und Bedienelemente, hinten rechts die
              BNC-Buchse, rechts Ringkerne und die drei Endstufentransistoren,
              links der Rahmen für das Abschirmblech des Begrenzers">
  </a>
  <figcaption>Entwicklungsplatine v0.1, platziert, noch ohne Leiterbahnen.</figcaption>
</figure>

Recherche und Architektur gibt es jetzt auch auf Englisch im Repository. Als
Nächstes route ich die Platine, baue den Schnelltest auf und gehe parallel den
Schaltplan durch.
