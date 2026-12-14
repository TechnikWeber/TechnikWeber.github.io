---
layout: beitrag
title: "FotoweltBridge: Rossmann-Fotobücher unter Linux gestalten"
date: 2026-12-14 20:30:00 +0100
tags: [Allgemeines, Linux]
---

Fotobücher, Kalender und Abzüge bei Rossmann gestaltet man am bequemsten mit der
**Rossmann Fotowelt Software**. Die gibt es aber nur für Windows. Unter Linux mit Wine
lässt sie sich installieren, stürzt aber kurz nach dem Start ab. Mit **FotoweltBridge**
läuft sie jetzt.

<figure class="abb klein">
  <a href="/assets/2026-12-14-rossmann-fotowelt-unter-linux/01-fotowelt-unter-fedora.png">
    <img src="/assets/2026-12-14-rossmann-fotowelt-unter-linux/01-fotowelt-unter-fedora.png"
         alt="Fenster der ROSSMANN Fotowelt Software 6.4.1 unter Linux: links die Produktliste, in der Mitte ein Banner mit den Abgabeterminen für Weihnachten, darunter Kacheln für Fotobücher, Fotos, Poster, Fotogeschenke, Fotokalender, Karten und Wanddeko">
  </a>
  <figcaption>Fotowelt Software unter Fedora 45.</figcaption>
</figure>

## Woran es hakt

Der Installer läuft unter Wine durch. Beim ersten Start kommt nach ein paar
Sekunden „Unerwarteter Fehler“, der Absturzbericht nennt `Qt5WebEngineCore.dll`.

<figure class="abb klein">
  <a href="/assets/2026-12-14-rossmann-fotowelt-unter-linux/02-unerwarteter-fehler.png">
    <img src="/assets/2026-12-14-rossmann-fotowelt-unter-linux/02-unerwarteter-fehler.png"
         alt="Dialog „Unerwarteter Fehler – Rossmann Fotowelt Software“: Informationen über das Problem werden gesammelt, Absturzbericht wird erstellt">
  </a>
  <figcaption>Der Absturz kurz nach dem Start.</figcaption>
</figure>

Die Startseite der Software ist eine Webseite, angezeigt von einem eingebauten
Chromium. Das Wine-Protokoll zeigt direkt vor dem Absturz:

```
Could not find any font: Tahoma, sans. Falling back to the default
```

Chromium sucht die Windows-Schrift **Tahoma**. Wine bringt eine eigene Tahoma mit,
legt sie aber nicht in den Windows-Schriftordner der Wine-Umgebung. Chromium findet
sie dort nicht und stürzt beim Ausweichen auf eine Ersatzschrift ab. Liegt Tahoma
im Schriftordner, läuft die Software.

## Was FotoweltBridge macht

Ein Skript, keine Root-Rechte:

- installiert [Bottles](https://usebottles.com/) als Flatpak und legt eine eigene
  Wine-Umgebung an,
- startet den Rossmann-Installer aus dem Download-Ordner,
- kopiert Tahoma und Liberation Sans in die Wine-Umgebung und trägt sie ein,
- schaltet für den eingebauten Browser Sandbox und Grafikbeschleunigung ab,
- installiert die Schriften der Software nach, an denen der Installer unter Wine
  scheitert,
- legt **„Rossmann Fotowelt“** ins Startmenü und auf den Desktop.

Die Rossmann-Software selbst liefert FotoweltBridge nicht mit, die lädt man wie gewohnt
bei Rossmann herunter (Windows-Version).

## Ausprobieren

Erst die Fotowelt Software für Windows von
[rossmann-fotowelt.de](https://www.rossmann-fotowelt.de) herunterladen, dann im Terminal:

```bash
curl -fsSL https://github.com/TechnikWeber/FotoweltBridge/releases/latest/download/fotoweltbridge -o /tmp/fotoweltbridge && bash /tmp/fotoweltbridge
```

Im Installer als Zielordner **`C:\Rossmann`** eintragen, der vorgeschlagene Pfad wird
unter Wine abgelehnt. Kommt eine Meldung zu `installfont.bat`, auf „Ignorieren“
klicken.

Getestet unter Fedora 45 mit KDE. Rückmeldungen von anderen Distributionen sind
willkommen. Quellcode, Anleitung und Fehlersuche, MIT-lizenziert:
[github.com/TechnikWeber/FotoweltBridge](https://github.com/TechnikWeber/FotoweltBridge).

*ROSSMANN ist eine eingetragene Marke der Dirk Rossmann GmbH, die Fotowelt Software
stammt von der ORWO Net GmbH. FotoweltBridge ist ein privates Projekt und hat mit
beiden nichts zu tun.*
