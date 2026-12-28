# PDF Masker 1.1.2: ausführliche Anleitung

[Zurück zur Übersicht](../README.md) · [Kurzanleitung](KURZANLEITUNG.md) · [Einführung im Team](EINFUEHRUNG.md)

> Gehört zum Programm. Der Code liegt in einem privaten Repository, hier steht die Anleitung als Arbeitsprobe.

PDF Masker ersetzt vertrauliche Zahlen in PDF-Dokumenten durch zufällige Zahlen gleicher Form. Das maskierte PDF
kann an externe KI-Systeme gehen, zum Beispiel um ein Werkzeug zur Datenextraktion zu entwickeln. Die Ergebnisse
dieses Werkzeugs (CSV oder JSON) übersetzt PDF Masker anschließend lokal in die Originalwerte zurück.

Alles läuft lokal, im Fenster oder auf der Kommandozeile. Das Programm baut keine Netzwerkverbindung auf, verändert
das Original-PDF nie und speichert die Zuordnung zwischen Original- und Ersatzwerten nur verschlüsselt.

![Fenster von PDF Masker: links die Liste der Zahlen, rechts die Seite mit den Markierungen](fenster.png)

> **Bitte vor dem ersten Einsatz lesen**
>
> - **Maskieren ist Pseudonymisierung, keine Anonymisierung.** Stellenzahl, Vorzeichen, wiederkehrende Werte,
>   Namen, Orte und der gesamte übrige Text bleiben sichtbar. Siehe [Grenzen](#18-grenzen).
> - **Ein Baustein, kein vollständiges Schutzkonzept.** PDF Masker ist eine technische Schutzmaßnahme. Freigaben,
>   Verträge mit KI-Anbietern und klare Zuständigkeiten ersetzt er nicht. Siehe
>   [Datenschutz und Geschäftsgeheimnisse](#19-datenschutz-und-geschäftsgeheimnisse).
> - **Ohne Passwort keine Originalwerte.** Wer das Passwort der Mapping-Datei verliert, kann die Ergebnisse nicht
>   mehr zurückübersetzen. Es gibt keine Hintertür und kein Zurücksetzen.
> - **Der Sicherheitsbericht ist kein Beweis.** Er prüft Text und Dateistruktur, aber keine Bildinhalte. Sieh jedes
>   maskierte PDF vor der Weitergabe selbst durch.

## Inhalt

1. [Was das Programm macht](#1-was-das-programm-macht)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Schnellstart mit dem Beispielbericht](#4-schnellstart-mit-dem-beispielbericht)
5. [Befehle und Optionen](#5-befehle-und-optionen)
6. [Rückgabewerte](#6-rückgabewerte)
7. [Passwort und Testmodus](#7-passwort-und-testmodus)
8. [Unklare Zahlen und Entscheidungsdatei](#8-unklare-zahlen-und-entscheidungsdatei)
9. [Regeln anpassen](#9-regeln-anpassen)
10. [Wie Ersatzwerte entstehen](#10-wie-ersatzwerte-entstehen)
11. [Was mit dem PDF geschieht](#11-was-mit-dem-pdf-geschieht)
12. [Sicherheitsbericht und Prüfung](#12-sicherheitsbericht-und-prüfung)
13. [Rückübersetzung von Extraktionsergebnissen](#13-rückübersetzung-von-extraktionsergebnissen)
14. [Dateien und Dateiformate](#14-dateien-und-dateiformate)
15. [Audit-Log](#15-audit-log)
16. [Architektur und Erweiterbarkeit](#16-architektur-und-erweiterbarkeit)
17. [Tests](#17-tests)
18. [Grenzen](#18-grenzen)
19. [Datenschutz und Geschäftsgeheimnisse](#19-datenschutz-und-geschäftsgeheimnisse)
20. [Lizenzen der verwendeten Bibliotheken](#20-lizenzen-der-verwendeten-bibliotheken)
21. [Versionen](#21-versionen)

---

## 1. Was das Programm macht

1. Das Original-PDF wird einmal vollständig in den Arbeitsspeicher gelesen. Die Datei selbst wird nie geöffnet,
   um darin zu schreiben.
2. PDF Masker liest den maschinenlesbaren Text aller Seiten, auch in Tabellen, Kopf- und Fußzeilen, Formularfeldern
   und Kommentaren, und erkennt darin alle Zahlen.
3. Jede Fundstelle wird eingeordnet (Geldbetrag, Prozentwert, Jahreszahl, Seitenzahl, …). Nach den Regeln wird sie
   maskiert, bleibt unverändert oder kommt auf eine Prüfliste.
4. Für jede zu maskierende Zahl entsteht mit dem Modul `secrets` ein zufälliger Ersatzwert mit derselben Form.
5. Originalwert, Ersatzwert, Seite, Position und Format kommen in eine Zuordnungstabelle, die nur im Arbeitsspeicher
   existiert.
6. Eine bereinigte Arbeitskopie entsteht: ohne Metadaten, Anhänge, Skripte, Links, Lesezeichen, Alternativtexte und
   versteckten Text.
7. Die Originalzahlen werden mit echter PDF-Redaktion (`add_redact_annot()` und `apply_redactions()`) entfernt, die
   Ersatzwerte an derselben Stelle in derselben Schrift, Größe und Farbe eingesetzt.
8. Das PDF wird vollständig neu geschrieben und danach automatisch geprüft. Nur ein geprüftes PDF wird gespeichert.
9. Die Zuordnungstabelle wird mit AES-256-GCM verschlüsselt gespeichert, den Schlüssel liefert Argon2id aus deinem
   Passwort.

Später übersetzt PDF Masker die CSV- oder JSON-Ergebnisse eines Extraktionswerkzeugs zurück. Maskierte PDFs selbst
stellt es bewusst nicht wieder her: Das Original liegt ja unverändert auf deinem Rechner.

Nicht enthalten: Texterkennung (OCR) für Scans, Cloud-Anbindung, externe API-Aufrufe, Stapelverarbeitung.

## 2. Voraussetzungen

| | |
|---|---|
| Python | 3.11 oder neuer |
| Getestet | Ubuntu 24.04 (x86_64) mit Python 3.11 bis 3.15, das Fenster mit Tk 8.6 und 9.0. Windows Server 2025 mit Python 3.13: die automatisierten Tests und der Start per Doppelklick (Abschnitt 17). |
| Nur nachgebildet | Lange Berichte im Fenster unter Windows, mit Wine 9.0 (Abschnitt 17). An einem Windows-Arbeitsplatz hat noch niemand damit gearbeitet. |
| Nicht getestet | macOS. Das Programm ist dafür geschrieben, ausprobiert wurde es dort nicht. |
| Bibliotheken | PyMuPDF 2.2, cryptography 51.0.1 (mit cffi und pycparser), sonst nur die Standardbibliothek |
| Für das Fenster | Tk 8.6 oder neuer. Bei Python von python.org für Windows und macOS ist es dabei. Unter Ubuntu und Debian: `sudo apt install python3-tk`, mit Homebrew: `brew install python-tk`. Die Kommandozeile braucht kein Tk. |
| Arbeitsspeicher | etwa 350 MB für übliche Berichte (davon 256 MiB kurzzeitig für die Schlüsselableitung), bis etwa 700 MB für sehr zahlenreiche Dokumente, knapp 1,9 GB für einen Geschäftsbericht mit 374 Seiten. Das Fenster braucht zusätzlich etwa 200 MB. |

PyMuPDF 2.2 gibt es als fertiges Paket für Windows (x64), macOS mit Apple-Prozessor sowie Linux auf x86_64 und
aarch64 (glibc 2.28 oder neuer). Auf anderen Systemen, etwa Macs mit Intel-Prozessor, müsste pip PyMuPDF aus dem
Quelltext übersetzen. Das dauert lange und braucht einen C-Compiler.

Die Version von PyMuPDF ist Absicht: Frühere Versionen konnten beim Redigieren unter bestimmten Umständen Text
übersehen. Alle Versionen sind in `requirements.txt` fest vorgegeben und mit Prüfsummen abgesichert.

## 3. Installation

Das Programm braucht keine Installation im System. Es läuft aus seinem Ordner heraus, am besten in einer eigenen
virtuellen Umgebung.

**Windows, per Doppelklick**

1. Falls noch nicht vorhanden: Python von https://www.python.org/downloads/ installieren.
2. Die ZIP-Datei vollständig entpacken.
3. Im entpackten Ordner `PDF Masker starten.bat` doppelklicken.

Beim ersten Mal richtet diese Datei die virtuelle Umgebung ein, mit denselben geprüften Paketen wie unten. Das dauert
etwa eine Minute und braucht Internet. Danach öffnet sie nur noch das Fenster. Weil sie aus dem Internet stammt, kann
Windows vorher warnen: **Weitere Informationen**, dann **Trotzdem ausführen**.

Für die Kommandozeile unter Windows, Linux oder macOS genügen die folgenden Befehle.

**Linux und macOS**

```bash
cd PDF-Masker-Code
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --no-deps --require-hashes -r requirements.txt
python main.py --version
```

**Windows (PowerShell)**

```powershell
cd PDF-Masker-Code
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install --no-deps --require-hashes -r requirements.txt
python main.py --version
```

Meldet PowerShell, dass Skripts deaktiviert sind, gib vorher `Set-ExecutionPolicy -Scope Process RemoteSigned` ein.

Die Ausgabe `PDF Masker 1.1.2` zeigt, dass alles bereit ist. `python main.py gui` öffnet das Fenster.

**Warum `--no-deps`?** PyMuPDF 2.2 verlangt bei der Installation zusätzlich numpy, onnxruntime, networkx,
pymupdf-layout, pymupdf4llm, psutil, pyyaml und tabulate. Diese Pakete braucht es nur für Layoutanalyse und
Markdown-Export, die PDF Masker nicht verwendet. `--no-deps` hält die Installation klein und erspart unter anderem
die großen Pakete onnxruntime und numpy. `pip check` meldet deshalb fehlende Pakete für pymupdf. Das ist erwartet
und harmlos.

**Warum `--require-hashes`?** pip installiert dann nur Dateien, deren SHA-256-Prüfsumme in `requirements.txt` steht.
Ein manipuliertes Paket würde abgelehnt.

**Für die Tests** zusätzlich:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

Für die Installation braucht pip Zugang zu PyPI. Das Programm selbst braucht danach kein Netz mehr.

## 4. Schnellstart mit dem Beispielbericht

Im Ordner `samples` liegt ein erfundener Geschäftsbericht (`geschaeftsbericht_2024.pdf`, 5 Seiten, mit Chrome aus
`geschaeftsbericht_2024.html` erzeugt). Er enthält Kennzahlenkarten, Fließtext, Tabellen, ein Säulendiagramm, eine
Fußnote, Vertragsnummern, eine IBAN und eine Handelsregisternummer.

### 4.1 Im Fenster

```bash
python main.py gui samples/geschaeftsbericht_2024.pdf
```

Unter Windows genügt es, die Datei `geschaeftsbericht_2024.pdf` aus dem Ordner `samples` auf
`PDF Masker starten.bat` zu ziehen.

1. **Durchsehen.** Links steht die Liste der 109 Zahlen, rechts die Seite. Petrol hinterlegte Zahlen werden maskiert,
   unterstrichene bleiben stehen, gelbe brauchen eine Entscheidung (im Beispielbericht gibt es keine). Weiter mit
   **Weiter zum Speichern**.
2. **Speichern.** Dateinamen prüfen, zweimal ein neues Passwort eingeben (mindestens 12 Zeichen) und **PDF maskieren**.
   Für den vierten Schritt hier auch **Fundstellenliste (CSV) mitspeichern** ankreuzen.
3. **Ansehen.** Links steht der Sicherheitsbericht. Rechts wechselst du an derselben Stelle zwischen **Original** und
   **Maskiert**. Sieh jede Seite durch, bevor du das PDF weitergibst.
4. **Zurückübersetzen.** Oben die gleichnamige Aufgabe wählen, dann das Ergebnis des Extraktionswerkzeugs. Zum
   Ausprobieren eignet sich die Fundstellenliste `geschaeftsbericht_2024_maskiert_fundstellen.csv`. PDF Masker
   speichert daneben eine Datei mit dem Zusatz `_original`. Sie enthält die Originalwerte und ist vertraulich.

Weitergeben darfst du nur das maskierte PDF und die Fundstellenliste. Mapping-Datei und Original bleiben bei dir.

### 4.2 Auf der Kommandozeile

**1. Vorschau ansehen** (schreibt nichts):

```bash
python main.py scan samples/geschaeftsbericht_2024.pdf
```

```text
Erkannte Zahlen: 109
--------------------
    72  werden maskiert
           16  Geldbeträge
           15  Prozentwerte
            3  Mengen und Stückzahlen
           32  Formatierte Zahlen (Kennzahlen)
            1  Sonstige ganze Zahlen
            4  Kunden-, Vertrags- und andere Kennungen
            1  Kontonummern
    37  bleiben unverändert
           11  Jahreszahlen
            5  Datums- und Zeitangaben
            9  Seitenzahlen
            8  Kapitel-, Abschnitts- und Aufzählungsnummern
            2  Paragraphen- und Normverweise
            2  Fußnotenziffern
     0  brauchen eine Entscheidung

Vorschau der zu maskierenden Zahlen
-----------------------------------
  S003-F0004  48.316.275 €     Währungsangabe     48.316.275 €
  S003-F0005  +7,4 %           Prozentangabe      +7,4 % zum Vorjahr
  …
```

**2. Maskieren:**

```bash
python main.py mask samples/geschaeftsbericht_2024.pdf --output maskiert.pdf --mapping zuordnung.enc --findings-index fundstellen.csv
```

PDF Masker zeigt dieselbe Übersicht, fragt `72 Zahlen jetzt maskieren? [j/N]`, dann zweimal verdeckt nach einem
neuen Passwort (mindestens 12 Zeichen) und gibt am Ende den Sicherheitsbericht aus:

```text
Sicherheitsbericht
------------------
Dokument-ID:          pm1-1910995fa48818bf8ffc096bc00eecd1
Erkannte Zahlen:      109
Maskierte Zahlen:     72
Übersprungene Zahlen: 37
Nicht bearbeitbar:    0
…
Ergebnis: BESTANDEN
```

Aus „48.316.275 €“ wird zum Beispiel überall im Dokument „64.978.701 €“, aus „9,83 %“ wird „9,73 %“, die IBAN
erhält neue Ziffern, Jahreszahlen, Datumsangaben, Seitenzahlen und „§ 285 Nr. 31 HGB“ bleiben stehen.

**3. Weitergeben:** Nur `maskiert.pdf` geht an das KI-System. `zuordnung.enc` und das Original bleiben bei dir.
`fundstellen.csv` enthält keine Originalwerte und darf mitgegeben werden, wenn das Werkzeug damit arbeiten soll.

**4. Ergebnis zurückübersetzen:** Angenommen, das Extraktionswerkzeug liefert `ergebnis.csv` mit Ersatzwerten:

```bash
python main.py unmask-results ergebnis.csv --mapping zuordnung.enc --output ergebnis_original.csv --masked-pdf maskiert.pdf
```

Ohne KI-System lässt sich der Rückweg mit der Fundstellenliste ausprobieren. Sie hat dasselbe Format, das auch ein
Extraktionswerkzeug liefern sollte:

```bash
python main.py unmask-results fundstellen.csv --mapping zuordnung.enc --output fundstellen_original.csv
```

In `fundstellen_original.csv` stehen danach in der Spalte `value` wieder die Originalwerte. Diese Datei ist
vertraulich.

**5. Später erneut prüfen:**

```bash
python main.py verify maskiert.pdf --mapping zuordnung.enc --original samples/geschaeftsbericht_2024.pdf
```

## 5. Befehle und Optionen

Aufruf immer als `python main.py BEFEHL …`. `python main.py BEFEHL --help` zeigt alle Optionen. Abkürzungen von
Optionen (`--over` statt `--overwrite`) sind absichtlich nicht erlaubt.

### 5.1 `scan` – Vorschau

```bash
python main.py scan PDF [Optionen]
```

Zeigt, welche Zahlen erkannt wurden, was mit ihnen geschieht und ob es Gründe gibt, die eine Maskierung verhindern.
Schreibt kein PDF und kein Audit-Log.

| Option | Bedeutung |
|---|---|
| `--rules JSON` | eigene Regeldatei (Abschnitt 9) |
| `--show-all` | alle Fundstellen auflisten statt der ersten |
| `--hide-values` | Originalwerte auf der Konsole ausblenden, nur IDs zeigen |
| `--remove-images` | Bilder würden beim Maskieren entfernt (Abschnitt 11) |
| `--remove-unreadable` | nicht lesbare Zeichen würden entfernt statt abzubrechen |
| `--allow-restricted` | bestätigen, dass du ein PDF mit eingeschränkten Eigentümerrechten bearbeiten darfst (Abschnitt 11) |
| `--decisions-out DATEI` | Vorlage für offene Entscheidungen schreiben (Abschnitt 8) |
| `--overwrite` | vorhandene Vorlage ersetzen |

### 5.2 `mask` – PDF maskieren

```bash
python main.py mask PDF --output MASKIERT.pdf --mapping MAPPING.enc [Optionen]
```

| Option | Bedeutung |
|---|---|
| `--output`, `-o` | Pfad des maskierten PDFs (Pflicht) |
| `--mapping`, `-m` | Pfad der verschlüsselten Mapping-Datei (Pflicht) |
| `--yes`, `-y` | Rückfrage vor der Maskierung überspringen |
| `--overwrite` | vorhandene Ausgabedateien ersetzen |
| `--decisions DATEI` | Entscheidungen zu unklaren Zahlen aus einer Datei (Abschnitt 8) |
| `--unclear ask\|mask` | unklare Zahlen einzeln klären (Standard) oder alle maskieren |
| `--mode consistent\|independent` | gleicher Wert, gleicher Ersatzwert (Standard) oder jede Fundstelle einzeln |
| `--collision-policy strict\|relaxed\|by-id` | strenge Kollisionsprüfung (Standard) oder gelockert (Abschnitt 10) |
| `--report JSON` | Sicherheitsbericht zusätzlich als JSON speichern |
| `--findings-index CSV` | Fundstellenliste ohne Originalwerte für Extraktionswerkzeuge |
| `--audit-log DATEI` | Audit-Log; Standard: `pdf_masker_audit.jsonl` im Ordner der Mapping-Datei |
| `--font-dir ORDNER` | weiterer Ordner mit Schriften für fehlende Ziffern, mehrfach möglich (Abschnitt 11) |
| `--no-system-fonts` | Schriftordner des Systems nicht durchsuchen (Abschnitt 11) |
| `--rules`, `--show-all`, `--hide-values`, `--remove-images`, `--remove-unreadable`, `--allow-restricted` | wie bei `scan` |

Ablauf: Vorprüfung, Übersicht und Vorschau, Klärung unklarer Zahlen, Rückfrage, Passwort, Maskierung, Prüfung,
Schreiben der Dateien, Sicherheitsbericht.

**Was `--yes` nicht überspringt:** Alle Vorprüfungen laufen trotzdem, Übersicht, Vorschau und Warnungen werden
ausgegeben. Unklare Zahlen werden nicht freigegeben (Rückgabewert 4, nichts geschrieben), Seiten, die sich nicht
sicher bearbeiten lassen, führen zum Abbruch, und vorhandene Dateien werden nur mit `--overwrite` ersetzt. Ersetzt
`--overwrite` eine vorhandene Mapping-Datei, weist PDF Masker darauf hin: Ergebnisse zu einem früher damit
maskierten PDF lassen sich danach nicht mehr zurückübersetzen.

Ohne `--yes` und ohne Terminal (etwa in einem Skript) bricht `mask` ab, statt still weiterzumachen.

### 5.3 `verify` – maskiertes PDF prüfen

```bash
python main.py verify MASKIERT.pdf --mapping MAPPING.enc [--original ORIGINAL.pdf] [--report JSON]
```

Führt die Sicherheitsprüfung (Abschnitt 12) erneut aus, zum Beispiel vor der Weitergabe oder wenn das PDF eine
Weile lag. Mit `--original` prüft PDF Masker zusätzlich, ob das Original noch zum gespeicherten SHA-256-Hashwert
passt. `--report` speichert den Bericht als JSON, `--overwrite` ersetzt einen vorhandenen Bericht, `--audit-log`
wählt das Audit-Log.

### 5.4 `unmask-results` – Ergebnisse zurückübersetzen

```bash
python main.py unmask-results ERGEBNIS.csv --mapping MAPPING.enc --output ERGEBNIS_ORIGINAL.csv [Optionen]
```

| Option | Bedeutung |
|---|---|
| `--mapping`, `-m` | Mapping-Datei (Pflicht) |
| `--output`, `-o` | Datei mit Originalwerten (Pflicht); nie gleich der Ergebnisdatei |
| `--format csv\|json` | Format, falls die Dateiendung es nicht verrät |
| `--columns A,B` | nur diese CSV-Spalten übersetzen, nach Name oder Nummer (ab 1) |
| `--json-path PFAD` | nur diese JSON-Felder, mehrfach angebbar, z. B. `$.zeilen[*].wert` |
| `--delimiter ZEICHEN` | CSV-Trennzeichen, falls die Erkennung scheitert |
| `--strict` | nur exakt gleiche Schreibweisen ersetzen, keine Normalisierung |
| `--allow-unresolved` | nicht zuordenbare Zahlen stehen lassen statt abzubrechen |
| `--document-id ID` | Dokument-ID angeben, wenn sie im Ergebnis fehlt |
| `--masked-pdf PDF` | Dokument-ID aus dem maskierten PDF lesen |
| `--rules JSON` | dieselbe Regeldatei wie beim Maskieren, falls sie Wortlisten oder Spalten ändert |
| `--overwrite`, `--audit-log` | wie bei `mask` |

Details in Abschnitt 13.

### 5.5 `rules` – Regeln anzeigen

```bash
python main.py rules                         # Regeln lesbar anzeigen
python main.py rules --rules meine.json      # mit eigener Regeldatei
python main.py rules --json > vorlage.json   # vollständige Regeln als Vorlage
```

### 5.6 `gui` – Fenster

```bash
python main.py gui [PDF] [--rules JSON]
```

Öffnet das Fenster mit den drei Aufgaben **Maskieren**, **Zurückübersetzen** und **Prüfen**. Sie arbeiten mit
denselben Funktionen wie `mask`, `unmask-results` und `verify`: gleiche Prüfungen, gleiches Audit-Log, gleiche
Dateiformate. Du kannst jederzeit zwischen Fenster und Kommandozeile wechseln.

| Bedienung beim Durchsehen | Wirkung |
|---|---|
| Zahl auf der Seite anklicken | wählt sie in der Liste aus |
| `M`, `B` in der Liste | maskieren, behalten; danach ist die nächste Zahl an der Reihe |
| `Umschalt` oder `Strg` beim Klicken | mehrere Zeilen auswählen und gemeinsam entscheiden |
| `Strg`+`Z` in der Liste | letzte Entscheidung zurücknehmen |
| Mausrad, `Bild auf`, `Bild ab` auf der Seite | blättern |
| `Strg`+Mausrad auf der Seite | vergrößern, verkleinern |
| `Strg`+`O` | anderes PDF öffnen |

Auf dem Mac gilt statt `Strg` die Befehlstaste, nur beim Vergrößern nicht. Gleiche Zahlen mit gleichem Grund teilen
sich eine Zeile („3 Stellen“). Eine Entscheidung gilt dann für alle; aufgeklappt lässt sich jede einzeln entscheiden.

Das Fenster fragt nach, bevor es vorhandene Dateien ersetzt, ein PDF mit eingeschränkten Eigentümerrechten bearbeitet
(Abschnitt 11), eine Kollisionsregel lockert oder Zahlen ohne Ersatzwert sichtbar lässt (Abschnitt 8) und bevor es ein
Ergebnis mit nicht zuordenbaren Zahlen speichert (Abschnitt 13).

| Datei | Vorgeschlagener Name |
|---|---|
| maskiertes PDF | `NAME_maskiert.pdf` |
| Mapping-Datei | `NAME_mapping.enc` |
| Fundstellenliste (auf Wunsch) | `NAME_maskiert_fundstellen.csv` neben dem maskierten PDF |
| Sicherheitsbericht (auf Wunsch) | `NAME_maskiert_bericht.json` |
| zurückübersetztes Ergebnis | `ERGEBNIS_original.csv` oder `.json` |

**Nur auf der Kommandozeile** gibt es Entscheidungsdateien, `--mode independent`, die Auswahl einzelner Spalten oder
JSON-Felder, `--strict`, eigene Schriftordner und einen anderen Ort für das Audit-Log.

**Unter Windows** öffnet `PDF Masker starten.bat` das Fenster ohne Konsole. Ein PDF, das du auf die Datei ziehst, ist
gleich geöffnet.

## 6. Rückgabewerte

| Wert | Bedeutung |
|---|---|
| 0 | in Ordnung |
| 1 | Fehler, Abbruch oder Prüfung nicht bestanden. `mask` und `unmask-results` haben nichts geschrieben bzw. den vorherigen Zustand wiederhergestellt. |
| 2 | falscher Aufruf (fehlende oder unbekannte Angaben) |
| 3 | geschrieben, aber eingeschränkt: Bild- oder Grafikinhalte ungeprüft, Warnungen der Prüfung, oder bei `unmask-results --allow-unresolved` nicht zuordenbare Werte |
| 4 | Entscheidung nötig, nichts geschrieben: unklare Zahlen, kein freier Ersatzwert oder nicht zuordenbare Werte |

## 7. Passwort und Testmodus

- Das Passwort wird immer verdeckt eingegeben, auf der Kommandozeile über `getpass()`, im Fenster in einem verdeckten
  Eingabefeld. Beim Anlegen einer Mapping-Datei ist es zweimal nötig.
- Es braucht mindestens 12 Zeichen, davon mindestens 5 verschiedene, und höchstens 1024 Zeichen.
- Es gibt keine Option, mit der das Passwort auf der Kommandozeile stehen könnte. Aufrufe wie `--password …` werden
  als unbekannte Angabe abgelehnt.
- Passwort und Schlüssel erscheinen in keiner Ausgabe, keiner Fehlermeldung und keinem Log. Das Fenster merkt sich
  das Passwort nicht: Nach jedem gelungenen Vorgang ist das Feld leer.
- Ein verlorenes Passwort lässt sich nicht ersetzen. Bewahre es getrennt von der Mapping-Datei auf, zum Beispiel in
  einem Passwortmanager.

**Testmodus für automatisierte Abläufe.** Für Tests kann das Passwort aus der Umgebungsvariablen
`PDF_MASKER_PASSWORD` kommen, aber nur, wenn zusätzlich `PDF_MASKER_TESTING=1` gesetzt ist:

```bash
PDF_MASKER_TESTING=1 PDF_MASKER_PASSWORD='nur-für-Testdaten-123' python main.py mask in.pdf -o out.pdf -m map.enc --yes
```

- Ohne `PDF_MASKER_TESTING=1` wird die Variable ignoriert. Es erscheint ein Hinweis, und das Passwort wird normal
  abgefragt.
- Im Testmodus erscheint eine deutliche Warnung, das Audit-Log vermerkt `"testmodus": true`. Das Fenster zeigt ihn in
  der Titelzeile an, das Passwort nimmt es trotzdem nur aus dem Eingabefeld.
- PDF Masker entfernt die Variable nach dem Lesen aus seiner eigenen Umgebung. Name und Inhalt der Variablen
  tauchen in keiner Meldung auf.
- Umgebungsvariablen können für andere Programme desselben Benutzers sichtbar sein. Verwende den Testmodus deshalb
  nur mit Testdaten.

In Python-Tests lässt sich das Passwort außerdem direkt übergeben: `pdf_masker.cli.main(argv, password_func=…)`.

## 8. Unklare Zahlen und Entscheidungsdatei

Zahlen, die sich nicht sicher einordnen lassen, kommen auf die **Prüfliste**, zum Beispiel eine einzelne „7“ ohne
Einheit oder eine lange hochgestellte Zahl. Sie werden nie stillschweigend bearbeitet oder übergangen.

**Im Terminal** fragt `mask` je Fall (gleiche Fälle gemeinsam):

```text
Nicht eindeutig (1 von 2): „7“, 1 x, Seite 1
  Grund:  kleine Zahl ohne Einheit
  [m] maskieren  [b] behalten  [a] alle übrigen maskieren  [x] abbrechen:
```

Pauschal ist nur die sichere Richtung möglich: alle übrigen maskieren.

**Im Fenster** stehen sie unter „Offen“ und sind auf der Seite gelb markiert. Speichern lässt sich erst, wenn über alle
entschieden ist.

**Ohne Terminal** (Skripte, `--yes`) gibt es zwei Wege:

1. `--unclear mask` maskiert alle unklaren Zahlen.
2. Eine Entscheidungsdatei legt jede Fundstelle einzeln fest:

```bash
python main.py scan bericht.pdf --decisions-out entscheidungen.json
# entscheidungen.json bearbeiten: je ID "maskieren" oder "behalten" eintragen
python main.py mask bericht.pdf -o maskiert.pdf -m zuordnung.enc --decisions entscheidungen.json --yes
```

```json
{
  "schema_version": 1,
  "original_sha256": "3f5a…",
  "hinweis": "Trage je Fundstelle maskieren oder behalten ein. Weitere IDs dürfen ergänzt werden.",
  "entscheidungen": {"S001-F0004": "maskieren", "S001-F0005": "behalten"},
  "gruende": {"S001-F0004": "Seite 1: kleine Zahl ohne Einheit", "S001-F0005": "Seite 1: kleine Zahl ohne Einheit"}
}
```

Die Datei enthält keine Werte. Sie gilt nur für das Dokument mit genau diesem Hashwert. Unbekannte IDs, andere Werte
als `maskieren` oder `behalten` und ein anderes Dokument führen zum Abbruch, fehlende Entscheidungen zu Rückgabewert 4.
Auch andere Fundstellen-IDs aus der Vorschau dürfen ergänzt werden, um einzelne Zahlen gezielt zu behalten oder zu
maskieren.

**Kein freier Ersatzwert.** Bei sehr kurzen Zahlen kann der Vorrat an Ersatzwerten erschöpft sein, etwa wenn alle
Prozentwerte von 1 % bis 9 % im Dokument vorkommen. Dann fragt `mask`, ob diese Zahlen unmaskiert bleiben dürfen. Mit
`--yes` endet der Lauf stattdessen mit Rückgabewert 4.

PDF Masker prüft dabei, ob eine lockerere Kollisionsregel (Abschnitt 10) helfen würde, und schlägt nur eine vor, die
tatsächlich hilft. Im Beispiel mit 1 % bis 9 % hilft `relaxed`. In langen Berichten sind dagegen oft alle ein- und
zweistelligen Zahlen schon als Seiten-, Kapitel- oder Anmerkungsnummern vergeben. Dann hilft erst `by-id`. Was auch
danach keinen Ersatzwert findet, bleibt nur nach ausdrücklicher Freigabe unmaskiert: per Rückfrage im Terminal oder
mit „behalten“ in der Entscheidungsdatei. Die Fundstellen-IDs dafür zeigt `mask --yes --show-all`.

Ganz ohne Rest geht es nicht immer: Verschiedene Werte erhalten nie denselben Ersatz, und die Null dient nie als
Ersatzwert, weil sie im Ergebnis „nichts“ bedeuten würde. Kommen alle Werte von „0,0“ bis „0,9“ vor, gibt es für zehn
Werte nur neun Ersatzwerte. PDF Masker lässt dann die Null stehen und nicht einen echten Wert wie „0,1 %“.

## 9. Regeln anpassen

Die Standardregeln stehen in `pdf_masker/config/default_rules.json`. Eine eigene Regeldatei enthält nur die
Abweichungen und wird mit `--rules` angegeben. Ein Beispiel liegt in `samples/regeln_beispiel.json`.

**Kategorien und Standardaktion**

| Kategorie | Beispiel | Standard |
|---|---|---|
| `geldbetrag` | 1.149.410 €, 2,1 Mio. € | maskieren |
| `prozentwert` | 18,45 %, +7,4 % | maskieren |
| `menge` | 25.731 Stück, 2.400 m² | maskieren |
| `formatierte_zahl` | 1.149.410 in einer Tabelle | maskieren |
| `ganzzahl` | 312 | maskieren |
| `kennung` | Kundennummer 8841-2907, DV-2021-004718, HRB 90817 | maskieren |
| `kontonummer` | IBAN, Kontonummer | maskieren |
| `jahreszahl` | Geschäftsjahr 2024 | behalten |
| `datum` | 31.12.2024, 14:30 Uhr | behalten |
| `seitenzahl` | Seite 12, Seitenzahl in der Fußzeile | behalten |
| `kapitelnummer` | 1.2 Vermögenslage, Abschnitt 4 | behalten |
| `paragraphenverweis` | § 285 Nr. 31 HGB, ISO 9001 | behalten |
| `versionsnummer` | Version 1.2.3 | behalten |
| `fussnote` | hochgestellte Fußnotenziffer | behalten |
| `fester_begriff` | CO2, Q3, 5G, tiefgestellter Index wie in CO₂ | behalten |
| `unklar` | „7“ ohne Zusammenhang | pruefen |

Mögliche Aktionen sind `maskieren`, `behalten` und `pruefen` (Prüfliste). Für `unklar` ist `behalten` nicht erlaubt,
damit die Prüfliste nicht pauschal ausgehebelt wird.

**Eingebaute Regeln für Geschäfts- und Nachhaltigkeitsberichte.** Neben Einheit und Schreibweise wertet PDF Masker
den Zusammenhang aus. Was als Verweis, Datum oder Jahr gilt, bleibt stehen. Im Zweifel wird maskiert oder gefragt,
nie stillschweigend freigegeben.

| Situation | Beispiel | Einordnung |
|---|---|---|
| Wert neben einer zweizeiligen Beschriftung | „Nachzuverrechnender / Dienstzeitaufwand“ und mittig daneben „0“, „5“ | maskieren |
| Zeile aus lauter Zahlen | „+0,50 % \| -83 \| -11 \| -94“ | maskieren |
| Spalte unter „Seite“ | Inhaltsindex mit Seitenangaben | Seitenzahl |
| Spalte unter „Anhang“, „Erläuterung“, „Tz.“ | „Anhang \| 11“ neben einem Bilanzposten | Verweis |
| Seitenzählung eines Dokumentteils | Anhang beginnt in der Fußzeile wieder bei 1 | Seitenzahl |
| Spalte oder Zeile unter „Zieljahr“, „Geburtsjahr“, „Basisjahr“ | „Geburtsjahr \| 1972 \| 1967“ | Jahr |
| Spalte unter „Vorjahr“ oder „Geschäftsjahr“ | Werte des Vorjahres | nie automatisch Jahr |
| Achse aus aufeinanderfolgenden Jahren | „2025, 2024, 2023, 2022“ untereinander | Jahr |
| Jahr als Beschriftung, Zeitwort davor | „2024: 22.267“, „bis 2032“, „im Vergleich zu 2018“ | Jahr (nicht vor Einheit oder Hauptwort) |
| Monat und Jahr, Stichtagspaar | „Laufzeit 1/2025–12/2029“, „31.12.2024/01.01.2025“ | Datum |
| Gesetz ohne Paragraphenzeichen | „289c bis 289e HGB“, „§ 162 Abs. 1 und 2 AktG“ | Verweis |
| EU-Rechtsakt, auch über einen Zeilenumbruch | „Verordnung (EU) 2020/852“, „(EG) Nr. 1223/2009“ | Verweis |
| ESRS-Angabepflicht und -Absatz | „E1-9“, „SBM-3“, „ESRS S2“, „21 (d)“ | Verweis, nur wenn das Dokument ESRS nennt |
| Tätigkeit der EU-Taxonomie | „CCM 7.7“ | Verweis, nur wenn das Dokument die Taxonomie nennt |
| Scope-Angaben und Treibhausgase | „Scope 1, 2 und 3“, „Scope 3.12“, „tCO2e“, „N2O“ | fester Begriff |
| Wert mit Vorjahresangabe | „93 (Vorjahr: 101)“ | maskieren |
| Hausnummer, Telefonnummer | „Hafenstraße 1-9“, „Tel.: + 49 40 …“ | Kennung, maskieren |
| Verhältnis, Spanne | „50:50“, „zwischen 30 und 50“ | maskieren |

Für Verweise, die über einen Zeilenumbruch gehen („in den Textziffern | 9 und 28“), zählt nur die Zeile direkt
darüber in derselben Spalte. Eine Beschriftung in der Nachbarspalte reicht nicht.

**Aufbau einer Regeldatei**

| Schlüssel | Bedeutung |
|---|---|
| `schema_version` | immer `1` |
| `dezimalschreibweise` | `auto` (Standard), `komma` (1.234,56) oder `punkt` (1,234.56) |
| `jahr_min`, `jahr_max` | Bereich, in dem vierstellige Zahlen als Jahr gelten (Standard 1900 bis 2099) |
| `aktionen` | Aktion je Kategorie; nur geänderte Kategorien nötig |
| `woerter` | ersetzt ganze Wortlisten |
| `woerter_zusaetzlich` | ergänzt Wortlisten |
| `eigene_regeln` | Liste eigener Muster (siehe unten) |
| `rueckuebersetzung.ausgenommene_spalten` | Spalten und JSON-Schlüssel, die `unmask-results` nie verändert |

Wortlisten: `waehrungen`, `skalierungen`, `prozent`, `einheiten`, `kennungen`, `konten`, `strukturbegriffe`,
`seitenbegriffe`, `jahresbegriffe`, `normen`, `feste_begriffe`. Sie steuern die Einordnung: Ein Wort aus `kennungen`
vor einer Zahl macht sie zur Kennung, ein Wort aus `einheiten` dahinter zur Menge.

**Eigene Regeln** sind reguläre Ausdrücke (Python-Syntax). Sie werden vor den eingebauten Regeln auf jede Textzeile
angewendet und haben Vorrang. Enthält ein Treffer Buchstaben, gilt er als Kennung: Nur die Ziffern werden ersetzt,
Buchstaben und Trennzeichen bleiben. Ein Muster, das auf leeren Text passt, wird abgelehnt.

```json
{
  "schema_version": 1,
  "dezimalschreibweise": "komma",
  "aktionen": {"jahreszahl": "maskieren", "versionsnummer": "maskieren"},
  "woerter_zusaetzlich": {"kennungen": ["Projektnummer", "Kostenstelle"], "einheiten": ["Paletten"]},
  "eigene_regeln": [
    {"name": "Interne Projektnummer", "muster": "\\bP-[0-9]{4}-[0-9]{3}\\b", "kategorie": "kennung", "aktion": "maskieren"},
    {"name": "Zertifizierung", "muster": "\\bISO 9001(?::2015)?\\b", "kategorie": "fester_begriff", "aktion": "behalten"}
  ]
}
```

Unbekannte Schlüssel, Kategorien oder Aktionen führen zu einer Fehlermeldung, die die fehlerhafte Stelle nennt. Die
Regeldatei wird nie stillschweigend teilweise übernommen.

## 10. Wie Ersatzwerte entstehen

Ersatzwerte kommen aus `secrets.randbelow`, also aus dem kryptografischen Zufallsgenerator des Betriebssystems.

**Was erhalten bleibt:** Anzahl der Ziffern vor und nach dem Komma, Vorzeichen (-, −, –, +) und Klammern, Tausender- und
Dezimaltrennzeichen, Prozent- und Promillezeichen, Währung und Skalierung („Mio. €“), Leerzeichen einschließlich
schmaler und geschützter Leerzeichen, führende Nullen, Buchstaben in Kennungen.

| Original | Ersatz (Beispiel) |
|---|---|
| 1.149.410 | 7.832.615 |
| -284.500 € | -639.271 € |
| 18,45 % | 72,83 % |
| 01.234 | 08.731 |
| DE89 3704 0044 0532 0130 00 | DE02 0572 2184 6184 9906 89 |
| VN-2024-00917 | VN-6630-41872 |

Die erste Ziffer ist nur dann eine Null, wenn das Original dort eine führende Null hat. „0,75“ bleibt „0,xx“.

**Gleicher Wert, gleicher Ersatz** (`--mode consistent`, Standard). Derselbe Zahlenwert erhält im ganzen Dokument
denselben Ersatzwert, auch in anderer Schreibweise: Aus „1.149.410“, „1149410“ und „1.149.410,00“ werden
„7.832.615“, „7832615“ und „7.832.615,00“; aus „7,4 %“ und „7,40 %“ werden „1,8 %“ und „1,80 %“. Unterschiedliche
Werte erhalten nie denselben Ersatz.

**Jede Fundstelle einzeln** (`--mode independent`). Jede Fundstelle erhält einen eigenen Ersatzwert, auch bei
gleichem Original. Wiederholungen sind dann nicht mehr erkennbar. Die Rückübersetzung braucht dafür in der Regel die
Fundstellen-ID im Ergebnis (Abschnitt 13), und kurze Zahlen finden schneller keinen freien Ersatzwert mehr.

**Kollisionsprüfung** (`--collision-policy strict`, Standard). Ein Ersatzwert wird verworfen und neu gezogen, wenn er
als Text oder als Zahlenwert

- einem anderen Ersatzwert entspricht,
- einem Originalwert entspricht, der maskiert wird,
- einer Zahl entspricht, die unmaskiert im Dokument bleibt (Jahre, Seitenzahlen, Datumsteile, …).

Gibt es keinen freien Wert mehr, gilt die Zahl als nicht maskierbar (Abschnitt 8).
`--collision-policy relaxed` erlaubt dann zwei Dinge: Ein Ersatzwert darf dem Original einer anderen, ebenfalls
maskierten Zahl gleichen, und unmaskierte Zahlen zählen nur innerhalb derselben Einheit (Geld, Prozent, sonstige) als
Kollision. Die Zuordnung bleibt eindeutig umkehrbar, die Rückübersetzung wird aber vorsichtiger und meldet
mehrdeutige Fälle als nicht zuordenbar. Sind alle Werte einer Länge schon als unmaskierte Zahlen derselben Einheit
vergeben, hilft auch `relaxed` nicht (Abschnitt 8).

**Lange Berichte** (`--collision-policy by-id`). In einem Bericht mit 374 Seiten sind alle Zahlen von 1 bis 374
schon als Seitenzahlen vergeben, dazu Kapitel-, Anmerkungs- und Fußnotennummern. Für ein- und zweistellige
Tabellenwerte („Dienstzeitaufwand 35“ in Mio. €) bleibt dann nach den strengen Regeln kein Ersatzwert übrig. Ohne
weitere Regel blieben sie sichtbar oder müssten einzeln freigegeben werden. `by-id` wendet zuerst die strengen, dann
die gelockerten Regeln an. Erst wenn beide keinen Wert mehr finden, darf ein Ersatzwert einer unmaskierten Zahl
gleichen, etwa einer Seitenzahl. Es gilt weiterhin:

- Die Stellenzahl bleibt, der Ersatzwert ist nie das eigene Original, und verschiedene Werte erhalten nie denselben
  Ersatz.
- `unmask-results` übersetzt solche Werte nur über die Fundstellen-ID im Ergebnis (Abschnitt 13) oder wenn die Einheit
  eindeutig unterscheidet. Ohne ID meldet es sie als mehrdeutig und rät nie.
- Sicherheitsbericht und Audit-Log nennen ihre Anzahl („Nur über ID eindeutig“, `W_ERSATZ_WIE_UNMASKIERTE_ZAHL`).

`by-id` weicht damit bewusst von der dritten Kollisionsregel ab: Ein Ersatzwert darf einer unmaskierten Zahl
gleichen. Die Eindeutigkeit der Rückübersetzung sichert dann die Fundstellen-ID statt des Zahlenwerts. Die Option
ist deshalb nicht voreingestellt. Findet eine Zahl keinen Ersatzwert, schlägt PDF Masker die Regel vor, die
tatsächlich hilft.

## 11. Was mit dem PDF geschieht

**Eingeschränkte Eigentümerrechte.** Viele veröffentlichte Berichte lassen sich ohne Passwort öffnen, untersagen aber
Änderungen oder das Zusammenstellen von Seiten. PDF Masker verändert das Original nie, erstellt aber eine veränderte
Kopie. Deshalb gilt:

- `scan` liest solche PDFs ohne Rückfrage, solange das Herauskopieren erlaubt ist, und nennt die Einschränkung.
- `mask` fragt im Terminal, ob du berechtigt bist, eine veränderte Kopie zu erstellen, etwa weil das Dokument deinem
  Unternehmen gehört. Ohne Terminal oder mit `--yes` braucht es dafür `--allow-restricted`, sonst endet der Lauf mit
  Rückgabewert 4 und schreibt nichts.
- Ist schon das Herauskopieren untersagt, braucht auch `scan` diese Bestätigung.
- Die Bestätigung steht im Audit-Log (`W_RECHTE_UEBERGANGEN_AENDERN` usw.), der Sicherheitsbericht nennt sie unter
  „Beim Bereinigen entfernt“. Die maskierte Kopie ist nicht verschlüsselt und trägt keine Rechteeinschränkung mehr.
  Die Verschlüsselung solcher PDFs schützt nichts, weil jedes Programm den Schlüssel kennt.

Die Bestätigung ersetzt keine rechtliche Prüfung. Bestätige sie nur für Dokumente, die du verändern darfst.

**Abgelehnte PDFs.** Nichts wird geschrieben bei: PDFs mit Öffnungspasswort, XFA-Formularen, beschädigten Dateien und
Dateien, die kein PDF sind. Ebenso bei Seiten, die

- gescannt sind oder nur aus Bildern bestehen, auch mit unsichtbarer OCR-Textschicht (`E_SEITE_GESCANNT`),
- Text nur als Vektorgrafik enthalten (`E_TEXT_ALS_GRAFIK`),
- Zeichen ohne lesbare Textzuordnung enthalten, hinter denen sich Ziffern verbergen könnten
  (`E_ZEICHEN_UNLESBAR`; mit `--remove-unreadable` werden diese Zeichen stattdessen entfernt),
- Ziffern in Formen enthalten, die sich nicht zuverlässig ersetzen lassen, etwa Text als Ausschnittmaske
  (`E_ZIFFERN_NICHT_BEARBEITBAR`) oder in Füllmustern, Masken und gezeichneten Schriftzeichen
  (`E_ZIFFERN_IN_MUSTER`).

Seiten mit Text und zusätzlich Bildern werden bearbeitet, die Bildinhalte aber ausdrücklich als **NICHT ÜBERPRÜFT**
gekennzeichnet (Rückgabewert 3). Dasselbe gilt für Seiten mit vielen kleinen gezeichneten Formen, hinter denen sich
Text verbergen könnte. Tabellenlinien, Diagrammbalken und andere einfache Grafiken lösen keine Warnung aus.
`--remove-images` entfernt alle Bilder.

**Bereinigung.** Die Arbeitskopie behält nur, was zur Darstellung nötig ist:

- Metadaten (Info-Feld und XMP) werden gelöscht. Neu eingetragen werden nur der Programmname und in den Stichwörtern
  die Dokument-ID (`PDF-Masker-Dokument-ID: pm1-…`). Auch die interne Datei-ID ist neu.
- Kommentare und Formularfelder werden in den Seiteninhalt übernommen. Ihr sichtbarer Text wird danach wie normaler
  Text maskiert, die Felder selbst entfallen.
- Links, Lesezeichen, Seitenbeschriftungen, Anhänge, JavaScript, Aktionen, Signaturen, die Strukturbaumdaten und
  Alternativtexte (`ActualText`, `Alt`) werden entfernt. Fehlt einem Zeichen die Textzuordnung, übernimmt PDF Masker
  sie vorher aus dem Alternativtext.
- Ausgeblendete Ebenen werden sichtbar gemacht und mitbearbeitet (Warnung `W_EBENEN_SICHTBAR_GEMACHT`).
- Unsichtbarer Text und Text außerhalb der Seite werden entfernt (`W_VERSTECKTER_TEXT_ENTFERNT`).
- Unbenutzte Schriften, Bilder und Formularobjekte sowie Einträge im Seitenbaum entfallen.
- Beim Speichern wird die Datei vollständig neu geschrieben. Alte Speicherstände inkrementeller Änderungen gehen
  dabei verloren, genau wie beabsichtigt.

**Redaktion und Einsetzen.** Für jede Zahl setzt PDF Masker die neuen Ziffern unmittelbar vor den alten in den
Inhaltsstrom der Seite, mit demselben Textzustand: Schrift, Größe, Farbe, Zeichenabstand, Drehung und Position.
Danach entfernt eine echte Redaktion (`add_redact_annot()` und `apply_redactions()`) die alten Zeichen. Der
Redaktionsbereich ist ein schmaler Streifen von der Mitte der ersten bis zur Mitte der letzten Ziffer, damit
Nachbartext, Tabellenlinien und Grafiken unberührt bleiben. Die Reihenfolge des Textes im Inhaltsstrom bleibt dabei
erhalten. Das ist wichtig für Extraktionswerkzeuge.

Eingebettete Teilschriften enthalten oft nur die Ziffern, die im Original vorkamen. PDF Masker wählt die
Ersatzziffern absichtlich nicht nach den vorhandenen Ziffern aus: Das würde verraten, welche Ziffern im Original
standen. Fehlt der Schrift eine Ziffer, die der Ersatzwert braucht, sucht PDF Masker in dieser Reihenfolge:

1. eine andere eingebettete Teilschrift derselben Schrift im Dokument, die alle nötigen Ziffern hat,
2. dieselbe Schrift im selben Schnitt auf deinem Rechner, zum Beispiel Calibri Fett,
3. eine Standardschrift (Helvetica, Times oder Courier), passend zum Schriftnamen.

**Installierte Schriften (Schritt 2).** Die Schrift muss genau passen: gleicher Name, gleicher Schnitt. Eine bloß
ähnliche Schrift wird nie genommen. PDF Masker liest dafür diese Ordner, soweit vorhanden:

| System | Ordner |
|---|---|
| Windows | `%WINDIR%\Fonts`, `%LOCALAPPDATA%\Microsoft\Windows\Fonts` und die Cloudschriften von Microsoft 365 unter `%LOCALAPPDATA%\Microsoft\FontCache\…\CloudFonts` |
| macOS | `/System/Library/Fonts`, `/Library/Fonts`, `~/Library/Fonts`, die Schriften von Word (`Microsoft Word.app/Contents/Resources/DFonts`) und die Cloudschriften von Microsoft 365 unter `~/Library/Group Containers/UBF8T346G9.Office/FontCache/…/CloudFonts` |
| Linux | `/usr/share/fonts`, `/usr/local/share/fonts`, `~/.local/share/fonts`, `~/.fonts` |

Die Cloudschriften sind wichtig, weil Aptos, die Standardschrift von Microsoft 365, meist nur dort liegt und nicht
im Schriftordner des Systems. PDF Masker liest dort nur Dateien, die Office bereits heruntergeladen hat; es lädt
selbst nichts herunter. Microsoft dokumentiert diesen Ordner nicht. Findet PDF Masker Aptos nicht, hilft
`--font-dir` mit dem Ordner, in dem die Schrift liegt.

- `--font-dir ORDNER` nennt weitere Ordner, die vor den Systemordnern durchsucht werden (mehrfach möglich).
- `--no-system-fonts` schaltet die Systemordner ab. Dann zählen nur die mit `--font-dir` genannten Ordner.
- Gelesen werden nur TrueType- und OpenType-Dateien (`.ttf`, `.otf`) bis 64 MB, höchstens 20.000 Dateien.
  Sammeldateien (`.ttc`) werden nicht gelesen.
- Schriften, deren Lizenzangabe das Einbetten oder das Einbetten von Teilschriften untersagt, werden übergangen.
- Die Ordner werden nur gelesen, erst wenn tatsächlich Ziffern fehlen, und nie verändert.
- Ins maskierte PDF kommt nur ein Ausschnitt der Schrift mit den nötigen Zeichen, neu aufgebaut wie unten unter
  „Schriften“ beschrieben.

Wo das Aussehen nicht sicher exakt erhalten bleibt, nennt der Bericht die Fundstelle mit einem Hinweis:

| Hinweis | Ursache |
|---|---|
| `Ziffern aus installierter Schrift ergänzt` | Der Schrift fehlen nötige Ziffern. Die ganze Zahl steht in derselben Schrift aus deinem Schriftordner. Das Aussehen bleibt in aller Regel gleich; nur wenn die installierte Fassung der Schrift von der eingebetteten abweicht, sind kleine Unterschiede möglich. |
| `Ersatzschrift verwendet` | Der Schrift fehlen nötige Ziffern, und weder eine Schrift derselben Familie im Dokument noch eine installierte Schrift hat sie. Die ganze Zahl steht dann in Helvetica, Times oder Courier im passenden Schnitt. |
| `Zeichenbreite angepasst` | Die Ziffern der Schrift sind unterschiedlich breit; die neue Zahl wird auf die Breite der alten gesetzt, damit Nachbartext und Spalten nicht verrutschen. |
| `Textreihenfolge im Inhaltsstrom geändert` | Der Ersatzwert steht sichtbar am richtigen Ort, im Inhaltsstrom aber am Ende der Seite. |

**Schriften.** Viele Programme, zum Beispiel LibreOffice und wkhtmltopdf, nummerieren die Zeichen einer
eingebetteten Teilschrift in der Reihenfolge ihres ersten Auftretens. Die Schrift verrät dann die
Ziffernfolge der ersten Zahlen im Dokument, auch wenn der Text längst ersetzt ist. PDF Masker baut deshalb jede
eingebettete Schrift, die im Original Ziffern darstellte, aus ihren Umrissen neu auf: nur mit den tatsächlich
verwendeten Zeichen und in zufälliger Reihenfolge. Type-3-Schriften werden auf die verwendeten Zeichen gekürzt.
Gelingt das für eine Schrift nicht, bleibt die Originalschrift erhalten und die Prüfung meldet eine Warnung.
Ligaturen wie „ﬁ“ erhalten dabei die Textzuordnung der einzelnen Buchstaben („fi“). Manche Programme lesen den Text
des maskierten PDFs an solchen Stellen deshalb etwas anders als den des Originals.

**Prüfung vor dem Speichern.** Erst wenn die automatische Prüfung (Abschnitt 12) keinen Fehler findet, werden
Dateien geschrieben. Bei einem Fehler bricht `mask` ab (Fail-Closed).

## 12. Sicherheitsbericht und Prüfung

Der Bericht nennt die Dokument-ID, die Anzahl erkannter, maskierter, übersprungener und nicht bearbeitbarer Zahlen,
alles beim Bereinigen Entfernte, Hinweise zur Darstellung und das Ergebnis jeder Prüfung:

| Prüfung | Frage |
|---|---|
| `dokument_id` | Passen Dokument-ID und Seitenzahl zum Mapping? |
| `datei_hash` | Ist die Datei noch genau die erzeugte? (abweichend, aber sonst einwandfrei: Warnung) |
| `speicherstaende` | Sind keine alten Speicherstände in der Datei? |
| `original_entfernt` | Stehen an keiner bearbeiteten Stelle mehr die Originalwerte? |
| `ersatz_vollstaendig` | Steht an jeder vorgesehenen Stelle der richtige Ersatzwert? |
| `ziffernbilanz` | Gibt es keine unerwarteten Ziffern? Jede Ziffer im Text muss zu einem Ersatzwert oder einer bewusst behaltenen Zahl gehören. |
| `versteckter_text` | Kein unsichtbarer Text, kein Text außerhalb der Seiten, keine Ziffern in Mustern oder Masken? |
| `lesbarkeit` | Haben alle Zeichen eine lesbare Textzuordnung? |
| `eindeutigkeit` | Sind alle Ersatzwerte eindeutig und umkehrbar? |
| `metadaten` | Keine sensiblen Metadaten? |
| `anhaenge` | Keine eingebetteten Dateien? |
| `anmerkungen` | Keine Anmerkungen, Links oder Formularfelder? |
| `alternativtexte` | Keine Alternativtexte zu sichtbarem Text? |
| `ebenen` | Keine ausblendbaren Ebenen? |
| `aktive_inhalte` | Keine Skripte oder Aktionen? |
| `struktur` | Nur für die Darstellung nötige Einträge, keine unbenutzten Objekte? |
| `restobjekte` | Keine Originalwerte (Zahlen ab 5, Kennungen ab 4 Ziffern) in sonstigen Objekten und Datenströmen? |
| `grafiken` | Bilder oder Grafiken vorhanden? Dann: NICHT ÜBERPRÜFT. |
| `darstellung` | nur bei `mask`: Sieht jede Seite außerhalb der Zahlen aus wie vorher? (Bildvergleich) |
| `schriften` | nur bei `mask`: Verraten Schriften keine Originalziffern? |
| `original_hash` | nur mit `verify --original`: Passt das Original zum gespeicherten Hashwert? |

**Ergebnis:** `BESTANDEN` (Rückgabewert 0), `EINGESCHRÄNKT` (3: Warnungen oder ungeprüfte Bilder) oder
`NICHT BESTANDEN` (1). Jeder Bericht endet mit seinen Grenzen: Geprüft werden Text und Dateistruktur, keine
Bildinhalte, keine ausgeschriebenen Zahlen und keine vertraulichen Angaben, die keine Zahlen sind. Der Bericht ist
ausdrücklich kein Beweis, dass alle vertraulichen Informationen entfernt wurden.

## 13. Rückübersetzung von Extraktionsergebnissen

**Ablauf.** PDF Masker liest die Ergebnisdatei, fragt das Passwort ab, entschlüsselt das Mapping nur im
Arbeitsspeicher, ersetzt alle zuordenbaren Ersatzwerte durch die Originalwerte und schreibt eine neue Datei im selben
Format. Die Ergebnisdatei selbst bleibt unverändert.

**Dokumentbindung.** Jedes Ergebnis muss nachweislich zum Dokument der Mapping-Datei gehören:

1. Enthält die Datei eine Spalte oder einen JSON-Schlüssel `document_id` (oder `dokument_id`), müssen alle Werte
   die ID der Mapping-Datei sein. Eine andere oder fehlende ID in einzelnen Zeilen führt zum Abbruch.
2. Sonst lässt sich die ID mit `--document-id` angeben oder mit `--masked-pdf` aus dem maskierten PDF lesen.
3. Fehlt beides, fragt PDF Masker im Terminal, ob das Ergebnis sicher aus genau diesem Dokument stammt. Ohne Terminal
   bricht es ab.

Die Dokument-ID steht in den Stichwörtern des maskierten PDFs, im Sicherheitsbericht, in der Fundstellenliste und im
Audit-Log. Sie ist zufällig und verrät nichts über das Dokument.

**Zuordnung je Zahl**, in dieser Reihenfolge:

1. **Über die Fundstellen-ID**, wenn das Ergebnis eine Spalte oder einen Schlüssel `finding_id` (oder
   `fundstellen_id`) enthält. Der Wert muss dann zu dieser Fundstelle passen. `umsatz_finding_id` bindet die ID nur
   an die Spalte `umsatz`.
2. **Exakt gleiche Schreibweise** wie im maskierten PDF.
3. **Gleicher Zahlenwert in anderer Schreibweise**, zum Beispiel `7832615` statt `7.832.615` oder `72.83` statt
   `72,83 %`, aber nur, wenn genau ein Ersatzwert und keine unmaskierte Zahl des Dokuments in Frage kommt. Die
   Ausgabe übernimmt die Schreibweise des Ergebnisses, auch die Zahl der Nachkommastellen, solange dabei nur Nullen
   wegfallen oder hinzukommen: `7751417` wird `1149410`, auch wenn im PDF „1.149.410,00“ stand. `--strict` schaltet
   diese Stufe ab.

Alles andere ist **nicht zuordenbar** und wird nie geraten: Summen und Quotienten, die das Werkzeug aus Ersatzwerten
berechnet hat, gerundete oder umgerechnete Werte („1,1 Mio.“ statt „1.149.410“), Tippfehler. Dann schreibt PDF Masker
nichts und endet mit Rückgabewert 4, die Ausgabe nennt die betroffenen Stellen ohne Werte. Mit `--allow-unresolved`
bleiben diese Zahlen unverändert stehen, die Ausgabe weist deutlich darauf hin (Rückgabewert 3).

**CSV.** Zellen gelten als Text. Ersetzt werden nur die Zahlen darin, der übrige Text bleibt. Trennzeichen,
Zeilenende und Zeichenkodierung (UTF-8 mit oder ohne BOM, sonst Windows-1252) werden übernommen, Anführungszeichen
setzt PDF Masker nur, wo sie nötig sind. Eine erste Zeile `sep=;` bleibt erhalten. Spalten wie `document_id`, `finding_id`,
`page`, `seite`, `x0`, `y1` oder `confidence` bleiben immer unverändert (Liste in den Regeln). `--columns` beschränkt
die Übersetzung auf bestimmte Spalten.

**JSON.** Zeichenketten werden wie CSV-Zellen behandelt. JSON-Zahlen werden nur ersetzt, wenn die Zuordnung
eindeutig und verlustfrei ist: `7832615` wird `1149410`, `72.83` wird `18.45`. Ein Wert mit führender Null kann keine
JSON-Zahl sein und wird nie als Zahl ersetzt. `--json-path` beschränkt die Übersetzung auf Felder:

| Pfad | passt auf |
|---|---|
| `$.summe` | Schlüssel `summe` auf oberster Ebene |
| `$.zeilen[*].wert` | `wert` in jedem Element der Liste `zeilen` |
| `$.zeilen[0].wert` | nur im ersten Element |
| `wert` | Schlüssel `wert` in jeder Tiefe |

**Empfohlenes Ergebnisformat für Extraktionswerkzeuge.** Am zuverlässigsten ist eine CSV-Datei oder ein JSON-Objekt
mit diesen Feldern, weitere Felder sind erlaubt:

```csv
document_id,finding_id,page,value
pm1-1910995fa48818bf8ffc096bc00eecd1,S003-F0004,3,64.978.701 €
```

Die Fundstellenliste (`mask --findings-index`) liefert genau diese Felder samt Position (`x0, y0, x1, y1` in
PDF-Punkten, Ursprung oben links) für jede maskierte Zahl. Ein Extraktionswerkzeug kann sie nutzen, um zu jedem
gelesenen Wert die Fundstellen-ID mitzuliefern.

## 14. Dateien und Dateiformate

**Was geschrieben wird**

| Datei | Inhalt | Rechte (Linux, macOS) |
|---|---|---|
| maskiertes PDF | zur Weitergabe | normal |
| Mapping-Datei | verschlüsselte Zuordnung | nur Besitzer (0600) |
| Sicherheitsbericht (`--report`) | Ergebnis, Anzahlen, Prüfungen, keine Werte | normal |
| Fundstellenliste (`--findings-index`) | IDs, Seiten, Positionen, Ersatzwerte, keine Originale | normal |
| Entscheidungsvorlage (`--decisions-out`) | IDs und Gründe, keine Werte | nur Besitzer |
| zurückübersetztes Ergebnis | **Originalwerte** | nur Besitzer |
| Audit-Log | eine JSON-Zeile je Vorgang, wird fortgeschrieben | nur Besitzer |

**Schutz beim Schreiben**

- Vorhandene Dateien werden nur mit `--overwrite` ersetzt, im Fenster nur nach einer Rückfrage.
- Eine Ausgabe darf nie eine Eingabe sein, auch nicht über einen anderen Pfad, eine Verknüpfung oder einen Hardlink.
  Das Original ist damit auch mit `--overwrite` geschützt.
- Jede Datei entsteht zuerst unter einem temporären Namen (`.pdf-masker-…`) im Zielordner und wird erst vollständig
  geschrieben umbenannt. Bei einem Fehler wird der temporäre Name gelöscht.
- Scheitert eine von mehreren Ausgaben, stellt `mask` den vorherigen Zustand aller Ausgaben wieder her.
- Vor dem Schreiben prüft `mask`, ob sich das Original während des Vorgangs verändert hat (`E_ORIGINAL_VERAENDERT`).
- Sonstige temporäre Dateien entstehen nicht. Die unverschlüsselte Zuordnung existiert nur im Arbeitsspeicher.

**Aufbau der Mapping-Datei**

```text
8 Byte   Kennung "PDFMASKR"
2 Byte   Containerversion (derzeit 1)
4 Byte   Länge der Kopfdaten
n Byte   Kopfdaten (JSON): Dokument-ID, Programmversion, Verfahren, Argon2id-Parameter, Salz, Nonce
Rest     AES-256-GCM-Geheimtext mit 16 Byte Prüfwert
```

- Schlüssel: Argon2id mit 256 MiB Speicher, 3 Durchläufen und 4 Spuren, 16 Byte Zufallssalz, 32 Byte Schlüssel.
  Beim Lesen werden nur Parameter in vernünftigen Grenzen akzeptiert.
- Verschlüsselung: AES-256-GCM mit 12 Byte Zufallsnonce. Die Kopfdaten gehen als „Additional Authenticated Data“ in
  den Prüfwert ein. Jede Änderung an Kopf oder Inhalt wird beim Entschlüsseln erkannt und führt zur Ablehnung
  (`E_MAPPING_ENTSCHLUESSELUNG`), ebenso ein falsches Passwort.
- Inhalt nach dem Entschlüsseln: Metadaten (Dokument-ID, SHA-256 des Originals und des maskierten PDFs,
  Seitenzahl, Modus, Kollisionsregel, Dezimalschreibweise, Programmversion, Zeitpunkt) und zwei CSV-Tabellen.
  - Maskierte Fundstellen: `document_id, finding_id, page, x0, y0, x1, y1, origin_x, origin_y, dir_x, dir_y, width,
    font_size, category, kind, unit_class, original, replacement, original_core, replacement_core, number_format`
  - Bewusst behaltene Zahlen: dieselben Angaben bis `unit_class`, dazu `core` (die Zahl selbst). Sie dienen der
    Kollisionsprüfung und der Rückübersetzung.
- Der Schlüssel wird nie gespeichert, weder in der Datei noch anderswo.

## 15. Audit-Log

Jeder Lauf von `mask`, `verify` und `unmask-results` und jeder dieser Vorgänge im Fenster hängt eine Zeile an
`pdf_masker_audit.jsonl` an (Ordner der Mapping-Datei, oder `--audit-log`). Auch Abbrüche und Fehler werden
protokolliert. Nur wenn das Betriebssystem den Vorgang hart beendet, etwa aus Speichermangel, fehlt der Eintrag.

```json
{"zeitpunkt":"2026-12-08T14:16:35+00:00","dokument_id":"pm1-1910995fa48818bf8ffc096bc00eecd1","vorgang":"maskierung","erkannt":109,"maskiert":72,"uebersprungen":37,"nicht_bearbeitbar":0,"ergebnis":"bestanden","fehler":[],"warnungen":[],"testmodus":false}
```

Das Log enthält ausschließlich diese Felder. Fehler und Warnungen stehen nur als feste Codes darin, Werte,
Dateinamen, Passwörter und freier Text werden technisch abgewiesen.

| Code | Bedeutung |
|---|---|
| `E_ABBRUCH_BENUTZER` | vom Benutzer abgebrochen oder Bestätigung nicht möglich |
| `E_EINGABEDATEI`, `E_AUSGABEPFAD` | Datei fehlt, ist zu groß, existiert schon oder ist eine Eingabe |
| `E_REGELN`, `E_ENTSCHEIDUNGSDATEI` | Regel- bzw. Entscheidungsdatei ungültig |
| `E_PDF_NICHT_UNTERSTUETZT` | PDF oder einzelne Seiten nicht sicher bearbeitbar |
| `E_PDF_RECHTE` | Eigentümerrechte untersagen die Bearbeitung, keine Bestätigung (Abschnitt 11) |
| `E_SEITE_GESCANNT:seite=N` | Scan oder Bildseite |
| `E_TEXT_ALS_GRAFIK:seite=N` | Text nur als Vektorgrafik |
| `E_ZEICHEN_UNLESBAR:seite=N,anzahl=K` | Zeichen ohne lesbare Textzuordnung |
| `E_ZIFFERN_NICHT_BEARBEITBAR:seite=N,anzahl=K` | Ziffern in nicht ersetzbarer Form |
| `E_ZIFFERN_IN_MUSTER:seite=N,anzahl=K` | Ziffern in Füllmustern, Masken oder Schriftzeichen |
| `E_PRUEFUNG_ERFORDERLICH` | unklare Zahlen oder kein freier Ersatzwert |
| `E_REDAKTION` | Redaktion oder Einsetzen gescheitert |
| `E_SICHERHEITSPRUEFUNG` | Prüfung nach dem Maskieren nicht bestanden |
| `E_PRUEFUNG_<PRUEFUNG>` | bei `verify`: diese Prüfung nicht bestanden, z. B. `E_PRUEFUNG_ZIFFERNBILANZ` |
| `E_ORIGINAL_VERAENDERT` | Original während des Vorgangs verändert |
| `E_PASSWORT` | kein oder zu schwaches Passwort, Wiederholung abweichend |
| `E_MAPPING_ENTSCHLUESSELUNG` | falsches Passwort oder manipulierte Mapping-Datei |
| `E_MAPPING_FORMAT` | keine gültige Mapping-Datei |
| `E_DOKUMENT_ID` | Ergebnis gehört nicht zur Mapping-Datei |
| `E_ERGEBNISDATEI` | Ergebnisdatei nicht lesbar, Spalte oder JSON-Pfad unbekannt |
| `E_NICHT_ZUORDENBAR` | Ergebnis enthält nicht zuordenbare Zahlen |
| `E_INTERN` | unerwarteter Programmfehler (ohne Details aus dem Dokument) |
| `W_GRAFIK_UNGEPRUEFT:seite=N` | Bilder oder Grafiken nicht überprüft |
| `W_ERSATZRAUM_ERSCHOEPFT:anzahl=K` | kurze Zahlen ohne freien Ersatzwert |
| `W_FREIGEGEBEN_UNMASKIERT:anzahl=K` | vom Benutzer bewusst unmaskiert gelassen (Entscheidungsdatei, Terminal, kein freier Ersatzwert) |
| `W_ERSATZ_WIE_UNMASKIERTE_ZAHL:anzahl=K` | mit `by-id`: Ersatzwerte, die einer unmaskierten Zahl gleichen |
| `W_RECHTE_UEBERGANGEN_KOPIEREN`, `_AENDERN`, `_ZUSAMMENSTELLEN` | eingeschränkte Eigentümerrechte nach Bestätigung übergangen |
| `W_NICHT_ZUORDENBAR:anzahl=K` | mit `--allow-unresolved` stehengelassene Zahlen |
| `W_VERSTECKTER_TEXT_ENTFERNT:anzahl=K` | unsichtbarer Text entfernt |
| `W_EBENEN_SICHTBAR_GEMACHT:anzahl=K` | ausgeblendete Ebenen sichtbar gemacht |
| `W_PDF_REPARIERT` | PDF-Struktur war beschädigt und wurde beim Lesen repariert |

## 16. Architektur und Erweiterbarkeit

```text
PDF-Masker-Code/
├── main.py                       Startdatei, prüft Python-Version und Pakete
├── requirements.txt              Laufzeitpakete mit Prüfsummen
├── requirements-dev.txt          pytest
├── pytest.ini
├── README.md                     Überblick
├── CHANGELOG.md                  Änderungen je Version
├── PDF Masker starten.bat        Einrichten und Starten unter Windows
├── docs/                         diese Anleitung, Kurzanleitung, Einführung im Team, Bilder
├── samples/                      erfundener Beispielbericht und Beispielregeln
├── tests/                        pytest-Tests, PDF-Fabrik, Test-PDFs (fixtures/)
└── pdf_masker/
    ├── cli.py                    Befehle, Optionen, Ablauf, Rückgabewerte
    ├── console.py                Ausgaben, Rückfragen, Vorschau, Berichte
    ├── service.py                MaskingSession: Vorprüfung, Entscheidungen, Plan, Maskierung, Prüfung
    ├── errors.py                 Fehlerklassen mit Codes und Rückgabewerten
    ├── config/default_rules.json Standardregeln
    ├── gui/
    │   ├── app.py                Hauptfenster
    │   ├── views.py              die drei Aufgaben mit ihren Schritten
    │   ├── preview.py            Seitenansicht mit markierten Zahlen
    │   ├── widgets.py            Dateifeld, Fundstellenliste, Bericht, Rückfrage
    │   ├── theme.py              Farben, Schriften, gezeichnete Bedienelemente
    │   └── worker.py             Arbeitsprozess für Lesen, Maskieren und Prüfen
    ├── core/
    │   ├── models.py             Kategorien, Aktionen, Fundstellen
    │   ├── rules.py              Regeln laden, prüfen, zusammenführen
    │   ├── lexicon.py            Wortlisten als Suchmuster
    │   ├── format_handler.py     Zahlenformate lesen, Ersatzwerte formatieren
    │   ├── number_detector.py    Zahlen im Text finden und einordnen
    │   ├── number_masker.py      Ersatzwerte erzeugen, Kollisionen prüfen
    │   ├── pdf_sanitizer.py      Arbeitskopie bereinigen, nicht unterstützte PDFs erkennen
    │   ├── pdf_resources.py      benutzte Ressourcen verfolgen, unbenutzte entfernen
    │   ├── pdf_scanner.py        Text mit Positionen lesen, Seiten bewerten, Fundstellen-IDs
    │   ├── content_stream.py     PDF-Inhaltsströme zerlegen und gezielt ändern
    │   ├── font_atlas.py         Schriften und ihre Ziffern
    │   ├── pdf_redactor.py       Redaktion und Einsetzen der Ersatzwerte
    │   ├── cff_writer.py         CFF-Schriften schreiben
    │   ├── font_rebuilder.py     Schriften ohne Spuren neu aufbauen
    │   ├── validation.py         Sicherheitsprüfung und Bericht
    │   ├── progress.py           Fortschritt und Abbruch langer Vorgänge
    │   └── result_unmasker.py    Rückübersetzung von CSV und JSON
    ├── security/
    │   ├── key_management.py     Passwortabfrage, Testmodus, Argon2id
    │   ├── encryption.py         Container mit AES-256-GCM
    │   ├── secure_mapping.py     Zuordnungstabelle als CSV im Arbeitsspeicher, verschlüsselt speichern
    │   └── safe_files.py         sicheres Lesen und Schreiben
    └── audit/
        └── audit_logger.py       Audit-Log mit festen Feldern
```

Kommandozeile und Fenster sind dünne Schichten über derselben Fachlogik. `MaskingSession(original_bytes, rules,
options)` bietet `scan`, `preflight`, `open_questions()`, `decide()`, `plan()` und `execute()`, das ein
`MaskedDocument` mit PDF, Mapping und Bericht liefert. Audit-Log, Pfadprüfung und das Schreiben aller Ausgaben
(ganz oder gar nicht) stecken in gemeinsamen Funktionen.

Das Fenster lagert Lesen, Maskieren und Prüfen in einen eigenen Prozess aus. Es bleibt dadurch auch bei langen Berichten
bedienbar, und ein Absturz, etwa weil der Arbeitsspeicher nicht reicht, kostet keine Entscheidungen. Beide Prozesse
sprechen über Leitungen des Betriebssystems miteinander, nie über das Netz oder über Dateien. Für die Oberfläche genügt
Tk aus der Standardbibliothek.

Ansatzpunkte für spätere Versionen:

| Erweiterung | Ansatz |
|---|---|
| OCR | eine weitere Textquelle neben `pdf_scanner`, die Zeilen mit Positionen liefert; Redaktion von Bildbereichen statt Text |
| Stapelverarbeitung | Schleife über `MaskingSession`, eine Mapping-Datei je Dokument |
| Maskierungsprofile | Regeldateien (`--rules`), z. B. je Dokumentart |
| weitere Ergebnisformate | neuer Leser und Schreiber in `result_unmasker` auf Basis von `ValueResolver` |
| erweiterte Berichte | `SecurityReport` und `report_json` |
| Integration in Extraktionswerkzeuge | Fundstellenliste, Dokument-IDs und das empfohlene Ergebnisformat |

## 17. Tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest                       # alle Tests, 1 bis 2 Minuten
python -m pytest -m "not echte_kdf"    # ohne die Tests mit voller Argon2id-Stufe
python -m pytest tests/test_cli.py     # nur eine Datei
```

Die Tests brauchen keine Eingaben und kein Netz. Sie verwenden ausschließlich erfundene Daten. Damit sie schnell
laufen, rechnen die meisten mit einer kleinen Argon2id-Stufe; die mit `echte_kdf` markierten Tests nutzen die
Voreinstellung des Normalbetriebs. Die Schriftordner des Rechners sind in den Tests abgeschaltet, damit die
Ergebnisse nicht davon abhängen, welche Schriften installiert sind. Die Tests zu installierten Schriften verwenden
eine Schrift, die PyMuPDF mitbringt.

Die Tests, die das Fenster bedienen, brauchen Tk und einen Bildschirm, sonst werden sie übersprungen. Auf einem
Rechner ohne Bildschirm hilft `xvfb-run -a python -m pytest`.

| Testdatei | Inhalt |
|---|---|
| `test_number_detection.py` | Ganzzahlen, Dezimalzahlen, negative Zahlen, Prozent, Währungen, Tausendertrennzeichen, Formate, führende Nullen, Jahreszahlen, Datum, Seiten, Kapitel, Paragraphen, Versionen, Fußnoten, Kennungen, IBAN, unklare Zahlen |
| `test_masking.py` | Formattreue der Ersatzwerte, wiederkehrende Werte, gleiche Stellenzahl bei verschiedenen Werten, beide Modi, Kollisionen, erschöpfter Wertevorrat |
| `test_encryption.py` | Verschlüsselung, falsches Passwort, manipulierte und abgeschnittene Mapping-Dateien, Kopfdaten, Argon2id-Grenzen |
| `test_pdf_redaction.py` | echte Redaktion, Tabellen, mehrseitige PDFs, Schriftarten, eingebettete und teilweise eingebettete Schriften, Drehung, Wasserzeichen, Test-PDFs aus acht Programmen |
| `test_unmasking.py` | CSV- und JSON-Rückübersetzung, Normalisierung, mehrdeutige Zuordnungen, Fundstellen-IDs, Spalten und JSON-Pfade, Dokument-IDs |
| `test_security.py` | versteckte Inhalte, Metadaten, Schriftspuren, nicht unterstützte PDFs (Scans, verschlüsselt, XFA, …), Erkennen von Manipulationen, Dateischutz, Audit-Log |
| `test_cli.py` | `--yes`, fehlende Bestätigung, `getpass()`, Testmodus, Ablehnung der Umgebungsvariablen im Normalbetrieb, falsche und fehlende Passwörter, Überschreibschutz, Rückgabewerte, kein Netzwerkzugriff |
| `test_end_to_end.py` | Maskieren, Extrahieren, Zurückübersetzen und Vergleich mit dem Original; Aufruf als eigener Prozess und Bedienung in einem echten Terminal |
| `test_detection_reports.py` | Erkennung in Geschäfts- und Nachhaltigkeitsberichten: Tabellen mit umbrochenen Beschriftungen, Datenzeilen, Spaltenköpfe, Jahresachsen, Seitenzählungen von Dokumentteilen, ESRS, EU-Taxonomie, Gesetzes- und EU-Verweise, Datumsformen, Scope-Angaben, Kennungen |
| `test_restricted_pdf.py` | PDFs mit eingeschränkten Eigentümerrechten: Lesen, Ablehnung ohne Bestätigung, Bestätigung im Terminal und per Option, Audit-Log, Bericht |
| `test_system_fonts.py` | fehlende Ziffern aus installierten Schriften: Schriftordner, Cloudschriften von Microsoft 365 (nachgestellt für Windows und macOS), genauer Namensvergleich, Einbettungsrechte, unbrauchbare Dateien |
| `test_gui.py` | Fenster: Bedienung mit Maus und Tastatur, Rückfragen, Abbruch, Absturz, Drehung und Vergrößerung der Seite, abgeschnittene Beschriftungen; Arbeitsprozess; Start ohne Tk |
| `test_samples.py` | Beispielbericht, Beispielregeln, Startdatei für Windows |

Die Test-PDFs in `tests/fixtures` enthalten erfundene Zahlen und wurden mit Chrome, LibreOffice, pdfLaTeX, XeLaTeX,
wkhtmltopdf, Cairo, Matplotlib und ReportLab erzeugt, um unterschiedliche Schriftarten und Schrifteinbettungen
abzudecken. `tests/pdf_factory.py` erzeugt weitere Sonderfälle: versteckte Inhalte, Scans, Formulare, Ebenen,
inkrementelle Speicherstände, gedrehte Seiten und mehr.

**Ergebnis bei Auslieferung von 1.1.2:** 678 Tests, kein Fehler.

| System | Python | Tk | Ergebnis |
|---|---|---|---|
| Ubuntu 24.04 | 3.12.3 | 8.6.14 | 678 bestanden |
| Ubuntu 24.04 | 3.14.6 | 9.0.3 | 678 bestanden |
| Ubuntu 24.04 | 3.15.3 | 9.0.5 | 678 bestanden |
| Ubuntu 24.04 | 3.11.18, 3.13.18 | fehlt | 652 bestanden, 26 Fenstertests übersprungen |
| Ubuntu 26.04 (GitHub) | 3.13.18 | 8.6.17 | 678 bestanden |
| Windows Server 2025 (GitHub) | 3.13.17 | 8.6.15 | 675 bestanden, 3 übersprungen |

Unter Windows entfallen zwei Tests, die es nur für Linux und macOS gibt. Der dritte ist ein Fenstertest, der von Lauf zu
Lauf wechselt: Mitten im Testlauf findet Tcl dort manchmal seine eigenen Dateien nicht. 400 einzeln gestartete Tk-Fenster
öffneten sich dort dagegen alle.

GitHub wiederholt die letzten beiden Zeilen bei jeder Änderung. Unter Windows öffnet der Lauf außerdem das Fenster über
`PDF Masker starten.bat`, so wie ein Doppelklick.

**Windows** wurde für 1.1.1 zusätzlich mit Wine 9.0 nachgebildet: die echten Windows-Pakete von Python 3.13 und 3.15, Tk,
PyMuPDF und cryptography, aber unter Linux und mit einer Ersatzschrift in den Maßen von Segoe UI. Alle Tests bestanden
dort. Außerdem liefen:

- `test_gui.py` bei 150 % Skalierung auf einem Bildschirm mit 1920 × 1080 Punkten,
- der Jahresabschluss mit 43 Seiten komplett durch das Fenster; das Ergebnis bestand die Gegenprüfung unter Linux,
- `PDF Masker starten.bat` mit Python 3.11.15: Einrichtung, weitere Starts, ein PDF auf die Datei gezogen, ein Ordner
  mit Umlaut und Leerzeichen, kein Python, keine Pakete erreichbar, beschädigte Umgebung, nicht entpackte ZIP-Datei.

Das fand viele Fehler, aber nicht alle: Die überzähligen Pfeile in der Liste, behoben in 1.1.2, fielen erst auf echtem
Windows auf.

Zusätzlich wurden die maskierten Test-PDFs mit anderen Programmen gegengeprüft. Diese Prüfung gehört nicht zu den
automatisierten Tests, weil sie weitere Programme braucht:

- `qpdf --check`: Dateistruktur aller maskierten PDFs fehlerfrei.
- Textauszug mit pdftotext (Poppler), pypdf, pdfminer.six und pdfplumber: gleicher Text wie im Original, nur mit
  anderen Ziffern. Abweichungen gibt es nur dort, wo PDF Masker bewusst eingreift: entfernter versteckter Text,
  entfernte Alternativtexte und Ligaturen, die als Einzelbuchstaben gelesen werden.
- Darstellung mit Poppler und PDFium: Beide zeigen die maskierten PDFs fehlerfrei an. Unterschiede zum Original
  beschränken sich auf die geänderten Zahlen und, wo nötig, die Ersatzschrift.
- Office-Dokumente: ein Quartalsbericht aus Word (`.docx`, Schrift Carlito) und eine Kostenstellenübersicht aus
  Excel (`.xlsx`, mit Diagramm), beide mit LibreOffice in PDF umgewandelt. Ergebnis jeweils „bestanden“, ohne
  Entscheidungsbedarf (33 und 74 maskierte Zahlen). Fehlende Ziffern kamen aus der installierten Schrift.
  Alle zurückübersetzten Werte stimmten mit dem Original überein. Mit Microsoft Word oder Excel selbst erzeugte PDFs
  wurden nicht getestet.
- Verträglichkeit: Ergebnisse zu einer Mapping-Datei aus Version 1.0.0 ließen sich mit 1.0.1 zurückübersetzen,
  ebenso 790 Werte zu einer Mapping-Datei aus 1.0.2 mit 1.0.3 und 5.840 Werte zu einer aus 1.0.3 mit 1.1.0, jeweils
  mit identischem Ergebnis. Umgekehrt liest 1.0.3 auch Mapping-Dateien aus 1.1.0. Versionen vor 1.0.3 lehnen eine
  Mapping-Datei ab, die mit `--collision-policy by-id` entstanden ist, weil sie die Regel nicht kennen.
- Echtes Dokument: ein veröffentlichter Jahresabschluss mit Lagebericht und Bestätigungsvermerk (43 Seiten, Bilanz,
  Gewinn- und Verlustrechnung, Anlagenspiegel, 1.260 erkannte Zahlen). Ergebnis „eingeschränkt“ wegen zweier Bilder
  (Logo und Siegel, beide ohne Zahlen). 790 Zahlen maskiert, alle 790 zeichengenau zurückübersetzt, an keiner
  maskierten Stelle steht noch die Originalziffernfolge. 140 kurze Zahlen (vor allem Nullen und einstellige Werte in
  Tabellen) hatten keinen freien Ersatzwert und blieben nach ausdrücklicher Freigabe unmaskiert. Dieser Test deckte
  in 1.0.1 eine extrem langsame Erkennung auf (Abschnitt 21). Mit 1.0.3 und `--collision-policy by-id` sind es nur
  noch 99 Nullen; 812 Zahlen werden maskiert.
- Echtes Dokument: ein veröffentlichter Geschäftsbericht mit Konzernabschluss und Nachhaltigkeitserklärung nach ESRS
  (374 Seiten, 14,6 MB, Eigentümerrechte untersagen Änderungen). 10.072 Zahlen erkannt, davon 100 auf der Prüfliste
  (1.0.2: 1.428). Aufruf mit `--allow-restricted --collision-policy by-id --unclear mask`: 5.840 Zahlen maskiert.
  Alle 5.840 wurden über die Fundstellen-ID zurückübersetzt und an ihrer Position mit dem Original verglichen: jeder
  Wert stimmt, an keiner maskierten Stelle steht noch die Originalziffernfolge. Rund 2.100 Ersatzwerte (je nach
  Zufallsziehung, in zwei Läufen 2.115 und 2.119) gleichen einer unmaskierten Zahl, meist einer Seitenzahl, und sind
  nur über die ID eindeutig. 128 Nullen fanden keinen Ersatzwert und blieben nach ausdrücklicher Freigabe stehen.
  Ergebnis „eingeschränkt“ wegen Bildern auf 23 Seiten, alle anderen Prüfungen bestanden, auch mit
  `verify --original`. `qpdf --check` fehlerfrei. Der Test deckte vier Probleme auf, die 1.0.3 behebt (Abschnitt 21).
- Fenster: Derselbe Bericht lief mit 1.1.0 auch vollständig durch das Fenster, mit denselben Anzahlen (5.840
  maskiert, 128 Nullen freigegeben) und denselben Gegenprüfungen ohne Befund. Die Oberfläche stand dabei nie länger als
  0,8 Sekunden still. Außerdem wurde der Weg vom Öffnen bis zum maskierten PDF einmal nur mit der Tastatur und mit
  den echten Dialogen durchgespielt.

## 18. Grenzen

**Was erkennbar bleibt**

- Stellenzahl, Vorzeichen, Format und Einheit jeder Zahl, im Standardmodus auch, welche Werte gleich sind.
- Größenordnungen, Spannen („zwischen 50 und 53 Mio. €“ kann zu „zwischen 37 und 27 Mio. €“ werden), Summen und
  Verhältnisse stimmen nicht mehr. Wer das maskierte PDF auswertet, darf aus den Zahlen keine Schlüsse ziehen.
- Diagramme: Beschriftungen werden maskiert, Balkenhöhen, Kurven und Flächen behalten ihre Proportionen.
- Text, Namen, Orte, Vertragspartner und ausgeschriebene Zahlen („zwölf Millionen“) bleiben unverändert.
- Bilder werden nicht geprüft. Zahlen in Bildern, eingebetteten Grafiken oder Bild-Metadaten bleiben erhalten,
  sofern nicht `--remove-images` gesetzt ist.

**Was nicht unterstützt wird**

- Scans und Bildseiten (keine OCR), PDFs mit Öffnungspasswort, XFA-Formulare. PDFs mit eingeschränkten
  Eigentümerrechten nur nach ausdrücklicher Bestätigung (Abschnitt 11).
- Zahlen, die als Vektorgrafik gezeichnet sind, und Ziffern in Füllmustern, Masken oder Type-3-Zeichnungen.
- Schriften ohne lesbare Textzuordnung (nur entfernbar, nicht ersetzbar).

**Was verloren geht**

- Formularfelder und Kommentare werden in die Seite übernommen, Links, Lesezeichen, Seitenbeschriftungen,
  Signaturen und Barrierefreiheitsinformationen entfallen, ausgeblendete Ebenen werden sichtbar.

**Darstellung**

- Bei Schriften mit unterschiedlich breiten Ziffern wird die neue Zahl auf die Breite der alten gesetzt und kann
  minimal gestaucht oder gedehnt wirken.
- Fehlen einer eingebetteten Schrift Ziffern und ist dieselbe Schrift nicht auf dem Rechner installiert, steht die
  Zahl in einer Standardschrift (Abschnitt 11). Inhalt und Textauszug stimmen, nur das Aussehen weicht ab.
- Schriftsammlungen (`.ttc`) werden nicht gelesen. Liegt eine Schrift nur so vor, hilft eine einzelne `.ttf`- oder
  `.otf`-Datei derselben Schrift in einem Ordner, der mit `--font-dir` angegeben wird.
- Hoch- und tiefgestellte Ziffern werden nach Größe und Lage erkannt; sehr ungewöhnliche Satzarten können auf der
  Prüfliste landen. Tiefgestellt zählt eine Ziffer nur direkt nach einem Buchstaben („CO₂“).
- Verweise in Tabellenspalten erkennt PDF Masker nur, wenn die Spalte eine eindeutige Überschrift hat („Seite“,
  „Anhang“, „Erläuterung“, „Tz.“) und die Zelle eine kleine Zahl enthält. Andere Formen wie „3 / 18“ werden wie Werte
  maskiert. Das ist sicher, aber die Verweise im maskierten PDF stimmen dann nicht mehr.
- In langen Berichten bleiben Nullen oft ohne freien Ersatzwert, mit `strict` und `relaxed` auch einstellige Werte
  (Abschnitt 8). Werden sie freigegeben, sind diese echten Werte im maskierten PDF sichtbar. Im Testbericht mit
  374 Seiten waren es mit `by-id` 128 Nullen.

**Rückübersetzung**

- Werte, die ein Werkzeug aus Ersatzwerten berechnet, rundet oder umrechnet, lassen sich nicht zurückübersetzen.
- Bei sehr kurzen Zahlen und `--collision-policy relaxed` können Werte mehrdeutig sein. Sie werden dann gemeldet,
  nicht geraten.
- Mit `--collision-policy by-id` sind viele Ersatzwerte nur über die Fundstellen-ID eindeutig (im Testbericht rund 2.100
  von 5.840). Ein Extraktionsergebnis ohne `finding_id` lässt sich dann nur teilweise zurückübersetzen.

**Sicherheit**

- Python kann Speicherinhalte nicht zuverlässig löschen. Passwort, Schlüssel und Originalwerte bleiben bis zum
  Programmende im Arbeitsspeicher und könnten bei einem Absturz in einem Speicherabbild landen.
- Wer Zugriff auf deinen Rechner und dein Benutzerkonto hat, kann während der Eingabe mitlesen. Gegen kompromittierte
  Rechner schützt kein Programm.
- Ein gutes Passwort ist die einzige Hürde für jemanden, der die Mapping-Datei besitzt.
- `--allow-restricted` und die Bestätigung im Terminal prüfen nicht, ob du ein PDF wirklich bearbeiten darfst. Diese
  Entscheidung liegt bei dir; PDF Masker hält sie im Audit-Log fest.

**Fenster**

- Ausprobiert unter Linux bei 100, 150 und 200 % Skalierung, in einer nachgebildeten Windows-Umgebung (Wine 9.0) bei 100
  und 150 % und unter Windows Server 2025 bei 100 %. Auf dem Mac können Schriften, Abstände und Dateiauswahl anders
  aussehen.
- Alles lässt sich mit der Tastatur bedienen, Bildschirmleseprogramme erkennen Tk-Fenster aber kaum. Dafür ist die
  Kommandozeile die bessere Wahl.
- Solange es offen ist, bleiben das Original und eingegebene Passwörter im Arbeitsspeicher. Schließ es nach der Arbeit.
- Dateien lassen sich nicht ins offene Fenster ziehen. Ein dunkles Farbschema gibt es nicht.

**Leistung**

Gemessen mit 1.1.0 auf einer Linux-VM mit 2 Prozessorkernen, die Kommandozeile mit Python 3.13, das Fenster mit 3.12:

| Dokument | Dauer | Arbeitsspeicher (Spitze) |
|---|---|---|
| Beispielbericht, 5 Seiten, 109 Zahlen; `mask` mit Programmstart und Verschlüsselung | 2 s | 340 MB |
| Geschäftsbericht aus LibreOffice, 100 Seiten, 2.300 Zahlen; ohne Verschlüsselung | 9 s | 190 MB |
| dichte Tabellen, 100 Seiten, 20.000 verschiedene Zahlen; mit Verschlüsselung | 96 s | 660 MB |
| veröffentlichter Jahresabschluss, 43 Seiten, 1.260 Zahlen; `mask` mit Programmstart und Verschlüsselung | 13 s | 450 MB |
| veröffentlichter Geschäftsbericht, 374 Seiten, 14,6 MB, 10.072 Zahlen; `scan` | 59 s | 1,15 GB |
| derselbe Bericht; `mask --collision-policy by-id` mit Programmstart und Verschlüsselung | 170 s | 1,9 GB |
| derselbe Bericht im Fenster; lesen, Ersatzwerte vergeben, maskieren | 63 s, 2 s, 114 s | 1,9 GB, dazu 190 MB für das Fenster |
| derselbe Bericht; `verify --original` | 45 s | 350 MB |

Der Arbeitsspeicher wächst mit der Seitenzahl: Beim Maskieren hält PDF Masker das Dokument mehrfach im Speicher
(Arbeitskopie, Vergleichsfassung, Bildvergleich). Für den Bericht mit 374 Seiten waren das knapp 1,9 GB. Für noch
längere Dokumente braucht der Rechner entsprechend mehr, oder das PDF wird vorher geteilt.

Die Schlüsselableitung mit Argon2id dauert je Vorgang etwa 0,7 Sekunden. `verify` braucht für den Beispielbericht
knapp eine Sekunde.

## 19. Datenschutz und Geschäftsgeheimnisse

Dieser Abschnitt ordnet ein, was PDF Masker leistet. Er ist keine Rechtsberatung. Kläre den Einsatz im Unternehmen
mit Datenschutz, Informationssicherheit und Rechtsabteilung.

**Pseudonymisierung.** PDF Masker ersetzt Zahlen durch Ersatzwerte; nur wer Mapping-Datei und Passwort hat, kommt an
die Originale. Das entspricht dem Prinzip der Pseudonymisierung. Zwei Punkte sind dabei wichtig:

- Maskiert werden nur Zahlen. Namen, Anschriften und anderer Text bleiben lesbar. Personenbezogene Daten im Text
  werden also nicht pseudonymisiert, für sie gilt die DSGVO unverändert.
- Nach den Leitlinien 01/2025 des Europäischen Datenschutzausschusses bleiben pseudonymisierte Daten personenbezogene
  Daten, solange jemand sie mit Zusatzwissen einer Person zuordnen kann. Für den Empfänger ohne Zusatzwissen können
  sie nach dem Urteil des EuGH vom 4. September 2025 (C-413/23 P) im Einzelfall anonym sein. Für dein Unternehmen,
  das die Mapping-Datei besitzt, bleiben sie es nicht.

**Geschäftsgeheimnisse.** Die meisten maskierten Zahlen sind Geschäftszahlen, keine personenbezogenen Daten. Für sie
ist eher das Geschäftsgeheimnisgesetz maßgeblich. Geschützt sind Informationen danach nur, wenn sie Gegenstand
angemessener Geheimhaltungsmaßnahmen sind (§ 2 Nr. 1 lit. b GeschGehG). Üblich ist ein Bündel aus technischen,
organisatorischen und vertraglichen Maßnahmen, das der Inhaber im Streitfall nachweisen muss.

**Was PDF Masker beiträgt (technisch):** echte Redaktion statt Überdecken, verschlüsselte Zuordnung, keine
Netzwerkverbindungen, Fail-Closed-Prüfung, Audit-Log ohne Originalwerte als Nachweis.

**Was das Unternehmen ergänzen sollte (organisatorisch und vertraglich):**

- eine Regel, welche Dokumente an welche KI-Dienste gehen dürfen, und wer das freigibt,
- einen Vertrag mit dem KI-Anbieter: keine Nutzung zum Training, Speicherort, Löschfristen; bei personenbezogenen
  Daten im Text zusätzlich ein Auftragsverarbeitungsvertrag,
- eine Sichtprüfung jedes maskierten PDFs vor der Weitergabe, am besten nach dem Vier-Augen-Prinzip,
- eine geregelte Verwahrung von Passwort und Mapping-Datei: Wer kennt das Passwort, wo liegt die Datei, wann wird
  sie gelöscht,
- die Aufbewahrung der Audit-Logs und Sicherheitsberichte,
- Schulung der Personen, die PDF Masker bedienen.

## 20. Lizenzen der verwendeten Bibliotheken

| Paket | Lizenz |
|---|---|
| PyMuPDF 2.2 (mit MuPDF 1.28) | GNU AGPL 3.0 oder kommerzielle Lizenz von Artifex |
| cryptography 51.0.1 | Apache 2.0 oder BSD |
| cffi 2.1.1 | MIT-0 |
| pycparser 3.12 | BSD-3-Clause |
| pytest 9.2.0 (nur Tests) | MIT |

Die Bibliotheken liegen nicht in diesem Repository, sie kommen bei der Einrichtung von PyPI. PyMuPDF darf nur zu den
Bedingungen der AGPL oder mit einer kommerziellen Lizenz von Artifex verwendet werden. Das ist vor allem wichtig, wenn ein
Programm damit weitergegeben oder als Netzwerkdienst betrieben wird. Für einen Einsatz im Unternehmen gehört diese Frage
vorab in die Rechtsabteilung.

PDF Masker selbst: © 2026 Dominik-Kay Hantusch. Alle Rechte vorbehalten. Nutzen, verändern und weitergeben nur mit
meiner schriftlichen Zustimmung.

## 21. Versionen

Was sich von Version zu Version geändert hat, steht im [CHANGELOG](../CHANGELOG.md).
