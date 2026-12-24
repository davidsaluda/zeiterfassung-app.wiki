# Zeiten und Stempeluhr

## Stempeluhr

Mit der Stempeluhr buchst du deine Zeit, während du arbeitest: **Kommen** beim Anfangen, **Gehen** am Ende.

**Live-Stand** → Hauptkachel → **Kommen**

![Blatt „Stempeluhr“ vor dem Kommen mit Ort und Beginn](bilder/stempeluhr-kommen.jpg)

1. **Kommen** öffnet das Blatt **Stempeluhr**.
2. Dort wählst du den Ort (nur, wenn es bei dir Homeoffice und Büro gibt). Vorbelegt ist der Ort, an dem du zuletzt gebucht hast, sonst Homeoffice. Der Beginn ist mit „jetzt“ vorbelegt, du kannst ihn ändern. Lässt du die vorbelegte Zeit stehen, gilt die Minute, in der du **Kommen** tippst, auch wenn das Blatt schon länger offen war.
   Gibt es bei dir nur einen Ort (Profil nur Büro oder nur Homeoffice), bucht **Kommen** in der Hauptkachel sofort mit Beginn jetzt, ohne Blatt. **Gehen** bucht ebenfalls sofort. Beides geht mit **Rückgängig** wieder zurück, wie bei der Stempel-Taste. Das Blatt der Stempeluhr öffnest du dann mit dem Textknopf **Stempeluhr** in der Hauptkachel, etwa für eine eigene Zeit oder zum Verwerfen.
