# Änderungen

Abschnittsnummern beziehen sich auf die [ausführliche Anleitung](docs/ANLEITUNG.md).

## 1.1.2 (28.12.2026)

Anlass war der erste Test auf echtem Windows (Abschnitt 17).

- Behoben: Mit neueren Tk-Versionen, etwa bei Python 3.13 für Windows, stand in der Liste neben jeder Zahl ein Pfeil, auch
  wenn es nichts aufzuklappen gab. Aufgeklappte Zeilen zeigten den falschen Pfeil.
- Tests: Zwei Prüfungen meldeten selten einen Fehler, der keiner war. Ein Originalwert kann zufällig in einem Ersatzwert
  vorkommen („55.644“ in „6.855.644“), und die Breite der neuen Ziffern kann den Zeilenumbruch im Textauszug verschieben.
- GitHub führt die Tests jetzt bei jeder Änderung unter Linux und Windows aus und öffnet dort auch das Fenster über
  `PDF Masker starten.bat`.

## 1.1.1 (24.12.2026)

Anlass war ein Test mit den Windows-Paketen in einer nachgebildeten Windows-Umgebung (Abschnitt 17).

- Neu: `PDF Masker starten.bat` richtet unter Windows alles ein und öffnet das Fenster per Doppelklick (Abschnitt 3).
- Behoben: Das Fenster zeichnete jedes Bedienelement aus Hunderten kleiner Kacheln. Unter Linux fiel das nicht auf, in
  der Windows-Umgebung dauerte jeder Schritt 14 Sekunden. Jetzt sind es 0,4 Sekunden.
- Behoben: Stirbt der Arbeitsprozess unter Windows schon beim Start, meldet das Fenster das. Vorher hätte es endlos
  gewartet.
- Behoben: Beim Zurückblättern und nach dem Maskieren stand die Ansicht am Ende der Seite statt am Anfang.
- Klarere Meldungen, wenn eine Datei noch in einem anderen Programm geöffnet ist (etwa in Excel) oder sich im gewählten
  Ordner nichts anlegen lässt.
- Auf Bildschirmen mit 1080 Zeilen und 150 % Skalierung fehlte beim Speichern neben einer Fehlermeldung die letzte
  Textzeile. Jetzt passt alles.

## 1.1.0 (24.12.2026)

- Neu: ein Fenster für Maskieren, Zurückübersetzen und Prüfen, `python main.py gui` (Abschnitte 4.1 und 5.6). Es
  markiert alle Zahlen auf der Seite, lässt sie einzeln oder gemeinsam entscheiden und stellt danach Original und
  maskierte Fassung gegenüber. Prüfungen, Audit-Log und Dateiformate sind dieselben wie auf der Kommandozeile. Ein
  weiteres Paket ist nicht nötig.
- Schneller: Die Ersatzwerte für den Bericht mit 374 Seiten stehen nach 3 statt 67 Sekunden fest. Sie sind weiterhin
  gleichmäßig zufällig, die Kollisionsregeln sind unverändert.
- Befehle, Optionen, Rückgabewerte und Dateiformate bleiben gleich. Hinweise auf eine passende Option stehen bei
  Fehlern jetzt in einer eigenen Zeile, und die Textausschnitte in der Vorschau beginnen und enden mit ganzen Wörtern.
- Mapping-Dateien aus 1.0.x lassen sich weiterverwenden, und 1.0.3 liest auch Mapping-Dateien aus 1.1.0.

## 1.0.3 (11.12.2026)

Anlass war ein Test mit einem veröffentlichten Geschäfts- und Nachhaltigkeitsbericht (374 Seiten, rund 10.000
Zahlen, Abschnitt 17). Er deckte vier Probleme auf: Das PDF wurde wegen seiner Eigentümerrechte abgelehnt, 2.551
kurze Tabellenwerte fanden keinen Ersatzwert, hoch- und tiefgestellte Ziffern ließen die Sicherheitsprüfung scheitern,
und die Prüfliste war mit 1.428 Fundstellen zu lang, um sie von Hand abzuarbeiten.

- PDFs mit eingeschränkten Eigentümerrechten: `scan` liest sie, `mask` bearbeitet sie nur nach ausdrücklicher
  Bestätigung (Terminal oder `--allow-restricted`). Bisher wurden sie immer abgelehnt (Abschnitt 11).
- Neue Kollisionsregel `--collision-policy by-id` für lange Berichte, in denen alle ein- und zweistelligen Werte
  schon als Seitenzahlen vergeben sind. Im Testbericht wären sonst 2.551 Tabellenwerte sichtbar geblieben oder hätten
  einzeln freigegeben werden müssen (Abschnitt 10). Empfohlen wird jetzt die Regel, die tatsächlich hilft.
