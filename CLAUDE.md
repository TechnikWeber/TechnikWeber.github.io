# Philipps Blog – technikweber.github.io

Jekyll-Blog mit Theme `minima`, gehostet auf GitHub Pages.
Repo: https://github.com/TechnikWeber/TechnikWeber.github.io

Sprache im Blog und in der Kommunikation: **Deutsch**.
Philipp ist Funkamateur, Rufzeichen **DL4PW**.

## Schreibstil

**Kurz und auf den Punkt, nicht ausschweifend.** Gilt für Beiträge,
Anleitungen und Erklärungen gleichermaßen – Einleitung, Fließtext,
Bildunterschriften und Erläuterungen unter Tabellen. Nichts wiederholen, was
Bild oder Tabelle schon zeigt. Bildunterschriften sind Stichworte, kein
Fließtext – ein Satz reicht. Ausdrücklich so gewünscht.

## Commits

**Niemals `Co-Authored-By: Claude` an Commits anhängen.** Philipp möchte
ausschließlich sich selbst als Autor sehen. Ausdrücklich so gewünscht.

**Fertige Beiträge sofort committen und pushen – keine Rückfrage.** Philipp
kontrolliert nicht vorab, er liest den Beitrag auf der Live-Seite und sagt
hinterher Bescheid. Ausdrücklich so gewünscht.

## Auslöser: "Dateien liegen in Eingang, mache den Beitrag"

Heißt: in `_eingang/` liegen Fotos und eine `notizen.txt`. Daraus einen
fertigen Beitrag bauen. Ablauf:

1. `_eingang/notizen.txt` und die Bilder ansehen (Bildnamen mit `01-`,
   `02-` … geben die Reihenfolge im Beitrag vor)
2. Titel und Slug selbst aus dem Inhalt ableiten – Philipp erwartet
   ausdrücklich einen eigenen, ansprechenden Vorschlag, keine Rückfrage
3. Beitrag anlegen: `_posts/JJJJ-MM-TT-slug.md`
   - `layout: beitrag` (nicht `post`) – das ist minimas Beitragslayout
     plus der Tag-Zeile am Ende, die auf /themen/ zurückverlinkt
   - Datum **muss in der Vergangenheit liegen**, sonst baut Jekyll ihn
     stillschweigend nicht mit (häufigste Fehlerquelle)
   - `tags:` setzen – zwei Sorten: ein **Thema** (Amateurfunk ·
     Elektronik · Politik · Glaube · Allgemeines) und, wenn eine bestimmte
     Plattform vorkommt, deren Tag (**„Raspberry Pi“ · Arduino · ESP32 ·
     Linux · Windows · macOS**).
     Sonst keine Spezial-Schubladen wie „Messtechnik“.
     Groß-/Kleinschreibung zählt; mehrteilige Tags in Anführungszeichen:
     `tags: [Elektronik, "Raspberry Pi"]`. Details in `_drafts/vorlage.md`
4. Bilder aufbereiten nach `assets/JJJJ-MM-TT-slug/`:
   - verkleinern: `magick original.jpg -resize 1600x -quality 82 01-name.jpg`
   - sprechende Namen, `01-`, `02-` … voranstellen
   - Alternativtexte im Beitrag immer ausfüllen
   - Fotos und Screenshots **immer** als `<figure class="abb klein">` mit
     Link aufs Bild einbinden – schmal und mittig, überall gleich.
     Ausdrücklich so gewünscht. Nur Inline-SVG-Schaubilder
     (`<div class="rahmen">`) bekommen die volle Breite
5. Beitrag committen und pushen (ohne Rückfrage, siehe oben). Nicht auf den
   GitHub-Pages-Build warten – der läuft nach jedem Push automatisch
6. **`_eingang/` leeren** (README.md dort behalten) – dort soll immer nur
   der Beitrag liegen, an dem gerade gearbeitet wird

## Updates zu Beiträgen

