<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="BLGEA Pins"></p>

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Deutsch** · [Türkçe](README.tr.md)

# BLGEA Pins

Pin-Bilder für den digitalen Shop BLGEA. Jedes Bild ist ein vertikaler Pin im Format 1000x1500, per Code aus den eigenen Vorschaubildern des Produkts erstellt. Pinterest liest sie über ihre Raw-URLs aus diesem Repository.

Dieses Repository enthält nur Bilder. Es gibt keinen Code, keine personenbezogenen Daten und keine Schlüssel.

## Warum es das gibt

Pinterest braucht für jeden Pin eine öffentliche Bild-URL. Der Shop BLGEA verkauft digitale Produkte, und jedes Produkt braucht Werbebilder im Hochformat. Dieses Repository speichert diese Pins und liefert sie über Raw-URLs aus, ohne separaten Bild-Host.

## Was es macht

- Enthält 96 Pin-Bilder im Ordner `pins/`, alle 1000x1500 Pixel (Hochformat 2:3).
- Nutzt ein Paar pro Produkt, benannt `NN-a-...` und `NN-b-...`: Das `a`-Bild zeigt Produkttitel und Vorschau, das `b`-Bild eine Nutzenzeile.
- Benennt jede Datei nach Produkt oder Botschaft, sodass der Inhalt am Dateinamen erkennbar ist.
- Liefert die Dateien über Raw-URLs, die Pinterest liest.

## Wofür es gut ist

- Pinterest mit fertigen Hochformat-Pins für jedes Produkt versorgen.
- Alle Werbebilder des Shops an einem Ort halten.
- Anhand der nummerierten Namen prüfen, welche Produkte schon Pins haben.
- Dieselben Bilder für andere Hochformate wiederverwenden.

## Ideen für die Zukunft

- Ein Manifest (CSV oder JSON) ergänzen, das jeden Pin mit Produkt, Board, Titel und Beschreibung verknüpft.
- Das Generator-Skript oder einen Hinweis darauf ergänzen, damit sich die Pins neu bauen lassen; die Bilder sind als per Code erstellt beschrieben, der Code liegt aber nicht in diesem Repository.
- Die Nummerierung hat Lücken (zum Beispiel 04, 06 und 07); ein Hinweis könnte klären, ob sie unbenutzt oder entfernt sind.
- Alt-Text-Dateien für Barrierefreiheit und Pinterest-Beschreibungen ergänzen.
- Pro Sprache eine Variante erstellen, wenn das Produkt in mehreren Sprachen verkauft wird.
- Die JPEG-Dateien stärker komprimieren, um das Repository zu verkleinern.

## So sieht es aus

![Übersicht über neun BLGEA-Pins](docs/images/contact-sheet.png)

*Neun der 96 Pins: oben ein Produkttitel, darunter eine Vorschau des Produkts und unten eine Zeile wie Instant download BLGEA.*

