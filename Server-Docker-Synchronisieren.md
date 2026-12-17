# Server (Docker): Geräte synchronisieren

Du hast einen eigenen Server mit der Zeiterfassung ([Server (Docker)](Server-Docker))? Dann synchronisieren Windows, Android und die Web-App am iPhone direkt mit ihm. Jede Person verbindet nur ihre eigenen Geräte, mit ihrem eigenen Benutzernamen. Oben in der App zeigt das Sync-Symbol den Stand, ein Tipp darauf synchronisiert sofort.

![Daten → Synchronisieren, aufgeklappt „Anderen Speicherort einrichten“: Liste „So synchronisiert diese Fassung“ (Server)](bilder/synchronisieren.jpg)

## Windows und Android mit dem Server verbinden

1. Am Server im Browser anmelden. Neues Konto: dort zuerst das Passwort festlegen. Dann in der Server-Oberfläche unter **Daten → Synchronisieren** das **Sync-Passwort** festlegen (**Passwort festlegen**). Ohne dieses Passwort nimmt der Server keine Sync-Dateien an, das Gerät meldet „Der Server nimmt Sync-Dateien erst an, wenn dort ein Sync-Passwort festgelegt ist.“ Reihenfolge: erst am Server, dann am Gerät dasselbe Passwort. Ältere Windows- und Android-Versionen zeigen stattdessen die Passwortfrage.
2. In der Windows- oder Android-App **Daten → Synchronisieren** öffnen. Ist noch nichts eingerichtet, zeigt die App die Kachel „Synchronisieren“ mit „Noch kein Gerät verbunden.“ Dort **Einrichten** wählen. (**Alle Einstellungen zeigen** öffnet stattdessen die volle Kachel „Mit anderen Geräten synchronisieren“, die Angaben sind dieselben.)
3. Schritt „Wo sollen die Daten liegen?“: **Eigener Server** wählen.

   ![Schritt 1 von 4: „Wo sollen die Daten liegen?“ mit „Eigener Server“](bilder/sync-einrichten-weg.jpg)

4. Bei „Adresse des eigenen Servers, so wie im Browser (auch mit IP und Port)“ die Adresse eintragen, zum Beispiel `https://zeit.example.org`. Ohne `http://` oder `https://` nimmt die App `https`.

   ![Schritt 2 von 4: Adresse des eigenen Servers](bilder/sync-einrichten-server.jpg)

5. Bei **Benutzername oder E-Mail (nur bei einem Server mit Anmeldung)** den Benutzernamen oder die E-Mail-Adresse eintragen, nicht den Anzeigenamen.
6. Bei **Passwort beim Server (wird nicht gespeichert)** das Passwort der Anmeldeseite eintragen. Dann **Weiter**. Das Gerät bekommt einen eigenen Geräte-Schlüssel, und es geht weiter mit Schritt 3. In der Kachel „Eigener Server als Speicherort“ (nach **Alle Einstellungen zeigen**) steht dann „Beim Server angemeldet als Gerät“ mit dem Namen des Geräts.

   In der Kachel „Eigener Server als Speicherort“ meldet die App „Der Server verlangt eine Anmeldung …“, solange das Gerät noch nicht angemeldet ist:

   ![Kachel „Eigener Server als Speicherort“: Der Server verlangt eine Anmeldung](bilder/sync-server-anmeldung.jpg)

