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
img/         Moodbilder als WebP (mit Leonardo erzeugt, keine echten Fotos)
CNAME        masters.kaderwerk.pro
UEBERGABE.md diese Datei
```

Abschnitte der Seite in dieser Reihenfolge: Hero, Idee (mit Zahlen), Format (Gamechanger-Karten), Der Abend (Ablauf), Look (Logo, Farben, Schrift, Entwürfe), Reichweite, Partner (mit Kontakt). Die Gamechanger, die Farben, der Ablauf und die Phasen stehen als Listen im Skript am Ende (`GC`, `SW`, `TL`, `PH`).

## Regeln (gelten immer)

- Immer „Partner“, nie „Sponsor“.
- Keine Gedankenstriche (– oder —) in Texten, auch nicht bei Zahlenspannen: „6 bis 13 €“.
- Keine echten Spielernamen, keine Fotos von Kindern ohne Einwilligung der Eltern.
- Kontakt nach außen nur `fussball@sv-moerlenbach.de`. Nie die Telefonnummer der Geschäftsstelle.
- **Keine Bilder aus Canva.** Bilder entstehen mit Leonardo (bestes Fotomodell) oder sind echte Fotos.
- Nichts erfinden: Datum, Halle, Preise und Teams sind noch offen und bleiben auf der Seite offen, bis sie feststehen.
- Zahlen nur mit Quelle. Die drei Zahlen im Abschnitt Idee stammen aus dem HHL Football Fact Sheet „Indoor Ligen“, Februar 2026.

## Look

| Rolle | Farbe | Hex |
| --- | --- | --- |
| Grund | Hallennacht | #07080B |
| Signal | Vereinsorange | #FF8731 |
| Licht | Sportblau | #2F8BEF |
| Schrift | Kreide | #F6F6F2 |
| Akzent, sparsam | Flutlicht-Lime | #D7FF3A |

Schriften (Google Fonts): Anton für Headlines in Großbuchstaben, Barlow Condensed für Zeilen und Namen, Barlow für Text, JetBrains Mono für Zeiten und Spielcodes (`MM27 · GR A · SPIEL 04`).

Zeichen: zwei M, die sich wie zwei Tore gegenüberstehen, getrennt von einer blauen Mittellinie. Es steht als SVG-Symbol `#mm` in `index.html`. Eine finale Vektorfassung fehlt noch.

Bildsprache: dunkle Halle, harte Lichtkanten in Orange und Blau, Nebel, Körnung, Kampagnenfoto statt Stockfoto.

## Bilder in img/

Alle mit Leonardo (Phoenix 1.0, Alchemy, Stil Cinematic) erzeugt, ohne Menschen, Schrift und Marken. Die Prompts als Vorlage für weitere Bilder:

| Datei | Prompt (gekürzt) |
| --- | --- |
| mm-arena | small German sports hall as premium night arena, black turf, orange LED boards left, blue right, haze, light beams |
| mm-tunnel | empty player tunnel to a lit indoor pitch, orange LED strips on the walls, black tiles, low angle |
| mm-ball | futsal ball on the centre spot, orange rim light left, blue right, black background, macro |
| mm-pokal | chrome and matte black trophy on black stone, hard spotlight, orange and blue reflections, smoke |
| mm-bande | low angle close-up of turf and a board with orange LED strip, blue bokeh |
| mm-schuhe | black indoor shoes on a wooden locker bench, spotlight, orange side light |
| mm-halle | packed dark sports hall from the stands, glowing pitch, LED boards |
| mm-konfetti | orange and blue confetti in white light beams, dark arena |

Hinweis: Im Tunnelbild hängt ein kleines „EXIT“-Schild. Bei Bedarf neu rechnen.

## To-dos

**Für die Seite (Grafik und Inhalt)**

- [ ] Zweite Bildrunde mit Menschen: Spieler im Licht beim Einlauf, Jubel, Torwart im Shootout, Zuschauer. Modell: das beste Fotomodell bei Leonardo (zum Beispiel Lucid Realism), hyperrealistisch, Look einer Profi-Kampagne.
- [ ] Logo final als Vektor (SVG und PDF), mit Varianten hell, dunkel, einfarbig.
- [ ] Key Visual im Hochformat (Story 9:16) und Querformat (16:9) für Ankündigung.
- [ ] Mockups echt aussehen lassen: Leibchen, Ticket, Leinwand, Story als Bilder statt Zeichnung.
- [ ] Open-Graph-Bild 1200 × 630 für Link-Vorschauen (`og:image` mit voller Adresse).
- [ ] Kurzer Clip (10 bis 15 Sekunden) für den Hero: Licht geht an, LED läuft die Bande entlang.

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

Jeder Commit auf `main` geht über GitHub Pages direkt live. Für `masters.kaderwerk.pro` braucht es einmal einen DNS-Eintrag bei STRATO: Subdomain `masters`, CNAME auf `odenwalddev.github.io` (wie bei `partner.kaderwerk.pro`). Danach in GitHub unter Settings, Pages „Enforce HTTPS“ einschalten.
