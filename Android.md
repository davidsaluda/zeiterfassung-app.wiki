# Android

Die Zeiterfassung als App für Android-Handys und -Tablets. Kein Konto, kein Store. Deine Daten bleiben auf dem Gerät.

## Installieren

Du brauchst Android 7 oder neuer auf einem Gerät mit 64 Bit (ARM) und eine aktuelle **Android System WebView** (Version 125 oder neuer). Ist sie älter, zeigt die App statt der Oberfläche den Hinweis, sie im Play Store zu aktualisieren, mit einem Knopf dorthin.

1. Am Handy `Zeiterfassung-Android.apk` aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) laden.
2. Die Datei öffnen.
3. Android fragt beim ersten Mal, ob der Browser oder die Dateien-App Apps installieren darf: einmal erlauben.
4. **Installieren** tippen, danach die App öffnen.

## Einrichten

Beim ersten Start zeigt der Live-Stand die Kachel „Erster Start“.

1. „Nutzt du die App schon auf einem anderen Gerät?“: **Nein, neu beginnen**. Hast du die App schon woanders, wähle **Ja, Daten holen**. Dann holst du alles per Synchronisieren, Regeln inklusive (siehe [Synchronisieren](#synchronisieren)).

   ![Handy: Kachel „Erster Start“ mit der Frage „Nutzt du die App schon auf einem anderen Gerät?“](bilder/handy-einrichtung-anderes-geraet.jpg)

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

  ![Die oberen Kacheln des Live-Stands am Handy](bilder/handy-uebersicht.jpg)
- **Stempeluhr** auf dem Live-Stand: Kommen und Gehen, die Pause im Blatt der Stempeluhr. Oder Tage im **Monat** von Hand eintragen.
- **Hilfe:** **Hilfe zu …** im Menü oben rechts (Gruppe **Ansicht und Hilfe**) öffnet die Hilfe zu dieser Seite beim passenden Abschnitt. Oben in der Hilfe sucht ein Suchfeld über alles.

  ![Handy: Hilfe, über das Menü von der Seite Woche geöffnet, beim passenden Abschnitt aufgeklappt](bilder/handy-hilfe-zur-seite.jpg)

- **Kurzbefehle:** Halte das App-Symbol gedrückt. Dort stehen **Kommen Homeoffice**, **Kommen Büro**, **Gehen**, **Pause** und **Weiter** (manche Startbildschirme zeigen nur die ersten vier). Du kannst sie auch als eigenes Symbol auf den Startbildschirm ziehen.
- **Widget:** Auf dem Startbildschirm zeigt das Widget **Stempeluhr**, seit wann die Uhr läuft und ab wann dein Tagessoll erreicht ist („Soll um 16:30“), mit Knöpfen für Kommen, Pause, Weiter und Gehen ([mehr](Bedienung-Zeiten-und-Stempeluhr#widget-android)). Es bucht nie selbst.
- **Benachrichtigung bei laufender Uhr:** Solange die Uhr läuft, zeigt eine leise Meldung **Gehen** und **Pause**.
  - Startet ein anderes Gerät die Uhr und der Sync übernimmt sie, kommt einmal „Kommen um 07:45 auf Laptop – die Uhr läuft auch hier“.
  - Du schaltest die Meldung unter **Einstellungen → Aussehen** ab ([mehr](Bedienung-Zeiten-und-Stempeluhr#benachrichtigung-solange-die-uhr-läuft-android)).
- **PDF und Dateien speichern:** Exporte (auch das PDF) und die Sicherungsdatei speichert die App über die Speichern-Auswahl von Android.
  - Dort wählst du Ort und Namen.
  - Vorgeschlagen wird ein Name mit **Zeiterfassung-** vorn.
- **Gehen vergessen?** Läuft die Stempeluhr nach dem Ende der Regelarbeitszeit und hat sie vor diesem Ende begonnen, kommt eine Benachrichtigung, auch bei geschlossener App ([mehr](Bedienung-Zeiten-und-Stempeluhr#benachrichtigung-gehen-vergessen-android)).
- **Oben im Kopf:** Am Handy stehen oben rechts **Suche**, **Synchronisieren** (Wolke: grün = alles synchron, gelb = wartet auf den nächsten Sync, rot = etwas zu tun) und das **Menü**. Darin stehen **Helle/Dunkle Darstellung**, **Zum heutigen Tag** und **Hilfe zu …**.
- **Zu tun** auf dem Live-Stand sagt, was fehlt: Sicherung, Attest, neue Version.
- Seiten, die du nicht brauchst, schaltest du unter **Einstellungen → Module und Profile** ab.

Mehr dazu, in der Reihenfolge der Hilfe: [Erste Schritte](Bedienung-Erste-Schritte), [Zeiten und Stempeluhr](Bedienung-Zeiten-und-Stempeluhr), [Zu tun](Bedienung-Zu-tun), [Urlaub](Bedienung-Urlaub), [Krank](Bedienung-Krank), [Homeoffice-Quote](Bedienung-Homeoffice-Quote), [Exporte](Bedienung-Exporte), [Daten & Sync](Bedienung-Daten-und-Sync), [Einstellungen](Bedienung-Einstellungen).

## Sichern

Die App legt eine **verschlüsselte** Kopie aller Daten (AES-256) in einen Ordner, den du wählst. Unter **Daten → Sicherung**, Kachel „Sichern“, Abschnitte „Verschlüsselte Sicherung“ und „Passwort der Sicherung“:

![Android: Abschnitt „Verschlüsselte Sicherung“ der Kachel „Sichern“](bilder/handy-sicherung-android.jpg)

1. **Cloud-Ordner wählen** antippen. Es öffnet sich die Ordnerauswahl des Geräts.
   - Wähle einen Ordner in deinem Cloud-Speicher oder einen Ordner auf dem Gerät.
   - Die App darf nur in diesen einen Ordner schreiben.
   - Die Übertragung in die Cloud macht dein Gerät, nicht die App.
   - Derselbe Ordner gilt fürs [Synchronisieren](Synchronisieren#cloud-ordner). Die Wahl schaltet dort **Automatisch synchronisieren** ein, außer du hast den Schalter schon selbst ausgeschaltet.
2. Unter „Passwort der Sicherung“ ein Passwort eintragen (mindestens 12 Zeichen), wiederholen, **Passwort festlegen**. Notiere es sicher, getrennt vom Handy, zum Beispiel im Passwort-Manager. Synchronisierst du, ist es zugleich das Sync-Passwort.
3. **Automatisch sichern** einschalten (geht erst mit Passwort) und unter **Wie oft** wählen: täglich, wöchentlich oder bei jeder Änderung. Hat sich nichts geändert, entsteht keine neue Datei.
4. Unter **Aufbewahren** wählen, wie viele Sicherungen bleiben: 3, 7, 14 oder 30.

**Jetzt sichern** sichert sofort.

**Wiederherstellen:** Wähle in der Kachel „Wiederherstellen“ unter „Sicherung aus dem Ziel“ die Sicherung. Tippe dann auf **Aus Sicherung wiederherstellen …**.

- Das Passwort brauchst du dort nur bei einer Sicherung von einem anderen Gerät oder mit einem älteren Passwort.
- Der jetzige Stand wird vorher gesichert.

**Neues Handy:**

1. App installieren.
2. Denselben Ordner wählen.
3. Das **alte** Passwort festlegen.
4. Aus der Sicherung wiederherstellen.

Nimmst du ein anderes Passwort, trage beim Wiederherstellen im Feld „Passwort der Sicherung“ das alte ein. Zum Synchronisieren brauchst du danach wieder das alte.

**Ohne das Passwort ist die Sicherung nicht lesbar.** Niemand kann es zurückholen. Ein neues Passwort gilt für neue Sicherungen, ältere öffnet weiter nur das alte.

Weitere Wege:

- **Sicherung herunterladen** (Kachel „Sichern“, Abschnitt „Datenbank als Datei“) speichert die Datenbank unverschlüsselt als Datei, über die Speichern-Auswahl von Android.
- Ist die Android-Sicherung im Google-Konto eingeschaltet, nimmt sie die Datenbank zusätzlich mit.
  - Ab Android 9 geht das nur mit Bildschirmsperre. Die Kopie ist dann verschlüsselt.
  - Ohne Sperre gibt es keine Kopie. Dann zählt die Sicherung im Ordner.
  - Unter Android 7 und 8 sichert Google die App gar nicht, auch nicht beim Umzug per Kabel. Dort zählt nur die Sicherung im Ordner.
- **Zu tun** erinnert ohne Synchronisieren: gelb ab Werk nach 60 Tagen ohne Sicherung, rot nach dreimal so vielen Tagen, frühestens nach 180. Die Gelb-Grenze ist unter **Einstellungen → Arbeitszeit und Regeln** änderbar.
- **Daten prüfen** sucht Fehler in deinen Einträgen und ändert nichts.

Synchronisieren ersetzt die Sicherung nicht: Ein gelöschter Tag ist auf allen Geräten gelöscht ([warum](Synchronisieren#synchronisieren-ersetzt-keine-sicherung)).

## Recht „Geräte in der Nähe“ (ab Android 17)

Die App zielt auf Android 17. Dort sperrt Android jede Verbindung im eigenen Netz, bis du das Recht **Geräte in der Nähe** erteilst.

Die App fragt nicht beim Start, sondern erst, wenn du einen dieser Wege nutzt:

- **Eigener Server** mit einer Adresse im eigenen Netz,
- **Per Code mit einem anderen Gerät**,
- **Dieses Gerät als Speicherort**.

Sie fragt auch, wenn das Synchronisieren mit deinem Server scheitert und das Recht fehlt. Das kann passieren, wenn der Name deines Servers zu Hause auf eine Adresse im eigenen Netz zeigt.

Die App sucht damit keine Geräte. Sie verbindet sich nur mit der Adresse, die du einträgst.

- Lehnst du ab, zeigt die Kachel eine Meldung mit **Erlauben**.
  - Ein Tipp darauf fragt noch einmal. Sonst öffnet er die Einstellungen der App.
  - Nach dem Erteilen verschwindet die Meldung von selbst.
- Ohne das Recht gehen diese drei Wege nicht. GitHub, der Cloud-Ordner und ein Server mit öffentlicher Adresse brauchen es nicht, ebenso nicht die App selbst.
- Auf Android 16 und älter fragt die App nicht.

## Synchronisieren

Mehrere Geräte auf denselben Stand bringen: unter **Daten → Synchronisieren**. Die App führt in vier Schritten: Speicherort wählen, Angaben eintragen, Sync-Passwort festlegen, erster Lauf. Auf Android gibt es diese Wege:

| Weg | Anleitung |
|---|---|
| GitHub (eigenes Repo, von überall) | [Synchronisieren über GitHub](GitHub-Synchronisieren) |
| Eigener Server (Docker) | [Windows und Android mit dem Server verbinden](Server-Docker-Synchronisieren#windows-und-android-mit-dem-server-verbinden) |
| Cloud-Ordner: **Cloud-Ordner wählen**, dann den Ordner in der Ordnerauswahl antippen | [Cloud-Ordner](Synchronisieren#cloud-ordner) |
| Per Code mit einem anderen Gerät (gleiches WLAN oder VPN), auch mit **QR-Code scannen** | [Koppeln per Code](Synchronisieren#koppeln-per-code) |
| Dieses Gerät als Speicherort für die anderen im Netz | [Speicherort im eigenen Netz](Synchronisieren#speicherort-im-eigenen-netz) |

![Android: Synchronisieren einrichten, Schritt „Per Code mit einem anderen Gerät“ mit Codefeld, „Koppeln“ und „QR-Code scannen“](bilder/handy-sync-koppeln-qr.jpg)

Das Sync-Passwort ist auf Android dasselbe wie das Passwort der Sicherung. Welcher Weg passt, wann synchronisiert wird und was bei Konflikten passiert: [Synchronisieren](Synchronisieren).

## Neue Version installieren

Die App aktualisiert sich selbst, wenn du ihr einmal „Unbekannte Apps installieren“ erlaubst. Fehlt die Erlaubnis, zeigt sie einen Hinweis mit **Einstellung öffnen**.

- Ab Android 12 installiert sie eine geprüfte neue Version danach beim nächsten Start ohne Rückfrage.
- Android 7 bis 11 fragt bei jedem Update mit einer Rückfrage des Systems.
- Einzelheiten: [Neue Version installieren](Bedienung-Daten-und-Sync#neue-version-installieren-windows-und-android).

Von Hand installierst du nur in diesen Fällen:

- das erste Update von 20261206.2055 oder älter,
- wenn „Updates automatisch installieren“ aus ist.

Dann so:

1. Die neue `Zeiterfassung-Android.apk` aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) laden.
2. Datei öffnen und **Installieren** tippen. Die neue Version ersetzt die alte. Nicht vorher deinstallieren, sonst sind die Daten weg.
3. Die Daten bleiben.

Synchronisierst du, bring alle Geräte auf dieselbe Version.

**Hinweis auf neue Versionen:** Die App fragt bei GitHub nach der Nummer der neuesten Version.

- Sie fragt täglich, solange „Updates automatisch installieren“ an ist. Sonst fragt sie alle 30 Tage. Nach einer Fehlantwort fragt sie am nächsten Tag erneut.
- Installiert sie nicht selbst, steht die neue Version unter **Zu tun** mit dem Knopf **Jetzt aktualisieren**. Er öffnet die neue `Zeiterfassung-Android.apk` im Browser. Installiere sie wie oben.
- GitHub sieht dabei die IP-Adresse deines Geräts, sonst nichts von dir.
- Abschalten: **Einstellungen → Über die App**, Kachel „Neue Version“, Schalter „Nach einer neuen Version fragen“ und „Updates automatisch installieren“.
- Dort fragt **Jetzt auf Update prüfen** sofort nach, höchstens einmal je Minute.

![Handy: Einstellungen → Über die App, Kachel „Neue Version“ mit den Schaltern „Nach einer neuen Version fragen“ und „Updates automatisch installieren“](bilder/handy-einstellungen-neue-version.jpg)

## Wo die Daten liegen

- Im Speicher der App auf dem Gerät. Andere Apps kommen nicht heran.
- Die verschlüsselten Sicherungen liegen in dem Ordner, den du gewählt hast.
- **Deinstallieren löscht die Daten.** Vorher sichern (siehe [Sichern](#sichern)).

## Fehler melden

Die Android-App kann ich nicht auf echten Geräten testen, nur im Emulator. Fehler, Probleme und Wünsche meldest du bitte als Issue: [Issue auf GitHub melden](https://github.com/davidsaluda/zeiterfassung-app/issues). Issues sind öffentlich, schreib dort bitte keine Zeiten und keine persönlichen Angaben hinein.

## Fragen und Fehler

**Die Installation wird blockiert.** Android erlaubt Apps aus Dateien erst nach Zustimmung. In der Meldung **Einstellungen** tippen und für den Browser oder die Dateien-App „Apps installieren“ erlauben. Dann die APK erneut öffnen.

**Das Update lässt sich nicht installieren.** Installiere nur APKs aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest). Eine APK mit anderer Signatur nimmt Android nicht als Update an. Das Selbst-Update prüft das vorher und meldet dann „Android hat die Installation abgelehnt.“

**Neues Handy oder App neu installiert.** Denselben Ordner wählen, das alte Passwort festlegen, **Aus Sicherung wiederherstellen**. Oder per Synchronisieren die Daten holen (**Ja, Daten holen** beim ersten Start).

**Passwort vergessen.** Es lässt sich nicht zurückholen. Mehr dazu: [Fragen und Fehler](Fragen-und-Fehler).

Allgemeine Fragen (Gleitzeit-Stand, fehlende Seiten): [Fragen und Fehler](Fragen-und-Fehler).
