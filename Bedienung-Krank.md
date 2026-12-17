# Krank

## Krankheit und Attest

**Abwesenheit → Krank**

![Abwesenheit → Krank mit Krankheitsphasen](bilder/krankmeldungen.jpg)

Einen Kranktag trägst du im Tag mit dem Knopf **Krank** und **Speichern** ein. Mehrere Tage am Stück trägst du auf der Seite **Krank** mit **Krank eintragen** ein: im Kalender den ersten und den letzten Tag tippen, rückwirkend oder bis 7 Tage im Voraus; das Attest-Datum ist freiwillig. Wochenenden, Feiertage und freie Tage lässt die App aus, Tage mit Arbeitszeit, Urlaub, „Krank im Dienst“ und die Tage der laufenden Uhr bleiben, wie sie sind. Danach zeigt eine Vorschau „Im Zeitraum“ und „Neue Kranktage“ und nennt die übersprungenen Tage. **Eintragen** speichert ohne Rückfrage; in der Leiste danach macht **Rückgängig** es wieder rückgängig. Gibst du ein Attest-Datum an, trägt die App es auch an Kranktagen nach, die schon eingetragen sind.

![Tag-Blatt mit der Schnellwahl, darunter „Krank“](bilder/tag-schnellwahl-krank.jpg)

![Blatt „Krank eintragen“: erster und letzter Tag im Kalender gewählt](bilder/krank-eintragen.jpg)

- Oben zeigt die Karte „Kranktage“ mit dem Jahr die Zahlen: Kranktage, mit und ohne Attest, Krank im Dienst (kein Kranktag) und bei Startwerten die Tage „aus Startwerten“. Darunter stehen die Krankheitsphasen des Jahres.
- Zusammenhängende Kranktage bilden eine **Phase**. Wochenenden und freie Tage unterbrechen sie nicht.
- Bis 3 Tage geht es ohne Attest. Ab dem 4. Tag trägst du das **Attest-Datum** ein: auf der Seite **Krank** mit **Attest-Datum eintragen** an der Phase, oder im Tag: **Krank** tippen, dann das Feld **Attest abgegeben am** darunter. Es gilt für alle zusammenhängenden Kranktage; ein gelöschtes Datum entfernt es für die ganze Folge. Beim Eintragen mehrerer Tage kannst du das Attest-Datum gleich mitgeben. Ein Tag mit der Art **Krank mit Attest** zählt auch ohne Datum als Attest.

![Tag-Blatt: „Art des Tages“ (①) und „Attest abgegeben am“ (②)](bilder/tag-krank-attest.jpg)

- Fehlt das Attest, steht ein Hinweis in [Zu tun](Bedienung-Zu-tun) mit **Attest eintragen**. Er führt zur Seite **Krank**. Dort springt **Zur Phase …** zur ersten Phase ohne Attest. **Attest-Datum eintragen** öffnet ein Blatt mit dem Feld **Attest abgegeben am**; **Speichern** trägt es für alle Tage der Phase ein. Den Knopf gibt es an jeder Phase mit „Attest fehlt“ oder „ohne Attest“. Eine Phase, die im Vorjahr begann und noch läuft, zählt mit. Für abgeschlossene vergangene Phasen warnt die App nicht.

![Karte „Zu tun“: „4 Tage krank ohne Attest“ mit Knopf zur Seite Krank](bilder/zutun-attest-fehlt.jpg)

- Kranktage zählen nur an deinen Arbeitstagen. Ein Eintrag an einem freien Tag steht mit „zählt nicht (kein Arbeitstag)“ in der Liste.

![Seite „Krank“ mit einer Phase am Wochenende: „zählt nicht (kein Arbeitstag)“](bilder/krank-phase-frei.jpg)

- Einträge vor „Erfassung gültig ab“ bleiben grau sichtbar mit „vor Beginn der Erfassung“ und zählen nicht. Liegt das ganze Jahr vor dem Erfassungsbeginn (Erfassung gültig ab, sonst dein erster Eintrag), zeigt die Seite nur „Vor dem Erfassungsbeginn (TT.MM.JJJJ) – hier gibt es noch nichts zu zählen.“

![Seite „Krank“ mit grauen Einträgen „vor Beginn der Erfassung“](bilder/krank-vor-beginn.jpg)

- In der [Homeoffice-Übersicht](Bedienung-Homeoffice-Quote#homeoffice-übersicht) stehen die Kranktage einzeln mit Attest-Datum. Im [Monatsnachweis](Bedienung-Exporte#monatsnachweis) stehen sie als „abwesend“ ohne Stunden und ohne Anmerkung.

Sonderurlaub und Kind krank sind eigene Arten, keine Kranktage (siehe [Sonderurlaub und Kind krank](Bedienung-Urlaub#sonderurlaub-und-kind-krank)).

Fehlt die Seite **Krank**, ist das Modul abgeschaltet (**Einstellungen → Module und Profile**).

![Abwesenheit mit den Reitern Urlaub und Sondertage, ohne Krank (Modul aus)](bilder/abwesenheit-ohne-krank.jpg)

## Krank im Dienst

Du hast angefangen zu arbeiten und bist dann krank geworden:

1. Tag öffnen und **Mehr** tippen. Dort bei **Weitere Arten** „Krank im Dienst“ wählen.

2. Die gearbeitete Zeit eintragen (Kommen, Gehen, Pause oder die Stunden).
3. Speichern.

![Tag-Blatt mit „Art des Tages“ „Krank im Dienst“ und dem Hinweis dazu](bilder/krank-im-dienst.jpg)

- Die gearbeitete Zeit zählt als Homeoffice oder Büro und in die Quote.
- Die fehlende Zeit bis zum Tagessoll füllt die App als „Krank im Dienst“ auf. Sie zählt für Soll, Ist und Gleitzeit, aber nicht in die Quote. So entsteht kein Minus im Gleitzeit-Konto.
- Aufgefüllt wird nur an Tagen mit Soll. An einem freien Tag zählt nur die gearbeitete Zeit.

![Woche mit einem Tag „Krank im Dienst“: gearbeitete Zeit und aufgefüllte Zeit bis zum Soll](bilder/woche-krank-im-dienst.jpg)

- Monat und Jahr zeigen die aufgefüllte Zeit unter der Ist-Zeit („davon Krank im Dienst aufgefüllt“).
- Es ist kein Kranktag und zählt nicht als Krank. Im Kalender (.ics) steht es nicht, im Monatsnachweis nur die gearbeitete Zeit.
