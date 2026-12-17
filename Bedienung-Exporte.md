# Exporte

## Export und Teilen

**Auswertung → Export** (am Handy über das **Menü**)

![Auswertung → Export, zum Beispiel die Karte „Monat“ mit den Formaten](bilder/export.jpg)

1. Oben steht die Karte zum **Teilen**. Mit dem Schalter **Teilen statt Herunterladen** öffnet sich das Teilen-Menü deines Geräts (iPhone, iPad, Android, aktuelle Browser), zum Beispiel für Mail, Nachrichten oder „In Dateien sichern“. Ab Werk ist er aus. Am Handy als App vom Home-Bildschirm gilt immer das Teilen-Menü. Am Rechner, auch in der Windows-App, wählst du frei. Hat der Browser kein Teilen-Menü, lädt die App die Dateien herunter.
2. Darunter die Karte **Zeitraum** mit der Wahl von Monat und Jahr, dann je eine Karte für **Monat**, **Homeoffice-Übersicht**, **Kalender (Abwesenheiten)** und **Alle erfassten Tage**.
3. In der Karte **Zeitraum** den Monat und das Jahr wählen. Der Monat gilt für die Karte Monat, das Jahr für Homeoffice-Übersicht und Kalender gemeinsam. Zur Wahl stehen nur Monate und Jahre mit Einträgen. **Aktueller Monat** und **Aktuelles Jahr** springen zurück zum laufenden Monat bzw. Jahr. **Alle erfassten Tage** umfasst immer alle Jahre.
4. Die **Vorschau** zeigt die ersten Zeilen der Datei.
5. Auf das gewünschte Format tippen. Die Datei wird heruntergeladen oder geteilt.

