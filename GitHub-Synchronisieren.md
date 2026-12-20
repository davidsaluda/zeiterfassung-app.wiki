# Synchronisieren über GitHub

Mit dieser Anleitung haben alle deine Geräte denselben Stand: iPhone, iPad, Windows, Android, der Browser und, falls vorhanden, ein eigener Server. Gemeinsam ist ein **privates Repo** in deinem eigenen GitHub-Konto. Du brauchst etwa zehn Minuten.

Welche Geräte du verbindest, ist frei: zwei Rechner, Rechner und Handy, nur Android-Geräte und so weiter.

Auch mit nur einem Gerät lohnt es sich. Das Repo ist dann eine verschlüsselte Kopie deiner Einträge außer Haus. Eine Sicherung ersetzt es nicht ([Keine Sicherung](Synchronisieren#synchronisieren-ersetzt-keine-sicherung)).

Andere Wege (Cloud-Ordner, eigener Server, Koppeln): [Synchronisieren: Überblick](Synchronisieren).

## So funktioniert es

- Jedes Gerät legt seine Einträge als eine Datei `abgleich-<Gerätekennung>.zsich` in dein Repo und liest die Dateien der anderen Geräte.
- Die Dateien sind mit deinem Sync-Passwort verschlüsselt (AES-256-GCM). GitHub und alle, die das Repo sehen könnten, lesen nur Zeichensalat.
- Das Passwort verlässt nie dein Gerät. Bei GitHub liegt es nicht.
- Die Geräte müssen sich nicht gegenseitig erreichen: kein VPN, kein gleiches WLAN, kein eigener Server.
- Ohne Verbindung arbeitet jedes Gerät normal weiter und synchronisiert, sobald GitHub wieder erreichbar ist.
- Die App spricht dafür nur mit `api.github.com` und nur mit deinem Repo. GitHub sieht nicht deine Zeiten, aber wann ein Gerät synchronisiert.

## Was du brauchst

| Was | Hinweis |
|---|---|
| Ein GitHub-Konto | kostenlos unter [github.com/signup](https://github.com/signup) |
| Ein Sync-Passwort | mindestens 12 Zeichen, **auf allen Geräten dasselbe**, nicht wiederherstellbar: [Sync-Passwort](Synchronisieren#sync-passwort) |
| Die App auf jedem Gerät | alle Geräte auf **dieselbe Version** bringen: [Windows](Windows#neue-version-installieren), [Android](Android#neue-version-installieren), [Web-App](iPhone-iPad-Browser#neue-version-laden), [Server (Docker)](Server-Docker#neue-version-installieren) |

## Schritt 1: Repo anlegen

Einmal, bei GitHub:

1. Bei GitHub anmelden.
2. Oben rechts auf **+**, dann **New repository**.
3. **Repository name:** zum Beispiel `zeiterfassung-daten`.
4. **Private** wählen. Mit einem öffentlichen Repo verbindet die App nicht.
5. Sonst nichts ankreuzen (kein README, kein .gitignore, keine Lizenz).
6. **Create repository**. Das Repo bleibt leer, die App legt ihre Dateien selbst an.

Merke dir den vollen Namen: `<dein Konto>/zeiterfassung-daten`.

## Schritt 2: Token anlegen

Das Token ist ein Schlüssel, mit dem die App in genau dieses eine Repo schreiben darf, in kein anderes. Einmal, bei GitHub:

1. Oben rechts auf dein **Profilbild**, dann **Settings**.
2. Links ganz unten **Developer settings**.
3. **Personal access tokens**, dann **Fine-grained tokens**, dann **Generate new token**.
4. **Token name:** frei, zum Beispiel `Zeiterfassung`.
5. **Expiration:** nach Wunsch, höchstens ein Jahr. Läuft das Token ab, meldet die App einen Fehler. Dann ein neues anlegen ([Token erneuern](#token-erneuern-verlust-trennen)).
6. **Repository access:** **Only select repositories** und nur dein Daten-Repo wählen.
7. **Permissions → Repository permissions → Contents:** auf **Read and write** stellen. „Metadata: Read-only“ setzt GitHub selbst dazu. Mehr ist nicht nötig.
8. Ganz unten **Generate token**.
9. Das Token (beginnt mit `github_pat_`) **sofort kopieren** und im Passwort-Manager speichern. GitHub zeigt es nur dieses eine Mal.

**Gib das Token nie weiter.** Wer es hat, kann die Dateien im Repo löschen. Lesen kann er sie ohne dein Sync-Passwort nicht.

Tipp: Du kannst für jedes Gerät ein eigenes Token anlegen. Dann sperrst du bei Verlust nur das eine.

## Schritt 3: Verbinden

Jetzt in der App. Der Weg hängt von der Fassung ab.

### Windows und Android

Ist noch nichts eingerichtet:

1. **Daten → Synchronisieren** öffnen und **Einrichten** wählen.
2. Bei „Wo sollen die Daten liegen?“ **GitHub** antippen.

   ![Schritt 1 von 4: „Wo sollen die Daten liegen?“ mit „GitHub“](bilder/sync-einrichten-weg.jpg)
3. **Repo (konto/name):** `<dein Konto>/zeiterfassung-daten` eintragen.
4. **Token:** das kopierte Token einsetzen, dann **Weiter**.

   ![Schritt 2 von 4: Repo und Token für GitHub](bilder/sync-einrichten-github.jpg)
5. „Sync-Passwort festlegen“: Passwort zweimal eingeben, **Weiter**. Liegen im Repo schon Sync-Dateien, heißt der Schritt „Sync-Passwort eingeben“: Gib einmal dasselbe Passwort ein wie auf den anderen Geräten, dann **Weiter**. Der Schritt entfällt, wenn schon ein Passwort festgelegt ist, zum Beispiel das Passwort der Sicherung.

   ![Schritt 3 von 4: Sync-Passwort festlegen](bilder/sync-einrichten-passwort.jpg)
6. „Zum ersten Mal synchronisieren“: **Jetzt synchronisieren**, danach **Fertig**.

   ![Schritt 4 von 4: Zum ersten Mal synchronisieren](bilder/sync-einrichten-erste.jpg)

Ist schon ein anderer Weg eingerichtet: auf der Seite **Anderen Speicherort einrichten** aufklappen, in der Kachel **GitHub als Speicherort** Repo und Token eintragen und **Mit GitHub verbinden**.

### Web-App (iPhone, iPad, Browser)

Das gilt für die Web-App von GitHub Pages. Die Web-App vom eigenen Server synchronisiert nur mit diesem Server, nicht über GitHub.

1. Am iPhone und iPad die Web-App erst zum Home-Bildschirm legen und nur von dort starten: [Installieren](iPhone-iPad-Browser#installieren).
2. **Daten → Sicherung** öffnen. In der Kachel „Sichern“, Abschnitt „Passwort der Sicherung“, das Sync-Passwort (mindestens 12 Zeichen) zweimal eingeben und **Passwort festlegen**. Safaris „starkes Passwort“ **nicht** übernehmen.

   ![Web-App am Handy: Abschnitt „Passwort der Sicherung“ zum Festlegen des Sync-Passworts](bilder/github-webapp-passwort.jpg)

3. **Daten → Synchronisieren** öffnen.
4. In der Kachel **GitHub als Speicherort** unter **Repo (konto/name)** das Repo und unter **Token** das Token eintragen.
5. **Mit GitHub verbinden**.

   ![Web-App am Handy: Kachel „GitHub als Speicherort“ mit Repo, Token und „Mit GitHub verbinden“](bilder/github-webapp-verbinden.jpg)

6. **Jetzt synchronisieren**.

### Eigener Server (Docker)

Auch ein eigener Server kann über GitHub synchronisieren, rund um die Uhr. Jede Person richtet es auf ihrer eigenen Seite ein.

1. Die Seite des Servers im Browser öffnen und anmelden.
2. **Daten → Synchronisieren** öffnen.
3. Unter „Passwort für Synchronisieren und Sicherung“ das Sync-Passwort zweimal eingeben, **Passwort festlegen**.
4. In der Kachel **GitHub als Speicherort** Repo und Token eintragen, **Mit GitHub verbinden**.

   ![Seite des eigenen Servers: unter „Anderen Speicherort einrichten“ die Kachel „GitHub als Speicherort“ mit Repo, Token und „Mit GitHub verbinden“](bilder/github-server-verbinden.jpg)

5. **Jetzt synchronisieren**.

Der Container braucht dafür eine Namensauflösung für `api.github.com`. Fehlt sie, in der `compose.yaml` die auskommentierten Zeilen unter `dns:` einkommentieren und einen DNS-Server eintragen: [Server (Docker): compose.yaml anpassen](Server-Docker#composeyaml-anpassen).

### Danach auf jedem Gerät prüfen

- Die App zeigt **Verbunden mit … privates Repo**. Steht dort „öffentliches Repo“, ist das Repo öffentlich. Bei GitHub im Repo unter **Settings → General → Danger Zone** auf privat stellen.

  ![Kachel „GitHub als Speicherort“: Verbunden mit privatem Repo](bilder/sync-github-verbunden.jpg)
- Die Statuszeile oben in der Kachel zeigt, wann zuletzt synchronisiert wurde (zum Beispiel „zuletzt vor 5 Min.“), wie viele Geräte dabei sind und wie viele Geräte gelesen wurden.
- **Automatisch synchronisieren** ist nach dem Verbinden eingeschaltet. Wer das nicht möchte, schaltet es aus und synchronisiert nur noch mit **Jetzt synchronisieren** oder der Wolke oben.
- Wann die App von selbst synchronisiert und wie lange eine Änderung bis zum anderen Gerät braucht: [Wann synchronisiert wird](Synchronisieren#wann-synchronisiert-wird).

Fehlt die Kachel „GitHub als Speicherort“: unter **Einstellungen → Module und Profile** den Schalter **Synchronisieren über GitHub** einschalten.

## Schritt 4: Weitere Geräte verbinden

**Weg A, auf jedem Gerät von Hand:** wie in [Schritt 3](#schritt-3-verbinden), mit demselben Sync-Passwort, demselben Repo und demselben (oder einem eigenen) Token.

**Weg B, Koppeln per Code (Windows, Android):** Beide Geräte müssen im selben WLAN oder VPN sein.

1. Am verbundenen Gerät **Code anzeigen** wählen.
2. Am neuen Gerät den Code eingeben oder scannen, dann **Koppeln**.

Repo, Token und Sync-Passwort kommen von selbst mit. GitHub kommt nur mit, wenn es ein fein abgestuftes Token und ein privates Repo ist. Sonst nennt die App den Grund. Einzelheiten: [Koppeln per Code](Synchronisieren#koppeln-per-code).

![Am Handy: QR-Code und Code zum Koppeln, Repo und Token kommen von selbst mit](bilder/github-koppeln-handy.jpg)

**iPhone und iPad:** Koppeln geht dort nicht. Erst die Web-App zum Home-Bildschirm legen ([Installieren](iPhone-iPad-Browser#installieren)), dann [Schritt 3, Web-App](#web-app-iphone-ipad-browser).

## Danach

Wie das Synchronisieren weiterläuft, steht im Überblick:

- [Wann synchronisiert wird](Synchronisieren#wann-synchronisiert-wird)
- [Erstes Synchronisieren und Konflikte](Synchronisieren#erstes-synchronisieren-und-konflikte)
- [Altes Gerät entfernen](Synchronisieren#aus-der-synchronisierung-entfernen)
- [Synchronisieren abschalten](Synchronisieren#abschalten)

## Token erneuern, Verlust, Trennen

**Token läuft ab:**

1. Bei GitHub ein neues Token anlegen ([Schritt 2](#schritt-2-token-anlegen)).
2. In der App bei „GitHub als Speicherort“ **Verbindung trennen**.

   ![Kachel „GitHub als Speicherort“: verbunden mit konto/zeiterfassung-daten, Knopf „Verbindung trennen“](bilder/github-trennen.jpg)

3. Repo und neues Token eintragen, **Mit GitHub verbinden**.
4. Auf den anderen Geräten genauso, oder das Token per Koppeln übertragen.

**Gerät verloren:**

1. Bei GitHub unter **Settings → Developer settings → Fine-grained tokens** das Token des Geräts löschen (**Delete**).
2. Ein neues Token anlegen und auf den anderen Geräten eintragen (siehe oben).
3. **Auf allen anderen Geräten ein neues Sync-Passwort festlegen** ([Passwort ändern](Synchronisieren#sync-passwort)). Das verlorene Gerät kann mit dem alten Passwort alle Sync-Dateien lesen.
4. Die Sync-Datei des verlorenen Geräts kannst du danach [entfernen](Synchronisieren#aus-der-synchronisierung-entfernen).

Alte Dateien in der Geschichte des Repos bleiben mit dem alten Passwort lesbar. War das Repo öffentlich, deshalb ein neues privates Repo anlegen und alle Geräte damit neu verbinden.

**Synchronisieren über GitHub beenden:** **Verbindung trennen**. Die Einträge auf dem Gerät bleiben, die Dateien im Repo auch. Das Repo kannst du danach bei GitHub löschen.

## Meldungen

Fehler beim Verbinden stehen am Feld (Repo oder Token), in der Kachel „GitHub als Speicherort“. Fehler beim Synchronisieren stehen in der Statuszeile oben in der Kachel („Bitte prüfen“).

| Meldung oder Zeichen | Ursache und Abhilfe |
|---|---|
| „GitHub: Bitte ein fein abgestuftes Token nehmen (beginnt mit github_pat_) …“ | Ein klassisches Token (ghp_…) nimmt die App nicht an, es dürfte in alle Repos des Kontos. Ein Fine-grained token nur für dieses Repo anlegen ([Schritt 2](#schritt-2-token-anlegen)). |
| „GitHub: das Repo als konto/name angeben …“ | Repo ohne Schrägstrich oder Token nicht ganz eingefügt. Repo als `konto/name` eintragen, Token vollständig einsetzen. |
| „Dieses Repo gibt es bei GitHub nicht, oder das Token darf es nicht sehen.“ | Repo-Name falsch geschrieben, oder das Token gilt für ein anderes Repo. Namen prüfen, notfalls neues Token nur für dieses Repo. |
| „GitHub ist nicht erreichbar oder lehnt das Token ab. Bitte Verbindung und Token prüfen.“ | Beim Verbinden: kein Internet oder Token falsch. Verbindung prüfen, Token neu einsetzen. |
| „Das Token darf in dieses Repo nicht schreiben. Es braucht für dieses Repo die Berechtigung „Contents: Read and write“.“ | Beim Verbinden: Das Token darf nur lesen. Bei GitHub **Contents** auf **Read and write** stellen oder ein neues Token anlegen, dann erneut **Mit GitHub verbinden**. |
| „GitHub ist von diesem Gerät aus nicht erreichbar …“ | Keine Verbindung ins Internet oder die Namensauflösung (DNS) klappt nicht. Später noch einmal. Auf einem eigenen Server (Docker) einen DNS-Server in der `compose.yaml` eintragen. Die Daten in der App bleiben unverändert. |
| „GitHub lehnt das Token ab oder es darf in dieses Repo nicht schreiben …“ | Token abgelaufen, falsch kopiert, für ein anderes Repo oder ohne „Contents: Read and write“. Neues Token anlegen, **Verbindung trennen**, neu verbinden. |
| „GitHub antwortet mit dem Fehler … Bitte später noch einmal versuchen.“ | Störung bei GitHub. Später noch einmal, die Daten bleiben unverändert. |
| „Das Passwort passt nicht zur Sync-Datei eines anderen Geräts …“ | Auf den Geräten gelten verschiedene Sync-Passwörter. Hier das Passwort der anderen Geräte eingeben. Häufigster Grund: Safari hat am iPhone ein „starkes Passwort“ eingesetzt. |
| „Ein anderes Gerät wartet“ | Ein neues Gerät ist dazugekommen. Hier einmal das Sync-Passwort eingeben (dasselbe wie dort). |
| „Die Sync-Datei eines anderen Geräts ist ungültig und wurde nicht übernommen.“ | Meist hat ein Gerät eine ältere Version. Alle Geräte auf dieselbe Version bringen. |
| „Ein anderes Gerät benutzt eine neuere Version der App …“ | Dieses Gerät aktualisieren. |
| „Dieses Repo ist öffentlich.“ | Beim Verbinden: Die App verbindet nicht. Bei einer älteren Verbindung: Jeder kann die verschlüsselten Dateien abrufen. Bei GitHub unter **Settings → General → Danger Zone** auf privat stellen, dann erneut **Mit GitHub verbinden**. |
| **Jetzt synchronisieren** ist grau | Erst das Sync-Passwort festlegen und mit GitHub verbinden. |
| Änderung kommt auf einem Gerät nicht an | Die App dort schließen und wieder öffnen oder **Jetzt synchronisieren**. Im Hintergrund kommt sie spätestens nach 10 Minuten an. Die Web-App synchronisiert nur, solange sie offen ist. |

![Meldung: „GitHub lehnt das Token ab oder es darf in dieses Repo nicht schreiben.“](bilder/github-meldung-token.jpg)

Meldungen beim eigenen Server: [Server (Docker): Fragen und Fehler](Server-Docker-Fragen-und-Fehler#synchronisieren-mit-dem-server). Allgemeine Fragen: [Fragen und Fehler](Fragen-und-Fehler).
