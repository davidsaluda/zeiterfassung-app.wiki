# Server (Docker)

Hier läuft die Zeiterfassung auf deinem eigenen Server, zum Beispiel einer NAS oder einem kleinen Linux-Rechner. Eine oder mehrere Personen können sie nutzen, höchstens 20. Die App läuft dort in **einem Docker-Container**.

Vorne steht der **Anmeldedienst**. Dort meldest du dich mit Benutzername oder E-Mail und Passwort an. Dahinter startet er für jede Person einen eigenen Dienst mit eigenen Daten. Niemand sieht die Daten der anderen. Alles läuft nur mit Python, ohne Zusatzpakete und ohne Cloud.

Jede Person nutzt die App danach im Browser. Die Windows-App, die Android-App und die Web-App am iPhone synchronisieren mit dem Server ([Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren)).

## Was du brauchst

| Was | Hinweis |
|---|---|
| Ein Rechner, der durchgehend läuft, zum Beispiel eine NAS | etwa Synology mit **Container Manager** (DSM 7.2 oder neuer) oder Linux mit Docker und Docker Compose |
| Internet beim ersten Start | Docker lädt das Image `python:3.15-slim` (festgeschrieben per Digest). Danach braucht der Server kein Internet, nur zum Synchronisieren über GitHub und für den Hinweis auf neue Versionen (Abfrage bei GitHub, nur für Admins, abschaltbar). |
| Ein Name für die Seite im eigenen Netz | zum Beispiel `zeit.example.org`, als DNS-Eintrag im Router oder in der Hosts-Datei |
| Ein Zertifikat für diesen Namen | Die Anmeldung geht nur über HTTPS (öffentliches Zertifikat oder eigene Zertifikatsstelle). |
| `Zeiterfassung-Server-Docker.zip` | aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) |

## Installieren

### Zip laden und prüfen

1. `Zeiterfassung-Server-Docker.zip` und `Zeiterfassung-Server-Docker.zip.sha256` aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) laden.
2. Prüfsumme vergleichen:
   - Windows (PowerShell): `Get-FileHash Zeiterfassung-Server-Docker.zip -Algorithm SHA256`, der Wert muss mit dem in der `.sha256`-Datei übereinstimmen.
   - Linux oder Terminal des Servers: `sha256sum -c Zeiterfassung-Server-Docker.zip.sha256`, es muss „OK“ erscheinen.
3. Stimmt der Wert nicht: Datei neu laden und nicht benutzen.
4. Zip in einen eigenen Ordner entpacken, zum Beispiel `zeiterfassung`.

### Inhalt des Zips

