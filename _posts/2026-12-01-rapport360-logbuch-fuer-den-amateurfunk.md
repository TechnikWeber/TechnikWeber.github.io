---
layout: beitrag
title: "Rapport360: Ein ruhiges Logbuch für den Amateurfunk"
date: 2026-12-01 16:30:00 +0100
tags: [Amateurfunk, Linux, Windows, macOS]
---

Logbuch-Programme gibt es viele. Unter Linux sind sie aber meist entweder
mächtig und voller Fenster oder Web-Anwendungen, für die man einen eigenen
Server betreibt. Ich wollte eines, das beim Loggen nicht im Weg steht und mir
zeigt, wer am anderen Ende sitzt. Deshalb gibt es jetzt **Rapport360**.

<figure class="abb klein">
  <a href="/assets/2026-12-01-rapport360-logbuch-fuer-den-amateurfunk/01-loggen.png">
    <img src="/assets/2026-12-01-rapport360-logbuch-fuer-den-amateurfunk/01-loggen.png"
         alt="Rapport360-Fenster: links das große Rufzeichenfeld mit DL1ABC, Rapport 59, Band 20m, Name und QTH aus der BNetzA-Liste vorausgefüllt; rechts eine Karte mit Entfernung, Richtung, zuletzt aktiv vor 5 Stunden, gemeinsamer Geschichte mit 2 QSOs und Verbindungen; unten die letzten QSOs">
  </a>
  <figcaption>Rufzeichen eintippen, rechts steht alles über die Gegenstation.</figcaption>
</figure>

## Was Rapport360 kann

- **Rufzeichen, Enter, fertig:** Zeit, Band, Mode und Rapport sind
  vorausgefüllt (59, 599 oder -10 je nach Mode).
- **Rufzeichen-360:** Name, QTH, Entfernung und Richtung, wann und wo die
  Station zuletzt aktiv war (POTA, PSK Reporter, LoTW) und unsere gemeinsamen
  QSOs.
- **Vorschläge beim Tippen:** aus dem eigenen Log, der Rufzeichenliste der
  BNetzA und den LoTW- und eQSL-Nutzern, ohne Verzögerung.
- **Uploads mit Warteschlange:** LoTW (über TQSL), eQSL, QRZ.com, Club Log und
  DCL. Ist ein Dienst nicht erreichbar, versucht Rapport360 es später noch
  einmal. Hochgeladen ist ein QSO erst, wenn der Dienst es angenommen hat.
- **Funkgerät und WSJT-X:** Frequenz und Mode über Hamlib oder flrig;
  QSOs aus WSJT-X und JTDX landen von selbst im Log.
- **Uhrwächter:** prüft die Systemuhr und stellt sie per Klick richtig,
  wichtig für FT8.
- **Offline:** ohne Internet wird einfach geloggt, Abfragen und Uploads holen
  das nach. Kein Server, kein Konto.

<figure class="abb klein">
  <a href="/assets/2026-12-01-rapport360-logbuch-fuer-den-amateurfunk/02-vorschlaege.png">
    <img src="/assets/2026-12-01-rapport360-logbuch-fuer-den-amateurfunk/02-vorschlaege.png"
         alt="Unter dem Rufzeichenfeld mit der Eingabe DL1AB eine Liste: DL1ABC zweimal gearbeitet, darunter DL1ABD, DL1ABE, DL1ABF und DL1ABK mit Name, Ort, Lizenzklasse und LoTW; im Feld das ergänzte C in Grau">
  </a>
  <figcaption>Vorschläge beim Tippen, gearbeitete Stationen zuerst; Tab übernimmt.</figcaption>
</figure>

Beim ersten Start fragt Rapport360 nur nach Rufzeichen und Locator. Den
Locator schlägt es aus der Anschrift in der BNetzA-Liste vor, über eine
Ortssuche oder ungefähr über die Internetverbindung. Die Oberfläche spricht
Deutsch oder Englisch, je nach Systemsprache.

<figure class="abb klein">
  <a href="/assets/2026-12-01-rapport360-logbuch-fuer-den-amateurfunk/03-dienste.png">
    <img src="/assets/2026-12-01-rapport360-logbuch-fuer-den-amateurfunk/03-dienste.png"
         alt="Einstellungen, Bereich Dienste und Upload: LoTW mit TQSL-Standort und 2 wartenden QSOs, eQSL mit einem abgelehnten QSO samt Grund, QRZ.com ausgeschaltet, Club Log mit nächstem Versuch um 15:18, DCL verbunden">
  </a>
  <figcaption>Pro Dienst: hochgeladen, wartend, abgelehnt und warum.</figcaption>
</figure>

## Stand

Rapport360 ist noch Alpha. Loggen, ADIF-Import und -Export und die Abfragen
laufen. Die Uploads sind nach den Anleitungen der Dienste gebaut, aber noch
nicht mit echten Konten erprobt: die ersten Uploads also auf der Webseite des
Dienstes kontrollieren. Rückmeldungen sind willkommen.

## Ausprobieren

Downloads (AppImage, RPM, DEB, Windows, macOS) und Quellcode, unter der
MPL-2.0: [github.com/TechnikWeber/rapport360](https://github.com/TechnikWeber/rapport360).
Für die grafische Oberfläche die Datei mit **„Desktop“** im Namen nehmen.
