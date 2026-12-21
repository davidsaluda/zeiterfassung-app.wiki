# Server (Docker): Personen verwalten (Admin)

Für Admins eines Servers mit Anmeldedienst ([Server (Docker)](Server-Docker)). Alles steht in der App im Browser unter **Einstellungen → Geräte und Anmeldung**, Kachel **Personen verwalten**. Die Kachel sehen nur Admins.

Die zuerst angelegte Person ist Admin. Es bleibt immer mindestens ein Admin: Den letzten kannst du nicht herabstufen, sperren oder löschen.

## Personen

Jede Zeile zeigt Anzeigename, Benutzername und, wenn es eine gibt, die E-Mail-Adresse, dazu „Admin“, „gesperrt“, „Passwort offen“ und die Zahl der Geräte. Höchstens 20 Personen. Hier siehst du auch einen Benutzernamen, den jemand vergessen hat: Die Anmeldeseite zeigt keine Namen.

Jede Person hat ein Aufklappfeld **E-Mail-Adresse zum Anmelden** (leer: keine) mit dem Knopf **E-Mail speichern**. Die Adresse gilt zusätzlich zum Benutzernamen zum Anmelden.

![Einstellungen, „Geräte und Anmeldung“ mit „Personen verwalten“](bilder/nas-geraete-und-anmeldung.jpg)

| Knopf | Was passiert |
|---|---|
| **Sperren** / **Entsperren** | Gesperrt kann sich die Person nicht anmelden. Ihr Dienst stoppt, alle Sitzungen enden, ihre Geräte werden gelöscht. **Entsperren** startet den Dienst wieder. Die Geräte meldet die Person danach neu an. |
| **Passwort zurücksetzen** | Du bekommst einen **Einmal-Code** (siehe unten). Alle Sitzungen und Geräte der Person werden abgemeldet. |
| **Überall abmelden** | Nach der Rückfrage enden alle Browser-Sitzungen und Geräte der Person. Sie meldet sich danach überall neu mit Passwort an. Für dich selbst bleibt dieser Browser angemeldet. |
| **Zum Admin machen** / **Admin-Recht nehmen** | Admin-Recht geben oder nehmen. |
| **Löschen** | Nach der Rückfrage „\<Name\> löschen? …“ mit **Zugang löschen** stoppt der Dienst der Person sofort. Ihre Daten liegen danach unter **Gelöschte Personen**, sie sind nicht weg. |

![Rückfrage „Anna Beispiel überall abmelden?“ mit „Überall abmelden“ und „Abbrechen“](bilder/nas-ueberall-abmelden.jpg)

### Passwort zurücksetzen mit Einmal-Code

1. Bei der Person **Passwort zurücksetzen** wählen.
2. Die App zeigt den Einmal-Code **einmal** mit Kopierknopf. Nach dem Schließen zeigt sie ihn nicht noch einmal.

   ![Einmal-Code nach „Passwort zurücksetzen“](bilder/nas-einmal-code.jpg)

