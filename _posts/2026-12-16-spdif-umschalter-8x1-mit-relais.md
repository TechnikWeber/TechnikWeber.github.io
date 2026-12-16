---
layout: beitrag
title: "S/PDIF-Umschalter 8x1: acht Eingänge, Relais, kein Mikrocontroller"
date: 2026-12-16 07:30:00 +0100
tags: [Elektronik]
---

{% include hinweis-strom.html %}

Acht koaxiale S/PDIF-Quellen (Cinch, 75 Ω) auf einen Ausgang: Dafür habe ich
eine Platine entworfen, die mit Relais und ein paar 74HC-Bausteinen auskommt,
ganz ohne Mikrocontroller und Firmware. Sie ist geroutet und bestellfertig,
gebaut ist sie noch nicht.

*Update 16.12.2026: Er merkt sich jetzt den gewählten Eingang, auch ohne Strom – [zum Update](#update-2026-12-16).*

**[S/PDIF-Umschalter 8x1 auf GitHub](https://github.com/TechnikWeber/spdif-8x1-rca)** – KiCad-Projekt, Gerber-Dateien für JLCPCB, Stückliste und Bestückungsplan (englisch)

**[3D-Ansicht im Browser](https://technikweber.github.io/spdif-8x1-rca/)** – die Platine drehen, hineinzoomen und die Cinch-Buchsen ausblenden

<figure class="abb klein">
  <a href="/assets/2026-12-16-spdif-umschalter-8x1-mit-relais/01-platine-3d-schraeg.jpg">
    <img src="/assets/2026-12-16-spdif-umschalter-8x1-mit-relais/01-platine-3d-schraeg.jpg"
         alt="3D-Ansicht der Platine schräg von vorn links: vorn neun Taster und acht grüne LEDs, dahinter die Beschriftung, in der Mitte acht weiße Relais, hinten neun orange Cinch-Buchsen, links Hohlbuchse, Elko und die Logik-ICs">
  </a>
  <figcaption>Vorn Taster und LEDs, in der Mitte die Relais, hinten acht Eingänge und der Ausgang.</figcaption>
</figure>

## So funktioniert er

- Jeder Eingang hat sein eigenes Relais (HB2E). Nur der gewählte liegt am
  Ausgang, mit Signal **und** Masse.
- Die anderen sind mit 75 Ω abgeschlossen und galvanisch getrennt:
  untereinander, vom Ausgang und von der Logik. Über den Umschalter entstehen
  so keine Brummschleifen.
- Gewählt wird mit acht Direktwahltastern oder einem Weiter-Taster
  (1 → 2 → … → 8 → 1); bestücken lässt sich eins davon oder beides. Eine LED
  zeigt den aktiven Eingang.
- Logik: Prioritätsencoder 74HC148, Zähler 74HC161 und 1-aus-8-Decoder
  74HC238, der die LED leuchten lässt und über einen Transistor das Relais
  schaltet. Nach dem Einschalten ist Eingang 1 aktiv.
- Versorgung: 24-V-Steckernetzteil, etwa 30 mA.

<figure class="abb klein">
  <a href="/assets/2026-12-16-spdif-umschalter-8x1-mit-relais/02-kupfer-beide-lagen.png">
    <img src="/assets/2026-12-16-spdif-umschalter-8x1-mit-relais/02-kupfer-beide-lagen.png"
         alt="Kupferlagen der Platine: oben rot die Oberseite mit den 75-Ohm-Leitungen von den Buchsen über die Relais zum Ausgang rechts, unten blau die Unterseite; jede Buchse sitzt auf einer eigenen Massefläche, links und vorn die Logik">
  </a>
  <figcaption>75-Ω-Leitungen (CPWG, 1,2 mm breit, 1,5 mm Spalt), eine eigene Massefläche je Eingang.</figcaption>
</figure>

## Stand

Die Platine misst 179,5 × 63 mm und hat zwei Lagen. Die SMD-Teile kann JLCPCB
bestücken; Relais, Buchsen, Taster und LEDs kommen von Hand dazu. Statt der
Platinenbuchsen passen auch Gehäusebuchsen am Kabel. Schaltplan- und
Layoutprüfung (ERC und DRC) melden keine Fehler.

Vor der Bestellung drucke ich die Platine 1:1 aus und halte Relais und Buchse
an, denn beide Footprints sind nur nach Datenblatt gezeichnet. Das Gehäuse
muss innen mindestens 22 mm hoch sein – das meines gekauften
4x1-Umschalters ist mit 15,5 mm zu flach.

## Update vom 16.12.2026
{: .update #update-2026-12-16}

Der Umschalter merkt sich jetzt den gewählten Eingang, auch wenn er
ausgeschaltet ist: Zähler und Decoder laufen dann aus einer Knopfzelle
(CR2032) im Halter Würth 79528211 auf der Unterseite. Nach dem Einschalten
ist also der zuletzt gewählte Eingang aktiv, nicht mehr Eingang 1. Wer ohne
Zelle baut, trennt an der Lötbrücke JP2 die Verbindung KEEP und brückt IN1;
dann startet er wieder mit Eingang 1.

Der Halter steht 8,4 mm unter der Platine, sein Footprint ist ebenfalls nur
nach Datenblatt gezeichnet. Das Gehäuse muss deshalb innen mindestens 28 mm
hoch sein, die Platine sitzt auf Abstandsbolzen von mindestens 10 mm.
