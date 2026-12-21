# Daten & Sync

## Sicherung

![Daten → Sicherung: Kacheln „Sichern“ und „Wiederherstellen“](bilder/sicherung.jpg)

Die Sicherung ist eine Kopie deiner Daten. Du findest sie unter **Daten → Sicherung**. Was die App selbst sichert, hängt von der Fassung ab:

| Fassung | Von selbst | Von Hand |
|---|---|---|
| Windows | beim ersten Start eines Tages eine Kopie im Datenordner, die letzten sieben bleiben | **Sicherung herunterladen** (Datenbank als Datei) |
| Android | verschlüsselt in einen Ordner deiner Wahl (siehe [Verschlüsselte Sicherung](#verschlüsselte-sicherung-android-und-web-app)) | **Jetzt sichern**, **Sicherung herunterladen** |
| iPhone, iPad und Browser | nichts außerhalb des Browsers | **Sicherung erstellen** und als Datei speichern ([Anleitung](iPhone-iPad-Browser#sichern)) |
| Server (Docker) | jede Nacht um 03:10 Uhr je Person, die letzten sieben bleiben | **Sicherung herunterladen** |

Eine Kopie auf demselben Gerät hilft nicht, wenn das Gerät kaputtgeht. Lege die heruntergeladene Datei darum woanders ab, zum Beispiel auf einem USB-Stick oder in deinem Cloud-Speicher.

**Wenn die Sicherung scheitert** (Windows, Android, Server): Klappt die tägliche Sicherung nicht, zeigt die Seite **Sicherung** oben eine rote Meldung. Ein Beispiel: „Nachtsicherung am 30.11.2026, 03:10 fehlgeschlagen. Ordner „sicherung“ im Datenordner prüfen (Rechte, freier Platz).“ Auch „Zu tun“ meldet es sofort in Rot, selbst mit Synchronisieren.

- Prüfe, ob der Ordner `sicherung` im Datenordner beschreibbar ist und ob genug Platz frei ist. Beim Server (Docker) siehe [Fragen und Fehler](Server-Docker-Fragen-und-Fehler#server-und-container).
- Die App läuft trotzdem weiter und versucht es beim nächsten Start erneut.
- Lade bis dahin von Hand eine Sicherung herunter.

**Probe der Sicherung:** Nach jeder automatischen Sicherung spielt die App sie zur Probe in eine Wegwerf-Datenbank ein. Die Seite **Sicherung** nennt die letzte Probe. Scheitert sie, steht das rot dort und in **Zu tun**. Starte dann **Daten prüfen**. Die App probt erneut beim nächsten Start und nach der nächsten Nachtsicherung. Die Probe gibt es nicht in der Web-App ohne Server.

![Zeile „Letzte Probe der Sicherung“: 18.11.2026, 03:11, in Ordnung](bilder/sicherung-probe-ok.jpg)

![Rote Meldung: Letzte Probe der Sicherung am 18.11.2026, 03:11 fehlgeschlagen, mit dem Rat, „Daten prüfen“ zu starten und die App neu zu starten](bilder/sicherung-probe-fehler.jpg)

**Wiederherstellen:** Schritt für Schritt unter [Wiederherstellen Schritt für Schritt](#wiederherstellen-schritt-für-schritt).

**Erinnerung:**

- Ohne Synchronisieren erinnert [Zu tun](Bedienung-Zu-tun) an die Sicherung. Ab Werk ist der Hinweis gelb nach 60 Tagen ohne Sicherung und rot nach der dreifachen Zeit, frühestens nach 180 Tagen. Die Gelb-Grenze änderst du unter **Einstellungen → Arbeitszeit und Regeln** („Erinnerung an Sicherung nach … Tagen“). Hast du noch nie gesichert, kommt der Hinweis, sobald dein erster Eintrag so lange zurückliegt.

  ![Live-Stand mit der Kachel „Zu tun“: Letzte Sicherung vor 61 Tagen, Knopf „Jetzt sichern“](bilder/sicherung-erinnerung-zutun.jpg)

- In der Web-App zeigt die App zusätzlich oben ein Band mit **Jetzt sichern**, sobald Einträge da sind. Das Band sagt:
  - „Noch nie gesichert“, solange du noch nie eine Sicherungsdatei gespeichert hast.
  - Sonst „Seit … Tagen nicht gesichert“ nach der eingestellten Zahl Tage (0 = 60). Rot wird es ab dem Dreifachen, mindestens 180 Tage, wie unter Zu tun.
  - Mit eingerichtetem Synchronisieren fehlt das Band. Die App synchronisiert dann von selbst: beim Öffnen, nach Änderungen und regelmäßig.
  - Auf dem Live-Stand fehlt das Band, wenn [Zu tun](Bedienung-Zu-tun) die Sicherung schon meldet.

  ![Band oben in der Web-App: „Noch nie gesichert“ mit Knopf „Jetzt sichern“](bilder/sicherung-band-webapp.jpg)

## Wiederherstellen Schritt für Schritt

So stellst du eine Sicherung wieder her. Du findest es unter **Daten → Sicherung**, Kachel „Wiederherstellen“.

1. **Sicherung herunterladen** tippen und die Datei aufheben. So hast du einen Weg zurück, den du selbst in der Hand hast.
2. Tippe bei „Wiederherstellen“ auf **Datei auswählen** und wähle die Sicherung. Windows und Server nehmen hier `.db`. Die Android-App und die Web-App nehmen auch die verschlüsselte Sicherung `.zsich`.
3. **Wiederherstellen …** tippen und mit **Alles ersetzen** bestätigen. Alle Einträge und Einstellungen kommen dann aus der Sicherung.

   ![Rückfrage vor dem Wiederherstellen: „Alle Einträge und Einstellungen ersetzen?“ mit Dateiname, „Alles ersetzen“ und „Abbrechen“](bilder/sicherung-wiederherstellen-rueckfrage.jpg)

4. Die App prüft die Datei vorher. Ist sie beschädigt, abgeschnitten oder keine Sicherung dieser App, lehnt sie ab. Deine Daten bleiben dann, wie sie sind.
5. Danach meldet die App, wie viele Tage sie eingespielt hat. Sieh dir einen bekannten Tag und die Seite **Jahr** an und starte [Daten prüfen](#daten-prüfen).
6. Synchronisierst du, gilt der eingespielte Stand danach auf allen Geräten. Die anderen Geräte übernehmen ihn beim nächsten Synchronisieren. Tage, die es in der Sicherung nicht gibt, verschwinden auch dort. Hat ein anderes Gerät inzwischen etwas geändert, das dieses Gerät noch nicht kannte, erscheint das als Konflikt. Dann entscheidest du selbst.
7. Lief gerade eine Stempeluhr, beendet das Wiederherstellen sie. Die App meldet dann: „Die laufende Stempeluhr (seit hh:mm Uhr) ist beendet. Bitte die Zeit seit dem Kommen nachtragen.“
8. Falsche Sicherung erwischt? Unter **Stand vor dem letzten Wiederherstellen** lädst du den Stand davor herunter und spielst ihn genauso wieder ein.

**Üben:** Spiele die Sicherung aus Schritt 1 gleich wieder ein. Es ändert sich nichts, und du kennst den Weg, wenn es darauf ankommt. In der Demo und über die freigegebene Oberfläche gibt es das Wiederherstellen nicht.

**Was die App annimmt:** Sicherungen aus jeder Version seit der ersten (15.11.2026). Ältere Datenbanken stellt sie beim Einspielen selbst um. Eine Sicherung aus einer neueren App lässt sich nur mit einer gleich neuen oder neueren App wiederherstellen.

**Was die App ablehnt:**

- Dateien anderer Programme, zum Beispiel Exporte als PDF, Excel oder CSV
- beschädigte oder abgeschnittene Dateien
- veränderte verschlüsselte Sicherungen (.zsich)
- Datenbanken mit fremden Tabellen oder Regeln
- Tage mit unmöglichen Werten (mehr als 24 Stunden, Datum vor 1970 oder nach 2200)
- Dateien über 5 MB („Die Datei ist zu groß (höchstens 5 MB).“)

Den Grund nennt die Meldung in einfachen Worten.

Eine verschlüsselte `.zsich`-Datei spielst du in der Android-App und in der Web-App genauso ein:

1. Wähle in der Kachel **Wiederherstellen** mit **Datei auswählen** die Datei.
2. Gib im Feld „Passwort der Sicherung“ das Passwort ein.
3. Tippe auf **Wiederherstellen …**.

Die Android-App stellt außerdem aus dem gewählten Ordner wieder her (Abschnitt „Sicherung aus dem Ziel“, **Aus Sicherung wiederherstellen …**).

## Papierkorb

Löschst du einen Tag oder einen Eintrag, legt die App ihn in den Papierkorb. Dort bleibt er **30 Tage**.

Du findest ihn unter **Daten → Sicherung**, Kachel **Prüfen**, Abschnitt **Gelöschte Tage (Papierkorb)**.

- Bei jedem Eintrag steht, wann er entfernt wird („wird am 28.12.2026 entfernt“).
- **Wiederherstellen** holt den Tag zurück. Ist der Tag inzwischen neu belegt, ändert die App nichts und sagt es. Verstößt der alte Stand gegen eine Regel (zum Beispiel die Zahl der Gleittage), holt die App ihn nicht zurück.
- **Endgültig löschen** entfernt einen Eintrag sofort, nach einer Rückfrage. Das lässt sich nicht rückgängig machen. In Sicherungsdateien, die du vorher gemacht hast, steht er weiter. Schlägt das Löschen fehl, nennt die Meldung den Tag mit Datum.
- Nach 30 Tagen räumt die App den Eintrag selbst weg. Sie räumt einmal am Tag auf, auch wenn du nichts änderst. Höchstens 500 Einträge bleiben.
- Nach der Nachtsicherung verdichtet die App die Datenbank, wenn viel Platz frei geworden ist. Das gibt Speicher zurück und ändert keine Daten.
- Der Papierkorb liegt nur auf diesem Gerät. Er wird nicht synchronisiert und kommt nicht mit einer eingespielten Sicherung. Das Wiederherstellen eines Tages ist aber eine normale Änderung und wird synchronisiert.
- Ist das Modul Sicherung aus, fehlt auch der Papierkorb.

**Alles zurücksetzen** (**Einstellungen → Module und Profile**) setzt die App auf Anfang. Auch dann sichert die App vorher.

![Einstellungen → Module und Profile mit dem Knopf „Alles zurücksetzen“](bilder/alles-zuruecksetzen.jpg)

Synchronisieren ersetzt die Sicherung nicht: Ein gelöschter Tag ist auf allen Geräten gelöscht ([warum](Synchronisieren#synchronisieren-ersetzt-keine-sicherung)).

## Verschlüsselte Sicherung (Android und Web-App)

Die Android-App und die Web-App ohne Server legen eine **verschlüsselte** Kopie aller Daten an (AES-256).

- Die Android-App legt sie in einen Ordner deiner Wahl, zum Beispiel in deinen Cloud-Speicher (Google Drive).
- Die Web-App erstellt sie mit **Sicherung erstellen**. Mit **Neueste Sicherung als Datei speichern** legst du sie außerhalb der App ab, etwa in iCloud Drive.

Du findest es unter **Daten → Sicherung**, Kachel **Sichern**, Abschnitte „Verschlüsselte Sicherung“ und „Passwort der Sicherung“.

![Android: Kachel „Sichern“ mit „Verschlüsselte Sicherung“ und „Passwort der Sicherung“, automatisch sichern](bilder/sicherung-verschluesselt-android.jpg)

1. Tippe auf **Cloud-Ordner wählen** und wähle in der Ordnerauswahl des Geräts einen Ordner. Die App darf nur in diesen einen Ordner schreiben. Die Übertragung in die Cloud macht dein Gerät, nicht die App. Derselbe Ordner gilt fürs [Synchronisieren](Synchronisieren#cloud-ordner). Die Wahl schaltet dort **Automatisch synchronisieren** ein, außer du hast den Schalter schon selbst ausgeschaltet.
2. Trage unter „Passwort der Sicherung“ ein Passwort ein (mindestens 12 Zeichen), wiederhole es und tippe auf **Passwort festlegen**. Ein älteres, kürzeres Passwort (ab 8 Zeichen) gilt weiter, wenn es zu deinen vorhandenen Sync-Dateien passt. Notiere es an einem sicheren Ort. Synchronisierst du, ist es zugleich das Sync-Passwort.
3. Schalte **Automatisch sichern** ein (geht erst mit Passwort) und wähle unter **Wie oft**: täglich, wöchentlich oder bei jeder Änderung. Hat sich nichts geändert, entsteht keine neue Datei.
4. Wähle unter **Aufbewahren**, wie viele Sicherungen bleiben: 3, 7, 14 oder 30. Ältere löscht die App selbst, aber nur die dieses Geräts.

**Jetzt sichern** sichert sofort. **Aus Sicherung wiederherstellen** ersetzt alle Daten durch den gewählten Stand. Den jetzigen Stand sichert die App vorher.

**Ohne das Passwort ist die Sicherung nicht lesbar.** Es wird nirgends gespeichert. Niemand kann es zurücksetzen, auch nicht der Hersteller der App. Schlägt eine Sicherung fehl (kein Netz, Speicher voll), steht der Grund in der Kachel. Die Daten in der App bleiben unverändert. Die App versucht es nach einer Viertelstunde wieder.

Ein neues Handy und die Google-Sicherung: [Android: Sichern](Android#sichern) und [Datenschutz](Datenschutz#android-und-die-google-sicherung).

## Daten prüfen

Der Knopf **Daten prüfen** prüft alle deine Einträge. Du findest ihn unter **Daten → Sicherung**, Kachel **Prüfen**. Er ändert nichts. Er sucht:

- Gehen vor Kommen, nur Kommen ohne Gehen, Kommen nach 23:59, Gehen nach 48:00 oder eine Pause über 10 Stunden oder länger als der Eintrag
- doppelt belegte Tage: eine ganztägige Art und dazu Arbeitszeit, oder zwei Fassungen nach dem Synchronisieren
- Arbeitszeit, Urlaub, Gleittag oder Familientag an einem Feiertag oder eigenen freien Tag
- Urlaub, Gleittag oder Familientag in einer Zeit ohne Stunden, etwa in der Elternzeit
- Dienstbefreiung an einem freien Tag, stundenweise Dienstbefreiung an einem Tag mit ganztägiger Art, oder mehr stundenweise Dienstbefreiung als Tagessoll minus gearbeitete Zeit
- Einträge, die sich mit der laufenden Stempeluhr überschneiden. Sie kommen per Synchronisieren von einem anderen Gerät. Ändere den Tag, sonst lehnt **Gehen** die doppelte Zeit ab.
- eine Stempeluhr, die beim Synchronisieren weichen musste, weil auf einem anderen Gerät schon eine Uhr lief. Es gilt das frühere Kommen. Der Fund bleibt, bis du die Zeit nachgetragen oder ihn ignoriert hast.
- mehr Urlaub als Anspruch und Übertrag, oder mehr Angesparter Urlaub als auf dem Konto

Jeder Fund ist ein Link zum Tag oder zur Seite. Arbeit am Wochenende ist kein Fund, sie gehört aufs Freizeitkonto. Die App zeigt höchstens 500 Funde.

![Ergebnis von „Daten prüfen“ mit fünf Funden, jeder als Link zum Tag oder zur Seite](bilder/daten-pruefen-funde.jpg)

Solche Einträge kann die Eingabe nicht immer verhindern. Sie kommen zum Beispiel per Synchronisieren, durch einen Import oder aus einer alten Sicherung. Vor dem Sichern lohnt sich ein Blick.

**Fund ausblenden:** Manche Funde sind gewollt, zum Beispiel ein alter Urlaubstag zu viel. Tippe daneben auf **Nicht mehr anzeigen**. Der Fund verschwindet aus der Liste.

- Unter der Liste steht dann **1 ignoriert – anzeigen**. Tippe darauf, dann siehst du die ausgeblendeten Funde.
- Mit **Wieder anzeigen** holst du einen Fund zurück in die Liste.
- Das Ausblenden ist eine Einstellung. Sie gilt auf allen deinen Geräten und ist in der Sicherung dabei.
- Ändert sich der Fund, zum Beispiel die Zahl der Urlaubstage, erscheint er wieder.
- Sind alle Funde ausgeblendet, sagt die Kachel das: „Keine offenen Auffälligkeiten“ und wie viele Funde ausgeblendet sind.

## App prüfen

Die App rechnet einen festen Satz erfundener Tage durch und vergleicht mit Werten, die von Hand gerechnet sind. Stimmt alles, meldet sie: „Alle Werte stimmen.“ Du findest es unter **Daten → Sicherung**, Kachel **Prüfen**: **Erweitert** aufklappen, dann **App prüfen**.

![„App prüfen“ mit dem Ergebnis „Alle Werte stimmen.“](bilder/app-pruefen-ok.jpg)

Die Prüfung läuft in einer eigenen Datenbank nur im Speicher. Deine Daten fasst sie nicht an. Jede Fassung der App liefert dasselbe Ergebnis.

## Fehlerprotokoll

Du findest es unter **Einstellungen → Über die App**. Das Fehlerprotokoll zeigt die letzten 50 unerwarteten Fehler dieses Geräts, jeweils mit Zeit, Seite, kurzem Text, Version und Fassung.

- Es bleibt auf diesem Gerät. Die App sendet nichts.
- Zeiten, Daten, Pfade, Adressen und zitierte Texte fallen vorher weg.
- **Kopieren** legt die Liste in die Zwischenablage, zum Beispiel für eine Fehlermeldung an den Entwickler. **Leeren** löscht sie nach einer Rückfrage.

## Neue Version installieren (Windows und Android)

Die Windows- und die Android-App aktualisieren sich selbst. Sie fragen bei GitHub nach der Nummer der neuesten Version:

- täglich, solange „Updates automatisch installieren“ an ist
- sonst alle 30 Tage
- nach einer Fehlantwort am nächsten Tag erneut

Beides ist ab Werk an. Du änderst es unter **Einstellungen → Über die App**, Kachel **Neue Version**, mit den Schaltern „Nach einer neuen Version fragen“ und „Updates automatisch installieren“. Sofort prüfen kannst du mit dem Knopf **Jetzt auf Update prüfen**.

![Einstellungen → Über die App, Kachel „Neue Version“ mit den Schaltern „Nach einer neuen Version fragen“ und „Updates automatisch installieren“](bilder/neue-version-schalter.jpg)

1. Gibt es eine neuere Version, lädt die App sie still im Hintergrund, nur von GitHub und höchstens 64 MiB.
2. Vor dem Installieren prüft sie Größe, Prüfsumme und die Signatur des Entwicklers.
   - Die Signatur gilt, wenn sie mit dem Schlüssel des Entwicklers oder mit dessen Ersatzschlüssel für den Notfall gemacht ist (ab der Version nach 20261216.0028).
   - Vor jeder Prüfung macht die App einen Selbsttest der Prüfung mit einem guten und einem falschen Fall. Die Prüfbibliothek lädt sie nur von festen Orten der App.
   - Sie nimmt nur eine neuere Version, nie eine ältere.
3. Beim nächsten Start installiert sie die neue Version. Danach steht einmal „Neue Version installiert“. Deine Daten bleiben.
4. Nicht warten? In der Kachel **Neue Version** steht „Version … ist geladen und geprüft.“ mit dem Knopf **Jetzt installieren**.

So läuft es je Gerät:

- **Windows:** Die App tauscht ihren Ordner beim Start aus. Startet die neue Version nicht, kehrt sie zur alten zurück. Ist der Ordner der App nicht beschreibbar, installiert sie nichts. Dann gilt der Weg von Hand unten ([Windows: Neue Version installieren](Windows#neue-version-installieren)).
- **Android:** Du erlaubst der App einmal „Unbekannte Apps installieren“. Fehlt die Erlaubnis, zeigt die App einen Hinweis mit **Einstellung öffnen**.
  - Ab Android 12 läuft das Update danach ohne Rückfrage.
  - Android 7 bis 11 fragt bei jedem Update mit einer Rückfrage des Systems. Tippst du dort **Abbrechen**, bleibt die alte Version. Die App fragt für diese Version erst wieder mit **Jetzt installieren** ([Android: Neue Version installieren](Android#neue-version-installieren)).

**Das erste Update von Hand:** Die Versionen 20261206.2055 und älter können sich noch nicht selbst aktualisieren. Das Update auf die erste Version mit Selbst-Update machst du einmal von Hand.

Auch wenn „Updates automatisch installieren“ aus ist oder das Installieren nicht klappt, steht die neue Version in [Zu tun](Bedienung-Zu-tun), zum Beispiel „Version 20261201.0900 ist erschienen. Du hast 20261118.1825.“ Dann öffnet **Jetzt aktualisieren** die Datei der neuen Version im Browser (Windows: `Zeiterfassung-Windows.zip`, Android: `Zeiterfassung-Android.apk`).

   ![Kachel „Zu tun“: neue Version erschienen, Knopf „Jetzt aktualisieren“](bilder/neue-version-zutun.jpg)

So installierst du von Hand:

- **Windows:** Beende die App. Entpacke die neue `Zeiterfassung-Windows.zip` in einen eigenen, neuen Ordner in deinem Benutzerprofil und starte dort `Zeiterfassung.exe`. Entpacke nicht über die alte Fassung, nicht auf einen USB-Stick und nicht in einen Ordner, in den andere schreiben dürfen. Lösche den alten Ordner danach. Deine Daten bleiben erhalten.
- **Android:** Öffne die neue `Zeiterfassung-Android.apk` und installiere sie über die alte App. Deinstalliere die alte App nicht vorher.

Nutzt ein anderes Gerät beim Synchronisieren schon eine neuere Version, sagt „Zu tun“ das auch. Dafür braucht die App keine Verbindung zu GitHub. Bring alle Geräte auf dieselbe Version.

## Neue Version (Web-App)

Die Web-App (iPhone, iPad, Browser) und die App am eigenen Server schauen bei ihrer eigenen Adresse nach, und zwar beim Zurückkehren in die App und alle 15 Minuten. Die Web-App fragt nicht bei GitHub. Am eigenen Server (Docker) fragt zusätzlich nur ein Admin bei GitHub nach der neuesten Version, alle 30 Tage oder mit **Jetzt auf Update prüfen**. Der Server installiert nichts. **Jetzt aktualisieren** öffnet die Datei `Zeiterfassung-Server-Docker.zip`.

1. Gibt es eine neue Version, meldet die App kurz „Es gibt eine neue Version der App. Bitte neu laden.“
2. Oben über der Seite steht das Band **Neue Version bereit** · „In diesem Fenster läuft noch die alte Fassung“.

   ![Web-App am Handy: Band „Neue Version bereit“ mit Knopf „Neu laden“](bilder/neue-version-webapp.jpg)

3. **Neu laden** tippen. Die App wartet, bis alles gespeichert ist, und lädt dann die neue Version.

Offene Eingaben und Blätter bleiben bis dahin stehen. Deine Daten bleiben. Installieren musst du nichts. Synchronisierst du, bring auch die anderen Geräte auf dieselbe Version.

## Synchronisieren

![Daten → Synchronisieren, aufgeklappt „Anderen Speicherort einrichten“: Liste „So synchronisiert diese Fassung“ (Server)](bilder/synchronisieren.jpg)

Synchronisieren heißt: Alle deine Geräte haben denselben Stand. Unter Windows und Android führt dich die App in vier Schritten durch die Einrichtung. In der Web-App und am Server (Docker) stehen die Felder direkt auf der Seite. Du findest es unter **Daten → Synchronisieren**.

1. **Speicherort wählen:** Cloud-Ordner, eigener Server, ein anderes Gerät per Code koppeln, dieses Gerät als Speicherort oder GitHub. Du siehst nur, was dein Gerät kann.
2. **Angaben eintragen:** zum Beispiel den Ordner, die Adresse des Servers oder Repo und Token.
3. **Sync-Passwort** festlegen: mindestens 12 Zeichen, auf allen Geräten dasselbe. Damit sind die Sync-Dateien verschlüsselt (AES-256).
4. **Erster Lauf:** Die App synchronisiert und zeigt das Ergebnis.

Die Seite hat oben die Kachel „Mit anderen Geräten synchronisieren“ mit Wegen, Passwort und „Jetzt synchronisieren“. Darunter steht je Thema eine eigene Kachel: Konflikte, Cloud-Ordner, Eigener Server als Speicherort, Im selben Netz, GitHub als Speicherort und Geräte koppeln.

- Ist noch kein Speicherort eingerichtet, stehen die Kacheln der Speicherorte über der Kachel „Mit anderen Geräten synchronisieren“. Unter **Jetzt synchronisieren** steht der Grund, warum der Knopf noch gesperrt ist.
- Ist ein Speicherort eingerichtet, steht oben die Statuszeile mit **Jetzt synchronisieren**, darunter die eingerichteten Speicherorte. Die Liste der Wege und die übrigen Speicherorte findest du dann unter **Anderen Speicherort einrichten**.
- Ein Fehler beim Speichern einer Angabe steht am Feld.

Danach läuft es von selbst:

- nach Änderungen (die Web-App auch sofort beim Sperren des Handys)
- beim Öffnen
- beim Zurückkehren in die App, höchstens einmal je Minute
- sonst alle 10 Minuten (Windows und Android prüfen den eigenen Server und GitHub jede Minute und gleichen sofort ab, wenn sich etwas geändert hat)
- nach einem Fehlschlag, der von selbst vergeht, nach 1, 5 und 15 Minuten, danach wieder im normalen Takt

Die Wolke zeigt keine Uhrzeit mehr; Grün, Gelb (wartet auf den nächsten Sync) und Rot sind unter [Wann synchronisiert wird](Synchronisieren#wann-synchronisiert-wird) erklärt. Die Web-App synchronisiert nur, solange sie offen ist. Eilt es, tippe auf das Sync-Symbol oben oder auf **Jetzt synchronisieren**.

Alles Schritt für Schritt:

- [Synchronisieren: Überblick](Synchronisieren): welcher Weg, Konflikte, Gerät entfernen, abschalten
- [Synchronisieren über GitHub](GitHub-Synchronisieren): für Windows, Android, die Web-App von GitHub Pages und den Server (Docker). Einen eigenen Server brauchst du dafür nicht
- [Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren): mit dem eigenen Server
