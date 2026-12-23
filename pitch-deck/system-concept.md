# System Concept — Show Me That You Can Solve It

## Die Lösung

A to B wird eine interaktive Website mit zwei Oberflächen: eine für Unternehmen und eine für LKW-Fahrer. Das Ziel sind weniger Leerfahrten. Die Website schließt die Lücken aus der [Initial Situation](initial-situation.md) so:

| Lücke | Lösung auf A to B |
| --- | --- |
| Kein Abgleich mit dem freien Platz im LKW | die Website berechnet die freien Plätze und zeigt nur Paletten, die noch passen |
| Kein sichtbarer Umweg | bei jedem Vorschlag steht der Umweg in Minuten |
| Hohe Hürde für neue Fahrer | auch neue Betriebe können mitmachen, wenn sie die nötige Berechtigung haben |
| Kein Angebot speziell für Österreich | deutsche Texte und Hinweise zu den österreichischen Regeln |

## So findet A to B passende Paletten

Die Website schlägt eine Palette nur vor, wenn alle vier Punkte stimmen:

1. **Route:** Abholort und Zielort liegen auf dem Weg des Fahrers oder nahe daran.
2. **Platz:** Es sind genug Palettenplätze frei.
3. **Gewicht:** Der LKW darf das zusätzliche Gewicht noch laden.
4. **Zeit:** Das Abholdatum passt zur Fahrt.

Beispiel für den Platz: 18 Plätze − 10 geladene Paletten = **8 freie Plätze**. Zwei Paletten aus Amstetten passen also noch hinein. Danach sind 6 Plätze frei.

**Ich baue A to B in Schritten.** Zuerst entsteht ein Prototyp mit Beispielaufträgen aus Markdown-Dateien. Echte Aufträge, Benutzerkonten und Google Maps kommen später dazu. Die Aufteilung steht in den [Constraints](constraints.md).

## Geplante Seiten

Alle Seiten haben dieselbe Kopfzeile und unten Links zu Kontakt und Impressum. Die [Gesamtskizze](../skizzen/layout.png) zeigt, wie die Seiten zusammenhängen.

### Startseite: Firma oder Fahrer?

![Skizze der Startseite mit dem Slogan „Paletten sicher von A nach B“ und zwei Kästen mit Buttons für Unternehmen und Fahrer](./img/startseite.png)

- **Zweck:** Besucher wählen sofort den Bereich, der für sie passt.
- **Inhalt:** der Slogan und zwei Kästen, „Ich möchte etwas verschicken“ und „Ich suche Aufträge“.
- **Navigation:** Die Buttons führen zur Seite *Für Unternehmen* oder *Für Fahrer*.

### Für Unternehmen: Transport einstellen

![Skizze der Seite für Unternehmen mit einem Formular für einen neuen Transport und einer Liste der eigenen Transporte](./img/unternehmen.png)

- **Zweck:** Eine Firma stellt einen Transport ein und behält den Überblick.
- **Inhalt:** ein Formular mit Abholort, Zielort, Paletten, Gewicht und Datum, darunter *Meine Transporte* mit dem Status.
- **Navigation:** Das Logo *A to B* führt zurück zur Startseite. Ein eingestellter Transport erscheint in der fertigen Version auf der Seite *Für Fahrer*.

### Für Fahrer: freien Platz nutzen

![Skizze der Seite für Fahrer mit Start und Ziel, einer Anzeige von 10 belegten und 8 freien Palettenplätzen, zwei Vorschlägen mit den Buttons Mitnehmen und Ablehnen, einem Schalter zum Vorlesen und einem Platz für die Karte](./img/fahrer.png)

- **Zweck:** Ein Fahrer sieht, welche Paletten auf seiner Route noch in den LKW passen, und entscheidet selbst.
- **Inhalt:** Start und Ziel, die Ladefläche mit belegten und freien Plätzen, Vorschläge mit Gewicht und Umweg, ein Schalter zum Vorlesen, später eine Karte.
- **Navigation:** Das Logo führt zurück zur Startseite. Nimmt der Fahrer eine Palette mit, sieht die Firma in der fertigen Version auf der Seite *Für Unternehmen* den Status „Fahrer gefunden“.

