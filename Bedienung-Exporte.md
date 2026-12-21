# Exporte

## Export und Teilen

Hier erstellst du Dateien aus deinen Einträgen. Du findest sie unter **Auswertung → Export** (am Handy über das **Menü**).

![Auswertung → Export, zum Beispiel die Kachel „Monat“ mit den Formaten](bilder/export.jpg)

So gehst du vor:

1. Oben steht die Kachel zum **Teilen**. Mit dem Schalter **Teilen statt Herunterladen** öffnet sich das Teilen-Menü deines Geräts. Das geht auf iPhone, iPad, Android und in aktuellen Browsern, zum Beispiel für Mail, Nachrichten oder „In Dateien sichern“.
   - Ab Werk ist der Schalter aus.
   - Am Handy als App vom Home-Bildschirm gilt immer das Teilen-Menü. Kann das Gerät dort nicht teilen, kommt eine Meldung. Siehe [Dateien speichern und teilen](iPhone-iPad-Browser#dateien-speichern-und-teilen).
   - Am Rechner, auch in der Windows-App, wählst du frei.
   - Hat der Browser kein Teilen-Menü, lädt die App die Dateien herunter.
2. Darunter steht die Kachel **Zeitraum** mit der Wahl von Monat und Jahr. Danach folgt je eine Kachel für **Monat**, **Homeoffice-Übersicht**, **Kalender (Abwesenheiten)** und **Alle erfassten Tage**.
3. Wähle in der Kachel **Zeitraum** den Monat und das Jahr. Der Monat gilt für die Kachel Monat. Das Jahr gilt für Homeoffice-Übersicht und Kalender gemeinsam. Zur Wahl stehen nur Monate und Jahre mit Einträgen. **Aktueller Monat** und **Aktuelles Jahr** springen zurück zum laufenden Monat bzw. Jahr. **Alle erfassten Tage** umfasst immer alle Jahre.
4. Die **Vorschau** zeigt die ersten Zeilen der Datei.
5. Tippe auf das gewünschte Format. Die Datei wird heruntergeladen oder geteilt.

Ohne Einträge zeigt die Seite „Noch keine Einträge“. Die ganze Datenbank gibt es nicht hier. Du sicherst sie unter **Daten → Sicherung** mit **Sicherung herunterladen** (siehe [Sicherung](Bedienung-Daten-und-Sync#sicherung)). Den Nachweis für deinen Arbeitgeber erstellst du im Reiter **Monatsnachweis** (siehe [Monatsnachweis](#monatsnachweis)).

Schneller geht es auf der Seite **Monat** in der Kachel **Im Monat**:

- **Monatsübersicht als PDF** (Textknopf im Kopf der Kachel) erstellt das PDF des gezeigten Monats.
  - Am Handy öffnet sich das Teilen-Menü, wie bei den anderen PDF-Knöpfen, auch im Browser, sobald das Gerät teilen kann. In der Android-App wählst du Ort und Namen in der Speichern-Auswahl von Android.
  - Am Rechner öffnet sich **Speichern unter**. Kann der Browser das nicht, lädt er die Datei herunter.
- **Monatsnachweis** öffnet den Nachweis desselben Monats.

Einzelne Formate lassen sich abschalten: **Einstellungen → Module und Profile** (PDF, Excel und Word, CSV, Kalender). Abgeschaltete Formate fehlen dann überall.

## Formate

Diese Tabelle zeigt, welches Format wofür gut ist:

| Kachel | Formate | Wofür |
|---|---|---|
| **Monat** | PDF, Excel, CSV | Alle Tage eines Monats mit Homeoffice, Büro und Ist. PDF zum Ausdrucken und Ablegen, Excel und CSV für eine Tabellenkalkulation oder andere Programme. |
| **Homeoffice-Übersicht** | PDF, Excel | Die Jahreswerte für die Steuererklärung: Quote, Tage im Homeoffice und im Büro, Stunden, Abwesenheiten (siehe [Homeoffice-Übersicht](#homeoffice-übersicht)). |
| **Kalender (Abwesenheiten)** | .ics für ein Jahr (**ICS 2026**) oder alle Jahre (**ICS alle Jahre**), dazu **2026 in Kalender übernehmen** | Ganztägige Termine im Kalender deines Geräts für Erholungsurlaub, Angesparter Urlaub (getrennte Termine), Gleittage, Krank (auch mit Attest), Familientag, Elternzeit, Freizeitausgleich, Sonderurlaub, Kind krank und Dienstbefreiung (ganzer Tag). Nicht darin stehen „Krank im Dienst“, stundenweise Dienstbefreiung (zum Beispiel ein Feuerwehreinsatz von 2:00 Std.) und deine Notizen. |
| **Alle erfassten Tage** | CSV | Alle Tage aller Jahre mit Datum, Art und Stunden, zum Beispiel für eine eigene Auswertung. |
| **Monatsnachweis** | PDF, Word | Der Nachweis für deinen Arbeitgeber (eigene Seite, siehe [Monatsnachweis](#monatsnachweis)). Word gibt es nur hier. |
| **Jahresrückblick** | PDF | Der Knopf **Jahres-PDF** steht auf **Homeoffice → Jahr** (ohne Homeoffice: **Jahr**), nur mit dem Modul „Export: PDF“. Auf der Export-Seite gibt es ihn nicht (siehe [Jahresrückblick](Bedienung-Homeoffice-Quote#jahresrückblick)). |

**Dateinamen:** Alle Dateien beginnen mit **Zeiterfassung-**. Beispiele:

- `Zeiterfassung-Monatsnachweis-2026-11.pdf`
- `Zeiterfassung-Monatsnachweis-2026-11-mit-Zeiten.pdf` (mit Beginn und Ende, überschreibt also die Datei ohne Zeiten nicht)
- `Zeiterfassung-Jahresrueckblick-2026.pdf`
- `Zeiterfassung-Homeoffice-Uebersicht-2026.pdf`
- `Zeiterfassung-Kalender-2026.ics`
- `Zeiterfassung-alle-Tage-2026-12-16.csv`

Am Android-Handy öffnet sich zum Speichern die Auswahl des Geräts (siehe [Android](Android#bedienen)).

Andere Formate gibt es als Export nicht mehr: Word außer beim Monatsnachweis, ODT, ODS, Markdown, Text, JSON und XML. Deine ganze Datenbank sicherst du unter **Daten → Sicherung**.

Das gilt für alle Dateien:

- **Kappzeit:** Hat ein Tag Kappzeit, haben die Monatsdatei (PDF, Excel), der Monatsnachweis mit Zeiten und die CSV „Alle Tage“ eine Spalte Kappzeit. Die CSV des Monats hat sie immer. Sie ist leer an Tagen ohne Kappzeit (siehe [Kappzeit](Bedienung-Zeiten-und-Stempeluhr#kappzeit)).
- **Notiz:** Die Notiz ist ein freier Text zu einem Tag, höchstens 300 Zeichen. Du schreibst sie unter **Live-Stand** → Hauptkachel → **Notiz** oder im Tag-Blatt im Feld **Notiz**. Sie steht in diesen Dateien:
  - Monatsübersicht als PDF und Excel: Spalte **Hinweis**.
  - Monatsnachweis (PDF und Word): Spalte **Anmerkung**. An Tagen mit Krank, Krank mit Attest, Kind krank oder Krank im Dienst steht sie dort nie.
  - CSV des Monats und CSV „Alle erfassten Tage“: Spalte **notiz**.
  - Nicht in der Kalender-Datei (.ics), der Homeoffice-Übersicht und dem Jahresrückblick.
- **Zählt nicht:** Ein älterer Eintrag zählt nicht, wenn er auf einen Tag fällt, der kein Werktag ist, oder in einen Abschnitt mit 0 Std. Er steht so in der Datei:
  - In der Monatsübersicht (PDF, Excel) steht in der Spalte **Hinweis**, im Monatsnachweis (PDF, Word) in der Spalte **Anmerkung**: „Zählt nicht: kein Werktag.“ bzw. „Zählt nicht: Elternzeit (0 Std.).“
  - In der CSV steht der Text in der Spalte **hinweis**.
  - Im Kalender steht er gar nicht.
  - Die Aufforderung „Bitte ändern oder leeren.“ zeigt nur die App.
- **Zeitumstellung:** Reicht die Zeit eines Tages über die Zeitumstellung, steht der Hinweis „Zeitumstellung“ in der Monatsdatei (PDF, Excel), im Monatsnachweis und in der CSV des Monats (Spalte **hinweis**). Dann ergibt Kommen bis Gehen minus Pause eine Stunde mehr oder weniger als die Stunden.
- **Sicher:** CSV- und Excel-Dateien sind gegen Formeln und Steuerzeichen geschützt. Eine Tabellenkalkulation führt darin nichts aus.
- **Ungültige Zahlen:** Ist ein Wert keine Zahl (nan, inf), bleibt die Excel-Zelle leer.
- **Pause:** Ohne Pause steht 00:00 in Export und Monatsbericht.
- **Zeitformat:** Stunden stehen im Zeitformat deiner Einstellung, „7:30“ oder „7,50“ (siehe [Zeitformat](Bedienung-Einstellungen#zeitformat)).
- **Gedruckt** wird immer schlicht und hell, egal ob die App hell oder dunkel ist.

So sehen die Dateien aus. Die Beispiele zeigen Demo-Daten der erfundenen Person Max Mustermann. Bei PDF siehst du die erste Seite, bei Tabellen das erste Blatt, bei Textdateien die ersten Zeilen. Word ist hier nachgebildet und zeigt den ganzen Inhalt am Stück, ohne Seitenumbruch und Seitenzahl.

### Monat

**PDF:** Oben stehen die Kennzahlen des Monats:

- HO-, Büro- und Ist-Stunden, HO-Quote, Tage im Homeoffice und im Büro
- Erholungsurlaub, Angesparter Urlaub (eigene Zahl), Gleittage und Krank, nur wenn es sie im Monat gibt und ihr Modul an ist

Darunter steht jeder Tag mit HO, Büro, Ist, Soll und Hinweis. In der Spalte **Hinweis** steht auch deine Notiz zum Tag. Freie Tage sind grau.

![Monat als PDF](bilder/export-monatsbericht-pdf.png)

**Excel:** Die Datei hat zwei Blätter. Blatt „Monat“ hat die Kennzahlen. Blatt „Tage“ hat jeden Tag mit der Spalte **Hinweis**, in der auch deine Notiz steht. Zellen mit Steuerzeichen oder Formeln schützt die App.

![Monat als Excel](bilder/export-monatsbericht-excel.png)

**CSV:** Sie hat eine Zeile je Tag. Die Spalten sind: Datum, Wochentag, Feiertag, Arbeitstag, Soll, HO, Büro, Kommen, Gehen, Pause, Art, Notiz, Attest und aufgefüllte Zeit. Trennzeichen ist das Semikolon.

Die Spalten sind in jedem Monat dieselben, damit sich mehrere Monate untereinander einfügen lassen:

- **kappzeit** und **hinweis** stehen immer hinter den übrigen Spalten.
- Sie sind leer, wenn nichts zu sagen ist. Gründe wären Kappzeit, ein alter Eintrag, der nicht zählt, oder Zeit über die Zeitumstellung.
- Nur mit stundenweiser Dienstbefreiung kommt danach ganz am Ende die Spalte **dienstbefreiung** dazu.

![Monat als CSV](bilder/export-monat-csv.png)

### Kalender (Abwesenheiten)

**Ein Jahr (.ics):** Je Abwesenheit gibt es einen ganztägigen Termin mit Art und Datum. Alte Einträge, die nicht zählen, stehen nicht darin.

**Alle Jahre** hat denselben Aufbau, nur mit den Abwesenheiten aller Jahre. In den Demo-Daten liegt alles in einem Jahr, darum zeigt das Bild beide. Gibt es im Jahr keine Abwesenheit, steht in der Kachel „Keine Abwesenheiten in 2026.“ Dann bleibt nur **ICS alle Jahre**, wenn ein anderes Jahr Abwesenheiten hat.

![Kalender eines Jahres als .ics](bilder/export-kalender-ics.png)

**Urlaubsplanung (.ics):** Du findest sie unter **Abwesenheit → Urlaub**, Kachel **Geplant**, mit **Kalender (.ics)** (siehe [Urlaub](Bedienung-Urlaub#urlaub-planen)). Darin stehen nur die angehakten geplanten Zeiträume, im Beispiel ein Gleittag und drei Tage Urlaub.

![Geplante Zeiträume als .ics](bilder/export-planung-ics.png)

### Alle erfassten Tage

**CSV:** Sie hat eine Zeile je erfasstem Tag. Die Spalten sind: Datum, Art, Stunden im Homeoffice und im Büro (als Zeit und in Minuten), Kommen, Gehen, Pause, Notiz, Attest und Konto. Trennzeichen ist das Semikolon.

Je nach Inhalt kommen Spalten dazu:

- Bei Kappzeit kommt nach Pause die Spalte **kappzeit** dazu.
- Bei stundenweiser Dienstbefreiung kommen am Ende **dienstbefreiung** und **dienstbefreiung_minuten** dazu.
- Bei alten Einträgen, die nicht zählen, steht als letzte Spalte **hinweis**.

![Alle erfassten Tage als CSV](bilder/export-alle-tage-csv.png)

### Jahresrückblick

**PDF:** Oben stehen die Jahreswerte als Kacheln: Ist, HO, Büro, Quote, Tage, Erholungsurlaub, Gleittage, Krank und Gleitzeit-Konto. Darunter stehen jeder Monat und der Gleitzeit-Verlauf (siehe [Jahresrückblick](Bedienung-Homeoffice-Quote#jahresrückblick)).

![Jahresrückblick als PDF](bilder/export-jahresrueckblick-pdf.png)

## Monatsnachweis

Der Nachweis zeigt deine Stunden für deinen Arbeitgeber, als PDF oder Word. Word gibt es nur hier. Du findest ihn unter **Auswertung → Monatsnachweis**.

![Kachel „Monatsnachweis“](bilder/monatsnachweis.jpg)

Der Nachweis ist ab Werk nur im Profil **Nur Büro** an. In allen anderen Profilen schaltest du das Modul **Monatsnachweis** unter **Einstellungen → Module und Profile** selbst ein. Hast du ihn vor dem 16.12.2026 genutzt und nutzt nicht „Nur Büro“, ist er nach dem Update einmal aus. Schalte ihn dann dort wieder ein.

Im Profil „Nur Büro“ ist das Format Excel und Word ausgeschaltet. Dann fehlt der Knopf **Word**. Willst du Word, schalte das Modul „Export: Excel und Word (Monatsnachweis)“ ein.

So erstellst du den Nachweis:

1. Wähle oben den **Monat**. Mit ‹ und › blätterst du, das Kalender-Symbol wählt ein Datum, **Heute** springt zum aktuellen Monat. Öffnest du die Seite in den ersten Tagen eines Monats (bis zum 10.), zeigt sie den Vormonat, solange [Zu tun](Bedienung-Zu-tun) an seinen Nachweis erinnert.
2. Schalte auf Wunsch **mit Beginn und Ende** ein. Dann stehen auch Kommen, Gehen und Pause darin. Ab Werk ist er aus. Die Wahl gilt für dieses Gerät.
3. Fülle die Kachel **Unterschrift** aus (siehe [Unterschrift im Monatsnachweis](#unterschrift-im-monatsnachweis)).
4. Die **Vorschau** darunter zeigt das Blatt so, wie es gedruckt wird. Druckst du die Seite im Browser, kommt nur die Vorschau aufs Papier.
5. Tippe oben in der Kachel **Monatsnachweis** (unter Monat und Schalter) auf **PDF** oder **Word**. Ein Knopf fehlt, wenn sein Format-Modul aus ist („Export: PDF“ bzw. „Export: Excel und Word (Monatsnachweis)“).

**PDF:** Es zeigt den Kopf mit Name, Arbeitgeber und Personalnummer, jeden Tag mit Stunden und Anmerkung (dort steht auch deine Notiz), die Summen und die Unterschrift.

![Monatsnachweis als PDF](bilder/export-monatsnachweis-pdf.png)

**Word:** Es ist derselbe Nachweis als Dokument zum Weiterbearbeiten.

![Monatsnachweis als Word](bilder/export-monatsnachweis-word.png)

Mit dem Schalter **mit Beginn und Ende** kommen die Spalten Kommen, Gehen und Pause dazu. Tage ohne erfasste Uhrzeit bleiben in diesen Spalten leer. Hat ein Tag mehrere Einträge (Kommen–Gehen), hat jeder Block eine eigene Zeile. Die Tagessumme steht in der letzten Blockzeile. Die CSV-Datei des Monats macht es genauso.

**PDF mit Beginn und Ende:**

![Monatsnachweis mit Beginn und Ende als PDF](bilder/export-monatsnachweis-mit-zeiten-pdf.png)

**Word mit Beginn und Ende:**

![Monatsnachweis mit Beginn und Ende als Word](bilder/export-monatsnachweis-mit-zeiten-word.png)

Das steht im Nachweis:

- Oben stehen Name, Arbeitgeber und Personalnummer. Du trägst sie unter **Einstellungen → Person und Startwerte** in der Kachel „Kopf des Monatsnachweises“ ein. Leere Felder bleiben als Zeile zum Ausfüllen von Hand. Fehlt alles, weist die Seite darauf hin.
- Jeder Tag des Monats steht mit den gearbeiteten Stunden und einer Anmerkung da. Freie Tage sind grau. In der Spalte „Anmerkung“ stehen Feiertag, Art, Hinweise und deine Notiz.
- Die Summen: Arbeitsstunden stehen immer da. Erholungsurlaub, Angesparter Urlaub (eigene Summe), Gleittage, Freizeitausgleich und Dienstbefreiung (Tage und stundenweise) stehen nur da, wenn sie über 0 liegen und ihr Modul an ist. Das gilt auf der Seite, im PDF und im Word.
- Am Ende steht die Unterschrift.

Das steht nicht darin: Quote, Homeoffice und Büro. Der Nachweis sagt nicht, wo du gearbeitet hast.

So stehen Krankheitstage darin:

- Kranktage und „Kind krank“ stehen als „abwesend“ ohne Stunden.
- Bei „Krank im Dienst“ steht nur die gearbeitete Zeit. Darum kann die Summe kleiner sein als dein Ist in der App.
- An Tagen mit Krank, Krank mit Attest, Kind krank oder Krank im Dienst steht deine Notiz nie im Nachweis. So bleiben deine Gesundheitsdaten geschützt.

An allen anderen Tagen steht deine Notiz wörtlich in der Spalte „Anmerkung“. Du gibst den Nachweis vielleicht beim Arbeitgeber ab. Schreib in die Notiz also nichts, was er nicht lesen soll. Tage vor „Erfassung gültig ab“ tragen „vor Beginn der Erfassung“ und zählen nicht.

## Unterschrift im Monatsnachweis

Am Ende des Nachweises steht die Unterschrift in zwei Spalten nebeneinander:

- links **Ort, Datum**
- rechts **Unterschrift**, darunter dein Name in Großbuchstaben

Mit einer zweiten Unterschrift kommt rechts daneben eine dritte Spalte **Vorgesetzter/Vorgesetzte** dazu. Darunter steht der Name der vorgesetzten Person ebenfalls in Großbuchstaben.

Im Beispiel unten auf dem Blatt ist der Ort „Musterstadt“, das Datum leer zum Ausfüllen von Hand, und die zweite Unterschrift ist an.

![Monatsnachweis mit Ort, Unterschrift und zweiter Unterschrift](bilder/export-monatsnachweis-pdf.png)

So füllst du es aus. Du findest es unter **Auswertung → Monatsnachweis**, Kachel **Unterschrift**.

1. **Ort:** zum Beispiel „Musterstadt“. Er steht vor dem Datum. Ab Werk ist er leer.
2. **Datum:** Wähle, welches Datum vor der Unterschrift steht:
   - **leer (von Hand):** eine Linie zum Ausfüllen mit dem Stift. So ist es ab Werk.
   - **heute:** das Datum, an dem du die Datei erstellst
   - **letzter Arbeitstag:** der letzte Arbeitstag des gewählten Monats
   - **eigenes Datum:** ein Datum, das du darunter einträgst. Es gilt nur für diesen Nachweis.
3. **Name unter der Unterschrift:** Er ist mit deinem Namen aus den Personendaten vorbelegt und steht in Großbuchstaben unter der Linie. Änderst du ihn hier, gilt das nur für diesen Nachweis.
4. **Zweite Unterschrift:** Der Schalter gilt für eine Unterschrift von deinem Vorgesetzten oder deiner Vorgesetzten. Ab Werk ist er aus. Ist er an, trägst du darunter **Name Vorgesetzter/Vorgesetzte** ein. Auch dieser Name steht in Großbuchstaben unter der Linie (im Bild: „ERIKA MUSTERFRAU“). Das Feld darf leer bleiben. Dann bleibt die Linie ohne Namen.

Die App merkt sich diese Angaben in deinen **Personendaten**:

- Ort
- die Wahl beim Datum
- die zweite Unterschrift
- der Name der vorgesetzten Person

Sie gelten damit für alle Nachweise und auf allen deinen Geräten, auch per Synchronisieren. Den Ort findest du auch unter **Einstellungen → Person und Startwerte**, Kachel „Kopf des Monatsnachweises“.

Die Vorschau zeigt die Unterschrift genau so wie im PDF und in Word. Eine Änderung in der Kachel gilt sofort, auch wenn du gleich danach auf PDF oder Word tippst.

## Homeoffice-Übersicht

Die Jahreswerte (Quote, Stunden, Tage) siehst du unter **Auswertung → Steuer** (siehe [Homeoffice-Übersicht](Bedienung-Homeoffice-Quote#homeoffice-übersicht)). Als Datei bekommst du sie hier: **Auswertung → Export**, Kachel **Homeoffice-Übersicht**. Die Kachel gibt es nur, wenn du Homeoffice nutzt und das Modul „Homeoffice-Übersicht“ an ist.

So gehst du vor:

1. Wähle in der Kachel **Zeitraum** das Jahr.
2. Prüfe in der Vorschau die Werte, in derselben Reihenfolge wie im PDF: Tage im Homeoffice (nur HO, ohne Büro), Tage im Büro (auch mit HO am selben Tag), HO-Stunden, Büro-Stunden und zuletzt die HO-Quote.
3. Tippe auf das Format: PDF oder Excel.

**PDF:** Es zeigt die Jahreswerte. Das sind Tage im Homeoffice und im Büro, Stunden und HO-Quote. Dazu kommen Erholungsurlaub, Angesparter Urlaub, Gleittage, Kranktage, Krank im Dienst, Elternzeit, Sonderurlaub, Kind krank und Dienstbefreiung, jeweils nur, wenn es sie im Jahr gibt und ihr Modul an ist. Darunter stehen Elternzeit (Von, Bis, Tage, Hinweis) und die Kranktage (Von, Bis, Attest), jeweils nur, wenn es sie im Jahr gibt.

![Homeoffice-Übersicht als PDF](bilder/export-homeoffice-uebersicht-pdf.png)

**Excel:** Es hat dieselben Werte als Tabelle, im Bild Blatt 1. Die Blätter „Krank“ und „Elternzeit“ fehlen, wenn es im Jahr keine gibt.

![Homeoffice-Übersicht als Excel](bilder/export-homeoffice-uebersicht-excel.png)