| Was | Wofür |
|---|---|
| `app/` | die App mit Oberfläche |
| `anmeldedienst/` | Anmeldung und Verteilung auf die Personen (dazu `README.md`, `compose-vorschlag.yaml`) |
| `compose.yaml` | das Docker-Projekt |
| `.env.beispiel` | Vorlage für `.env` mit deinen Nummern `PUID` und `PGID` (siehe [Eigene ID ermitteln](#eigene-id-ermitteln)) |

Neben `compose.yaml` gehören zwei Ordner, die du vor dem ersten Start selbst anlegst: `data/` (Personenliste, Anmeldungen) und `ablage/` (je Person ein Ordner mit den Zeiten und den Nachtsicherungen).

### Ordner anlegen

**Beispiel Synology (File Station):**

1. *File Station* öffnen.
2. Im freigegebenen Ordner `docker` einen Ordner `zeiterfassung` anlegen. Fehlt `docker`: *Systemsteuerung → Freigegebener Ordner → Erstellen*, Name `docker`.
3. Den entpackten Inhalt (`app`, `anmeldedienst`, `compose.yaml`, `.env.beispiel`) in diesen Ordner hochladen.
4. Darin die Ordner `data` und `ablage` anlegen. Danach gibst du sie deinem Benutzer, siehe [Ordner dem Benutzer geben](#ordner-dem-benutzer-geben).

**Anderer Server:** den entpackten Ordner dorthin legen, wo der Server Daten halten soll, zum Beispiel `/srv/zeiterfassung`.

**Rechte:** Der Container läuft nicht als root, sondern als dein Benutzer am Server. Die Nummern `PUID` und `PGID` stehen in `.env` und werden in der Zeile `user` in `compose.yaml` benutzt (siehe [Eigene ID ermitteln](#eigene-id-ermitteln)).

- In `data/` und `ablage/` muss der Container schreiben dürfen. Darum gehören beide Ordner diesem Benutzer (nächster Abschnitt).
- `app/` und `anmeldedienst/` bindet der Container nur lesend ein (`:ro`). Er muss sie nur lesen können. Die Daten liegen nie dort.
- Startet der Container nicht und das Protokoll meldet `Permission denied` unter `/app` oder `/anmeldedienst`, darf dein Benutzer die per Netzlaufwerk kopierten Dateien nicht lesen. Führe dann im Ordner mit `compose.yaml` `sudo chmod -R o+rX app anmeldedienst` aus und erstelle das Projekt neu.
- Seit 14.12.2026 sind alle Daten nur für deinen Benutzer lesbar. Das stellt der erste Start einmal um, nachdem er gesichert hat. Liest eine Sicherungsaufgabe am Server als anderer Benutzer, gib ihr eigene Rechte oder lass sie als dein Benutzer laufen.

### Ordner dem Benutzer geben

Einmal vor dem ersten Start, und nach einem Update von einer Fassung, die als root lief. Am Server im Ordner mit `compose.yaml` (Synology: SSH wie unter [Eigene ID ermitteln](#eigene-id-ermitteln)), mit deinen Nummern statt `<uid>:<gid>`:

```
mkdir -p data ablage
sudo chown -R <uid>:<gid> data ablage
```

Fehlen die Ordner beim Start, legt Docker sie als root an. Dann schreibt der Container nicht hinein, die Seite meldet „Die App kann ihre Daten nicht speichern … Abschnitt „Ordner dem Benutzer geben““ (Fehler 503, auch bei `/health`), und das Protokoll nennt den Ordner. Dann das Projekt stoppen, die zwei Befehle oben ausführen und das Projekt wieder starten.

### Eigene ID ermitteln

Der Container läuft als dein Benutzer am Server. Dessen Nummern stehen in `.env` neben `compose.yaml`. Ohne sie startet nichts, das Projekt meldet dann „Bitte PUID in .env setzen“. Eine feste Vorgabe gibt es bewusst nicht: Eine erfundene Nummer gehört keinem Benutzer, und du kämst nicht mehr an deine Dateien.

1. Am Server in einem Terminal `id <benutzer>` eingeben. `<benutzer>` ist der Name, mit dem du die Dateien verwaltest. Synology: SSH unter *Systemsteuerung → Terminal & SNMP* einschalten, mit diesem Benutzer anmelden, danach SSH wieder ausschalten.
2. Die Ausgabe beginnt etwa mit `uid=1026(<benutzer>) gid=100(users)`. Die Zahl hinter `uid=` ist `PUID`, die hinter `gid=` ist `PGID`. Auf einer Synology haben eigene Benutzer meist Nummern ab 1024, die Gruppe `users` hat 100.
3. `.env.beispiel` als `.env` neben `compose.yaml` speichern und deine Zahlen eintragen: `PUID=<uid>` und `PGID=<gid>`. Nicht `0` eintragen, das wäre root.
4. Liest dein Container Manager keine `.env` (Fehler „Bitte PUID in .env setzen“, obwohl `.env` daneben liegt), die beiden Zahlen direkt in `compose.yaml` eintragen: `user: "<uid>:<gid>"` beim Dienst `zeiterfassung`.
5. Die `.env` ist eine einfache Textdatei. Lege sie nicht in ein Git-Repo und nicht in einen Ordner, den andere lesen können. Eigene Netzangaben (etwa ein eigener DNS-Server oder der Name deines Proxys) kannst du dort ebenfalls als Variablen eintragen und in `compose.yaml` mit `${NAME}` einsetzen.

### compose.yaml anpassen

Die Datei mit einem Texteditor öffnen. Auf einer Synology: in File Station Rechtsklick → *Herunterladen*, bearbeiten, wieder hochladen. Platzhalter stehen in spitzen Klammern: ersetzen oder die Angabe löschen.

| Stelle | Bedeutung |
|---|---|
| `HO_HOSTS` | Alle Namen, unter denen die Seite erreichbar ist, mit Komma getrennt, zum Beispiel `zeit.example.org,127.0.0.1:8000,127.0.0.1:8100`. Die Muster `<anna>.example` und `<ben>.example` durch eigene Namen ersetzen. `<server-ip>:<notfall-port-…>` nur behalten, wenn es solche Wege wirklich gibt (zum Beispiel `192.0.2.10:8100`), sonst löschen. Die Einträge mit `127.0.0.1` bleiben (Gesundheitsprüfung, Proxy auf dem Gerät). Ein anderer Name bekommt „Unbekannte Adresse“ (Fehler 421). Bleibt `HO_HOSTS` leer, antwortet die Seite nur unter IP-Adressen und `localhost`. |
| `ports` `127.0.0.1:8100:8000` | Der Anmeldedienst. Er lauscht nur auf dem Gerät selbst, von außen geht es nur über den Reverse-Proxy. Nur ändern, wenn Port 8100 belegt ist (dann auch das Ziel des Proxys). |
| `ports` `127.0.0.1:8099:8099` | Interner Port einer Person ohne Anmeldung, nur auf dem Gerät selbst (zum Beispiel für ein Smart-Home-System). Seit 14.12.2026 nur mit Token: `ANMELDEDIENST_INTERN_TOKEN` in der `.env` setzen, das Smart-Home-System schickt `Authorization: Bearer <Token>`. Ohne Token antwortet der Port mit 401. Er gibt nur `/health`, `/api/heute` und `/api/version` heraus. Eine Person bekommt ihn nur, wenn ein Admin ihn mit `docker exec -it zeiterfassung python /anmeldedienst/anmeldedienst.py person-anlegen <benutzer> [--anzeige "<Name>"] /ablage/personen/<name> --intern 8099` einträgt. Der Datenordner muss ein absoluter Pfad im Container sein. Ohne weitere Angabe fragt der Befehl das Passwort im Terminal ab, darum `-it`. Mit `--passwort-beim-ersten-login` geht es ohne `-it`: Dann gibt der Befehl einen Einmal-Code aus, mit dem die Person ihr Passwort beim ersten Anmelden festlegt. Die Person wirkt erst nach einem Neustart des Containers (`docker restart zeiterfassung`). Wer sich selbst über „Neu anlegen“ anlegt, hat keinen, dann antwortet unter 8099 nichts. Nicht gebraucht: Zeile löschen. |
| `ANMELDEDIENST_SICHER=1` | Cookies nur über HTTPS. Auf `1` lassen. |
| `ANMELDEDIENST_PROXY` | Auskommentiert. Adresse, mit der dein Proxy beim Container ankommt, zum Beispiel `192.0.2.5`. Steht der Proxy auf demselben Gerät (etwa der Reverse-Proxy der Synology): meist das Gateway des Docker-Netzes (*Container Manager → Netzwerk*). Der Proxy muss `X-Forwarded-For` mitschicken. Ohne den Eintrag zählen alle Anfragen über den Proxy als eine Adresse, und Fremde könnten die Anmeldung für alle sperren. Außerdem nennt `/health` dann auch von innen nur Status und Version, und beim Start steht ein Hinweis im Protokoll. |
| `dns` | Auskommentiert. Nur für Verbindungen zu GitHub (Synchronisieren über GitHub, Hinweis auf neue Versionen): Kann der Container `api.github.com` nicht auflösen, die Zeilen `# dns:` und `#   - <dns-ip>` einkommentieren und den eigenen DNS-Server eintragen, zum Beispiel `192.0.2.1`. |
| `ANMELDEDIENST_PROFILE` | Auskommentiert, freiwillig. Ordner mit Profilen (`*.json`), die jede neue Person zusätzlich bekommt. Dazu auch die auskommentierte Zeile `# - ./profile-vorlage:/profile-vorlage:ro` unter `volumes` einkommentieren und den Ordner `profile-vorlage` neben `compose.yaml` anlegen, sonst findet der Container keine Profile. |
| `volumes` `./data`, `./ablage` | Hier liegen die Daten. Nicht ändern, solange die Ordner neben `compose.yaml` liegen sollen. |
| `user` | Der Container läuft als dein Benutzer (`PUID:PGID` aus `.env`), nicht als root. Nicht ändern. Die Nummern stehen in `.env`, siehe [Eigene ID ermitteln](#eigene-id-ermitteln). Die Ordner `data` und `ablage` gehören diesem Benutzer, siehe [Ordner dem Benutzer geben](#ordner-dem-benutzer-geben). |
| `mem_limit`, `pids_limit` | Grenzen gegen Überlast (2 GB, 512 Prozesse), ausgelegt für bis zu 20 Personen. |
| `logging` | Begrenzt das Docker-Log auf drei Dateien zu je 10 MB, sonst wächst es ohne Grenze. Nicht ändern. Gilt erst nach „Erstellen“ des Containers (Projekt neu erstellen). |

Der Kern der Datei, gekürzt und als Beispiel nach dem Anpassen (die Datei im Zip hat noch Platzhalter, aktive Ports 8100 und 8099 mit `ANMELDEDIENST_INTERN_HOST`, einen `healthcheck`, `logging` und die auskommentierten Zeilen `dns` und `ANMELDEDIENST_PROXY`):

```yaml
services:
  zeiterfassung:
    image: python:3.15-slim@sha256:…
    container_name: zeiterfassung
    restart: unless-stopped
    user: "${PUID:?Bitte PUID in .env setzen (id <benutzer>)}:${PGID:?Bitte PGID in .env setzen}"
    ports:
      - "127.0.0.1:8100:8000"
    environment:
      - TZ=Europe/Berlin
      - ANMELDEDIENST_DATEN=/data
      - ANMELDEDIENST_APP=/app/server.py
      - ANMELDEDIENST_PERSONEN=/ablage/personen
      - ANMELDEDIENST_PAPIERKORB=/ablage/papierkorb
      # - ANMELDEDIENST_PROXY=<proxy-ip>
      - HO_HOSTS=zeit.example.org,127.0.0.1:8000,127.0.0.1:8100
      - ANMELDEDIENST_SICHER=1
      - ANMELDEDIENST_INTERN_TOKEN=${ANMELDEDIENST_INTERN_TOKEN:-}
    volumes:
      - ./data:/data
      - ./ablage:/ablage
      - ./app:/app:ro
      - ./anmeldedienst:/anmeldedienst:ro
    read_only: true
    mem_limit: 2g
    pids_limit: 512
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    command: python -u /anmeldedienst/anmeldedienst.py
```

Die Einstellungen des Anmeldediensts beginnen mit `ANMELDEDIENST_`, die der App mit `HO_`. Alte Namen werden nicht mehr gelesen: Wer den Server selbst betreibt, benennt in der `.env` und in der `compose.yaml` alle früheren Namen (mit `PFOERTNER_` am Anfang) in `ANMELDEDIENST_…` um. Ältere Apps melden sich erst nach ihrem Update wieder am Server an.

### Starten mit Synology Container Manager

1. *Container Manager* öffnen, **Projekt → Erstellen**.
2. Projektname `zeiterfassung`.
3. Pfad: *Einstellen*, dann den Ordner `docker/zeiterfassung` wählen.
4. Quelle: **„Vorhandene docker-compose.yml verwenden“**, dann *Weiter*.
5. Das Webportal nicht einrichten (die Seite kommt über den Reverse-Proxy), *Weiter*, dann *Fertig*.
6. Container Manager lädt `python:3.15-slim` (festgeschrieben per Digest) und startet das Projekt. Unter *Container* ist `zeiterfassung` nach etwa einer Minute gesund („Healthy“).
7. Fehler zeigt *Projekt → zeiterfassung → Protokoll*.

### Starten mit Docker Compose

Im Ordner mit `compose.yaml`:

```
docker compose up -d
docker compose logs -f
```

### Reverse-Proxy mit HTTPS

Die Anmeldung sendet Cookies nur über HTTPS. Deshalb gehört ein Reverse-Proxy mit Zertifikat vor den Anmeldedienst.

**Synology:**

1. *Systemsteuerung → Anmeldeportal → Erweitert → Reverse Proxy → Erstellen*.
2. Quelle: Protokoll **HTTPS**, Hostname dein Name (`zeit.example.org`), Port 443.
3. Ziel: Protokoll **HTTP**, Hostname `localhost`, Port `8100`. Speichern.
4. *Systemsteuerung → Sicherheit → Zertifikat → Konfigurieren*: dem Eintrag für `zeit.example.org` das Zertifikat zuweisen (neues über *Hinzufügen* oder ein vorhandenes).

**Caddy:** `zeit.example.org { reverse_proxy 127.0.0.1:8100 }` (holt das Zertifikat selbst, wenn der Name öffentlich erreichbar ist).

**nginx:** `server` mit `listen 443 ssl;`, `server_name zeit.example.org;`, Zertifikat eintragen und `location / { proxy_pass http://127.0.0.1:8100; proxy_set_header Host $host; proxy_set_header X-Forwarded-For $remote_addr; proxy_set_header X-Forwarded-Proto https; }`.

Für alle Proxys gilt:

- Der Kopf `Host` bleibt unverändert, sonst kommt „Unbekannte Adresse“.
- `ANMELDEDIENST_PROXY` auf die Adresse des Proxys setzen, auch wenn er auf demselben Gerät steht.
- Die Seite nur im eigenen Netz oder über VPN anbieten, wenn es geht. Den Port nicht ins Internet freigeben, wenn du ihn nicht brauchst.

Danach `https://zeit.example.org` im Browser öffnen: Die Anmeldeseite muss erscheinen.

### Was `/health` zeigt

Von außen nennt `/health` nur, ob alles läuft, und die Version. Wie alt die letzte Nachtsicherung ist und wie viel Platz frei ist, sehen nur angemeldete Admins und Abfragen aus dem Container selbst. Für Abfragen aus dem Container klappt das nur, wenn `ANMELDEDIENST_PROXY` eingetragen ist. Ohne den Eintrag bekommen sie die kurze Antwort (angemeldete Admins sehen immer alles), und beim Start steht ein Hinweis im Protokoll. Der Healthcheck von Docker ruft seit 16.12.2026 den Befehl `gesund` auf, der `/health` von innen liest. Der Container gilt als nicht gesund („unhealthy“), wenn ein Dienst nicht antwortet, die letzte Nachtsicherung über 36 Stunden zurückliegt oder weniger als 10 % Platz frei ist. Bei einem schon laufenden Server gilt das erst, wenn du den Container nach dem Update neu erstellst (`docker compose up -d`).

## Einrichten

### Erste Person (Admin)

1. Die Seite im Browser öffnen. Gibt es noch niemanden, kommt sofort „Erste Person anlegen: sie wird Admin.“
2. **Benutzername oder E-Mail** eintragen: 3 bis 80 Zeichen, nur a bis z, 0 bis 9, Punkt, Unterstrich, Bindestrich, oder eine E-Mail-Adresse. Ohne eingerichteten E-Mail-Versand verschickt der Server keine E-Mails.
3. **Anzeigename (freiwillig)** eintragen. Er steht in der App bei „Abmelden“ und in der Verwaltung.
4. **E-Mail-Adresse (freiwillig, zum Anmelden)** eintragen, wenn du dich auch mit ihr anmelden willst.
5. **Passwort** und **Passwort wiederholen** eintragen. Unter dem Feld steht, was das Passwort braucht (ab Werk mindestens 12 Zeichen mit Groß- und Kleinbuchstaben, Zahl und Sonderzeichen, siehe [Passwort-Regeln](Server-Docker-Admin#passwort-regeln)).

   ![Anmeldeseite: Person anlegen mit Benutzername, Anzeigename, E-Mail-Adresse und Passwort](bilder/nas-neu-anlegen.jpg)

6. **Anlegen und anmelden** wählen. Die App startet. Weiter wie auf jedem Gerät: [Erste Schritte](Bedienung-Erste-Schritte).

### Weitere Personen

- Auf einem neu eingerichteten Server ist „Neu anlegen“ nach der ersten Person **geschlossen**. Der Admin öffnet es unter **Einstellungen → Geräte und Anmeldung → Personen verwalten**, Zeile „„Neu anlegen“ auf der Anmeldeseite“, mit **Für alle freigeben** oder mit **Nur mit Einladung** (siehe [„Neu anlegen“ freigeben, sperren oder nur mit Einladung](Server-Docker-Admin#neu-anlegen-freigeben-sperren-oder-nur-mit-einladung)).

  ![Anmeldeseite: „Neu anlegen ist gerade abgeschaltet.“](bilder/nas-neu-anlegen-gesperrt.jpg)

- Ist es für alle frei, legt sich jede Person auf der Anmeldeseite mit **Neu anlegen** selbst an. Mit „nur mit Einladung“ geht das nur mit einem Einladungs-Code des Admins.
- Hat der Admin den [E-Mail-Versand](Server-Docker-Admin#e-mail-versand-einrichten) eingerichtet, ist die E-Mail-Adresse Pflicht und der Benutzername hat kein @. Die Person bekommt eine Mail mit einem Link, der 24 Stunden gilt. Erst wenn sie dort ihr Passwort eingibt und bestätigt, entsteht der Zugang. Die Antwort auf der Anmeldeseite ist für jede Adresse gleich.
- Sind alle da: dort **Sperren** wählen. Sonst kann jeder, der die Seite erreicht, eine Person anlegen.
- Jede Person hat eigene Daten, eigene Regeln und eigene Geräte. Mehr für Admins: [Server (Docker): Personen verwalten](Server-Docker-Admin).

### Anmelden

- Auf der Anmeldeseite **Benutzername oder E-Mail** und das Passwort eintragen, dann **Anmelden**. Eine Liste der Namen gibt es nicht.

  ![Anmeldeseite mit „Benutzername oder E-Mail“ und Passwort](bilder/nas-anmelden.jpg)

- Die Anmeldung im Browser bleibt 30 Tage. Wer die Seite benutzt, verlängert sie, höchstens bis 90 Tage nach der Anmeldung. Sie übersteht einen Neustart des Servers.
- **Abmelden** steht im Menü, im breiten Fenster in der Seitenleiste und unter **Einstellungen → Geräte und Anmeldung**, Kachel „Person“. Ein Symbol im Kopf gibt es nicht. Vorher fragt die App „Wirklich abmelden?“. Mit „Nicht mehr fragen“ fragt sie auf diesem Gerät nicht mehr. Ab Werk fragt sie. Ändern kannst du das unter **Einstellungen → Aussehen**, Kachel „Rückfrage“.

  ![Rückfrage „Wirklich abmelden?“ mit „Nicht mehr fragen“](bilder/nas-abmelden-frage.jpg)

- Abmelden am gemeinsamen Rechner: Der Knopf **Abmelden** in der App meldet sofort ab, ohne Häkchen. Damit der Browser auch vergessen wird, die Seite `https://<name der seite>/abmelden` öffnen, dort das Häkchen „Gemeinsamer Rechner: diesen Browser vergessen“ setzen, dann **Abmelden**.

  ![Abmelden-Seite mit gesetztem Häkchen „Gemeinsamer Rechner: diesen Browser vergessen“](bilder/nas-abmelden-seite.jpg)

- **Name ändern:** unter **Einstellungen → Geräte und Anmeldung**, Kachel „Person“: Felder „Angezeigter Name“ (Knopf **Namen speichern**), „Benutzername“ (**Benutzernamen speichern**; mit E-Mail-Versand ohne @) und „E-Mail-Adresse zum Anmelden (freiwillig)“ (**E-Mail speichern**; leer lassen und speichern nimmt die Adresse weg). Mit der E-Mail-Adresse kannst du dich zusätzlich zum Benutzernamen anmelden. Deine Daten hängen an einer festen Kennung, darum bleibst du angemeldet und nichts geht verloren.
- **Meinen Zugang löschen:** auf derselben Kachel, nur mit deinem Passwort. Deine Daten liegen danach auf dem Server unter „Gelöschte Personen“. Ein Admin kann sie dort wiederherstellen oder endgültig löschen.

  ![Einstellungen, „Geräte und Anmeldung“: Kachel „Person“ mit Namen, Benutzername, E-Mail-Adresse und „Meinen Zugang löschen“](bilder/nas-person-karte.jpg)

- Das Passwort änderst du hier nicht. Bei Verlust setzt ein Admin es zurück ([Personen verwalten](Server-Docker-Admin#passwort-zurücksetzen-mit-einmal-code)).
- **Passwort vergessen:** Mit eingerichtetem E-Mail-Versand steht der Link auf der Anmeldeseite. Benutzername oder E-Mail eintragen, dann kommt eine Mail an deine bestätigte Adresse. Ihr Link gilt 60 Minuten. Dort legst du ein neues Passwort fest. Danach bist du überall abgemeldet und meldest deine Geräte neu an.
- Eine neue E-Mail-Adresse gilt mit E-Mail-Versand erst, wenn du den Link in der Mail an sie bestätigst. Bis dahin bleibt die alte.

### So ist die Anmeldung geschützt

- Nach 5 Fehlversuchen für denselben eingegebenen Namen gibt es eine Sperre von 30 Sekunden. Jede weitere Sperre dauert doppelt so lang, höchstens 1 Stunde. Benutzername und E-Mail-Adresse derselben Person zählen getrennt. Auch jede Adresse wird gezählt, dort aber erst ab 30 Fehlversuchen.

  ![Anmeldeseite mit der Meldung „Benutzername/E-Mail oder Passwort falsch.“](bilder/nas-anmelden-fehler.jpg)

- Anmelden, Neu anlegen und Abmelden gehen nur von der eigenen Seite.
- Passwörter speichert der Server nur als PBKDF2-SHA256-Wert.

## Bedienen

Jede Person nutzt die App im Browser so wie die Web-App. Alles Weitere steht unter Bedienung, in der Reihenfolge der Hilfe:

- [Erste Schritte](Bedienung-Erste-Schritte)
- [Zeiten und Stempeluhr](Bedienung-Zeiten-und-Stempeluhr), [Zu tun](Bedienung-Zu-tun)
- [Urlaub](Bedienung-Urlaub), [Krank](Bedienung-Krank)
- [Homeoffice-Quote](Bedienung-Homeoffice-Quote), [Exporte](Bedienung-Exporte)
- [Daten & Sync](Bedienung-Daten-und-Sync)
- [Einstellungen](Bedienung-Einstellungen)

Eine neue Version des Servers meldet die App im Browser selbst mit dem Band **Neue Version bereit** ([Neue Version (Web-App)](Bedienung-Daten-und-Sync#neue-version-web-app)).

![Band „Neue Version bereit“](bilder/nas-neue-version-bereit.jpg)

**Hinweis auf neue Versionen (nur Admins):**

- Der Server fragt erst, nachdem ein Admin die App geöffnet hat, und dann alle 30 Tage bei GitHub nach der Nummer der neuesten Version. Kommt eine Fehlantwort, fragt er am nächsten Tag erneut.
- Gibt es eine neuere Version, steht sie für Admins unter **Zu tun** mit dem Knopf **Jetzt aktualisieren**. Der Knopf öffnet die neue `Zeiterfassung-Server-Docker.zip` im Browser. Installieren musst du selbst, siehe [Neue Version installieren](#neue-version-installieren). Der Server lädt und installiert nichts.
- GitHub sieht dabei nur die IP-Adresse des Servers.
- Abschalten (nur Admins): **Einstellungen → Über die App**, Kachel „Neue Version“, Schalter „Nach einer neuen Version fragen“.
- Mit dem Knopf **Jetzt auf Update prüfen** in derselben Kachel fragt der Server sofort bei GitHub nach, auch bei ausgeschaltetem Schalter. Das geht höchstens einmal je Minute. Gibt es eine neuere Version, erscheint darunter der Link **Jetzt aktualisieren**. Sonst steht dort „Aktuell. Du hast die neueste Version.“
- Personen ohne Admin-Recht fragen mit diesem Knopf nur den eigenen Server.

Am iPhone die Adresse mit `/mobil/` am Ende zum Home-Bildschirm hinzufügen ([Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren#iphone-ipad-und-browser-am-server)).

## Sichern

**Was der Server selbst macht:** Für jede Person legt die App jede Nacht um 03:10 Uhr eine Sicherung in ihrem Ordner unter `ablage/` an. Die letzten sieben bleiben. Fiel eine Nacht aus (Neustart, Stromausfall), holt die App sie beim nächsten Start nach.

**Was der Admin macht:** die Ordner `data/` und `ablage/` regelmäßig auf ein anderes Gerät sichern.

1. Zum Beispiel auf einer Synology: *Hyper Backup → Erstellen → Datensicherungsaufgabe*.
2. Ziel wählen (externe Platte, andere NAS oder Cloud).
3. Bei den Ordnern `docker/zeiterfassung` ankreuzen.
4. Zeitplan: täglich.

**Was jede Person macht:** in der App unter **Daten → Sicherung** mit **Sicherung herunterladen** ihre Daten als Datei laden. Mit **Wiederherstellen …** spielt sie eine Sicherungsdatei wieder ein. Der Stand davor wird vorher automatisch gesichert.

![Daten → Sicherung: Kacheln „Sichern“ und „Wiederherstellen“](bilder/sicherung.jpg)

**Ganzen Server wiederherstellen:**

1. Zip entpacken wie unter [Installieren](#installieren).
2. `data/` und `ablage/` aus der Sicherung zurückkopieren, dazu die eigene `compose.yaml` aus der Sicherung. Das frisch entpackte Zip enthält nur die Vorlage mit Platzhaltern (`HO_HOSTS`, `ANMELDEDIENST_PROXY`, `dns`), mit ihr kommt „Unbekannte Adresse“ (Fehler 421).
3. Projekt starten.

Die Sync-Dateien auf dem Server sind mit dem Sync-Passwort verschlüsselt. Ohne das Passwort sind sie nicht lesbar. Synchronisieren ist keine Sicherung: Windows- und Android-Geräte sichern zusätzlich selbst ([Synchronisieren: keine Sicherung](Synchronisieren#synchronisieren-ersetzt-keine-sicherung)).

## Synchronisieren

| Was | Seite |
|---|---|
| Windows, Android, iPhone, iPad und Browser mit dem Server verbinden | [Server (Docker): Geräte synchronisieren](Server-Docker-Synchronisieren) |
| Den Server selbst zusätzlich mit einem eigenen GitHub-Repo synchronisieren | [Synchronisieren über GitHub](GitHub-Synchronisieren) |
| Andere Wege (Cloud-Ordner, Koppeln, direkt im WLAN) | [Synchronisieren: Überblick](Synchronisieren) |

## Neue Version installieren

1. Das neue `Zeiterfassung-Server-Docker.zip` und die `.sha256`-Datei aus den [Releases](https://github.com/davidsaluda/zeiterfassung-app/releases/latest) laden und die Prüfsumme prüfen (siehe [Installieren](#installieren)).
2. **Vorher `data/` und `ablage/` sichern.**
3. Die Ordner `app/` und `anmeldedienst/` ganz durch die neuen ersetzen, nicht darüberkopieren.
4. `data/`, `ablage/` und deine `compose.yaml` bleiben. Steht im neuen Zip eine neue Einstellung in `compose.yaml`, übernimm sie von Hand.
5. Projekt neu erstellen: auf einer Synology *Container Manager → Projekt → zeiterfassung → Aktion → Erstellen*. Anderer Server: `docker compose up -d --force-recreate`. Das aktualisiert alle Personen.
6. Seite öffnen und anmelden. Ältere Daten stellt die App beim Start selbst auf das neue Format um.

### Update von einer älteren Fassung (bis 20261129.0537)

Fassungen bis 20261129.0537 liefen als root, ihre Dateien in `data/` und `ablage/` gehören deshalb root. Die neue `compose.yaml` läuft als dein Benutzer (`PUID:PGID`). Einmal umstellen:

1. Projekt stoppen (Synology: *Container Manager → Projekt → zeiterfassung → Aktion → Stoppen*, sonst `docker compose down`).
2. **`data/`, `ablage/` und deine `compose.yaml` sichern** (zum Beispiel als Kopie mit Datum daneben).
3. [Eigene ID ermitteln](#eigene-id-ermitteln) und `.env` mit `PUID` und `PGID` neben `compose.yaml` legen.
4. Aus der neuen `compose.yaml` beim Dienst `zeiterfassung` die Zeile `user` in deine übernehmen.
5. [Ordner dem Benutzer geben](#ordner-dem-benutzer-geben): im Ordner mit `compose.yaml` `sudo chown -R <uid>:<gid> data ablage`. Hast du weitere beschreibbare Ordner eingehängt (ohne `:ro`), diese auch.
6. Projekt neu erstellen (wie oben in Schritt 5).
7. Anmelden und einen Eintrag speichern. Kommt „Die App kann ihre Daten nicht speichern“: siehe [Fragen und Fehler](Server-Docker-Fragen-und-Fehler#server-und-container).

**Rückweg:** Projekt stoppen. In `compose.yaml` die Zeile `user` mit `#` auskommentieren, im Ordner mit `compose.yaml` `sudo chown -R 0:0 data ablage` (und weitere beschreibbare Ordner), dann das Projekt neu erstellen. Nur die gesicherte alte `compose.yaml` zurücklegen reicht nicht: Der Container läuft als root ohne Sonderrechte und darf Dateien, die deinem Benutzer gehören, nicht beschreiben.

### Nach dem Update prüfen

1. **Personen mit „Passwort offen“** (unter **Einstellungen → Geräte und Anmeldung → Personen verwalten**): Ihr Passwort könnte sonst jeder festlegen, der die Anmeldeseite zuerst erreicht. Bei diesen Personen **Passwort zurücksetzen** wählen und ihnen den Einmal-Code geben. Mit Terminal geht es auch ohne Code: `docker exec -it zeiterfassung python /anmeldedienst/anmeldedienst.py passwort-setzen <id>` (die ID zeigt der Befehl `liste`, siehe [Alle Admins ausgesperrt](Server-Docker-Admin#alle-admins-ausgesperrt)).

   ![„Personen verwalten“: Person mit „Passwort offen“, Knopf „Passwort zurücksetzen“ hervorgehoben](bilder/nas-passwort-offen.jpg)

2. **`HO_HOSTS`** enthält den Namen der Seite. Sonst kommt „Unbekannte Adresse“ (Fehler 421).
3. **Interner Port:** Er gibt nur `/health`, `/api/heute` und `/api/version` heraus. Alles andere bekommt 404, auch Exporte.
4. **„Neu anlegen“ sperren**, wenn alle Personen angelegt sind (siehe [Weitere Personen](#weitere-personen)).
5. **`ANMELDEDIENST_PROXY`** ist gesetzt, wenn ein Proxy davor steht.

## Fragen und Fehler

Alle Meldungen der Anmeldeseite, des Containers und der Geräte stehen unter [Server (Docker): Fragen und Fehler](Server-Docker-Fragen-und-Fehler). Allgemeine Fragen: [Fragen und Fehler](Fragen-und-Fehler).