### Neue Vorschläge während der Fahrt

Wie bei Uber sollen in der fertigen Version auch unterwegs neue Vorschläge kommen. **Der Fahrer soll dafür nicht aufs Handy schauen müssen.**

1. Vor der Abfahrt fordert die Website den Fahrer auf, eine **Handyhalterung** zu verwenden, und er schaltet *Vorlesen* ein.
2. Unterwegs liest die Website einen neuen Vorschlag vor: „Neue Paletten von Amstetten nach Wien. Zwei Paletten, 600 Kilo, zehn Minuten Umweg.“
3. Der Fahrer antwortet mit seiner Stimme: „Mitnehmen“ oder „Ablehnen“.
4. Antwortet er nicht, bleibt der Vorschlag gespeichert, und er entscheidet in einer Pause.

## Der Weg durch die Website

Beispiel für die fertige Version: Eine Firma in Amstetten möchte zwei Paletten nach Wien schicken.

1. Die Firma öffnet die **Startseite** und klickt auf *Für Unternehmen*.
2. Auf der Seite **Für Unternehmen** füllt sie das Formular aus und klickt auf *Transport einstellen*. Der Status ist „offen“.
3. Ein Fahrer klickt auf der **Startseite** auf *Für Fahrer*. Er gibt Linz als Start und Wien als Ziel ein.
4. Auf der Seite **Für Fahrer** trägt er ein, dass 10 von 18 Plätzen belegt sind. Die Website berechnet 8 freie Plätze.
5. Die Website schlägt ihm die zwei Paletten aus Amstetten vor, mit Gewicht und Umweg.
6. Er klickt auf *Mitnehmen* oder *Ablehnen*. Kommt der Vorschlag erst unterwegs, wird er vorgelesen, und der Fahrer antwortet per Stimme oder in einer Pause.
7. **Ergebnis:** Nimmt er sie mit, sind nur noch 6 Plätze frei. Die Firma sieht „Fahrer gefunden“, und es muss kein zweiter LKW fahren.

## Technologien

| Technologie | Wofür? | Mein Stand |
| --- | --- | --- |
| HTML und CSS | Aufbau und Aussehen | schon verwendet |
| Markdown | Beispielaufträge und Texte | im Unterricht verwendet |
| Git und GitHub | Versionen speichern und veröffentlichen | im Unterricht verwendet |
| Astro | Seiten aus Vorlagen und Markdown erzeugen | muss ich noch lernen |
| JavaScript | freie Plätze berechnen, Vorschläge filtern, Buttons | muss ich noch lernen |
| Sprachausgabe im Browser | Vorschläge vorlesen | muss ich noch lernen |
| Spracherkennung | später: Antwort per Stimme | noch offen |
| Google Maps | später: Route, Umweg in Minuten und Karte | muss ich noch lernen |
| Server und Datenbank | später: echte Aufträge und Benutzerkonten | noch offen |

## Was ich noch lernen oder entscheiden muss

- **Lernen:** Wie zeige ich Aufträge aus Markdown-Dateien mit Astro an?
- **Lernen:** Wie berechne ich mit JavaScript die freien Plätze und filtere passende Paletten?
- **Lernen:** Wie berechne ich später mit Google Maps den Umweg?
- **Entscheiden:** Wie groß darf ein Umweg höchstens sein?
- **Entscheiden:** Wie rechne ich mit Paletten, die nicht die übliche Größe haben?
- **Entscheiden:** Legt die Firma den Preis fest, oder machen die Fahrer Angebote?
- **Entscheiden:** Wie prüft A to B, ob ein Fahrer die nötige Berechtigung hat?
- **Entscheiden:** Welchen Server und welche Datenbank verwende ich später?

Weiter zu den [Constraints](constraints.md).
