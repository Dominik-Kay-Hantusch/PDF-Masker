# PDF Masker

**Wie lässt ein Team KI mit vertraulichen Finanzberichten arbeiten, ohne die echten Zahlen herauszugeben?**

![Fenster von PDF Masker: links die Liste der gefundenen Zahlen, rechts die Berichtsseite mit den markierten Zahlen](docs/fenster.png)

## Auf einen Blick
**Beispielbericht: 109 Zahlen erkannt → 72 maskiert, 37 bewusst behalten → 72 von 72 richtig zurückübersetzt**

- **Für die Fachabteilung:** Doppelklick, durchsehen, speichern. Ohne Konsole und ohne Befehle.
- **Für den Datenschutz:** ein Prüfbericht je Dokument, ein Protokoll ohne Inhalte, offen benannte Grenzen.
- **Für die IT:** läuft lokal und ohne Netzwerkverbindung, feste Paketversionen mit Prüfsummen, 678 automatisierte Tests.

> Unabhängiges Portfolio-Projekt und Machbarkeitsnachweis, kein freigegebenes Produkt. Der Beispielbericht ist erfunden.
>
> Der Code liegt in einem privaten Repository, im Gespräch zeige ich ihn gern.
>
> Mit KI-Unterstützung umgesetzt, Anforderungen, Design, Methodik und Entscheidungen von mir.

