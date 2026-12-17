# Häufige Fragen

Kurze Antworten auf die Fragen, die am öftesten kommen. Dieselben Antworten stehen in der App unter **Hilfe → Häufige Fragen**. Mehr zu Fehlern: [Fragen und Fehler](Fragen-und-Fehler).

## Wie rechnet die App die Quote?

Homeoffice-Zeit geteilt durch die ganze Arbeitszeit, minutengenau. Ein Tag mit Homeoffice und Büro zählt als Büro-Tag. Mit Grenze ist alles bis zur Grenze in Ordnung, rot wird es erst darüber; ohne Grenze steht die Quote nur zur Info da. Mehr: [Homeoffice-Quote](Bedienung-Homeoffice-Quote).

## Wie nehme ich einen Gleittag?

Ein Gleittag ist ein ganzer freier Tag mit eigener Art, er geht nicht vom Urlaub ab. Öffne den Tag in Woche oder Monat, tippe auf **Bearbeiten** und wähle in der Karte „Art des Tages“ unter „Mehr“ den Gleittag. Ab Werk sind es höchstens 20 im Jahr. Mehrere Tage im Voraus trägst du unter **Abwesenheit → Urlaub → Urlaub planen** ein (Knopf in der Karte Erholungsurlaub). Mehr: [Urlaub](Bedienung-Urlaub).

## Ich habe das Sync-Passwort vergessen

Es lässt sich nicht zurückholen, von niemandem. Setze auf einem Gerät ein neues Sync-Passwort und gib auf allen anderen Geräten dasselbe ein. Siehe [Sync-Passwort](Synchronisieren#sync-passwort).

## Wird mein Resturlaub ins neue Jahr übertragen?

Ja, der Resturlaub geht von selbst ins nächste Jahr, den Übertrag kannst du unter **Abwesenheit → Urlaub → Erweitert** von Hand korrigieren. Er gilt nur bis zu einer Frist, die vom Dienstverhältnis abhängt, und „Zu tun“ erinnert sechs Wochen vorher. Bei Beamten in Bayern spart die App selbst an, was am 30.06. übrig ist, höchstens 15 Tage; der Rest verfällt (Modul „Angesparter Urlaub“). Mehr: [Urlaub](Bedienung-Urlaub).

## Was heißt Krank im Dienst?

Du hast gearbeitet und gehst krank nach Hause. Die gearbeitete Zeit zählt als Homeoffice oder Büro, die fehlende Zeit bis zum Tagessoll füllt die App als „Krank im Dienst“ auf. Der Tag ist kein Kranktag, und in die Quote geht nur die gearbeitete Zeit. Monat und Jahr nennen die aufgefüllte Zeit unter der Ist-Zeit („davon Krank im Dienst aufgefüllt“). Mehr: [Krank](Bedienung-Krank).

## Warum zählt ein Teil meiner Zeit nicht (Kappzeit)?

Das ist Kappzeit: Zeit außerhalb der Regelarbeitszeit (ab Werk 06:00 bis 20:00) und, ohne Freigabe, alles über der Tagesgrenze (ab Werk 10 Stunden nach der Pause). Die Seite Tag zeigt sie unter Soll und Ist mit dem Grund. Beides stellst du unter **Einstellungen → Arbeitszeit und Regeln** ein oder ab. Tage vor dem 26.11.2026 rechnen wie bisher.

## Wie ziehe ich auf ein neues Gerät um?

Mit Synchronisieren: Richte auf dem neuen Gerät das Synchronisieren mit demselben Speicherort und Sync-Passwort ein, dann holt es sich alle Einträge. Das alte Gerät entfernst du danach unter **Daten → Synchronisieren → Geräte**. Ohne Synchronisieren lädst du auf dem alten Gerät die Sicherung herunter und spielst sie auf dem neuen mit „Wiederherstellen“ ein; ist sie verschlüsselt, brauchst du ihr Passwort. Mehr: [Daten & Sync](Bedienung-Daten-und-Sync).

## Wie spiele ich eine Sicherung zurück?

Unter **Daten → Sicherung** wählst du bei „Wiederherstellen“ die Sicherungsdatei; ist sie verschlüsselt, gibst du ihr Passwort ein. Vorher sichert die App den alten Stand, du kannst also zurück. Mehr: [Daten & Sync](Bedienung-Daten-und-Sync).

## Wie bekomme ich eine neue Version?

Die Windows- und die Android-App laden eine neuere Version selbst und installieren sie beim nächsten Start (ab Werk an, abschaltbar unter **Einstellungen → Über die App**, dort auch **Jetzt auf Update prüfen**). Sie fragen dafür täglich, sonst alle 30 Tage (nach einer Fehlantwort am nächsten Tag erneut) bei GitHub. Der Server (Docker, nur für Admins) meldet eine neue Version unter **Zu tun** mit **Jetzt aktualisieren**; dort installierst du sie selbst. Android braucht einmal die Erlaubnis „Unbekannte Apps installieren“; ab Android 12 läuft das Update danach ohne Rückfrage, Android 7 bis 11 fragt jedes Mal. Das erste Update von 20261206.2055 oder älter machst du einmal von Hand ([so geht es](Bedienung-Daten-und-Sync#neue-version-installieren-windows-und-android)). Die Web-App holt neue Versionen von ihrer eigenen Adresse: Oben steht dann „Neue Version bereit“, und „Neu laden“ holt sie, vorher geht nichts verloren. Alle Versionen: [Neuigkeiten](Neuigkeiten).

## Wie lösche ich alle meine Daten?

Unter **Einstellungen → Module und Profile → Werkseinstellungen** löscht „Alles zurücksetzen“ auf diesem Gerät alle Einträge und Einstellungen, auch die zum Synchronisieren. Den Stand davor sichert die App, du findest ihn unter **Daten → Sicherung** bei „Wiederherstellen“. Die anderen Geräte behalten ihre Einträge, dort setzt du sie genauso zurück.
