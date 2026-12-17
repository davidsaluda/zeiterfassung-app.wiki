# Server (Docker): Fragen und Fehler

Alle Meldungen des Servers mit Anmeldedienst ([Server (Docker)](Server-Docker)) und der Geräte, die mit ihm synchronisieren.

## Auf der Anmeldeseite

| Meldung | Abhilfe |
|---|---|
| „Benutzername/E-Mail oder Passwort falsch.“ | Prüfe die Eingabe. Hast du das Passwort vergessen, setzt ein Admin es zurück und gibt dir einen Einmal-Code ([Server (Docker): Personen verwalten](Server-Docker-Admin)). Hast du noch kein Passwort, trage den Einmal-Code in das Feld „Passwort“ ein. Ein falscher oder abgelaufener Code (er gilt 72 Stunden) meldet ebenfalls „Benutzername/E-Mail oder Passwort falsch.“ und zählt als Fehlversuch. Ist der Code verloren, setzt der Admin noch einmal zurück. Der alte Code gilt dann nicht mehr. |
| „Zu viele Fehlversuche. Bitte später noch einmal versuchen (höchstens eine Stunde).“ | Warten. Die Sperre wächst mit jedem Fehlversuch, höchstens 1 Stunde. Trifft es alle Personen zugleich: siehe [Server und Container](#server-und-container). |
| „Für \<Name\> ist noch kein Passwort festgelegt. Bitte jetzt eines festlegen.“ | Kommt nach einem gültigen Einmal-Code. Das neue Passwort zweimal eintragen und **Passwort festlegen und anmelden** wählen. |
| Eine gesperrte Person kann sich nicht anmelden (Meldung wie bei falschem Passwort). | Ein Admin wählt bei dir **Entsperren**. Ein Gerät, das sich bei gesperrtem Konto anmelden will, bekommt die Meldung unter [Synchronisieren mit dem Server](#synchronisieren-mit-dem-server). |
| „Gerade kann sich hier niemand anmelden.“ | Alle Personen sind gesperrt. Ist „Neu anlegen“ offen, steht darunter der Knopf **Neu anlegen**. Sonst den Zugang wiederherstellen wie unter [Alle Admins ausgesperrt](Server-Docker-Admin#alle-admins-ausgesperrt). |
| „Neu anlegen ist gerade abgeschaltet. Bitte bei einer Person melden, die hier verwaltet.“ | Ein Admin wählt bei „Neu anlegen“ **Für alle freigeben** oder **Nur mit Einladung** (auf neuen Servern ist es nach dem ersten Admin gesperrt). Bei „nur mit Einladung“ gibt er der Person die Adresse und einen Einladungs-Code. |
| „Von hier wurden gerade zu viele Personen angelegt. Bitte später noch einmal versuchen.“ | Später noch einmal. |
| „Es sind schon 20 Personen angelegt, mehr geht nicht.“ | Grenze erreicht. Eine nicht mehr gebrauchte Person löschen. |
| „Diesen Benutzernamen kann man nicht nehmen. Bitte einen anderen wählen.“ | Einen anderen Benutzernamen wählen. Dieselbe Meldung kommt beim Ändern in der Kachel „Person“. |
| „Diese E-Mail-Adresse kann man nicht nehmen. Bitte eine andere wählen.“ | Eine andere E-Mail-Adresse wählen. |
| „Diesen Anzeigenamen gibt es schon. Bitte einen anderen wählen.“ | Einen anderen Anzeigenamen wählen. |
| „Der Benutzername braucht 3 bis 80 Zeichen: …“ | Nur a bis z, 0 bis 9, Punkt, Unterstrich, Bindestrich, oder eine E-Mail-Adresse. |
| „Der Anzeigename darf keine Steuerzeichen und keines dieser Zeichen enthalten: …“ | Die Zeichen `< > & " '` weglassen. |
| „Mindestens 12 Zeichen, mit Groß- und Kleinbuchstaben, Zahl und Sonderzeichen.“ (ab Werk, sonst die Regeln, die der Admin eingestellt hat) | Ein Passwort wählen, das diese Regeln erfüllt. Siehe [Passwort-Regeln](Server-Docker-Admin#passwort-regeln). |
| „Die beiden Passwörter sind verschieden.“ | Beide Felder neu eintippen. |
| „E-Mail-Versand gestört. Bitte später noch einmal versuchen.“ | Kommt beim Ändern der E-Mail-Adresse oder bei einem Benutzernamen mit @, solange der E-Mail-Versand gestört ist. Später erneut versuchen. Als Admin den Grund unter [E-Mail-Versand einrichten](Server-Docker-Admin#e-mail-versand-einrichten) ansehen. |
| „Bitte neu anmelden.“ | Die Sitzung ist abgelaufen (30 Tage ohne Nutzung, höchstens 90 Tage nach der Anmeldung). Neu anmelden. Kommt es sofort wieder: siehe [Server und Container](#server-und-container). |
| „Anfrage von einer fremden Seite abgelehnt“ | Die Seite direkt über ihre eigene Adresse aufrufen, nicht aus einer fremden Seite heraus. |
| „Der Dienst startet gerade. Bitte gleich noch einmal versuchen.“ | Kurz warten. Bleibt es, das Protokoll des Containers ansehen. |
| „Gerade viel zu tun. Bitte gleich noch einmal versuchen.“ | Kurz warten. |

![Anmeldeseite: „Benutzername/E-Mail oder Passwort falsch.“ nach einem falschen Einmal-Code](bilder/nas-einmal-code-fehler.jpg)

## Admin

| Meldung | Abhilfe |
|---|---|
| „Das dürfen nur Admins.“ | Nur Admins verwalten Personen. |
| „Das ist der letzte Admin. Bitte vorher eine andere Person zum Admin machen.“ | Erst bei einer zweiten Person **Zum Admin machen** wählen. |
| „Diesen Eintrag gibt es im Papierkorb nicht.“ | Seite neu laden. |
| „Bitte einen Benutzernamen eingeben.“ | Bei „Gelöschte Personen“ erst „Benutzername beim Wiederherstellen“ ausfüllen. |

![„Personen verwalten“ mit der Meldung zum letzten Admin](bilder/nas-letzter-admin.jpg)

## Server und Container

| Meldung oder Zeichen | Abhilfe |
|---|---|
| „Unbekannte Adresse. Bitte den Namen dieser Seite in HO_HOSTS eintragen und den Anmeldedienst neu starten.“ (Fehler 421) | Der Name in der Adresszeile fehlt in `HO_HOSTS`, `HO_HOSTS` ist leer (dann gehen nur IP-Adressen und `localhost`) oder der Proxy ändert den Kopf `Host`. Eintragen und das Projekt neu erstellen ([Server (Docker): compose.yaml anpassen](Server-Docker#composeyaml-anpassen)). |
| „Zu viele Fehlversuche“ trifft alle | `ANMELDEDIENST_PROXY` fehlt: Alle Anfragen über den Proxy zählen als eine Adresse. Adresse des Proxys eintragen. |
| Im Protokoll: „Anmeldedienst: Anfragen kommen über einen Proxy, ANMELDEDIENST_PROXY ist aber nicht gesetzt. Sperren zählen dann für alle zusammen.“ | Ebenso: `ANMELDEDIENST_PROXY` eintragen. |
| Im Protokoll: „Anmeldedienst: HO_HOSTS ist leer, die Seite antwortet nur unter IP-Adressen und localhost. …“ | Den Namen der Seite in `HO_HOSTS` eintragen. |
| „Bitte neu anmelden.“ kommt sofort wieder | Die Seite über HTTPS öffnen. `ANMELDEDIENST_SICHER=1` sendet die Anmeldung nur über HTTPS. |
| Seite lädt nicht, 502 oder 504 vom Proxy | Läuft der Container? Ziel des Proxys (`http://localhost:8100`) prüfen, Protokoll ansehen. |
| „Die App kann ihre Daten nicht speichern: Der Datenordner ist nicht beschreibbar. Die Ordner gehören nicht dem Benutzer …“ (Fehler 503, auch bei `/health`), im Protokoll „… nicht beschreibbar (Benutzer <uid>:<gid>) …“ | Die Ordner `data/` oder `ablage/` (oder Dateien darin) gehören nicht dem Benutzer des Containers: Docker hat fehlende Ordner als root angelegt, oder eine ältere Fassung lief als root. Projekt stoppen, im Ordner mit `compose.yaml` `sudo chown -R <uid>:<gid> data ablage` (Nummern aus `.env`), Projekt wieder starten ([Ordner dem Benutzer geben](Server-Docker#ordner-dem-benutzer-geben)). |
| Das Projekt startet nicht: „Bitte PUID in .env setzen (id <benutzer>)“ oder „Bitte PGID in .env setzen“ | Neben `compose.yaml` fehlt `.env` mit `PUID` und `PGID`, oder ein Wert ist leer. [Eigene ID ermitteln](Server-Docker#eigene-id-ermitteln) und `.env` anlegen. Liegt `.env` schon da und der Fehler bleibt, liest dein Container Manager sie nicht: die Zahlen direkt in `compose.yaml` eintragen (Schritt 4 dort). |
| „Nachtsicherung am … fehlgeschlagen. Ordner „sicherung“ im Datenordner prüfen (Rechte, freier Platz).“ (rot auf der Seite **Sicherung** und in „Zu tun“) | Der Ordner `sicherung` im Datenordner gehört nicht deinem Benutzer, oder der Platz ist voll. Abhilfe wie unter [Ordner dem Benutzer geben](Server-Docker#ordner-dem-benutzer-geben), sonst Platz schaffen. Die App läuft weiter. Beim nächsten Start und in der nächsten Nacht versucht sie es erneut. |
| Synchronisieren des Servers über GitHub schlägt fehl | Der Container löst `api.github.com` nicht auf. In `compose.yaml` die Zeilen zu `dns` einkommentieren und den eigenen DNS-Server eintragen. |

## Synchronisieren mit dem Server

Diese Meldungen zeigen Windows- und Android-App nach **Adresse speichern** (am Feld „Adresse des Servers“ in der Kachel „Eigener Server als Speicherort“) oder in der Statuszeile unter **Daten → Synchronisieren**. Einrichten: [Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren).

![Android: Hinweis „Dieses Gerät ist beim Server abgemeldet …“](bilder/sync-server-abgemeldet.jpg)

| Meldung | Abhilfe |
|---|---|
| „Der Server verlangt eine Anmeldung: Benutzername oder E-Mail und Passwort eintragen“ | Benutzername oder E-Mail-Adresse (nicht Anzeigename) und Passwort eintragen und **Adresse speichern** wählen. |
| „Der Server nimmt Sync-Dateien erst an, wenn dort ein Sync-Passwort festgelegt ist. …“ | Im Browser am Server anmelden, unter **Daten → Synchronisieren** das Sync-Passwort festlegen (dasselbe wie auf dem Gerät), dann am Gerät **Jetzt synchronisieren**. |
| „Benutzername/E-Mail oder Passwort falsch. Neues Konto? Dann das Passwort zuerst im Browser am Server festlegen.“ | Eingabe prüfen. Neues Konto: erst im Browser am Server anmelden und das Passwort festlegen. |
| „Zu viele Versuche. Die Anmeldung ist für eine Weile gesperrt. Bitte später noch einmal versuchen.“ | Warten, dann neu anmelden. |
| „Der Server kennt dieses Gerät nicht mehr (abgemeldet oder Passwort geändert). Bitte neu anmelden.“ | Das Gerät wurde entfernt, das Passwort geändert oder die Person gesperrt. Neu anmelden. |
| „Dieses Konto kann gerade kein Gerät anmelden (gesperrt oder noch ohne Passwort). Bitte erst im Browser am Server anmelden.“ | Im Browser am Server anmelden und das Passwort festlegen, oder einen Admin wegen der Sperre fragen. |
| „Mit Anmeldung nur über https. Bitte die Adresse des Servers mit https angeben und neu anmelden.“ | Adresse mit `https://` eintragen. Der Server braucht dafür einen Reverse-Proxy mit Zertifikat. |
| „Zertifikat des Servers nicht vertraut. Bitte das Zertifikat der eigenen Zertifikatsstelle im Gerät eintragen. Ohne Anmeldung geht auch die Adresse mit http, IP und Port.“ | Ein öffentlich vertrautes Zertifikat verwenden oder das Zertifikat der eigenen Zertifikatsstelle im Gerät eintragen. |

Unter dem Feld für die Adresse steht der Stand dauerhaft, bis er behoben ist:

| Hinweis | Abhilfe |
|---|---|
| „Der Server verlangt eine Anmeldung: Benutzername oder E-Mail und Passwort eintragen und „Adresse speichern“ wählen.“ | Wie oben. |
| „Dieses Gerät ist beim Server abgemeldet (Passwort geändert oder unter „Angemeldete Geräte“ abgemeldet). Bitte mit Benutzername oder E-Mail und Passwort neu anmelden.“ | Benutzername oder E-Mail und Passwort eintragen, **Adresse speichern**. |
| „Zu viele Anmeldeversuche. Bitte später noch einmal versuchen.“ | Warten. |
| „Dem Zertifikat des Servers vertraut dieses Gerät nicht. Adresse prüfen oder das Zertifikat auf diesem Gerät einrichten.“ | Wie oben beim Zertifikat. |

Meldungen zum Synchronisieren über GitHub: [Synchronisieren über GitHub](GitHub-Synchronisieren#meldungen). Allgemeine Fragen: [Fragen und Fehler](Fragen-und-Fehler).
