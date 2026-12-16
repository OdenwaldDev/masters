# Mörlenbach Masters · Übergabe

Stand: 15.12.2026. Diese Datei ist für jeden, der an der Seite weiterarbeitet, auch für ChatGPT oder Codex.

## Worum es geht

Die Mörlenbach Masters (Kurzform MM, erste Ausgabe MM27) sind ein neues Hallenturnier der Fußballabteilung des SV/BSC Mörlenbach. Vorbild sind Icon League, Baller League und Kings League: kurze Spiele, Sonderregeln, Licht aus, Stream, Clips. Diese Seite ist die **Konzept- und Pitchseite** für Partner und für die Ideengruppe. Ein Admin-Bereich kommt später dazu.

- Adresse: https://masters.kaderwerk.pro (GitHub Pages aus diesem Repo, Datei `CNAME`)
- Ausführliches Konzept: Claude Doc „Mörlenbach Masters: Konzept“ (https://claude.ai/artifact/EiY6iuZaf1r9m7RYhrJ6C1)
- Projekt-App der Ideengruppe (Aufgaben, Ideen, Moodboard, Abstimmungen): https://claude.ai/artifact/TxjFwjNoJhrRAksJzt7Gf2

## Aufbau

```
index.html   die ganze Seite: HTML, CSS und ein kleines Skript, keine Bibliotheken
img/         WebP, Vektorzeichen, PDF, lokale Schrift und Lizenz
CNAME        masters.kaderwerk.pro
UEBERGABE.md diese Datei
```

Die Seite führt von der Tribüne über den Hallenvergleich und das Shootout zum Auftritt, den Partnerideen und dem Kontakt. Das Skript steuert das Mobilmenü, den Vergleich und eine lokale Fünf-Sekunden-Demo. Keine Datenerfassung und kein Mailversand. Links öffnen das eigene Mailprogramm.

## Ballstudie

Zwischen Halle und Shootout dreht der Scrollweg einen Masters-Entwurf. Originale Panelgrafik und Funktionsweise siehe STYLEGUIDE.md. Die Szene setzt bei reduzierter Bewegung aus. Kein offizieller Spielball, keine Partnerschaft bestätigt. Über HTTP testen, da Chrome das Lesen von Canvas-Pixeln bei file:// einschränkt.

## Aktueller Webauftritt

STYLEGUIDE.md enthält Bildregie, Typografie, Quellen und Abnahme. Einstieg mit SVG-Intro und Lichtlauf. Hallenvergleich scrollgeführt auf großen Bildschirmen, sonst manuell. Ein Klick überstimmt die Automatik. Neue lokale Schriften Manrope und Caveat. Die Präsentation wird weiterhin von Hand gesteuert. Browserprüfungen in Chrome mit und ohne reduzierte Bewegung. Physisches iPhone und Publikumstest stehen aus. Die aktuelle CSS/JS-Animation übernimmt den Einstieg. Ein separater MP4-Clip ist optional.

## Kreativrunde 15.12.2026

Agenten für Bildregie, Partner und Helfer haben unabhängig geprüft. Der erste Bildschirm zeigt spielnacht.webp als KI-Lichtstudie, das Spielprinzip und die Direkteinstiege in die Präsentation und die Bandenprobe. Drei Hallenansichten: Original, Kunstrasen und Finale. Der Ball ist beim Shootout. Helfer können ihren Wunschbereich per Mailentwurf mitteilen. Die früheren Ausführungen zum Einstieg sind historisch. Prüfroutine für Folgerunden in AGENTS.md.

Gegenprüfung: Browser bei 320, 390, 768, 1024 und 1280 px, Präsentation auch bei 901 px. Alle sechs PDF-Seiten gerendert und geprüft. Beim Umschalten die Sichtbarkeit aller Ebenen kontrollieren, da img mit display:block das hidden-Attribut überstimmen kann. Ausstehend: echte Rückmeldung von Partner und Helfer aus der Region.

## Präsentation für Partnergespräche

Sechs manuell gesteuerte Folien. Die Navigation öffnet die erste Folie, der Partnerbereich direkt die Bandenprobe. Weiter per Tastatur, Wischen oder Schaltflächen. Eingaben für Musterflächen werden ausschließlich als Text im offenen Dialog verwendet und beim Schließen geleert. Der Download img/masters-pitch.pdf enthält neutrale Beispiele. Bei Änderungen an den Folien die PDF separat nachziehen und alle sechs Seiten prüfen.

## Zweite Runde

Einstieg mit Spielball, Modus im Entwurf und getrennten Zugängen für Hallenansicht und Partner. Vergrößerbare Galerie mit Pfeiltasten und Escape. Geprüfte Vorbilder: https://www.theiconleague.com/ und https://ballerleague.uk/en. Keine fremden Logos oder Turnierdaten übernommen.

## Gestaltungsstand 15.12.2026

Gewählt ist die räumliche Hausecke B. Die beiden M teilen sich eine Kante. Originalpfade im Symbol #mm sowie in img/mm-glut.svg. Nicht mit älteren Logoentwürfen mischen. Glut #FF6036, Schatten #CE321B, Nacht #101920 und Papier #F6F2E9. Anton wird lokal mit Lizenz ausgeliefert. Die Wortmarke ist in Pfade umgewandelt.

* Partner als einheitliche Bezeichnung, keine Gedankenstriche, keine Telefonnummern. Kontakt ausschließlich fussball@sv-moerlenbach.de.
* Zahlen nur mit Beleg. Spielzeit und Regeln sind Ideen. Keine Zusagen zu Reichweite, Spielstätte, Preisen, Mannschaften oder Terminen.
* Keine Canva-Bilder. Keine echten Spielernamen oder erkennbaren Kinder. Der Fokus liegt auf der Halle und dem Aufbau. Die frühere Personenserie wurde verworfen.
* halle-bestand.webp ist das bereitgestellte Foto 04. halle-plan.webp ist eine KI-Studie auf dieser Basis. Der Vergleich nutzt die Originalwand als obere Ebene. Einzelne Tafeln können abweichen. Die Fotos dienen nicht als Nachweis aktueller Partnerschaften. Die vier Anwendungen sind mit Imagegen erstellte Entwürfe. Das neue Einstiegsmotiv spielball.webp ist eine KI-Nahaufnahme auf Grundlage der Hallenstudie und der Hausecke.
* Tests mit Chrome bei 320, 390, 768, 1024 und 1280 px. Prüfen: Menü, beide Hallenansichten, Regeln, Countdown und Zurücksetzen, Linkziele, Bildladefehler, horizontale Überläufe. Screenshots lokal außerhalb des Repos.

## To-dos

**Für die Seite**

- [x] Hallenmotiv und Umschalter anstelle der früher gewünschten Personenserie.
- [x] Hausecke als SVG und PDF in Glut, Nacht, Schwarz und Weiß.
- [x] Hochformat img/story-9x16.webp und Querformat img/masters-16x9.webp.
- [x] Vier Anwendungen als WebP: Story, Leinwand, Ticket, Leibchen. Die Geheimkarte entfällt auf Wunsch des Vereins.
- [x] Open Graph mit 1200 × 630 und absoluter HTTPS-Adresse.
- [ ] Optionaler kurzer Hero-Clip. Derzeit bewusst ruhiges Foto.
- [ ] Vor verbindlichen Angeboten Hallenmaße, Bodenfreigabe, Ballfangnetze, aktuelle Tafeln, Zugänge und Kamerasicht vor Ort prüfen.
- [ ] Vor Produktion Mockups durch Druckdaten mit originalen Vektorpfaden ersetzen. Bildrechte und Streamrechte für die Veranstaltung klären.

**Für den Inhalt (Entscheidungen der Ideengruppe, erst dann auf die Seite)**

- [ ] Datum und Halle.
- [ ] 12 oder 16 Teams, nur Herren oder auch Frauen und Mixed.
- [ ] Welche Gamechanger in Ausgabe eins kommen (höchstens vier oder fünf).
- [ ] Turniergenehmigung des Kreises oder Einladungsturnier.
- [ ] Partnerpakete mit Preisen.
- [ ] Kids-Masters am Vormittag ja oder nein.

**Später: Admin-Bereich**

- [ ] Anmeldung für Teams (Name, Kontakt, Kader), Freigabe durch die Leitung.
- [ ] Spielplan und Live-Ergebnisse, die auch Leinwand und Stream-Overlay füttern.
- [ ] Partnerverwaltung (wer hat welchen Moment).
- [ ] Am besten als Bereich der Vereins-App (Supabase, Repo `OdenwaldDev/svbsc-app`), nicht als zweites System.

## Veröffentlichen

GitHub Pages veröffentlicht main direkt unter https://masters.kaderwerk.pro/. DNS und HTTPS sind eingerichtet. Beim nächsten Update nach dem Push Live-Inhalt, Menü, Medien und Linkvorschau prüfen.

## 15.12.2026 | Vom Mittelkreis ins Duell

- [x] Hallenmotiv und Ballstudie verbunden. Dunkle Umrandungen und Glanz reduziert, ein MM im Schlussbild. Übergänge zu Shootout, Galerie und Kontakt per CSS. Bei reduzierter Bewegung steht das Motiv still.
- [x] Lokaler Chrome-Test bei 320, 390, 768, 1024 und 1280 Pixeln mit beiden Bewegungseinstellungen. Vor- und Rücklauf der Kugel bei 390 und 1280 geprüft.
- [ ] Echte Geräte und Rückmeldung aus der Partnerpräsentation stehen aus. Die Kugel ist ein gerenderter Entwurf. Die Naht ist in die Textur gezeichnet.

## 15.12.2026 | Weschnitztalhalle als verbindliche Bildgrundlage

- [x] Ausgangsbild halle-bestand.webp, Nutzerfoto 124365e2 von der Tribüne. Für weschnitz-feld und weschnitz-licht werden Spielfläche und Banden aus den bisherigen Konzepten über die Aufnahme gelegt. Halle und Bestandstafeln bleiben aus dem Original. Die Spielfläche ist eine Visualisierung, keine Aufnahme eines aufgebauten Platzes.
- [x] Shootout, Bandenprobe, Leinwandgrafik, Handy und Ticket auf dieselbe Perspektive umgestellt. Ball-Fallback zeigt nur das MM. Linkvorschau und sechs PDF-Seiten neu ausgegeben.
- [ ] Neue Blickwinkel erst mit weiteren Originalaufnahmen. Vor Ort Maße, Sichtachsen, Netzpositionen und aktuelle Belegung der Tafeln prüfen. Für künftige Motive gilt AGENTS.md.

## 15.12.2026 | Plakat und Hallenfahrt

- [x] Plakat mit großem Masters-Schriftzug und Jahresmarke, Bildöffnung beim Scrollen, größere Galerie und klickbare Partneransicht. Die Vorschau öffnet Folie 3. Neue Linkvorschau in 1200 mal 630.
- [x] GSAP 3.15.1 und Fitty 2.4.2 in index.html eingebettet. Lizenzhinweise im Skript erhalten. Keine CDN-Anfragen. Kein Scroll-Ersatz. Das lokale Labor enthält weitere optionale Werkzeuge, die nicht Teil der ausgelieferten Seite sind.
- [x] Chrome bei 320, 390, 768, 1024 und 1280 px in beiden Bewegungseinstellungen. Plakat zusätzlich bei 1920 px. Bandenprobe bei 390 und 1280 px auf Folie 3 geprüft.
- [ ] Physisches iPhone und externe Rückmeldungen offen.

## 15.12.2026 | Visuelle Prüfrunden und Interaktion

- [x] Sichtprüfung vor und nach den Änderungen. Die Galerie zeigt die vollständigen 4:3-Entwürfe. Der Partnerbereich ordnet die geplanten Beiträge zeitlich. Kurze Displays behalten die Ballbeschriftung im Bild.
- [x] Direkter Vergleich von Originalaufnahme und Lichtkonzept mit Maus, Touch-Emulation, Pfeiltasten, Pos1, Ende und Escape. Ein Klick auf eine Hallenansicht beendet den Vergleich.
- [x] Nahtrelief ergänzt und doppelte Berechnung bei unveränderter Position vermieden. Bei Größenwechseln wird die Auflösung angepasst. Vor- und Rücklauf bei 390 und 1280 px auf identische Drehposition geprüft.
- [x] Browserprüfungen in fünf Breiten mit und ohne reduzierte Bewegung. Größenwechsel von 320 x 568 über Querformat bis 1920 x 1080.
- [ ] Physisches Smartphone, Vor-Ort-Abgleich der Halle und Rückmeldungen von Gästen bleiben externe Prüfungen. Die Balloberfläche ist ein digitaler Entwurf.

## 15.12.2026 | Korrektur am rechten Tor

- [x] Alte Bildkante schnitt durch die Querlatte. Übergang jetzt oberhalb des Tors und unter den Tafeln, mit weichem Rand. Das hochgezogene Netz auf dem Originalfoto bleibt erhalten. Jahresmarke links und Bildposition für schmale Geräte angepasst.
- [x] Fünf Motive neu exportiert, jeweils 1800 x 1350 unter 250 KB. Logo, Linkvorschau und sechs PDF-Seiten visuell geprüft. Originale Tribünenaufnahme mit 638 x 480 begrenzt die Detailtreue der bestehenden Tafeln. Für Print eine höher aufgelöste Originalaufnahme bevorzugen.

## 16.12.2026 · Flutlichtausgabe

- [x] Hallenentwurf als bildfüllender Einstieg, neuer Schriftzug mit gezeichneter 27, Scrollübergang und Linkvorschau.
- [x] Galerie als Fotoabzüge, Partnerauswahl für Bande, Countdown und Fanblockpreis.
- [x] Chrome bei 320, 390, 768, 1024 und 1280 Pixeln getestet. Menü, Hallenwechsel, Galerie, Countdown und Bandenvorschau geprüft.
- [ ] Termin und Spielort bleiben offen. Die ursprüngliche PDF wurde gestalterisch nicht verändert.

## 16.12.2026 · Das letzte Duell

Der Einstieg führt über die orange Eintrittskarte in eine fünfsekündige, pausierbare Typosequenz. Der Weg zum Tor ist auf der Hallenstudie skizziert. Der Vergleich startet geöffnet. Das Schlussplakat verwendet eine Ansicht des eigenen Ballrenderers (img/ball-print.webp). Die Halle bleibt ein Entwurf auf Grundlage der Originalaufnahme.

Chrome lokal bei 320, 390, 768, 1024 und 1280 Pixeln geprüft. Normale und reduzierte Bewegung, sechs Folien, Firmenvorschau, Countdown, Galerie, Pause und Sprünge zu Kontakt und Partner geprüft. Keine echten Nutzertests. PDF unverändert. Veröffentlichung dieser Runde noch offen.
