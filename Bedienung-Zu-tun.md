# Zu tun

![Kachel „Zu tun“ mit Einträgen](bilder/zutun.jpg)

Auf dem **Live-Stand** steht die Kachel **Zu tun**. Sie zeigt, was du erledigen solltest. Ist nichts offen, gibt es die Kachel nicht. Die Zahl am Symbol des Live-Stands zeigt, wie viele Einträge offen sind.

![Hauptkachel ohne Kachel „Zu tun“, weil nichts offen ist](bilder/zutun-leer.jpg) ![Handy: Zahl der offenen Einträge am Symbol des Live-Stands in der unteren Leiste](bilder/zutun-zahl-am-symbol.jpg)

Jeder Eintrag hat eine Stufe (rot = „Dringend“, gelb = „Bald erledigen“, sonst „Hinweis“), einen kurzen Text und einen Knopf, der zur passenden Stelle führt. Rote Einträge stehen oben.

- Rote und gelbe Einträge stehen auf dem Live-Stand direkt unter der Hauptkachel.
- Reine Hinweise (Info) stehen an ihrem Platz in der Folge der Kacheln. Stehen oben schon rote oder gelbe Einträge, heißt die Kachel **Hinweise**, sonst **Zu tun**.

## Die Einträge

| Stufe | Eintrag | Was du tun kannst |
|---|---|---|
| gelb, später rot | Daten noch nie gesichert | **Jetzt sichern**. Ab wann, stellst du ein (siehe unten). |
| gelb, später rot | Letzte Sicherung ist zu alt | **Jetzt sichern**. Ab wann, stellst du ein (siehe unten). |
| rot | Die Nachtsicherung oder die Probe der Sicherung ist fehlgeschlagen (auch mit eingerichtetem Synchronisieren, die Web-App hat keine Nachtsicherung) | **Zur Sicherung** |
| rot | Die Gerätedatei war beschädigt und wurde neu angelegt (30 Tage lang): Passwort, Synchronisieren und Anmeldungen neu einrichten | **Zum Synchronisieren** |
| rot | Zum Synchronisieren fehlt das Passwort | **Passwort eingeben** |
| rot | Der Server will eine neue Anmeldung | **Anmelden** |
| rot | Das letzte Synchronisieren ist fehlgeschlagen | **Ansehen**: Der Grund steht auf der Seite Synchronisieren. |
| rot | Konflikt nach dem Synchronisieren | **Entscheiden** |
| gelb | Seit 7 Tagen nicht synchronisiert | **Synchronisieren** |
| gelb | Ein anderes Gerät hinkt seit mehr als 7 Tagen hinterher (eine Änderung dieses Geräts fehlt dort noch, der Eintrag nennt kein Gerät) | **Ansehen** führt zu **Stand der Geräte** auf der Seite [Synchronisieren](Synchronisieren#stand-der-geräte) |
| gelb | Die Freigabe für andere Geräte ist zu, bis du das Netz mit „Ist das dein Heimnetz?“ bestätigst | **Bestätigen** |
| gelb | Arbeitstage ohne Eintrag (bis 31 Tage zurück) | **Nachtragen** öffnet den ältesten Tag. Bei mehreren Tagen steht dazu je Tag ein Knopf („Mo 09.06.“). Sind es mehr als 8, stehen erst die letzten 8 da, **Alle Tage (N)** zeigt alle. Im Tag führt **Speichern und weiter** weiter (siehe [Von Hand nachtragen](Bedienung-Zeiten-und-Stempeluhr#von-hand-nachtragen)). |
| gelb | „Stempeluhr vergessen?“: Am letzten Arbeitstag ist nichts eingetragen | **Nachtragen** |
| rot | Ein Eintrag überschneidet sich mit der laufenden Stempeluhr (kommt per Synchronisieren von einem anderen Gerät) | **Tag ändern**, sonst lehnt **Gehen** die doppelte Zeit ab |
| rot | Auf zwei Geräten lief eine Stempeluhr, eine musste beim Synchronisieren weichen: „Stempeluhr ab 08:00 Uhr (Homeoffice) beim Synchronisieren beendet, nicht gebucht …“ Es gilt das frühere Kommen. Der Eintrag bleibt, bis du die Zeit nachgetragen hast oder ihn unter [Daten prüfen](Bedienung-Daten-und-Sync#daten-prüfen) ignorierst | **Tag ändern** |
| rot | Die Stempeluhr läuft seit gestern oder länger als die eingestellte Dauer (ab Werk 09:55). Nach **Später** bei der Frage „Gehen vergessen?“ steht der Hinweis nur noch hier. Mit dem Modul **Gehen vergessen?** aus fehlt er. Buchst du **Gehen**, verschwindet der Hinweis von selbst | **Gehen nachtragen** (siehe [Gehen vergessen](Bedienung-Zeiten-und-Stempeluhr#gehen-vergessen)) |
| rot | Krank länger als 3 Tage, Attest fehlt (auch für eine Phase aus dem Vorjahr) | **Attest eintragen** |
| gelb, ab 14 Tagen rot | Angesparter Urlaub verfällt: Der Hinweis kommt 90 Tage vorher, nennt das Datum und die Resttage und gilt je Herkunftsjahr | **Urlaub planen** |
| gelb, ab 2 Wochen rot | Resturlaub läuft bald ab (31.03. bei Angestellten, 30.06. bei Beamten Bayern, bei „Eigene Frist“ dein Tag), ab 6 Wochen vorher, auch über den Jahreswechsel | **Urlaub planen** (siehe [Resturlaub und Fristen](Bedienung-Urlaub#resturlaub-und-fristen)) |
| gelb, ab 7 Tagen rot | Gleitzeit über der Grenze: Am Stichtag in höchstens 4 Wochen verfällt das Plus darüber. Der Eintrag nennt Stand, Stichtag und was verfällt. | **Übernahme eintragen** führt zu **Einstellungen → Arbeitszeit und Regeln** mit der Kachel **Übernahme der Gleitzeit** (siehe [Kappung](Bedienung-Zeiten-und-Stempeluhr#kappung-wann-verfällt-gleitzeit)) |
| Info | Nach der Frist des Resturlaubs: wie viel angespart wurde und wie viel verfallen ist (mindestens 6 Wochen lang) | **Ansehen** |
| gelb | Mehr als 24 Stunden je Arbeitstag: Wochenstunden passen nicht zu den Arbeitstagen, in den Regeln oder in einem Abschnitt | **Ändern** führt zu **Einstellungen → Arbeitszeit und Regeln** |
| rot | Homeoffice des Jahres ist nicht mehr zu halten: auch mit Büro an allen restlichen Arbeitstagen über der Grenze | **Ansehen** |
| gelb oder rot | Quote droht: Homeoffice im Monat kommt über die Grenze (rot, wenn es auch mit nur noch Büro-Tagen nicht reicht, erst ab dem ersten gearbeiteten Tag im Jahr) | **Ansehen**: nennt die nötigen Büro-Tage |
| gelb | Die Prognose für das Jahr liegt über der Grenze (erst ab dem ersten gearbeiteten Tag oder mit einer Zahl von Hand) | **Ansehen** |
| gelb | Gleitzeit-Konto weit im Plus oder Minus (ab Werk 40 Stunden, änderbar unter Einstellungen → Arbeitszeit und Regeln, Gruppe Hinweise) | **Woche ansehen** |
| Info | Monatsnachweis für den Vormonat erstellen (ab dem ersten Arbeitstag des Monats, nur wenn das Modul Monatsnachweis an ist, im Nachweis Name oder Arbeitgeber steht und der Vormonat Einträge hat) | **Zum Nachweis** öffnet gleich den Vormonat |
| Info | Startwerte fehlen: Du hast mitten im Jahr „ab heute“ angefangen und noch keine Startwerte eingetragen | **Startwerte eintragen** führt zu **Einstellungen → Person und Startwerte** |
| Info | „Urlaub 2027 planen“ (nur im Dezember, mit dem Folgejahr) | **Zur Planung** (siehe [Folgejahr ab 1. November](Bedienung-Urlaub#folgejahr-ab-1-november)). **Nicht mehr zeigen** blendet es aus. |
| Info | Die Stempeluhr endet jetzt spätestens um 23:59 (einmal nach dem Update, nur wenn du schon über Mitternacht gestempelt hast) | **Einstellen** (siehe [Über Mitternacht](Bedienung-Zeiten-und-Stempeluhr#über-mitternacht)) |
| Info | Neue Version ist erschienen (Windows- und Android-App, Server (Docker) nur für Admins) | **Jetzt aktualisieren** (öffnet die Datei der neuen Version), dazu **Was ist neu?** |
| Info | Ein anderes Gerät nutzt schon eine neuere Version | **Jetzt aktualisieren** (Windows- und Android-App), sonst **Aktualisieren**. Dazu **Was ist neu?** |
| Info | Konten warten auf ein Passwort (nur Admins, Server (Docker)) | **Verwalten** führt zu **Einstellungen → Geräte und Anmeldung** |
| Info | Es gibt gelöschte Personen (nur Admins, Server (Docker)). Sie stehen unter „Gelöschte Personen“ | **Verwalten** führt zu **Einstellungen → Geräte und Anmeldung** |

In der Android-App steht bei einer neuen Version zusätzlich eine Zeile, wenn „Updates automatisch installieren“ an ist und „Unbekannte Apps installieren“ noch nicht erlaubt ist. **Einstellung öffnen** führt dorthin. Die Zeile verschwindet mit der Erlaubnis.

![Blatt der Stempeluhr, geöffnet über „Gehen nachtragen“ aus Zu tun](bilder/zutun-gehen-nachtragen.jpg)

Die Homeoffice-Einträge gibt es nur, wenn deine Regel eine Grenze hat. Warnt die Kachel **Quote Monat** oder **Quote Jahr** auf dem Live-Stand schon gelb oder rot, fehlt ihr Eintrag hier. So steht nichts doppelt. Mit eingerichtetem Synchronisieren meldet die Kachel Probleme beim Synchronisieren statt der Sicherungs-Erinnerung.

Im Januar steht darunter die Kachel **Jahreswechsel** (siehe [Urlaub](Bedienung-Urlaub)).

## Später und Nicht mehr zeigen

Je Eintrag führt ein Knopf zum Ziel. **Später** und **Nicht mehr zeigen** findest du je Eintrag unter **Ausblenden**.

- **Später** blendet den Eintrag 7 Tage aus.
- **Nicht mehr zeigen** blendet ihn dauerhaft aus. Das gibt es **nicht für rote Einträge**.

![Kachel „Zu tun“ mit den Knöpfen „Später“ und „Nicht mehr zeigen“ an einem gelben Eintrag](bilder/zutun-spaeter.jpg)

Beides gilt auch auf deinen anderen Geräten, sobald sie synchronisieren (seit 16.12.2026, Sync-Format 13). Es steht auch in deiner Sicherung. Zwei Besonderheiten:

- In der Demo lässt sich nichts ausblenden.
- Beim Monatsnachweis hakt es nur den einen Monat ab. Ganz aus ist diese Erinnerung, wenn im Nachweis weder Name noch Arbeitgeber stehen oder das Modul Monatsnachweis aus ist.

## Modul und Regeln

- Das Modul **Zu tun** lässt sich abschalten (Einstellungen → Module und Profile). Dann gibt es die Kachel nicht. Abgeschaltete Module (zum Beispiel Krank oder Urlaub) erzeugen auch keine Einträge.

![Einstellungen „Module und Profile“: Gruppe „Live-Stand“ mit dem Modul „Zu tun“](bilder/zutun-modul.jpg)

- Zwei Regeln (Einstellungen → Arbeitszeit und Regeln, Gruppe Hinweise):
  - **Erinnerung an Sicherung nach … Tagen.** Ab diesem Tag kommt der Hinweis gelb, ab Werk nach 60 Tagen. Rot wird er nach dem Dreifachen, frühestens nach 180 Tagen (ab Werk also gelb ab 60, rot ab 180 Tagen). Mit eingerichtetem Synchronisieren kommt kein Sicherungs-Hinweis. In der Web-App steht außerdem ein Hinweis über jeder Seite, sobald Einträge da sind und noch nie eine Sicherungsdatei gespeichert wurde oder die letzte so viele Tage zurückliegt wie hier eingestellt (0 = 60), rot ab dem Dreifachen, mindestens 180 Tage, und nur ohne eingerichtetes Synchronisieren.
  - **Gleitzeit-Grenze:** „Hinweis ab Plus“ und „Hinweis ab Minus“ in Stunden, ab Werk je 40, von 0 bis 999. 0 heißt: kein Hinweis für diese Richtung. Genau auf der Grenze gibt es keinen Hinweis.

![Einstellungen „Arbeitszeit und Regeln“ mit „Erinnerung an Sicherung nach … Tagen“ und den Gleitzeit-Grenzen](bilder/zutun-regeln.jpg)

Die Hinweise zur neuen Version kommen aus der Update-Prüfung. Sie läuft alle 30 Tage (nach einer Fehlantwort am nächsten Tag erneut), in der Windows- und Android-App mit „Updates automatisch installieren“ täglich, ab Werk an, änderbar unter **Einstellungen → Über die App** (siehe [Neue Version installieren](Bedienung-Daten-und-Sync#neue-version-installieren-windows-und-android)). Mit **Jetzt auf Update prüfen** unter **Einstellungen → Über die App** fragst du sofort nach einer neuen Version, auch wenn die Prüfung ausgeschaltet ist.

In welcher Folge die Kacheln des Live-Stands stehen und ob „Zu tun“ dabei ist, legst du unter [Kacheln anpassen](Bedienung-Erste-Schritte#kacheln-anpassen) fest. Blendest du „Zu tun“ aus, ist es ganz aus: Der Live-Stand zeigt dann keine Einträge, auch keine roten, und keine Zahl am Symbol.

![Hauptkachel ohne die Kachel „Zu tun“, weil sie ausgeblendet ist](bilder/zutun-rote-bleiben.jpg)
