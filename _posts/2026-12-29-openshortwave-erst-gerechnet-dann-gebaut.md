---
layout: beitrag
title: "OpenShortWave: Ein Open-Source Allmode-Transceiver für die Kurzwelle"
date: 2026-12-29 06:00:00 +0100
tags: [Amateurfunk, "Raspberry Pi"]
# Vorschau beim Teilen und auf der Startseite
description: "OpenShortWave ist ein offener Kurzwellen-Transceiver mit 5 oder 25 W. Für die ersten Prototypen suche ich Mitstreiter und finanzielle Unterstützung."
image: /assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/01-gehaeuse-25w.jpg
excerpt: "<p>OpenShortWave ist ein Kurzwellen-Transceiver zum Selberbauen mit 5 oder 25 W. Hardware und Firmware sind offen.</p><p><strong>Mitstreiter gesucht!</strong> Wer beim Aufbau, Messen oder Finanzieren der ersten Prototypen helfen möchte, kann sich gerne bei mir melden.</p>"
---

<aside style="margin:0 0 1.2em;padding:1em 1.2em;border-left:5px solid #087769;background:#e8f7f3;color:#123e39">
  <strong style="font-size:1.15em">Mitstreiter für die ersten Prototypen gesucht!</strong><br>
  Wenn du beim Aufbau oder Messen mithelfen oder die ersten Platinen und Bauteile
  <a style="color:#075e54;text-decoration:underline" href="https://ko-fi.com/technikweber">finanziell unterstützen</a> möchtest,
  <a style="color:#075e54;text-decoration:underline" href="https://github.com/TechnikWeber/OpenShortWave/discussions">melde dich gerne bei mir</a>!<br>
  <a style="color:#075e54;font-weight:bold" href="https://github.com/TechnikWeber/OpenShortWave/blob/main/CONTRIBUTING.md">So kannst du mitmachen (englisch) →</a>
</aside>

{% include hinweis-strom.html %}

**OpenShortWave** ist ein Allmode-Transceiver zum Selberbauen für 80, 40, 20 und 10 m.
Es gibt zwei Platinenentwürfe für 5 W und 25 W. Hardware und Firmware sind offen.
Die Firmware unterstützt SSB, CW, AM und FM beim Senden und Empfangen. Im Kern
sitzen ein Raspberry Pi Pico 2 und ein Si5351, einen fertigen Transceiver-Chip
braucht es nicht. Das Gerät arbeitet allein, mit Display und Drehknopf, oder am
PC über USB.

<figure class="abb">
  <div class="rahmen" style="display:grid;grid-template-columns:1fr 1fr;gap:10px;align-items:center">
    <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/01-gehaeuse-25w.jpg"><img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/01-gehaeuse-25w.jpg" alt="3D-Ansicht des 25-W-Geräts im grauen Gehäuse: links das Display mit dem Empfangsbildschirm, in der Mitte der große, versenkte Drehknopf und zwei orange Taster, rechts ein Fenster über den Kühlrippen"></a>
    <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/02-gehaeuse-5w.jpg"><img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/02-gehaeuse-5w.jpg" alt="3D-Ansicht des 5-W-Geräts im gleichen, kleineren Gehäuse; rechts Lüftungsschlitze statt der Kühlrippen"></a>
    <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/03-platine-25w.jpg"><img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/03-platine-25w.jpg" alt="3D-Ansicht der 25-W-Platine ohne Gehäuse: das Display auf Abstandsbolzen, rechts vorn der schwarze Kühlkörper, dahinter Ringkerne und die BNC-Buchse"></a>
    <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/04-platine-5w.jpg"><img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/04-platine-5w.jpg" alt="3D-Ansicht der 5-W-Platine ohne Gehäuse: das Display auf Abstandsbolzen, rechts stehende Ringkerne, kein Kühlkörper"></a>
  </div>
  <figcaption>Links 25 W, rechts 5 W, mit und ohne Gehäuse.</figcaption>
</figure>

| | 25 W | 5 W |
|---|---|---|
| Endstufe | ein GaN-Transistor je Band, gemeinsamer Kühlkörper | drei BS170 für alle Bänder, kein Kühlkörper |
| Platine | 280 × 150 mm | 225 × 120 mm |
| Versorgung | 9–16 V; für volle 25 W 13,8 V und 5 A | 9–16 V |
| Teile, ohne MwSt. und Platine | rund 230 € | rund 195 € |

Empfänger, Display, Bedienung und Firmware sind gleich.

<figure class="abb klein">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/05-bildschirme.gif">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/05-bildschirme.gif"
         alt="Animation: die Bildschirme des Geräts der Reihe nach, von Empfang mit Spektrum und Wasserfall über Senden, CW und FT8 bis zu einem gemalten und gesendeten SSTV-Bild, dem Antennenanalysator und dem Selbsttest">
  </a>
  <figcaption>Alle Bildschirme der Reihe nach, von der Firmware gezeichnet; die Stationen sind erfunden.</figcaption>