7. Schritt „Sync-Passwort eingeben“: Trage dasselbe Sync-Passwort ein wie am Server (mindestens 12 Zeichen), dann **Weiter**. Auf allen Geräten und am Server gilt dasselbe Passwort ([Sync-Passwort](Synchronisieren#sync-passwort)). Der Schritt heißt „Sync-Passwort festlegen“, solange am Server noch keine Sync-Datei liegt. Dann gibst du das Passwort zweimal ein.
   - Der Schritt heißt „Sync-Passwort festlegen“, solange am Server noch keine Sync-Datei liegt.
   - Er entfällt, wenn schon ein Passwort festgelegt ist, zum Beispiel das Passwort der Sicherung.
   - Ein älteres, kürzeres Passwort gilt weiter, wenn es zu vorhandenen Sync-Dateien passt.
   - Am Desktop und am Server geht das auch in der vollen Kachel mit **Passwort festlegen**. Unter Android legst du es dort nicht fest, sondern unter **Daten → Sicherung**, Kachel „Sichern“, Abschnitt „Passwort der Sicherung“, mit **Passwort festlegen**.
8. Schritt „Zum ersten Mal synchronisieren“: **Jetzt synchronisieren**, dann **Fertig**. **Automatisch synchronisieren** eingeschaltet lassen.

Gut zu wissen:

- Das Passwort der Anmeldung speichert die App nicht, nur den Schlüssel für dieses Gerät.
- **Abmelden** neben „Beim Server angemeldet als Gerät“ löscht den Schlüssel auf dem Gerät.

  ![Kachel „Eigener Server als Speicherort“: „Beim Server angemeldet als Gerät“ mit Knopf „Abmelden“](bilder/sync-server-angemeldet.jpg)

- **Mit Anmeldung nur über https.** Der Server braucht ein Zertifikat, dem das Gerät vertraut. Eine Adresse mit `http` lehnt die App ab, solange der Server eine Anmeldung verlangt.
- Ist das Gerät abgemeldet, hat es zu viele Versuche oder vertraut es dem Zertifikat nicht, wird das Sync-Symbol rot. Das Synchronisieren ruht, bis du dich neu angemeldet hast. Meldungen und Abhilfe: [Server (Docker): Fragen und Fehler](Server-Docker-Fragen-und-Fehler#synchronisieren-mit-dem-server).

## iPhone, iPad und Browser am Server

Sie brauchen keine eigene App.

1. Die Adresse des Servers im Browser öffnen und anmelden.
2. Für iPhone und iPad die Adresse mit `/mobil/` am Ende nehmen, zum Beispiel `https://zeit.example.org/mobil/`. Unter **Daten → Synchronisieren** führt auch der Knopf **Öffnen** bei „Web-App fürs Handy (läuft auch ohne Verbindung)“ dorthin.

   ![Handy: Zeile „Web-App fürs Handy (läuft auch ohne Verbindung)“ mit „Öffnen“](bilder/nas-mobil-handy.jpg)

3. In Safari über *Teilen* **Zum Home-Bildschirm** wählen und die App immer von dort starten.
4. In der Web-App unter **Daten → Sicherung**, Kachel „Sichern“, Abschnitt „Passwort der Sicherung“, dasselbe Passwort wie auf den anderen Geräten festlegen (**Passwort festlegen**). Unter **Daten → Synchronisieren** gibt es dafür kein eigenes Feld.
5. Fertig. Die Web-App synchronisiert von selbst mit dem Server: beim Öffnen (erst wenn der Live-Stand steht, ohne Netz gar nicht), beim Zurückkehren in die App (höchstens einmal je Minute), alle 15 Minuten und mit **Jetzt synchronisieren**. Solange sie sichtbar ist, sieht sie Änderungen anderer Geräte am Server nach wenigen Sekunden (ohne Verbindung dazu alle 90 Sekunden). Antwortet der Server nicht, bricht die App nach 15 Sekunden ab. Ohne Verbindung arbeitest du weiter, das Synchronisieren holt es später nach. Wie lange eine Änderung bis zum anderen Gerät braucht: [Wann synchronisiert wird](Synchronisieren#wann-synchronisiert-wird).

Die Web-App fürs Handy braucht eine https-Adresse, der das Handy vertraut. Ist die Seite nur über http mit IP und Port erreichbar, am iPhone die normale Seite benutzen (mit Verbindung, auch über VPN) und zum Home-Bildschirm hinzufügen.

## Geräte verwalten

1. Am Server im Browser **Einstellungen → Geräte und Anmeldung** öffnen.
2. Die Kachel **Angemeldete Geräte** zeigt jeden Browser und jede App, mit der du angemeldet bist, mit Art, „angemeldet seit“ und „zuletzt aktiv“. Dein aktuelles Gerät ist als **Dieses Gerät** markiert.
3. Ein verlorenes oder altes Gerät mit **Abmelden** abmelden und die Rückfrage mit **Gerät abmelden** bestätigen. Es ist sofort abgemeldet und meldet sich nur mit Passwort neu an.
4. **Alle anderen Geräte abmelden** meldet alle anderen Browser und Apps ab, dieses Gerät bleibt angemeldet.

   ![Kachel „Angemeldete Geräte“: dieser Browser als „Dieses Gerät“, ein anderer Browser und zwei Apps je mit „Abmelden“, unten „Alle anderen Geräte abmelden“](bilder/nas-angemeldete-geraete.jpg)

   ![Rückfrage „Windows Arbeitsrechner (Windows-App) abmelden?“ mit „Gerät abmelden“](bilder/nas-geraet-entfernen.jpg)

- Höchstens **10 Apps** je Person. Kommt eine elfte dazu, fällt die älteste weg. Browser zählen nicht mit.
- Ein **neues Passwort** oder **Passwort zurücksetzen** meldet **alle** Geräte der Person ab. Eine **Sperre** durch den Admin löscht ihre Geräte. Danach auf jedem Gerät neu anmelden.

## Server ohne Anmeldung

Läuft die Zeiterfassung ohne Anmeldedienst (eine Person, kein Login), tragen Windows- und Android-App nur die Adresse ein, Benutzername und Passwort bleiben leer. Hier geht auch `http` mit IP und Port, auch über VPN.

![Synchronisieren: „Eigener Server als Speicherort“ mit http-Adresse, Benutzername und Passwort leer, Knopf „Adresse speichern“](bilder/sync-server-ohne-anmeldung.jpg)

## Sicherheit

- Die Sync-Dateien auf dem Server sind mit deinem Sync-Passwort verschlüsselt. Der Server kann sie nicht lesen.
- Betreibe den Server nur im eigenen Netz oder hinter einem geschützten Zugang (zum Beispiel VPN).

## Andere Wege

- Ohne Server über das eigene GitHub-Repo: [Synchronisieren über GitHub](GitHub-Synchronisieren). Das geht auch zusätzlich zum Server.
- Cloud-Ordner, Koppeln per Code, ein Gerät als Speicherort im WLAN, iPhone am Windows-Rechner: [Synchronisieren: Überblick](Synchronisieren).
- Wann synchronisiert wird, Konflikte und Abschalten: [Synchronisieren](Synchronisieren#wann-synchronisiert-wird).
