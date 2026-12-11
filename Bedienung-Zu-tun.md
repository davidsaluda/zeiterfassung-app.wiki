# Zu tun

![Karte „Zu tun“ mit Einträgen](bilder/zutun.jpg)

Auf der **Übersicht** steht die Karte **Zu tun**. Sie zeigt, was du erledigen solltest. Ist nichts offen, gibt es die Karte nicht. Die Zahl am Symbol der Übersicht zeigt, wie viele Einträge offen sind.

![Karte „Heute“ ohne Karte „Zu tun“, weil nichts offen ist](bilder/zutun-leer.jpg) ![Handy: Zahl der offenen Einträge am Symbol der Übersicht in der unteren Leiste](bilder/zutun-zahl-am-symbol.jpg)

Jeder Eintrag hat eine Stufe (rot = dringend, gelb = bald, Info = Hinweis), einen kurzen Text und einen Knopf, der zur passenden Stelle führt. Rote Einträge stehen oben.

## Die Einträge

| Stufe | Eintrag | Was du tun kannst |
|---|---|---|
| gelb, später rot | Daten noch nie gesichert | **Jetzt sichern**. Ab wann, stellst du ein (siehe unten). |
| gelb, später rot | Letzte Sicherung ist zu alt | **Jetzt sichern**. Ab wann, stellst du ein (siehe unten). |
| rot | Zum Synchronisieren fehlt das Passwort | **Passwort eingeben** |
| rot | Der Server will eine neue Anmeldung | **Anmelden** |
| rot | Das letzte Synchronisieren ist fehlgeschlagen | **Ansehen**: Der Grund steht auf der Seite Synchronisieren. |
| rot | Konflikt nach dem Synchronisieren | **Entscheiden** |
| gelb | Seit 7 Tagen nicht synchronisiert | **Synchronisieren** |
| gelb | Arbeitstage ohne Eintrag (bis 31 Tage zurück) | Bei mehreren Tagen steht je Tag ein Knopf („Mo 09.06.“), der den Tag zum Nachtragen öffnet. Sind es mehr als 8, stehen erst die letzten 8 da, **Alle Tage** zeigt alle. Bei einem Tag: **Nachtragen**. |
| gelb | „Stempeluhr vergessen?“: Am letzten Arbeitstag ist nichts eingetragen | **Nachtragen** |
| rot | Ein Eintrag überschneidet sich mit der laufenden Stempeluhr (kommt per Synchronisieren von einem anderen Gerät) | **Tag ändern**, sonst lehnt **Gehen** die doppelte Zeit ab |
| rot | Die Stempeluhr läuft seit gestern oder über 10 Stunden | **Gehen nachtragen** (siehe [Gehen vergessen](Bedienung-Zeiten-und-Stempeluhr#gehen-vergessen)) |
| rot | Krank länger als 3 Tage, Attest fehlt (auch für eine Phase aus dem Vorjahr) | **Attest eintragen** |
| gelb, ab 14 Tagen rot | Angesparter Urlaub verfällt: Der Hinweis kommt 90 Tage vorher, nennt das Datum und die Resttage und gilt je Herkunftsjahr | **Urlaub planen** |
| gelb, ab 2 Wochen rot | Resturlaub läuft bald ab (31.03. bei Angestellten, 30.06. bei Beamten Bayern, bei „Eigene Frist“ dein Tag), ab 6 Wochen vorher, auch über den Jahreswechsel | **Urlaub planen** (siehe [Resturlaub und Fristen](Bedienung-Urlaub#resturlaub-und-fristen)) |
| gelb, ab 7 Tagen rot | Gleitzeit über der Grenze: in 4 Wochen wird gekappt | **Ansehen** (siehe [Kappung](Bedienung-Zeiten-und-Stempeluhr#kappung-wann-verfällt-gleitzeit)) |
| Info | Nach der Frist des Resturlaubs: wie viel angespart wurde und wie viel verfallen ist (mindestens 6 Wochen lang) | **Ansehen** |
| gelb | Mehr als 24 Stunden je Arbeitstag: Wochenstunden passen nicht zu den Arbeitstagen, in den Regeln oder in einem Abschnitt | **Ändern** führt zu **Einstellungen → Arbeitszeit und Regeln** |
| rot | Homeoffice des Jahres schon über der Grenze | **Ansehen** |
| gelb oder rot | Quote droht: Homeoffice im Monat kommt über die Grenze (rot, wenn es auch mit nur noch Büro-Tagen nicht reicht) | **Ansehen**: nennt die nötigen Büro-Tage |
| gelb | Die Prognose für das Jahr liegt über der Grenze | **Ansehen** |
| gelb | Gleitzeit-Konto weit im Plus oder Minus (ab Werk 40 Stunden, änderbar unter Einstellungen → Arbeitszeit und Regeln) | **Woche ansehen** |
| Info | „Urlaub 2027 planen“ (nur im Dezember, mit dem Folgejahr) | **Zur Planung** (siehe [Folgejahr ab 1. November](Bedienung-Urlaub#folgejahr-ab-1-november)). **Nicht mehr zeigen** blendet es aus. |
| Info | Die Stempeluhr endet jetzt spätestens um 23:59 (einmal nach dem Update, nur wenn du schon über Mitternacht gestempelt hast) | **Einstellen** (siehe [Über Mitternacht](Bedienung-Zeiten-und-Stempeluhr#über-mitternacht)) |
| Info | Neue Version ist erschienen (Windows- und Android-App, Server (Docker) nur für Admins) | **Jetzt aktualisieren** (öffnet die Datei der neuen Version) |
| Info | Ein anderes Gerät nutzt schon eine neuere Version | **Jetzt aktualisieren** (Windows- und Android-App), sonst **Aktualisieren** |
| Info | Konten warten auf ein Passwort (nur Admins, Server (Docker)) | **Verwalten** führt zu **Einstellungen → Geräte und Anmeldung** |
| Info | Es gibt gelöschte Personen (nur Admins, Server (Docker)); sie stehen unter „Gelöschte Personen“ | **Verwalten** führt zu **Einstellungen → Geräte und Anmeldung** |

![Blatt der Stempeluhr, geöffnet über „Gehen nachtragen“ aus Zu tun](bilder/zutun-gehen-nachtragen.jpg)

Die Homeoffice-Einträge gibt es nur, wenn deine Regel eine Grenze hat. Mit eingerichtetem Synchronisieren meldet die Karte Probleme beim Synchronisieren statt der Sicherungs-Erinnerung.

Im Januar steht darunter die Karte **Jahreswechsel** (siehe [Urlaub](Bedienung-Urlaub)).

## Später und Nicht mehr zeigen

Je Eintrag führt ein Knopf zum Ziel. Später und Nicht mehr zeigen findest du je Eintrag unter **Ausblenden**.

- **Später** blendet den Eintrag auf diesem Gerät 7 Tage aus.
- **Nicht mehr zeigen** blendet ihn auf diesem Gerät dauerhaft aus. Das gibt es **nicht für rote Einträge**.

![Karte „Zu tun“ mit den Knöpfen „Später“ und „Nicht mehr zeigen“ an einem gelben Eintrag](bilder/zutun-spaeter.jpg)

Beides gilt nur für das Gerät, auf dem du klickst.

## Modul und Regeln

- Das Modul **Zu tun** lässt sich abschalten (Einstellungen → Module und Profile). Dann gibt es die Karte nicht. Abgeschaltete Module (zum Beispiel Krank oder Urlaub) erzeugen auch keine Einträge.

![Einstellungen „Module und Profile“: Gruppe „Übersicht“ mit dem Modul „Zu tun“](bilder/zutun-modul.jpg)

- Zwei Regeln (Einstellungen → Arbeitszeit und Regeln):
  - **Erinnerung an Sicherung nach … Tagen.** Ab diesem Tag kommt der Hinweis gelb, ab Werk nach 60 Tagen. Rot wird er nach dem Dreifachen, frühestens nach 180 Tagen (ab Werk also gelb ab 60, rot ab 180 Tagen). Mit eingerichtetem Synchronisieren kommt kein Sicherungs-Hinweis. In der Web-App steht außerdem ein Hinweis über jeder Seite, sobald Einträge da sind und noch nie eine Sicherungsdatei gespeichert wurde oder die letzte so viele Tage zurückliegt wie hier eingestellt (0 = 60), rot ab dem Dreifachen, mindestens 180 Tage, und nur ohne eingerichtetes Synchronisieren.
  - **Gleitzeit-Grenze:** „Hinweis ab Plus“ und „Hinweis ab Minus“ in Stunden, ab Werk je 40, von 0 bis 999. 0 heißt: kein Hinweis für diese Richtung. Genau auf der Grenze gibt es keinen Hinweis.

![Einstellungen „Arbeitszeit und Regeln“ mit „Erinnerung an Sicherung nach … Tagen“ und den Gleitzeit-Grenzen](bilder/zutun-regeln.jpg)

Die Hinweise zur neuen Version kommen aus der Update-Prüfung. Sie läuft alle 30 Tage (nach einer Fehlantwort am nächsten Tag erneut), mit „Updates automatisch installieren“ täglich, ab Werk an, änderbar unter **Einstellungen → Über die App** (siehe [Neue Version installieren](Bedienung-Daten-und-Sync#neue-version-installieren-windows-und-android)).

In welcher Folge die Karten der Übersicht stehen und ob „Zu tun“ dabei ist, legst du unter [Kacheln anpassen](Bedienung-Erste-Schritte#kacheln-anpassen) fest. Blendest du „Zu tun“ aus, ist es ganz aus: Die Übersicht zeigt dann keine Einträge, auch keine roten, und keine Zahl am Symbol.

![Karte „Heute“ ohne die Karte „Zu tun“, weil sie ausgeblendet ist](bilder/zutun-rote-bleiben.jpg)