3. **Kommen** im Blatt startet die Uhr. Mit **Heute von Hand eintragen** daneben trägst du den Tag stattdessen von Hand ein.
   Solange die Uhr läuft, zeigt dir die App:
   - **Band oben:** Ort und Zeit, zum Beispiel „HO seit 07:30“ oder „Büro seit 07:30“. Ein Tipp auf Ort oder Zeit öffnet die [Korrektur des Beginns](#beginn-korrigieren). „Gehen ›“ im Band öffnet das Blatt der Stempeluhr. Auf dem Live-Stand gibt es das Band nicht.
   - **Zeile im Band:** wann du fertig bist, zum Beispiel „Soll erreicht um 14:30 · 10-Stunden-Grenze um 16:30“. Der Name der Grenze folgt deiner Tagesgrenze, etwa „9-Stunden-Grenze“ oder „Tagesgrenze 9:15 h“. Ist die Tagesgrenze abgeschaltet, steht keine Zeile. Die App rechnet dafür die Pause, deine Teilzeit und schon gebuchte Einträge ein.
   - **Hauptkachel auf dem Live-Stand:** „Homeoffice seit 07:30 Uhr“ und „Läuft seit 05:12 Std.“. Die Zeit zählt mit. Die Kachel „Heute“ darunter nennt „Bis 16:12 für dein Tagessoll“ und die „10-Stunden-Grenze um 16:30“.
   - Die laufende Uhr zählt nicht in den [Gleitzeit-Verlauf](#gleitzeit-verlauf).

![Band oben bei laufender Stempeluhr](bilder/stempeluhr.jpg)

4. Am Ende **Gehen (16:05)**, der Knopf nennt die Uhrzeit von jetzt und geht im Minutentakt mit. Das Blatt zeigt die Kommen-Zeit, Ende und Pause. Das Ende ist mit „jetzt“ vorbelegt (lässt du es stehen, gilt die Minute, in der du **Gehen** tippst), die Pause kommt aus deiner Pausenregel (siehe [Pause](#pause)). Beides kannst du ändern.
   Die **Pause von Hand** trägst du als hh:mm ein (zum Beispiel 00:30) oder lässt sie leer. Etwas anderes, etwa „8,30“, lehnt das Blatt ab, statt es als 0 zu buchen.

Die App rechnet **minutengenau und rundet nie**: Sekunden fallen bei Beginn und Ende weg. 08:00:50 bis 12:00:10 sind genau 4:00 Std. Das gilt für Tage ab 26.11.2026. Ältere Tage rechnet die App nicht um.

![Blatt „Stempeluhr läuft“ mit Ort, Ende, Pause von Hand und dem Knopf „Gehen“](bilder/stempeluhr-gehen.jpg)

5. Mit **Gehen** im Blatt ist der Tag gebucht. Die Meldung nennt wie beim Kommen die Uhrzeit, zum Beispiel „Gehen um 16:05 Uhr gebucht · 08:05 Std.“.

- Kommen und Gehen lassen sich 15 Sekunden lang **rückgängig** machen. Machst du Gehen rückgängig, läuft die Uhr weiter. Machst du Kommen rückgängig, läuft keine Uhr und der Tag bleibt, wie er war. (Die Leiste bleibt länger, solange Maus oder Tastatur auf ihr ist.)

![Leiste „Kommen um 10:30 Uhr gebucht · Homeoffice.“ mit Rückgängig](bilder/stempeluhr-kommen-rueckgaengig.jpg)

- Beginn, Ende und Pause lassen sich im Blatt ändern.
- Für eine Pause zwischendurch gibt es **Pause** und **Weiter** (siehe [Pause machen](#pause-machen)).
- Gebucht wird immer auf den Tag des Beginns. Ab Werk geht Gehen bis 23:59 an diesem Tag. Wer über Mitternacht stempelt, schaltet unter **Einstellungen → Arbeitszeit und Regeln**, Gruppe **Pause und Kappzeit**, „Stempeluhr über Mitternacht erlauben“ ein (siehe [Über Mitternacht](#über-mitternacht)).
- Ein Eintrag darf nicht in der Zeit liegen, in der die Uhr schon läuft. Sonst zählte die Zeit doppelt.
  - Speichern, Import, Wiederherstellen aus dem Papierkorb und **Rückgängig** lehnen so einen Eintrag ab („… überschneidet sich mit der laufenden Stempeluhr …“). Deine Eingabe bleibt stehen.
  - Bringt das Synchronisieren so einen Tag oder eine dort gestartete Uhr von einem anderen Gerät, übernimmt die App ihn. Sie meldet ihn unter **Zu tun** und in [Daten prüfen](Bedienung-Daten-und-Sync#daten-prüfen).
  - Ändere dann den Tag, sonst lehnt **Gehen** die doppelte Zeit ab.
- Ist die Stempeluhr abgeschaltet (Modul „Stempeluhr“), trägst du die Zeit im Tag ein (siehe [Tag schnell eintragen](#tag-schnell-eintragen)). **Heute eintragen** auf dem Live-Stand öffnet den heutigen Tag.

![Hauptkachel ohne Stempeluhr mit dem Knopf „Heute eintragen“](bilder/stempeluhr-heute-eintragen.jpg)

### Notiz zum Tag

Die Notiz ist ein freier Text zu einem Tag, höchstens 300 Zeichen. Du hältst damit fest, was den Tag besonders macht, zum Beispiel „Schulung in München“, „Feuerwehreinsatz 10–12 Uhr“, „Dienstreise“ oder „Besprechung beim Kunden“. Zeiten des Tages ändert die Notiz nie.

**Wo du sie schreibst**

- Für heute: **Live-Stand** → Hauptkachel → **Notiz**
- Für jeden Tag: im Tag-Blatt im Feld **Notiz** (siehe [Tag schnell eintragen](#tag-schnell-eintragen))

**So geht es auf dem Live-Stand**

Unter den Knöpfen der Hauptkachel steht der Textknopf **Notiz**. Hat der Tag schon eine Notiz, steht stattdessen ihre erste Zeile da. Ist sie zu lang, kürzt die App sie mit „…“. Ein Tipp öffnet ein Feld in der Hauptkachel.

- **Speichern** oder Enter schreibt die Notiz wie im Tag-Blatt, mit denselben Prüfungen. Danach geht **Rückgängig**.
- **Abbrechen** oder Escape verwirft die Eingabe. Fehler stehen am Feld, deine Eingabe bleibt.
- Eine geleerte Notiz leert den Tag, wenn sonst nichts darin steht. Er wandert dann wie sonst in den Papierkorb.
- Hat der Tag Homeoffice und Büro in einem Kommen–Gehen, öffnet der Knopf stattdessen das Tag-Blatt.
- Neben der Kachel „Erster Start“ fehlt der Knopf.
- Zeilenumbrüche und Steuerzeichen nimmt die App aus dem Text. An einem Tag mit einer Art (etwa Urlaub) speichert die App keine Notiz, die nur die Art, einen Monat oder ein Datum wiederholt, etwa „Urlaub Oktober“.

**Wo du die Notiz wieder siehst**

- In den Tageszeilen der Seiten **Tag**, **Woche** und **Monat** (Liste), hinter Feiertag und Kommen–Gehen.
- Auf der Seite **Krank** unter der Krankheitsphase.
- In der **Suche** (siehe [Tage suchen](#tage-suchen)).
- In der **Monatsübersicht als PDF** und in Excel, Spalte „Hinweis“.
- In der CSV-Datei, Spalte „notiz“.
- Im **Monatsnachweis**, Spalte „Anmerkung“. Den gibst du vielleicht beim Arbeitgeber ab. An Tagen mit Krank, Krank mit Attest, Kind krank oder Krank im Dienst steht die Notiz dort nie. So bleiben deine Gesundheitsdaten geschützt.
- Nicht in der Kalender-Datei (.ics).

Die Notiz geht mit dem Synchronisieren auf deine anderen Geräte.

## Pause machen

Willst du zwischendurch pausieren und danach weitermachen, nimm **Pause** und danach **Weiter**. Bei laufender Uhr hat die Hauptkachel auf dem Live-Stand einen Knopf **Pause**, der sofort bucht. **Pause** steht auch im Blatt der laufenden Stempeluhr. Dieses Blatt öffnest du so:

- mit **Gehen** in der Hauptkachel (gibt es bei dir nur einen Ort, nimmst du **Stempeluhr** daneben, denn **Gehen** bucht dann sofort),
- mit „Gehen ›“ im Band oben,
- mit der Taste **P**.

- **Pause** bucht **Gehen**: Der Eintrag endet mit seinem Ort. Die Leiste meldet „Pause um 10:00 Uhr gebucht · 02:00 Std.“, das Band zeigt „Pause seit 10:00“.
- **Weiter** bucht **Kommen**: Ein neuer Eintrag beginnt. Der Ort ist mit dem davor vorbelegt, bei Homeoffice und Büro kannst du ihn wählen.
- Die Lücke dazwischen ist deine Pause. Sie zählt auf die Mindestpause an (siehe [Pause](#pause)).
- Hast du „Pause“ gedrückt und nie „Weiter“, bleibt das Gehen gebucht. Beim Start der App an einem späteren Tag fragt ein Blatt, zum Beispiel „Pause seit 10:00 Uhr am 27.11.2026 nicht beendet. Nachtragen?“. **Nachtragen** öffnet den Tag, **Nicht mehr zeigen** blendet den Hinweis aus. In der Demo kommt er nicht.
- „Weiter“ siehst du in jeder Oberfläche, die mit denselben Daten arbeitet (etwa auf der Seite des Servers in einem anderen Browser), und auf jedem Gerät, das mit dir synchronisiert.

## Beginn korrigieren

Hast du zu spät oder zu früh gestempelt, ändert **Beginn korrigieren** den Beginn der laufenden Uhr.

**Live-Stand** → Hauptkachel → **Beginn korrigieren** (auch im Blatt „Stempeluhr läuft“ und mit einem Tipp auf Ort oder Zeit im Band oben)

- Du änderst nur den Beginn, früher oder später.
- Er darf nicht in der Zukunft liegen und sich nicht mit einem anderen Eintrag überschneiden. Sonst steht der Grund im Blatt, deine Eingabe bleibt.
- Danach geht **Rückgängig**.

## Stempel-Taste

Am Handy steht die **Stempel-Taste** in der Mitte der unteren Leiste. Ihr Symbol zeigt, was als Nächstes kommt.

![Handy: laufende Stempeluhr, die Stempel-Taste zeigt das Symbol für Gehen](bilder/stempel-taste-gehen.jpg)

- **Kommen:** Gibt es bei dir Homeoffice und Büro, öffnet der erste Tipp das Blatt **Kommen** mit **Homeoffice** und **Büro**, der zweite Tipp stempelt mit Beginn jetzt. **Beginn ändern oder nachtragen** öffnet das ausführliche Blatt der Stempeluhr. Mit nur einem Ort stempelt schon der erste Tipp. Hast du keine Verbindung, bietet die App danach „Mit 07:30 erneut versuchen“ an, mit der Uhrzeit deines ersten Tipps (nur am selben Tag).

![Handy: Wahl Homeoffice oder Büro nach dem ersten Tipp auf die Stempel-Taste](bilder/stempel-taste-kommen.jpg)

- **Gehen:** Ein Tipp bucht aus. Das Ende ist jetzt, die Pause kommt aus deiner Pausenregel, der Ort wie beim Kommen. Die Leiste nennt die Uhrzeit und die gebuchte Zeit, zum Beispiel „Gehen um 16:05 Uhr gebucht · 08:05 Std.“. Danach geht **Rückgängig**.

![Handy: nach Gehen mit der Stempel-Taste die Leiste „Gehen um … Uhr gebucht · … Std.“ mit Rückgängig](bilder/stempel-taste-rueckgaengig.jpg)

- **Läuft die Uhr seit gestern**, bucht die Taste nicht mit „jetzt“, sondern öffnet das Blatt der Stempeluhr mit dem Hinweis „„Gehen“ vergessen?“ (mit „Stempeluhr über Mitternacht erlauben“ erst, wenn sie länger als 10 Stunden läuft; diese Grenze ist fest und folgt nicht der eingestellten Dauer). Dort trägst du ein, wann du aufgehört hast (siehe [Gehen vergessen](#gehen-vergessen)).
- **Pause von heute:** Die Taste bucht **Weiter**, nicht ein neues Kommen. Der Ort vor der Pause bleibt (siehe [Pause machen](#pause-machen)).
- **Stempeluhr aus:** Die Taste öffnet „Heute eintragen“.

Am Rechner stempelst du mit **Kommen** und **Gehen** in der Hauptkachel des Live-Stands.

## Gehen vergessen

Hast du vergessen, **Gehen** zu drücken, fragt die App nach. Sie öffnet dann das Blatt **Gehen vergessen?**, in dem du die echte Zeit einträgst. Es gibt drei Auslöser. Trifft einer zu, fragt die App:

- **Die Uhr läuft seit einem früheren Tag.** Das gilt sofort, auch nach wenigen Minuten.
- **Die Uhr läuft länger als die eingestellte Dauer.** Ab Werk sind das 9 Stunden und 55 Minuten (09:55). Genau die Dauer zählt noch nicht, erst die Minute danach.
- **Die Uhr läuft nach dem Ende der Regelarbeitszeit** (ab Werk 20:00), wenn sie vor diesem Ende begann. Kommst du erst nach 20:00, fragt die App nicht. Die Zeit danach zählt als Kappzeit. Im Blatt steht dann „Nach 20:00 Uhr (Ende der Regelarbeitszeit) zählt jede weitere Minute als Kappzeit.“

### Wann die App fragt

Die Frage kommt beim Öffnen der App und bei jedem Zurückkehren in die App. Bei offener App prüft sie auch laufend und fragt, sobald einer der Auslöser zutrifft. Auf der Seite Stempeluhr und über einem anderen offenen Blatt fragt sie nicht. In der Demo, bei abgeschalteter Stempeluhr und bei abgeschaltetem Modul **Gehen vergessen?** fragt sie ebenfalls nicht.

Bei der Dauer 09:55 fragt die App **zweimal**:

1. **Erste Frage um 09:55.** Sie kommt, sobald die Uhr länger als 09:55 läuft. So bleibt dir noch Zeit, bevor die Tagesgrenze von 10:00 netto greift.
2. **Letzte Frage kurz nach 10:00.** Sie kommt nur, wenn du die erste Frage ohne Antwort geschlossen hast.

**Später** gilt für die ganze laufende Uhr. Wählst du **Später**, egal bei welcher Frage, fragt die App auf diesem Gerät nicht mehr, bis du sie neu öffnest: nicht um 10:00 und nicht nach dem Ende der Regelarbeitszeit. Der Hinweis steht dann sofort nur unter [Zu tun](Bedienung-Zu-tun): „Gehen nachtragen“. Sobald du **Gehen** buchst, verschwindet er dort von selbst.

Stellst du die Dauer auf 10:00 oder höher, gibt es nur eine Frage.

### Die Dauer einstellen

Die Dauer stellst du unter **Einstellungen → Arbeitszeit und Regeln** ein, Gruppe **Pause und Kappzeit**, im Feld **Gehen vergessen nach (Stunden)**. Erlaubt sind 0:01 bis 24:00, ab Werk steht dort 09:55. Das Feld gehört zum Modul **Gehen vergessen?** (und zur Stempeluhr). Ist eines der beiden aus, siehst du es nicht. Es gilt wie die anderen Regeln ab einem Datum und wandert beim Synchronisieren auf deine anderen Geräte.

Daneben steht der Schalter **Nach der Regelarbeitszeit an Gehen erinnern**. Er schaltet nur den dritten Auslöser ab. Die Dauer und die Frage seit einem früheren Tag bleiben davon unberührt.

Die Einstellung ändert nur, **wann die App fragt**. Sie ändert nichts an gebuchten Zeiten, an Pause, Kappzeit und Tagesgrenze. Die Benachrichtigung der Android-App hängt weiter am Ende der Regelarbeitszeit (siehe unten).

### Die Frage ganz abschalten

Die Frage ist ein eigenes Modul: **Einstellungen → Module und Profile**, Gruppe **Zeit**, Schalter **Gehen vergessen?**. Ab Werk ist es an. Schaltest du es aus, fragt die App nicht mehr, die Android-App erinnert nicht mehr und [Zu tun](Bedienung-Zu-tun) meldet „Gehen nachtragen“ nicht mehr. Die Felder in den Einstellungen verschwinden, ihre Werte bleiben gespeichert und gelten wieder, sobald du das Modul einschaltest. Die Stempeluhr selbst bleibt: Läuft sie seit einem früheren Tag, trägst du das Ende im Blatt weiter von Hand ein.

So trägst du die echte Zeit nach:

1. Das Blatt **Gehen vergessen?** zeigt, seit wann die Uhr läuft, mit Tag, Uhrzeit und Ort (Homeoffice oder Büro).
2. Im Feld **Gehen um** schlägt die App die Uhrzeit vor, zu der dein Tagessoll mit Pause erfüllt ist. Schon gebuchte Zeit des Tages zählt mit. Später als jetzt schlägt sie nie vor, bei einem früheren Tag höchstens 23:59. Lief die Uhr über Mitternacht und ist die Einstellung „über Mitternacht“ aus, gilt als Ende höchstens 23:59 am Tag des Beginns. An einem freien Tag ohne Soll bleibt das Feld leer. Trage die Uhrzeit ein, zu der du wirklich aufgehört hast. Bei einem früheren Tag steht dahinter das Datum, an dem diese Uhrzeit liegt. Mit der Einstellung „über Mitternacht“ kann das der Tag nach dem Beginn sein.

![Blatt „Gehen vergessen?“ mit Beginn vom Vortag und vorgeschlagener Uhrzeit im Feld „Gehen um“](bilder/gehen-vergessen.jpg)

3. **Gehen buchen** bucht mit dieser Uhrzeit. Die Pause zieht die App nach der Pausenregel ab, der Ort bleibt wie beim Kommen. Gebucht wird auf den Tag des Beginns. Die Nacht zählt nicht mit.

Die anderen Knöpfe:

- **Mehr** öffnet das ausführliche Blatt der Stempeluhr mit Pause, Ort, Freigabe über 10 Stunden und **Laufende Zeit verwerfen**.
- **Später** schließt das Blatt. Die App fragt für diese Uhr nicht mehr, bis du sie neu öffnest, auch nicht um 10:00 (siehe oben).

Ein leeres Feld nimmt die App nicht an, sonst würde sie bis „jetzt“ buchen. In der Demo fragt die App nicht. Läuft die Uhr länger als die eingestellte Dauer oder seit einem früheren Tag, meldet auch [Zu tun](Bedienung-Zu-tun) „Gehen nachtragen“.

## Über Mitternacht

Die Einstellung **Stempeluhr über Mitternacht erlauben** steht unter **Einstellungen → Arbeitszeit und Regeln**, Gruppe **Pause und Kappzeit**. Ab Werk ist sie aus.

- **Aus:** Das Ende liegt spätestens um 23:59 am Tag des Beginns. Läuft die Uhr über 0 Uhr, fragt die App beim nächsten Öffnen „Gehen vergessen?“. Du trägst dann das Ende ein (höchstens 23:59), automatisch bucht die App nichts. **Beginn korrigieren** geht nur, wenn die Uhr heute gestartet ist.
- **An:** wie bisher. Du kannst nach Mitternacht gehen, gebucht wird auf den Tag des Beginns. Die Korrektur bezieht sich auf den Tag des Beginns.
- Hast du früher schon über Mitternacht gestempelt, weist [Zu tun](Bedienung-Zu-tun) nach dem Update einmal darauf hin: „Die Stempeluhr endet jetzt spätestens um 23:59. Einstellen unter Arbeitszeit.“ Der Knopf **Einstellen** führt zur Einstellung.
- **Zeitumstellung:** Die Uhr zählt die Zeit, die wirklich vergangen ist. In der Nacht auf die Sommerzeit sind 01:30 bis 03:30 eine Stunde, in der Nacht auf die Winterzeit drei Stunden. Kommen und Gehen zeigt die App so, wie die Uhr an der Wand sie zeigt. In Exporten steht an diesem Tag „Zeitumstellung“ (siehe [Formate](Bedienung-Exporte#formate)). In der Herbstnacht zählt die doppelte Stunde mit, auch an einem Tag ohne Regelarbeitszeit.

## Kurzbefehle (Android)

Drück lange auf das Symbol der App. Es erscheinen fünf Kurzbefehle: **Kommen Homeoffice**, **Kommen Büro**, **Gehen**, **Pause** und **Weiter**. Das geht ab Android 7.1. Manche Startbildschirme zeigen nur die ersten vier. Du kannst sie auch als eigenes Symbol auf den Startbildschirm ziehen.

- Ein Tipp öffnet die App und stempelt wie die Stempel-Taste. Oben steht immer, was passiert ist.
- Nach Kommen und Gehen geht **Rückgängig**.
- Passt der Kurzbefehl gerade nicht, zum Beispiel Gehen oder Pause ohne laufende Stempeluhr oder Weiter ohne Pause von heute, bucht die App nichts und öffnet das Blatt der Stempeluhr. Das gilt auch für Kommen bei laufender Uhr und für einen Ort, den dein Profil nicht kennt.
- Ist die Stempeluhr abgeschaltet, sagt die App das. Einschalten: **Einstellungen → Module und Profile**, Modul „Stempeluhr“.

Die fünf Kurzbefehle sind fest. Sie ändern sich nicht mit deinen Modulen.

## Widget (Android)

Das Widget **Stempeluhr** zeigt auf dem Startbildschirm, seit wann die Uhr läuft, zum Beispiel „HO seit 07:30“, dazu die Dauer und ab wann dein Tagessoll erreicht ist, zum Beispiel „Soll um 16:30“. In einer Pause von heute steht dort „Pause seit 12:00“. Sonst steht dort „Keine Zeit läuft“.

- **Hinzufügen:** Drück lange auf eine freie Stelle des Startbildschirms, tipp auf **Widgets** und zieh **Stempeluhr** auf den Bildschirm.
- **Knöpfe:** **Homeoffice** und **Büro** zum Kommen, bei laufender Uhr **Pause** und **Gehen**, in einer Pause **Weiter**. Ein Tipp öffnet die App und bucht wie ein [Kurzbefehl](#kurzbefehle-android). Das Widget bucht nie selbst.
- **Stand:** Das Widget zeigt, was die App zuletzt gesehen hat. Hast du auf einem anderen Gerät gebucht, stimmt es erst wieder, wenn du die App öffnest. Die Dauer rückt im Minutentakt vor, etwas ungenau.
- Es braucht kein Netz und weckt das Handy nicht.

## Benachrichtigung, solange die Uhr läuft (Android)

Solange die Stempeluhr läuft, zeigt die Android-App eine leise Benachrichtigung mit Ort, Beginn, laufender Zeit und „Soll um“. Sie hat die Knöpfe **Gehen** und **Pause**.

- Ein Tipp auf einen Knopf öffnet die App und bucht wie ein [Kurzbefehl](#kurzbefehle-android).
- Sie kommt nur, wenn die App Benachrichtigungen zeigen darf. Android fragt beim ersten Kommen (siehe [Gehen vergessen?](#benachrichtigung-gehen-vergessen-android)).
- Mit Gehen oder Pause verschwindet sie. Bis Android 13 lässt sie sich nicht wegwischen, solange die Uhr läuft. Ab Android 14 geht das.
- **Abschalten:** **Einstellungen → Aussehen**, Kachel **Benachrichtigung**, Schalter **Benachrichtigung, solange die Uhr läuft**. Das gilt nur auf diesem Gerät.
- Übernimmt der Sync eine Uhr, die auf einem anderen Gerät gestartet wurde, kommt dazu einmal „Kommen um 07:45 auf Laptop – die Uhr läuft auch hier“ (ohne Namen: „einem anderen Gerät“). Auch sie hängt am Schalter und an der Erlaubnis für Benachrichtigungen.
- Sie entsteht nur im Gerät, ohne Verbindung.

## Benachrichtigung „Gehen vergessen?“ (Android)

Die Android-App erinnert dich auch bei geschlossener App: Läuft die Stempeluhr nach dem Ende der Regelarbeitszeit (ab Werk 20:00) und hat sie vor diesem Ende begonnen, kommt die Benachrichtigung **Gehen vergessen?** mit Beginn, Ort und dem Satz zur Kappzeit. Es gilt dieselbe Regel wie für das Blatt [Gehen vergessen](#gehen-vergessen).

- **Tippen** öffnet die App. Dort trägst du im Blatt **Gehen vergessen?** die echte Zeit nach.
- **Erlauben:** Ab Android 13 fragt Android beim ersten Kommen, ob die App Benachrichtigungen zeigen darf. Lehnst du ab, kommt keine Benachrichtigung. Die Frage im Blatt bleibt. Erlaubst du, während die Erinnerung schon fällig ist, kommt sie sofort. Später erlauben: Android-Einstellungen → Apps → Zeiterfassung → Benachrichtigungen.
- **Abschalten:** **Einstellungen → Arbeitszeit und Regeln**, Gruppe **Pause und Kappzeit**, Schalter **Nach der Regelarbeitszeit an Gehen erinnern**. Nach **Gehen** verschwindet eine offene Benachrichtigung.
- **Ungefähr pünktlich:** Ohne das Recht für genaue Wecker (das die App nicht anfragt) kann die Benachrichtigung bis zu etwa 10 Minuten nach dem Ende kommen. Bis Android 11 kommt sie genau.
- **Neustart des Handys:** Die Erinnerung kommt trotzdem. Android startet die App dafür kurz im Hintergrund.
- **Anderes Gerät:** Hast du dort „Gehen“ gebucht, kommt keine Erinnerung. Ist der Sync ohne Eingabe eingerichtet (Automatik an, Passwort gemerkt), synchronisiert das Handy vorher kurz, auch bei geschlossener App.
- **Beenden erzwingen:** Danach löscht Android die geplante Erinnerung. Öffne die App einmal, dann plant sie neu.
- Die Benachrichtigung entsteht nur im Gerät. Verbindungen gehen dafür nur zu deinem eigenen Sync-Ziel, wenn du eines eingerichtet hast.

Tastenkürzel am Rechner (**K**, **G**, **P**) stehen unter [Bedienung mit der Tastatur](Bedienung-Erste-Schritte#bedienung-mit-der-tastatur).

## Tag schnell eintragen

Tippe auf einen Tag im Monat oder in der Woche, oder wähle **Zeit → Tag**. Es öffnet sich die **Seite Tag**. Am Rechner steht das Formular zum Eintragen gleich rechts daneben. Am Handy öffnet **Bearbeiten** es als Blatt.

![Monat mit geöffnetem Tag und den Knöpfen der Kachel „Art des Tages“](bilder/tag-nachtragen.jpg)

- Oben stehen **Soll** und **Ist** des ganzen Tages.
- Darunter steht **jeder Eintrag einzeln** (Ort, von–bis, Dauer), auch die aus der Stempeluhr. Ein Tipp auf einen Eintrag ändert oder löscht nur diesen.
- **+ neuer Eintrag** öffnet dasselbe Formular wie **Bearbeiten** (am Handy als Blatt, am Rechner rechts daneben), auch an einem Tag, der schon Zeit hat. Dann ist die Einzelerfassung offen, mit einem leeren Block für den neuen Eintrag. Stunden ohne Uhrzeit sind ein eigener Eintrag.

  ![Nach „+ neuer Eintrag“: leerer Block mit Ort, Kommen, Gehen und Pause](bilder/tag-neuer-eintrag.jpg)
- Ist der Tag noch leer, steht oben die Kachel „Noch nichts eingetragen“ mit dem Knopf **Für diesen Tag eintragen** (heute: **Heute eintragen**). Er öffnet ebenfalls das Formular. Heute steht daneben **Stempeluhr** (nur mit dem Modul Stempeluhr). Eine laufende Stempeluhr zählt als Eintrag, dann fehlt die Kachel.

  ![Kachel „Noch nichts eingetragen“ mit dem Knopf „Für diesen Tag eintragen“](bilder/tag-leer-eintragen.jpg)
- Gelöschte Einträge und Tage holst du 30 Tage lang aus dem Papierkorb zurück (siehe [Papierkorb](Bedienung-Daten-und-Sync#papierkorb)).

**Bearbeiten** öffnet den ganzen Tag:

Das Blatt hat zwei Kacheln:

1. **Art des Tages:** Knöpfe **Homeoffice**, **Büro**, **Krank** und **Mehr**. **Mehr** klappt das Feld **Weitere Arten** auf, dort stehen Urlaub, Gleittag und alle übrigen Arten. Du siehst nur Arten, die deine Regeln und Module kennen. „–“ nimmt eine Art wieder weg.
   Ein Tipp füllt das Blatt nur vor: Homeoffice oder Büro mit deinem Tagessoll, Krank und ganze Tage wie Urlaub ohne Stunden und Uhrzeiten. Gespeichert wird erst mit **Speichern**, danach geht **Rückgängig**. **Schließen** lässt den Tag, wie er war.
2. **Zeiten:** Der Aufklapper **Tageserfassung** (offen) hat die Stunden Homeoffice und Büro. Die **Einzelerfassung** hat Kommen, Gehen und Pause (nach Regel, änderbar). Dazu kommen der gemischte Tag mit Homeoffice und Büro und die Blöcke des Tages. **+ Block** fügt einen hinzu. Hat der Tag schon Uhrzeiten, ist sie offen. Darunter steht das Feld **Dienstbefreiung** für Stunden, zum Beispiel „Feuerwehreinsatz 2:00 Std.“ (nur mit dem Modul Dienstbefreiung, siehe [Dienstbefreiung](Bedienung-Urlaub#dienstbefreiung)). Danach folgt das Feld **Notiz**. Die Lücke zwischen zwei Einträgen zählt auf die Mindestpause an (siehe [Pause](#pause)).

**Über 10 Stunden freigegeben** erscheint erst, wenn die Stunden die Tagesgrenze erreichen. Bei einer anderen Tagesgrenze heißt der Haken zum Beispiel „Über 9:30 Stunden freigegeben“.

![Kachel „Zeiten“: Tageserfassung, Einzelerfassung, Dienstbefreiung und Notiz](bilder/tag-zeiten.jpg)

Am Rechner steht der Tag auf der Seite Tag rechts daneben.

- **Anderen Tag wählen:** Hast du etwas geändert, fragt die App zum Beispiel: „Änderungen am 18.11. verwerfen?“ **Änderungen verwerfen** wechselt den Tag. **Weiter bearbeiten** lässt deine Eingaben stehen.
- **Änderungen verwerfen** unter dem Tag setzt ihn nach derselben Rückfrage auf den gespeicherten Stand zurück.
- **Tag leeren** steht abgesetzt darunter. Danach geht **Rückgängig**.
- **Blättern:** Im Blatt eines Tages gehst du mit **‹** und **›** neben dem Datum zum Vortag und zum Folgetag. Hast du etwas geändert, fragt die App vorher nach.
- **Speichern und weiter:** Fehlen noch weitere Arbeitstage ohne Eintrag, steht neben **Speichern** dieser Knopf mit ihrer Zahl, zum Beispiel „(noch 3)“. Er speichert und öffnet gleich den nächsten fehlenden Tag.
- **Tasten:** **Enter** springt zum nächsten Feld und speichert im letzten. **Strg+Enter** speichert immer. **N** trägt heute ein.

## Woche und Monat

**Zeit → Woche** zeigt oben die Kachel **Diese Woche** mit dem [Wochenziel](#wochenziel), darunter die Liste der Tage mit Ist und Saldo. Erst darunter folgt der [Gleitzeit-Verlauf](#gleitzeit-verlauf) der letzten 3 Wochen. Die Woche ist der Reiter, mit dem der Bereich Zeit öffnet. Den Hinweis „Noch nichts eingetragen“ und den Satz „noch nichts eingetragen“ an leeren Tagen zeigt nur die laufende Woche, andere Wochen nicht. Nach **Kommen** verschwindet der Hinweis sofort.

![Kachel „Diese Woche“ auf der Seite Woche](bilder/woche.jpg)

**Zeit → Monat** öffnet als Kalender:

![Monat als Kalender mit Legende](bilder/monat.jpg)

- Jeder Tag hat eine Farbe und dazu einen Buchstaben oder ein Zeichen. So erkennst du die Art auch ohne Farbe. Feiertage und eigene freie Tage haben einen roten, gestrichelten Rand und eine rote Zahl. Ihr Name steht im Tooltip. Die Legende steht unter dem Kalender („Feiertag oder freier Tag“), darunter die Zahlen des Monats.

  ![Feiertage im Monat: gestrichelter Rand und Legende „Feiertag oder freier Tag“](bilder/monat-feiertag.jpg)

- Der Monat hat keinen Hinweis „Noch nichts eingetragen“ und keinen Knopf **Heute eintragen** mehr, auch nicht im laufenden Monat (entfernt am 29.11.2026). Einen Tag trägst du über die Seite Tag ein, heute auch mit **Heute eintragen** auf dem Live-Stand oder der Taste **N**.
- Mit dem Schalter **Raster | Liste** wechselst du zur Liste. Die App merkt sich deine Wahl auf diesem Gerät.

![Anfang der Liste nach dem Schalter Raster | Liste](bilder/monat-liste.jpg)

- Der Monat öffnet immer oben, auch beim Blättern. Nur **Heute** springt zum heutigen Tag.
- Neben dem Kalender stehen die Kacheln **Monatsübersicht** (Quote mit Ring), **Prognose** (nur mit HO-Grenze) und **Im Monat** mit den Zahlen des Monats. Im Kopf von **Im Monat** lädt **Monatsübersicht als PDF** den Monat als PDF. Darunter öffnen **Monatsnachweis** den Nachweis dieses Monats und **Stempeluhr** das Blatt der Stempeluhr (jeweils nur, wenn das Modul an ist).
- Liegt der ganze Monat vor dem Erfassungsbeginn (Erfassung gültig ab, sonst dein erster Eintrag), steht oben nur „Vor dem Erfassungsbeginn (TT.MM.JJJJ) – hier gibt es noch nichts zu zählen.“ Darunter stehen Kalender oder Liste zum Nachtragen. Die Kacheln daneben fehlen. Die Woche zeigt dann statt der Kachel **Diese Woche** denselben Satz, darunter die Tage.
- Ein Tipp auf einen Tag öffnet die Seite Tag (siehe [Tag schnell eintragen](#tag-schnell-eintragen)). Eine eigene Spalte daneben gibt es in Woche und Monat nicht. Am Rechner steht das Formular erst auf der Seite Tag rechts daneben.

- **Alte Einträge ohne Werktag:** Erholungsurlaub, Angesparter Urlaub, Gleittage und Familientage zählen nur an Werktagen. Ein älterer Eintrag an einem Wochenende, Feiertag, freien Tag oder in einem Abschnitt mit 0 Std. (z. B. Elternzeit) bleibt stehen, zählt aber nirgends. Die Seite Tag, die Liste und das Formular zeigen **Zählt nicht: kein Werktag. Bitte ändern oder leeren.** (in der Elternzeit: **Zählt nicht: Elternzeit (0 Std.). …**, in den anderen Abschnitten mit 0 Std. mit ihrer Art wie in der Auswahl, bei Teilzeit **Teilzeit (0 Std.)**). Im Raster ist der Tag rot umrandet, hinter dem Buchstaben steht ein **!**, die Legende nennt den Grund. Das Blatt **Urlaub planen** markiert ihn genauso. **Ändern oder leeren** öffnet den Tag: Wähle eine andere Art, zum Beispiel Krank, oder **Tag leeren**.

Blättern: mit ‹ und ›, mit den Pfeiltasten oder am Handy durch Wischen. **Heute** und die Taste **T** springen zu heute. Mit dem Kalender-Symbol oben wählst du ein Datum direkt.

## Tage suchen

**Lupe** oben rechts (neben **Synchronisieren**) oder **Zeit → Suche**

Suche und Synchronisieren stehen auf jeder Seite oben rechts an denselben Plätzen, am Handy neben dem **Menü**. Die Suche erreichst du auch über **Zeit → Suche**.

Hier findest du einen Tag wieder:

1. **Text in der Notiz:** ein Wort aus der Notiz des Tages.
2. **Art:** Arbeitstag oder eine Art deiner eingeschalteten Module, zum Beispiel Urlaub oder Krank.
3. **Ort:** Alle, Homeoffice oder Büro (nur, wenn es bei dir beide gibt). Ein Tag mit Homeoffice und Büro gilt als Büro-Tag.
4. **Zeitraum:** Schnellwahl **Dieses Jahr**, **Letzte 12 Monate** (ab Werk) oder **Alle Jahre**, oder eigene Daten unter **Von** und **Bis**.

Die Suche startet beim Tippen und bei jeder Wahl von selbst. Hast du Von oder Bis selbst geändert, tippe **Suchen**.

Die Treffer stehen in einer Kachel „N Tage gefunden“, nach Monaten gruppiert. Je Tag steht eine Zeile wie in Woche und Monat: Datum, Art oder Ort, Gesamtzeit rechts und ein Ausschnitt der Notiz. Ein Tipp öffnet den Tag. Kommst du vom Tag zurück, stehen deine Angaben und das Ergebnis noch da. Die Liste zeigt höchstens 500 Tage, die neuesten zuerst.

## Wochenziel

Das Wochenziel zeigt, wie weit du mit dem Soll der Woche bist:

**Zeit → Woche**, Kachel **Diese Woche**

![Kachel „Diese Woche“ mit Balken, Ist, Soll und Saldo](bilder/wochenziel.jpg)

- Der **Balken** zeigt dein Ist gegen das Soll der ganzen Woche, zum Beispiel „16:36 von 40:00“ und die Prozent daneben. Urlaub, Krank und Gleittage senken das Soll der Woche.
- In der laufenden Woche zeigt ein **Strich** auf dem Balken das Soll bis heute: das Soll von Montag bis einschließlich heute. Als Text steht der Wert nur für Screenreader an der Marke.
- Darunter stehen Ist, Soll und der Saldo der Woche, jeweils für die ganze Woche.

Die Woche zählt Soll und Saldo wie das Gleitzeit-Konto erst ab seinem Beginn (Startwerte, sonst erster Eintrag, spätestens heute). Tage davor zählen nicht. Monat, Jahr und die Monatsdateien zählen das Soll genauso erst ab diesem Tag. Trägst du einen früheren Tag nach, beginnt das Konto ab diesem Tag.

Was heute noch fehlt, zeigt die Kachel **Heute** auf dem Live-Stand:

![Kachel „Heute“ mit laufender Uhr: gearbeitet, Tagessoll, Saldo heute und „Bis … für dein Tagessoll“](bilder/wochenziel-uebersicht.jpg)

- **Uhr läuft:** „Bis 16:12 für dein Tagessoll“. Bleibst du bis dahin, ist dein Tagessoll mit Pause erfüllt. Ist es erreicht, steht „Tagessoll erreicht (+00:20)“.
- **Uhr aus oder Soll heute nicht mehr erreichbar** (etwa nach dem Ende der Regelarbeitszeit oder über der Tagesgrenze): „Noch 03:12 bis Tagessoll“. Läuft die Uhr, zählt der Satz jede Minute herunter.
- Dazu „Saldo heute“.

Die Hauptkachel oben auf dem Live-Stand zeigt bei laufender Uhr den Beginn („Homeoffice seit 08:00 Uhr“), die laufende Zeit, den Hinweis zur [Pflichtpause](#pausen-auf-einen-blick) und die Knöpfe **Gehen** und **Pause**. Ein Satz zum Wochensoll steht nirgends mehr.

Eine Woche ohne Soll (zum Beispiel ganz Urlaub oder Elternzeit) hat keinen Balken. Die Stunden stehen im Zeitformat deiner Einstellung.

## Von Hand nachtragen

Vergessene Tage trägst du im Monat oder in der Woche nach:

1. Tag antippen.
2. Art und Ort in der Kachel **Art des Tages** wählen (siehe [Tag schnell eintragen](#tag-schnell-eintragen)).
3. In der Kachel **Zeiten** unter **Einzelerfassung** **Kommen**, **Gehen** und **Pause** eintragen, oder unter **Tageserfassung** nur die Stunden. Tage ohne Uhrzeiten sind möglich.

![Tag nachtragen mit Kommen, Gehen und Pause in der Einzelerfassung](bilder/tag-kommen-gehen.jpg)

4. Speichern.

**Heute eintragen** auf dem Live-Stand öffnet gleich den heutigen Tag. Arbeitstage ohne Eintrag der letzten 31 Tage meldet [Zu tun](Bedienung-Zu-tun) mit **Nachtragen**. Öffnest du einen Tag im Blatt (auch ohne den Weg über Zu tun) und fehlen noch weitere Arbeitstage, steht neben **Speichern** der Knopf **Speichern und weiter** mit der Zahl der übrigen Tage, zum Beispiel „(noch 3)“. Er speichert und öffnet gleich den nächsten Tag ohne Eintrag. Beim letzten Tag fehlt er.

## Pause

Arbeitszeit = Gehen minus Kommen minus Pause.

- Die **Pausenregel** schreibt eine Mindestpause vor. Ab Werk gilt: über 06:00 Std. mindestens 30 Minuten, auch bei langen Tagen nur diese eine Stufe. Änderbar unter **Einstellungen → Arbeitszeit und Regeln**, Gruppe **Pause und Kappzeit**. Die Hilfe in der App nennt deine Regel.

![Einstellungen „Arbeitszeit und Regeln“ mit der Pausenregel](bilder/pausenregel.jpg)

- Über der Schwelle wächst die Pause anteilig, Minute für Minute: bei 06:20 sind es 20 Minuten, ab 06:30 die vollen 30.
- Es zählen nur Einträge **mit Uhrzeit**. Die Gesamtzeit ist von Kommen bis Gehen aller Einträge, die Lücken dazwischen eingerechnet. Einträge nur mit Stunden gelten als netto, dort zieht die App nichts ab.
- **Lücken zwischen den Einträgen** und **Pausen von Hand** (Feld Pause im Eintrag) zählen auf die Mindestpause an. Nur der fehlende Rest wird abgezogen, nie doppelt.
- **Pausenfeld leer** heißt: nach Pausenregel. Trägst du bei einem Eintrag ausdrücklich **0** ein, bekommt dieser Eintrag keine Pflichtpause. Der Rest geht dann von den anderen Einträgen ab, der letzte zuerst. Haben alle Einträge 0, gilt an dem Tag keine Pflichtpause.
- Der Rest kommt vom **letzten Eintrag**. Reicht dessen Dauer nicht, geht der Abzug rückwärts auf den Eintrag davor. Kein Eintrag wird negativ. Der Abzug zählt zur Art des Eintrags (Homeoffice oder Büro) und damit in die Quote.
- Die Rechnung gilt gleich für Stempeluhr, Pause-Knopf, Blatt, „+ neuer Eintrag“ und Synchronisieren. Bei laufender Uhr rechnet die App den Rest schon ein: Kommst du nach 06:00–12:30 um 13:15 wieder, deckt die Lücke von 45 Minuten die Pause, und der erste Eintrag zeigt keine Pause mehr (Tag, Woche, Monat, Live-Stand). Sie gilt für Tage ab 26.11.2026. Ältere Tage bleiben, wie sie sind.
- Ohne Pausenregel bucht die App keine Pause.

### Pausen auf einen Blick

**Zeit → Tag**

- Eine **Leiste** zeigt den Tag über die Regelarbeitszeit: Homeoffice und Büro in ihren Farben, Lücken schraffiert, die abgezogene Pflichtpause gestreift am Ende ihres Eintrags, Kappzeit grau. Eine Legende nennt die Teile.
- Darunter steht als Text, woraus die Pause besteht (Lücke, Pause von Hand, Pflichtpause) und von welchem Eintrag sie abgeht.
- Die **Pause von Hand** trägst du als hh:mm ein, zum Beispiel 00:30. Etwas anderes lehnt die App ab.
- Keine Leiste haben Tage nur mit Stunden ohne Uhrzeiten, Tage vor dem 26.11.2026 und Tage, die mit anderen Regeln gespeichert wurden. Die Woche zeigt keine Leiste, ein Tipp auf den Tag öffnet sie.
- **Uhr läuft:** Die Hauptkachel und das Blatt der Stempeluhr nennen, wann die Pflichtpause abgeht, zum Beispiel „Noch 00:42 bis zum Abzug von 30 min Pflichtpause“. Danach steht dort „30 min werden abgezogen, außer du machst Pause“.

Beispiele (immer Kommen 06:00, ohne Pause von Hand):

| Einträge | Lücke | Abzug | Ist |
|---|---|---|---|
| Büro 06:00–14:30 | – | 30 | 8:00 |
| Büro 06:00–10:00 und 10:10–14:30 | 10 | Rest 20 vom zweiten Eintrag | 8:00 |
| Büro 06:00–10:00 und 10:30–14:30 | 30 | 0 | 8:00 |
| Büro 06:00–10:00 und 10:45–14:30 | 45 | 0 | 7:45 |
| Büro 06:00–14:30, Pause 0 | – | 0 | 8:30 |
| Büro 06:00–12:30 (Pause 0) und 12:30–16:00 (leer) | 0 | 30 vom zweiten Eintrag | 9:30 |

Je nach Gehen am selben Tag (ein Eintrag ab 06:00):

| Gehen | Gesamt | Abzug | Ist |
|---|---|---|---|
| 12:00 | 6:00 | 0 | 6:00 |
| 12:20 | 6:20 | 20 | 6:00 |
| 12:30 | 6:30 | 30 | 6:00 |
| 16:00 | 10:00 | 30 | 9:30 |

## Kappzeit

**Einstellungen → Arbeitszeit und Regeln**, Gruppe **Pause und Kappzeit**

- Die **Regelarbeitszeit** geht ab Werk von 06:00 bis 20:00. Zeit davor und danach ist **Kappzeit**: Sie verfällt und zählt nicht auf die Pflichtpause an. Das gilt auch mit Genehmigung.
- Die Pflichtpause wird nur auf die Zeit innerhalb der Regelarbeitszeit gerechnet. Liegt die ganze Zeit eines Tages außerhalb der Regelarbeitszeit, gibt es keine Pflichtpause. Liegt nur ein Teil innerhalb, zählt nur dieser Teil.
- Höchstens **10 Stunden** Arbeitszeit netto (nach der Pause) pro Tag (Tagesgrenze: ab Werk 10 Stunden, folgt deiner Einstellung). Was darüber liegt, kappt die App vom letzten Eintrag rückwärts. Eine Fehlermeldung gibt es dafür nicht mehr. Mit dem Haken **Über 10 Stunden freigegeben** (im Blatt der Stempeluhr oder in der Kachel „Zeiten“ des Tages) zählt auch die Zeit darüber.
- Mehr als **24 Stunden** an einem Tag nimmt die App nie an.
- Regelarbeitszeit (Beginn, Ende) und Tagesgrenze lassen sich einstellen und abschalten. Sie gelten für Tage ab 26.11.2026, ältere Tage bleiben.
- Auf der Seite Tag steht unter Soll und Ist zum Beispiel „Kappzeit 0:30 (nach 20:00)“. Im Monatsnachweis und in den Exporten gibt es dafür eine eigene Spalte.

Beispiele (mit 30 Minuten Pause):

| Einträge | Kappzeit | Ist |
|---|---|---|
| Büro 05:00–13:00 | 1:00 (vor 06:00) | 6:30 |
| Büro 06:00–16:30 | 0 | 10:00 |
| Büro 06:00–17:00 | 0:30 (über 10:00 Std.) | 10:00 |
| wie eben, mit „Über 10 Stunden freigegeben“ | 0 | 10:30 |
| Büro 06:00–21:00, ohne Freigabe | 4:30 (1:00 nach 20:00, 3:30 über 10:00 Std.) | 10:00 |

Die Uhr zeigt dir vorher, wann es so weit ist: „10-Stunden-Grenze um 16:30“ bei Kommen 06:00. Bei einer anderen Tagesgrenze heißt es etwa „9-Stunden-Grenze“ oder „Tagesgrenze 9:15 h“. Ist die Tagesgrenze abgeschaltet, steht keine Zeile (siehe [Stempeluhr](#stempeluhr)).

## Gleitzeit-Konto und Freizeitkonto

- **Gleitzeit-Konto:** Ist minus Soll über alle Tage plus dein Anfangsstand. Du siehst es auf dem Live-Stand (Kachel **Gleitzeit** mit dem Verlauf der letzten 3 Wochen) und als Verlauf in der Woche. Stimmt der Stand nicht, trägst du unter **Einstellungen → Person und Startwerte** den richtigen Stand mit Datum ein. Die App rechnet ab dort weiter.
- **Freizeitkonto:** Arbeit am Samstag, Sonntag oder Feiertag zählt nicht zur Gleitzeit, sondern hierhin. Du trägst die Zeit wie gewohnt im Tag ein. Abgebaut wird das Konto mit der Art **Freizeitausgleich** an einem Arbeitstag: Das Tagessoll geht vom Freizeitkonto ab, die Gleitzeit bleibt unberührt. Den Stand siehst du unter **Abwesenheit → Sondertage**, Kachel **Freizeitkonto**: Stand heute, darunter seit Beginn der Konten jeder Tag, an dem du Zeit aufgebaut („Geleistet“) oder genommen hast, mit Summen. Lange Listen kürzt die App auf 20 Zeilen, **Alle zeigen** klappt den Rest auf. Die Kachel **Freizeitkonto** des Live-Stands führt dorthin. Läuft die Stempeluhr an einem freien Tag, zählt das Freizeitkonto auf dem Live-Stand und unter Sondertage mit (Pflichtpause und Kappzeit schon abgezogen). Den Startstand legst du weiter unter **Einstellungen → Person und Startwerte** fest (Knopf **Stand festlegen** in der Kachel). Früher stand das Freizeitkonto nur dort (geändert am 29.11.2026).

![Kachel „Freizeitkonto“ unter Sondertage: Stand, Startsaldo, Listen „Geleistet“ und „Genommen“](bilder/sondertage-freizeitkonto.jpg)

![Gleitzeit-Konto und Freizeitkonto unter Einstellungen, Person und Startwerte](bilder/gleitzeit-freizeitkonto.jpg)

Gleittage sind etwas anderes: ganze freie Tage (siehe [Urlaub](Bedienung-Urlaub#gleittage)).

## Kappung: Wann verfällt Gleitzeit?

**Einstellungen → Arbeitszeit und Regeln**, Kachel **Regeln**, Gruppe **Kappung der Gleitzeit**. Die Übernahme steht in der Kachel **Übernahme der Gleitzeit**

Mit der Kappung verfällt am Stichtag das Plus, das über der Grenze liegt. Minus verfällt nie. Das Freizeitkonto wird nicht gekappt.

- **Kappung der Gleitzeit:** Auswahl **nach Dienstverhältnis**, **an** oder **aus**. Ab Werk steht „nach Dienstverhältnis“: an bei Beamte Bayern (Kachel **Dienstverhältnis**), sonst aus.
- **Stichtag:** ab Werk 30.09.
- **Grenze:** ab Werk 50:00 Std.
- **Genehmigte Übernahme:** Hat dein Dienstherr erlaubt, mehr ins nächste Jahr mitzunehmen, trägst du je Jahr in der Kachel **Übernahme der Gleitzeit** die Stunden ein, mit eigenem Knopf. Sie erhöhen die Grenze für dieses Jahr.
- **Zu tun** warnt 4 Wochen vor dem Stichtag (siehe [Zu tun](Bedienung-Zu-tun)).
- **Erste Kappung im Jahr:** ab Werk 2027, also zum ersten Mal am 30.09.2027. Davor wird nichts gekappt, auch nicht rückwirkend.

Beispiel: Am Stichtag stehen 57:30 Std. auf dem Konto, die Grenze ist 50:00. Das Konto fällt auf 50:00, 7:30 Std. verfallen. Mit einer genehmigten Übernahme von 5:00 Std. gilt die Grenze 55:00, das Konto fällt auf 55:00.

## Gleitzeit-Verlauf

**Zeit → Woche**, Kachel **Gleitzeit-Verlauf** (auch auf den Seiten Tag, Monat und Jahr)

![Kachel „Gleitzeit-Verlauf“ in der Woche mit der Linie der letzten 3 Wochen und den Grenzen](bilder/gleitzeit-verlauf.jpg)

- Die Linie zeigt den Stand deines Gleitzeit-Kontos. Die Kachel zeigt je Seite:
  - **Tag:** die letzten **10 Tage**
  - **Woche:** die letzten **3 Wochen**
  - **Monat:** die letzten **3 Monate**
  - **Jahr:** das ganze Jahr

  Künftige Tage fehlen. Liegt der ganze Zeitraum noch in der Zukunft (etwa ein späterer Monat), steht dort „Dieser Zeitraum liegt noch in der Zukunft.“ Die laufende Uhr zählt nicht mit. Links stehen die Stunden (zum Beispiel „40 h“, „0 h“ und „−40 h“, die Nulllinie ist kräftiger). Beschriftet sind außerdem die zwei gestrichelten Grenzen (zum Beispiel „Grenze +40:00“ und „Grenze −40:00“) und die Achse mit Tagen, Kalenderwochen oder Monaten.
- Unter **Werte als Tabelle** stehen die Zahlen je Woche. Jede Zeile nennt die Kalenderwoche und ihren Zeitraum von Montag bis Sonntag, zum Beispiel „KW 1 · 29.12.2025–04.01.2026“.
- Die Kachel **Gleitzeit** des Live-Stands zeigt denselben Verlauf der letzten 3 Wochen. Die Stunden stehen links nur an der obersten und untersten Stufe und bei 0. Den Zeitraum (zum Beispiel „KW 47“) siehst du unten. Anders als die Kachel auf den Seiten zählt sie die laufende Uhr mit. Ein Tipp darauf öffnet den Gleitzeit-Verlauf in der Woche. Mini-Balken in den Kacheln „Heute“ und „Diese Woche“ gibt es nicht mehr.

Die Grenzen liegen ab Werk bei 40 Stunden Plus und 40 Stunden Minus, änderbar von 0 bis 999 unter **Einstellungen → Arbeitszeit und Regeln**, Gruppe **Hinweise** („Hinweis ab Plus (Stunden)“ und „Hinweis ab Minus (Stunden)“). 0 heißt: kein Hinweis für diese Richtung und keine Grenzlinie im Gleitzeit-Verlauf. Einen alten Wert Minus 0 hat die App auf den Plus-Wert umgestellt. Liegt das Konto über der Plus- oder unter der Minus-Grenze, steht ein Hinweis in [Zu tun](Bedienung-Zu-tun). Genau auf der Grenze gibt es keinen.

![Einstellungen mit „Hinweis ab Plus (Stunden)“ und „Hinweis ab Minus (Stunden)“](bilder/gleitzeit-grenzen.jpg)