Ohne Einträge zeigt die Seite „Noch keine Einträge“. Die ganze Datenbank gibt es nicht hier, sondern unter **Daten → Sicherung** mit **Sicherung herunterladen** (siehe [Sicherung](Bedienung-Daten-und-Sync#sicherung)). Den Nachweis für deinen Arbeitgeber erstellst du im Reiter **Monatsnachweis** (siehe [Monatsnachweis](#monatsnachweis)).

Schneller geht es auf der Seite **Monat**, Karte **Im Monat**: **Monatsübersicht als PDF** im Kopf der Karte lädt das PDF des Monats, **Monatsnachweis** öffnet den Nachweis desselben Monats.

Einzelne Formate lassen sich abschalten: **Einstellungen → Module und Profile** (PDF, Excel und Word, CSV, Kalender). Abgeschaltete Formate fehlen dann überall.

## Formate

Welches Format wofür:

| Karte | Formate | Wofür |
|---|---|---|
| **Monat** | PDF, Excel, CSV | alle Tage eines Monats mit Homeoffice, Büro und Ist. PDF zum Ausdrucken und Ablegen, Excel und CSV für eine Tabellenkalkulation oder andere Programme. |
| **Homeoffice-Übersicht** | PDF, Excel | die Jahreswerte für die Steuererklärung: Quote, Tage im Homeoffice und im Büro, Stunden, Abwesenheiten (siehe [Homeoffice-Übersicht](#homeoffice-übersicht)). |
| **Kalender (Abwesenheiten)** | .ics für ein Jahr oder alle Jahre, dazu **in Kalender übernehmen** | Erholungsurlaub, Angesparter Urlaub (getrennte Termine), Gleittage, Krank (auch mit Attest), Familientag, Elternzeit, Freizeitausgleich, Sonderurlaub, Kind krank und Dienstbefreiung (ganzer Tag) als ganztägige Termine im Kalender deines Geräts. „Krank im Dienst“ und stundenweise Dienstbefreiung stehen nicht darin. |
| **Alle erfassten Tage** | CSV | alle Tage aller Jahre mit Datum, Art und Stunden, zum Beispiel für eine eigene Auswertung. |
| **Monatsnachweis** | PDF, Word | der Nachweis für deinen Arbeitgeber (eigene Seite, siehe [Monatsnachweis](#monatsnachweis)). Word gibt es nur hier. |
| **Jahresrückblick** | PDF | Knopf **Jahres-PDF** auf **Homeoffice → Jahr** (ohne Homeoffice: **Jahr**), nur mit dem Modul „Export: PDF“; nicht auf der Export-Seite (siehe [Jahresrückblick](Bedienung-Homeoffice-Quote#jahresrückblick)). |

**Dateinamen:** Alle Dateien heißen mit **Zeiterfassung-** vorn, zum Beispiel `Zeiterfassung-Monatsnachweis-2026-11.pdf` (mit Beginn und Ende: `Zeiterfassung-Monatsnachweis-2026-11-mit-Zeiten.pdf`, damit sie die Datei ohne Zeiten nicht überschreibt), `Zeiterfassung-Jahresrueckblick-2026.pdf`, `Zeiterfassung-Homeoffice-Uebersicht-2026.pdf`, `Zeiterfassung-Kalender-2026.ics` und `Zeiterfassung-alle-Tage-2026-12-16.csv`. Am Android-Handy öffnet sich zum Speichern der Dialog des Geräts (siehe [Android](Android#bedienen)).

Andere Formate (Word außer beim Monatsnachweis, ODT, ODS, Markdown, Text, JSON, XML) gibt es als Export nicht mehr. Deine ganze Datenbank sicherst du unter **Daten → Sicherung**.

- **Kappzeit:** Hat ein Tag Kappzeit, haben die Monatsdatei (PDF, Excel), der Monatsnachweis mit Zeiten und die CSV „Alle Tage“ eine Spalte Kappzeit. Die CSV des Monats hat sie immer (leer an Tagen ohne; siehe [Kappzeit](Bedienung-Zeiten-und-Stempeluhr#kappzeit)).
- **Zählt nicht:** Ein älterer Eintrag, der nicht zählt (kein Werktag oder ein Abschnitt mit 0 Std.), steht in PDF, Excel, Word und im Monatsnachweis mit „Zählt nicht: kein Werktag.“ bzw. „Zählt nicht: Elternzeit (0 Std.).“ in der Anmerkung, in der CSV in der Spalte **hinweis**, im Kalender gar nicht. Die Aufforderung „Bitte ändern oder leeren.“ zeigt nur die App.
- **Zeitumstellung:** Reicht die Zeit eines Tages über die Zeitumstellung, steht in der Monatsdatei (PDF, Excel), im Monatsnachweis und in der CSV des Monats (Spalte **hinweis**) der Hinweis „Zeitumstellung“. Dann ergibt Kommen bis Gehen minus Pause eine Stunde mehr oder weniger als die Stunden.
- **Sicher:** CSV- und Excel-Dateien sind gegen Formeln und Steuerzeichen geschützt. Eine Tabellenkalkulation führt darin nichts aus.
- **Zeitformat:** Stunden stehen im Zeitformat deiner Einstellung, „7:30“ oder „7,50“ (siehe [Zeitformat](Bedienung-Einstellungen#zeitformat)).
- **Gedruckt** wird immer schlicht und hell, egal ob die App hell oder dunkel ist.

So sehen die Dateien aus (Beispiel mit Demo-Daten der erfundenen Person Max Mustermann, bei PDF die erste Seite, bei Tabellen das erste Blatt, bei Textdateien die ersten Zeilen). Word ist hier nachgebildet und zeigt den ganzen Inhalt am Stück, ohne Seitenumbruch und Seitenzahl.

### Monat

**PDF:** oben die Kennzahlen des Monats (HO-, Büro- und Ist-Stunden, HO-Quote, Tage im Homeoffice und im Büro; Erholungsurlaub, Angesparter Urlaub (eigene Zahl), Gleittage und Krank nur, wenn es sie im Monat gibt und ihr Modul an ist), darunter jeder Tag mit HO, Büro, Ist, Soll und Hinweis. Freie Tage sind grau.

![Monat als PDF](bilder/export-monatsbericht-pdf.png)

**Excel:** eine Datei mit zwei Blättern. Blatt „Monat“ hat die Kennzahlen, Blatt „Tage“ jeden Tag. Zellen mit Steuerzeichen oder Formeln schützt die App.

![Monat als Excel](bilder/export-monatsbericht-excel.png)

**CSV:** eine Zeile je Tag mit Datum, Wochentag, Feiertag, Arbeitstag, Soll, HO, Büro, Kommen, Gehen, Pause, Art, Notiz, Attest und aufgefüllter Zeit. Die Spalten sind in jedem Monat dieselben, damit sich mehrere Monate untereinander einfügen lassen: **kappzeit** und **hinweis** stehen immer hinter den übrigen Spalten und sind leer, wenn nichts zu sagen ist (Kappzeit, ein alter Eintrag, der nicht zählt, oder Zeit über die Zeitumstellung). Nur mit stundenweiser Dienstbefreiung kommt danach ganz am Ende die Spalte **dienstbefreiung** dazu. Trennzeichen ist das Semikolon.

![Monat als CSV](bilder/export-monat-csv.png)

### Kalender (Abwesenheiten)

**Ein Jahr (.ics):** je Abwesenheit ein ganztägiger Termin mit Art und Datum. Alte Einträge, die nicht zählen, stehen nicht darin. **Alle Jahre** hat denselben Aufbau, nur mit den Abwesenheiten aller Jahre. In den Demo-Daten liegt alles in einem Jahr, darum zeigt das Bild beide. Gibt es im Jahr keine Abwesenheit, steht in der Karte „Keine Abwesenheiten in 2026.“, und nur **ICS alle Jahre** bleibt (wenn ein anderes Jahr Abwesenheiten hat).

![Kalender eines Jahres als .ics](bilder/export-kalender-ics.png)

**Urlaubsplanung (.ics):** unter **Abwesenheit → Urlaub**, Karte **Geplant**, mit **Kalender (.ics)** (siehe [Urlaub](Bedienung-Urlaub#urlaub-planen)). Darin stehen nur die angehakten geplanten Zeiträume, im Beispiel ein Gleittag und drei Tage Urlaub.

![Geplante Zeiträume als .ics](bilder/export-planung-ics.png)

### Alle erfassten Tage

**CSV:** eine Zeile je erfasstem Tag mit Datum, Art, Stunden im Homeoffice und im Büro (als Zeit und in Minuten), Kommen, Gehen, Pause, Notiz, Attest und Konto. Bei Kappzeit kommt nach Pause die Spalte **kappzeit** dazu, bei stundenweiser Dienstbefreiung am Ende **dienstbefreiung** und **dienstbefreiung_minuten**, bei alten Einträgen, die nicht zählen, als letzte **hinweis**. Trennzeichen ist das Semikolon.

![Alle erfassten Tage als CSV](bilder/export-alle-tage-csv.png)

### Jahresrückblick

**PDF:** oben die Jahreswerte als Kacheln (Ist, HO, Büro, Quote, Tage, Erholungsurlaub, Gleittage, Krank, Gleitzeit-Konto), darunter jeder Monat und der Gleitzeit-Verlauf (siehe [Jahresrückblick](Bedienung-Homeoffice-Quote#jahresrückblick)).

![Jahresrückblick als PDF](bilder/export-jahresrueckblick-pdf.png)

## Monatsnachweis

**Auswertung → Monatsnachweis**

![Karte „Monatsnachweis“](bilder/monatsnachweis.jpg)

Hier erstellst du einen Nachweis deiner Stunden für deinen Arbeitgeber, als PDF oder Word (Word gibt es nur hier). Der Nachweis ist ab Werk nur im Profil **Nur Büro** an; in allen anderen Profilen schaltest du das Modul **Monatsnachweis** unter **Einstellungen → Module und Profile** selbst ein. Hast du ihn vor dem 16.12.2026 genutzt und nutzt nicht „Nur Büro“, ist er nach dem Update einmal aus; schalte ihn dann dort wieder ein:

1. Oben den **Monat** wählen: mit ‹ und › blätterst du, das Kalender-Symbol wählt ein Datum, **Heute** springt zum aktuellen Monat. Öffnest du die Seite in den ersten Tagen eines Monats (bis zum 10.), zeigt sie den Vormonat, solange [Zu tun](Bedienung-Zu-tun) an seinen Nachweis erinnert.
2. Auf Wunsch den Schalter **mit Beginn und Ende** einschalten. Dann stehen auch Kommen, Gehen und Pause darin. Ab Werk ist er aus. Die Wahl gilt für dieses Gerät.
3. Die Karte **Unterschrift** ausfüllen (siehe [Unterschrift im Monatsnachweis](#unterschrift-im-monatsnachweis)).
4. Die **Vorschau** darunter zeigt das Blatt so, wie es gedruckt wird. Druckst du die Seite im Browser, kommt nur die Vorschau aufs Papier.
5. Oben in der Karte **Monatsnachweis** (unter Monat und Schalter) **PDF** oder **Word** tippen. Ein Knopf fehlt, wenn sein Format-Modul aus ist („Export: PDF“ bzw. „Export: Excel und Word (Monatsnachweis)“).

**PDF:** Kopf mit Name, Arbeitgeber und Personalnummer, jeder Tag mit Stunden und Anmerkung, die Summen und die Unterschrift.

![Monatsnachweis als PDF](bilder/export-monatsnachweis-pdf.png)

**Word:** derselbe Nachweis als Dokument zum Weiterbearbeiten.

![Monatsnachweis als Word](bilder/export-monatsnachweis-word.png)

Mit dem Schalter **mit Beginn und Ende** kommen die Spalten Kommen, Gehen und Pause dazu. Tage ohne erfasste Uhrzeit bleiben in diesen Spalten leer. Hat ein Tag mehrere Einträge (Kommen–Gehen), hat jeder Block eine eigene Zeile; die Tagessumme steht in der letzten Blockzeile. Die CSV-Datei des Monats macht es genauso.

**PDF mit Beginn und Ende:**

![Monatsnachweis mit Beginn und Ende als PDF](bilder/export-monatsnachweis-mit-zeiten-pdf.png)

**Word mit Beginn und Ende:**

![Monatsnachweis mit Beginn und Ende als Word](bilder/export-monatsnachweis-mit-zeiten-word.png)

Das steht im Nachweis:

- oben Name, Arbeitgeber und Personalnummer. Diese trägst du unter **Einstellungen → Person und Startwerte**, Karte „Kopf des Monatsnachweises“ ein. Leere Felder bleiben als Zeile zum Ausfüllen von Hand. Fehlt alles, weist die Seite darauf hin.
- jeder Tag des Monats mit den gearbeiteten Stunden und einer Anmerkung, freie Tage grau
- die Summen: Arbeitsstunden immer, Erholungsurlaub, Angesparter Urlaub (eigene Summe), Gleittage, Freizeitausgleich und Dienstbefreiung (Tage und stundenweise) nur, wenn sie über 0 liegen und ihr Modul an ist (auf der Seite, im PDF und im Word)
- am Ende die Unterschrift

Das steht nicht darin:

- Quote, Homeoffice und Büro. Der Nachweis sagt nicht, wo du gearbeitet hast.

So stehen Krankheitstage darin:

- Kranktage und „Kind krank“ stehen als „abwesend“ ohne Stunden. Bei „Krank im Dienst“ steht nur die gearbeitete Zeit. Darum kann die Summe kleiner sein als dein Ist in der App.
- An Tagen mit Krank, Kind krank oder Krank im Dienst steht keine Anmerkung.

An allen anderen Tagen steht deine Anmerkung wörtlich darin. Schreib dort also nichts, was dein Arbeitgeber nicht lesen soll. Tage vor „Erfassung gültig ab“ tragen „vor Beginn der Erfassung“ und zählen nicht.

## Unterschrift im Monatsnachweis

Am Ende des Nachweises steht die Unterschrift in zwei Spalten nebeneinander:

- links **Ort, Datum**
- rechts **Unterschrift**, darunter dein Name in Großbuchstaben

Mit einer zweiten Unterschrift kommt rechts daneben eine dritte Spalte **Vorgesetzter/Vorgesetzte** dazu, darunter der Name der vorgesetzten Person ebenfalls in Großbuchstaben.

Im Beispiel unten auf dem Blatt: Ort „Musterstadt“, Datum leer zum Ausfüllen von Hand, zweite Unterschrift an.

![Monatsnachweis mit Ort, Unterschrift und zweiter Unterschrift](bilder/export-monatsnachweis-pdf.png)

So füllst du es aus:

**Auswertung → Monatsnachweis**, Karte **Unterschrift**

1. **Ort:** zum Beispiel „Musterstadt“. Er steht vor dem Datum. Ab Werk leer.
2. **Datum:** Wähle, welches Datum vor der Unterschrift steht:
   - **leer (von Hand):** eine Linie zum Ausfüllen mit dem Stift. So ist es ab Werk.
   - **heute:** das Datum, an dem du die Datei erstellst
   - **letzter Arbeitstag:** der letzte Arbeitstag des gewählten Monats
   - **eigenes Datum:** ein Datum, das du darunter einträgst. Es gilt nur für diesen Nachweis.
3. **Name unter der Unterschrift:** vorbelegt mit deinem Namen aus den Personendaten. Er steht in Großbuchstaben unter der Linie. Änderst du ihn hier, gilt das nur für diesen Nachweis.
4. **Zweite Unterschrift:** Schalter für eine Unterschrift von deinem Vorgesetzten oder deiner Vorgesetzten. Ab Werk aus. Ist er an, trägst du darunter **Name Vorgesetzter/Vorgesetzte** ein. Auch dieser Name steht in Großbuchstaben unter der Linie (im Bild: „ERIKA MUSTERFRAU“). Das Feld darf leer bleiben, dann bleibt die Linie ohne Namen.

Ort, die Wahl beim Datum, die zweite Unterschrift und der Name der vorgesetzten Person merkt sich die App in deinen **Personendaten**. Sie gelten damit für alle Nachweise und auf allen deinen Geräten, auch per Synchronisieren. Den Ort findest du auch unter **Einstellungen → Person und Startwerte**, Karte „Kopf des Monatsnachweises“.

Die Vorschau zeigt die Unterschrift genau so wie im PDF und in Word. Eine Änderung in der Karte gilt sofort, auch wenn du gleich danach auf PDF oder Word tippst.

## Homeoffice-Übersicht

Die Jahreswerte (Quote, Stunden, Tage) siehst du unter **Auswertung → Steuer** (siehe [Homeoffice-Übersicht](Bedienung-Homeoffice-Quote#homeoffice-übersicht)). Als Datei bekommst du sie hier:

**Auswertung → Export**, Karte **Homeoffice-Übersicht**

1. In der Karte **Zeitraum** das Jahr wählen.
2. In der Vorschau die Werte prüfen: Tage im Homeoffice (nur HO, ohne Büro), Tage im Büro (auch mit HO am selben Tag), HO-Stunden, Büro-Stunden und zuletzt die HO-Quote, in derselben Reihenfolge wie im PDF.
3. Format tippen: PDF oder Excel.

**PDF:** die Jahreswerte (Tage im Homeoffice und im Büro, Stunden, HO-Quote; Erholungsurlaub, Angesparter Urlaub, Gleittage, Kranktage, Krank im Dienst, Elternzeit, Sonderurlaub, Kind krank und Dienstbefreiung nur, wenn es sie im Jahr gibt und ihr Modul an ist), darunter Elternzeit (Von, Bis, Tage, Hinweis) und die Kranktage (Von, Bis, Attest), jeweils nur, wenn es sie im Jahr gibt.

![Homeoffice-Übersicht als PDF](bilder/export-homeoffice-uebersicht-pdf.png)

**Excel:** dieselben Werte als Tabelle, Blatt 1 im Bild. Die Blätter „Krank“ und „Elternzeit“ fehlen, wenn es im Jahr keine gibt.

![Homeoffice-Übersicht als Excel](bilder/export-homeoffice-uebersicht-excel.png)


Die Karte gibt es nur, wenn du Homeoffice nutzt und das Modul „Homeoffice-Übersicht“ an ist.
