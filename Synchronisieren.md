# Synchronisieren: Überblick

Synchronisieren heißt: Alle deine Geräte haben denselben Stand. Jedes Gerät legt seine Einträge als eine verschlüsselte Datei (`abgleich-….zsich`) an einem gemeinsamen **Speicherort** ab und liest die Dateien der anderen Geräte. Du richtest es in der App unter **Daten → Synchronisieren** ein.

Wer die App nur auf einem Gerät nutzt, braucht das nicht. Sichern musst du trotzdem, siehe [Synchronisieren ersetzt keine Sicherung](#synchronisieren-ersetzt-keine-sicherung).

## Welcher Weg passt zu mir?

| Weg | Fassungen | Wann es passt | Anleitung |
|---|---|---|---|
| **GitHub** (eigenes privates Repo) | Windows, Android, Web-App von GitHub Pages, eigener Server | Geräte an verschiedenen Orten, kein eigener Server | [Über GitHub](GitHub-Synchronisieren) |
| **Eigener Server** | Windows, Android, Web-App vom eigenen Server | du hast einen eigenen Server mit der Zeiterfassung (Docker, zum Beispiel auf einer NAS) | [Mit dem eigenen Server](Server-Docker-Synchronisieren) |
| **Cloud-Ordner** | Windows, Android | alle Geräte sehen denselben Ordner (zum Beispiel Google Drive, iCloud Drive, OneDrive) | [Cloud-Ordner](#cloud-ordner) |
| **Per Code mit einem anderen Gerät** | Windows, Android | beide Geräte im selben WLAN oder VPN, ohne Konto | [Koppeln per Code](#koppeln-per-code) |
| **Dieses Gerät als Speicherort** | Windows, Android | die anderen Geräte im selben WLAN oder VPN synchronisieren direkt mit diesem | [Speicherort im eigenen Netz](#speicherort-im-eigenen-netz) |
| **Sync-Dateien von Hand** | Web-App | ohne GitHub und ohne Server, Dateien selbst austauschen | [Web-App: Dateien von Hand](#web-app-dateien-von-hand) |

- Oben auf der Seite steht „So synchronisiert diese Fassung“. Dort stehen nur die Wege, die es auf deinem Gerät gibt.
  - Unter Windows und Android erscheint die Liste vor dem Einrichten erst nach **Alle Einstellungen zeigen**.
  - Ist ein Speicherort eingerichtet, steht sie im Aufklapper **Anderen Speicherort einrichten**.
  - Bei einer neuen Einrichtung siehst du vorher nur die Kachel „Synchronisieren“.

  ![Windows: „So synchronisiert diese Fassung“ mit Koppeln, Cloud-Ordner, eigenem Server, Speicherort, iPhone und GitHub](bilder/sync-wege-windows.jpg)

- Mehrere Wege gleichzeitig gehen auch.
- **Umzug auf ein anderes Gerät:** Gehe zu **Einstellungen → Geräte und Anmeldung**, Kachel **Auf ein anderes Gerät umziehen**. **Umzug starten** öffnet ein Blatt mit beiden Wegen.
  - Beide Geräte sollen weiterlaufen: Nimm Synchronisieren. Wähle am neuen Gerät denselben Speicherort mit demselben Sync-Passwort, oder koppele per Code.
  - Einmaliger Umzug: Erstelle am alten Gerät eine Sicherung. Spiele sie am neuen Gerät mit **Wiederherstellen** ein (siehe [Sicherung](Bedienung-Daten-und-Sync#sicherung)).
  - Beim ersten Start öffnet „Ja, Daten holen“ dasselbe Blatt.
- Die Seite besteht aus Kacheln. Oben steht die Kachel „Mit anderen Geräten synchronisieren“. Du siehst nur die Kacheln, die es in deiner Fassung gibt.
  - In der obersten Kachel stehen die Liste der Wege, das Passwort, der Schalter „Automatisch synchronisieren“ und **Jetzt synchronisieren**.
  - Ist ein Speicherort eingerichtet, steht dort oben die Statuszeile mit **Jetzt synchronisieren**. Sie lautet „Alles auf dem Stand“, „Länger nicht synchronisiert“, „Wartet auf den nächsten Sync“ (gelb wie die Wolke), „Bitte prüfen“ oder „Noch nicht synchronisiert“. Die Liste der Wege und die übrigen Speicherorte stehen dann unter **Anderen Speicherort einrichten**.
  - Darunter hat jedes Thema seine Kachel: **Konflikte**, **Cloud-Ordner**, **Eigener Server als Speicherort**, **Im selben Netz**, **GitHub als Speicherort** und **Geräte koppeln**.
  - Eine Meldung steht in der Kachel, in der du etwas getan hast. Ein Fehler bei Adresse, Repo oder Ordner steht gleich unter dem Feld.
- Ist noch kein Speicherort eingerichtet, stehen die Kacheln der Speicherorte (Cloud-Ordner, Server, Im selben Netz, GitHub) über der Kachel „Mit anderen Geräten synchronisieren“. Richte also erst einen Speicherort ein.
  - **Jetzt synchronisieren** ist bis dahin gesperrt.
  - Der Grund steht sichtbar darunter, zum Beispiel „Erst oben einen Speicherort einrichten.“ oder „Erst oben das Passwort festlegen.“
- iPhone und iPad haben keine eigene App. Sie nutzen die [Web-App](iPhone-iPad-Browser) und synchronisieren über GitHub, über den eigenen Server, der die Web-App ausliefert, oder mit [Sync-Dateien von Hand](#web-app-dateien-von-hand). Koppeln per Code und Cloud-Ordner gehen dort nicht, das lässt der Browser nicht zu.
- Ohne Server und ohne GitHub kann das iPhone auch die Windows-App bedienen: [iPhone am Windows-Rechner bedienen](#iphone-am-windows-rechner-bedienen).

### Einrichten an Windows und Android

Ist noch nichts eingerichtet, führt dich die App in vier Schritten:

1. **Daten → Synchronisieren** öffnen und **Einrichten** wählen.

   ![Kachel „Synchronisieren“: Noch kein Gerät verbunden, Knopf „Einrichten“](bilder/sync-noch-kein-geraet.jpg)
2. Schritt 1 „Wo sollen die Daten liegen?“: einen Weg antippen (**Cloud-Ordner**, **Eigener Server**, **Per Code mit einem anderen Gerät**, **Dieses Gerät als Speicherort** oder **GitHub**).

   ![Schritt 1 von 4: „Wo sollen die Daten liegen?“](bilder/sync-einrichten-weg.jpg)
3. Schritt 2: die Angaben des Wegs eintragen, dann **Weiter** (beim Koppeln: **Koppeln**).

   ![Schritt 2 von 4 am Beispiel „Eigener Server“](bilder/sync-einrichten-server.jpg)
4. Schritt 3 „Sync-Passwort festlegen“: Passwort zweimal eingeben, **Weiter**. Liegen am Speicherort schon Sync-Dateien deiner anderen Geräte, heißt der Schritt „Sync-Passwort eingeben“: Gib dann einmal dasselbe Passwort ein wie dort. Ist auf diesem Gerät schon ein Passwort festgelegt (zum Beispiel vom Koppeln), fällt der Schritt weg.

   ![Schritt 3 von 4: Sync-Passwort festlegen](bilder/sync-einrichten-passwort.jpg)
5. Schritt 4 „Zum ersten Mal synchronisieren“: **Jetzt synchronisieren**, danach **Fertig**. Kann die App dabei die Datei eines anderen Geräts nicht lesen, zeigt sie ein Feld für das Sync-Passwort. Dort das Passwort deiner anderen Geräte eingeben und noch einmal **Jetzt synchronisieren**.

   ![Schritt 4 von 4: Zum ersten Mal synchronisieren](bilder/sync-einrichten-erste.jpg)

**Alle Einstellungen zeigen** zeigt statt der Schritte alle Wege und Schalter auf einmal. In Schritt 1 beendet **Abbrechen** die Schritte ohne Änderung. Ab Schritt 2 steht dort **Zurück**. Mit **Weiter** in Schritt 2 (beim Koppeln: **Koppeln**) sind Weg und Angaben gespeichert. **Zurück** nimmt das nicht zurück.

In der Web-App und am eigenen Server gibt es diese Schritte nicht. Dort stehen die Felder direkt auf der Seite.

## Sync-Passwort

Das Sync-Passwort verschlüsselt die Sync-Dateien (AES-256). Es verlässt nie dein Gerät.

- Mindestens 12 Zeichen. Ein älteres, kürzeres Passwort (ab 8 Zeichen) gilt weiter, wenn es zu deinen vorhandenen Sync-Dateien passt.
- **Auf allen Geräten dasselbe.** Sonst kann ein Gerät die Dateien der anderen nicht lesen.
- Es ist nirgends gespeichert. **Niemand kann ein vergessenes Passwort auslesen.** Am besten im Passwort-Manager aufbewahren.
- Wo du es festlegst:
  - Windows: in Schritt 3 der Einrichtung oder auf der Seite unter „Passwort für Synchronisieren und Sicherung“, Knopf **Passwort festlegen**.
  - Android: in Schritt 3 der Einrichtung oder unter **Daten → Sicherung**, Kachel „Sichern“, Abschnitt „Passwort der Sicherung“.
  - Web-App (iPhone, iPad, Browser): unter **Daten → Sicherung**, Kachel „Sichern“, Abschnitt „Passwort der Sicherung“.
  - Eigener Server: auf der Seite unter „Passwort für Synchronisieren und Sicherung“.
- Auf Android und in der Web-App ist es zugleich das Passwort der verschlüsselten Sicherung.
- Am iPhone schlägt Safari ein „starkes Passwort“ vor. **Nicht übernehmen.** Dein eigenes Passwort eintippen oder aus dem Passwort-Manager einsetzen.

**Passwort ändern oder neu festlegen** (auch wenn das alte vergessen ist):

1. Auf einem Gerät ein neues Passwort festlegen. Windows und Server: **Passwort neu festlegen (auch wenn das alte vergessen ist)** aufklappen, zweimal eingeben, **Neues Passwort festlegen**. Android und Web-App: unter „Passwort der Sicherung“ **Passwort ändern**.
2. Danach auf **jedem** anderen Gerät dasselbe neue Passwort festlegen.

![Aufgeklappt: „Passwort neu festlegen (auch wenn das alte vergessen ist)“](bilder/sync-passwort-neu.jpg)

Deine Einträge bleiben dabei unberührt. Ältere Sicherungen öffnet weiter nur das alte Passwort.

Kommt ein neues Gerät dazu, fragt die App einmal nach dem Passwort (Feld „Passwort (nur nötig, wenn ein neues Gerät dazukommt)“, Hinweis „Ein anderes Gerät wartet“).

![Hinweis „Ein anderes Gerät wartet“ über dem Feld für das Passwort](bilder/sync-anderes-geraet-wartet.jpg)

## Cloud-Ordner

Jedes Gerät legt seine Sync-Datei in einen Ordner deines Cloud-Speichers. Das Übertragen macht das Programm des Cloud-Speichers, nicht die App.

**Windows:**

1. Den Ordner im Cloud-Speicher anlegen, zum Beispiel „Zeiterfassung“ in Google Drive, iCloud Drive oder OneDrive.
2. In der App in der Kachel „Cloud-Ordner“ im Feld „Ganzer Pfad“ den **ganzen Pfad** eintragen.
3. **Ordner speichern** (in der Einrichtung: **Weiter**).

   ![Windows: Kachel „Cloud-Ordner“ mit dem Feld „Ganzer Pfad“ und dem Knopf „Ordner speichern“](bilder/sync-cloud-ordner-windows.jpg)

**Android:**

1. **Cloud-Ordner wählen** antippen. Es öffnet sich die Ordnerauswahl des Geräts.
2. Einen Ordner in Google Drive (oder einen anderen Ordner) wählen. Die App darf nur in diesen einen Ordner schreiben.

   ![Android: Einrichtung Schritt 2, Cloud-Ordner mit „Cloud-Ordner wählen“](bilder/sync-cloud-ordner-android.jpg)

Der Ordner ist auf Android derselbe wie für die [verschlüsselte Sicherung](Android#sichern).

## Koppeln per Code

Zwei Geräte (Windows oder Android) im selben WLAN oder VPN verbinden, ohne Adresse und Passwort zu tippen.

1. Auf dem schon eingerichteten Gerät unter **Daten → Synchronisieren**, in der Kachel **Geräte koppeln** **Code anzeigen** wählen. Dafür muss dort ein Sync-Passwort festgelegt sein.

   ![Kachel „Geräte koppeln“ mit QR-Code, Code und dem Hinweis, dass er 5 Minuten gilt](bilder/sync-koppeln-code.jpg)

2. Auf dem neuen Gerät den Code unter „Code vom anderen Gerät“ eingeben. Android kann den Code auch mit **QR-Code scannen** lesen.
3. **Koppeln**.

- Der Code gilt **5 Minuten** und für genau ein Gerät. **Neuen Code anzeigen** macht einen neuen.
- Das neue Gerät bekommt Passwort und Speicherort vom ersten, auch Repo und Token von GitHub, wenn es ein fein abgestuftes Token für ein privates Repo ist. Sonst sagt die App, warum GitHub nicht mitkam. Verbinde dann GitHub am neuen Gerät von Hand.
- Das erste Gerät bleibt danach Speicherort, aber nur in diesem Netz und ohne Anmeldung. In einem anderen Netz ist der Speicherort zu, zurück im Netz der Kopplung wieder offen.
- Synchronisiert das neue Gerät schon mit einem eigenen Server, fragt die App nach. **Gerät trotzdem koppeln** ersetzt diese Verbindung samt Anmeldung.

  ![Rückfrage beim Koppeln, wenn das Gerät schon mit einem eigenen Server synchronisiert: „Gerät trotzdem koppeln“](bilder/sync-koppeln-trotzdem.jpg)

- In der Web-App und am eigenen Server gibt es kein Koppeln.

## Speicherort im eigenen Netz

Mit dem Schalter **Dieses Gerät als Speicherort** in der Kachel **Im selben Netz** wird ein Windows-Rechner oder ein Android-Gerät selbst zum Speicherort. Die anderen Geräte im selben WLAN oder VPN synchronisieren direkt mit ihm, solange die App dort läuft.

1. Ein Sync-Passwort festlegen. Ohne Passwort geht der Schalter nicht.
2. Den Schalter **Dieses Gerät als Speicherort** einschalten.
3. Die App zeigt die Adresse, zum Beispiel `http://192.0.2.10:8793`.

   ![Schalter „Dieses Gerät als Speicherort“ eingeschaltet, mit Adresse](bilder/sync-speicherort-netz.jpg)

   Fragt die App **Ist das dein Heimnetz?**, und du bist gerade zu Hause (oder in deinem VPN): **Ja, mein Heimnetz** tippen. Die Freigabe öffnet sich nur in einem Netz, das du so bestätigt hast. In einem fremden WLAN bleibt sie zu.
4. Auf den anderen Geräten diese Adresse in der Kachel „Eigener Server als Speicherort“ eintragen (die IP, keinen Gerätenamen) und **Adresse speichern**. Der Port muss zwischen 1 und 65535 liegen.

- Erreichbar sind nur die verschlüsselten Sync-Dateien, nicht die App.
- Lesen und schreiben darf nur ein Gerät, das den Schlüssel des Sync-Passworts kennt. Das ist ein Gerät, das vorher gekoppelt wurde oder dasselbe Passwort hat. Fremde im Netz bekommen eine Abweisung.
- Es gelten Grenzen: höchstens 4 MB je Gerät und 64 MB für alle Sync-Dateien zusammen.
- Ist der Platz voll, meldet das Gerät, dass der Speicherort die Datei nicht annimmt. Entferne dann ein nicht mehr genutztes Gerät oder wähle einen anderen Speicherort.
- Fragt Windows nach dem Netzzugriff: für private Netze erlauben.
- Verlässt das Gerät das Netz, schließt sich der Speicherort nach etwa einer Minute von selbst. Steht „Pausiert“ da und bist du wieder im richtigen Netz, den Schalter einmal aus- und wieder einschalten.

  ![Hinweis „Pausiert: Der Speicherort ist gerade zu.“ unter dem Schalter „Dieses Gerät als Speicherort“](bilder/sync-speicherort-pausiert.jpg)

## iPhone am Windows-Rechner bedienen

Ohne Server, ohne GitHub und ohne Synchronisieren: Das iPhone oder iPad öffnet im selben WLAN oder VPN die Oberfläche der Windows-App.

1. In der Windows-App unter **Daten → Synchronisieren** in der Kachel **Im selben Netz** den Schalter **Diese Zeiterfassung am iPhone oder iPad bedienen** einschalten.

   ![Schalter „Diese Zeiterfassung am iPhone oder iPad bedienen“ eingeschaltet, mit QR-Code](bilder/sync-iphone-bedienen.jpg)

2. Am iPhone die Kamera auf den QR-Code halten und den Link in Safari öffnen.
3. Als Lesezeichen sichern oder über **Teilen → Zum Home-Bildschirm** ablegen.

- Das Handy zeigt und ändert direkt die Daten des Rechners. Es gibt nichts zu synchronisieren.
- Es geht nur, solange die App am Rechner läuft.
- Der Zugang gilt am Handy 7 Tage nach der letzten Nutzung, spätestens aber 30 Tage nach dem Scannen. Danach den Code noch einmal scannen.
- **Die Verbindung ist nicht verschlüsselt.** Nur im eigenen WLAN oder VPN nutzen. **Den Code niemandem zeigen:** Wer ihn hat, kann im selben Netz deine Zeiten lesen und ändern.
- Der Code gilt 10 Minuten und nur für ein Handy. Danach zeigt die Kachel von selbst einen neuen.
- Unter **Verbundene Handys** stehen alle Handys mit „verbunden seit“ und „zuletzt benutzt“. **Handy abmelden** sperrt ein Handy sofort. Es kommt erst mit einem neuen QR-Code wieder herein.
- Aus- und wieder Einschalten meldet alle Handys ab.

## Web-App: Dateien von Hand

Die Web-App von https://davidsaluda.github.io/zeiterfassung-app/ kann nicht selbst in einen Cloud-Ordner schreiben. Am einfachsten ist [GitHub](GitHub-Synchronisieren). Ohne GitHub tauschst du die Sync-Dateien von Hand aus:

1. **Jetzt synchronisieren**, dann **Meine Sync-Datei speichern**.
2. Die Datei in den Sync-Ordner der anderen Geräte legen (zum Beispiel in iCloud Drive). Eine ältere Datei dieses Geräts ersetzen.
3. Aus demselben Ordner die Datei eines anderen Geräts wählen: **Datei eines anderen Geräts einlesen**.

![Web-App: „Jetzt synchronisieren“, „Meine Sync-Datei speichern“ und „Datei eines anderen Geräts einlesen“](bilder/sync-webapp-dateien.jpg)

## Wann synchronisiert wird

Ist der Schalter **Automatisch synchronisieren** an, synchronisiert die App von selbst. So läuft es ab, wenn du nicht selbst **Jetzt synchronisieren** wählst:

| Fassung | Beim Öffnen | Nach einer Änderung | Beim Zurückkehren in die App | Sonst |
|---|---|---|---|---|
| Windows | sofort | sobald Rückgängig weg ist, spätestens nach 1 Minute | sofort, höchstens einmal je Minute | alle 10 Minuten, solange die App läuft. Mit eigenem Server prüft sie jede Minute die Liste der Ablage und gleicht ab, sobald ein anderes Gerät etwas abgelegt hat (mit GitHub prüfen Windows, Android und der Server ebenfalls jede Minute, ein Blick auf die Liste des Repos) |
| Android | sofort | sobald Rückgängig weg ist, spätestens nach 1 Minute | sofort, höchstens einmal je Minute | alle 10 Minuten, solange die App offen ist. Mit eigenem Server prüft sie jede Minute die Liste der Ablage und gleicht ab, sobald ein anderes Gerät etwas abgelegt hat (mit GitHub prüfen Windows, Android und der Server ebenfalls jede Minute, ein Blick auf die Liste des Repos) |
| Web-App von GitHub Pages (iPhone, iPad, Browser) | sofort | 5 Sekunden nach der letzten Änderung, sobald Rückgängig weg ist, und sofort, wenn du das Handy sperrst oder die App wechselst | sofort, höchstens einmal je Minute | alle 10 Minuten, nur solange sie offen ist |
| Web-App vom eigenen Server (`/mobil/`) | sofort | 5 Sekunden nach der letzten Änderung, sobald Rückgängig weg ist, und sofort, wenn du das Handy sperrst oder die App wechselst | sofort, höchstens einmal je Minute | alle 10 Minuten, nur solange sie offen ist. Dazu hält sie bei sichtbarer Seite eine Anfrage beim Server offen und sieht so sofort, wenn ein anderes Gerät etwas abgelegt hat (ohne Verbindung dazu alle 90 Sekunden ein Blick auf die Liste der Ablage). Synchronisiert wird nur, wenn ein anderes Gerät etwas abgelegt hat |
| Eigener Server | 1 Minute nach dem Start, beim Öffnen der Seite sofort | sobald Rückgängig weg ist, wenige Sekunden danach | sofort, höchstens einmal je Minute | alle 10 Minuten, rund um die Uhr. Legt ein anderes Gerät eine neue Datei ab, liest der Server sie nach wenigen Sekunden |

- **Warum erst nach Rückgängig:** Nach dem Speichern steht bis zu einer Minute **Rückgängig** bereit. So lange wartet das Synchronisieren, damit nichts hinausgeht, was du gleich zurücknimmst. Ist es vorbei, geht die Änderung nach wenigen Sekunden hinaus. Spätestens nach einer Minute schaut die App nach.
- In der Web-App startet jede weitere Änderung die 5 Sekunden neu. Mehrere Änderungen hintereinander ergeben so einen Lauf. Steht noch **Rückgängig** bereit, wartet auch die Web-App, bis es weg ist.
- Die Web-App vom eigenen Server synchronisiert nur mit diesem Server, nicht über GitHub. Ist dort noch GitHub verbunden, **Verbindung trennen**.
- iPhone und iPad lassen Web-Apps nicht im Hintergrund laufen. Auch Android kann eine App im Hintergrund anhalten.
- Nachts synchronisiert nichts extra. Der Server macht nachts nur seine Sicherung.

**Wenn es nicht klappt:**

- Ist das Netz, der eigene Server, Google Drive oder GitHub gerade nicht erreichbar (zum Beispiel unterwegs), versucht die App es nach 1, 5 und 15 Minuten noch einmal. Danach versucht sie es alle 10 Minuten.
  - Das gilt auch, wenn „Jetzt synchronisieren“ daran scheitert.
  - Kommt das Netz zurück, synchronisiert sie sofort.
  - Auch nach der nächsten Änderung und beim Zurückkehren in die App versucht sie es wieder.
- Lehnt GitHub das Token ab, erscheint die Warnung sofort, und die App wartet, bis du das Token erneuerst.
- Die Warnung unter „Zu tun“ nennt den Speicherort, an dem es zuletzt nicht geklappt hat (zum Beispiel GitHub). Sie bleibt wie die rote Wolke oben, bis es genau dort wieder klappt, auch wenn ein anderer Speicherort inzwischen synchronisiert hat.
- Ein nicht erreichbarer Server oder GitHub bleibt unter Windows, Android und am Server still.
- Braucht der Fehler dich (falsches Passwort, Anmeldung nötig, Konflikt, Speicher voll), versucht es die App nicht schneller. Sie wartet, bis du es behebst.
- Andere Fehler: Die Wolke oben wird rot. In „Zu tun“ steht sofort „Das letzte Synchronisieren ist fehlgeschlagen.“

  ![„Zu tun“ meldet: Das letzte Synchronisieren ist fehlgeschlagen, mit Knopf „Ansehen“](bilder/sync-fehler-zutun.jpg)

- Lag das letzte gelungene Synchronisieren 7 Tage oder länger zurück (zum Beispiel weil der Server die ganze Zeit nicht erreichbar war), steht in „Zu tun“ zum Beispiel „Seit 7 Tagen nicht synchronisiert (zuletzt am 15.11.2026).“

**Jetzt synchronisieren** oder das Sync-Symbol (Wolke) oben synchronisiert sofort. Zusätzlich:

- Es geht auch, wenn **Automatisch synchronisieren** aus ist.
- Es synchronisiert mit allen eingerichteten Speicherorten auf einmal.
- Es wartet nicht auf **Rückgängig**. Die letzte Änderung lässt sich danach nicht mehr zurücknehmen.
- Es nimmt das Passwort aus dem Feld „Passwort (nur nötig, wenn ein neues Gerät dazukommt)“ mit.
- Es meldet auch, wenn GitHub nicht erreichbar ist.

**Wie lange es dauert:**

- Eine Änderung geht unter Windows, Android und am Server hinaus, sobald Rückgängig weg ist (spätestens nach 1 Minute). In der Web-App geht sie nach 5 Sekunden hinaus.
- Das andere Gerät holt sie beim Öffnen oder Zurückkehren in die App sofort. Sonst holt es sie spätestens nach 10 Minuten, aber nur, solange die App dort läuft.
- Windows und Android holen Änderungen vom eigenen Server binnen etwa einer Minute.
- Beim Cloud-Ordner kommt die Zeit dazu, die das Programm des Cloud-Speichers zum Übertragen braucht.

**Laufende Stempeluhr (seit 16.12.2026, Sync-Format 13):** Die laufende Stempeluhr wandert mit.

- Kommen, Pause, Weiter, Gehen, Verwerfen und „Beginn korrigieren“ erscheinen auf den anderen Geräten wie geänderte Tage.
- Liefen vor dem Synchronisieren auf zwei Geräten Uhren, gilt das frühere Kommen. Die andere Uhr nennen „Daten prüfen“ und „Zu tun“ mit Uhrzeit, bis du ihre Zeit nachgetragen hast.
- Ein Stopp (Gehen oder Verwerfen) beendet nur die Uhr, die du dort beendest, nie eine andere, die inzwischen auf einem anderen Gerät läuft.
- Ein Gerät mit älterer Version meldet „bitte aktualisieren“.
- Der eigene Server liest die Datei eines Geräts nach wenigen Sekunden, wenn dort **Automatisch synchronisieren** an ist. Am Server (Docker) ist der Schalter ab Werk an, sobald das Synchronisieren eingerichtet ist.
- Seine offene Seite zeigt die Uhr gleich danach, ohne Verbindung spätestens nach 90 Sekunden.
- Die Web-App vom eigenen Server sieht Änderungen am Server ebenso nach wenigen Sekunden.
- Übernimmt die App eine Uhr, die ein anderes Gerät gestartet oder zuletzt geändert hat, sagt sie das einmal je Uhr. Ein Beispiel ist „Uhr läuft seit 07:45 (von Laptop)“. Der Name ist der des Geräts, das die Uhr zuletzt geschrieben hat.
- Auf dem Handy kommt dazu eine leise Benachrichtigung („Kommen um 07:45 auf Laptop – die Uhr läuft auch hier“), wenn die Benachrichtigung zur laufenden Uhr an ist.

Weitere Hinweise:

- Das Sync-Symbol (die Wolke) zeigt den Stand.
  - Grün heißt: Alles ist synchronisiert.
  - Rot heißt: Fehler, Konflikt, Anmeldung oder Passwort nötig. Antippen führt dann zur Seite **Synchronisieren**.
  - Ist deine Anmeldung beim Server abgelaufen, wird die Wolke rot, und die Seite bietet **Anmelden**.
  - Gelb heißt: Die Automatik ist an, der letzte Sync ist länger als 15 Minuten her, und die App ist seit mindestens einer Minute sichtbar. Der nächste Sync läuft bald. Rot hat Vorrang.
  - Der Stand steht im Namen des Knopfs, keine Uhrzeit neben der Wolke.
- Der Schalter **Automatisch synchronisieren** geht beim Einrichten eines Speicherorts (Cloud-Ordner, eigener Server, GitHub) von selbst an, außer du hast ihn vorher selbst ausgeschaltet. Aus: nur noch von Hand mit **Jetzt synchronisieren** oder der Wolke.
- Die Statuszeile oben in der Kachel zeigt, wann zuletzt synchronisiert wurde („zuletzt vor 5 Min.“, ab einem Tag mit Datum und Uhrzeit, zum Beispiel am 22.11.2026, 14:05), wie viele Geräte dabei sind (dieses mitgezählt) und wie viele Geräte gelesen und Änderungen übernommen wurden.

  ![Schalter „Automatisch synchronisieren“ an](bilder/sync-automatisch.jpg)

- Unter Windows, Android und am eigenen Server hält eine offene Seite eine Anfrage bei der eigenen App offen. So zeigt sie sofort an, wenn das Synchronisieren im Hintergrund etwas übernommen hat.
  - Fällt das aus (kein Netz, Server oder App gerade nicht erreichbar), schaut die Seite alle 90 Sekunden nach.
  - Das ist kein Synchronisieren: Dabei geht nichts zu anderen Geräten.

## Erstes Synchronisieren und Konflikte

- Beginne mit dem Gerät, auf dem deine Einträge schon stehen.
- Einträge, die nur auf einem Gerät stehen, kommen **ohne Rückfrage** auf alle anderen.
- Vorher deshalb auf jedem Gerät nachsehen, dass dort nur echte Einträge stehen (keine Testeinträge, keine Beispieldaten).
- Steht derselbe Tag auf zwei Geräten verschieden, erscheint er in der Kachel **Konflikte**. Oben steht dann ein Band mit **Entscheiden**.
  1. Je Eintrag **Dieses Gerät** oder **Anderes Gerät** wählen. Der neuere Eintrag ist hervorgehoben.
  2. Oder für alle auf einmal: **Überall dieses Gerät** oder **Überall das andere Gerät**.
  Bis du entscheidest, gilt der Eintrag dieses Geräts. Die App überschreibt nichts von selbst.

  ![Kachel „Konflikte“ mit „Dieses Gerät“ und „Anderes Gerät“](bilder/sync-konflikte.jpg)

- Gelöschte Tage bleiben gelöscht.
- **Alle Geräte brauchen dieselbe Version der App.**
  - Schreibt ein Gerät ein neueres Sync-Format, meldet ein Gerät mit älterer Version „bitte aktualisieren“.
  - Das jetzige Format 13 kam mit der laufenden Stempeluhr im Sync (16.12.2026).
  - Meldet die App „Ein anderes Gerät benutzt eine neuere Version der App“, aktualisiere dieses Gerät.

  ![Statuszeile mit dem Hinweis „2 Änderungen eines anderen Geräts nicht übernommen“](bilder/sync-uebersprungen.jpg)

## Stand der Geräte

Über der Liste der Geräte zeigt eine Ampel, ob alle Geräte denselben Stand haben:

- **Grün:** „Alle Geräte auf demselben Stand“.
- **Gelb:** „<Gerät> hinkt seit <Datum> hinterher“ oder „<Gerät> benutzt eine ältere App-Version“.
  - Ein Gerät hinkt hinterher, wenn eine Änderung von diesem Gerät seit mindestens einem Tag noch nicht bei ihm angekommen ist. Das Datum ist der Tag dieser Änderung.
  - Ein Gerät, das nichts Neues ablegt, hinkt deshalb nicht.
  - Ist die Ampel gelb, steht das auch oben in der Kachel: „Synchronisiert, aber nicht alle Geräte auf dem Stand“ statt „Alles auf dem Stand“.
- Weicht der Stand ab, ohne dass ein Gerät hinkt, steht „Noch nicht alle Geräte auf demselben Stand. Das gleicht sich beim nächsten Synchronisieren an.“
- Ist der Stand eines Geräts noch unbekannt, steht „Der Stand eines Geräts ist unbekannt: Seine Sync-Datei ist hier noch nicht gelesen.“
- Nach einem App-Update muss das Gerät einmal synchronisieren, dann verschwindet der Hinweis „ältere App-Version“. Dabei legt es einmal eine neue Sync-Datei ab, auch ohne geänderte Daten.
- Beides ist nicht grün. Nach dem nächsten Synchronisieren gleicht sich das meist an.

In der Liste steht je Gerät „gleicher Stand wie dieses Gerät“, „hinkt seit …“ oder „Stand weicht noch ab“.

- Hinkt ein Gerät seit mehr als 7 Tagen hinterher, meldet auch [Zu tun](Bedienung-Zu-tun) das. Die Meldung ist gelb, nennt keinen Namen und lässt sich mit „Nicht mehr zeigen“ ausblenden. Welches Gerät es ist, zeigt diese Liste.
- Grundlage sind nur Zeiten, Versionen und Namen aus den Sync-Dateien. Es gibt keine Inhalte und keine zusätzliche Verbindung.
- Gehen die Uhren der Geräte verschieden, kann die Grenze um die Differenz abweichen.
- Steht in einer Sync-Datei eine Zeit in der Zukunft, weil die Uhr eines Geräts falsch ging und zurückgestellt wurde, hält das die Automatik nicht an. Eine abgebrochene Antwort zählt als Netzfehler, nicht als ungültige Datei.
- Ist die eigene Datei im Ziel beschädigt, legt die App sie beim nächsten Synchronisieren neu ab.

## Liste der Geräte

Die Seite Synchronisieren zeigt, welche Geräte beim Synchronisieren dabei sind. Je Gerät stehen dort Name, Fassung, grob das Gerät, App-Version, der Zeitpunkt des letzten Synchronisierens und die Kennung.

- Geräte-ID, Name und Fassung dieses Geräts stehen unter **Einstellungen → Geräte und Anmeldung**, Kachel **Dieses Gerät**.
- Den eigenen Namen legst du im Feld **Name dieses Geräts** fest.
- Die Angaben stehen verschlüsselt in der Sync-Datei des Geräts, nie im Dateinamen. Eine Seriennummer oder IP-Adresse gehört nicht dazu ([Datenschutz](Datenschutz)).
- Ein altes Gerät entfernst du wie unten beschrieben.

## Aus der Synchronisierung entfernen

Jedes Gerät hat eine eigene Kennung. Wird die App neu installiert oder der Speicher des Browsers gelöscht (zum Beispiel die Web-App am iPhone), ist das ein **neues Gerät mit neuer Kennung**. Die Datei des alten Geräts bleibt am Speicherort und zählt in der Statuszeile weiter mit.

1. **Daten → Synchronisieren** öffnen.
2. Im Abschnitt **Geräte** steht zuerst dieses Gerät als „Name · dieses Gerät“, mit Kennung und dem Namen seiner Sync-Datei. Das gilt auch, wenn noch nichts eingerichtet ist.
   - Im Feld **Name dieses Geräts** legst du den Namen fest, den deine anderen Geräte sehen. Er darf höchstens 40 Zeichen haben. Bleibt das Feld leer, gilt die Vorgabe aus Fassung und Gerät, getrennt durch einen Mittelpunkt.
   - Darunter stehen alle anderen Geräte. Je Gerät siehst du Name, Fassung, grob das Gerät, den letzten Stand („zuletzt synchronisiert …“), die Kennung kurz und die App-Version.
   - Das Gerät wird so beschrieben: Android mit Hersteller und Modell, Web-App mit Browser und System, Windows-App mit „Windows“.
   - Ein Gerät mit älterer App-Version zeigt keine Angaben und heißt „Gerät mit älterer App-Version“.
   - Hat ein Gerät seit über 30 Tagen nichts geschrieben, steht dabei „seit über 30 Tagen nichts Neues: entfernen?“.
   - Die eigene Kennung findest du auch unter **Einstellungen → Geräte und Anmeldung**, Kachel **Dieses Gerät**. Ein Tipp darauf springt hierher und hebt den Eintrag hervor (siehe [Dieses Gerät](Bedienung-Einstellungen#dieses-gerät)).
   - Entfernen geht nicht in der Oberfläche, mit der das iPhone den Windows-Rechner bedient. Entferne das Gerät dort am Rechner oder in einer anderen Fassung.
   - In der Web-App vom eigenen Server löscht die App die Datei zuerst in der Ablage des Servers. Dafür braucht sie das Sync-Passwort.

   ![Abschnitt „Geräte“: dieses Gerät hervorgehoben nach dem Sprung aus den Einstellungen](bilder/sync-dieses-geraet.jpg)

   ![Liste der Geräte mit einem veralteten Gerät und „Gerät entfernen“](bilder/sync-andere-geraete.jpg)
3. Beim alten Gerät **Gerät entfernen** wählen.
4. Die Rückfrage mit **Gerät entfernen** bestätigen.

   ![Rückfrage vor dem Entfernen eines Geräts mit „Gerät entfernen“ und „Abbrechen“](bilder/sync-geraet-entfernen.jpg)

- Gelöscht wird nur die Sync-Datei dieses Geräts am Speicherort (Cloud-Ordner, GitHub, eigener Server oder freigegebenes Gerät). **Deine Einträge bleiben auf allen Geräten.**
- Das eigene Gerät lässt sich so nicht entfernen. Zum Aufhören: [Abschalten](#abschalten).
- Synchronisiert ein entferntes Gerät später doch wieder, ist es wieder dabei.
- Mit dem eigenen Server braucht **Gerät entfernen** das Sync-Passwort: vorher ins Feld „Passwort“ eintragen.

## Abschalten

1. **Einstellungen → Module und Profile** öffnen.
2. In der Kachel „Module“ unter „Daten“ den Schalter **Synchronisieren** ausschalten.

![Einstellungen → Module und Profile, Kachel „Module“ mit den Schaltern „Synchronisieren“ und „Synchronisieren über GitHub“](bilder/sync-abschalten-modul.jpg)

- Das gilt nur für dieses Gerät. „Synchronisieren“ ist das einzige Modul, das nicht auf die anderen Geräte wandert.
- Das Gerät meldet sich mit einem letzten Synchronisieren ab. Danach synchronisiert es nicht mehr: nicht von Hand, nicht automatisch und nicht als Speicherort für andere.
- Die anderen Geräte zählen mit (Zahl der Geräte in der Statuszeile) und synchronisieren weiter, solange es mindestens zwei sind.
- Ist ein Gerät allein übrig, schaltet es das Synchronisieren von selbst ab.
- Wieder einschalten: auf jedem Gerät denselben Schalter einschalten. Das Gerät wartet dann, bis ein zweites wieder mitmacht.
- Ohne GitHub oder ohne Koppeln: die Schalter **Synchronisieren über GitHub** und **Geräte koppeln** blenden nur diese Wege aus.

## Synchronisieren ersetzt keine Sicherung

Synchronisieren ist **keine Sicherung**. Löschst oder änderst du auf einem Gerät etwas aus Versehen, kommt der Fehler auf alle Geräte. Der Speicherort enthält nur verschlüsselte Dateien. Ist ein Gerät weg, holt ein neues dort den Stand. Gegen eigene Fehler hilft das nicht.

Sichere deshalb auf jedem Gerät zusätzlich:

- [Windows: Sichern](Windows#sichern)
- [Android: Sichern](Android#sichern)
- [iPhone, iPad und Browser: Sichern](iPhone-iPad-Browser#sichern)
- [Server (Docker): Sichern](Server-Docker#sichern)

Weiter: [Über GitHub](GitHub-Synchronisieren) · [Mit dem eigenen Server](Server-Docker-Synchronisieren) · [Fragen und Fehler](Fragen-und-Fehler)
