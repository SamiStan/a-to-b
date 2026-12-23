# Constraints — Tell Me Your Limitations

## Rechtliche und organisatorische Grenzen

- **Fremde Bilder und Texte**
  - *Regel:* Fotos dürfen nur mit Zustimmung online gestellt werden, auch wenn kein ©-Vermerk dabei ist.
  - *Beleg:* [oesterreich.gv.at: Fotos im Internet](https://www.oesterreich.gv.at/de/themen/onlinesicherheit_internet_und_neue_medien/internet_und_handy___sicher_durch_die_digitale_welt/7/Seite.1720430), [Urheberrechtsgesetz § 18a](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001848&Paragraf=18a) und [§ 74](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001848&Paragraf=74)
  - *Folge:* **Ich verwende nur eigene Bilder, eigene Zeichnungen oder Bilder mit passender Lizenz.** Texte schreibe ich selbst und verlinke die Quellen.
- **Impressum**
  - *Regel:* Auf Websites muss der Medieninhaber angegeben sein. Für kleine Websites genügen Name und Wohnort oder Sitz, gegebenenfalls auch der Unternehmensgegenstand.
  - *Beleg:* [Mediengesetz § 25](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10000719&Paragraf=25), besonders Absatz 5, und die [WKO-Broschüre zum Website-Impressum](https://www.wko.at/oe/internetrecht/das-korrekte-website-impressum.pdf)
  - *Folge:* Die Website bekommt ein Impressum, das von jeder Seite erreichbar ist.
  - *Offen:* Gilt für mein Schulprojekt die kurze Form, und wer wird als Medieninhaber genannt?
- **Datenschutz**
  - *Regel:* Wer personenbezogene Daten verarbeitet, muss die Betroffenen darüber informieren.
  - *Beleg:* [WKO: Informationspflichten nach der DSGVO](https://www.wko.at/datenschutz/eu-dsgvo-informationspflichten). GitHub Pages [speichert außerdem die IP-Adressen der Besucher](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).
  - *Folge:* **Der Prototyp speichert und verschickt keine Eingaben und hat keine Anmeldung.** Die fertige Plattform braucht eine Datenschutzerklärung, besonders weil sie Routen von Fahrern verarbeitet.
  - *Offen:* Wie muss ich auf die Speicherung durch GitHub hinweisen?
- **Regeln für den Gütertransport**
  - *Regel:* Wer gewerbsmäßig Güter transportiert, braucht in Österreich über 3.500 kg höchstzulässigem Gesamtgewicht eine Konzession. Im grenzüberschreitenden Verkehr gilt das schon zwischen 2.500 und 3.500 kg.
  - *Beleg:* Güterbeförderungsgesetz [§ 1](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10007643&Paragraf=1) und [§ 2](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10007643&Paragraf=2), Überblick beim [Land Oberösterreich](https://www.land-oberoesterreich.gv.at/22279.htm)
  - *Folge:* **Nicht jeder Fahrer darf einfach Aufträge annehmen.** Der Prototyp weist auf die Konzession hin, die fertige Plattform muss sie prüfen.
- **Handy am Steuer**
  - *Regel:* Während der Fahrt darf man das Handy nicht bedienen. Erlaubt sind Telefonieren mit Freisprecheinrichtung und ein befestigtes Handy als Navi.
  - *Beleg:* [Kraftfahrgesetz § 102, Absatz 3](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10011384&Paragraf=102)
  - *Folge:* **Die Website fordert Fahrer auf, eine Handyhalterung zu verwenden, und liest neue Vorschläge vor.** Es gibt keinen ablaufenden Countdown. Auf die Buttons tippt der Fahrer nur im Stehen.
  - *Offen:* Eine Halterung allein reicht vermutlich nicht, weil das Gesetz nur die Nutzung als Navi nennt. Ist eine Antwort per Stimme während der Fahrt erlaubt?
- **Transporte vermitteln**
  - *Regel:* „Spediteure einschließlich der Transportagenten“ sind in Österreich ein reglementiertes Gewerbe.
  - *Beleg:* [Gewerbeordnung § 94, Ziffer 63](https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10007517&Paragraf=94)
  - *Folge:* **Der Prototyp vermittelt keine echten Aufträge.**
  - *Offen:* Fällt A to B unter dieses Gewerbe, wenn es später echte Aufträge vermittelt? Das kläre ich vor dem Start bei der WKO oder der Gewerbebehörde.
- **Google Maps**
  - *Regel:* Google Maps braucht einen API-Key und ein Projekt mit Zahlungsdaten. Zum Ausprobieren gibt es einen kostenlosen Demo-Key ohne Zahlungsdaten.
  - *Beleg:* [Google: Usage and Billing](https://developers.google.com/maps/documentation/javascript/usage-and-billing?hl=en), [Google: API Keys](https://developers.google.com/maps/documentation/javascript/get-api-key?hl=en)
  - *Folge:* Karten kommen erst nach dem Prototyp. Ich beginne mit dem Demo-Key. Einen normalen Key schränke ich auf meine Website ein, weil ihn sonst andere verwenden könnten.
  - *Offen:* Wer übernimmt mögliche Kosten, und wie informiere ich Besucher über die Datenübertragung an Google?
- **Hosting auf GitHub Pages**
  - *Regel:* GitHub Pages zeigt nur statische Seiten an. Es ist nicht für Online-Geschäfte gedacht, und die Website darf höchstens 1 GB groß sein.
  - *Beleg:* [What is GitHub Pages?](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
  - *Folge:* Für den Prototyp reicht GitHub Pages. Echte Aufträge und Konten brauchen später einen eigenen Server mit Datenbank.

## Zeit, Wissen und Inhalte

- **Zeit**
  - Ich habe etwa 5 Stunden pro Woche, Unterricht und Zuhause zusammen.
  - Abgabetermin dieser Pitch-Dokumente war Samstag, der 19. Dezember 2026.
  - *Offen:* Die Termine der nächsten Übungen kenne ich noch nicht.
- **Wissen**
  - Mit HTML, CSS, Markdown und Git habe ich schon gearbeitet.
  - Astro, JavaScript, Server und Datenbanken muss ich noch lernen.
  - *Folge:* Der Prototyp verwendet nur einfaches JavaScript, zum Beispiel um freie Plätze zu berechnen.
- **Zugang zu Inhalten**
  - Ich habe keine echten Aufträge von Firmen und ohne Google Maps keine berechneten Umwege.
  - *Folge:* Ich erfinde Beispielaufträge und Umwegzeiten für eine Strecke (Linz–Wien) und kennzeichne sie deutlich als Beispiele.
  - *Offen:* Kann ich eine Firma oder einen Fahrer finden, der den Prototyp testet?
- **Vorgabe der Übung**
  - In Season 1 ist eine Content-Website verlangt, deren Inhalte aus Markdown-Dateien kommen und die wenig Interaktion hat.
  - *Folge:* Die Beispielaufträge liegen im Prototyp als Markdown-Dateien. Die echte Interaktion folgt danach.
  - *Offen:* Passt dieser Weg für die Lehrkraft?

## Umfang der ersten Version

Die erste Version ist ein **Prototyp**: Er sieht aus wie die fertige Website, arbeitet aber nur mit Beispielen.

### First-version essentials

- Startseite mit Auswahl für Unternehmen und Fahrer
- Seite für Unternehmen mit dem Formular als Vorschau, ohne echtes Absenden
- Seite für Fahrer mit der Beispielstrecke Linz–Wien
- Anzeige der Ladefläche mit berechneten freien Plätzen
- Beispielpaletten aus Markdown-Dateien, gefiltert nach Platz und Gewicht
- Buttons *Mitnehmen* und *Ablehnen*, die nur die Anzeige ändern
- Vorlesen eines Beispielvorschlags
- Hinweise auf die Handyhalterung und die Konzession
- Kontakt und Impressum

### Deferred features

- Transporte wirklich einstellen und annehmen
- Benutzerkonten für Firmen und Fahrer
- beliebige Strecken mit Google Maps, berechnetem Umweg und Karte
- neue Vorschläge während einer laufenden Fahrt, mit Antwort per Stimme
- Prüfung der Berechtigung von Fahrern
- Preisberechnung und Bezahlung
- Bewertungen

## Warum diese Aufteilung?

- **Nutzen:** Der freie Platz ist der Kern der Idee. Deshalb ist die Berechnung schon im Prototyp dabei, auch wenn die Aufträge nur Beispiele sind.
- **Zeit und Wissen:** Bei etwa 5 Stunden pro Woche lerne ich zuerst Astro und einfaches JavaScript. Freie Plätze zu berechnen ist damit machbar. Server und Datenbank kommen danach.
- **Recht und Sicherheit:** Echte Aufträge, Konten und Vorschläge während der Fahrt bringen offene Fragen mit. Diese kläre ich, bevor ich sie einbaue.
- **Technik und Kosten:** GitHub Pages kann keine Aufträge speichern, und Google Maps braucht im normalen Betrieb Zahlungsdaten. Deshalb verschiebe ich beides.