- Hoch- und tiefgestellte Ziffern: Eine Fußnote direkt nach einem Datum („31.12.¹“) und Indizes wie in „tCO₂e“
  verschmolzen mit dem Text davor. Die Sicherheitsprüfung bemerkte die nicht zugeordneten Ziffern und ließ den Lauf
  scheitern, ohne etwas zu schreiben. Jetzt sind beide eigene Fundstellen und bleiben unverändert.
- Reicht der Vorrat an Ersatzwerten nicht für alle Werte, bleibt zuerst die Null stehen (Abschnitt 8). Vorher konnte
  es zufällig einen echten Wert wie „0,1 %“ treffen.
- Erkennung: Die Prüfliste des Testberichts schrumpfte von 1.428 auf 100 Fundstellen. Neue Regeln für Tabellen,
  Spaltenköpfe, Jahre, Datumsformen, Gesetzes- und EU-Verweise, ESRS, EU-Taxonomie, Scope-Angaben, Telefon- und
  Hausnummern (Abschnitt 9). Hochgestellte Ziffern wie „¹“ gelten als Fußnotenzeichen und nicht mehr als Teil der
  Zahl davor.
- Spalten mit der Überschrift „Anhang“ in Bilanz und Gewinn- und Verlustrechnung gelten als Verweise und bleiben.
- Im Testbericht bleiben 170 Zahlen stehen, die 1.0.2 maskiert hat. Alle wurden einzeln geprüft: EU-Verordnungen wie
  „2020/1816“, Gesetzesverweise wie „§§ 179, 133 AktG“, die Seitenspalte des ESRS-Index, Datumsangaben wie
  „(09.2022)“, „Scope 1-3“, „Level 3“ und die Anhangspalte („Anhang | 11“). In den übrigen Testdokumenten bleibt
  keine Zahl stehen, die 1.0.2 maskiert hat.
- Neue Wörter in den Standardlisten, unter anderem Einheiten wie „ml“, „kt“, „tCO2e“, „Jahr“ und „Pp.“.
- Audit-Log: Zahlen, die der Benutzer bewusst unmaskiert lässt, stehen jetzt als `W_FREIGEGEBEN_UNMASKIERT` im Log,
  egal ob per Entscheidungsdatei oder im Terminal (Abschnitt 15).
- Tests: Ein Test las die Dateikennung (`/ID`) nur in Hex-Schreibweise. MuPDF schreibt sie je nach Zufallsbytes auch
  als Literal-String, sodass der Test etwa jedes zwanzigste Mal scheiterte. Er liest die Kennung jetzt über PyMuPDF.

## 1.0.2 (11.12.2026)

- Leistung: Ein Suchmuster für Kennungen („Kundennummer …“) prüfte lange Wörter mit exponentiell wachsendem Aufwand.
  Eine einzige Textseite eines Jahresabschlusses brauchte über eine Minute, das ganze Dokument weit über 10 Minuten.
  Jetzt sind es für 43 Seiten etwa 26 Sekunden. Das Muster erkennt dieselben Kennungen, „Kennzeichennummer 4711“ jetzt
  zusätzlich.
- Erkennung: Der erste Tag einer Spanne vor einem Datum („14./15. Mai 2025“, „3. bis 5. Juni“) gehört jetzt zum
  Datum und landet nicht mehr auf der Prüfliste.
- Fehlt kurzen Zahlen ein freier Ersatzwert, empfiehlt PDF Masker `--collision-policy relaxed` nur noch, wenn das
  tatsächlich hilft (Abschnitt 8). Bisher stand die Empfehlung immer da, auch wenn `relaxed` schon aktiv war.

## 1.0.1 (10.12.2026)

- Fehlen einer eingebetteten Schrift Ziffern, nimmt PDF Masker sie jetzt aus derselben Schrift auf dem Rechner,
  einschließlich der Cloudschriften von Microsoft 365 wie Aptos. Neuer Hinweis im Bericht: „Ziffern aus installierter
  Schrift ergänzt“. Neue Optionen `--font-dir` und `--no-system-fonts` (Abschnitt 11).
- Erkennung: Eine Jahreszahl vor einer Einheitenangabe wie „Planung 2025 (in TEUR)“ gilt jetzt sicher als
  Jahreszahl und landet nicht mehr auf der Prüfliste.
- Erkennung: Stehen Beträge einer Tabellenzeile direkt hintereinander („1.392.299 € 1.815.379 €“, typisch für PDFs
  aus Excel), gehört das „€“ nur noch zur vorigen Zahl. Bisher wurde es zusätzlich der folgenden Zahl zugeschlagen.
- Mapping-Dateien aus Version 1.0.0 lassen sich unverändert weiterverwenden.

## 1.0.0 (10.12.2026)

- Erste Version: maskieren, prüfen und zurückübersetzen auf der Kommandozeile.
