# Homeoffice-Quote

## Homeoffice-Modus

Was für dich gilt, stellst du hier ein:

**Einstellungen → Arbeitszeit und Regeln**, Gruppe **Homeoffice**, Feld **Homeoffice**

- **Mit Grenze:** Die App rechnet die Quote, zeigt die Grenze am Ring, zeigt die Quote-Ampeln für Monat und Jahr und zeigt den HO-Spielraum.
- **Ohne Grenze:** Du trägst Homeoffice und Büro ein, die Quote steht nur zur Info da. Keine Warnungen, kein Spielraum.

![Arbeitszeit und Regeln: Feld „Homeoffice“ auf „ohne Grenze“, Feld HO-Grenze ausgeblendet](bilder/homeoffice-modus.jpg)

- **Kein Homeoffice:** Nur ein Zeitfeld (Büro). Quote, Spielraum und Homeoffice-Übersicht sind ausgeblendet. Der Bereich Homeoffice heißt dann „Jahr“.
- **Nur Homeoffice:** Nur ein Zeitfeld (Homeoffice), keine Quote und kein Spielraum. Die Homeoffice-Übersicht bleibt.

Ab Werk gilt der Modus deiner Vorlage vom ersten Start: „mit Grenze“ bei „Mit Homeoffice-Grenze“ und „Büro + Homeoffice“, „ohne Grenze“ bei „Nur Zeiterfassung“. 100 % im Feld für die Grenze stellt auch auf „ohne Grenze“, 0 % auf „kein Homeoffice“.

