---
layout: beitrag
title: "PenBridge: Den tiptoi-Stift unter Linux befüllen"
date: 2026-11-29 14:00:00 +0100
tags: [Allgemeines, Linux]
---

Neue Bücher und Spiele kommen beim tiptoi®-Stift über den **tiptoi® Manager**
von Ravensburger auf den Stift – den gibt es nur für Windows und macOS. Unter
Linux mit Wine startet er zwar, meldet aber stur „Stift nicht verbunden“.
Mit **PenBridge** klappt es jetzt.

<figure class="abb klein">
  <a href="/assets/2026-11-29-tiptoi-stift-unter-linux-verwalten/01-tiptoi-manager-verbunden.png">
    <img src="/assets/2026-11-29-tiptoi-stift-unter-linux-verwalten/01-tiptoi-manager-verbunden.png"
         alt="Fenster des tiptoi Managers 5.3 unter Linux: oben rechts „Ihr Stift: verbunden, 2,02 GB frei“, links die Menüpunkte Audiodateien laden, Produktkatalog, Stift und Inhalte verwalten, Hilfe">
  </a>
  <figcaption>tiptoi Manager unter Fedora: Stift erkannt.</figcaption>
</figure>

## Woran es hakt

Zwei Stolpersteine hintereinander:

1. **Ladekabel ohne Datenleitungen.** Mit meinem ersten Kabel hat der Laptop
   den Stift gar nicht gesehen. Erst ein Datenkabel brachte ihn als
   USB-Laufwerk „tiptoi“ in den Dateimanager.
2. **Wine meldet USB-Sticks als Festplatte.** Der Manager sucht nur nach
   *Wechseldatenträgern*. Wine bindet den eingehängten Stift zwar als Laufwerk
   `E:` ein, gibt ihn aber als feste Platte aus – also wird er übersprungen.
   Das ist ein alter Wine-Fehler: [Bug 16091](https://bugs.winehq.org/show_bug.cgi?id=16091)
   wurde im November 2008 gemeldet, damals für einen Installer, der nur auf
   Wechseldatenträger schreiben wollte und den eingesteckten USB-Stick genauso
   wenig fand. Seitdem sind weitere Programme dazugekommen, etwa die
   Navi-Software AutoMapa, Garmin-Tools und die DJ-Software rekordbox. Behoben ist es bis heute
   nicht. Wir haben den tiptoi Manager dort ergänzt, samt Ursache im
   Wine-Quellcode und einem Vorschlag, wie man es beheben könnte.

Die Lösung: ein zusätzliches Laufwerk `T:`, das in Wine als Wechselmedium
eingetragen ist und immer auf den eingehängten Stift zeigt. Damit findet der
Manager den Stift, lädt Inhalte und wirft ihn auch wieder aus.

## Was PenBridge macht

Damit niemand das von Hand nachbauen muss, erledigt ein kleines Skript mit
Dialogfenstern alles:

- findet den heruntergeladenen Installer im Download-Ordner und installiert
  den tiptoi Manager in eine eigene Wine-Umgebung,
- installiert Wine, falls es fehlt – für Fedora, Ubuntu, Linux Mint, Debian,
  Arch, Manjaro, openSUSE und weitere,
- legt **„tiptoi® Manager“** ins Startmenü,
- hängt den Stift beim Einstecken selbst ein, auch wenn der Manager schon offen
  ist, und bietet beim Schließen das sichere Auswerfen an,
- Dialoge auf Deutsch oder Englisch, passend zu KDE, GNOME, Cinnamon und Co.

Den tiptoi Manager selbst liefert PenBridge nicht mit, den lädt man wie
gewohnt bei Ravensburger herunter (Windows-Version).

## Ausprobieren

Erst den [tiptoi Manager für Windows](https://www.ravensburger.de/de-DE/entdecken/tiptoi/tiptoi-manager)
herunterladen, dann im Terminal:

```bash
curl -fsSL https://github.com/TechnikWeber/PenBridge/releases/latest/download/penbridge -o /tmp/penbridge && bash /tmp/penbridge
```

Getestet habe ich unter Fedora 45 mit KDE. Andere Distributionen sollten genauso
laufen, Rückmeldungen sind willkommen. Quellcode, Anleitung und Fehlersuche,
MIT-lizenziert: [github.com/TechnikWeber/PenBridge](https://github.com/TechnikWeber/PenBridge).

*tiptoi® ist eine eingetragene Marke der Ravensburger AG. PenBridge ist ein
privates Projekt und hat nichts mit Ravensburger zu tun.*
