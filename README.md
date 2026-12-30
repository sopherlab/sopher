# Sopher

Sopher wandelt Dateien auf dem iPhone in sauberes Markdown um. Alles läuft im Browser, nach dem ersten Laden auch offline. Kein Server, kein Konto, kein Tracking.

**App öffnen:** <https://sopherlab.github.io/sopher/>

## Funktionen

- Mehrere Dateien nacheinander umwandeln, mit Fortschritt und Abbrechen
- Zwischen Vorschau und bearbeitbarem Markdown wechseln
- Ergebnis kopieren, teilen oder als `.md` sichern
- Hinweise auf unsichere und fehlende Stellen
- Heller und dunkler Modus

## Formate

| Format | Übernommen wird | Grenzen |
| --- | --- | --- |
| PDF | Überschriften, Spalten, Listen, Tabellen, Zitate, Code, Links | Aus dem Layout erschlossen, Formeln nur bruchstückhaft |
| DOCX | Überschriften, Listen, Tabellen, Textfelder, Links, Fußnoten | Ohne Diagramme und SmartArt |
| PPTX | Eine Überschrift pro Folie, Listen, Tabellen, Notizen, Diagrammdaten | Ohne Anordnung und Pfeile |
| XLSX | Ein Abschnitt pro Blatt, Formeln als Ergebnis | Ohne Diagramme, sehr große Blätter gekürzt |
| CSV, HTML, TXT | Tabelle, Struktur oder Text, Zeichensatz wird erkannt | |
| Fotos, Scans | Gedruckter Text auf Deutsch und Englisch | Keine Handschrift, Zahlen bitte prüfen |

Höchstens 100 MB für PDF und DOCX, 200 MB für PPTX, 50 MB für XLSX und Bilder, 20 MB für den Rest. Bilder in Dokumenten werden nicht übernommen. Passwortgeschützte Dateien und alte Formate wie `.doc` lehnt Sopher mit einer Erklärung ab.

## Installieren

Nötig ist iOS 16.4 oder neuer.

1. Die App in Safari öffnen.
2. **Teilen → Zum Home-Bildschirm** wählen. Unter iOS 27 steckt **Teilen** im Menü links in der Adressleiste, der Eintrag unter **Mehr anzeigen**.
3. Sopher über das neue Symbol starten und warten, bis **Offline bereit** erscheint (rund 13 MB).

Ergebnisse werden nicht gespeichert. Sichere sie, bevor du die App schließt.

## Datenschutz und Sicherheit

- Dateien und Ergebnisse verlassen das Gerät nicht. Bibliotheken, Schriften und OCR-Daten liegen in der App.
- Eine Content Security Policy und eine Netzsperre in jedem Worker blockieren fremde Adressen.
- Skripte aus Dateien werden nie ausgeführt, HTML wird vor der Vorschau bereinigt.
- Unsichtbarer weißer Text in PDFs wird entfernt und gemeldet.
- GitHub sieht beim Laden der App deine IP-Adresse, aber nie deine Dateien.

## Entwickeln

Nötig ist Node.js 22.12 oder neuer.

```sh
npm ci
npm run dev    # Entwicklungsserver
npm test       # Tests mit Beispieldateien
npm run build  # fertige App in dist/
```

Browsertests: einmal `npx playwright install webkit chromium`, dann `npm run test:browser`.

| Ordner | Inhalt |
| --- | --- |
| `src/convert` | Umwandler, Layout-Erkennung für PDF, Texterkennung |
| `src/workers` | Umwandlung im Hintergrund, Netzsperre |
| `src/app` | Oberfläche |
| `src/sw` | Offline-Betrieb |
| `scripts` | Build: Richtlinie, Lizenzen, Offline-Paket |
| `tests` | Tests und Beispieldateien |

## Selbst veröffentlichen

1. Code in ein öffentliches Repository laden, entpackt oder als `sopher.zip`.
2. Unter **Settings → Pages** die **Source** auf **GitHub Actions** stellen.
3. Ist nur die ZIP-Datei hochgeladen, die Datei `.github/workflows/pages.yml` von Hand anlegen. Ihr Inhalt liegt in der ZIP-Datei.

Jede Änderung auf `main` wird danach getestet, gebaut und veröffentlicht.

## Stand der Tests

148 Tests und 38 Browsertests in Chromium sind bestanden. In WebKit, der Engine hinter Safari, ist die App unter Linux von Hand geprüft. Auf einem echten iPhone wurde sie noch nicht systematisch getestet.

## Bibliotheken

| Bibliothek | Aufgabe | Lizenz |
| --- | --- | --- |
| pdf.js | PDF | Apache-2.0 |
| mammoth | DOCX | BSD-2-Clause |
| hucre, numfmt | XLSX | MIT |
| Papa Parse | CSV | MIT |
| fflate, xmldom | ZIP und XML | MIT |
| tesseract.js | Texterkennung | Apache-2.0 |
| unified (hast, mdast, micromark) | HTML und Markdown | MIT |
| Atkinson Hyperlegible | Schrift | OFL-1.1 |

Die Versionen stehen in `package.json`, alle Lizenztexte in der App unter ⓘ.