Wie jede Regel gilt die Änderung ab heute, ab einem Datum oder rückwirkend (siehe [Ab wann Regeln gelten](Bedienung-Einstellungen#ab-wann-regeln-gelten)). Schon eingetragene Zeiten bleiben erhalten.

## So rechnet die App die Quote

- **Quote** = Homeoffice-Zeit geteilt durch die ganze Arbeitszeit (Homeoffice plus Büro), minutengenau.
- Die **Grenze** liegt ab Werk bei 80 %, änderbar unter **Einstellungen → Arbeitszeit und Regeln**, Gruppe **Homeoffice** („HO-Grenze“).
- Genau auf der Grenze ist erlaubt. Hat der Zeitraum eine [Quote-Ampel](#quote-ampel), hat der Ring ihre Farbe (grün, gelb oder rot); sonst wird er erst über der Grenze rot. Der Pfeil am Ring zeigt die Grenze.

![Karte „Quote November“ mit 100 % Homeoffice: Der Ring hat die Farbe der Ampel (gelb)](bilder/quote-ueber-grenze.jpg)

- Ein Tag mit Homeoffice und Büro zählt als **Büro-Tag**.
- **Krank im Dienst:** Die geleistete Zeit zählt als Homeoffice oder Büro und in die Quote. Die fehlende Zeit bis zum Tagessoll füllt die App als „Krank im Dienst“ auf. Sie zählt für Soll, Ist und Gleitzeit, aber nicht in die Quote.
- **Dienstbefreiung stundenweise:** Die Stunden zählen für Soll, Ist und Gleitzeit, aber weder als Homeoffice noch als Büro und nicht in die Quote (siehe [Dienstbefreiung](Bedienung-Urlaub#dienstbefreiung)).
- Mitten im Jahr angefangen? Dann rechnet die Quote im ersten Jahr deine Startwerte mit ein (siehe [Mitten im Jahr anfangen](Bedienung-Erste-Schritte#mitten-im-jahr-anfangen)).

Die Quote steht auf dem Live-Stand (Monat und Jahr), im Monat und auf der Seite [Jahr](#jahresrückblick).

## Quote-Ampel

Es gibt zwei Ampeln:

- Die **Quote-Ampel Monat** zeigt, wie viel Büro-Zeit du bis Monatsende noch brauchst, damit die Quote des Monats nicht über der Grenze liegt.
- Die **Quote-Ampel Jahr** zeigt dasselbe bis 31.12. für die Quote des Jahres.

Jede Ampel steht neben ihrem Ring, unter dem Titel der Karte: auf dem Live-Stand in den Karten **Quote Monat** und **Quote Jahr** (am Computer links Monat, rechts Jahr; am Handy untereinander), auf der Seite **Monat** in der Karte **Monatsübersicht** und auf der Seite **Jahr**. Es gibt sie nur im Modus „mit Grenze“ und nur für den laufenden oder einen künftigen Zeitraum, ein vergangener Monat oder ein vergangenes Jahr hat keine Ampel. Auf dem Live-Stand blendest du jede Karte einzeln ein und aus (unter [Kacheln anpassen](Bedienung-Erste-Schritte#kacheln-anpassen): „Quote Monat“ und „Quote Jahr“).

![Live-Stand am Computer: links die Karte „Quote November“, rechts „Quote 2026“, je Ring mit Ampel daneben](bilder/quote-ampeln.jpg)

- **Grün, „Im Rahmen“:** Du brauchst keine Büro-Zeit mehr.
- **Gelb, „Büro-Zeit nötig“:** Es ist noch Büro-Zeit nötig, damit die Quote am Ende des Zeitraums nicht über der Grenze liegt. Die App nennt die Stunden, die bis dahin noch im Büro nötig sind („Bis Monatsende noch 6:00 Std. im Büro nötig“). Mit dieser Büro-Zeit ist die Grenze noch zu halten.
- **Rot, „Nicht zu halten“:** Auch mit Büro an allen restlichen Arbeitstagen ist die Grenze nicht mehr zu halten.

Unter dem Satz stehen Zahlenzeilen. Die Karte **Quote Monat** zeigt Zeit im Homeoffice und im Büro, mit Grenze auch „noch … HO möglich“ (in Klammern Tage und Stunden). Die Karte **Quote Jahr** zeigt mit Prognose und Grenze „Prognose Jahresende“ mit der Quote, darunter die Reserve (in Klammern Tage) und „Luft bis … %“; liegt die Prognose über der Grenze, steht dort „zu viel HO“. Ohne Prognose oder ohne gearbeiteten Tag im Jahr zeigt sie Homeoffice und Büro.

Gerechnet wird mit dem Soll der restlichen Arbeitstage. Urlaub und Feiertage zählen nicht als Arbeitstage. Eine laufende Stempeluhr zählt mit, so wie „Gehen“ sie jetzt buchen würde. Läuft die Uhr seit einem früheren Tag, zählt sie nicht.

Läuft die Uhr seit heute, rechnet die App die ganze Quote-Karte (Ring, Prozent, Farbe, Zahlen, Ampel) jede Minute neu, auf dem Live-Stand, im Monat und im Jahr gleich. Auf den Seiten Monat und Jahr laufen dabei auch Summen und die Zeile von heute bzw. des laufenden Monats mit. Vergangene und künftige Zeiträume bleiben ruhig.

Die frühere Warnkarte „Jahres-Prognose über … %“ auf dem Live-Stand gibt es nicht mehr (entfernt am 29.11.2026), das sagt jetzt die Ampel Jahr. Die Jahres-Prognose im [HO-Spielraum](#ho-spielraum) bleibt.

## HO-Spielraum

**Homeoffice → Spielraum**

![Karten „Monat“ und „Jahr“ im HO-Spielraum, oben je mit Ring](bilder/ho-spielraum.jpg)

Der Spielraum zeigt, wie viel Homeoffice-Zeit du noch dazunehmen kannst, ohne über die Grenze zu kommen, wenn du an den restlichen Tagen wie geplant (Soll) arbeitest. Es gibt ihn nur im Modus „mit Grenze“.

Oben in der Karte für den Monat und in der Karte für das Jahr (Titel zum Beispiel **Jahr 2026**) zeigt ein Ring die Quote bis heute, mit der Grenze als Marke, wie auf dem Live-Stand. Über der Grenze ist der Ring rot. Neben dem Ring steht **Gearbeitet**: die Zeit im Homeoffice und im Büro, also die Basis der Quote.

Beide Karten nennen darunter, was du wissen willst (ein „?“ erklärt die Zeile):

- **Noch möglich im Homeoffice** (über der Grenze: **Über der Grenze um**): wie viel HO-Zeit noch geht, auch in Tagen.
- **Bei diesem Tempo:** die Quote am Ende, wenn du so oft im Büro bist wie bisher im Schnitt. Hast du im Monat noch keinen Tag gearbeitet, zählt der Schnitt des Jahres; ohne gearbeiteten Tag im Jahr steht dort „–“.
- **Büro noch nötig:** so viel Büro-Zeit braucht es mindestens noch, damit die Quote unter der Grenze bleibt (oder „nicht mehr möglich“).
- **Wenn alles Restliche HO wäre:** die Quote am Ende, wenn du an allen restlichen Soll-Tagen im Homeoffice arbeitest.
- **So wird gerechnet** (aufklappbar): der Rechenweg mit Zahlen.

Die Karte für das Jahr hat dazu den Abschnitt **Büro pro Woche** mit der **Jahres-Prognose**:

1. Sie nimmt an, dass du an einer festen Zahl von Tagen pro Woche im Büro bist. Wähle 0 bis 5 zum Antippen oder **Automatisch**.
2. **Automatisch** nimmt so viele Büro-Tage pro Woche wie bis heute im Schnitt (bei Teilzeit bezogen auf deine Arbeitstage). Wochen mit Feiertag oder Urlaub zählen anteilig. „Bei diesem Tempo“ ist das Ergebnis von Automatisch. Ohne gearbeiteten Tag im Jahr heißt der Knopf **Automatisch (noch kein Tempo)**. Solange du keine Zahl gewählt hast, steht statt der Quote „Noch kein gearbeiteter Tag, darum noch keine Prognose nach deinem Tempo.“ (eingeklappt im Monat „–“). Wählst du eine Zahl von 0 bis 5, rechnet die Prognose damit.

![Jahres-Prognose mit „2 Tage“ Büro pro Woche gewählt](bilder/ho-spielraum-prognose.jpg)

3. Die Prognose zeigt die voraussichtliche Quote zum Jahresende.

Auf der Seite **Monat** zeigt ein Kasten **Prognose** oben das Etikett, darunter je Zeile eine Aussage, zum Beispiel „Bei diesem Tempo“. Die Jahres-Prognose steht dort eingeklappt, ein Tipp auf **Jahres-Prognose** klappt sie auf (ohne weiteres Etikett „Jahr“).

Droht die Quote im Monat über die Grenze und ist auch das Jahr nicht sicher, sagt dir das auch [Zu tun](Bedienung-Zu-tun) und nennt die nötigen Büro-Tage. Ist das Jahr nicht zu halten (rot) oder liegt die Prognose fürs Jahr über der Grenze (gelb), steht dort ein Eintrag zum Jahr. Beides entfällt, wenn die Karte **Quote Monat** bzw. **Quote Jahr** des Live-Stands schon gelb oder rot warnt. Ohne gearbeiteten Tag im Jahr gibt es den Monats-Hinweis und den gelben Eintrag zur Prognose noch nicht.

## Homeoffice-Übersicht

**Auswertung → Steuer**

![Seite „Homeoffice-Übersicht“ mit Quote und Abwesenheit](bilder/homeoffice-uebersicht.jpg)

Pro Jahr stehen dort:

- immer die reinen Homeoffice-Tage, die Büro-Tage (auch mit Homeoffice am selben Tag), die Stunden im Homeoffice und im Büro und zuletzt die Quote (hervorgehoben), in derselben Reihenfolge wie im PDF
- die Abwesenheiten (Erholungsurlaub, Angesparter Urlaub, Gleittage, Sonderurlaub, Kranktage, Kind krank, Dienstbefreiung ganztags und stundenweise, Krank im Dienst, Tage in Elternzeit) nur, wenn es sie im Jahr gibt und ihr Modul an ist. Trifft keine zu, fehlt die Karte „Abwesenheit“ ganz.
- die Kranktage zusätzlich einzeln mit Attest-Datum, die Elternzeit als Zeitraum. Ohne Zeitraum fehlt die Karte.
- darunter „davon vor Beginn der Erfassung“, nur wenn es solche Kranktage (Startwert) gibt
- bei den Startwerten die Stunden immer, die Tage nur, wenn sie über 0 liegen

Dieselbe Regel gilt in den Dateien (PDF, Excel): Zeilen mit 0 fallen weg, leere Blätter auch. Liegt das ganze Jahr vor dem Erfassungsbeginn (Erfassung gültig ab, sonst dein erster Eintrag), zeigt die Seite nur „Vor dem Erfassungsbeginn (TT.MM.JJJJ) – hier gibt es noch nichts zu zählen.“

![Homeoffice-Übersicht: Kranktage und Elternzeit als Zeiträume mit Attest-Datum und Hinweis „geht 2027 weiter“](bilder/homeoffice-uebersicht-zeitraeume.jpg)

Die Übersicht ist für die Steuererklärung gedacht. Du bekommst sie als PDF und Excel (siehe [Exporte](Bedienung-Exporte#homeoffice-übersicht)). Im Januar bietet die Karte [Jahreswechsel](Bedienung-Urlaub#jahreswechsel) sie für das alte Jahr an.

## Jahresrückblick

**Homeoffice → Jahr** (ohne Homeoffice heißt der Bereich „Jahr“)

![Karte „Jahr 2026 – Ist“ mit Ring, Summen und Säulen je Monat](bilder/jahr.jpg)

Die Seite zeigt dein ganzes Jahr auf einen Blick:

1. **Oben** die Karte **Jahr 2026 – Ist** (mit dem gezeigten Jahr). Darin links der Ring der Jahres-Quote, daneben „2026 gesamt“ mit der [Ampel Jahr](#quote-ampel) (nur im laufenden oder einem künftigen Jahr), den Stunden im Homeoffice und im Büro und der Ist-Zeit des Jahres. Am Handy steht die Ampel Jahr oben in der Karte, über dem Ring. Gibt es Tage „Krank im Dienst“, steht darunter „davon Krank im Dienst aufgefüllt“ mit der aufgefüllten Zeit; die Seite Monat zeigt das genauso. Darunter die Tage im Homeoffice, die Tage im Büro, Urlaub und Krank.

   ![Karte „Jahr 2026 – Ist“ am Handy: Ampel Jahr oben, darunter Ring und „2026 gesamt“](bilder/jahr-ampel.jpg)

![Jahreskarte am Handy: Ring, Summen und schmale Säulen](bilder/handy-jahr.jpg)

2. **Säulen je Monat:** die Quote jedes Monats, mit einer Linie an deiner Grenze. Rot ist ein Monat über der Grenze, grau ein Monat ohne Quote. Monate vor Beginn der Erfassung fehlen, die übrigen Säulen werden dafür breiter; liegt das ganze Jahr davor, zeigt die Seite nur „Vor dem Erfassungsbeginn (TT.MM.JJJJ) – hier gibt es noch nichts zu zählen.“ Ein Tipp auf eine Säule öffnet den Monat.

![Seite „Jahr“ mit roter Säule für einen Monat über der Grenze](bilder/jahr-ueber-grenze.jpg)

3. **Tabelle der Monate:** Quote, Stunden Homeoffice und Büro, Tage nur im Homeoffice (T HO), Tage im Büro (T Büro, auch mit Homeoffice am selben Tag), Urlaub und Soll-Arbeitstage. Ein Tipp auf eine Zeile öffnet den Monat. Monate vor Beginn der Erfassung stehen zusammen in einer Zeile, zum Beispiel „Jan–Aug: vor Beginn der Erfassung“. Unten steht die Summe.
4. **Jahres-PDF** lädt das Jahr als PDF.
5. Ganz unten der [Gleitzeit-Verlauf](Bedienung-Zeiten-und-Stempeluhr#gleitzeit-verlauf) des Jahres.

Mit ‹ und › blätterst du durch die Jahre, **Heute** springt ins laufende Jahr.

- Mit Startwerten steht über den Zahlen „Stand bis …“ (①), und in der Tabelle eine Zeile „Startwerte bis …“ (②) vor der Summe. So geht die Summe auf.

![Jahreskarte mit Hinweis „Stand bis 28.02.“ (①) und Zeile „Startwerte bis …“ (②)](bilder/jahr-mit-startwerten.jpg)

- Monate vor „Erfassung gültig ab“ tragen „vor Beginn der Erfassung“.
- Bei „kein Homeoffice“ und „nur Homeoffice“ gibt es keinen Ring, keine Säulen und statt der Quote nur die Spalte Ist.

![Jahreskarte ohne Ring und Säulen, nur Spalte Ist](bilder/jahr-ohne-homeoffice.jpg)
