---
layout: beitrag
title: "Ein Besucherzähler ohne Cookies: GoatCounter"
date: 2026-12-01 15:00:00 +0100
tags: [Allgemeines]
---

Ich wollte wissen, ob überhaupt jemand liest, was ich hier schreibe. GitHub
Pages zeigt dazu nichts an. Ein Zähler sollte also her – aber ohne
Cookie-Banner, ohne Google und ohne dass Daten in die USA wandern. Jetzt zählt
**GoatCounter** mit, die Zahl steht klein unten im Footer.

## Was ist GoatCounter?

[GoatCounter](https://www.goatcounter.com) ist eine schlanke Webstatistik,
entwickelt von Martin Tournoij in Irland. Sie zählt Seitenaufrufe, Herkunft
(Referrer), Browser, Bildschirmgröße und Land – mehr nicht. Der Quellcode ist
offen, man könnte es auch selbst betreiben. Für private Seiten ist der
gehostete Dienst kostenlos, er lebt von Spenden.

## Warum GoatCounter?

- **Keine Cookies**, auch nichts anderes im Browser gespeichert – deshalb
  braucht es kein Cookie-Banner.
- **Keine IP-Adressen gespeichert.** Um doppelte Aufrufe zu erkennen, liegen
  IP-Adresse und Browserkennung höchstens 8 Stunden im Arbeitsspeicher, in der
  Datenbank landen nur zusammengefasste Zahlen.
- **Server in der EU**, bei Hetzner in Deutschland und Finnland. Keine
  Übermittlung in die USA.
- **Kostenlos und Open Source.**

Google Analytics schied damit aus, Plausible und Pirsch kosten Geld, Matomo
müsste ich selbst betreiben – auf GitHub Pages geht das nicht.

## So ist es eingebunden

Das Zählskript `count.js` liegt direkt im Blog statt auf dem Server von
GoatCounter. So ruft der Browser keinen zusätzlichen Server auf, nur die
Zählung selbst geht an GoatCounter. Die Gesamtzahl holt ein paar Zeilen
JavaScript im Footer ab. Ist sie nicht erreichbar, bleibt die Zeile einfach
leer. GoatCounter speichert die Zahl bis zu vier Stunden zwischen, sie hinkt
also etwas hinterher.

Ganz ohne Papierkram ging es nicht: Die [Datenschutzerklärung](/datenschutz/)
sagte bisher „ohne Tracking- oder Analyse-Werkzeuge“. Das stimmt jetzt nicht
mehr, deshalb gibt es dort einen neuen Punkt 6.

<figure class="abb klein">
  <a href="/assets/2026-12-01-besucherzaehler-mit-goatcounter/02-datenschutz-goatcounter.png">
    <img src="/assets/2026-12-01-besucherzaehler-mit-goatcounter/02-datenschutz-goatcounter.png"
         alt="Abschnitt 6 der Datenschutzerklärung: Besucherzählung mit GoatCounter – Betreiber, Serverstandort, übermittelte Daten, keine Speicherung der IP-Adresse, keine Cookies, Rechtsgrundlage Art. 6 Abs. 1 lit. f DSGVO">
  </a>
  <figcaption>Der neue Punkt 6 in der Datenschutzerklärung.</figcaption>
</figure>

Wer einen eigenen Blog auf GitHub Pages hat: Konto bei GoatCounter anlegen,
einen Code wählen und die Zeile aus der Anleitung dort in die Seite einbauen.
Für die öffentliche Zahl muss man in den Einstellungen noch „Allow adding
visitor counts on your website“ einschalten. Und die Datenschutzerklärung nicht
vergessen.
