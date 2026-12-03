# Lagermeldungen – Changelog

> **Multi-Standort-Testversion** (seit 18.09.2026): ein Repo für alle Standorte, Standort wird pro Gerät gewählt (keine Zugriffskontrolle). Funktionsstand wie unten beschrieben; Empfänger, Werk und Lagerort kommen aus `data/standorte.xlsx`.

Gilt für alle Standort-Apps (106, 812, 872, 120, 823). Die Versionsnummer steht oben im Header der App.

## 1.4.7 – 03.12.2026
- **Neu (nur Standort 106):** Im **Lagerplatz-Check** lassen sich Artikel jetzt auch **per Scan abhaken**.
  - **„📷 Artikel per Kamera abhaken“:** Die Kamera bleibt offen und erkennt auch mehrere Barcodes gleichzeitig. Jeder Artikel, der auf dem Platz stehen soll, wird automatisch abgehakt.
  - Alternativ einzeln scannen oder Artikelnummer bzw. EAN eintippen.
  - Steht ein gescannter Artikel laut System **nicht auf diesem Platz**, gibt es eine rote Meldung mit Vibration. Er wird unten mit seinem Lagerplatz laut System aufgelistet.

## 1.4.6 – 03.12.2026
- **Neu (nur Standort 106):** Kachel **„Lagerplatz-Check“** als Gegencheck je Lagerplatz.
  - Lagerplatz wählen, eingeben oder scannen. Angezeigt werden alle Artikel, die laut System auf diesem Platz stehen.
  - Ist der Platz für einen Artikel nur **Referenzlagerplatz**, ist die Zeile rot markiert und der Hauptlagerplatz wird genannt.
  - Jeder Artikel lässt sich per **Checkbox abhaken**, oben steht „x von N abgehakt“.
  - Es wird nichts gesendet. Die Häkchen bleiben pro Lagerplatz auf dem Tablet gespeichert und lassen sich zurücksetzen.
- Die anderen Standorte bekommen nur die neue Versionsnummer, damit alle Apps auf demselben Stand bleiben.

## 1.4.5 – 20.11.2026
- **Neue Artikelliste:** Die Artikelliste stammt jetzt aus dem aktuellen SAP-Materialstamm (MARA, Stand 20.11.2026) und umfasst rund **94.600 Artikel** statt bisher 153.000. Alte und nicht mehr geführte Artikel sind entfallen.
  - Artikel, die an einem Standort laut Lagerplatzliste noch auf einem Lagerplatz stehen, bleiben trotzdem in der Liste.
  - Alle bisher bekannten EANs wurden übernommen, auch mehrere EANs je Artikel. Rund 61.900 Artikel haben mindestens eine EAN.

## 1.4.4 – 16.11.2026
- **Behoben:** In der **Lagerplatz-Erfassung (Kamera)** kamen Artikel, für die im System noch **kein Lagerplatz** hinterlegt war („Ohne Referenz“), nicht in die zweite Excel-Datei (SAP-Massenänderung). Jetzt sind sie dort mit dem erfassten Lagerplatz als neuem Hauptlagerplatz enthalten.
  - Der Hinweis auf der Seite und die Mail nennen, wie viele dieser Artikel bisher keinen Lagerplatz hatten.
  - Unbekannte Codes, Referenzlagerplätze und auf mehreren Plätzen erfasste Artikel bleiben wie bisher draußen.

## 1.4.3 – 16.11.2026
- **Neu:** Bereits gesendete Meldungen haben jetzt auf der Startseite einen Knopf **„Nochmal senden“**. Nach einer Rückfrage wird die Meldung noch einmal verschickt, und zwar an die aktuell hinterlegten Empfänger. Das hilft z.B., wenn eine Mail an eine falsche oder alte Adresse gegangen ist.
- **823 Oberhausen:** Die zentrale Mailadresse ist jetzt richtig `vtioberhausen@wego-vti.de` (vorher fälschlich `oberhausen@wego-vti.de`). Verschrottungen gehen weiter an Christian Feld und Magdalen Jeblonski.

## 1.4.2 – 16.11.2026
- **Behoben:** Auf **iPhone und iPad (Safari)** stand bisher „wird auf diesem Gerät/Browser nicht unterstützt“, und Scannen per Kamera war nicht möglich. Jetzt funktionieren dort der Scan-Knopf in allen Formularen und die Lagerplatz-Erfassung per Kamera.
  - Dafür ist eine eigene Barcode-Erkennung in die App eingebaut. Sie springt nur ein, wenn der Browser selbst keine mitbringt. Auf den Android-Tablets ändert sich nichts.
  - Die Erkennung läuft komplett in der App, auch offline. Es wird nichts aus dem Internet nachgeladen.

## 1.4.1 – 13.11.2026
- **Neu:** Ein Artikel kann jetzt **mehrere EAN-Codes** haben, zum Beispiel für unterschiedliche Verpackungseinheiten. **Alle gelten:** Jeder davon findet den Artikel in der Suche, beim Scannen und in der Lagerplatz-Erfassung.
  - Rund 6.550 Artikel haben dadurch zusätzliche EANs bekommen, bis zu 4 je Artikel.
  - Die Suche zeigt im Treffer die EAN, die gepasst hat. Die Lagerplatz-Erfassung merkt sich die tatsächlich gescannte EAN.

