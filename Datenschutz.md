# Datenschutz

Die App ist für dich allein gemacht. Sie zeigt keine Werbung, misst nichts und sendet keine Daten an Dritte. In der App steht dasselbe unter **Hilfe**, Punkt „Wann spricht die App mit anderen Geräten oder dem Internet?“.

## Wann verlässt etwas mein Gerät?

Die App spricht nur in diesen Fällen mit dem Internet oder anderen Geräten. Nur die Update-Prüfung ist ab Werk an. Dazu gehört das Selbst-Update der Windows- und der Android-App. Du kannst sie abschalten. Alle anderen Fälle richtest du selbst ein:

![Hilfe: die ersten Punkte der Liste der Verbindungen](bilder/datenschutz-hilfe-verbindungen.jpg)

- **Update-Prüfung** (Windows, Android, Server (Docker) nur für Admins): Die App fragt nach der Nummer der neuesten Version. Das geschieht alle 30 Tage, nach einer Fehlantwort am nächsten Tag erneut, und mit „Updates automatisch installieren“ täglich. Die Windows- und die Android-App laden eine neuere Version dann selbst. Siehe [Update-Prüfung](#update-prüfung).
- **Synchronisieren über GitHub:** Die App spricht nur mit `api.github.com` und deinem eigenen Repo. Dorthin gehen nur verschlüsselte Sync-Dateien. GitHub sieht deine Zeiten nicht, wohl aber, wann ein Gerät synchronisiert. Das Token bleibt auf deinen Geräten. Beim Koppeln geht es nur verschlüsselt im Koppel-Paket an dein anderes Gerät. Siehe [Synchronisieren über GitHub](GitHub-Synchronisieren).
- **Synchronisieren mit deinem eigenen Server:** nur mit der Adresse, die du einträgst. Bei einem Server mit Anmeldung holt die App einmal einen Schlüssel für dieses Gerät, mit Benutzername oder E-Mail-Adresse und Passwort. Das Passwort speichert sie nicht. Siehe [Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren).
- **Mails vom Server mit Anmeldung**, nur wenn der Admin deines Servers einen eigenen Mail-Server (SMTP) einträgt: Dein Server schickt dir dann eine Mail, um deine Adresse zu bestätigen oder dein Passwort zurückzusetzen. Die Mail geht nur verschlüsselt und nur über den Mail-Server, den der Admin eingetragen hat. Die Adresse wird nur dafür und zum Anmelden gespeichert. Die Apps selbst verschicken nie Mails.
- **Ein Gerät als Speicherort** (Windows, Android), nur wenn du es einschaltest: Andere Geräte im selben Netz erreichen dann auf Port 8793 nur die verschlüsselten Sync-Dateien, nicht die App.
  - Auch zum Lesen braucht ein Gerät den Nachweis, dass es das Sync-Passwort kennt. Ohne ihn bekommt es keine Datei, nur die Liste mit Namen und Prüfsummen.
  - Die Freigabe öffnet sich von selbst nur in einem Netz, das du einmal bestätigt hast („Ist das dein Heimnetz?“). Für die Rückfrage merkt sich die App die Adresse und unter Windows die Kennung des Routers, nur auf diesem Gerät.
  - Ältere Windows- und Android-Apps können hier nichts mehr lesen. Bring alle Geräte zuerst auf die neue Version.
  - Siehe [Speicherort im eigenen Netz](Synchronisieren#speicherort-im-eigenen-netz).
- **„Diese Zeiterfassung am iPhone oder iPad bedienen“** (Windows), nur wenn du es einschaltest: Die Oberfläche ist dann im eigenen Netz auf Port 8794 erreichbar, nur mit dem Zugang aus dem QR-Code.
  - Der Zugang gilt nur einmal und höchstens 10 Minuten.
  - Beim Scannen bekommt das Handy einen eigenen Schlüssel. Er läuft 7 Tage nach der letzten Nutzung ab, spätestens aber 30 Tage nach dem Scannen.
  - Unter „Verbundene Handys“ siehst du alle und entfernst jedes einzeln.
  - Auch diese Freigabe öffnet sich von selbst nur in einem bestätigten Netz.
  - Die Verbindung ist nicht verschlüsselt (http im Heimnetz). Nutze sie nur im eigenen WLAN oder VPN.
  - „App beenden“, das Einrichten des Synchronisierens und der Download der Datenbank gehen dort nicht.
  - Siehe [iPhone am Windows-Rechner bedienen](Synchronisieren#iphone-am-windows-rechner-bedienen).

In jeder Sync-Datei stehen, verschlüsselt wie deine Einträge, auch der Name dieses Geräts, die Fassung und grob das Gerät (Modell oder Browser und System). So zeigen deine anderen Geräte es in ihrer Liste ([Liste der Geräte](Synchronisieren#liste-der-geräte)). Eine Seriennummer oder IP-Adresse steht nicht darin.

## Update-Prüfung

- Die Windows- und die Android-App und der Server (Docker, nur für Admins) fragen bei GitHub nach der Nummer der neuesten Version. Sie tun das alle 30 Tage, nach einer Fehlantwort am nächsten Tag erneut. Die Windows- und die Android-App fragen mit „Updates automatisch installieren“ täglich. Die Abfrage geht nur an `api.github.com`, ohne Anmeldung, ohne Token.
- GitHub sieht dabei die IP-Adresse deines Geräts (beim Server die des Servers). Die App sendet keine Daten von dir.
- **Selbst-Update** (nur Windows- und Android-App, solange „Updates automatisch installieren“ an ist): Die App lädt nur die Datei ihrer Fassung aus dem neuesten Release. Sie lädt nur von `github.com` und den Datei-Servern von GitHub (`release-assets.githubusercontent.com`, `objects.githubusercontent.com`), höchstens 64 MiB. Vor dem Installieren prüft sie Größe, Prüfsumme und die Signatur des Entwicklers. Sie nimmt nur eine neuere Version. Der Server (Docker) und die Web-App laden nichts herunter und installieren nichts.
- Wo die App nicht selbst installiert, öffnet **Jetzt aktualisieren** unter **Zu tun** die Datei der neuesten Version im Browser (`github.com`). Browser und Gerät laden und installieren dann, erst wenn du tippst.
- Beides ist ab Werk an. Abschalten: **Einstellungen → Über die App**, Kachel **Neue Version**, Schalter **Nach einer neuen Version fragen** und **Updates automatisch installieren**.
- **Jetzt auf Update prüfen** (Einstellungen → Über die App, Kachel **Neue Version**) stellt dieselbe Abfrage sofort, auch wenn die Prüfung ausgeschaltet ist, höchstens einmal je Minute.

  ![Am Handy: Kachel „Neue Version“ mit dem Schalter für die Update-Prüfung alle 30 Tage](bilder/datenschutz-update-pruefung.jpg)

- Die Web-App ohne Server spricht nur mit dem Server, der sie ausliefert, und, wenn du es einrichtest, mit GitHub ([Synchronisieren über GitHub](GitHub-Synchronisieren)).
  - Nach neuen Versionen fragt sie nicht bei GitHub.
  - Ihre Programmdateien holt sie beim ersten Start und bei einer neuen Version von der Adresse, die sie ausliefert. Auch **Jetzt auf Update prüfen** fragt nur dort.
  - Deren Betreiber sieht dabei deine IP-Adresse, aber keine Eingaben.

## Web-App auf GitHub Pages

Die Seite der Web-App unter **https://davidsaluda.github.io/zeiterfassung-app/** hat eine eigene Datenschutzerklärung: [Datenschutzerklärung der Web-App](https://davidsaluda.github.io/zeiterfassung-app/datenschutz.html). Kurz gesagt:

- Deine Eingaben bleiben im Speicher deines Browsers. Ich erhalte sie nicht.
  - Im lokalen Speicher stehen deine Einstellungen und Merker der App, auch die zuletzt gezeigten Seiten (sie können deine Zeiten enthalten), eine laufende Pause und ein Fehlerprotokoll ohne Zeiten.
  - In der Datenbank im Browser liegen deine Einträge, Sicherungen, die die App selbst anlegt, und die Gerätedatei mit einer zufälligen Kennung dieses Geräts.
  - Der Zwischenspeicher hält die Dateien der App.
- Die App selbst setzt keine Cookies und nutzt kein Tracking. Für die technisch nötigen Speicherzugriffe braucht es keine Einwilligung (§ 25 Abs. 2 Nr. 2 TDDDG).
- Die Seite liegt bei GitHub (GitHub Pages). GitHub protokolliert beim Abruf deine IP-Adresse und weitere Verbindungsdaten. Verantwortlich dafür ist laut GitHub die GitHub, Inc. (USA) oder die GitHub B.V. (Niederlande).
- Schaltest du das Synchronisieren über dein GitHub-Repo ein, gehen dorthin verschlüsselte Sync-Dateien. GitHub sieht Konto, Repo, Dateinamen, Commit-Texte, Zeitpunkte und Größen, aber nicht deine Zeiten. Nimmst du ein Gerät aus dem Synchronisieren, löscht die App dessen Sync-Datei. In der Commit-Geschichte des Repos bleibt sie, bis du sie dort löschst.
- **Einstellungen → Module und Profile → Alles zurücksetzen** legt vorher eine Sicherung des alten Stands im Browser an. Ganz weg sind die Daten erst, wenn du im Browser die Website-Daten der Seite löschst.

Fragen, Fehler und Wünsche zur App schreibst du bitte als [Issue](https://github.com/davidsaluda/zeiterfassung-app/issues). Issues sind öffentlich. Anliegen, die nicht öffentlich sein sollen, schickst du an [zeiterfassung.app@icloud.com](mailto:zeiterfassung.app@icloud.com). Das betrifft vor allem deine Datenschutzrechte. Einer Verarbeitung aus berechtigtem Interesse kannst du aus Gründen deiner besonderen Situation jederzeit widersprechen (Art. 21 DSGVO). Schreib dafür formlos an diese Adresse. Für die Protokolle von GitHub wendest du dich direkt an GitHub.

Dort stehen auch deine Rechte, auch das Recht auf Widerspruch gegen die Server-Protokolle von GitHub (Art. 21 DSGVO), und an wen du dich dafür wendest.

## Wo die Daten liegen

| Fassung | Ort |
|---|---|
| Windows | im Ordner `%LOCALAPPDATA%\Zeiterfassung` deines Benutzerprofils |
| Android | im Speicher der App auf dem Gerät |
| Web-App (iPhone, iPad, Browser) | im Speicher des Browsers, am iPhone und iPad im Speicher der App auf dem Home-Bildschirm |
| Server (Docker) | auf dem Server im Ordner `ablage/`, je Person ein eigener Ordner |

Das öffentliche Repo der App enthält nie Zeiten oder Namen. GitHub zählt dort nur die Downloads.

## Fehlerprotokoll

- Die App merkt sich die letzten 50 unerwarteten Fehler nur auf diesem Gerät (**Einstellungen → Über die App**). Sie sendet sie nie. Weitergeben kannst nur du sie, mit **Kopieren**. Mehr dazu: [Fehlerprotokoll](Bedienung-Daten-und-Sync#fehlerprotokoll).
- Das Protokoll des Servers (Docker) nennt bei einem Fehler nur seine Art, den Bereich der App (ohne Datum) und die Stelle im Programm, nie deine Eingaben. Nur wenn der Betreiber zur Fehlersuche `HO_DEBUG=1` setzt, kommen auch Meldungstexte und volle Pfade ins Protokoll.

## Gelöschte Tage (Papierkorb)

- Geleerte Tage und gelöschte Einträge bleiben 30 Tage im Papierkorb, nur auf diesem Gerät.
- So lange stehen sie auch in Sicherungsdateien aus dieser Zeit. Vor jeder Sicherung räumt die App den Papierkorb auf. Älteres ist dann weg.
- Mit **Endgültig löschen** entfernst du einen Eintrag früher, nach einer Rückfrage. Das lässt sich nicht rückgängig machen. In Sicherungsdateien, die du vorher gemacht hast, steht er weiter.
- Beim Einspielen einer Sicherung kommt der Papierkorb nicht mit. Mehr dazu: [Papierkorb](Bedienung-Daten-und-Sync#papierkorb).

## Verschlüsselung

- Die Sync-Dateien und die Sicherung der Android-App und der Web-App (Datei `.zsich`) sind mit AES-256-GCM verschlüsselt. Der Schlüssel entsteht aus deinem Passwort (PBKDF2-SHA256). Das Passwort verlässt dein Gerät nie.
- Ohne das Passwort kann niemand diese Dateien lesen, auch du nicht. Es lässt sich nicht zurückholen.
- **Unter Windows und auf dem Server ist die Sicherung nicht verschlüsselt.** „Sicherung herunterladen“ liefert die Datenbank als `.db`, ebenso die tägliche Sicherung im Datenordner. Lege diese Dateien nicht ungeschützt in eine Cloud.
- Ein Server mit Anmeldung speichert die Anmelde-Passwörter nur als PBKDF2-SHA256-Wert, nie im Klartext.

## Fremde Bausteine in der App

- Die Android-App liest den QR-Code beim Koppeln mit einem eingebauten Baustein (ZXing). Sie baut keine Verbindung auf.
- Die Web-App verschlüsselt mit einem eingebauten Baustein (pycryptodome), weil ihr Python im Browser keine eigene mitbringt. Sie rechnet nur und baut keine Verbindung auf. Die Windows-App, die Android-App und der Server (Docker) nutzen dafür OpenSSL.
- Der Python-Kern der Web-App ist ein eigener Bau von Pyodide mit einer neueren Datenbank (SQLite 3.55.0). Er baut keine Verbindung auf und lädt nichts nach.

![Hilfe: Bausteine und Lizenzen von ZXing bis pycryptodome](bilder/datenschutz-lizenzen.jpg)

## Android und die Google-Sicherung

- Die verschlüsselte Sicherung der Android-App liegt im Cloud-Ordner deines eigenen Kontos. Die Verbindung dorthin macht dein Gerät, nicht die App.
- Die Gerätesicherung von Google nimmt die Datenbank mit. Die App verschlüsselt sie dafür nicht eigens.
  - Ab Android 9 geht das nur mit Bildschirmsperre. Die Kopie ist dann verschlüsselt.
  - Unter Android 7 und 8 sichert Google die App gar nicht, auch nicht beim Umzug per Kabel. Nutze dort eine Sicherungsdatei.
  - Passwort-Schlüssel und GitHub-Token sind ausgenommen.
- Die Benachrichtigung „Gehen vergessen?“ entsteht nur im Gerät.
  - Dafür fragt die App einmal nach dem Recht für Benachrichtigungen (ab Android 13). Lehnst du ab, bleibt sie aus.
  - Damit sie auch nach einem Neustart kommt, startet Android die App dafür kurz im Hintergrund.
  - Verbindungen gehen dabei nur zu deinem eigenen Sync-Ziel, wenn du eines eingerichtet hast. Die App synchronisiert vor der Erinnerung einmal.
  - Siehe [Benachrichtigung „Gehen vergessen?“](Bedienung-Zeiten-und-Stempeluhr#benachrichtigung-gehen-vergessen-android).
- Auch die Benachrichtigung, solange die Uhr läuft, und das Widget entstehen nur im Gerät, ohne Verbindung.
- Willst du das nicht, schalte in den Android-Einstellungen die Google-Sicherung für Apps aus.
- Die Kamera nutzt die App nur zum Scannen des QR-Codes beim Koppeln. Android fragt erst beim ersten Scannen. Ohne Kamera geht alles andere weiter.
- Ab Android 17 fragt die App nach dem Recht „Geräte in der Nähe“. Sie fragt erst, wenn du einen eigenen Server im eigenen Netz, das Koppeln per Code oder „Dieses Gerät als Speicherort“ nutzt.
  - Android verlangt das Recht für jede Verbindung im eigenen Netz.
  - Die App sucht damit keine Geräte. Sie verbindet sich nur mit den Adressen, die du einträgst.
  - Ohne das Recht gehen diese Wege nicht.
  - Zeigt der Name deines Servers zu Hause auf eine Adresse im eigenen Netz, braucht auch er das Recht. Scheitert das Synchronisieren mit deinem Server und fehlt das Recht, bittet die App deshalb auch dann darum.
  - GitHub, der Cloud-Ordner und ein Server mit öffentlicher Adresse brauchen es nicht.
  - Siehe [Android](Android#recht-geräte-in-der-nähe-ab-android-17).

## Server: nur mit Anmeldung oder im eigenen Netz

Ohne Anmeldedienst fragt der Server nach keinem Passwort. Wer ihn im Netz erreicht, sieht die Daten. Betreibe einen Server nur in einem privaten Netz oder hinter einem geschützten Zugang. Mehr dazu: [Server (Docker)](Server-Docker).

- Für die Liste deiner Anmeldungen merkt sich der Anmeldedienst je Anmeldung nur grob die Art, zum Beispiel „Browser · Chrome · Windows“ oder „Android-App“. Bei Apps merkt er sich dazu den Gerätenamen, seit wann die Anmeldung besteht und wann sie zuletzt aktiv war. Die IP-Adresse und den ganzen Browser-Kennsatz merkt er sich nie. Das bleibt nur so lange, wie die Anmeldung gilt. Eine Sicherung des Servers enthält es, solange sie aufbewahrt wird. Unter **Einstellungen → Geräte und Anmeldung**, Kachel „Angemeldete Geräte“, siehst du alle. Dort meldest du einzeln oder überall sonst ab.
- Gegen Raten und Missbrauch zählt der Anmeldedienst je Adresse falsche Passwörter und Links, Anfragen bei „Passwort vergessen“ und neue Konten. Bei IPv6 zählt er nur den Netzanteil, den eingegebenen Namen nur als Prüfsumme.
  - Nach einer Anmeldung merkt er sich 30 Tage lang, von welcher Adresse du dich angemeldet hast. Das liegt nur im Arbeitsspeicher. Ein Neustart des Servers löscht es.
  - Nur eine laufende Sperre (höchstens eine Stunde) steht auch in einer Datei auf dem Server, damit sie einen Neustart übersteht.

![Anmeldekachel des Servers mit Anmeldedienst](bilder/datenschutz-server-anmeldung.jpg)