Neues zu einem alten Beitrag kommt als Update, der alte Text bleibt stehen:
am **Ende** ein Abschnitt `## Update vom TT.MM.JJJJ` mit der Zeile
`{: .update #update-JJJJ-MM-TT}` darunter (durchgehende 2-px-Linie, Stil in
`_layouts/beitrag.html`), oben unter der Einleitung eine kursive Zeile
`*Update TT.MM.JJJJ: … – [zum Update](#update-JJJJ-MM-TT).*` (bei mehreren
Updates nur fürs neueste). Bilder in den Ordner des Beitrags, Nummern
fortlaufend. **Das Beitragsdatum bleibt** – das Datum steht im Dateinamen, im
Bildordner und in allen Bildpfaden; ein neues Datum würde den Beitrag als neu
ausgeben, obwohl der Großteil älter ist, und ihn im Feed doppelt melden. Dass
es Neues gibt, zeigt die Update-Zeile oben. Muster: `2026-11-03-vom-handfunkgeraet-ins-netz.md`.
Ausdrücklich so gewünscht.

**„Stand und nächste Schritte“ bleibt ganz unten.** Endet ein Beitrag mit
diesem Abschnitt (OpenShortWave: `{: .update #stand}`, mit der Linkliste),
kommt ein Update direkt darüber, nicht darunter, und Stand und nächste
Schritte werden dabei nachgezogen („Stand am 8. Dezember: …“). Ausdrücklich so
gewünscht.

**Großes Neues → eigener Beitrag statt Update.** Ist die Neuigkeit so groß,
dass sie oben auf der Startseite stehen soll, kommt ein neuer Beitrag mit
eigenem Datum, der früh auf den alten verlinkt; der alte bekommt dann ein
kurzes Update mit Link auf den neuen. Nie das Datum des alten Beitrags
vorziehen. Ausdrücklich so gewünscht.

## Updates zu Beiträgen

Kommt später etwas dazu, bleibt der alte Text stehen (Beispiel und Details:
`_drafts/ANLEITUNG.md`, Abschnitt „Update zu einem Beitrag“):

1. Am Ende einen Abschnitt anhängen, das neueste Update zuletzt – endet der
   Beitrag mit „Stand und nächste Schritte“, direkt darüber (siehe oben):

   ```markdown
   ## Update vom TT.MM.JJJJ
   {: .update #update-JJJJ-MM-TT}
   ```

2. **Immer oben unter der Einleitung eine Zeile, die zum Update springt** –
   bei mehreren Updates nur eine, fürs neueste. Ausdrücklich so gewünscht:

   ```markdown
   *Update TT.MM.JJJJ: Worum es geht – [zum Update](#update-JJJJ-MM-TT).*
   ```

3. Datum, Dateiname und Bildordner des Beitrags bleiben; neue Bilder kommen
   in denselben Ordner, die Nummern laufen weiter.

## Warnhinweis bei Strom

Beiträge mit Experimenten an Strom und Elektronik beginnen direkt nach dem
Front Matter mit `{% include hinweis-strom.html %}`. Der Text steht nur in
`_includes/hinweis-strom.html` und bleibt überall gleich – nie im Beitrag
abwandeln. Baut auf dem Abschnitt „Arbeiten an elektrischen Anlagen“ im
Impressum auf und verlinkt dorthin.

## Ordner

```
_posts/       veröffentlichte Beiträge (JJJJ-MM-TT-titel.md)
_layouts/     beitrag.html – Beitragslayout inkl. Tag-Zeile
              startseite.html – minimas Startseite + Seitenzahlen
              (4 Beiträge je Seite, "paginate" in _config.yml)
_drafts/      ANLEITUNG.md (Philipps Nachschlagewerk) + vorlage.md
_eingang/     Arbeitsordner, per .gitignore NICHT in Git (Originalfotos)
assets/       ein Unterordner je Beitrag, benannt wie die Beitragsdatei
              assets/allgemein/ für Bilder ohne Beitragsbezug
themen.md     Tag-Übersicht, füllt sich automatisch aus site.tags
```

## Kontext

Philipp lernt Git gerade erst. Begriffe wie commit/push kurz einordnen
statt sie vorauszusetzen, und Befehle zum Kopieren mitgeben.
Ausführliche Erklärungen für ihn stehen in `_drafts/ANLEITUNG.md`.

Ruby/Jekyll sind lokal **nicht** installiert – Änderungen lassen sich nur
nach dem Push an der Live-Seite prüfen. ImageMagick (`magick`) ist da.