## 1.4.0 – 13.11.2026
- **Neu:** In der Lagerplatz-Erfassung werden **mehrere Lagerplätze gesammelt** und am Schluss in **einer Mail** gesendet. Bisher ging pro Lagerplatz eine eigene Mail raus.
  - Nach jedem Platz auf **„Lagerplatz abschließen – nächsten erfassen"** tippen. Erst **„Alles senden"** verschickt alles zusammen.
  - Abgeschlossene Lagerplätze stehen oben in einer Liste. Man kann sie dort nachträglich bearbeiten oder wieder entfernen.
  - Der Zwischenstand wird automatisch auf dem Tablet gespeichert. Wird die App geschlossen, geht die Erfassung beim nächsten Öffnen weiter. Auf der Startseite steht sie solange als „In Arbeit".
  - Die Mail enthält einen Bericht mit allen Lagerplätzen und eine gemeinsame SAP-Massenänderungs-Datei.
  - Wurde ein Artikel in derselben Erfassung auf **mehreren Lagerplätzen** gefunden, kommt er nicht in die SAP-Datei. Er steht in der Mail unter „Bitte klären", weil ein Artikel nur einen Hauptlagerplatz haben kann.

## 1.3.2 – 12.11.2026
- **Neu:** Warnung in der Lagerplatz-Erfassung, wenn der gescannte Lagerplatz für einen Artikel bereits als **Referenzlagerplatz** eingetragen ist.
  - Im Kamerabild wird der Rahmen rot, das Tablet vibriert länger, und oben steht dauerhaft ein Hinweis mit der Artikelnummer.
  - In der Liste ist der Artikel rot markiert und der Hauptlagerplatz laut System wird angezeigt.
  - Diese Artikel kommen nicht in die SAP-Massenänderung, weil sich damit nur Hauptlagerplätze ändern lassen. Im Mailtext stehen sie als „ACHTUNG".

## 1.3.1 – 12.11.2026
- **Neu:** Die Mail der Lagerplatz-Erfassung hat einen **zweiten Excel-Anhang im Format der Massenänderung** (MATNR, WERKS, LGORT, LGPBE). Er enthält nur Artikel, die laut System auf einem anderen Platz stehen. Der erfasste Lagerplatz wird dort als neuer Hauptlagerplatz eingetragen.
- Vor dem Senden zeigt die App, wie viele Artikel in diese Datei kommen.

## 1.3.0 – 12.11.2026
- **Neu: Lagerplatz-Erfassung (Kamera).**
  - Ablauf: Lagerplatz wählen, Kamera über die Ware halten. Alle sichtbaren Barcodes (EAN oder Artikelnummer) werden gleichzeitig erfasst.
  - Erfasst wird, welche Artikel auf dem Platz stehen, nicht die Menge.
  - Jeder Artikel wird mit dem System abgeglichen: „passt", „abweichend", „ohne Referenz" oder „unbekannter Code".
  - Lagerplatz-Etiketten im Bild werden ignoriert. Gehören mehrere Artikel zu einer EAN, kann man den richtigen auswählen. Artikel lassen sich von Hand ergänzen.
  - Versand als Excel an die Standort-Mailadresse.

## 1.2.0 – 12.11.2026
- **Neu:** Rund 98.700 Artikel haben jetzt ihren **EAN-Code** hinterlegt.
  - **Suche:** Ab 6 Ziffern wird auch die EAN durchsucht. Der Treffer zeigt dann „· EAN …" an.
  - **Scan:** Ein gescannter EAN wird direkt in die passende Artikelnummer umgesetzt und die Bezeichnung automatisch eingetragen. Das gilt in allen Formularen, auch in der Massen-Lagerplatzkorrektur.

## 1.1.0 – 04.11.2026
- **Geändert:** Bei der Verschrottung ist **mindestens ein Foto Pflicht**. Ein Hinweistext erklärt das. Ohne Foto lässt sich die Meldung nicht senden.

## 1.0.0 – 08.09.2026
- WEGO-VTI-Logo und Versionsnummer im Header.
- **Volltextsuche:** Mehrere Suchbegriffe werden kombiniert, die Reihenfolge ist egal. „schraube m8" findet zum Beispiel „Sechskantschraube M8x40".
- Unterscheidung zwischen Haupt- und Referenzlagerplatz bei der Lagerplatzänderung.
- Der aktuelle Lagerplatz laut System wird auch bei Lagerplatzänderung, Verschrottung und Fehlbestand angezeigt. Mehrere Lagerplätze je Artikel werden unterstützt, der Hauptlagerplatz ist markiert.

## Aufbauphase – August/September 2026
- 17.08.: Erste Version mit Lagerplatzänderung und Verschrottung. Die echte Artikelliste mit rund 153.000 Artikeln ist eingespielt. Meldungen werden automatisch per Mail verschickt.
- 17.08.: Jede Meldung wird einzeln und sofort versendet. Verschrottung kommt als PDF mit Foto.
- 20.08.: **Neu:** Massen-Lagerplatzkorrektur zur Inventurvorbereitung, inzwischen im SAP-Upload-Format.
- 21.08.: „Gemeldet von" ist Pflicht und wird aus der Mitarbeiterliste gewählt statt frei eingetippt.
- 28.08.: **Neu:** Fehlbestand melden. Bei Verschrottung sind bis zu 4 Fotos möglich.
- 02.09.: Fehler behoben, durch den bei manchen Artikeln die Beschreibung in der Artikelnummer stand.
- 23.09.: Fehler behoben, durch den Fehlbestandsmeldungen nicht per Mail ankamen.

## Standorte
| Standort | Online seit |
|---|---|
| 106 | 17.08.2026 |
| 812 | 02.09.2026 |
| 872 | 18.09.2026 |
| 120 Westerkappeln | 04.11.2026 |
| 823 Oberhausen | 16.11.2026 |

Seitdem werden Listen laufend aktualisiert, zum Beispiel Mitarbeiter (106: 15 neue Kollegen am 11.09.) und Lagerplätze (106: Abgleich mit der Gesamtliste am 11.11.).