</figure>

- **Ausprobieren:** [3D-Modell](https://technikweber.github.io/OpenShortWave/3d/) ·
  [Simulator im Browser](https://technikweber.github.io/OpenShortWave/sim/)
- **Nachbauen:** Fertigungsdaten für
  [25 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-25w-v0.4) und
  [5 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-5w-v0.4) ·
  [Gehäuse für den 3D-Drucker](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/CASE.md)
- **Weiterlesen:** [OpenShortWave auf GitHub](https://github.com/TechnikWeber/OpenShortWave) (englisch) ·
  [Artikel auf Hackaday](https://hackaday.com/2026/12/08/an-ssb-transceiver-using-polar-modulation/) (englisch)

**Gebaut ist noch nichts.** Fast alles ist gerechnet, gemessen ist bisher der
heikelste Teil: die Phase aus dem Si5351. Ab hier geht es der Reihe nach, von der
ersten Frage am 2. Dezember bis heute. Der Beitrag ersetzt die Fassung vom 6.
Dezember mit ihren Updates.

[Recherche](#recherche) ·
[Erste Platine](#platine) ·
[Hackaday und Tuner](#hackaday) ·
[OSW v0.2](#v02) ·
[Erste Messung](#messung) ·
[25 Watt](#gan) ·
[Firmware](#firmware) ·
[Zwei Platinen](#zwei-platinen) ·
[Gehäuse](#gehaeuse) ·
[Begriffe](#begriffe) ·
[Stand und nächste Schritte](#stand)

## 2. Dezember: die Recherche
{: #recherche}

Wie entsteht sauberes SSB mit wenig Teilen, und was gibt es schon?

| Projekt | Sender | Offen? |
|---|---|---|
| uSDX | polar, 4800 Updates/s | Firmware ja (MIT) |
| (tr)uSDX | polar, wie der uSDX | nein, Änderungen sind nicht erlaubt (CC BY-ND) |
| QMX | polar, 12 000 Updates/s, misst sich selbst ein | nein, die Firmware ist verschlüsselt |
| Hermes-Lite 2 | linear, mit FPGA | ja, kostet aber mehrere hundert Euro |

Polar geht also klein und billig. Was fehlt, ist ein solches Gerät, das jeder
verändern darf. Zur Wahl standen drei Wege:

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/06-drei-wege.svg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/06-drei-wege.svg" loading="lazy"
         alt="Drei Blockschaltbilder untereinander. Linear: DAC, I/Q-Mischer, Treiber, Endstufe Klasse AB mit Kühlkörper, Tiefpass, Antenne. Polar: Der Si5351 liefert den Takt für eine Endstufe Klasse E, ein Abwärtswandler deren Versorgungsspannung. Hybrid: DAC, I/Q-Mischer und Begrenzer liefern den Takt, die Versorgung kommt wie bei Polar vom Abwärtswandler">
  </a>
  <figcaption>Drei Wege zum SSB-Signal.</figcaption>
</figure>

- **Linear:** ein fertiges SSB-Signal immer größer machen, ohne es zu verformen.
- **Polar:** das Signal in Phase und Hüllkurve zerlegen. Die Phase steckt im Takt
  des Si5351, der eine Schaltendstufe ansteuert, die Hüllkurve steuert deren
  Versorgungsspannung.
- **Hybrid:** wie polar, nur kommt die Phase aus einem I/Q-Mischer mit Begrenzer
  statt aus dem Si5351.

| Bei 5 W | linear | polar | hybrid |
|---|---|---|---|
| Wirkungsgrad | ≈ 50 %, leise weniger | 80–85 % | 80–85 % |
| Kühlkörper | ja | nein | nein |
| Verzerrung (IMD3) | −30 bis −36 dBc | −43 dBc | −51 dBc |
| Strom bei FT8 | 0,91 A | 0,56 A | wie polar |
| Strom bei Sprache | 0,31 A | 0,04 A | wie polar |
{: .messwerte}

Linear laut Recherche, polar und hybrid simuliert; Strom des Senders an 12 V, geschätzt.
{: .legende}

### Der Engpass: Updates pro Sekunde
{: #engpass}

Der Si5351 kennt keine Phase, nur Frequenzen. Die Firmware schreibt ihm laufend
eine neue, sodass er beim nächsten Update die gewünschte Phase erreicht. Am
schwersten ist der Zweiton, der Standardtest für SSB-Sender: An jeder Nullstelle
der Hüllkurve springt die Phase um 180°.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/07-zweiton.svg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/07-zweiton.svg" loading="lazy"
         alt="Zwei Diagramme übereinander, 2,5 Millisekunden lang. Oben die Hüllkurve des Zweitons: Bögen, die 1200-mal in der Sekunde auf null fallen. Unten die Phase: Sie springt an jeder Nullstelle zwischen 0 und 180 Grad">
  </a>
  <figcaption>Ein Zweiton, zerlegt in Hüllkurve und Phase.</figcaption>
</figure>

Ein Kniff hilft: Die Firmware legt zwei Updates genau um die Nullstelle und passt
die Hüllkurve an die Phase an, die der Si5351 wirklich hat.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/08-nullstelle.svg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/08-nullstelle.svg" loading="lazy"
         alt="Zwei Diagramme über der Zeit um eine Nullstelle, plus und minus 80 Mikrosekunden. Oben der Fehler der Amplitude: ohne den Kniff bis 0,1, mit ihm bis 0,04. Unten die Phase: ideal ein Sprung um 180 Grad, der Si5351 macht daraus eine Rampe über ein Update-Intervall von 62,5 Mikrosekunden">
  </a>
  <figcaption>Eine Nullstelle, vergrößert: schwarz ohne, orange mit dem Kniff.</figcaption>
</figure>

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/09-updaterate-gerechnet.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/09-updaterate-gerechnet.png" loading="lazy"
         alt="Zwei Diagramme über den Updates pro Sekunde von 4800 bis 48 000. Links die IMD3 im Zweiton, sie fällt mit dem Kniff von minus 29 auf minus 70 dBc; der QMX liegt mit 12 000 Updates bei minus 34 dBc. Rechts der Nachbarkanal mit einem sprachähnlichen Signal, er fällt von etwa minus 15 auf minus 65 dB">
  </a>
  <figcaption>Gerechnet: Jede Verdopplung der Updates bringt rund 12 dB. Der Stern ist der QMX, gemessen.</figcaption>
</figure>

Nach Datenblatt, mit 400 kHz auf dem I²C-Bus, schafft der Si5351 rund 8000
Updates pro Sekunde, mit 1 MHz 16 000. Die ganze Kette mit allen Fehlern der
Endstufe sieht dann so aus:

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/10-sechs-sender.svg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/10-sechs-sender.svg" loading="lazy"
         alt="Punktdiagramm der IMD3 von sechs simulierten Sendern: 12 000 Updates unkalibriert minus 29,6 dBc, kalibriert wie der QMX minus 34,4, OpenShortWave polar mit 8000 Updates minus 34,1 und mit 16 000 minus 43,3, Hybrid grob kalibriert minus 43,9, gut kalibriert minus 51,4">
  </a>
  <figcaption>Sechs ganze Sender in der Simulation, weiter links ist besser.</figcaption>
</figure>

Am Abend stand fest: **polar mit dem Si5351,** gerechnet 9 dB sauberer als die
QMX-Klasse, der Hybrid als Rückfallebene. Die Qualität steckt damit in der
Firmware, und das Gerät misst seinen Sender über den eigenen Empfänger ein.
[Recherche](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/00-research-and-concept.md) ·
[der Vergleich im Detail](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/03-polar-linear-or-hybrid.md) (englisch)

## 3. bis 6. Dezember: die erste Platine
{: #platine}

Statt eines Steckbretts entstand gleich eine Entwicklungsplatine, am ersten Tag
für ein Band, am zweiten für vier Bänder hinter Relais.

<figure class="abb">
  <div class="rahmen" style="display:grid;grid-template-columns:1fr 1.18fr;gap:10px;align-items:center">
    <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/11-platine-3-dezember.jpg"><img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/11-platine-3-dezember.jpg" loading="lazy" alt="Platine vom 3. Dezember von oben: ein Band, unten links der Pico 2, rechts leere Kreise für die Ringkerne"></a>
    <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/12-entwicklungsplatine.jpg"><img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/12-entwicklungsplatine.jpg" loading="lazy" alt="Entwicklungsplatine v0.1 von oben: vier Bänder, rechts stehende Ringkerne für 20 und 10 m und leere Plätze für 80 und 40 m"></a>
  </div>
  <figcaption>Links der 3. Dezember mit einem Band, rechts die Entwicklungsplatine mit vier.</figcaption>
</figure>

**Empfänger.** Er mischt das Signal der Antenne in einem Schritt auf Tonfrequenz.
Filter, Demodulation und Lautstärke rechnet der Pico.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/13-empfaenger.svg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/13-empfaenger.svg" loading="lazy"
         alt="Blockschaltbild des Empfängers: Antenne, Tiefpass, Bandpass, Tayloe-Detektor, zwei Operationsverstärker, 24-Bit-Codec, Pico 2. Darunter vergrößert der Tayloe-Detektor: ein Umschalter, den der Si5351 mit der vierfachen Frequenz weiterschaltet, vier Kondensatoren und zwei Differenzverstärker für I und Q">
  </a>
  <figcaption>Der Tayloe-Detektor verteilt jede HF-Periode auf vier Kondensatoren.</figcaption>
</figure>

Gerechnet liegt die Rauschzahl bei 14 bis 17 dB. Der erste Entwurf kam nur auf
24 bis 27 dB; acht andere Widerstände brachten 10 dB, gefunden allerdings erst
am 27. Dezember.

**Endstufe.** Drei BS170 arbeiten als Schalter in Klasse E: Wenn sie einschalten,
ist die Spannung an ihnen schon fast null. Strom und Spannung treffen sich kaum,
daher die 84 % Wirkungsgrad. Der Preis sind 49 V Spitze bei 12 V Versorgung,
60 V hält der BS170 aus.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/14-drainspannung.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/14-drainspannung.png" loading="lazy"
         alt="Zwei Diagramme über zwei HF-Perioden bei 14 MHz: links die Drainspannung, ein Bogen bis 49 Volt, solange die Transistoren sperren; rechts der Strom, der nur fließt, solange die Spannung fast null ist">
  </a>
  <figcaption>Gerechnet auf 20 m: links die Spannung am Schalter, rechts der Strom.</figcaption>
</figure>

Über alle Bänder kommen 4,9 bis 6,1 W heraus, ohne Kühlkörper: Bei 40 °C im Raum
wird die Sperrschicht im Dauerträger 97 °C warm, erlaubt sind 150 °C.

**Oberwellen.** Eine Schaltendstufe erzeugt sie reichlich, je Band räumt ein
Tiefpass auf. Zusammen liegt die stärkste mindestens 67 dB unter dem Träger,
vorgeschrieben sind 50 dB.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/15-tiefpaesse.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/15-tiefpaesse.png" loading="lazy"
         alt="Durchlass der vier Tiefpässe von 0,5 bis 200 Megahertz: flach bis kurz über das jeweilige Band, dann steil abfallend; Balken zeigen die Lage der zweiten bis fünften Oberwelle bei minus 40 bis unter minus 130 dB">
  </a>
  <figcaption>Die vier Tiefpässe; die kurzen Balken sind die Oberwellen des jeweiligen Bandes.</figcaption>
</figure>

## 8. Dezember: Hackaday und der Tuner
{: #hackaday}

[Hackaday stellt das Projekt vor](https://hackaday.com/2026/12/08/an-ssb-transceiver-using-polar-modulation/),
Fazit: „perhaps one to watch“. Am selben Tag gerechnet: Lohnt sich ein
Antennentuner? Ohne ihn nimmt die Firmware die Leistung zurück, sobald die
Antenne schlecht passt.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/16-tuner.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/16-tuner.png" loading="lazy"
         alt="Vier Diagramme für 80, 40, 20 und 10 m: Leistung an der Antenne über dem SWR. Ohne Tuner fällt sie von 5 Watt auf unter 2 Watt bei SWR 3, mit Tuner bleibt sie bis SWR 10 über 4 Watt">
  </a>
  <figcaption>Gerechnet bei 5 W: Leistung an der Antenne, blau mit Tuner.</figcaption>
</figure>

Bei SWR 2 bringt er 2 bis 3 dB, bei SWR 3 sind es 4 bis 5 dB. Er kommt später,
als eigenes Modul unter dem Gerät.

## 10. bis 16. Dezember: OSW v0.2
{: #v02}

Aus der Entwicklungsplatine wurde ein Gerät: 4-Zoll-Display mit Touch,
Lautsprecher und Mikrofon kamen dazu. Der Hybrid flog raus, denn mit echter
Sprache landen beide Wege im Nachbarkanal bei rund −43 dB.

<figure class="abb klein">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/17-osw-v02.jpg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/17-osw-v02.jpg" loading="lazy"
         alt="3D-Ansicht von OSW v0.2 schräg von vorn: das Display auf Abstandsbolzen, daneben Drehgeber und zwei Taster, hinten rechts die Ringkerne">
  </a>
  <figcaption>OSW v0.2, geroutet am 15. Dezember, nie gebaut.</figcaption>
</figure>

Auch die Mechanik ist gerechnet: Mit Schrauben nur in den Ecken gäbe die Platine
unter dem Drehgeber 1,2 bis 3 mm nach, wenn man ihn fest drückt. Ein Loch direkt
davor macht daraus weniger als 0,04 mm.

## 18. bis 21. Dezember: die erste Messung
{: #messung}

Bis hier hing alles an einer Annahme: dass der Si5351 so schnelle Updates
mitmacht. Um das zu messen, reichen ein Pico 2 und ein Si5351-Modul. Der Pico
spielt die Updates ab und tastet gleichzeitig den Ausgang des Si5351 ab, 150
Millionen Mal pro Sekunde.

<figure class="abb klein">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/18-si5351-testaufbau.jpg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/18-si5351-testaufbau.jpg" loading="lazy"
         alt="Foto: ein grüner Raspberry Pi Pico 2 mit USB-Kabel, darunter ein lila Si5351-Modul, beide mit blankem Schaltdraht und fünf Widerständen frei verdrahtet">
  </a>
  <figcaption>Pico 2 und Si5351-Modul, frei verdrahtet.</figcaption>
</figure>

Das erste Modul rastete nicht ein. Das zweite macht, was gerechnet war:

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/19-zweiton-gemessen.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/19-zweiton-gemessen.png" loading="lazy"
         alt="Spektrum des Zweitons mit 16 000 Updates pro Sekunde: zwei Linien bei 0 dB, daneben Mischprodukte bei minus 50 dB und darunter; die gemessenen Linien liegen genau auf den gerechneten">
  </a>
  <figcaption>Zweiton mit 16 000 Updates/s: orange gemessen, blau gerechnet.</figcaption>
</figure>

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/20-updaterate-gemessen.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/20-updaterate-gemessen.png" loading="lazy"
         alt="Links die IMD3 der Phase über den Updates pro Sekunde auf 20 m: Die Messpunkte bei 16 000 bis 50 000 Updates liegen auf der gerechneten Linie, darüber bis zu 7 dB daneben. Rechts alle vier Bänder mit 24 000 Updates: gemessen rund minus 57 dBc, wie gerechnet">
  </a>
  <figcaption>Links mehr Updates auf 20 m, rechts alle vier Bänder; orange gemessen, blau gerechnet.</figcaption>
</figure>

- **Verzerrung:** −50 dBc mit 16 000 Updates pro Sekunde auf 20 m, −57 dBc mit
  24 000 auf allen vier Bändern.
- **I²C:** fehlerfrei bis 3,75 MHz. Gebraucht wird etwa 1 MHz, das Datenblatt
  erlaubt 400 kHz.
- **Noch offen:** Das ist nur die Phase, die Hüllkurve kommt hier aus dem Modell.
  Den ganzen Sender misst erst die Platine.

[Messberichte und Rohdaten](https://github.com/TechnikWeber/OpenShortWave/tree/main/measurements) ·
[selbst nachmessen](https://github.com/TechnikWeber/OpenShortWave/tree/main/firmware/si5351-quicktest) (englisch)

### Fehler, die keine Prüfung findet
{: #fehler}

Schaltplan und Platine laufen durch die automatischen Prüfungen von KiCad. Diese
Fehler fielen erst auf, als ich mit Rechnung und Datenblatt Pin für Pin
durchgegangen bin:

| Gefunden | Fehler | Folge |
|---|---|---|
| 5. Dez. | Hüllkurvenstufe beim Einschalten nicht sicher aus | 29 V, wo 26 V erlaubt sind |
| 6. Dez. | Abgriff für den Selbstabgleich zu stark | Empfänger beim Abgleich übersteuert |
| 20. Dez. | Richtkoppler ohne Gleichstromweg | 6 mV statt 2 V, also kein SWR-Schutz |
| 20. Dez. | Relais mit falschem Pinabstand | passt nicht in seine Löcher |

## 20. bis 23. Dezember: 25 Watt
{: #gan}

v0.2 habe ich nicht bestellt, sondern gleich die nächste Platine entworfen:
weiter polar, aber mit 25 W. Jedes Band bekam seinen eigenen GaN-Transistor.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/21-sender.svg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/21-sender.svg" loading="lazy"
         alt="Blockschaltbild des Senders: Der Pico 2 steuert über I²C den Si5351 und über PWM den Hüllkurvenwandler. Beide führen zur Endstufe, bei 25 W vier Stufen mit EPC2052 unter einem Kühlkörper, bei 5 W eine Stufe mit drei BS170. Dahinter Tiefpass und Antenne; ein Koppler führt zurück in den Empfänger, der den eigenen Sender misst">
  </a>
  <figcaption>Der Sender mit beiden Endstufen; der Empfänger misst mit.</figcaption>
</figure>

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/22-leistung-25w.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/22-leistung-25w.png" loading="lazy"
         alt="Acht Diagramme: oben die Ausgangsleistung bei 11 Volt über der Frequenz auf 80, 40, 20 und 10 m, sie liegt bis auf das obere Ende von 10 m über 25 Watt; unten der Wirkungsgrad zwischen 81 und 91 Prozent">
  </a>
  <figcaption>Gerechnet: Leistung und Wirkungsgrad je Band, blau der eingebaute GaN-Transistor.</figcaption>
</figure>

Das sind 25 W auf jedem Band mit 80 bis 91 % Wirkungsgrad; nur am oberen Ende von
10 m braucht es dafür etwas mehr Spannung.

**Wärme.** Im Dauerträger mit 25 W wird der heißeste Transistor rechnerisch
122 °C warm, bei 40 °C im Raum. Erlaubt sind 150 °C, die Firmware nimmt schon ab
125 °C Leistung zurück.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/23-waerme-25w.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/23-waerme-25w.png" loading="lazy"
         alt="Links die Temperatur der Sperrschicht über der Verlustleistung, rund 21 Grad je Watt; Punkte zeigen die vier Bänder bei 25 Watt zwischen 57 und 122 Grad. Rechts die Erwärmung nach einem Sprung um 1 Watt über der Zeit">
  </a>
  <figcaption>Links die Sperrschicht je nach Verlust, die Punkte sind 25 W; rechts ihr zeitlicher Verlauf.</figcaption>
</figure>

**Und wenn die Antenne abreißt?** Bei voller Leistung setzt der Transistor dann
bis zu 77 W um und wäre nach 0,08 ms zu heiß. Die Firmware regelt nach etwa
35 µs ab, damit bleibt er bei höchstens 142 °C.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/24-schutz-25w.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/24-schutz-25w.png" loading="lazy"
         alt="Vier Diagramme: erlaubter Dauerträger über dem SWR, Zeit bis 150 Grad nach einer plötzlichen Fehlanpassung, höchste Sperrschichttemperatur je nach Zeit bis zum Abschalten, Drainspitze, falls die Ansteuerung stehen bleibt">
  </a>
  <figcaption>Links oben der erlaubte Dauerträger, links unten die Sperrschicht je nach Abschaltzeit.</figcaption>
</figure>

Am 23. Dezember war die Platine geroutet, und das echte Kupfer kam in die
Rechnung. Bei Schaltzeiten um eine Nanosekunde zählt jeder Millimeter: In der
Gate-Schleife stecken 3,1 statt 1 nH, 80 und 40 m bekamen deshalb größere
Gate-Widerstände.

<figure class="abb klein">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/25-lagen-25w.jpg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/25-lagen-25w.jpg" loading="lazy"
         alt="Die vier Kupferlagen der 25-W-Platine in vier Farben: oben links die Bauteilseite, oben rechts die durchgehende Massefläche, unten links die Lage mit den Versorgungen, unten rechts die Unterseite">
  </a>
  <figcaption>Die vier Kupferlagen der 25-W-Platine.</figcaption>
</figure>

## 23. bis 25. Dezember: die Firmware
{: #firmware}

Die Firmware kann in SSB (USB und LSB), CW, AM und FM senden und empfangen.
Beim AM-Empfang lässt sich zusätzlich ein Synchrondetektor (SAM) einschalten.
FT8, FT4 und die WSPR-Bake kommen ohne PC aus. Dazu kommen Antennenanalysator,
Selbsttest und Selbstabgleich. Die Firmware läuft schon mit Ton im [Simulator im Browser](https://technikweber.github.io/OpenShortWave/sim/).

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/26-alle-bildschirme.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/26-alle-bildschirme.png" loading="lazy"
         alt="Übersicht der Bildschirme: Empfang, Bänder, Frequenz, CB-Kanäle, Speicher, DSP, Senden, Sprache, CW, FT8 und FT4, WSPR, viermal SSTV, Antenne, Menü, Einstellungen, Selbsttest und Touch-Abgleich">
  </a>
  <figcaption>Alle Bildschirme, 480 × 320 Pixel. FT4 sieht aus wie FT8.</figcaption>
</figure>

Auf dem echten Pico 2 fiel auf, was der Simulator nicht zeigt:

- **Neustarts:** Sobald Windows die USB-Soundkarte einrichtete, stürzte die
  Firmware ab. Schuld war ein bekannter Fehler in TinyUSB, er ist jetzt umgangen.
- **Tonlücken:** USB kam nur einmal je Runde der Hauptschleife an die Reihe. Mit
  eigenem Interrupt lief der Ton eine Stunde ohne Lücke.
- **Stack:** Kern 0 hatte 4096 Bytes. Eine Rechnung zeigte, dass sie nicht
  reichen, gemessen braucht er 4744. Jetzt hat er 8192.

## 26. bis 28. Dezember: zwei Platinen, ein Gerät
{: #zwei-platinen}

Fehler, die bei der 25-W-Platine auffielen, steckten auch in v0.2. Also bekam die
5-W-Platine eine neue Version mit demselben Empfänger. Die gemeinsamen
Schaltungen zeichnet ein Skript für beide, und die Firmware erkennt, auf welcher
Platine sie läuft.

**Ringkerne.** Auch jede Spule ist gerechnet. Die übliche Formel (A_L mal
Windungszahl im Quadrat) gibt hier ein bis zwei Windungen zu viel an. Die
25-W-Platine hätte damit auf 20 m nur 4 W gebracht.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/27-ringkerne.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/27-ringkerne.png" loading="lazy"
         alt="Für jede Spule beider Platinen die Abweichung der Induktivität vom Sollwert: Der Abgleichbereich mit den gerechneten Windungen enthält den Sollwert, die Windungszahl nach der Formel liegt immer 5 bis 64 Prozent darüber">
  </a>
  <figcaption>Blau: der Abgleichbereich mit den gerechneten Windungen; orange: das Mindeste nach der Formel.</figcaption>
</figure>

**SSTV.** Neu dazugekommen: Bilder empfangen, auf dem Touchscreen malen und
senden, ohne PC.

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/28-sstv.png">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/28-sstv.png" loading="lazy"
         alt="Drei Bildschirme nebeneinander: ein gemaltes Bild mit Antennenmast und CQ SSTV, dasselbe Bild beim Senden, dasselbe Bild wieder empfangen mit etwas Rauschen">
  </a>
  <figcaption>Gemalt, gesendet, zurückbekommen (im Simulator).</figcaption>
</figure>

**Bestellen.** JLCPCB kann rund 200 Kleinteile samt Relais bestücken. ICs,
HF-Kondensatoren, Buchsen und Ringkerne lötet man selbst, bei 25 W auch die
GaN-Transistoren, mit Heißluft.

## 29. Dezember: das Gehäuse
{: #gehaeuse}

Unterteil, Deckel, zwei Taster und ein Drehknopf, alles ohne Stützen druckbar.
Ein Skript baut sie aus der Platinendatei: Wandert eine Buchse, wandert ihr
Ausschnitt mit. Der Knopf sitzt bündig im Deckel, damit ihn die Hand am
Touchscreen nicht verstellt; wer lieber greift, druckt einen aufgesetzten.
Für den größeren Knopf ist der Drehgeber auf beiden Platinen nach links gerückt:
Das ist v0.4. Gedruckt ist noch nichts.

Auch die Firmware kam weiter: Auf 11 m schaltet der Knopf die CB-Kanäle 1 bis 80
durch, und solange eine Hand am Touchscreen ist, ruht er. Der Sender misst sich
jetzt beim Sprechen auf die Antenne ein und hält die eingestellte Leistung,
[mehr dazu unten](#stand).

<figure class="abb klein">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/29-gehaeuse-zerlegt.jpg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/29-gehaeuse-zerlegt.jpg" loading="lazy"
         alt="Das 25-W-Gerät zerlegt, von unten nach oben: Unterteil, Platine mit Display und Kühlkörper, Lautsprecher und Taster, Deckel und Drehknopf">
  </a>
  <figcaption>Das 25-W-Gerät, zerlegt.</figcaption>
</figure>

<figure class="abb">
  <a href="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/30-gehaeuse-innen.jpg">
    <img src="/assets/2026-12-29-openshortwave-erst-gerechnet-dann-gebaut/30-gehaeuse-innen.jpg" loading="lazy"
         alt="Deckel des 25-W-Geräts von innen mit Lautsprecherring, versenktem Drehknopf, Displayöffnung und Kühlkörperfenster, darunter das Unterteil von oben mit Schraubdomen und Lüftungsschlitzen, beides beschriftet">
  </a>
  <figcaption>Deckel von innen und Unterteil von oben.</figcaption>
</figure>

## Begriffe
{: #begriffe}

- **Hüllkurve und Phase:** Ein SSB-Signal ist ein Sinus, dessen Stärke und
  Phasenlage sich im Takt der Sprache ändern.
- **Zweiton und IMD3:** Zwei gleich starke Töne gehen in den Sender. Was daneben
  neu entsteht, ist Verzerrung und stört die Nachbarn. Die Linien direkt neben
  den beiden Tönen heißen IMD3.
- **dBc:** Abstand zum eigentlichen Signal. −40 dBc sind ein Zehntausendstel der
  Leistung.
- **SWR:** wie gut die Antenne passt. 1 ist perfekt, bei 2 kommen 11 % der
  Leistung zurück, bei 3 schon 25 %.
- **Träger, Dauerträger:** ein Signal mit voller, gleichbleibender Leistung wie
  bei FT8. Es heizt am meisten.
- **Rauschzahl:** wie viel eigenes Rauschen der Empfänger dazugibt. Kleiner ist
  besser.

## Stand und nächste Schritte
{: .update #stand}

Stand am 29. Dezember: Beide Platinen sind geroutet, durchgerechnet und mit
Bestelldateien und Gehäuse veröffentlicht. Gebaut hat sie noch niemand, also zum
Mitbauen und Testen, nicht als fertiges Gerät.

| Frage | Antwort | Beleg |
|---|---|---|
| Wie sauber ist das Signal? | IMD3 −43 dBc an 50 Ω, −41 dBc an einer Antenne mit SWR 2 | gerechnet, die Phase gemessen |
| Wie stark? | 25 W auf jedem Band, mit der kleinen Platine 5 W | gerechnet |
| Wie empfindlich ist der Empfänger? | Rauschzahl 14–17 dB | gerechnet |
| Oberwellen? | 72 dB (25 W) und 67 dB (5 W) unter dem Träger | gerechnet |
| Läuft die Firmware? | ganz im Simulator, das Grundgerüst auf dem Pico 2 | getestet |

Eingemessen wird an einem 50-Ω-Abschluss. An einer Antenne mit SWR 2 blieben
damit im schlechtesten Fall nur −29 dBc
([die Rechnung](https://github.com/TechnikWeber/OpenShortWave/blob/main/sim/pa/README.md#the-calibration-and-the-antenna)).
Deshalb hört das Gerät beim Sprechen den eigenen Sender mit und lernt die Antenne
dazu: Im Simulator sind es nach zwei Sekunden wieder −41 dBc
([so geht es](https://github.com/TechnikWeber/OpenShortWave/blob/main/firmware/osw/README.md#the-calibration-follows-the-antenna),
beides englisch).

Auch die Leistung hängt von der Antenne ab: Bei SWR 2 gingen im Simulator statt
der eingestellten 25 W bis zu 43 W hinaus. Jetzt regelt das Gerät in wenigen
Millisekunden auf die eingestellte Leistung zurück
([so geht es](https://github.com/TechnikWeber/OpenShortWave/blob/main/firmware/osw/README.md#the-power-towards-the-antenna),
englisch).

So geht es weiter:

1. **Fachleute schauen über Schaltplan und Platine.** Wer mitprüfen will: Die
   Unterlagen liegen bereit für
   [25 W](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/osw-25w/REVIEW.md) und
   [5 W](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/osw-5w/REVIEW.md)
   (englisch).
2. **Die erste Spule wickeln und nachmessen,** bevor die anderen drankommen.
3. **Die 25-W-Platine bestellen,** das Gehäuse drucken.
4. **Die Hüllkurvenstufe messen,** dann den ganzen Sender mit dem Zweiton.
5. **Senden,** sobald der Schutz auf der Platine geprüft ist.

Welche Variante würdest du bauen? [Auf Discord](https://discord.gg/3g5RCQpu8F) sprechen wir
über die ersten Aufbauten und Messungen. Du kannst auch direkt
[auf GitHub mitdiskutieren](https://github.com/TechnikWeber/OpenShortWave/discussions).

Alle Links noch einmal:

- [OpenShortWave auf GitHub](https://github.com/TechnikWeber/OpenShortWave) mit
  [allen Dokumenten](https://github.com/TechnikWeber/OpenShortWave/blob/main/docs/README.md) (englisch)
- [3D-Modell](https://technikweber.github.io/OpenShortWave/3d/) beider Platinen, mit Gehäuse und allen Bildschirmen
- [Simulator der Firmware](https://technikweber.github.io/OpenShortWave/sim/), dazu
  [Bedienpanel](https://technikweber.github.io/OpenShortWave/panel/) und
  [Werkstatt](https://technikweber.github.io/OpenShortWave/workshop/) im Browser
- Fertigungsdaten mit Gerber-Dateien, Stückliste, Schaltplan und Gehäuse:
  [25 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-25w-v0.4),
  [5 W](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-5w-v0.4)
- [Gehäuse](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/CASE.md),
  [Wickelanleitung](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/WINDING.md) und
  [Bestellhinweise](https://github.com/TechnikWeber/OpenShortWave/blob/main/hardware/README.md#ordering-with-assembly-at-jlcpcb) (englisch)
- [Alle Rechnungen mit ihren Diagrammen](https://github.com/TechnikWeber/OpenShortWave/blob/main/sim/README.md) und
  [alle Messungen](https://github.com/TechnikWeber/OpenShortWave/blob/main/measurements/README.md) (englisch)
- [Si5351-Schnelltest](https://github.com/TechnikWeber/OpenShortWave/tree/main/firmware/si5351-quicktest) zum
  Nachmessen an einem Abend (englisch)
- [Artikel auf Hackaday](https://hackaday.com/2026/12/08/an-ssb-transceiver-using-polar-modulation/) (englisch)
- [OSW v0.2 im Archiv](https://github.com/TechnikWeber/OpenShortWave/releases/tag/osw-v0.2), bitte nicht mehr bestellen
