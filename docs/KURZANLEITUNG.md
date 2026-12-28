# Kurzanleitung

[Zurück zur Übersicht](../README.md)

> Gehört zum Programm. Der Code liegt in einem privaten Repository, hier steht die Anleitung als Arbeitsprobe.

Zum Üben liegt dem Programm ein erfundener Bericht bei: `geschaeftsbericht_2024.pdf` im Ordner `samples`. Damit kann nichts schiefgehen.

## 1. Durchsehen
1. `PDF Masker starten.bat` doppelklicken und **PDF öffnen** wählen.
2. Rechts die Seite ansehen. Petrol hinterlegte Zahlen werden ersetzt, unterstrichene bleiben stehen, gelbe brauchen deine Entscheidung.
3. Mit **Maskieren** oder **Behalten** entscheiden, im Zweifel maskieren. **Rückgängig** nimmt den letzten Schritt zurück.
4. **Weiter zum Speichern**.

## 2. Maskieren
1. Speicherorte prüfen. Die Mapping-Datei ist der Schlüssel zurück und bleibt bei dir, am besten auf einem Stick oder in einem geschützten Ordner.
2. Zweimal ein neues Passwort eingeben, mindestens 12 Zeichen. Bewahre es getrennt von der Mapping-Datei auf. Ohne Passwort gibt es keinen Weg zurück.
3. **PDF maskieren**.
4. Jede Seite ansehen und dabei zwischen **Original** und **Maskiert** wechseln.

## 3. KI arbeiten lassen
Gib nur das maskierte PDF an den KI-Dienst, den dein Unternehmen dafür freigegeben hat. Diese Vorlage kannst du kopieren:

```text
Lies aus dem angehängten PDF alle Kennzahlen aus und gib sie als CSV-Tabelle aus.
Trenne die Spalten mit Semikolon: Seite;Bezeichnung;Zeitraum;Wert
Übernimm jede Zahl genau so, wie sie im PDF steht, mit Punkten, Kommas und Einheit.
Rechne nichts aus, runde nichts und lass nichts weg.
```

Speichere die Antwort als Datei, zum Beispiel `ergebnis.csv`.

## 4. Zurückübersetzen
1. Oben **Zurückübersetzen** wählen.
2. Ergebnis und Mapping-Datei auswählen und das Passwort eingeben.
3. **Zurückübersetzen**. Fragt das Programm, ob das Ergebnis zu diesem Dokument gehört, bestätige nur, wenn es wirklich aus diesem PDF stammt.

Die neue Datei enthält wieder die echten Zahlen und ist vertraulich.

## Was darf raus?
| Datei | Weitergeben? |
| --- | --- |
| `…_maskiert.pdf` | ja, nachdem du jede Seite angesehen hast |
| `…_maskiert_fundstellen.csv` | ja, enthält keine echten Zahlen |
| `…_mapping.enc` | **nein** |
| Original-PDF | **nein** |
| `…_original.csv` | **nein** |

## Wenn etwas hakt
| Was du siehst | Was dahintersteckt | Was hilft |
| --- | --- | --- |
| Windows warnt beim ersten Start | Die Datei kommt aus dem Internet. | **Weitere Informationen**, dann **Trotzdem ausführen** |
| „Nicht alle Zahlen sind zuordenbar“ | Die KI hat gerechnet, gerundet oder Zahlen verändert. | Abbrechen und die Anfrage mit der Vorlage wiederholen. |
| „Kein freier Ersatzwert“ | In langen Berichten sind fast alle kurzen Zahlen schon vergeben, etwa als Seitenzahl. | **Regel lockern**. Ist beim Speichern danach **Fundstellenliste (CSV) mitspeichern** angekreuzt, gib diese Liste der KI mit und ergänze die Vorlage: „Füge die Spalte finding_id aus der angehängten Liste hinzu.“ |
| „So nicht maskierbar“ | Die Seite ist gescannt, besteht nur aus Bildern oder enthält unlesbare Zeichen. | Nach dem PDF aus dem Ursprungsprogramm fragen, statt den Ausdruck zu scannen. |
| Passwort vergessen | Es gibt absichtlich kein Zurücksetzen. | Das Original noch einmal maskieren und Schritt 3 wiederholen. |

Alles Weitere steht in der [ausführlichen Anleitung](ANLEITUNG.md).
