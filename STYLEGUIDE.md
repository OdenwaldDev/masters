# Mörlenbach Masters | Gestaltung und Bewegung

## Leitidee

Vom Platz auf der Holztribüne bis hinunter zur weißen Linie. Ein bekannter Ort verändert sich vor den Augen der Gäste. Die erste Einstellung zeigt das Ziel, die zweite den Weg dorthin. Im Shootout können die Gäste selbst erleben, wie kurz fünf Sekunden sind.

## Zeichen und Schrift

Die beiden Flächen der Hausecke B haben eine gemeinsame Kante. Die Vektorpfade stehen in img/mm-glut.svg. Auf dunklem Grund die Wortmarke in Glut und Papier verwenden, auf hellen Flächen Nacht oder Schwarz. Das Zeichen erhält rundum mindestens die Breite eines äußeren Stamms. Mindestbreite 24 CSS-Pixel. Keine Perspektivverzerrung, Glanzeffekte oder zusätzlichen Umrisse.

| Einsatz | Festlegung |
| --- | --- |
| Bühne | #0B1014 für Hintergrund, Abdeckungen und dunkle Schrift |
| Papier | #F6F3EB für Leseflächen und Schrift auf Foto |
| Glut | #FF6036 für aktive Zustände und das linke M |
| Schatten | #CE321B für die rechte Fläche des M |
| Titel | Anton, Versalien. Nur der Haupttitel neigt sich um fünf Grad. Umlaute nicht abschneiden. |
| Lesetext | Manrope, 16 bis 25 px, maximal 56 Zeichen pro Zeile |
| Anmerkung | Caveat 600 für die handschriftliche Zeile und Bildunterschriften |
| Orientierung | Monospace für Entwurfsstatus und Kapitel |

Die Webfonts werden lokal ausgeliefert. Lizenztexte liegen neben den Dateien in img/.

## Regie

1. Die beiden Hälften setzen sich innerhalb von 405 ms zusammen. Nach 450 ms öffnet sich die Fläche entlang der Hausecke. Spätestens nach 1,25 Sekunden ist sie entfernt. Ein Eingriff beendet die Abdeckung sofort. Direkte Sprunglinks starten ohne Intro.
2. Licht und Titel erscheinen versetzt. Der Strich folgt der Bande. Für andere Fotos den Verlauf anhand der Bildkoordinaten neu einmessen. Keine Bewegungsschleife.
3. Am großen Bildschirm bleibt das Foto stehen. Die drei Absätze führen vom Bestand über den Aufbau bis zur Finalbeleuchtung. Ein bewusster Klick hat Vorrang bis zum Neuladen. Auf schmalen und flachen Bildschirmen steuern ausschließlich die drei Tasten das Bild.
4. Der Countdown beginnt nur auf Tastendruck. Der Ring folgt der Restzeit. Die Galerie öffnet auf Wunsch eine Einzelansicht. Die Präsentation bleibt manuell.
5. Bei reduzierter Bewegung bleiben Bild, Navigation und Titel von Beginn an sichtbar. Die Uhr zählt sekundengenau. Keine erzwungene Scrollgeschwindigkeit und kein automatischer Ton.

## Vorbilder und technische Auswahl

- [Apple AirPods Pro](https://www.apple.com/de/airpods-pro/) für die bildfüllende Einstiegsszene und den Wechsel zwischen Totale und Detail. [Apple Motion](https://developer.apple.com/design/human-interface-guidelines/motion) für verständliche Rückmeldung und Rücksicht auf reduzierte Bewegung.
- [The Icon League](https://www.theiconleague.com/) für die kompakte Navigation und Sporttypografie. [Nike Fußball](https://www.nike.com/de/fussball) für den Wechsel der Motive. [Red Bull](https://www.redbull.com/de-de) für den Übergang von der Bühne zur redaktionellen Fläche.
- [Motion](https://github.com/motiondivision/motion) und [GSAP](https://github.com/greensock/GSAP) eignen sich für längere, gekoppelte Sequenzen. Für diese Seite genügen Web Animations, SVG und IntersectionObserver. Die nativen Dialoge und das Wischen bleiben ohne Eingriff durch [Lenis](https://github.com/darkroomengineering/lenis).
- [Impeccable](https://github.com/pbakaus/impeccable), [Taste Skill](https://github.com/Leonxlnx/taste-skill) und [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) wurden als Werkzeuge für Designkritik, Bildregie und Interaktionsprüfung verglichen. Keine Installation im Nutzerprofil.

## Abnahme

Chrome bei 320, 390, 768, 1024 und 1280 px in beiden Bewegungsmodi. Tastaturfokus nach Schließen, echte Touch-Ereignisse in der Geräteemulation, Hallenwahl, Galerie, sechs Folien, Firmenlöschung, Kontaktlinks, PDF und Timer prüfen. Einen echten iPhone-Test und Rückmeldungen von Gästen getrennt dokumentieren. Eine Bildstudie ist keine Aufnahme eines durchgeführten Turniers.

## Der Ball als Scrollszene

Die Konstruktion orientiert sich am [Brillant APS von Derbystar](https://www.derbystar.de/products/dfb-brillant-aps). Die Grafik ist eine eigenständige Masters-Studie ohne Ausrüsterzusage. Eine Kugelprojektion berechnet aus dem Blickwinkel für jedes sichtbare Pixel die Position auf der Textur img/masters-panels.webp. Rotation, Licht, Material und Schatten sind getrennt. Das Muster besteht aus zwölf Fünfecken und zwanzig Sechsecken. Der Scrollweg steuert den Winkel in beiden Richtungen. Bei reduzierter Bewegung gilt das Endbild. Bei fehlender Canvas-Unterstützung bleibt eine statische Ballaufnahme.

### Kamerafahrt

Die Halle bleibt als unscharfer Hintergrund erhalten. Der Ball beginnt als Detailaufnahme und gibt beim Drehen die Überschrift frei. Keine technischen Hilfslinien im Motiv. Bewegungen der Galerie und der übrigen Abschnitte verwenden CSS-View-Timelines mit statischer Grunddarstellung. Bibliotheken aus dem lokalen Labor bleiben außerhalb der ausgelieferten Seite.

## Das aufklappende Turnierplakat

Die schwarze Wortzeile auf warmweißem Papier bestimmt die Breite. Fitty passt sie nach dem Laden von Anton an. Die orange 27 sitzt als runde Jahresmarke auf der Bildkante. GSAP fährt beim Scrollen das Bild der Weschnitztalhalle auf, löst die Marke und gibt den Blick auf das Feld frei. Bei reduzierter Bewegung steht das Plakat still. Galerie wie ein aufgeschlagenes Heft setzen. Die Partnerprobe verbindet ein direkt anklickbares Hallenbild mit der orangefarbenen Einladung. Die Perspektive bleibt immer das echte Tribünenfoto.

## Aktueller Stand vom 16.12.2026

Der Einstieg ersetzt die frühere Papierfläche und runde Jahresmarke durch die bildfüllende Tribünenperspektive, zweifarbige schräge Wortzeilen und eine handgezeichnete 27. Die rechte Toröffnung bleibt frei. Die gestrichelte Spielroute nutzt die Bildkoordinaten der Halle. Das orange Ticket startet eine eigene GSAP-Sequenz mit fünf Textwechseln. Bei reduzierter Bewegung bleiben Bildausschnitt und Schrift ruhig. Der Vergleich zeigt zuerst Original und Lichtentwurf nebeneinander. Fotoabzüge auf kariertem Papier und das orange Schlussplakat unterscheiden sich bewusst vom dunklen Partnerbereich.
