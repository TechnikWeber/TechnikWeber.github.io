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

*Update 04.12.2026: Vier Bänder auf einer Platine, Kopplung am Tiefpass und Wärme in der Endstufe nachgerechnet, kein Kühlkörper nötig – [zum Update](#update-2026-12-04).*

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
Recherche und Architektur gibt es jetzt auch auf Englisch im Repository.

### Die Endstufe, nachgerechnet

Die Schaltendstufe und das Filter davor sind jetzt mit den Bauteilwerten der
Platine durchgerechnet. In Klasse E arbeiten die drei BS170 als Schalter. Ein
Schwingkreis dahinter formt aus dem Rechteck wieder einen Sinus. Er ist so
abgestimmt, dass die Drainspannung genau dann bei null ankommt, wenn die
Transistoren wieder einschalten.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Drainspannung der Klasse-E-Stufe über eine HF-Periode von 70 Nanosekunden, für 4, 8 und 12 Volt Versorgung. Solange der Schalter geschlossen ist, etwa die erste Hälfte der Periode, liegt die Spannung bei null. Danach steigt sie in einem Bogen bis 15, 31 und 47 Volt und fällt wieder fast auf null, bevor der Schalter schließt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="38.0" y="16.0">4 V</text>
        <line x1="79.3" y1="12.0" x2="101.3" y2="12.0" stroke="#333" stroke-width="2"/>
        <text x="107.3" y="16.0">8 V</text>
        <line x1="148.6" y1="12.0" x2="170.6" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="176.6" y="16.0">12 V Versorgung</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Drainspannung in V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="220.0" x2="560.0" y2="220.0" stroke="#e8e5e0"/>
        <text x="45.0" y="224.0" text-anchor="end">10</text>
        <line x1="52.0" y1="178.0" x2="560.0" y2="178.0" stroke="#e8e5e0"/>
        <text x="45.0" y="182.0" text-anchor="end">20</text>
        <line x1="52.0" y1="136.0" x2="560.0" y2="136.0" stroke="#e8e5e0"/>
        <text x="45.0" y="140.0" text-anchor="end">30</text>
        <line x1="52.0" y1="94.0" x2="560.0" y2="94.0" stroke="#e8e5e0"/>
        <text x="45.0" y="98.0" text-anchor="end">40</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">50</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="124.2" y1="52.0" x2="124.2" y2="262.0" stroke="#e8e5e0"/>
        <line x1="196.3" y1="52.0" x2="196.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="268.5" y1="52.0" x2="268.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="340.6" y1="52.0" x2="340.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="412.8" y1="52.0" x2="412.8" y2="262.0" stroke="#e8e5e0"/>
        <line x1="485.0" y1="52.0" x2="485.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="557.1" y1="52.0" x2="557.1" y2="262.0" stroke="#e8e5e0"/>
        <rect x="52.0" y="52.0" width="254.1" height="210.0" fill="#f6e6da"/>
        <text x="179.0" y="66.0" text-anchor="middle" font-size="11">Schalter zu</text>
        <path d="M52.0 260.6L54.0 261.0L56.1 261.2L58.1 261.3L60.1 261.4L62.2 261.4L64.2 261.6L66.2 261.7L68.3 261.7L70.3 261.6L72.3 261.6L74.4 261.6L76.4 261.6L78.4 261.5L80.5 261.5L82.5 261.5L84.5 261.5L86.6 261.4L88.6 261.4L90.6 261.4L92.7 261.4L94.7 261.3L96.7 261.3L98.8 261.3L100.8 261.3L102.8 261.3L104.8 261.2L106.9 261.2L108.9 261.2L110.9 261.2L113.0 261.1L115.0 261.1L117.0 261.1L119.1 261.1L121.1 261.0L123.1 261.0L125.2 261.0L127.2 261.0L129.2 261.0L131.3 260.9L133.3 260.9L135.3 260.9L137.4 260.9L139.4 260.9L141.4 260.9L143.5 260.8L145.5 260.8L147.5 260.8L149.6 260.8L151.6 260.8L153.6 260.7L155.7 260.7L157.7 260.7L159.7 260.7L161.8 260.7L163.8 260.7L165.8 260.7L167.9 260.6L169.9 260.6L171.9 260.6L174.0 260.6L176.0 260.6L178.0 260.6L180.1 260.6L182.1 260.6L184.1 260.6L186.2 260.6L188.2 260.5L190.2 260.5L192.3 260.5L194.3 260.5L196.3 260.5L198.4 260.5L200.4 260.5L202.4 260.5L204.4 260.5L206.5 260.5L208.5 260.5L210.5 260.5L212.6 260.5L214.6 260.5L216.6 260.5L218.7 260.5L220.7 260.5L222.7 260.5L224.8 260.5L226.8 260.5L228.8 260.5L230.9 260.5L232.9 260.5L234.9 260.5L237.0 260.5L239.0 260.5L241.0 260.5L243.1 260.5L245.1 260.5L247.1 260.5L249.2 260.5L251.2 260.5L253.2 260.6L255.3 260.6L257.3 260.6L259.3 260.6L261.4 260.6L263.4 260.6L265.4 260.6L267.5 260.6L269.5 260.6L271.5 260.6L273.6 260.7L275.6 260.7L277.6 260.7L279.7 260.7L281.7 260.7L283.7 260.7L285.8 260.7L287.8 260.8L289.8 260.8L291.9 260.8L293.9 260.8L295.9 260.9L298.0 261.0L300.0 260.9L302.0 260.8L304.0 260.7L306.1 260.5L308.1 260.3L310.1 259.9L312.2 259.5L314.2 258.8L316.2 257.8L318.3 255.8L320.3 253.6L322.3 251.4L324.4 249.2L326.4 247.0L328.4 244.8L330.5 242.6L332.5 240.4L334.5 238.2L336.6 236.1L338.6 234.0L340.6 232.0L342.7 229.9L344.7 228.0L346.7 226.1L348.8 224.2L350.8 222.4L352.8 220.7L354.9 219.0L356.9 217.4L358.9 215.9L361.0 214.4L363.0 213.0L365.0 211.7L367.1 210.4L369.1 209.3L371.1 208.2L373.2 207.1L375.2 206.2L377.2 205.3L379.3 204.5L381.3 203.8L383.3 203.2L385.4 202.6L387.4 202.1L389.4 201.7L391.5 201.4L393.5 201.1L395.5 200.9L397.6 200.8L399.6 200.8L401.6 200.8L403.6 200.9L405.7 201.1L407.7 201.3L409.7 201.6L411.8 202.0L413.8 202.4L415.8 202.9L417.9 203.4L419.9 204.0L421.9 204.6L424.0 205.3L426.0 206.1L428.0 206.9L430.1 207.7L432.1 208.6L434.1 209.5L436.2 210.5L438.2 211.5L440.2 212.5L442.3 213.5L444.3 214.6L446.3 215.7L448.4 216.9L450.4 218.0L452.4 219.2L454.5 220.3L456.5 221.5L458.5 222.7L460.6 223.9L462.6 225.1L464.6 226.4L466.7 227.6L468.7 228.8L470.7 230.0L472.8 231.2L474.8 232.4L476.8 233.5L478.9 234.7L480.9 235.8L482.9 236.9L485.0 238.0L487.0 239.1L489.0 240.2L491.1 241.2L493.1 242.2L495.1 243.2L497.2 244.1L499.2 245.0L501.2 245.9L503.2 246.8L505.3 247.6L507.3 248.4L509.3 249.1L511.4 249.8L513.4 250.5L515.4 251.1L517.5 251.7L519.5 252.2L521.5 252.7L523.6 253.2L525.6 253.6L527.6 254.0L529.7 254.3L531.7 254.6L533.7 254.9L535.8 255.1L537.8 255.3L539.8 255.4L541.9 255.5L543.9 255.5L545.9 255.5L548.0 255.5L550.0 255.4L552.0 255.9L554.1 257.2L556.1 258.7L558.1 259.9" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 259.7L54.0 260.3L56.1 260.6L58.1 260.8L60.1 260.9L62.2 261.0L64.2 261.2L66.2 261.2L68.3 261.1L70.3 261.1L72.3 261.1L74.4 261.0L76.4 261.0L78.4 260.9L80.5 260.9L82.5 260.8L84.5 260.8L86.6 260.7L88.6 260.7L90.6 260.6L92.7 260.6L94.7 260.5L96.7 260.5L98.8 260.4L100.8 260.4L102.8 260.3L104.8 260.3L106.9 260.2L108.9 260.2L110.9 260.1L113.0 260.1L115.0 260.1L117.0 260.0L119.1 260.0L121.1 259.9L123.1 259.9L125.2 259.8L127.2 259.8L129.2 259.8L131.3 259.7L133.3 259.7L135.3 259.7L137.4 259.6L139.4 259.6L141.4 259.5L143.5 259.5L145.5 259.5L147.5 259.4L149.6 259.4L151.6 259.4L153.6 259.4L155.7 259.3L157.7 259.3L159.7 259.3L161.8 259.2L163.8 259.2L165.8 259.2L167.9 259.2L169.9 259.1L171.9 259.1L174.0 259.1L176.0 259.1L178.0 259.1L180.1 259.0L182.1 259.0L184.1 259.0L186.2 259.0L188.2 259.0L190.2 259.0L192.3 259.0L194.3 259.0L196.3 258.9L198.4 258.9L200.4 258.9L202.4 258.9L204.4 258.9L206.5 258.9L208.5 258.9L210.5 258.9L212.6 258.9L214.6 258.9L216.6 258.9L218.7 258.9L220.7 258.9L222.7 258.9L224.8 258.9L226.8 258.9L228.8 258.9L230.9 258.9L232.9 259.0L234.9 259.0L237.0 259.0L239.0 259.0L241.0 259.0L243.1 259.0L245.1 259.0L247.1 259.0L249.2 259.1L251.2 259.1L253.2 259.1L255.3 259.1L257.3 259.1L259.3 259.2L261.4 259.2L263.4 259.2L265.4 259.2L267.5 259.2L269.5 259.3L271.5 259.3L273.6 259.3L275.6 259.3L277.6 259.4L279.7 259.4L281.7 259.4L283.7 259.5L285.8 259.5L287.8 259.5L289.8 259.6L291.9 259.6L293.9 259.6L295.9 259.7L298.0 259.7L300.0 259.5L302.0 259.3L304.0 259.0L306.1 258.6L308.1 258.0L310.1 257.3L312.2 256.3L314.2 254.7L316.2 252.0L318.3 247.6L320.3 242.9L322.3 238.1L324.4 233.2L326.4 228.3L328.4 223.4L330.5 218.5L332.5 213.7L334.5 209.0L336.6 204.4L338.6 199.8L340.6 195.4L342.7 191.0L344.7 186.8L346.7 182.7L348.8 178.8L350.8 175.0L352.8 171.3L354.9 167.8L356.9 164.5L358.9 161.3L361.0 158.3L363.0 155.4L365.0 152.7L367.1 150.2L369.1 147.9L371.1 145.7L373.2 143.7L375.2 141.9L377.2 140.3L379.3 138.8L381.3 137.6L383.3 136.5L385.4 135.5L387.4 134.8L389.4 134.2L391.5 133.8L393.5 133.5L395.5 133.4L397.6 133.5L399.6 133.7L401.6 134.1L403.6 134.6L405.7 135.3L407.7 136.1L409.7 137.1L411.8 138.2L413.8 139.4L415.8 140.8L417.9 142.2L419.9 143.8L421.9 145.5L424.0 147.3L426.0 149.2L428.0 151.2L430.1 153.3L432.1 155.5L434.1 157.7L436.2 160.1L438.2 162.5L440.2 164.9L442.3 167.4L444.3 170.0L446.3 172.6L448.4 175.2L450.4 177.8L452.4 180.5L454.5 183.2L456.5 185.9L458.5 188.7L460.6 191.4L462.6 194.1L464.6 196.8L466.7 199.5L468.7 202.1L470.7 204.8L472.8 207.4L474.8 209.9L476.8 212.5L478.9 214.9L480.9 217.4L482.9 219.7L485.0 222.0L487.0 224.3L489.0 226.5L491.1 228.6L493.1 230.6L495.1 232.5L497.2 234.4L499.2 236.2L501.2 237.9L503.2 239.5L505.3 241.0L507.3 242.5L509.3 243.8L511.4 245.1L513.4 246.2L515.4 247.3L517.5 248.3L519.5 249.2L521.5 250.0L523.6 250.7L525.6 251.3L527.6 251.8L529.7 252.3L531.7 252.6L533.7 252.8L535.8 253.0L537.8 253.0L539.8 253.0L541.9 252.9L543.9 252.6L545.9 252.3L548.0 251.9L550.0 251.3L552.0 252.1L554.1 254.4L556.1 256.8L558.1 258.6" fill="none" stroke="#333" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 258.7L54.0 259.6L56.1 260.0L58.1 260.2L60.1 260.3L62.2 260.4L64.2 260.6L66.2 260.6L68.3 260.6L70.3 260.5L72.3 260.4L74.4 260.4L76.4 260.3L78.4 260.2L80.5 260.1L82.5 260.1L84.5 260.0L86.6 259.9L88.6 259.8L90.6 259.8L92.7 259.7L94.7 259.6L96.7 259.6L98.8 259.5L100.8 259.4L102.8 259.3L104.8 259.3L106.9 259.2L108.9 259.1L110.9 259.1L113.0 259.0L115.0 258.9L117.0 258.9L119.1 258.8L121.1 258.8L123.1 258.7L125.2 258.6L127.2 258.6L129.2 258.5L131.3 258.5L133.3 258.4L135.3 258.3L137.4 258.3L139.4 258.2L141.4 258.2L143.5 258.1L145.5 258.1L147.5 258.0L149.6 258.0L151.6 258.0L153.6 257.9L155.7 257.9L157.7 257.8L159.7 257.8L161.8 257.7L163.8 257.7L165.8 257.7L167.9 257.6L169.9 257.6L171.9 257.6L174.0 257.5L176.0 257.5L178.0 257.5L180.1 257.5L182.1 257.4L184.1 257.4L186.2 257.4L188.2 257.4L190.2 257.4L192.3 257.4L194.3 257.3L196.3 257.3L198.4 257.3L200.4 257.3L202.4 257.3L204.4 257.3L206.5 257.3L208.5 257.3L210.5 257.3L212.6 257.3L214.6 257.3L216.6 257.3L218.7 257.3L220.7 257.3L222.7 257.3L224.8 257.3L226.8 257.3L228.8 257.4L230.9 257.4L232.9 257.4L234.9 257.4L237.0 257.4L239.0 257.4L241.0 257.5L243.1 257.5L245.1 257.5L247.1 257.5L249.2 257.6L251.2 257.6L253.2 257.6L255.3 257.7L257.3 257.7L259.3 257.7L261.4 257.8L263.4 257.8L265.4 257.8L267.5 257.9L269.5 257.9L271.5 257.9L273.6 258.0L275.6 258.0L277.6 258.1L279.7 258.1L281.7 258.2L283.7 258.2L285.8 258.3L287.8 258.3L289.8 258.4L291.9 258.4L293.9 258.5L295.9 258.6L298.0 258.5L300.0 258.2L302.0 257.8L304.0 257.3L306.1 256.7L308.1 255.8L310.1 254.7L312.2 253.0L314.2 250.4L316.2 246.2L318.3 239.1L320.3 231.5L322.3 223.8L324.4 216.0L326.4 208.3L328.4 200.5L330.5 192.8L332.5 185.2L334.5 177.8L336.6 170.4L338.6 163.3L340.6 156.3L342.7 149.6L344.7 143.0L346.7 136.6L348.8 130.5L350.8 124.7L352.8 119.0L354.9 113.7L356.9 108.6L358.9 103.7L361.0 99.2L363.0 94.9L365.0 90.8L367.1 87.1L369.1 83.6L371.1 80.5L373.2 77.6L375.2 75.0L377.2 72.6L379.3 70.6L381.3 68.8L383.3 67.3L385.4 66.1L387.4 65.2L389.4 64.5L391.5 64.1L393.5 63.9L395.5 64.1L397.6 64.4L399.6 65.0L401.6 65.9L403.6 67.0L405.7 68.3L407.7 69.8L409.7 71.6L411.8 73.6L413.8 75.7L415.8 78.1L417.9 80.6L419.9 83.4L421.9 86.2L424.0 89.3L426.0 92.5L428.0 95.8L430.1 99.3L432.1 102.9L434.1 106.6L436.2 110.5L438.2 114.4L440.2 118.4L442.3 122.5L444.3 126.6L446.3 130.8L448.4 135.0L450.4 139.3L452.4 143.6L454.5 148.0L456.5 152.3L458.5 156.6L460.6 161.0L462.6 165.3L464.6 169.5L466.7 173.8L468.7 178.0L470.7 182.1L472.8 186.2L474.8 190.1L476.8 194.1L478.9 197.9L480.9 201.6L482.9 205.2L485.0 208.8L487.0 212.2L489.0 215.5L491.1 218.6L493.1 221.7L495.1 224.6L497.2 227.3L499.2 229.9L501.2 232.4L503.2 234.7L505.3 236.9L507.3 238.9L509.3 240.8L511.4 242.6L513.4 244.1L515.4 245.6L517.5 246.8L519.5 248.0L521.5 249.0L523.6 249.8L525.6 250.5L527.6 251.0L529.7 251.4L531.7 251.7L533.7 251.8L535.8 251.8L537.8 251.6L539.8 251.3L541.9 250.8L543.9 250.2L545.9 249.4L548.0 248.4L550.0 247.3L552.0 248.3L554.1 251.4L556.1 254.7L558.1 257.2" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <text x="399.6" y="194.8" text-anchor="middle" font-size="11" fill="#555">15 V</text>
        <text x="395.5" y="127.4" text-anchor="middle" font-size="11" fill="#555">31 V</text>
        <text x="393.5" y="57.9" text-anchor="middle" font-size="11" fill="#555">47 V</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#b8b5ae"/>
        <line x1="52.0" y1="262.0" x2="52.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="52.0" y="279.0" text-anchor="middle">0</text>
        <line x1="124.2" y1="262.0" x2="124.2" y2="266.0" stroke="#b8b5ae"/>
        <text x="124.2" y="279.0" text-anchor="middle">10</text>
        <line x1="196.3" y1="262.0" x2="196.3" y2="266.0" stroke="#b8b5ae"/>
        <text x="196.3" y="279.0" text-anchor="middle">20</text>
        <line x1="268.5" y1="262.0" x2="268.5" y2="266.0" stroke="#b8b5ae"/>
        <text x="268.5" y="279.0" text-anchor="middle">30</text>
        <line x1="340.6" y1="262.0" x2="340.6" y2="266.0" stroke="#b8b5ae"/>
        <text x="340.6" y="279.0" text-anchor="middle">40</text>
        <line x1="412.8" y1="262.0" x2="412.8" y2="266.0" stroke="#b8b5ae"/>
        <text x="412.8" y="279.0" text-anchor="middle">50</text>
        <line x1="485.0" y1="262.0" x2="485.0" y2="266.0" stroke="#b8b5ae"/>
        <text x="485.0" y="279.0" text-anchor="middle">60</text>
        <line x1="557.1" y1="262.0" x2="557.1" y2="266.0" stroke="#b8b5ae"/>
        <text x="557.1" y="279.0" text-anchor="middle">70</text>
        <text x="306.0" y="298.0" text-anchor="middle">Zeit in ns</text>
      </g>
    </svg>
  </div>
  <figcaption>Eine HF-Periode bei 14,2 MHz; hinterlegt: Transistoren leiten.</figcaption>
</figure>

Strom und Spannung treffen so kaum zusammen, und der Verlust bleibt klein:
Der Wirkungsgrad liegt bei 80 bis 82 %. Der Preis ist eine Spitze von knapp
der vierfachen Versorgungsspannung. Der BS170 verträgt 60 V.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Ausgangsleistung über der Versorgungsspannung von 0 bis 14 Volt. Die simulierte Kurve steigt quadratisch und liegt fast genau auf der idealen Parabel: 4,9 Watt bei 11 Volt, 5,9 Watt bei 12 Volt, 8,1 Watt bei 14 Volt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <path d="M21.0 6.6L26.4 12.0L21.0 17.4L15.6 12.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="38.0" y="16.0">simuliert</text>
        <line x1="114.1" y1="12.0" x2="136.1" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="142.1" y="16.0">ideal: ∝ U²</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Ausgangsleistung in W</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">0</text>
        <line x1="52.0" y1="215.3" x2="560.0" y2="215.3" stroke="#e8e5e0"/>
        <text x="45.0" y="219.3" text-anchor="end">2</text>
        <line x1="52.0" y1="168.7" x2="560.0" y2="168.7" stroke="#e8e5e0"/>
        <text x="45.0" y="172.7" text-anchor="end">4</text>
        <line x1="52.0" y1="122.0" x2="560.0" y2="122.0" stroke="#e8e5e0"/>
        <text x="45.0" y="126.0" text-anchor="end">6</text>
        <line x1="52.0" y1="75.3" x2="560.0" y2="75.3" stroke="#e8e5e0"/>
        <text x="45.0" y="79.3" text-anchor="end">8</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="124.6" y1="52.0" x2="124.6" y2="262.0" stroke="#e8e5e0"/>
        <line x1="197.1" y1="52.0" x2="197.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="269.7" y1="52.0" x2="269.7" y2="262.0" stroke="#e8e5e0"/>
        <line x1="342.3" y1="52.0" x2="342.3" y2="262.0" stroke="#e8e5e0"/>
        <line x1="414.9" y1="52.0" x2="414.9" y2="262.0" stroke="#e8e5e0"/>
        <line x1="487.4" y1="52.0" x2="487.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <path d="M52.0 262.0L55.6 262.0L59.3 262.0L62.9 261.9L66.5 261.8L70.1 261.8L73.8 261.7L77.4 261.5L81.0 261.4L84.7 261.2L88.3 261.0L91.9 260.8L95.5 260.6L99.2 260.4L102.8 260.1L106.4 259.8L110.1 259.6L113.7 259.2L117.3 258.9L120.9 258.5L124.6 258.2L128.2 257.8L131.8 257.4L135.5 256.9L139.1 256.5L142.7 256.0L146.3 255.5L150.0 255.0L153.6 254.5L157.2 254.0L160.9 253.4L164.5 252.8L168.1 252.2L171.7 251.6L175.4 250.9L179.0 250.3L182.6 249.6L186.3 248.9L189.9 248.2L193.5 247.4L197.1 246.7L200.8 245.9L204.4 245.1L208.0 244.3L211.7 243.5L215.3 242.6L218.9 241.8L222.5 240.9L226.2 240.0L229.8 239.0L233.4 238.1L237.1 237.1L240.7 236.1L244.3 235.1L247.9 234.1L251.6 233.1L255.2 232.0L258.8 230.9L262.5 229.8L266.1 228.7L269.7 227.6L273.3 226.4L277.0 225.2L280.6 224.0L284.2 222.8L287.9 221.6L291.5 220.3L295.1 219.0L298.7 217.8L302.4 216.4L306.0 215.1L309.6 213.8L313.3 212.4L316.9 211.0L320.5 209.6L324.1 208.2L327.8 206.7L331.4 205.3L335.0 203.8L338.7 202.3L342.3 200.8L345.9 199.2L349.5 197.7L353.2 196.1L356.8 194.5L360.4 192.9L364.1 191.2L367.7 189.6L371.3 187.9L374.9 186.2L378.6 184.5L382.2 182.8L385.8 181.0L389.5 179.2L393.1 177.5L396.7 175.6L400.3 173.8L404.0 172.0L407.6 170.1L411.2 168.2L414.9 166.3L418.5 164.4L422.1 162.5L425.7 160.5L429.4 158.5L433.0 156.5L436.6 154.5L440.3 152.5L443.9 150.4L447.5 148.3L451.1 146.2L454.8 144.1L458.4 142.0L462.0 139.8L465.7 137.7L469.3 135.5L472.9 133.3L476.5 131.0L480.2 128.8L483.8 126.5L487.4 124.2L491.1 121.9L494.7 119.6L498.3 117.2L501.9 114.9L505.6 112.5L509.2 110.1L512.8 107.7L516.5 105.2L520.1 102.8L523.7 100.3L527.3 97.8L531.0 95.3L534.6 92.8L538.2 90.2L541.9 87.6L545.5 85.0L549.1 82.4L552.7 79.8L556.4 77.1L560.0 74.5" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 262.0L70.1 261.8L88.3 261.1L106.4 260.0L124.6 258.5L142.7 256.4L160.9 253.9L179.0 250.9L197.1 247.5L215.3 243.5L233.4 239.0L251.6 234.1L269.7 228.7L287.9 222.7L306.0 216.3L324.1 209.3L342.3 201.9L360.4 194.0L378.6 185.5L396.7 176.6L414.9 167.1L433.0 157.2L451.1 146.7L469.3 135.7L487.4 124.2L505.6 112.2L523.7 99.7L541.9 86.7L560.0 73.2" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 256.6L57.4 262.0L52.0 267.4L46.6 262.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M88.3 255.7L93.7 261.1L88.3 266.5L82.9 261.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M124.6 253.1L130.0 258.5L124.6 263.9L119.2 258.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M160.9 248.5L166.3 253.9L160.9 259.3L155.5 253.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M197.1 242.1L202.5 247.5L197.1 252.9L191.7 247.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M233.4 233.6L238.8 239.0L233.4 244.4L228.0 239.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M269.7 223.3L275.1 228.7L269.7 234.1L264.3 228.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M306.0 210.9L311.4 216.3L306.0 221.7L300.6 216.3Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M342.3 196.5L347.7 201.9L342.3 207.3L336.9 201.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M378.6 180.1L384.0 185.5L378.6 190.9L373.2 185.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M414.9 161.7L420.3 167.1L414.9 172.5L409.5 167.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M451.1 141.3L456.5 146.7L451.1 152.1L445.7 146.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M487.4 118.8L492.8 124.2L487.4 129.6L482.0 124.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M523.7 94.3L529.1 99.7L523.7 105.1L518.3 99.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 67.8L565.4 73.2L560.0 78.6L554.6 73.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="443.1" y="138.7" text-anchor="end" font-size="11">4,9 W bei 11 V</text>
        <text x="479.4" y="116.2" text-anchor="end" font-size="11">5,9 W bei 12 V</text>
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
  <figcaption>Simuliert in 0,5-V-Schritten an 50 Ω.</figcaption>
</figure>

Die Leistung steigt mit dem Quadrat der Versorgung, die Amplitude also linear,
auf 0,5 dB genau. Darauf baut der Polar-Sender: Die Hüllkurve muss nur die
Versorgung steuern.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 292" role="img"
         aria-label="Liniendiagramm: Phasenverschiebung des Ausgangssignals über der Versorgungsspannung, bezogen auf 12 Volt. Bei 10 Volt minus 0,9 Grad, bei 5 Volt minus 4,5 Grad, bei 1 Volt minus 14,6 Grad, bei 0,5 Volt minus 20,6 Grad. Die Kurve fällt also zu kleinen Spannungen hin immer steiler ab.">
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
        <path d="M70.1 205.5L88.3 163.5L106.4 143.6L124.6 130.5L142.7 120.8L160.9 113.1L179.0 106.6L197.1 101.2L215.3 96.6L233.4 92.4L251.6 88.7L269.7 85.4L287.9 82.4L306.0 79.7L324.1 77.2L342.3 74.8L360.4 72.7L378.6 70.7L396.7 68.8L414.9 67.0L433.0 65.4L451.1 63.9L469.3 62.4L487.4 61.0L505.6 59.7L523.7 58.4L541.9 57.2L560.0 56.1" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M70.1 200.1L75.5 205.5L70.1 210.9L64.7 205.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M88.3 158.1L93.7 163.5L88.3 168.9L82.9 163.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M124.6 125.1L130.0 130.5L124.6 135.9L119.2 130.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M233.4 87.0L238.8 92.4L233.4 97.8L228.0 92.4Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M414.9 61.6L420.3 67.0L414.9 72.4L409.5 67.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 50.7L565.4 56.1L560.0 61.5L554.6 56.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="79.1" y="209.5" font-size="11">−20,6°</text>
        <text x="97.3" y="167.5" font-size="11">−14,6°</text>
        <text x="233.4" y="111.4" text-anchor="middle" font-size="11">−4,5°</text>
        <text x="414.9" y="86.0" text-anchor="middle" font-size="11">−0,9°</text>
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
  <figcaption>AM-PM: Die Phase hängt von der Amplitude ab, vor allem bei kleiner Spannung.</figcaption>
</figure>

Die AM-PM, oben als größter Fehler der Endstufe beschrieben, bleibt im Rahmen
der Annahme. Unter 1 V überwiegt der Durchgriff des Ansteuertakts. Er liegt
bei −45 dB, angenommen waren −40 dB. Mit den simulierten Kurven kommt die
Polar-Simulation im Zweiton auf −32,8 dBc IMD3 ohne und −52,8 dBc mit
Vorverzerrung; angenommen waren −32,7 und −51,9 dBc, jeweils mit idealem
Phasenpfad. Die Ergebnisse oben gelten also weiter.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 292" role="img"
         aria-label="Liniendiagramm: Spitze der Drainspannung bei SWR 2 über der Phasenlage der Reflexion von 0 bis 360 Grad, bei 12 Volt Versorgung. Die Kurve schwankt zwischen 34,5 und 57,5 Volt; das Maximum liegt bei 180 Grad. Die Grenze des BS170 liegt bei 60 Volt, bei Anpassung sind es 47 Volt.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <text x="10.0" y="16.0" font-weight="600" fill="#333">Spitze der Drainspannung in V, bei SWR 2 und 12 V</text>
        <line x1="52.0" y1="236.0" x2="560.0" y2="236.0" stroke="#e8e5e0"/>
        <text x="45.0" y="240.0" text-anchor="end">30</text>
        <line x1="52.0" y1="176.0" x2="560.0" y2="176.0" stroke="#e8e5e0"/>
        <text x="45.0" y="180.0" text-anchor="end">40</text>
        <line x1="52.0" y1="116.0" x2="560.0" y2="116.0" stroke="#e8e5e0"/>
        <text x="45.0" y="120.0" text-anchor="end">50</text>
        <line x1="52.0" y1="56.0" x2="560.0" y2="56.0" stroke="#e8e5e0"/>
        <text x="45.0" y="60.0" text-anchor="end">60</text>
        <line x1="52.0" y1="26.0" x2="52.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="136.7" y1="26.0" x2="136.7" y2="236.0" stroke="#e8e5e0"/>
        <line x1="221.3" y1="26.0" x2="221.3" y2="236.0" stroke="#e8e5e0"/>
        <line x1="306.0" y1="26.0" x2="306.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="390.7" y1="26.0" x2="390.7" y2="236.0" stroke="#e8e5e0"/>
        <line x1="475.3" y1="26.0" x2="475.3" y2="236.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="26.0" x2="560.0" y2="236.0" stroke="#e8e5e0"/>
        <line x1="52.0" y1="56.0" x2="560.0" y2="56.0" stroke="#333" stroke-width="1.2"/>
        <text x="556.0" y="51.0" text-anchor="end" font-size="11">Grenze des BS170: 60 V</text>
        <line x1="52.0" y1="133.1" x2="560.0" y2="133.1" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="556.0" y="147.1" text-anchor="end" font-size="11">angepasst (SWR 1): 47 V</text>
        <path d="M52.0 183.2L94.3 153.1L136.7 124.0L179.0 102.5L221.3 85.7L263.7 73.9L306.0 70.8L348.3 88.7L390.7 138.7L433.0 186.1L475.3 209.2L517.7 204.9L560.0 183.2" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <path d="M52.0 177.8L57.4 183.2L52.0 188.6L46.6 183.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M94.3 147.7L99.7 153.1L94.3 158.5L88.9 153.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M136.7 118.6L142.1 124.0L136.7 129.4L131.3 124.0Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M179.0 97.1L184.4 102.5L179.0 107.9L173.6 102.5Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M221.3 80.3L226.7 85.7L221.3 91.1L215.9 85.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M263.7 68.5L269.1 73.9L263.7 79.3L258.3 73.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M306.0 65.4L311.4 70.8L306.0 76.2L300.6 70.8Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M348.3 83.3L353.7 88.7L348.3 94.1L342.9 88.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M390.7 133.3L396.1 138.7L390.7 144.1L385.3 138.7Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M433.0 180.7L438.4 186.1L433.0 191.5L427.6 186.1Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M475.3 203.8L480.7 209.2L475.3 214.6L469.9 209.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M517.7 199.5L523.1 204.9L517.7 210.3L512.3 204.9Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <path d="M560.0 177.8L565.4 183.2L560.0 188.6L554.6 183.2Z" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="306.0" y="92.8" text-anchor="middle" font-size="11">57,5 V</text>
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
  <figcaption>Fehlangepasste Antenne, simuliert in 30-Grad-Schritten.</figcaption>
</figure>

Knapp wird es an einer fehlangepassten Antenne. Bei SWR 2 hängt die Spitze
davon ab, mit welcher Phase die Reflexion zurückkommt, also von der
Kabellänge. Im ungünstigsten Fall bleiben nur 2,5 V bis zur Grenze. Deshalb
hält die Firmware die Versorgung bei höchstens 11 V, das sind 4,9 W, und
regelt weiter herunter, sobald sie ein SWR über 2 misst.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 318" role="img"
         aria-label="Liniendiagramm: Verstärkung des Hüllkurvenfilters von 100 Hertz bis 40 Kilohertz, bezogen auf Gleichspannung. Der erste Entwurf fällt bis 20 Kilohertz auf minus 1,5 dB ab. Die nachgestimmte Version bleibt bis 20 Kilohertz innerhalb von plus minus 0,09 dB und fällt erst darüber ab.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <line x1="10.0" y1="12.0" x2="32.0" y2="12.0" stroke="#b3541e" stroke-width="2"/>
        <text x="38.0" y="16.0">nachgestimmt (auf der Platine)</text>
        <line x1="245.3" y1="12.0" x2="267.3" y2="12.0" stroke="#8a8a85" stroke-width="2" stroke-dasharray="6 3"/>
        <text x="273.3" y="16.0">erster Entwurf</text>
        <text x="10.0" y="42.0" font-weight="600" fill="#333">Verstärkung in dB</text>
        <line x1="52.0" y1="262.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <text x="45.0" y="266.0" text-anchor="end">−2</text>
        <line x1="52.0" y1="220.0" x2="560.0" y2="220.0" stroke="#e8e5e0"/>
        <text x="45.0" y="224.0" text-anchor="end">−1,5</text>
        <line x1="52.0" y1="178.0" x2="560.0" y2="178.0" stroke="#e8e5e0"/>
        <text x="45.0" y="182.0" text-anchor="end">−1</text>
        <line x1="52.0" y1="136.0" x2="560.0" y2="136.0" stroke="#e8e5e0"/>
        <text x="45.0" y="140.0" text-anchor="end">−0,5</text>
        <line x1="52.0" y1="94.0" x2="560.0" y2="94.0" stroke="#e8e5e0"/>
        <text x="45.0" y="98.0" text-anchor="end">0</text>
        <line x1="52.0" y1="52.0" x2="560.0" y2="52.0" stroke="#e8e5e0"/>
        <text x="45.0" y="56.0" text-anchor="end">+0,5</text>
        <line x1="52.0" y1="52.0" x2="52.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="145.1" y1="52.0" x2="145.1" y2="262.0" stroke="#e8e5e0"/>
        <line x1="247.2" y1="52.0" x2="247.2" y2="262.0" stroke="#e8e5e0"/>
        <line x1="340.4" y1="52.0" x2="340.4" y2="262.0" stroke="#e8e5e0"/>
        <line x1="442.5" y1="52.0" x2="442.5" y2="262.0" stroke="#e8e5e0"/>
        <line x1="501.2" y1="52.0" x2="501.2" y2="262.0" stroke="#e8e5e0"/>
        <line x1="560.0" y1="52.0" x2="560.0" y2="262.0" stroke="#e8e5e0"/>
        <line x1="501.2" y1="52.0" x2="501.2" y2="262.0" stroke="#8a8a85" stroke-width="1.2" stroke-dasharray="4 3"/>
        <text x="496.2" y="66.0" text-anchor="end" font-size="11">Hüllkurve bis 20 kHz</text>
        <path d="M52.0 94.0L54.1 94.0L56.3 94.0L58.4 94.0L60.5 94.0L62.6 94.0L64.8 94.0L66.9 94.0L69.0 94.0L71.1 94.0L73.3 94.0L75.4 94.0L77.5 94.0L79.6 94.0L81.8 94.0L83.9 94.0L86.0 94.0L88.1 94.0L90.3 94.0L92.4 94.0L94.5 94.0L96.6 94.0L98.8 94.0L100.9 94.0L103.0 94.0L105.1 94.0L107.3 94.0L109.4 94.0L111.5 94.0L113.6 94.0L115.8 94.0L117.9 94.0L120.0 94.0L122.1 94.0L124.3 94.0L126.4 94.1L128.5 94.1L130.6 94.1L132.8 94.1L134.9 94.1L137.0 94.1L139.1 94.1L141.3 94.1L143.4 94.1L145.5 94.1L147.6 94.1L149.8 94.1L151.9 94.1L154.0 94.1L156.2 94.1L158.3 94.1L160.4 94.1L162.5 94.1L164.7 94.1L166.8 94.1L168.9 94.1L171.0 94.1L173.2 94.2L175.3 94.2L177.4 94.2L179.5 94.2L181.7 94.2L183.8 94.2L185.9 94.2L188.0 94.2L190.2 94.2L192.3 94.2L194.4 94.3L196.5 94.3L198.7 94.3L200.8 94.3L202.9 94.3L205.0 94.3L207.2 94.3L209.3 94.4L211.4 94.4L213.5 94.4L215.7 94.4L217.8 94.4L219.9 94.5L222.0 94.5L224.2 94.5L226.3 94.5L228.4 94.6L230.5 94.6L232.7 94.6L234.8 94.7L236.9 94.7L239.0 94.7L241.2 94.8L243.3 94.8L245.4 94.8L247.5 94.9L249.7 94.9L251.8 95.0L253.9 95.0L256.1 95.1L258.2 95.1L260.3 95.2L262.4 95.3L264.6 95.3L266.7 95.4L268.8 95.5L270.9 95.5L273.1 95.6L275.2 95.7L277.3 95.8L279.4 95.9L281.6 96.0L283.7 96.1L285.8 96.2L287.9 96.3L290.1 96.4L292.2 96.5L294.3 96.6L296.4 96.8L298.6 96.9L300.7 97.1L302.8 97.2L304.9 97.4L307.1 97.6L309.2 97.7L311.3 97.9L313.4 98.1L315.6 98.3L317.7 98.6L319.8 98.8L321.9 99.0L324.1 99.3L326.2 99.6L328.3 99.8L330.4 100.1L332.6 100.4L334.7 100.8L336.8 101.1L338.9 101.5L341.1 101.8L343.2 102.2L345.3 102.6L347.4 103.1L349.6 103.5L351.7 104.0L353.8 104.5L355.9 105.0L358.1 105.6L360.2 106.1L362.3 106.7L364.5 107.3L366.6 108.0L368.7 108.7L370.8 109.4L373.0 110.1L375.1 110.9L377.2 111.7L379.3 112.6L381.5 113.5L383.6 114.4L385.7 115.4L387.8 116.4L390.0 117.5L392.1 118.6L394.2 119.7L396.3 120.9L398.5 122.2L400.6 123.5L402.7 124.8L404.8 126.2L407.0 127.7L409.1 129.2L411.2 130.8L413.3 132.4L415.5 134.1L417.6 135.8L419.7 137.7L421.8 139.5L424.0 141.5L426.1 143.5L428.2 145.5L430.3 147.6L432.5 149.8L434.6 152.1L436.7 154.4L438.8 156.7L441.0 159.2L443.1 161.6L445.2 164.2L447.3 166.8L449.5 169.4L451.6 172.0L453.7 174.7L455.8 177.5L458.0 180.2L460.1 183.0L462.2 185.8L464.4 188.6L466.5 191.4L468.6 194.1L470.7 196.9L472.9 199.6L475.0 202.2L477.1 204.8L479.2 207.3L481.4 209.7L483.5 211.9L485.6 214.1L487.7 216.1L489.9 217.9L492.0 219.5L494.1 220.8L496.2 221.9L498.4 222.8L500.5 223.3L502.6 223.5L504.7 223.4L506.9 222.9L509.0 221.9L511.1 220.6L513.2 218.8L515.4 216.6L517.5 213.9L519.6 210.8L521.7 207.3L523.9 203.4L526.0 199.3L528.1 195.2L530.2 191.0L532.4 187.3L534.5 184.1L536.6 182.1L538.7 181.8L540.9 183.7L543.0 188.7L545.1 197.6L547.2 211.1L549.4 230.2L551.5 255.3L552.0 262.0" fill="none" stroke="#8a8a85" stroke-width="2.0" stroke-linejoin="round" stroke-dasharray="6 3"/>
        <path d="M52.0 94.0L54.1 94.0L56.3 94.0L58.4 94.0L60.5 94.0L62.6 94.0L64.8 94.0L66.9 94.0L69.0 94.0L71.1 94.0L73.3 94.0L75.4 94.0L77.5 94.0L79.6 94.0L81.8 94.0L83.9 94.0L86.0 94.0L88.1 94.0L90.3 94.0L92.4 94.0L94.5 94.0L96.6 94.0L98.8 94.0L100.9 94.0L103.0 94.0L105.1 94.0L107.3 94.0L109.4 94.0L111.5 94.0L113.6 94.0L115.8 94.0L117.9 94.0L120.0 94.0L122.1 94.0L124.3 94.0L126.4 94.0L128.5 94.0L130.6 94.0L132.8 94.0L134.9 94.0L137.0 94.0L139.1 94.0L141.3 94.0L143.4 94.0L145.5 94.0L147.6 94.0L149.8 94.0L151.9 94.0L154.0 94.0L156.2 94.0L158.3 94.0L160.4 94.0L162.5 94.0L164.7 94.0L166.8 94.0L168.9 94.0L171.0 94.0L173.2 94.0L175.3 94.0L177.4 94.0L179.5 94.0L181.7 94.0L183.8 94.0L185.9 94.0L188.0 94.0L190.2 94.0L192.3 94.0L194.4 94.0L196.5 94.0L198.7 94.0L200.8 94.0L202.9 94.0L205.0 94.0L207.2 94.0L209.3 94.0L211.4 94.1L213.5 94.1L215.7 94.1L217.8 94.1L219.9 94.1L222.0 94.1L224.2 94.1L226.3 94.1L228.4 94.1L230.5 94.1L232.7 94.1L234.8 94.1L236.9 94.1L239.0 94.1L241.2 94.1L243.3 94.1L245.4 94.1L247.5 94.1L249.7 94.1L251.8 94.1L253.9 94.1L256.1 94.1L258.2 94.2L260.3 94.2L262.4 94.2L264.6 94.2L266.7 94.2L268.8 94.2L270.9 94.2L273.1 94.2L275.2 94.2L277.3 94.2L279.4 94.3L281.6 94.3L283.7 94.3L285.8 94.3L287.9 94.3L290.1 94.3L292.2 94.3L294.3 94.4L296.4 94.4L298.6 94.4L300.7 94.4L302.8 94.4L304.9 94.5L307.1 94.5L309.2 94.5L311.3 94.5L313.4 94.6L315.6 94.6L317.7 94.6L319.8 94.7L321.9 94.7L324.1 94.7L326.2 94.8L328.3 94.8L330.4 94.8L332.6 94.9L334.7 94.9L336.8 95.0L338.9 95.0L341.1 95.1L343.2 95.1L345.3 95.2L347.4 95.2L349.6 95.3L351.7 95.4L353.8 95.4L355.9 95.5L358.1 95.6L360.2 95.6L362.3 95.7L364.5 95.8L366.6 95.9L368.7 96.0L370.8 96.1L373.0 96.2L375.1 96.3L377.2 96.4L379.3 96.5L381.5 96.6L383.6 96.7L385.7 96.8L387.8 96.9L390.0 97.1L392.1 97.2L394.2 97.4L396.3 97.5L398.5 97.7L400.6 97.8L402.7 98.0L404.8 98.1L407.0 98.3L409.1 98.5L411.2 98.6L413.3 98.8L415.5 99.0L417.6 99.2L419.7 99.4L421.8 99.6L424.0 99.8L426.1 99.9L428.2 100.1L430.3 100.3L432.5 100.5L434.6 100.7L436.7 100.9L438.8 101.0L441.0 101.2L443.1 101.4L445.2 101.5L447.3 101.6L449.5 101.7L451.6 101.8L453.7 101.9L455.8 101.9L458.0 101.9L460.1 101.9L462.2 101.8L464.4 101.7L466.5 101.5L468.6 101.3L470.7 101.0L472.9 100.6L475.0 100.2L477.1 99.7L479.2 99.1L481.4 98.4L483.5 97.6L485.6 96.6L487.7 95.6L489.9 94.4L492.0 93.1L494.1 91.6L496.2 90.0L498.4 88.3L500.5 86.4L502.6 84.3L504.7 82.1L506.9 79.8L509.0 77.4L511.1 74.9L513.2 72.3L515.4 69.8L517.5 67.4L519.6 65.2L521.7 63.3L523.9 61.9L526.0 61.2L528.1 61.3L530.2 62.7L532.4 65.5L534.5 70.2L536.6 77.2L538.7 86.9L540.9 99.6L543.0 115.9L545.1 136.1L547.2 160.5L549.4 189.1L551.5 222.2L553.6 259.4L553.8 262.0" fill="none" stroke="#b3541e" stroke-width="2.0" stroke-linejoin="round"/>
        <text x="67.5" y="178.0" font-size="11">erster Entwurf: −1,5 dB bei 20 kHz</text>
        <text x="74.2" y="83.1" font-size="11">nachgestimmt: ±0,09 dB</text>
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
  <figcaption>Durchlassbereich, bezogen auf Gleichspannung.</figcaption>
</figure>

Zwischen dem Abwärtswandler, der die Hüllkurve liefert, und der Endstufe sitzt
ein LC-Filter. Es soll den 384-kHz-Takt des Wandlers um mehr als 80 dB dämpfen
und die Hüllkurve bis 20 kHz unverändert durchlassen. Wie flach es dabei
bleibt, hängt von der Last ab: Die Endstufe wirkt wie ein Widerstand von
20 Ω, ausgelegt war das Filter für 24 Ω. Mit neuen Werten passt es. Seine
Laufzeit von 11 µs gleicht die Firmware aus, indem sie die Phase um genauso
viel verzögert.

Alle Zahlen stehen in der
[Simulation der Endstufe](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/pa)
(englisch).

### Die Platine

Vier Lagen, 180 × 120 mm, alle 269 Bauteile nach Funktionsgruppen platziert,
Leiterbahnklassen und Designregeln eingerichtet. Geroutet ist noch nichts.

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

Im Grundriss markieren die Nummern die Stellen, an denen das Layout
entscheidet, ob die Schaltung so arbeitet wie gerechnet.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 428" role="img"
         aria-label="Grundriss der Entwicklungsplatine, 180 mal 120 Millimeter, von oben. Hinten von links nach rechts: Stromversorgung, Codec, Empfänger, HF-Ausgang mit Relais, Tiefpass und Antennenbuchse. In der Mitte: links der Begrenzer im Rahmen des Abschirmblechs, daneben der Hybrid, in der Mitte Synthesizer und Hüllkurve, rechts die Endstufe. Vorne: Pico 2, Mikrofon, Kopfhörer, Taste und Bedienung. Zwischen Begrenzer und Endstufe liegen 137 Millimeter. Neun nummerierte Punkte markieren die kritischen Stellen.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="20.0" y="34.0" width="540.0" height="360.0" rx="9.0" fill="#fff" stroke="#333" stroke-width="1.5"/>
        <rect x="20.9" y="34.9" width="136.2" height="106.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="20.9" y="148.9" width="76.2" height="124.2" fill="#f6e6da" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="20.9" y="280.9" width="184.2" height="112.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="98.9" y="148.9" width="94.2" height="124.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="158.9" y="34.9" width="76.2" height="82.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="206.9" y="310.9" width="82.2" height="82.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="236.9" y="34.9" width="148.2" height="100.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="236.9" y="142.9" width="82.2" height="64.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="290.9" y="310.9" width="52.2" height="82.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="305.9" y="208.9" width="88.2" height="100.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="344.9" y="310.9" width="46.2" height="82.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="386.9" y="34.9" width="172.2" height="166.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="392.9" y="310.9" width="142.2" height="82.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="395.9" y="202.9" width="163.2" height="106.2" fill="#f6e6da" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <path d="M532.3 157.6L532.3 147.4L538.2 147.4L538.2 157.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M139.4 390.0L139.4 380.0L145.1 380.0L145.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M457.3 208.6L457.3 198.4L463.2 198.4L463.2 208.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M53.9 222.0L53.9 212.0L59.6 212.0L59.6 222.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M49.5 140.6L49.5 126.8L56.5 126.8L56.5 140.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M47.8 390.1L47.8 379.9L53.7 379.9L53.7 390.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M265.4 79.1L275.6 79.1L275.6 84.9L265.4 84.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M57.3 379.1L69.7 379.1L69.7 389.4L57.3 389.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M312.6 105.0L312.6 95.0L318.4 95.0L318.4 105.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M407.5 202.4L454.5 202.4L454.5 249.5L407.5 249.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M108.8 379.0L118.7 379.0L118.7 386.5L108.8 386.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.6 106.3L256.4 106.3L256.4 113.2L242.6 113.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M288.6 159.9L288.6 149.6L294.4 149.6L294.4 159.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M207.6 48.1L207.6 37.9L213.4 37.9L213.4 48.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M58.8 226.1L71.2 226.1L71.2 236.4L58.8 236.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M287.5 166.0L306.0 166.0L306.0 176.5L287.5 176.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M23.0 127.8L44.0 127.8L44.0 138.2L23.0 138.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M277.5 109.2L287.5 109.2L287.5 114.8L277.5 114.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.0 358.9L262.0 358.9L262.0 364.6L252.0 364.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M347.2 55.9L358.8 55.9L358.8 66.1L347.2 66.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M303.0 111.4L303.0 97.6L310.0 97.6L310.0 111.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M62.9 205.8L73.1 205.8L73.1 211.7L62.9 211.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M161.9 220.1L184.1 220.1L184.1 236.4L161.9 236.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M323.1 46.6L323.1 36.4L328.9 36.4L328.9 46.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M139.1 60.1L149.9 60.1L149.9 70.9L139.1 70.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M521.7 316.7L532.3 316.7L532.3 350.2L521.7 350.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M148.4 390.0L148.4 380.0L154.1 380.0L154.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M86.1 128.3L86.1 118.2L91.9 118.2L91.9 128.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M77.8 141.9L77.8 131.6L83.7 131.6L83.7 141.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M41.1 241.5L41.1 231.5L46.8 231.5L46.8 241.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M530.8 94.6L530.8 84.4L536.7 84.4L536.7 94.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.1 355.3L242.1 345.1L247.9 345.1L247.9 355.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M263.9 157.1L274.1 157.1L274.1 162.9L263.9 162.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M202.4 375.8L202.4 365.7L208.1 365.7L208.1 375.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M325.5 241.1L337.0 241.1L337.0 251.4L325.5 251.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M28.5 159.5L53.5 159.5L53.5 184.5L28.5 184.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M95.2 131.3L95.2 121.2L100.8 121.2L100.8 131.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M538.4 69.8L538.4 59.7L544.1 59.7L544.1 69.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M411.8 151.1L411.8 137.4L418.7 137.4L418.7 151.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M393.7 140.6L405.3 140.6L405.3 150.9L393.7 150.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M178.3 249.9L178.3 239.6L184.2 239.6L184.2 249.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M305.9 265.9L328.1 265.9L328.1 282.1L305.9 282.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M515.2 45.8L515.2 35.7L520.8 35.7L520.8 45.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M488.1 289.6L488.1 279.4L493.9 279.4L493.9 289.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M317.9 49.9L340.1 49.9L340.1 81.1L317.9 81.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M298.2 356.6L335.8 356.6L335.8 400.1L298.2 400.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M389.9 373.5L389.9 363.5L395.6 363.5L395.6 373.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M121.4 390.0L121.4 380.0L127.1 380.0L127.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M104.1 229.6L104.1 219.4L109.9 219.4L109.9 229.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M349.2 356.6L386.8 356.6L386.8 400.1L349.2 400.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M311.1 262.5L311.1 252.5L316.9 252.5L316.9 262.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M505.4 336.8L505.4 326.7L511.1 326.7L511.1 336.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.6 211.8L482.0 211.8L482.0 226.0L465.6 226.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M499.3 120.8L499.3 110.7L505.2 110.7L505.2 120.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.8 156.1L248.8 145.9L254.7 145.9L254.7 156.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M322.5 330.4L332.5 330.4L332.5 336.1L322.5 336.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M211.2 356.6L248.8 356.6L248.8 400.1L211.2 400.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M312.6 117.8L312.6 107.7L318.4 107.7L318.4 117.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M262.5 320.6L272.5 320.6L272.5 326.4L262.5 326.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M269.1 339.8L269.1 329.7L274.9 329.7L274.9 339.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M130.4 390.0L130.4 380.0L136.1 380.0L136.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M298.3 339.9L298.3 329.6L304.2 329.6L304.2 339.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M59.2 151.1L69.3 151.1L69.3 156.9L59.2 156.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M308.9 295.5L308.9 285.5L314.6 285.5L314.6 295.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M114.7 110.6L124.9 110.6L124.9 116.4L114.7 116.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M142.6 87.4L142.6 73.6L149.4 73.6L149.4 87.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M309.4 161.4L320.1 161.4L320.1 172.1L309.4 172.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M296.2 311.6L306.3 311.6L306.3 317.4L296.2 317.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M166.4 390.0L166.4 380.0L172.1 380.0L172.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M383.8 306.1L383.8 295.9L389.7 295.9L389.7 306.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M176.3 49.9L176.3 36.1L183.2 36.1L183.2 49.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M141.6 197.3L141.6 187.2L147.4 187.2L147.4 197.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M125.6 60.1L136.4 60.1L136.4 70.9L125.6 70.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.8 234.9L152.8 224.6L158.7 224.6L158.7 234.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.3 80.5L162.2 80.5L162.2 88.0L152.3 88.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M272.1 365.3L272.1 355.2L277.9 355.2L277.9 365.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M448.6 45.6L503.4 45.6L503.4 100.4L448.6 100.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.1 86.3L242.1 76.2L247.9 76.2L247.9 86.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M305.6 188.4L316.4 188.4L316.4 199.1L305.6 199.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M340.2 212.5L379.2 212.5L379.2 251.5L340.2 251.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M309.6 310.3L333.4 310.3L333.4 327.7L309.6 327.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M304.4 75.3L314.6 75.3L314.6 81.2L304.4 81.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M217.5 49.9L217.5 36.1L224.5 36.1L224.5 49.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.6 369.0L21.6 299.7L183.1 299.7L183.1 369.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M371.1 52.5L382.9 52.5L382.9 60.5L371.1 60.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M33.8 199.3L87.2 199.3L87.2 252.7L33.8 252.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M537.7 35.6L558.3 35.6L558.3 56.4L537.7 56.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M541.5 156.4L551.5 156.4L551.5 162.1L541.5 162.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M271.7 166.0L284.3 166.0L284.3 176.5L271.7 176.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M214.3 114.1L214.3 103.9L220.2 103.9L220.2 114.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M79.2 34.0L79.2 82.0L44.8 82.0L44.8 34.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M88.9 34.3L122.4 34.3L122.4 66.7L88.9 66.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.5 159.2L261.0 159.2L261.0 169.8L248.5 169.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M58.1 113.3L68.9 113.3L68.9 124.2L58.1 124.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M30.0 117.4L30.1 103.6L37.0 103.6L37.0 117.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M394.7 154.1L416.5 154.1L416.5 185.6L394.7 185.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.8 176.4L152.8 166.1L158.7 166.1L158.7 176.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M96.1 379.0L105.9 379.0L105.9 386.5L96.1 386.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M74.2 229.5L74.2 219.5L79.8 219.5L79.8 229.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M503.2 224.1L538.8 224.1L538.8 264.0L503.2 264.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M350.1 355.3L350.1 345.1L355.9 345.1L355.9 355.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M223.4 337.8L233.6 337.8L233.6 343.7L223.4 343.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M68.8 141.9L68.8 131.6L74.7 131.6L74.7 141.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.0 76.9L262.0 76.9L262.0 82.6L252.0 82.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M59.8 137.4L59.8 127.2L65.7 127.2L65.7 137.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M307.3 340.6L307.3 330.4L313.2 330.4L313.2 340.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M338.8 390.1L338.8 379.9L344.7 379.9L344.7 390.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M421.5 158.6L421.5 144.9L428.5 144.9L428.5 158.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M194.1 347.4L194.1 337.1L199.9 337.1L199.9 347.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M258.0 172.9L268.0 172.9L268.0 178.6L258.0 178.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M547.5 267.4L547.5 253.6L554.5 253.6L554.5 267.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.0 118.2L262.0 118.2L262.0 123.8L252.0 123.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M84.3 285.9L95.2 285.9L95.2 296.6L84.3 296.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M125.3 36.2L158.6 36.2L158.6 57.2L125.3 57.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M187.5 257.6L197.5 257.6L197.5 263.4L187.5 263.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M294.0 320.6L304.0 320.6L304.0 326.4L294.0 326.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M484.5 37.1L494.5 37.1L494.5 42.9L484.5 42.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M67.3 176.4L67.3 166.1L73.2 166.1L73.2 176.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M235.5 148.1L245.5 148.1L245.5 153.9L235.5 153.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M86.1 114.8L86.1 104.7L91.9 104.7L91.9 114.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M541.8 243.5L555.7 243.5L555.7 250.5L541.8 250.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M331.2 254.5L370.2 254.5L370.2 293.5L331.2 293.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M506.3 79.2L506.3 65.3L513.2 65.3L513.2 79.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M125.9 226.5L148.1 226.5L148.1 254.0L125.9 254.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M517.5 280.9L517.5 267.1L524.5 267.1L524.5 280.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M485.2 265.9L496.8 265.9L496.8 276.1L485.2 276.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M356.1 52.6L356.1 42.4L361.9 42.4L361.9 52.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M489.7 132.8L489.7 122.7L495.3 122.7L495.3 132.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M309.4 174.9L320.1 174.9L320.1 185.6L309.4 185.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M56.8 170.4L56.8 160.1L62.7 160.1L62.7 170.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M166.4 72.0L166.4 62.0L172.1 62.0L172.1 72.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M348.6 314.5L348.6 296.5L360.4 296.5L360.4 314.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M239.9 167.3L239.9 157.2L245.6 157.2L245.6 167.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M72.3 372.1L83.2 372.1L83.2 382.9L72.3 382.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M157.4 390.0L157.4 380.0L163.1 380.0L163.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M251.9 355.5L251.9 345.5L257.6 345.5L257.6 355.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M516.7 94.5L516.7 84.5L522.3 84.5L522.3 94.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M487.0 113.7L496.5 113.7L496.5 119.3L487.0 119.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M245.6 60.1L256.4 60.1L256.4 70.9L245.6 70.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.6 60.1L163.4 60.1L163.4 70.9L152.6 70.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M259.1 104.3L269.9 104.3L269.9 115.2L259.1 115.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.6 35.6L42.4 35.6L42.4 56.4L21.6 56.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.8 101.3L152.8 91.2L158.7 91.2L158.7 101.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M301.5 152.6L311.5 152.6L311.5 158.4L301.5 158.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M259.4 57.4L281.6 57.4L281.6 73.6L259.4 73.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M279.6 159.9L279.6 149.6L285.4 149.6L285.4 159.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M296.2 179.6L306.3 179.6L306.3 185.4L296.2 185.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M36.5 274.0L65.0 274.0L65.0 296.5L36.5 296.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M373.2 258.6L386.8 258.6L386.8 265.4L373.2 265.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M215.2 307.9L225.3 307.9L225.3 313.6L215.2 313.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.6 99.1L333.6 88.9L339.4 88.9L339.4 99.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M491.8 235.6L491.8 225.4L497.7 225.4L497.7 235.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M462.7 275.3L462.7 265.2L468.3 265.2L468.3 275.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M77.1 128.3L77.1 118.2L82.9 118.2L82.9 128.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M431.5 148.4L478.5 148.4L478.5 195.6L431.5 195.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M365.1 43.8L375.4 43.8L375.4 49.7L365.1 49.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M304.4 64.8L314.6 64.8L314.6 70.7L304.4 70.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M86.3 391.9L86.3 378.1L93.2 378.1L93.2 391.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M74.8 243.1L74.8 232.9L80.7 232.9L80.7 243.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M142.6 103.9L142.6 90.1L149.4 90.1L149.4 103.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M379.1 268.6L389.9 268.6L389.9 279.4L379.1 279.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M383.1 292.5L383.1 282.5L388.9 282.5L388.9 292.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M51.7 98.7L69.3 98.7L69.3 110.3L51.7 110.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M508.0 97.4L555.0 97.4L555.0 144.6L508.0 144.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M274.5 100.2L284.5 100.2L284.5 105.8L274.5 105.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M292.5 188.6L302.5 188.6L302.5 194.4L292.5 194.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M50.2 241.5L50.2 231.5L55.8 231.5L55.8 241.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M186.1 352.0L204.9 352.0L204.9 362.5L186.1 362.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M212.1 355.3L212.1 345.1L217.9 345.1L217.9 355.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M293.8 109.6L293.8 99.4L299.7 99.4L299.7 109.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M188.4 75.0L211.6 75.0L211.6 105.6L188.4 105.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M382.1 236.6L394.4 236.6L394.4 246.9L382.1 246.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.6 229.8L482.0 229.8L482.0 244.0L465.6 244.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M265.4 101.3L265.4 91.2L271.1 91.2L271.1 101.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M398.1 326.4L398.1 316.1L403.9 316.1L403.9 326.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M407.5 256.5L454.5 256.5L454.5 303.5L407.5 303.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.6 371.6L42.4 371.6L42.4 392.4L21.6 392.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M489.7 145.5L489.7 135.5L495.3 135.5L495.3 145.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M390.6 360.1L390.6 349.9L396.4 349.9L396.4 360.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M161.9 162.4L184.1 162.4L184.1 178.6L161.9 178.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M489.3 241.6L500.2 241.6L500.2 252.4L489.3 252.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M212.1 341.3L212.1 331.2L217.9 331.2L217.9 341.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M532.4 171.0L532.4 161.0L538.1 161.0L538.1 171.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M317.6 285.1L328.4 285.1L328.4 295.9L317.6 295.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M506.2 45.8L506.2 35.7L511.8 35.7L511.8 45.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M320.8 235.6L320.8 225.4L326.7 225.4L326.7 235.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M187.3 182.4L187.3 172.1L193.2 172.1L193.2 182.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M82.6 101.5L82.6 70.0L108.9 70.0L108.9 101.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M220.5 330.4L220.5 316.6L227.5 316.6L227.5 330.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M54.3 255.9L65.2 255.9L65.2 266.6L54.3 266.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M28.2 81.0L28.2 59.0L41.8 59.0L41.8 81.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M178.3 211.6L178.3 201.4L184.2 201.4L184.2 211.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M506.4 62.6L506.4 48.9L513.1 48.9L513.1 62.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M374.9 309.0L374.9 299.0L380.6 299.0L380.6 309.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.0 296.6L344.5 296.6L344.5 306.9L333.0 306.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M265.4 124.1L275.6 124.1L275.6 129.9L265.4 129.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M40.1 113.7L52.4 113.7L52.4 123.8L40.1 123.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M541.5 147.4L551.5 147.4L551.5 153.1L541.5 153.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M364.0 75.1L364.0 63.4L372.0 63.4L372.0 75.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M127.6 110.7L127.6 96.8L134.4 96.8L134.4 110.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M119.8 162.1L119.8 151.9L125.7 151.9L125.7 162.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M477.2 139.9L486.8 139.9L486.8 145.6L477.2 145.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M341.1 40.8L351.4 40.8L351.4 46.7L341.1 46.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M374.1 324.0L374.1 314.0L379.9 314.0L379.9 324.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M501.5 353.5L530.0 353.5L530.0 376.0L501.5 376.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M399.5 329.2L452.0 329.2L452.0 371.8L399.5 371.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.4 47.8L266.1 47.8L266.1 54.7L252.4 54.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M23.3 97.9L23.3 84.1L30.2 84.1L30.2 97.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M175.4 390.0L175.4 380.0L181.1 380.0L181.1 390.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M262.3 353.4L262.3 343.1L268.2 343.1L268.2 353.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M443.3 145.1L443.3 131.4L450.2 131.4L450.2 145.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.6 247.8L482.0 247.8L482.0 262.0L465.6 262.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.6 111.0L21.6 101.0L27.4 101.0L27.4 111.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M128.6 158.4L139.4 158.4L139.4 169.1L128.6 169.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M186.6 48.1L186.6 37.9L192.4 37.9L192.4 48.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M459.0 145.1L459.0 131.4L466.0 131.4L466.0 145.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M391.5 203.1L391.5 188.9L398.5 188.9L398.5 203.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M33.2 85.8L48.5 85.8L48.5 100.8L33.2 100.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M301.5 202.1L311.5 202.1L311.5 207.9L301.5 207.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M223.5 115.9L223.5 102.1L230.5 102.1L230.5 115.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M482.5 148.4L529.5 148.4L529.5 195.6L482.5 195.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M390.6 346.5L390.6 336.5L396.4 336.5L396.4 346.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M186.2 301.3L209.3 301.3L209.3 326.2L186.2 326.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M194.1 294.1L194.1 283.9L199.9 283.9L199.9 294.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M537.7 371.6L558.3 371.6L558.3 392.4L537.7 392.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M285.0 55.9L295.0 55.9L295.0 61.6L285.0 61.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M500.2 276.8L500.2 266.7L505.8 266.7L505.8 276.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M277.5 352.1L277.5 338.4L284.5 338.4L284.5 352.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M187.5 228.4L197.5 228.4L197.5 234.1L187.5 234.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M60.0 240.4L70.0 240.4L70.0 246.1L60.0 246.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M330.0 237.4L330.0 223.6L337.0 223.6L337.0 237.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M343.4 79.5L343.4 69.5L349.1 69.5L349.1 79.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M102.1 118.2L102.1 104.3L108.9 104.3L108.9 118.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M509.2 276.8L509.2 266.7L514.8 266.7L514.8 276.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M26.8 140.9L37.2 140.9L37.2 146.1L26.8 146.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M180.0 192.4L190.0 192.4L190.0 198.1L180.0 198.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M398.8 258.1L398.8 247.9L404.7 247.9L404.7 258.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M285.0 64.9L295.0 64.9L295.0 70.6L285.0 70.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M506.1 94.6L506.1 84.4L511.9 84.4L511.9 94.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M187.5 163.1L197.5 163.1L197.5 168.9L187.5 168.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M43.3 228.1L43.3 217.9L49.2 217.9L49.2 228.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M236.9 325.9L259.1 325.9L259.1 342.1L236.9 342.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M273.6 54.0L273.6 44.0L279.4 44.0L279.4 54.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M499.3 145.6L499.3 135.4L505.2 135.4L505.2 145.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M398.5 16.0L445.5 16.0L445.5 80.2L398.5 80.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M116.1 172.1L138.4 172.1L138.4 203.4L116.1 203.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M165.6 85.6L165.6 75.4L171.4 75.4L171.4 85.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M416.9 324.0L416.9 314.0L422.6 314.0L422.6 324.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M382.3 222.1L382.3 211.9L388.2 211.9L388.2 222.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.9 183.0L248.9 173.0L254.6 173.0L254.6 183.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M72.3 104.3L83.2 104.3L83.2 115.2L72.3 115.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M137.8 117.1L137.8 106.9L143.7 106.9L143.7 117.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.8 107.2L157.2 107.2L157.2 112.3L146.8 112.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M380.1 355.3L380.1 345.1L385.9 345.1L385.9 355.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M304.4 53.6L314.6 53.6L314.6 59.4L304.4 59.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M541.8 214.9L554.2 214.9L554.2 225.1L541.8 225.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M471.3 264.9L482.2 264.9L482.2 275.6L471.3 275.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.0 391.9L252.0 378.1L259.0 378.1L259.0 391.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M373.5 295.9L373.5 282.1L380.5 282.1L380.5 295.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M331.3 220.6L331.3 210.4L337.2 210.4L337.2 220.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M261.6 378.0L261.6 368.0L267.4 368.0L267.4 378.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M178.3 270.1L178.3 259.9L184.2 259.9L184.2 270.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M118.2 74.5L139.2 74.5L139.2 94.0L118.2 94.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M51.5 85.0L72.5 85.0L72.5 95.5L51.5 95.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M309.6 85.8L319.9 85.8L319.9 91.7L309.6 91.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M112.1 97.2L124.4 97.2L124.4 107.3L112.1 107.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.5 353.5L494.0 353.5L494.0 376.0L465.5 376.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M397.5 220.1L397.5 206.4L404.5 206.4L404.5 220.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M356.9 92.3L379.1 92.3L379.1 119.7L356.9 119.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <text x="23.3" y="47.5" font-size="10.5" font-weight="600" fill="#333">Stromversorgung</text>
        <text x="23.3" y="161.5" font-size="10.5" font-weight="600" fill="#333">Begrenzer</text>
        <text x="23.3" y="293.5" font-size="10.5" font-weight="600" fill="#333">Pico 2</text>
        <text x="101.3" y="161.5" font-size="10.5" font-weight="600" fill="#333">Hybrid</text>
        <text x="161.3" y="47.5" font-size="10.5" font-weight="600" fill="#333">Codec</text>
        <text x="209.3" y="323.5" font-size="10.5" font-weight="600" fill="#333">Mikrofon</text>
        <text x="239.3" y="47.5" font-size="10.5" font-weight="600" fill="#333">Empfänger</text>
        <text x="239.3" y="155.5" font-size="10.5" font-weight="600" fill="#333">Synthesizer</text>
        <text x="293.3" y="323.5" font-size="8.5" font-weight="600" fill="#333">Kopfhörer</text>
        <text x="308.3" y="221.5" font-size="10.5" font-weight="600" fill="#333">Hüllkurve</text>
        <text x="347.3" y="323.5" font-size="10.5" font-weight="600" fill="#333">Taste</text>
        <text x="389.3" y="47.5" font-size="10.5" font-weight="600" fill="#333">HF-Ausgang</text>
        <text x="395.3" y="323.5" font-size="10.5" font-weight="600" fill="#333">Bedienung</text>
        <text x="398.3" y="215.5" font-size="10.5" font-weight="600" fill="#333">Endstufe</text>
        <line x1="74.5" y1="226.4" x2="456.0" y2="237.6" stroke="#b3541e" stroke-width="1.6"/>
        <path d="M456.0 237.6L447.1 233.3L446.9 241.3Z" fill="#b3541e"/>
        <path d="M74.5 226.4L83.4 230.7L83.6 222.7Z" fill="#b3541e"/>
        <rect x="171.2" y="208.7" width="96.5" height="17" rx="3" fill="#fff"/>
        <text x="219.5" y="220.7" text-anchor="middle" font-size="11" fill="#333">137 mm Abstand</text>
        <circle cx="33.8" cy="199.3" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="33.8" y="203.3" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">1</text>
        <circle cx="465.6" cy="229.8" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="465.6" y="233.8" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">2</text>
        <circle cx="333.0" cy="296.6" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="333.0" y="300.6" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">3</text>
        <circle cx="373.2" cy="258.6" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="373.2" y="262.6" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">4</text>
        <circle cx="317.9" cy="49.9" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="317.9" y="53.9" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">5</text>
        <circle cx="287.5" cy="166.0" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="287.5" y="170.0" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">6</text>
        <circle cx="482.5" cy="148.4" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="482.5" y="152.4" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">7</text>
        <circle cx="125.3" cy="43.6" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="125.3" y="47.6" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">8</text>
        <circle cx="394.7" cy="154.1" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="394.7" y="158.1" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">9</text>
        <text x="20.0" y="24.0" font-size="11">hinten: Stromanschluss, Antenne (BNC)</text>
        <text x="20.0" y="416.0" font-size="11">vorne: Mikrofon, Kopfhörer, Taste, Drehgeber und Tasten · links: USB des Pico 2</text>
      </g>
    </svg>
  </div>
  <figcaption>Grundriss: Funktionsgruppen und die neun kritischen Stellen.</figcaption>
</figure>

1. **Begrenzer:** An seinem Eingang dürfen bei 5 W höchstens 16 mV vom
   Sendesignal ankommen, das am Ausgang 22 V Spitze hat. Er sitzt deshalb am
   linken Rand, im Rahmen für ein Abschirmblech.
2. **Endstufe:** Beim Abschalten springt ein Strom von bis zu 1,5 A in wenigen
   Nanosekunden vom Transistor in den Kondensator C805. Die Schleife
   dazwischen muss klein sein, der Drainknoten auch: Jeder Quadratzentimeter
   Kupfer bringt 20 pF dazu und verstimmt die Stufe.
3. **Hüllkurvenwandler:** Er schaltet mit 384 kHz und steilen Flanken.
   Seine 37. Oberwelle liegt bei 14,208 MHz, mitten im Band.
4. **Strommessung:** Der 0,1-Ω-Shunt bekommt eigene Messleitungen direkt von
   seinen Pads, sonst misst der Widerstand der Leiterbahn mit.
5. **Empfänger:** Mischer und I/Q-Verstärker arbeiten mit Mikrovolt. Takte und
   Digitalleitungen bleiben fern.
6. **Si5351 und Takte:** Die längsten Taktleitungen werden 160 mm und länger
   und sind bei diesen Flanken schon HF-Leitungen: über durchgehender Masse,
   ohne Abzweige, nie parallel zu empfindlichen Signalen.
7. **Tiefpass:** Er dämpft die zweite Oberwelle um 45 dB und die dritte um
   73 dB, aber nur, wenn nichts vom Eingang am Filter vorbei zum Ausgang
   koppelt. Deshalb ist er als U angeordnet, Ein- und Ausgang liegen weit
   auseinander.
8. **Stromversorgung:** Der 5-V-Regler setzt bis 1,3 W in Wärme um und kühlt
   über mindestens 4 cm² Kupfer.
9. **Sende-Empfangs-Relais:** Beim Senden hört der Empfänger über einen
   Abgriff 60 dB unter der Antennenleitung mit, für die Selbstkalibrierung.
   Übersprechen auf der Platine muss deutlich darunter bleiben.

Neu sind vier 1-nF-Kondensatoren direkt an den Kontakten der Buchsen für
Mikrofon und Taste. Sie leiten HF, die die Kabel einfangen, schon an der
Buchse nach Masse ab. Wie das Layout an den einzelnen Stellen aussehen muss,
steht im
[Layout-Leitfaden](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/LAYOUT.md)
(englisch).

Als Nächstes route ich die Platine, baue den Schnelltest auf und gehe parallel
den Schaltplan durch.

## Update vom 04.12.2026
{: .update #update-2026-12-04}

Aus einem Band sind vier geworden: 80, 40, 20 und 10 m sitzen jetzt auf der
Entwicklungsplatine. Gebaut ist weiter nichts, aber die Platine ist neu
platziert, und zwei Fragen sind nachgerechnet: Wie viel Kopplung verträgt der
Tiefpass, und braucht die Endstufe einen Kühlkörper?

### Vier Bänder

Statt steckbarer Bandmodule hat jedes Band sein eigenes Klasse-E-Netzwerk,
einen Tiefpass und einen Bandpass, jeweils hinter einem Relais. Im HF-Weg gibt
es damit keine Steckverbinder, und jedes Band lässt sich auf derselben Platine
testen. Bestückt werden zuerst 20 und 10 m, denn 10 m ist das anspruchsvollste
Band. 11 m empfängt das Gerät über die Filter von 10 m, Senden ist dort per
Lötbrücke und in der Firmware gesperrt.

| Band | Leistung bei 11 V | Wirkungsgrad | IMD3 nach Vorverzerrung |
|---|---|---|---|
| 80 m | 5,0–5,6 W | 80–83 % | −62,9 dBc |
| 40 m | 5,0–6,0 W | 82–83 % | −61,0 dBc |
| 20 m | 5,2–5,6 W | 83–84 % | −52,1 dBc |
| 10 m | 5,4–6,2 W | 81–84 % | −47,2 dBc |

Die unteren Bänder sind die saubereren: Je höher das Band, desto stärker wirkt
die spannungsabhängige Kapazität der Transistoren. Auch 10 m bleibt nach der
Vorverzerrung 53 dB unter der Spitzenleistung.

### Kopplung am Tiefpass

Jeder Tiefpass dämpft die zweite Oberwelle seines Bandes um 40 dB und mehr,
aber nur, wenn nichts an ihm vorbei koppelt. Genau das tun die Relais: Ihre
Kontakte für Eingang und Ausgang liegen dicht beieinander. Ich habe
nachgerechnet, wie viel Kapazität vom Eingang zum Ausgang erlaubt ist.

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

Bis etwa 1 pF ändert sich wenig, bei 2 pF erreicht 10 m −62 dBc, knapp am
Ziel. Nach der Isolationskurve im Datenblatt koppelt ein Relais mit etwa
0,09 pF von Kontakt zu Kontakt, alle vier zusammen mit 0,35 pF. Ein Relais je
Filter reicht also, den Rest des Budgets bekommt das Kupfer. Die Täler in den
Kurven entstehen, wo sich der Weg am Filter vorbei und der Weg durchs Filter
teilweise aufheben. Darauf verlassen kann man sich nicht.

Auch die Ringkerne eines Filters dürfen sich kaum sehen: Der Kopplungsfaktor
der beiden äußeren muss unter 0,015 bleiben. Stehend, mit dem mittleren quer
dazwischen, kommen sie auf etwa 0,0001.

Beim Sende-Empfangs-Relais (Stelle 9) liegt der Abgriff für die
Selbstkalibrierung 65 dB unter der Antennenleitung, nicht 60 dB. Das Relais
selbst lässt das Sendesignal je nach Band 1,5 bis 8 dB unter diesem Abgriff
zum Empfänger durch. Das stört nicht: Diese Kopplung ist linear und bleibt
während des Sendens gleich, die Kalibrierung rechnet sie heraus.

### Kühlkörper? Nein

Die drei BS170 sitzen ohne Kühlkörper auf der Platine. Ob das reicht, habe ich
für jedes Band durchgerechnet, an 50 Ω und an Fehlanpassung bis SWR 3, mit
Dauerträger und heißem Transistor.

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
  <figcaption>Ungünstigster Fall über Frequenz und Phase der Reflexion.</figcaption>
</figure>

An einer passenden Antenne verliert jeder Transistor höchstens 0,4 W. Die
Sperrschicht erreicht bei 40 °C Umgebung etwa 100 °C, erlaubt sind 150 °C. Ein
Kühlkörper ist also nicht nötig. Bei einem langen Träger in eine schlechte
Antenne wird es aber zu warm, bei SWR 2 sind es bis zu 1,1 W je Transistor.
Dafür bekommt die Firmware zwei Grenzen:

- **Spannung:** Die Drainspitze bleibt unter 54 V, 90 % der 60 V, die der
  BS170 verträgt. Volle Leistung gibt es bis SWR 2,0 auf 80 m, 1,8 auf 20 m,
  1,4 auf 10 m und 1,3 auf 40 m. Darüber nimmt die Firmware die
  Hüllkurvenspannung zurück, über SWR 3 bis auf etwa 1 W.
- **Wärme:** Die Firmware misst Strom und Spannung der Endstufe sowie Vor- und
  Rücklauf und hält den Verlust im Mittel unter 1,5 W, 0,5 W je Transistor.
  SSB erreicht diese Grenze nicht, CW, FT8, AM oder FM an einer schlechten
  Antenne schon.

Ein Temperatursensor direkt an den Transistoren passt zusätzlich auf.

### Die Platine, neu platziert

Alle Ringkerne stehen jetzt, beide Drahtenden auf Pads unter dem Kern. So
passen die Tiefpässe über die Netzwerke der Endstufe, und die Platine wächst
für die drei zusätzlichen Bänder nur von 180 × 120 auf 225 × 120 mm. Darauf
sitzen 331 Bauteile, die von 80 und 40 m bleiben vorerst unbestückt.

<figure class="abb klein">
  <a href="/assets/2026-12-03-openshortwave-erst-gerechnet-dann-gebaut/02-platine-3d-20-und-10-m.jpg">
    <img src="/assets/2026-12-03-openshortwave-erst-gerechnet-dann-gebaut/02-platine-3d-20-und-10-m.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben, bestückt für 20 und 10 m: rechts die stehenden Ringkerne der beiden Tiefpässe und Endstufen-Netzwerke, daneben die weißen Relais, in den Reihen von 80 und 40 m nur die leeren Pads">
  </a>
  <figcaption>Bestückt für 20 und 10 m.</figcaption>
</figure>

<figure class="abb klein">
  <a href="/assets/2026-12-03-openshortwave-erst-gerechnet-dann-gebaut/03-platine-3d-alle-baender.jpg">
    <img src="/assets/2026-12-03-openshortwave-erst-gerechnet-dann-gebaut/03-platine-3d-alle-baender.jpg"
         alt="3D-Ansicht der Entwicklungsplatine von oben mit allen vier Bändern: rechts oben vier Reihen Tiefpässe mit stehenden Ringkernen, darunter vier Endstufen-Netzwerke, dazwischen und daneben dreizehn weiße Relais">
  </a>
  <figcaption>Mit allen vier Bändern.</figcaption>
</figure>

Alle 3D-Modelle liegen jetzt im Repository, auch die der Würth-Teile und für
jeden Ringkern ein Modell mit seiner Windungszahl. Wer das KiCad-Projekt
öffnet, sieht die ganze Platine.

<figure class="abb">
  <div class="rahmen">
    <svg viewBox="0 0 580 356" role="img"
         aria-label="Grundriss der Entwicklungsplatine, 225 mal 120 Millimeter, von oben. Hinten von links nach rechts: Stromversorgung, Codec, Empfänger, Bandpass, HF-Ausgang mit Relais und Antennenbuchse, ganz rechts der Tiefpass. In der Mitte: links der Begrenzer im Rahmen des Abschirmblechs, daneben der Hybrid, in der Mitte Synthesizer und Hüllkurve, rechts die Endstufe mit dem Relaistreiber darüber und den Netzwerken der vier Bänder daneben. Vorne: Pico 2, Mikrofon, Kopfhörer, Taste und Bedienung. Zwischen Begrenzer und Endstufe liegen 142 Millimeter. Die Teile von 80 und 40 Meter sind gestrichelt, sie werden zunächst nicht bestückt. Neun nummerierte Punkte markieren die kritischen Stellen.">
      <g font-family="system-ui, sans-serif" font-size="12" fill="#555">
        <rect x="20.0" y="34.0" width="540.0" height="288.0" rx="7.2" fill="#fff" stroke="#333" stroke-width="1.5"/>
        <rect x="21.6" y="35.6" width="107.2" height="83.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="21.6" y="126.8" width="59.2" height="97.6" fill="#f6e6da" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="21.6" y="232.4" width="145.6" height="88.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="84.0" y="126.8" width="73.6" height="97.6" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <rect x="132.0" y="35.6" width="59.2" height="64.0" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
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
        <rect x="441.6" y="35.6" width="116.8" height="131.2" fill="none" stroke="#8a8a85" stroke-width="1" stroke-dasharray="4 3"/>
        <path d="M259.4 209.2L290.6 209.2L290.6 240.4L259.4 240.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M512.2 94.3L523.2 94.3L523.2 99.8L512.2 99.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M57.8 119.1L57.8 110.9L62.6 110.9L62.6 119.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M402.6 101.9L410.2 101.9L410.2 106.5L402.6 106.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M215.1 129.4L223.3 129.4L223.3 134.2L215.1 134.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M206.8 101.3L214.8 101.3L214.8 105.9L206.8 105.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M405.2 289.6L428.0 289.6L428.0 307.6L405.2 307.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.6 51.3L333.6 41.9L340.0 41.9L340.0 51.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M518.4 240.6L518.4 229.6L523.9 229.6L523.9 240.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M480.3 41.3L491.4 41.3L491.4 46.8L480.3 46.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M103.5 317.6L103.5 309.6L108.1 309.6L108.1 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M205.6 320.3L205.6 309.3L211.2 309.3L211.2 320.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.3 302.0L21.3 246.6L150.5 246.6L150.5 302.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M303.3 266.0L303.3 258.0L307.9 258.0L307.9 266.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M106.9 133.5L115.5 133.5L115.5 142.1L106.9 142.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.5 104.2L375.7 104.2L375.7 109.0L367.5 109.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M241.5 242.0L241.5 234.0L246.1 234.0L246.1 242.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.0 189.5L162.0 189.5L162.0 194.1L154.0 194.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.6 94.5L242.6 86.3L247.4 86.3L247.4 94.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M178.0 46.7L178.0 35.7L183.6 35.7L183.6 46.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.5 154.5L257.1 154.5L257.1 163.1L248.5 163.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M521.9 141.7L557.4 141.7L557.4 158.5L521.9 158.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M21.3 35.3L37.9 35.3L37.9 51.9L21.3 51.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M173.7 279.8L173.7 271.8L178.3 271.8L178.3 279.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M273.3 257.2L273.3 242.8L282.7 242.8L282.7 257.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M115.9 54.9L124.5 54.9L124.5 63.5L115.9 63.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M370.3 205.5L378.9 205.5L378.9 214.1L370.3 214.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M86.5 76.1L96.3 76.1L96.3 84.3L86.5 84.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M96.2 317.7L96.2 309.5L101.0 309.5L101.0 317.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M503.0 167.8L503.0 132.3L519.8 132.3L519.8 167.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M408.3 276.2L408.3 268.2L412.9 268.2L412.9 276.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M426.8 131.1L426.8 122.9L431.6 122.9L431.6 131.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.5 111.2L376.9 111.2L376.9 117.6L367.5 117.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M213.8 289.5L213.8 281.3L218.6 281.3L218.6 289.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M51.4 127.7L59.4 127.7L59.4 132.3L51.4 132.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 203.0L453.4 191.9L459.0 191.9L459.0 203.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M485.2 134.0L496.3 134.0L496.3 139.6L485.2 139.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M87.2 190.5L87.2 182.3L92.0 182.3L92.0 190.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M240.8 278.7L240.8 270.5L245.6 270.5L245.6 278.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 184.1L461.2 173.1L466.8 173.1L466.8 184.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M395.5 227.8L382.4 227.8L382.4 216.4L395.5 216.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.5 40.4L376.9 40.4L376.9 46.8L367.5 46.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M147.9 317.6L147.9 309.6L152.5 309.6L152.5 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M53.1 182.0L53.1 174.0L57.7 174.0L57.7 182.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M217.5 106.0L225.7 106.0L225.7 110.8L217.5 110.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M317.6 207.9L317.6 199.7L322.4 199.7L322.4 207.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M109.6 95.3L109.6 84.3L115.2 84.3L115.2 95.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M428.8 207.6L451.2 207.6L451.2 232.8L428.8 232.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M206.5 45.0L217.5 45.0L217.5 50.6L206.5 50.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M426.8 103.5L426.8 95.3L431.6 95.3L431.6 103.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.0 96.3L333.0 86.9L339.4 86.9L339.4 96.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M195.9 138.2L195.9 130.2L200.5 130.2L200.5 138.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M300.9 239.6L300.9 231.6L305.5 231.6L305.5 239.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.3 56.9L425.3 45.9L430.7 45.9L430.7 56.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M480.3 102.0L491.4 102.0L491.4 107.5L480.3 107.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M419.7 120.2L419.7 112.2L424.3 112.2L424.3 120.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M480.3 71.7L491.4 71.7L491.4 77.2L480.3 77.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M173.6 291.0L173.6 282.9L178.4 282.9L178.4 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M495.4 130.0L495.4 102.1L508.2 102.1L508.2 130.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M339.4 190.8L367.8 190.8L367.8 222.8L339.4 222.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M317.1 284.0L317.1 276.0L321.7 276.0L321.7 284.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M44.5 308.9L54.3 308.9L54.3 317.1L44.5 317.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M22.4 226.0L45.2 226.0L45.2 244.0L22.4 244.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M131.6 242.1L131.6 233.9L136.4 233.9L136.4 242.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M228.4 94.1L236.4 94.1L236.4 98.7L228.4 98.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M296.1 252.8L296.1 244.8L300.7 244.8L300.7 252.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M341.7 92.8L349.9 92.8L349.9 97.6L341.7 97.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M233.2 58.7L241.2 58.7L241.2 63.3L233.2 63.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M135.3 64.4L135.3 56.4L139.9 56.4L139.9 64.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 189.1L516.1 189.1L516.1 205.8L469.0 205.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.6 222.9L146.6 214.7L151.4 214.7L151.4 222.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 221.8L518.4 210.8L523.9 210.8L523.9 221.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M245.2 165.5L253.2 165.5L253.2 170.1L245.2 170.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M82.5 108.2L82.5 100.2L87.1 100.2L87.1 108.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M47.5 216.3L56.1 216.3L56.1 224.9L47.5 224.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M226.0 288.5L226.0 277.5L231.6 277.5L231.6 288.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.2 70.1L425.2 59.1L430.8 59.1L430.8 70.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M296.7 80.6L314.5 80.6L314.5 102.6L296.7 102.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 208.0L516.1 208.0L516.1 224.6L469.0 224.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M81.4 97.7L81.4 86.7L87.0 86.7L87.0 97.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M428.8 179.8L451.2 179.8L451.2 205.0L428.8 205.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 203.0L518.4 191.9L523.9 191.9L523.9 203.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.8 129.3L367.8 119.9L374.2 119.9L374.2 129.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M126.2 87.9L126.2 79.7L131.0 79.7L131.0 87.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M104.7 188.0L122.5 188.0L122.5 210.0L104.7 210.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M415.8 133.7L433.2 133.7L433.2 158.9L415.8 158.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M53.5 99.9L62.1 99.9L62.1 108.5L53.5 108.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M363.4 166.0L399.0 166.0L399.0 182.8L363.4 182.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M218.1 87.8L218.1 79.8L222.7 79.8L222.7 87.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M255.9 75.4L264.1 75.4L264.1 80.2L255.9 80.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M64.4 72.4L81.2 72.4L81.2 80.8L64.4 80.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M118.0 82.1L118.0 71.1L123.6 71.1L123.6 82.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M197.6 75.9L197.6 67.7L202.4 67.7L202.4 75.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M41.8 121.7L41.8 110.7L47.4 110.7L47.4 121.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M512.2 64.0L523.2 64.0L523.2 69.5L512.2 69.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M525.4 124.6L536.4 124.6L536.4 130.2L525.4 130.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M542.1 35.3L558.7 35.3L558.7 51.9L542.1 51.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.3 49.0L493.2 49.0L493.2 61.8L465.3 61.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M22.4 109.0L39.2 109.0L39.2 117.4L22.4 117.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M371.7 224.6L371.7 216.6L376.3 216.6L376.3 224.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M70.3 83.1L78.9 83.1L78.9 91.7L70.3 91.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M412.5 113.0L412.5 105.0L417.1 105.0L417.1 113.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M199.3 91.8L210.3 91.8L210.3 97.4L199.3 97.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M214.0 263.3L222.0 263.3L222.0 267.9L214.0 267.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M117.3 164.6L117.3 156.6L121.9 156.6L121.9 164.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M182.7 277.0L190.9 277.0L190.9 281.8L182.7 281.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M126.2 147.9L126.2 139.7L131.0 139.7L131.0 147.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M316.4 294.9L316.4 286.7L321.2 286.7L321.2 294.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M300.8 182.1L300.8 173.9L305.6 173.9L305.6 182.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M49.6 121.7L49.6 110.7L55.2 110.7L55.2 121.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.9 58.6L261.1 58.6L261.1 63.4L252.9 63.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M300.7 194.3L310.5 194.3L310.5 202.5L300.7 202.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M133.5 136.7L151.3 136.7L151.3 149.7L133.5 149.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 170.3L516.1 170.3L516.1 186.9L469.0 186.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M518.4 184.1L518.4 173.1L523.9 173.1L523.9 184.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M267.2 44.1L267.2 35.9L272.0 35.9L272.0 44.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M237.4 256.1L245.4 256.1L245.4 260.7L237.4 260.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M27.2 71.6L27.2 54.0L38.0 54.0L38.0 71.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M309.2 120.9L309.2 112.7L314.0 112.7L314.0 120.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M251.6 193.5L251.6 185.3L256.4 185.3L256.4 193.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M233.2 51.5L241.2 51.5L241.2 56.1L233.2 56.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M41.5 100.1L51.3 100.1L51.3 108.3L41.5 108.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M75.2 108.3L75.2 100.1L80.0 100.1L80.0 108.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M34.4 188.7L34.4 180.5L39.2 180.5L39.2 188.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M343.0 35.8L365.4 35.8L365.4 61.0L343.0 61.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M300.1 220.5L308.7 220.5L308.7 229.1L300.1 229.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M398.5 236.1L407.1 236.1L407.1 244.7L398.5 244.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M197.6 291.0L197.6 282.9L202.4 282.9L202.4 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M376.5 49.0L384.7 49.0L384.7 53.8L376.5 53.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M315.7 176.3L325.5 176.3L325.5 184.5L315.7 184.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M276.2 86.1L276.2 77.9L281.0 77.9L281.0 86.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M176.2 253.1L184.2 253.1L184.2 257.7L176.2 257.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.6 206.7L146.6 198.5L151.4 198.5L151.4 206.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M260.2 242.9L269.4 242.9L269.4 251.1L260.2 251.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M395.5 199.0L382.4 199.0L382.4 187.6L395.5 187.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M104.9 35.8L131.5 35.8L131.5 52.6L104.9 52.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M510.3 49.0L538.2 49.0L538.2 61.8L510.3 61.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M364.4 234.9L364.4 226.7L369.2 226.7L369.2 234.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M24.3 89.9L38.5 89.9L38.5 99.3L24.3 99.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 203.0L461.2 191.9L466.8 191.9L466.8 203.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M40.6 97.6L40.6 72.4L61.8 72.4L61.8 97.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M159.9 309.2L159.9 301.2L164.5 301.2L164.5 309.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M217.5 70.0L225.7 70.0L225.7 74.8L217.5 74.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M170.0 45.3L170.0 37.1L174.8 37.1L174.8 45.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M401.2 207.6L423.6 207.6L423.6 232.8L401.2 232.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M153.2 45.3L153.2 37.1L158.0 37.1L158.0 45.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M34.5 177.8L34.5 169.8L39.1 169.8L39.1 177.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M44.1 185.6L44.1 177.6L48.7 177.6L48.7 185.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M68.6 204.9L68.6 196.7L73.4 196.7L73.4 204.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M426.9 114.2L426.9 106.2L431.5 106.2L431.5 114.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M373.4 193.5L373.4 185.3L378.2 185.3L378.2 193.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M379.4 46.5L379.4 38.3L384.2 38.3L384.2 46.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M410.8 62.3L418.8 62.3L418.8 66.9L410.8 66.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M221.4 136.6L231.4 136.6L231.4 145.0L221.4 145.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M154.0 137.3L162.0 137.3L162.0 141.9L154.0 141.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M237.4 263.3L245.4 263.3L245.4 267.9L237.4 267.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M105.1 54.9L113.7 54.9L113.7 63.5L105.1 63.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M89.2 97.7L89.2 86.7L94.8 86.7L94.8 97.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M210.4 142.1L218.4 142.1L218.4 146.7L210.4 146.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M25.8 75.4L38.0 75.4L38.0 87.4L25.8 87.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M227.6 131.7L227.6 123.5L232.4 123.5L232.4 131.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M284.0 291.0L284.0 282.9L288.8 282.9L288.8 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M99.8 136.5L99.8 128.3L104.6 128.3L104.6 136.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M284.1 44.2L292.3 44.2L292.3 49.0L284.1 49.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M192.4 122.9L200.4 122.9L200.4 127.5L192.4 127.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M292.9 212.5L303.9 212.5L303.9 217.9L292.9 217.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M31.5 201.8L31.5 193.8L36.1 193.8L36.1 201.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 221.8L461.2 210.8L466.8 210.8L466.8 221.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M212.5 90.3L221.1 90.3L221.1 98.9L212.5 98.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M525.4 94.3L536.4 94.3L536.4 99.8L525.4 99.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M463.2 68.0L440.8 68.0L440.8 42.8L463.2 42.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M526.5 160.6L537.5 160.6L537.5 166.1L526.5 166.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M26.0 161.2L78.8 161.2L78.8 214.0L26.0 214.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M453.4 221.8L453.4 210.8L459.0 210.8L459.0 221.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M432.3 43.4L432.3 35.4L436.9 35.4L436.9 43.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M267.2 175.6L298.4 175.6L298.4 206.8L267.2 206.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M221.7 299.0L221.7 291.0L226.3 291.0L226.3 299.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M26.8 134.4L46.8 134.4L46.8 154.4L26.8 154.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M465.3 79.3L493.2 79.3L493.2 92.2L465.3 92.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M405.4 133.7L413.4 133.7L413.4 138.3L405.4 138.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M542.1 304.1L558.7 304.1L558.7 320.7L542.1 320.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.5 233.7L257.1 233.7L257.1 242.3L248.5 242.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M180.4 271.1L180.4 260.1L186.0 260.1L186.0 271.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M367.8 58.5L367.8 49.1L374.2 49.1L374.2 58.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M49.4 143.1L49.4 134.9L54.2 134.9L54.2 143.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M247.9 253.5L270.9 253.5L270.9 270.5L247.9 270.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M293.2 242.3L293.2 231.3L298.8 231.3L298.8 242.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M461.2 240.6L461.2 229.6L466.8 229.6L466.8 240.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M240.9 215.6L240.9 207.6L245.5 207.6L245.5 215.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 184.1L453.4 173.1L459.0 173.1L459.0 184.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M284.1 70.4L284.1 62.4L288.7 62.4L288.7 70.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M425.8 88.1L433.8 88.1L433.8 92.7L425.8 92.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.8 66.8L173.2 66.8L173.2 91.2L154.8 91.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M308.2 134.1L336.6 134.1L336.6 163.1L308.2 163.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M136.4 75.3L136.4 67.1L141.2 67.1L141.2 75.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M467.1 41.3L478.2 41.3L478.2 46.8L467.1 46.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M153.8 152.7L153.8 144.5L158.6 144.5L158.6 152.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M224.7 50.0L224.7 42.0L229.3 42.0L229.3 50.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M467.1 102.0L478.2 102.0L478.2 107.5L467.1 107.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M384.4 163.8L384.4 152.6L390.0 152.6L390.0 163.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.9 49.6L261.1 49.6L261.1 54.4L252.9 54.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.3 109.7L493.2 109.7L493.2 122.5L465.3 122.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M96.9 103.4L96.9 95.4L101.5 95.4L101.5 103.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M61.9 235.5L70.5 235.5L70.5 244.1L61.9 244.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M205.6 293.9L213.6 293.9L213.6 298.5L205.6 298.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M87.9 68.8L96.1 68.8L96.1 73.6L87.9 73.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M337.5 266.0L337.5 258.0L342.1 258.0L342.1 266.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M98.6 66.4L115.4 66.4L115.4 82.0L98.6 82.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M321.3 90.2L330.7 90.2L330.7 96.6L321.3 96.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M234.8 131.7L234.8 123.5L239.6 123.5L239.6 131.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M376.4 289.6L399.2 289.6L399.2 307.6L376.4 307.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M145.0 46.7L145.0 35.7L150.6 35.7L150.6 46.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M75.1 34.1L102.7 34.1L102.7 64.2L75.1 64.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M65.0 123.9L65.0 115.7L69.8 115.7L69.8 123.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M287.8 51.5L297.0 51.5L297.0 59.7L287.8 59.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M219.3 278.6L219.3 270.6L223.9 270.6L223.9 278.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M322.4 269.1L322.4 260.9L327.2 260.9L327.2 269.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M453.4 240.6L453.4 229.6L459.0 229.6L459.0 240.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M159.9 299.0L159.9 291.0L164.5 291.0L164.5 299.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.7 307.4L152.7 299.4L157.3 299.4L157.3 307.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M203.1 150.2L203.1 142.2L207.7 142.2L207.7 150.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M467.1 71.7L478.2 71.7L478.2 77.2L467.1 77.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M64.3 93.9L72.9 93.9L72.9 102.5L64.3 102.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M463.2 98.3L440.8 98.3L440.8 73.1L463.2 73.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M241.0 147.5L249.0 147.5L249.0 152.1L241.0 152.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M308.8 35.8L331.2 35.8L331.2 61.0L308.8 61.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M96.9 144.5L114.7 144.5L114.7 169.5L96.9 169.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.0 226.8L516.1 226.8L516.1 243.4L469.0 243.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M72.2 119.1L72.2 110.9L77.0 110.9L77.0 119.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M125.8 71.2L133.8 71.2L133.8 77.2L125.8 77.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M201.7 54.9L210.3 54.9L210.3 63.5L201.7 63.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M395.5 213.4L382.4 213.4L382.4 202.0L395.5 202.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M52.3 189.5L62.1 189.5L62.1 197.7L52.3 197.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M25.4 101.6L33.8 101.6L33.8 105.6L25.4 105.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M421.4 260.2L429.8 260.2L429.8 286.9L421.4 286.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M334.4 173.7L334.4 165.5L339.2 165.5L339.2 173.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M173.0 292.1L203.0 292.1L203.0 322.0L173.0 322.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M67.6 319.1L67.6 308.1L73.2 308.1L73.2 319.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M425.1 43.4L425.1 35.4L429.7 35.4L429.7 43.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M242.6 292.1L272.6 292.1L272.6 322.0L242.6 322.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M56.5 304.5L65.1 304.5L65.1 313.1L56.5 313.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M238.0 154.7L246.0 154.7L246.0 159.3L238.0 159.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M283.4 292.1L313.4 292.1L313.4 322.0L283.4 322.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M376.4 128.1L376.4 119.9L381.2 119.9L381.2 128.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M251.5 143.7L260.1 143.7L260.1 152.3L251.5 152.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M206.8 68.3L214.8 68.3L214.8 72.9L206.8 72.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M333.3 63.4L341.5 63.4L341.5 68.2L333.3 68.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M541.8 160.6L552.9 160.6L552.9 166.1L541.8 166.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M148.0 160.7L156.0 160.7L156.0 165.3L148.0 165.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M257.7 101.0L257.7 93.0L262.3 93.0L262.3 101.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M175.4 98.1L175.4 89.9L180.2 89.9L180.2 98.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M365.4 302.7L323.8 302.7L323.8 271.7L365.4 271.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M252.9 67.0L261.1 67.0L261.1 71.8L252.9 71.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M412.5 131.0L412.5 123.0L417.1 123.0L417.1 131.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M125.0 90.2L133.4 90.2L133.4 94.2L125.0 94.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M308.0 291.0L308.0 282.9L312.8 282.9L312.8 291.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M495.4 99.7L495.4 71.8L508.2 71.8L508.2 99.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M154.0 212.9L162.0 212.9L162.0 217.5L154.0 217.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M419.6 107.1L419.6 98.9L424.4 98.9L424.4 107.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M85.6 308.8L93.6 308.8L93.6 314.8L85.6 314.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M225.4 86.9L233.4 86.9L233.4 91.5L225.4 91.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M510.3 79.3L538.2 79.3L538.2 92.2L510.3 92.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M110.7 317.6L110.7 309.6L115.3 309.6L115.3 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M273.4 259.7L281.4 259.7L281.4 264.3L273.4 264.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M463.2 162.7L440.8 162.7L440.8 137.5L463.2 137.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M275.0 318.9L275.0 310.7L279.8 310.7L279.8 318.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M248.0 281.1L248.0 272.9L252.8 272.9L252.8 281.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M510.3 109.7L538.2 109.7L538.2 122.5L510.3 122.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M259.0 194.9L259.0 183.9L264.6 183.9L264.6 194.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M182.8 99.5L182.8 88.5L188.4 88.5L188.4 99.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M68.0 69.8L41.1 69.8L41.1 34.0L68.0 34.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M140.7 317.6L140.7 309.6L145.3 309.6L145.3 317.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M397.3 34.0L422.7 34.0L422.7 59.8L397.3 59.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M396.8 72.5L423.2 72.5L423.2 96.3L396.8 96.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M166.5 288.8L166.5 280.8L171.1 280.8L171.1 288.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.7 297.2L152.7 289.2L157.3 289.2L157.3 297.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M495.4 69.4L495.4 41.5L508.2 41.5L508.2 69.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M316.6 98.8L339.0 98.8L339.0 124.0L316.6 124.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M98.6 92.7L98.6 84.5L103.4 84.5L103.4 92.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M75.4 308.8L83.4 308.8L83.4 314.8L75.4 314.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M234.0 136.6L248.8 136.6L248.8 145.0L234.0 145.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M343.0 100.0L365.4 100.0L365.4 125.2L343.0 125.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M419.6 131.1L419.6 122.9L424.4 122.9L424.4 131.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M153.0 247.2L171.4 247.2L171.4 267.2L153.0 267.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M146.6 176.1L146.6 167.9L151.4 167.9L151.4 176.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M383.8 122.3L393.0 122.3L393.0 130.5L383.8 130.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M57.8 147.9L57.8 139.7L62.6 139.7L62.6 147.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M315.9 305.6L315.9 297.6L320.5 297.6L320.5 305.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M203.0 128.7L203.0 120.5L207.8 120.5L207.8 128.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M512.2 124.6L523.2 124.6L523.2 130.2L512.2 130.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M53.2 203.9L61.2 203.9L61.2 208.5L53.2 208.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M258.2 181.5L258.2 173.3L263.0 173.3L263.0 181.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M123.5 304.6L138.5 304.6L138.5 313.0L123.5 313.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M321.3 63.2L330.7 63.2L330.7 69.6L321.3 69.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M371.8 230.3L381.0 230.3L381.0 238.5L371.8 238.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M157.6 311.8L165.6 311.8L165.6 317.8L157.6 317.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M383.7 246.2L383.7 238.2L388.3 238.2L388.3 246.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M344.0 71.7L344.0 63.5L348.8 63.5L348.8 71.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M250.0 95.9L250.0 84.9L255.6 84.9L255.6 95.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M212.7 52.7L230.5 52.7L230.5 65.7L212.7 65.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M126.2 194.7L126.2 186.5L131.0 186.5L131.0 194.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M257.7 90.8L257.7 82.8L262.3 82.8L262.3 90.8Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M341.8 171.5L341.8 160.5L347.4 160.5L347.4 171.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M465.3 141.7L500.8 141.7L500.8 158.5L465.3 158.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M525.4 64.0L536.4 64.0L536.4 69.5L525.4 69.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M213.3 309.2L213.3 301.2L217.9 301.2L217.9 309.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M193.5 267.5L211.3 267.5L211.3 280.5L193.5 280.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M133.5 182.9L151.3 182.9L151.3 195.9L133.5 195.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M65.0 113.1L65.0 104.9L69.8 104.9L69.8 113.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M263.7 46.7L281.5 46.7L281.5 71.7L263.7 71.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M463.2 128.7L440.8 128.7L440.8 103.5L463.2 103.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M425.6 84.9L425.6 76.7L430.4 76.7L430.4 84.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M245.2 125.9L253.2 125.9L253.2 130.5L245.2 130.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M469.9 134.0L480.9 134.0L480.9 139.6L469.9 139.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7" stroke-dasharray="2 1.5"/>
        <path d="M303.2 251.7L303.2 243.5L308.0 243.5L308.0 251.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M255.4 198.5L264.6 198.5L264.6 206.7L255.4 206.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M370.0 142.7L370.0 131.7L375.6 131.7L375.6 142.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M56.1 166.6L64.3 166.6L64.3 171.4L56.1 171.4Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M401.2 179.8L423.6 179.8L423.6 205.0L401.2 205.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M239.1 218.3L256.9 218.3L256.9 231.3L239.1 231.3Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M21.3 304.1L37.9 304.1L37.9 320.7L21.3 320.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M117.8 92.7L117.8 84.5L122.6 84.5L122.6 92.7Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M205.5 291.2L205.5 283.2L210.1 283.2L210.1 291.2Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M127.0 65.9L127.0 54.9L132.6 54.9L132.6 65.9Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M202.8 131.2L212.8 131.2L212.8 139.6L202.8 139.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M394.5 235.5L383.5 235.5L383.5 230.0L394.5 230.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M402.6 126.5L410.2 126.5L410.2 131.1L402.6 131.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M251.5 132.9L260.1 132.9L260.1 141.5L251.5 141.5Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M357.3 233.0L357.3 225.0L361.9 225.0L361.9 233.0Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M152.6 284.1L152.6 275.9L157.4 275.9L157.4 284.1Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <path d="M432.9 59.6L432.9 51.6L437.5 51.6L437.5 59.6Z" fill="none" stroke="#cfcac1" stroke-width="0.7"/>
        <text x="23.1" y="47.3" font-size="10.5" font-weight="600" fill="#333">Stromversorgung</text>
        <text x="23.1" y="138.5" font-size="10.5" font-weight="600" fill="#333">Begrenzer</text>
        <text x="23.1" y="244.1" font-size="10.5" font-weight="600" fill="#333">Pico 2</text>
        <text x="85.5" y="138.5" font-size="10.5" font-weight="600" fill="#333">Hybrid</text>
        <text x="133.5" y="47.3" font-size="10.5" font-weight="600" fill="#333">Codec</text>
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
        <text x="443.1" y="47.3" font-size="10.5" font-weight="600" fill="#333">Tiefpass</text>
        <line x1="52.4" y1="187.6" x2="392.0" y2="206.8" stroke="#b3541e" stroke-width="1.6"/>
        <path d="M392.0 206.8L382.8 210.3L383.2 202.3Z" fill="#b3541e"/>
        <path d="M52.4 187.6L61.2 192.1L61.6 184.1Z" fill="#b3541e"/>
        <rect x="136.2" y="170.9" width="92.1" height="17" rx="3" fill="#fff"/>
        <text x="182.2" y="182.9" text-anchor="middle" font-size="11" fill="#333">142 mm Abstand</text>
        <circle cx="26.0" cy="161.2" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="26.0" y="165.2" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">1</text>
        <circle cx="382.4" cy="202.0" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="382.4" y="206.0" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">2</text>
        <circle cx="260.2" cy="242.9" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="260.2" y="246.9" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">3</text>
        <circle cx="292.9" cy="212.5" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="292.9" y="216.5" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">4</text>
        <circle cx="263.7" cy="46.7" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="263.7" y="50.7" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">5</text>
        <circle cx="241.4" cy="140.8" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="241.4" y="144.8" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">6</text>
        <circle cx="495.4" cy="71.8" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="495.4" y="75.8" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">7</text>
        <circle cx="120.2" cy="44.2" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="120.2" y="48.2" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">8</text>
        <circle cx="415.8" cy="133.7" r="8.5" fill="#b3541e" stroke="#fff" stroke-width="1.5"/>
        <text x="415.8" y="137.7" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">9</text>
        <text x="20.0" y="24.0" font-size="11">hinten: Stromanschluss, Antenne (BNC)</text>
        <text x="20.0" y="344.0" font-size="11">vorne: Mikrofon, Kopfhörer, Taste, Drehgeber und Tasten · links: USB des Pico 2 · gestrichelt: nicht bestückt</text>
      </g>
    </svg>
  </div>
  <figcaption>Grundriss: Funktionsgruppen und die neun kritischen Stellen.</figcaption>
</figure>

Die kritischen Stellen sind dieselben geblieben. Neu sind die vier Relais am
Drainknoten (Stelle 2) und die Bank aus vier Tiefpässen (Stelle 7). Der
Begrenzer liegt jetzt 142 mm von der Endstufe entfernt.

- [Simulation der Endstufe mit den Grenzen der Firmware](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/pa#heat-and-the-firmware-limits) (englisch)
- [Simulation der Bandfilter und der Kopplung](https://github.com/TechnikWeber/OpenShortWave/tree/main/sim/filters) (englisch)
- [Layout-Leitfaden](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/LAYOUT.md) (englisch)

Als Nächstes route ich die Platine.
