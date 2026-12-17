# Zeiterfassung

Kleine, private Zeiterfassung für Büro und Homeoffice. Ohne Werbung, ohne fremden Cloud-Dienst. Deine Zeiten bleiben auf deinen eigenen Geräten.

Die App gibt es als Programm für Windows und Android, als Web-App für iPhone, iPad und jeden Browser (**https://davidsaluda.github.io/zeiterfassung-app/**) und als **Server (Docker)** für den eigenen Server, zum Beispiel eine NAS. Am iPhone und iPad nutzt du die Web-App. Alle Fassungen sind dieselbe App mit derselben Oberfläche.

Alle Anleitungen stehen hier im Wiki. Was sich mit jeder Version ändert, steht unter [Neuigkeiten](Neuigkeiten).

![Die oberen Kacheln des Live-Stands am Rechner](bilder/uebersicht.jpg) ![Die oberen Kacheln des Live-Stands am Handy](bilder/handy-uebersicht.jpg)

## Welcher Weg passt zu mir?

**Schritt 1: Welches Gerät hast du?**

| Ich habe … | Anleitung |
|---|---|
| einen Windows-Rechner | [Windows](Windows) |
| ein Android-Handy oder -Tablet | [Android](Android) |
| ein iPhone, ein iPad oder einen anderen Rechner mit Browser | [iPhone, iPad und Browser](iPhone-iPad-Browser) |
| einen eigenen Server mit Docker (zum Beispiel eine NAS), für mich oder für Familie oder Team, jede Person mit eigener Anmeldung | [Server (Docker)](Server-Docker) |

Jede Anleitung erklärt Installieren, Einrichten, Sichern, Synchronisieren und wie du eine neue Version bekommst.

**Schritt 2: Mehrere Geräte?**

- Nur ein Gerät: Du brauchst nichts weiter. Sichere deine Daten regelmäßig (steht in der Anleitung deines Geräts unter „Sichern“).
- Mehrere Geräte, aber kein eigener Server: [Synchronisieren über GitHub](GitHub-Synchronisieren). Das geht mit allen Fassungen.
- Du hast einen eigenen Server (Docker): [Mit dem eigenen Server synchronisieren](Server-Docker-Synchronisieren).
- Nur Windows und Android: Es geht auch über einen Cloud-Ordner oder direkt im selben WLAN. Siehe [Synchronisieren: Welcher Weg passt zu mir?](Synchronisieren#welcher-weg-passt-zu-mir).

Du kannst später jederzeit wechseln, zum Beispiel von einem Gerät auf mehrere.

## Bedienung

Die Seiten folgen den Gruppen der Hilfe in der App:

| Gruppe | Seite | Worum es geht |
|---|---|---|
| Häufige Fragen | [Häufige Fragen](Häufige-Fragen) | kurze Antworten auf die Fragen, die am öftesten kommen |
| Erste Schritte | [Erste Schritte](Bedienung-Erste-Schritte) | erster Start, mitten im Jahr anfangen, Aufbau der App, Live-Stand, Kacheln anpassen, Demo, Rückgängig, Tastatur |
| Zeiten buchen | [Zeiten und Stempeluhr](Bedienung-Zeiten-und-Stempeluhr) | Stempeluhr, Beginn korrigieren, Stempel-Taste, Gehen vergessen, über Mitternacht, Tag eintragen, Wochenziel, Pause, Gleitzeit |
| Zeiten buchen | [Zu tun](Bedienung-Zu-tun) | die Kachel mit Hinweisen auf dem Live-Stand |
| Abwesenheit | [Urlaub](Bedienung-Urlaub) | Urlaub, Angesparter Urlaub, Gleittage, Sondertage, Urlaub planen, Brückentage, Feiertage, Jahreswechsel |
| Abwesenheit | [Krank](Bedienung-Krank) | Kranktage, Attest, Krank im Dienst |
| Auswertung | [Homeoffice-Quote](Bedienung-Homeoffice-Quote) | Quote, Grenze, HO-Spielraum, Homeoffice-Übersicht, Jahresrückblick |
| Auswertung | [Exporte](Bedienung-Exporte) | Export und Teilen, Formate, Monatsnachweis mit Unterschrift |
| Daten & Sync | [Daten & Sync](Bedienung-Daten-und-Sync) | Sicherung, Daten prüfen, App prüfen, neue Version, Synchronisieren |
| Einstellungen | [Einstellungen](Bedienung-Einstellungen) | Aussehen, Zeitformat, Regeln, Teilzeit und Abschnitte, Module und Profile |
| Datenschutz | [Datenschutz](Datenschutz) | wann etwas dein Gerät verlässt und wo die Daten liegen |

![Hilfe in der App mit Suchfeld und den acht Gruppen](bilder/home-hilfe-gruppen.jpg)

## Was die App kann

- Stempeluhr (Kommen, Gehen, Pause nach einstellbarer Pausenregel) mit „Beginn korrigieren“ und einer Rückfrage, wenn du Gehen vergessen hast. Du trägst Zeiten auch von Hand ein. Über Mitternacht geht es nur, wenn du es einschaltest. Je Tag zeigt eine Leiste, woraus die Pause besteht
- Live-Stand mit Hauptkachel zum Stempeln und den Kacheln Heute, Diese Woche und Gleitzeit mit Verläufen, dazu die Quote als Ring für Monat und Jahr
- Notiz zu jedem Tag (freier Text, höchstens 300 Zeichen), auch in der Suche zu finden
- Woche mit Wochenziel, Monat und Jahresrückblick mit Soll, Ist und Saldo

  ![Kachel „Diese Woche“ mit Balken, Ist, Soll und Saldo](bilder/home-wochenziel.jpg)
- Gleitzeit-Konto mit Verlauf und Freizeitkonto (Arbeit an Wochenenden und Feiertagen)
- Urlaub mit Übertrag und Angespartem Urlaub, Gleittage, Familientage, Urlaubsplanung und Vorschläge für Brückentage (ab 1. November auch für das Folgejahr)
- Krank und Attest, auch mehrere Tage am Stück (die App erinnert, wenn ein Attest fehlt), Sonderurlaub, Kind krank, Dienstbefreiung (ganzer Tag oder stundenweise, zum Beispiel ein Feuerwehreinsatz)
- Homeoffice-Quote mit einstellbarer Grenze, oder ohne Grenze, ohne Homeoffice oder nur Homeoffice
- Monatsnachweis für den Arbeitgeber mit Unterschrift (Ort und Datum wählbar, auf Wunsch zweite Unterschrift, ab Werk nur im Profil „Nur Büro“ an)
- Homeoffice-Übersicht und Export als PDF, Excel und CSV, Monatsnachweis auch als Word, dazu Kalender (.ics)
- Feiertage aller 16 Bundesländer, eigene freie Tage
- Kacheln des Live-Stands nach eigenem Wunsch anpassen
- Module: Was du nicht brauchst, schaltest du unter **Einstellungen → Module und Profile** ab. Es erscheint dann nirgends mehr.
- Teilzeit, Elternzeit, Altersteilzeit und andere Arbeitszeiten als Abschnitte
- Synchronisieren zwischen mehreren eigenen Geräten (wenn gewünscht), immer verschlüsselt: über GitHub, den eigenen Server, einen Cloud-Ordner oder direkt von Gerät zu Gerät
- Sicherung als Datei, auf Windows jeden Tag von selbst, auf Android verschlüsselt in einen Cloud-Ordner
- Hell und Dunkel (ab Werk folgt die App dem System), 6 Akzentfarben, drei Hintergründe
- Neue Versionen: Windows und Android laden sie selbst, prüfen die Signatur und installieren sie beim nächsten Start (ab Werk an, abschaltbar unter **Einstellungen → Über die App**). Sie fragen täglich, ohne „Updates automatisch installieren“ alle 30 Tage, nach einer Fehlantwort am nächsten Tag erneut. Der Server (Docker) meldet neue Versionen den Admins unter **Zu tun**. Die Web-App holt sie von ihrer eigenen Adresse. **Jetzt auf Update prüfen** fragt sofort nach.
- Hilfe in der App mit Suche und der Hilfe zur Seite, auf der du gerade bist

## Downloads und Hilfe

- Fertige Apps für Windows, Android und Server (Docker, `Zeiterfassung-Server-Docker.zip`): [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest)
- Web-App: https://davidsaluda.github.io/zeiterfassung-app/
- Kurze Hilfe zu allen Funktionen gibt es auch in der App unter **Hilfe**, mit Suche. Die Hilfe zur Seite öffnest du am Handy im Menü oben rechts mit **Hilfe zu …**, am Rechner mit **Hilfe** in der Seitenleiste. Von dort führt jeder Abschnitt hierher ins Wiki.

  ![Woche am Handy: oben rechts Suche, Synchronisieren und Menü](bilder/home-handy-fragezeichen.jpg)
- Fehler gefunden? Melde ihn unter [Issues](https://github.com/davidsaluda/zeiterfassung-app/issues).

## Lizenz

Die Zeiterfassung steht unter der PolyForm Noncommercial License 1.0.0 ([LICENSE](https://github.com/davidsaluda/zeiterfassung/blob/main/LICENSE)). Den Quelltext findest du auf GitHub: [github.com/davidsaluda/zeiterfassung](https://github.com/davidsaluda/zeiterfassung). In der App steht der Link unter *Hilfe → Über diese App*. Das ist „Source Available“, nicht Open Source nach OSI: Lesen, Nutzen, Ändern und Weitergeben sind nur für nicht-gewerbliche Zwecke erlaubt (zum Beispiel privat, Forschung, Bildung, gemeinnützige Einrichtungen, Behörden). Gewerbliche Nutzung ist nicht erlaubt. Die Zeile „Required Notice“ in `LICENSE` bleibt in jeder Kopie erhalten. Ohne Gewähr. Beiträge sind willkommen über Issues und Pull Requests.