## Worum es geht
Am Anfang stand eine Frage zu meinem [Auslands-Metadaten-Prüfer](https://github.com/Dominik-Kay-Hantusch/Auslands-Metadaten-Pruefer): Wie müsste er aussehen, damit eine andere Abteilung mit anderen Aufgaben etwas davon hat? Dabei bin ich direkt auf eine Hürde gestoßen, die mit dem Fachgebiet nichts zu tun hat. Sobald KI mit internen Dokumenten arbeiten soll, geht es zuerst um Datensicherheit. Also habe ich das Konzept umgedacht und bei dieser Hürde angefangen, so allgemein, dass es für möglichst viele Arten von Dokumenten passt.

Oft endet das mit einem Verbot. Der Bedarf bleibt trotzdem: 29 Prozent der Beschäftigten, die beruflich KI nutzen, arbeiten dabei mit Werkzeugen, die ihr Betrieb nicht bereitstellt ([IW-Kurzbericht 63/2026](https://www.iwkoeln.de/studien/barbara-engels-andrea-hammermann-schatten-ki-beschaeftigte-sind-schneller-als-ihre-betriebe.html)). Die Studie rät Unternehmen zu Kompetenzaufbau, datenschutzkonformen Werkzeugen und klaren Regeln. An allen drei Punkten setzt auch dieses Projekt an: mit einem [Plan für die Einführung](docs/EINFUEHRUNG.md), einem Programm, das lokal läuft, und [drei Absprachen](docs/EINFUEHRUNG.md#drei-absprachen-zum-schluss) fürs Team.

Das Prinzip: Jede vertrauliche Zahl bekommt ein Double, gleich lang, gleich geschrieben und am selben Platz im Dokument. Die KI arbeitet nur mit den Doubles. Im eigenen Haus werden sie wieder gegen die echten Zahlen getauscht.

## Der Weg in vier Schritten
| Schritt | Was passiert | Das verlässt das Haus |
| --- | --- | --- |
| **1. Durchsehen** | PDF Masker markiert alle Zahlen und schlägt vor, welche ersetzt werden. Bei unklaren Zahlen fragt es nach. | nichts |
| **2. Maskieren** | Jede vertrauliche Zahl wird durch eine zufällige mit gleicher Form ersetzt, das Ergebnis automatisch geprüft. Welches Double zu welcher Zahl gehört, steht verschlüsselt in einer eigenen Datei, der Mapping-Datei. | nichts |
| **3. KI arbeiten lassen** | Der KI-Dienst liest das maskierte PDF und liefert eine Tabelle. | nur das maskierte PDF |
| **4. Zurückübersetzen** | Mit Mapping-Datei und Passwort werden aus den Doubles wieder die echten Zahlen. | nichts |

![Fenster nach dem Maskieren: links der Prüfbericht mit dem Ergebnis „bestanden“, rechts dieselbe Berichtsseite mit anderen Zahlen](docs/ergebnis.png)

Dieselbe Seite wie oben, jetzt maskiert: Aus 48.316.275 € Umsatz sind überall im Dokument 60.232.611 € geworden. Jahre, Seitenzahlen und Paragraphen bleiben stehen, damit der Bericht verständlich bleibt.

| Aus dem Bericht | Das liefert die KI | Nach dem Zurückübersetzen |
| --- | --- | --- |
| Umsatzerlöse 2024 | 60.232.611 € | 48.316.275 € |
| EBIT-Marge 2024 | 9,12 % | 9,83 % |
| Auftragseingang zum 31.12.2024 | 29,6 Mio. € | 51,7 Mio. € |

Alle Dateien dieses Durchlaufs liegen im Ordner [beispiel](beispiel): Original, maskiertes PDF, Antwort der KI und Ergebnis mit den echten Zahlen. Die beiden Tabellen sind mit Komma statt Semikolon getrennt, damit GitHub sie anzeigt. Nur die Mapping-Datei fehlt, und das mit Absicht.

## So kommt es im Team an
- **Fenster statt Konsole:** Wer noch nie einen Befehl eingetippt hat, sieht hier den Bericht, sieht jede Ersetzung und kann jede Entscheidung zurücknehmen. Das nimmt Berührungsängste.
- **[Kurzanleitung](docs/KURZANLEITUNG.md):** vier Schritte, eine Vorlage für die Anfrage an die KI und Hilfe, wenn etwas hakt.
- **[Einführung in 30 Minuten](docs/EINFUEHRUNG.md):** vormachen, selbst machen, drei Absprachen treffen.
- **Übungsbericht:** Mit dem erfundenen [Geschäftsbericht](beispiel/geschaeftsbericht_2024.pdf) lässt sich alles gefahrlos ausprobieren, auch der Schritt zur KI.

## Wo der Schlüssel liegt
Zurück zu den echten Zahlen führt nur die Mapping-Datei zusammen mit dem Passwort. Im Unternehmen würde ich sie deshalb getrennt von den Dokumenten aufbewahren:

- in einem besonders geschützten Ordner im Intranet, ohne Verbindung ins Internet, oder
- auf einem Stick, der nur zum Maskieren und Zurückübersetzen eingesteckt wird. Er lässt sich beim Speichern direkt als Ziel wählen.

Neben der Sicherheit geht es dabei um Unabhängigkeit: Wichtige Abläufe sollten weiterlaufen, wenn ein externer Dienst ausfällt. Am 14. Dezember 2026 waren zum Beispiel Teams, SharePoint und OneDrive in Westeuropa gestört ([TechCrunch](https://techcrunch.com/2026/12/14/microsoft-is-investigating-a-new-outage-affecting-microsoft-365-services-including-teams/)). Maskieren, Prüfen und Zurückübersetzen brauchen keinen externen Dienst. Fällt der KI-Dienst selbst aus, kann das maskierte PDF an einen anderen gehen.

## Was geprüft ist
| Prüfung | Ergebnis |
| --- | --- |
| Automatisierte Tests | 678, sie laufen bei jeder Änderung unter Linux und Windows |
| Beispielbericht, von einem KI-Modell mit der Vorlage aus der Kurzanleitung ausgelesen | 65 von 65 gelieferten Werten richtig zurückübersetzt |
| Veröffentlichter Geschäftsbericht, 374 Seiten, Rückweg über die Fundstellenliste | 5.840 von 5.840 maskierten Zahlen richtig zurückübersetzt. 128 Nullen blieben nach Rückfrage sichtbar, weil kein Double mehr frei war. |
| Einführung im Team | noch nicht erprobt |

Einzelheiten stehen in der [ausführlichen Anleitung](docs/ANLEITUNG.md#17-tests).

## Grenzen
- **Pseudonymisiert, nicht anonym:** Namen, Orte und der übrige Text bleiben lesbar, ebenso Stellenzahl und Vorzeichen der Zahlen und die Balken in Diagrammen.
- **Lesen, nicht rechnen:** Summen, Vergleiche und Trends stimmen mit den Doubles nicht. Die KI soll Werte auslesen und ordnen, nicht deuten.
- **Nur echter Text:** Scans lehnt das Programm ab. Auf Bilder weist es hin, ihre Inhalte prüft es nicht.
- **Kein Beweis:** Der Prüfbericht ersetzt nicht den eigenen Blick auf jede Seite.
- **Nur ein Baustein:** Freigaben, Verträge mit dem KI-Anbieter und Zuständigkeiten regelt das Unternehmen. Dazu gehört auch eine passende Lizenz für die PDF-Bibliothek PyMuPDF (AGPL oder kommerziell).

## Technik
Python, PyMuPDF (echte PDF-Redaktion statt schwarzer Balken), cryptography (AES-256-GCM, Argon2id), Tkinter, pytest. Fenster und Kommandozeile nutzen dieselbe Fachlogik. Wie das Programm aufgebaut ist, steht in der [ausführlichen Anleitung](docs/ANLEITUNG.md#16-architektur-und-erweiterbarkeit).

## Dokumentation
- [Kurzanleitung](docs/KURZANLEITUNG.md): Bedienung in vier Schritten
- [Einführung im Team](docs/EINFUEHRUNG.md): Plan für 30 Minuten, Absprachen, häufige Fragen
- [Ausführliche Anleitung](docs/ANLEITUNG.md): Befehle, Regeln, Sicherheitsprüfung, Architektur, Tests, Datenschutz
- [Änderungen](CHANGELOG.md): was jeder Test mit einem echten Bericht verbessert hat

## Autor und Rechte
© 2026 Dominik-Kay Hantusch. Alle Rechte vorbehalten. Texte, Bilder und Beispieldateien sind zum Ansehen da. Kopieren, verändern oder weiterverwenden nur mit meiner schriftlichen Zustimmung, eine kurze Nachricht genügt als Anfrage.

## In English
PDF Masker lets a team use AI on confidential financial reports without handing over the real figures. It replaces sensitive numbers in a PDF with random ones of the same shape, keeps the encrypted mapping in-house and translates the AI's CSV or JSON output back afterwards. Everything runs locally, in a simple window or on the command line. The source code is private; I am happy to walk you through it. All rights reserved.
