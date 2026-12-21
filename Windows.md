# Windows

Die Zeiterfassung als eigenes Programm für Windows. Keine Installation, kein Admin-Recht, kein Konto. Deine Daten bleiben auf dem Rechner.

## Installieren

Du brauchst Windows 10 oder 11 mit 64 Bit. Geprüft ist die App unter Windows 11.

1. `Zeiterfassung-Windows.zip` aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) laden.
2. Die Zip in einen eigenen, neuen Ordner in deinem Benutzerordner entpacken, zum Beispiel `Dokumente\Zeiterfassung`. Nicht auf einen USB-Stick und nicht in einen Ordner, in den andere schreiben dürfen.
3. Im entpackten Ordner `Zeiterfassung\Zeiterfassung.exe` doppelklicken.
4. Beim ersten Start warnt Windows „Der Computer wurde durch Windows geschützt“, weil die Datei nicht mit einem gekauften Zertifikat signiert ist. **Weitere Informationen** klicken, dann **Trotzdem ausführen**.
5. Die App öffnet ihr eigenes Fenster. Die Anzeige kommt von WebView2, das in Windows schon enthalten ist.
6. Beenden: Fenster schließen. Jede Eingabe ist sofort gespeichert.

Öffnet sich statt des App-Fensters der Browser, steht die Abhilfe unter [Fragen und Fehler](#fragen-und-fehler).

## Einrichten

Beim ersten Start zeigt der Live-Stand die Kachel „Erster Start“.

1. „Nutzt du die App schon auf einem anderen Gerät?“: **Nein, neu beginnen**. Hast du die App schon woanders, wähle **Ja, Daten holen**. Dann holst du alles per Synchronisieren, Regeln inklusive (siehe [Synchronisieren](#synchronisieren)).

   ![Kachel „Erster Start“ mit der Frage „Nutzt du die App schon auf einem anderen Gerät?“ und den Knöpfen „Nein, neu beginnen“ und „Ja, Daten holen“](bilder/einrichtung-anderes-geraet.jpg)

2. „Wie arbeitest du?“ (nur wenn mindestens zwei Vorlagen eingeschaltet sind): **Nur Zeiterfassung**, **Mit Homeoffice-Grenze** oder **Büro + Homeoffice** wählen. Danach geht es von selbst weiter.

   ![Startfrage „Wie arbeitest du?“ in einer neuen App](bilder/startfrage.jpg)

3. Bundesland wählen (für die Feiertage).
4. Stunden pro Woche, Arbeitstage und Dienstverhältnis (bestimmt die Frist für den Resturlaub) eintragen. Vorlagen wie Vollzeit 40 Std. füllen nur Stunden und Tage.
5. Nur bei „Mit Homeoffice-Grenze“: die Grenze in Prozent eintragen.
6. Urlaubstage pro Jahr eintragen.
7. „Seit wann erfasst du hier?“: **Ab heute** oder **Seit Jahresbeginn** wählen, dann **Fertig**. **Fertig, dann zu den Startwerten** speichert und öffnet gleich die Startwerte (dein Stand dieses Jahres bis gestern).

Mit **Weiter** und **Zurück** wechselst du die Schritte. **Überspringen** beendet die Einrichtung, dann gelten die Regeln der Vorlage. Alles lässt sich danach unter **Einstellungen** ändern.

Erst ausprobieren? Auf dem leeren Live-Stand **Mit Beispieldaten ausprobieren**. Die Demo nutzt eine eigene Datenbank mit zufälligen Tagen, passend zu deinen Regeln. **Demo beenden** führt zurück, deine Daten bleiben unberührt.

Gleitzeit-Stand, Urlaub und Regeln genau einstellen: [Erste Schritte](Bedienung-Erste-Schritte).

## Bedienen

- Die App startet mit dem **Live-Stand**. Welche Kacheln sie zeigt, legst du unter **Einstellungen → Aussehen** fest ([Kacheln anpassen](Bedienung-Erste-Schritte#kacheln-anpassen)).
- **Stempeluhr** auf dem Live-Stand: Kommen und Gehen, die Pause im Blatt der Stempeluhr. Oder Tage im **Monat** von Hand eintragen.
- **Hilfe:** **Hilfe** in der Seitenleiste öffnet die Hilfe zu dieser Seite beim passenden Abschnitt. Oben in der Hilfe sucht ein Suchfeld über alles.

  ![Die Seitenleiste mit dem Eintrag Hilfe](bilder/symbolleiste-hilfe.jpg)

- **Oben im Kopf** stehen rechts **Suche**, **Synchronisieren** (wenn eingerichtet; Wolke: grün = alles synchron, gelb = wartet auf den nächsten Sync, rot = etwas zu tun), **Helle/Dunkle Darstellung** und **Heute** (öffnet den heutigen Tag). Sie stehen auf jeder Seite an denselben Plätzen.
- **Zu tun** auf dem Live-Stand sagt, was fehlt: Sicherung, Attest, neue Version.
- Seiten, die du nicht brauchst, schaltest du unter **Einstellungen → Module und Profile** ab.

Mehr dazu, in der Reihenfolge der Hilfe: [Erste Schritte](Bedienung-Erste-Schritte), [Zeiten und Stempeluhr](Bedienung-Zeiten-und-Stempeluhr), [Zu tun](Bedienung-Zu-tun), [Urlaub](Bedienung-Urlaub), [Krank](Bedienung-Krank), [Homeoffice-Quote](Bedienung-Homeoffice-Quote), [Exporte](Bedienung-Exporte), [Daten & Sync](Bedienung-Daten-und-Sync), [Einstellungen](Bedienung-Einstellungen).

## Sichern

- Die App legt beim **ersten Start eines Tages** eine Sicherung im Datenordner an. Die letzten sieben bleiben. Diese Kopie liegt auf demselben Rechner und hilft nicht, wenn der Rechner kaputtgeht.
- Unter **Daten → Sicherung** lädt **Sicherung herunterladen** die komplette Datenbank als Datei. Lege sie außerhalb des Rechners ab, zum Beispiel auf einem USB-Stick oder in deinem Cloud-Speicher.

  ![Daten → Sicherung: Kacheln „Sichern“ und „Wiederherstellen“](bilder/sicherung.jpg)
- **Wiederherstellen**: Kachel „Wiederherstellen“, **Datei auswählen** (`.db`), dann **Wiederherstellen …**. Den jetzigen Stand sichert die App vorher automatisch.
- Eine Sicherung mit unmöglichen Tagen (zum Beispiel mehr als 24 Stunden) nimmt die App nicht an. Deine Daten bleiben dann unverändert.
- **Zu tun** erinnert ohne Synchronisieren: gelb ab Werk nach 60 Tagen ohne Sicherung, rot nach dreimal so vielen Tagen, frühestens nach 180. Die Gelb-Grenze ist unter **Einstellungen → Arbeitszeit und Regeln** änderbar.
- **Daten prüfen** (gleiche Seite) sucht Fehler in deinen Einträgen und ändert nichts. Vor dem Sichern lohnt sich ein Blick.

  ![Daten → Sicherung nach „Daten prüfen“: Liste mit gefundenen Fehlern, jeder mit Sprung zum betroffenen Tag](bilder/daten-pruefen.jpg)

- **Alles zurücksetzen** (Einstellungen → Module und Profile) sichert ebenfalls vorher.

Eine verschlüsselte Kopie außer Haus geht auch mit nur einem Gerät: [Synchronisieren über GitHub](GitHub-Synchronisieren). Synchronisieren ersetzt die Sicherung nicht: Ein gelöschter Tag ist auf allen Geräten gelöscht ([warum](Synchronisieren#synchronisieren-ersetzt-keine-sicherung)).

## Synchronisieren

Mehrere Geräte auf denselben Stand bringen: unter **Daten → Synchronisieren**. Die App führt in vier Schritten: Speicherort wählen, Angaben eintragen, Sync-Passwort festlegen, erster Lauf. Auf Windows gibt es diese Wege:

![Daten → Synchronisieren: Liste „So synchronisiert diese Fassung“](bilder/sync-desktop-server.jpg)

| Weg | Anleitung |
|---|---|
| GitHub (eigenes Repo, von überall) | [Synchronisieren über GitHub](GitHub-Synchronisieren) |
| Eigener Server (Docker) | [Windows und Android mit dem Server verbinden](Server-Docker-Synchronisieren#windows-und-android-mit-dem-server-verbinden) |
| Cloud-Ordner: in der Kachel „Cloud-Ordner“ den ganzen Pfad eintragen | [Cloud-Ordner](Synchronisieren#cloud-ordner) |
| Per Code mit einem anderen Gerät (gleiches WLAN oder VPN) | [Koppeln per Code](Synchronisieren#koppeln-per-code) |
| Dieses Gerät als Speicherort für die anderen im Netz | [Speicherort im eigenen Netz](Synchronisieren#speicherort-im-eigenen-netz) |
| iPhone oder iPad bedient diesen Rechner, ohne Synchronisieren | [iPhone am Windows-Rechner bedienen](Synchronisieren#iphone-am-windows-rechner-bedienen) |

Welcher Weg passt, wann synchronisiert wird und was bei Konflikten passiert: [Synchronisieren](Synchronisieren).

## Neue Version installieren

Die App aktualisiert sich selbst. Sie lädt eine neuere Version still im Hintergrund und prüft sie. Beim nächsten Start tauscht sie ihren Ordner aus. Startet die neue Version nicht, läuft wieder die alte. Einzelheiten: [Neue Version installieren](Bedienung-Daten-und-Sync#neue-version-installieren-windows-und-android).

Von Hand installierst du nur in diesen Fällen:

- das erste Update von 20261206.2055 oder älter,
- wenn „Updates automatisch installieren“ aus ist,
- wenn der Ordner der App nicht beschreibbar ist.

Dann so:

1. App beenden.
2. Die neue `Zeiterfassung-Windows.zip` aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) in einen eigenen, **neuen** Ordner entpacken, nicht über die alte Fassung.
3. Dort `Zeiterfassung.exe` starten.
4. Den alten Ordner löschen. Deine Daten bleiben, sie liegen woanders (siehe [Wo die Daten liegen](#wo-die-daten-liegen)).

Synchronisierst du, bring alle Geräte auf dieselbe Version.

**Hinweis auf neue Versionen:** Die App fragt bei GitHub nach der Nummer der neuesten Version.

- Sie fragt täglich, solange „Updates automatisch installieren“ an ist. Sonst fragt sie alle 30 Tage. Nach einer Fehlantwort fragt sie am nächsten Tag erneut.
- Installiert sie nicht selbst, steht die neue Version unter **Zu tun** mit dem Knopf **Jetzt aktualisieren**. Er öffnet die neue `Zeiterfassung-Windows.zip` im Browser. Installiere sie wie oben.
- GitHub sieht dabei die IP-Adresse deines Rechners, sonst nichts von dir.
- Abschalten: **Einstellungen → Über die App**, Kachel „Neue Version“, Schalter „Nach einer neuen Version fragen“ und „Updates automatisch installieren“.
- Dort fragt **Jetzt auf Update prüfen** sofort nach, höchstens einmal je Minute.

![Kachel „Zu tun“ mit dem Hinweis auf eine neue Version und dem Knopf „Jetzt aktualisieren“](bilder/zutun-neue-version.jpg) ![Einstellungen → Über die App, Kachel „Neue Version“ mit den Schaltern „Nach einer neuen Version fragen“ und „Updates automatisch installieren“](bilder/einstellungen-neue-version.jpg)

## Wo die Daten liegen

- Im Benutzerprofil, versteckt: `%LOCALAPPDATA%\Zeiterfassung`. Nicht neben der `Zeiterfassung.exe`.
- Dort liegen auch die täglichen Sicherungen und die Datei `protokoll.txt`.
- Deinstallieren: den Programmordner löschen. Deine Daten bleiben, bis du auch `%LOCALAPPDATA%\Zeiterfassung` löschst. Vorher eine Sicherung herunterladen.

## Fragen und Fehler

**Windows warnt beim Start.** Die Datei ist nicht mit einem gekauften Zertifikat signiert: **Weitere Informationen**, dann **Trotzdem ausführen**.

**Statt des App-Fensters öffnet sich der Browser.** Windows hat die Zip als „aus dem Internet“ markiert. Die App entfernt diese Markierung beim Start selbst. Klappt das nicht (zum Beispiel in einem schreibgeschützten Ordner):

1. App beenden und den entpackten Ordner löschen.
2. Rechtsklick auf die Zip, **Eigenschaften**, unten **Zulassen** ankreuzen, **OK**.
3. Neu entpacken, am besten in einen Ordner in deinem Benutzerordner.

Deine Daten bleiben dabei erhalten.

**Welcher Browser zeigt das Fenster?** Normalerweise keiner: Die App öffnet ihr eigenes Fenster und fragt nichts.

- Nur wenn das eigene Fenster nicht geht, zeigt sie sich in einem installierten Browser.
- Hast du dann noch keinen gewählt und gibt es mindestens zwei, fragt sie auf dem Live-Stand „Welchen Browser bevorzugst du?“. Du wählst Microsoft Edge, Google Chrome, Firefox oder Standardbrowser als Tab.
- Ändern kannst du das unter **Einstellungen → Aussehen**, Kachel **Browser für das Fenster der App** (nur ohne eigenes Fenster).
- Die Wahl gilt ab dem nächsten Start.

![Kachel „Welchen Browser bevorzugst du?“ in der Windows-App](bilder/browser-wahl.jpg)

**Wo sind meine Daten?** In `%LOCALAPPDATA%\Zeiterfassung` (siehe oben). Ein neuer Programmordner findet sie von selbst.

**Neuer Rechner.** Am alten **Sicherung herunterladen**, am neuen installieren und **Wiederherstellen**. Oder beide Rechner synchronisieren.

Allgemeine Fragen (Gleitzeit-Stand, Passwort vergessen, fehlende Seiten): [Fragen und Fehler](Fragen-und-Fehler).