3. Den Code der Person geben, am besten persönlich.
4. Die Person trägt auf der Anmeldeseite ihren Benutzernamen oder ihre E-Mail-Adresse ein, im Feld **Passwort** den Einmal-Code („Noch kein Passwort? Dann hier den Einmal-Code eingeben.“) und wählt **Anmelden**. Es erscheint „Für \<Name\> ist noch kein Passwort festgelegt. Bitte jetzt eines festlegen.“ Dort legt sie bei „Passwort“ und „Passwort wiederholen“ ein neues Passwort nach den [Passwort-Regeln](#passwort-regeln) fest und wählt **Passwort festlegen und anmelden**.

   ![Anmeldeseite: Passwort mit Einmal-Code festlegen](bilder/nas-passwort-mit-code.jpg)

Ohne den Code geht es nicht. Der Code gilt 72 Stunden. Ein falscher Code meldet „Benutzername/E-Mail oder Passwort falsch.“ und zählt als Fehlversuch. Ist der Code verloren oder abgelaufen, setzt du noch einmal zurück: Der neue Code macht den alten ungültig.

### „Neu anlegen“ freigeben, sperren oder nur mit Einladung

- Zeile „„Neu anlegen“ auf der Anmeldeseite“: Sie nennt den Zustand (gesperrt, nur mit Einladung, für alle frei) und hat die Knöpfe für die beiden anderen: **Sperren**, **Nur mit Einladung**, **Für alle freigeben**.

  ![„Personen verwalten“: „Neu anlegen“ auf der Anmeldeseite: gesperrt, mit „Nur mit Einladung“ und „Für alle freigeben“](bilder/nas-neu-anlegen-freigeben.jpg)

- Solange es offen ist, legen sich Personen auf der Anmeldeseite selbst an. Die Kachel zeigt dann: „Offen: Wer die Anmeldeseite erreicht, kann sich selbst anlegen. Sperre das, wenn alle Personen angelegt sind.“
- Gibt es noch keine Person, ist es immer offen.
- Ab Werk ist es nach dem ersten Admin gesperrt, änderbar mit **Für alle freigeben** oder **Nur mit Einladung**.
- **Nur mit Einladung:** Die Anmeldeseite zeigt dann keinen Weg zum Neu anlegen. Mit **Einladungs-Code erzeugen** bekommst du einen Code, der **einmal** und **7 Tage** gilt. Das Blatt zeigt ihn nur einmal, zusammen mit der Adresse der Seite. Gib beides der Person weiter. Sie trägt den Code im Feld **Einladungs-Code** ein, bevor sie ihre Angaben macht. Ein falscher, abgelaufener oder schon benutzter Code bekommt dieselbe Meldung und zählt als Fehlversuch. Offen sind höchstens 50 Codes zugleich, dann fällt der älteste weg.

## Passwort-Regeln

Unter **Personen verwalten**, Abschnitt **Passwort-Regeln**, stellst du ein, was ein neues Passwort braucht: **Mindestlänge (Zeichen)** von 1 bis 128 und je einen Schalter für Großbuchstabe, Kleinbuchstabe, Zahl und Sonderzeichen. Dann **Regeln speichern**.

- Ab Werk: mindestens 12 Zeichen mit Groß- und Kleinbuchstaben, Zahl und Sonderzeichen.
- Die Regeln gelten für jedes neue Passwort: Neu anlegen, Festlegen mit Einmal-Code, Zurücksetzen per Link und die Befehle im Terminal. Die Formulare nennen die Regeln vorher.
- Gespeicherte Passwörter bleiben gültig. Es gibt keine Sperrliste.

![Abschnitt „Passwort-Regeln“: Mindestlänge 12, Schalter für Großbuchstabe, Kleinbuchstabe, Zahl und Sonderzeichen, Knopf „Regeln speichern“](bilder/nas-passwort-regeln.jpg)

## E-Mail-Versand einrichten

Mit E-Mail-Versand bestätigen neue Personen ihre Adresse per Link, und auf der Anmeldeseite gibt es **Passwort vergessen**. Ohne ihn verschickt der Server keine E-Mails.

1. Unter **Einstellungen → Geräte und Anmeldung → Personen verwalten** den Abschnitt **E-Mail-Versand einrichten** öffnen.
2. Bei **Anbieter** deinen Mail-Anbieter wählen. Das füllt SMTP-Server, Verschlüsselung und Port und zeigt einen Hinweis zum Anbieter. Mit **Eigener Server** trägst du alles selbst ein.
3. **Benutzer** (meist die ganze E-Mail-Adresse beim Anbieter), **Absender** (leer: der Benutzer), **Öffentliche Adresse dieses Servers** (die `https://`-Adresse, unter der man den Server von außen erreicht; sie steht in den Links der Mails) und das **Passwort** des Mail-Kontos eintragen.
4. **Speichern** wählen. Das gilt sofort, ohne Neustart.
5. **Test-Mail an mich** wählen. Die Mail geht an deine eigene bestätigte Adresse, höchstens eine je 30 Sekunden.

- Das Passwort liegt nur verschlüsselt auf deinem Server und wird nie angezeigt. Die Kachel sagt nur, ob eines gespeichert ist. Feld leer lassen behält es. Ändern sich Server, Port, Verschlüsselung oder Benutzer, musst du es neu eintragen. **Passwort entfernen** löscht es.
- Sicherungen des Datenordners enthalten das Passwort, verschlüsselt, mit dem Schlüssel daneben. Bewahre sie sicher auf.
- Erlaubt sind nur die Ports 25, 465, 587 und 2525, nur verschlüsselt (SSL/TLS oder STARTTLS). Der Mail-Server darf nicht auf den Server selbst (localhost), eine Link-Local- oder eine Multicast-Adresse zeigen. Ein Mail-Server im eigenen Netz geht.
- Gmail, iCloud und Yahoo brauchen ein **App-Passwort**, das normale Passwort geht dort nicht. Outlook.com und Microsoft 365 sind nicht nutzbar: Sie verlangen eine andere Anmeldung (OAuth2) und stehen ausgegraut in der Liste.
- **E-Mail-Versand ausschalten** löscht die Einrichtung samt Passwort. Danach geht alles wieder ohne Mails.
- Ist der Versand gestört (zum Beispiel das Passwort nicht mehr lesbar), zeigt die Kachel den Grund, und „Neu anlegen“ bleibt zu, bis du das Passwort neu einträgst.

## Gelöschte Personen

Unter der Liste der Personen, Überschrift „Gelöschte Personen“ (der Papierkorb des Servers). Jeder Eintrag zeigt Datum, Uhrzeit und Größe. Ist nichts drin, steht dort „Keine gelöschten Personen.“

- **Wiederherstellen:** Erst bei **Benutzername beim Wiederherstellen** einen neuen Benutzernamen eintragen, dann **Wiederherstellen** wählen. Der Eintrag wird als neue Person hergestellt. Du bekommst einen Einmal-Code für ihr erstes Passwort, wie oben.
- **Endgültig löschen:** löscht den Eintrag nach einer Rückfrage für immer. Das lässt sich nicht rückgängig machen.

  ![Gelöschte Personen: Rückfrage vor dem endgültigen Löschen](bilder/nas-papierkorb-endgueltig-loeschen.jpg)

Übernommene alte Datenordner bleiben, wo sie sind. Dann sagt die Meldung „Daten bleiben in“ mit dem Namen des Ordners.

## Geräte

Jede Person sieht ihre Geräte selbst unter **Einstellungen → Geräte und Anmeldung**, Kachel **Angemeldete Geräte**, und meldet dort ein verlorenes ab. Admins beenden unter **Personen verwalten** mit **Überall abmelden** alle Anmeldungen einer Person. Höchstens **10 Apps** je Person. Kommt eine elfte dazu, fällt die älteste weg. Browser zählen nicht mit. Mehr: [Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren#geräte-verwalten).

![Kachel „Angemeldete Geräte“: nur dieser Browser, noch keine App angemeldet](bilder/nas-meine-geraete-leer.jpg)

## Sperre nach Fehlversuchen

- Nach 5 Fehlversuchen für denselben eingegebenen Namen gibt es eine Sperre von 30 Sekunden. Benutzername und E-Mail-Adresse derselben Person zählen getrennt. Jede weitere Sperre dauert doppelt so lang, höchstens 1 Stunde.
- Auch jede Adresse wird gezählt, dort ab 30 Fehlversuchen. Steht ein Proxy davor, muss `ANMELDEDIENST_PROXY` gesetzt sein ([Server (Docker): compose.yaml anpassen](Server-Docker#composeyaml-anpassen)). Sonst zählen alle Anfragen über den Proxy als eine Adresse.
- Gibt es für einen Namen 50 Fehlversuche (aus allen Adressen zusammen), kommt die Person nur noch von bekannten Adressen hinein. Bekannt ist eine Adresse, von der sie sich in den letzten 30 Tagen angemeldet hat, oder ein Browser, mit dem sie schon angemeldet war. Aus anderen Netzen (etwa unterwegs im Mobilnetz) geht es erst nach der Wartezeit.
- Hat eine Person noch kein Passwort („Passwort offen“), zählt auch die Anmeldung eines Geräts als Fehlversuch, genau wie ein falsches Passwort.
- Das Konto verrät sich dabei nicht: Meldung, Sperre und Rechenzeit sind bei jedem Konto gleich. Auch die Anmeldeseite zeigt ein offenes Konto nicht an. „Passwort festlegen“ erscheint erst nach dem gültigen Einmal-Code.
- Sperrst du eine Person, werden auch ihre offenen Links aus Mails ungültig. Eine zurückgestellte Uhr verlängert Sperren und Wartezeiten nicht.
- Den gültigen Code hält keine Sperre auf. Ein falscher Code zählt als Fehlversuch.
- Das Anlegen vieler Personen von einer Adresse aus wird gebremst.
- **Anmeldesperren ansehen und aufheben:** Unter **Personen verwalten**, Abschnitt **Anmeldesperren**, steht jede gesperrte Person mit „gesperrt bis“ und der Art der Sperre. **Sperre aufheben** löst nach der Rückfrage die Sperren aller Namen der Person. Sie kann sich sofort wieder anmelden. Gesperrte unbekannte Namen und Adressen zeigt die App nur als Anzahl. Sperren einzelner Adressen bleiben und enden von selbst.

  ![Abschnitt „Anmeldesperren“: ben, gesperrt bis 28.11.2026, mit „Sperre aufheben“, darunter „Außerdem gesperrt: 2 unbekannte Namen, 1 Adresse.“](bilder/nas-anmeldesperren.jpg)

- Neue Version, Sicherung des Servers und die Prüfpunkte danach: [Server (Docker): Neue Version installieren](Server-Docker#neue-version-installieren), [Server (Docker): Sichern](Server-Docker#sichern).

## Alle Admins ausgesperrt

Dann hilft nur das Terminal des Servers (Synology: per SSH). Die Befehle laufen im Container `zeiterfassung`:

1. IDs anzeigen:

   ```
   docker exec -it zeiterfassung python /anmeldedienst/anmeldedienst.py liste
   ```

   Die Liste zeigt ID, Benutzername, Anzeigename, Datenordner und internen Port.
2. Eine Person zum Admin machen und ihre Sperre aufheben:

   ```
   docker exec -it zeiterfassung python /anmeldedienst/anmeldedienst.py admin-setzen <id oder benutzername>
   ```

3. Wenn nötig, ihr Passwort direkt neu setzen (fragt das neue Passwort im Terminal ab):

   ```
   docker exec -it zeiterfassung python /anmeldedienst/anmeldedienst.py passwort-setzen <id>
   ```

4. Den Container neu starten, damit Admin-Recht und Aufhebung der Sperre wirken (`docker restart zeiterfassung`, oder Projekt neu starten). `passwort-setzen` gilt dagegen sofort.
5. Danach im Browser anmelden.
