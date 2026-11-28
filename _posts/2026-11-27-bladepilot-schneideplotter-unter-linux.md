---
layout: beitrag
title: "BladePilot: Mein Schneideplotter endlich unter Linux"
date: 2026-11-27 21:30:00 +0100
tags: [Allgemeines, Linux]
---

Ich habe einen Silhouette Portrait, einen kleinen Schneideplotter für Papier,
Folie und Karton. Die Software des Herstellers, Silhouette Studio, gibt es nur
für Windows und macOS. Unter Linux ging bisher nichts Richtiges. Deshalb gibt
es jetzt **BladePilot**.

*Update 28.11.2026: Schneidet jetzt auch unter Linux, dazu Sticker, Text, Formen, Folie und Projekte – [zum Update](#update-2026-11-28).*

<figure class="abb klein">
  <a href="/assets/2026-11-27-bladepilot-schneideplotter-unter-linux/01-matte.png">
    <img src="/assets/2026-11-27-bladepilot-schneideplotter-unter-linux/01-matte.png"
         alt="BladePilot-Fenster: links eine hellblaue Schneidematte mit Raster und Linealen, darauf zwei Geschenkanhänger, eine Plakette und Sterne in Schwarz, Rot und Blau; rechts Maschine, Matte und die Durchgänge pro Farbe">
  </a>
  <figcaption>Die Matte mit einem Demo-Motiv, rechts die Durchgänge pro Farbe.</figcaption>
</figure>

## Warum nicht das Inkscape-Plugin?

Für Linux gibt es [inkscape-silhouette](https://github.com/fablabnbg/inkscape-silhouette),
eine Erweiterung für Inkscape. Sie kann viel und unterstützt fast alle
Maschinen. Aber sie lebt in einem kleinen Inkscape-Dialog, braucht Python und
libusb, öffnet keine Silhouette-Studio-Dateien, und während des Schneidens
friert die Oberfläche ein. Mir fehlte vor allem ein Blick auf die Matte und
darauf, was der Plotter gleich tut.

## Was BladePilot kann

- **Matte wie in echt:** Raster, Lineale, Schneidbereich; Motive ziehen,
  drehen, skalieren, spiegeln.
- **Ein Durchgang pro Farbe** mit Werkzeug, Druck, Tempo und Tiefe, z. B. Rot
  mit dem Stift zeichnen, Schwarz ausschneiden. Beim Wechsel von Stift auf
  Klinge hält der Plotter an.
- **Vorschau:** Ein virtueller Plotter zeigt vorher, in welcher Reihenfolge
  geschnitten wird.
- **Testschnitt:** kleines Quadrat mit Dreieck, um Druck und Tiefe zu prüfen.
- Öffnet **SVG und `.studio3`**-Dateien aus Silhouette Studio.
- Verbindung über **USB oder Bluetooth**, Deutsch und Englisch, hell und dunkel.

<figure class="abb klein">
  <a href="/assets/2026-11-27-bladepilot-schneideplotter-unter-linux/02-vorschau.png">
    <img src="/assets/2026-11-27-bladepilot-schneideplotter-unter-linux/02-vorschau.png"
         alt="Animierte Vorschau: die roten Stiftlinien sind gezeichnet, die schwarzen Anhänger werden gerade geschnitten, gestrichelte Leerfahrten, unten eine Abspielleiste mit Durchgang 2 von 3">
  </a>
  <figcaption>Die Vorschau zeigt Durchgang für Durchgang, was der Plotter tut.</figcaption>
</figure>

Linux ist das Hauptziel, BladePilot läuft aber auch unter Windows und macOS.
Den ersten Test mit dem echten Plotter (einem Portrait 4) habe ich am Windows-PC
gemacht; USB unter Linux ist als Nächstes dran. Bis dahin gilt: erst mit einem
Stift auf Papier probieren.

## Ausprobieren

Downloads (AppImage, RPM, DEB, Windows, macOS) und Quellcode, MIT-lizenziert:
[github.com/TechnikWeber/BladePilot](https://github.com/TechnikWeber/BladePilot).
Für die grafische Oberfläche die Datei mit **„Desktop“** im Namen nehmen.

## Update vom 28.11.2026
{: .update #update-2026-11-28}

BladePilot ist inzwischen bei Version 0.9. Der Portrait 4 schneidet jetzt auch
unter Linux, über USB und Bluetooth. Die AppImage aktualisiert sich über
Gear Lever, in den Release-Notizen steht, welche Datei man braucht.

Seit dem Beitrag dazugekommen:

- **Sticker:** Bilder werden nachgezeichnet, eine Kontur mit Abstand gibt den
  weißen Rand; **Drucken und Schneiden** mit Passermarken auf A4.
- **PDF und DXF** öffnen, **Text** in jeder installierten Schrift und einfache
  **Formen**: ein Name fürs T-Shirt ohne Zeichenprogramm.
- **Folie:** Entgitter-Rahmen und -Linien, Kopien, platzsparend anordnen.
  Flexfolie wird von selbst gespiegelt geschnitten, auf der Matte bleibt das
  Motiv lesbar.
- **Materialprofile** mit eigenen Startwerten, das Werkzeug pro Durchgang und
  Schieberegler für Druck, Tempo und Tiefe.
- **Projekte** speichern; die letzte Sitzung kommt beim nächsten Start wieder.
  Mehrere Motive auf einmal ausrichten, gruppieren und verschweißen.
- **Ausrichtungstest:** zeigt auf einem Blatt, wie genau der Plotter trifft;
  BladePilot gleicht die Abweichung aus.

<figure class="abb klein">
  <a href="/assets/2026-11-27-bladepilot-schneideplotter-unter-linux/03-flexfolie.png">
    <img src="/assets/2026-11-27-bladepilot-schneideplotter-unter-linux/03-flexfolie.png"
         alt="BladePilot 0.9: auf der Matte Stern, Herz, Sechseck und ein abgerundetes Rechteck, jedes in einem gestrichelten Entgitter-Rahmen; darüber der Hinweis „Wird gespiegelt geschnitten“; rechts das Material Flexfolie mit Schiebereglern für Druck, Tempo und Tiefe">
  </a>
  <figcaption>Flexfolie: gespiegelt geschnitten, auf der Matte lesbar.</figcaption>
</figure>
