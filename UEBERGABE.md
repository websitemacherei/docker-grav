# Übergabe: docker-grav (Docker-Image websitemacherei/grav)

| | |
|---|---|
| **Art** | Docker-Image im GitHub-Repo plus GitHub-Actions-Workflow auf einem self-hosted Runner (GLaDOS), veröffentlicht auf Docker Hub |
| **Status** | produktiv |
| **Kritikalität** | mittel. Alle ca. 100 Grav-Seiten der Websitemacherei laufen auf diesem Image. Ein kaputter Build trifft laufende Seiten aber erst, wenn jemand von Hand aktualisiert. |
| **Übergabe von** | Michi (Michael Firlus) |
| **Übergabe an** | Felix |
| **Stand** | 16.12.2026 |

## 1. Zweck und Nutzung

Das Repo baut das einheitliche Docker-Image für alle Grav-CMS-Seiten der Websitemacherei. Im Image stecken Grav selbst (per git-Tag ausgecheckt), PHP mit allen nötigen Extensions und Apache. Beim Containerstart installiert das Entrypoint-Script die Grav-Abhängigkeiten und das git-sync-Plugin, synchronisiert den `user`-Ordner per git-sync und startet Cron für den Grav-Scheduler. Ein nächtlicher GitHub-Actions-Workflow baut automatisch jede neue Grav-Version und pusht sie nach Docker Hub.

Wichtigste Funktionen:
- PHP 8.3 mit Apache, `gd`, `zip`, `opcache`, `intl`, `yaml` und Imagick mit HEIC/WebP-Support
- Grav-Version per Build-Arg `GRAV_VERSION` wählbar. Jede Grav-Version bekommt ein eigenes Image-Tag.
- git-sync-Integration: Ist `user/config/plugins/git-sync.yaml` vorhanden, wird beim Start automatisch synchronisiert.
- `ALLOW_ROBOTS=false` schreibt eine `robots.txt`, die alles sperrt (für Testinstanzen).
- Cron ruft jede Minute `bin/grav scheduler` auf.

**Wer nutzt es:** Indirekt alle Grav-Kundenseiten der Websitemacherei, ca. 100 Stück. Direkt arbeiten nur die Entwickler damit (aktuell du und Michi).
**Abhängigkeiten:** Das Image hängt ab von Docker Hub (Base-Image `php:8.3.31-apache` und Ziel-Registry), von GitHub (`getgrav/grav` für den Grav-Code, `Imagick/imagick` für die PHP-Extension), vom self-hosted Runner auf GLaDOS und zur Laufzeit von getgrav.org/GPM (beim Start wird `git-sync` installiert). Von dem Image hängen alle Grav-Seiten ab.
**Bei Ausfall:** Fällt der Build aus, gibt es einfach keine neuen Image-Tags. Laufende Seiten sind nicht betroffen, weil Updates bewusst per Hand gemacht werden. Auffallen tut es über die GitHub-Mail zum fehlgeschlagenen Workflow oder spätestens dann, wenn jemand eine neue Grav-Version ausrollen will und das Tag auf Docker Hub fehlt. Dringlichkeit niedrig, außer bei einem Sicherheitsupdate von Grav. Ein fehlerhaftes Image, das per Hand ausgerollt wird, legt dagegen die betroffene Seite lahm. Deshalb immer erst auf einer Seite testen (siehe 5.1).

## 2. Bestandteile und Zugänge

### 2.1 Inventar

| Bestandteil | Art | Ort (Instanz/Server/Pfad) | Aufgabe |
|---|---|---|---|
| `Dockerfile` | Docker-Build | Repo-Root | Baut das Image auf Basis `php:8.3.31-apache` |
| `entrypoint.sh` | Shell-Script | Repo-Root, im Image `/var/www/entrypoint.sh` | SSH-Keys kopieren, `bin/grav install`, git-sync installieren und syncen, robots.txt, Cron starten, Apache starten |
| `.github/workflows/build.yaml` | GitHub-Actions-Workflow | Repo | Prüft täglich die neueste Grav-Version, baut und pusht das Image |
| Self-hosted Runner | Software (GitHub Actions Runner) | GLaDOS, `~/actions-runner` | Führt den Workflow aus. Hält den Buildx-Builder `grav-builder` mit lokalem Layer-Cache. |
| `websitemacherei/grav` | SaaS (Docker Hub Repository) | https://hub.docker.com/r/websitemacherei/grav | Ziel-Registry für alle Image-Tags |
| `base/` | Altlast | Repo, Ordner `base/` | Altes Alpine/nginx/PHP-7-Setup von 2021. Wird von nichts mehr verwendet (laut Dateien, nicht verifiziert). Michi weiß nicht, wofür es noch da ist. |

**Quellstand:** https://github.com/websitemacherei/docker-grav, Default-Branch `master`. Keine weiteren Branches.

### 2.2 Links

| Was | URL / Ort | Hinweis |
|---|---|---|
| Repo | https://github.com/websitemacherei/docker-grav | |
| Workflow-Läufe | https://github.com/websitemacherei/docker-grav/actions | Hier auch manueller Start mit Version |
| Runner-Verwaltung | https://github.com/websitemacherei/docker-grav/settings/actions/runners | Status des Runners auf GLaDOS (Runner kann auch auf Org-Ebene registriert sein, nicht verifiziert) |
| Docker Hub | https://hub.docker.com/r/websitemacherei/grav/tags | Veröffentlichte Tags |
| Webhooks | Entfällt | Keine Webhooks. Auslösung per Cron und manuell. |
| Logs/Monitoring | GitHub-Actions-Logs, Runner-Logs auf GLaDOS unter `~/actions-runner/_diag/` | Siehe Abschnitt 4 |

**Hosting:** Code bei GitHub (Organisation `websitemacherei`), Build auf dem Server GLaDOS, Images bei Docker Hub. Alle Accounts gehören der Websitemacherei.
**Domain/DNS:** Entfällt. Das Image selbst hat keine Domain. Domains und Traefik-Konfiguration liegen in den Projekten der einzelnen Seiten.
**Zugangsdaten:** Docker-Hub-Zugang `websitemacherei` liegt bei Felix in Bitwarden. Zugang zu GLaDOS und zur GitHub-Organisation wie bei den anderen Projekten über Bitwarden.
**Vom Tool genutzte Credentials:**
- GitHub-Repo-Secret `DOCKERHUB_USERNAME`: Docker-Hub-Benutzername des Accounts `websitemacherei`
- GitHub-Repo-Secret `DOCKERHUB_TOKEN`: Access-Token dieses Docker-Hub-Accounts (Wert in Bitwarden bzw. bei Docker Hub unter Account Settings, Personal access tokens)
- Runner-Registrierung auf GLaDOS: in `~/actions-runner/.credentials` und `.runner` (nicht anfassen, wird von `config.sh` angelegt)

## 3. Technischer Stand

| Komponente | Version | Quelle/Hinweis |
|---|---|---|
| Base-Image | `php:8.3.31-apache` | `Dockerfile`, fest gepinnt |
| PHP | 8.3.31 | aus dem Base-Image |
| Grav | per Build-Arg. Default im Dockerfile `1.7.53`, neuestes gebautes Tag `2.2.45` (14.12.2026) | Docker Hub. Der Workflow überschreibt den Default immer. |
| Imagick (PHP-Extension) | ungepinnt, git-HEAD von `github.com/Imagick/imagick` | `Dockerfile` |
| git-sync-Plugin | ungepinnt, neueste Version zum Containerstart | `entrypoint.sh` (`bin/gpm install git-sync -y`) |
| Actions | `actions/checkout@v4`, `docker/setup-buildx-action@v3`, `docker/login-action@v3`, `docker/build-push-action@v6` | `build.yaml` |
| GitHub Actions Runner | unbekannt | `~/actions-runner` auf GLaDOS, aktualisiert sich normalerweise selbst |

**Auslöser und Zeitpläne:**
- Workflow `Build Grav image`: Cron `0 5 * * *`, also täglich um 05:00 UTC (06:00 bzw. 07:00 deutscher Zeit).
- Manuell per `workflow_dispatch` mit optionalem Input `version` (ein Grav-Tag, z. B. `2.2.43`).
- Im Container: Cron jede Minute `bin/grav scheduler` (Log in `/var/www/cron.log`) und jede Minute ein Timestamp nach `/var/www/crontest.txt`.

**Ablauf:**
1. Job `check` liest per `git ls-remote --sort=-v:refname` das höchste Tag aus `getgrav/grav`.
2. Ohne manuelle Version: Über die Docker-Hub-API wird geprüft, ob es das Tag `websitemacherei/grav:<version>` schon gibt. Wenn ja, ist Schluss. Wenn nein, wird gebaut.
3. Mit manueller Version: Das Tag muss in `getgrav/grav` existieren und wird immer gebaut, auch wenn es schon auf Docker Hub liegt (überschreibt es dann).
4. Job `build` baut mit Buildx (Builder `grav-builder`, Cache bleibt lokal auf GLaDOS) und `GRAV_VERSION=<version>` und pusht `websitemacherei/grav:<version>`. Ist die Version die neueste, zusätzlich `:latest`.
5. Die Grav-Seiten verwenden das Image in ihrer eigenen `docker-compose.yml`. Beim Start führt `entrypoint.sh` `bin/grav install` aus, installiert git-sync, synct ggf. den `user`-Ordner und startet Apache.

**Externe Dienste und Schnittstellen:**
- GitHub `getgrav/grav`: Quelle für Grav-Versionen und Code
- GitHub `Imagick/imagick`: Quellcode der Imagick-Extension
- Docker Hub: Base-Image `php`, Ziel-Registry, Tag-Abfrage über `https://hub.docker.com/v2/repositories/websitemacherei/grav/tags/<version>/`
- getgrav.org (GPM): Plugin-Installation beim Containerstart
- Debian-Paketquellen: `apt-get` im Build

**Lizenzen und Kosten:** Grav ist MIT-lizenziert, PHP und Apache sind Open Source. GitHub Actions auf dem self-hosted Runner kostet keine Actions-Minuten. Deshalb wurde auch der Cache von GitHub weg auf den Runner verlegt.

## 4. Betrieb und Überwachung

**Monitoring:** Kein aktives Monitoring. Fehlgeschlagene Workflow-Läufe schickt GitHub per Mail. Das reicht laut Michi aus. Ein Lauf, in dem nichts gebaut wird, weil das Tag schon existiert, ist grün und normal.
**Logs:** Workflow-Logs in GitHub. Mit der `gh`-CLI:

```bash
gh run list --repo websitemacherei/docker-grav --workflow build.yaml --limit 10
gh run view <run-id> --repo websitemacherei/docker-grav --log-failed
```

Runner auf GLaDOS:

```bash
ssh glados
cd ~/actions-runner
sudo ./svc.sh status          # falls als Dienst installiert (nicht verifiziert)
ls -t _diag/ | head            # Runner- und Worker-Logs
docker buildx ls               # Builder grav-builder sollte da sein
```

Im laufenden Container einer Seite:

```bash
docker compose logs -f grav
docker compose exec grav tail -n 50 /var/www/cron.log
```

**Fehlerbehandlung:** Kein Error-Handling außer den Standard-Mails von GitHub. Die Mails gehen an die Personen, die in GitHub für das Repo Benachrichtigungen aktiviert haben, normalerweise an den, der den Workflow zuletzt geändert hat. Prüf nach der Übergabe, ob du sie bekommst (GitHub Settings, Notifications, Actions).

**Typische Störungen und Erste Hilfe:**

- **Runner offline, Workflow hängt in "Queued":** Der Runner auf GLaDOS läuft nicht.
  ```bash
  ssh glados
  cd ~/actions-runner
  sudo ./svc.sh status
  sudo ./svc.sh start
  # falls nicht als Dienst eingerichtet:
  ./run.sh
  ```
- **Build schlägt bei Imagick fehl:** Imagick wird vom git-HEAD gebaut. Ein kaputter Commit upstream bricht den Build. Lösung: im `Dockerfile` nach dem `git clone` auf ein Release-Tag auschecken (z. B. `git checkout 3.8.0`, passendes Tag auf GitHub prüfen) und neu bauen.
- **Login bei Docker Hub schlägt fehl:** Token abgelaufen oder widerrufen. Neues Access-Token bei Docker Hub erzeugen, in Bitwarden ablegen und das Secret ersetzen:
  ```bash
  gh secret set DOCKERHUB_TOKEN --repo websitemacherei/docker-grav
  ```
- **Eine Grav-Version fehlt auf Docker Hub:** Der Nachtlauf baut nur die jeweils neueste Version. Erscheinen zwei Releases zwischen zwei Läufen, wird die erste übersprungen (so fehlen z. B. `2.2.39` und `2.2.43`). Bei Bedarf manuell nachbauen:
  ```bash
  gh workflow run build.yaml --repo websitemacherei/docker-grav -f version=2.2.43
  ```
- **Platte auf GLaDOS läuft voll:** Der Buildx-Cache von `grav-builder` wächst. Aufräumen:
  ```bash
  docker buildx du --builder grav-builder
  docker buildx prune --builder grav-builder --keep-storage 10gb -f
  ```
- **Container startet, aber git-sync oder SSH funktioniert nicht:** `entrypoint.sh` erwartet die Keys unter `/var/www/ssh` (`config`, `id_rsa`, `id_rsa.pub`, `known_hosts`). Fehlt der Mount, gibt es `chmod`-Fehler im Log. Der Start läuft trotzdem weiter. Volume-Mount in der `docker-compose.yml` der Seite prüfen.

## 5. Änderungen, Updates, Backups

### 5.1 Änderungen vornehmen
Am `Dockerfile` oder `entrypoint.sh` lokal arbeiten und lokal bauen:

```bash
docker build --build-arg GRAV_VERSION=2.2.45 -t websitemacherei/grav:test .
docker run --rm -p 8080:80 websitemacherei/grav:test
# Seite unter http://localhost:8080
```

Für einen realistischen Test das Test-Image in der `docker-compose.yml` einer Testseite eintragen (mit gemountetem `user`-Ordner und SSH-Keys).

Livegang:
1. Auf `master` committen und pushen.
2. Der Nachtlauf baut nur, wenn es eine neue Grav-Version gibt. Damit eine Dockerfile-Änderung sofort im Image landet, manuell bauen:
   ```bash
   gh workflow run build.yaml --repo websitemacherei/docker-grav -f version=2.2.45
   ```
   Achtung: Das überschreibt das bestehende Tag `2.2.45` (und `latest`, wenn es die neueste Version ist).
3. Seiten werden per Hand aktualisiert: in der `docker-compose.yml` der Seite das Tag anheben, dann
   ```bash
   docker compose pull && docker compose up -d
   ```

### 5.2 Updates und Wartung
- **Grav:** Neue Versionen baut der Workflow automatisch. Ausgerollt wird bewusst von Hand pro Seite.
- **Umstieg 1.7 auf 2.x:** läuft gerade. `latest` zeigt schon auf 2.x und das ist so gewollt. Seiten, die noch auf 1.7 sind, müssen auf einem 1.7-Tag bleiben, bis sie migriert sind.
- **PHP/Base-Image:** `php:8.3.31-apache` ist fest gepinnt. Sicherheitsupdates von PHP und Debian kommen nur ins Image, wenn du das `FROM` anhebst und neu baust. Ab und zu prüfen (z. B. bei jedem größeren Rollout). PHP 8.3 bekommt noch bis Ende 2027 Sicherheitsupdates.
- **GitHub Actions:** Die Major-Versionen der Actions (`@v3`, `@v4`, `@v6`) gelegentlich anheben, wenn GitHub Deprecation-Warnungen in den Läufen anzeigt.
- **Runner:** Der Actions-Runner aktualisiert sich normalerweise selbst. Docker und Buildx auf GLaDOS laufen mit den normalen Server-Updates mit.

### 5.3 Rollback und Backups
**Rollback:** Jede Grav-Version hat ein eigenes Tag auf Docker Hub. Eine Seite rollst du zurück, indem du in ihrer `docker-compose.yml` das vorherige Tag einträgst und `docker compose pull && docker compose up -d` ausführst. Ein Tag, das durch einen manuellen Rebuild kaputt überschrieben wurde, baust du mit dem korrigierten Dockerfile per `workflow_dispatch` neu (oder machst vorher `git revert`).

**Backups:** Kein eigenes Backup. Der Quellstand liegt im GitHub-Repo, die gebauten Images liegen auf Docker Hub. Der Buildx-Cache auf GLaDOS ist nur Cache und lässt sich jederzeit neu aufbauen. Die Daten der Seiten (der `user`-Ordner) liegen nicht in diesem Image, sondern per git-sync in den Repos der Seiten.

## 6. Neu aufsetzen

Falls GLaDOS oder der Runner weg sind:

1. Auf dem neuen Server Docker mit Buildx-Plugin installieren. Der Runner-User muss Docker ohne sudo nutzen können (Gruppe `docker`).
2. In GitHub unter https://github.com/websitemacherei/docker-grav/settings/actions/runners auf "New self-hosted runner" klicken (Linux, x64) und die angezeigten Befehle ausführen. Sinngemäß:
   ```bash
   mkdir ~/actions-runner && cd ~/actions-runner
   curl -o actions-runner.tar.gz -L <URL aus der GitHub-Anleitung>
   tar xzf actions-runner.tar.gz
   ./config.sh --url https://github.com/websitemacherei/docker-grav --token <Token aus der GitHub-Anleitung>
   sudo ./svc.sh install
   sudo ./svc.sh start
   ```
   Label bleibt `self-hosted`. Mehr erwartet der Workflow nicht.
3. Prüfen, dass die Repo-Secrets `DOCKERHUB_USERNAME` und `DOCKERHUB_TOKEN` gesetzt sind (`gh secret list --repo websitemacherei/docker-grav`). Sonst aus Bitwarden neu setzen.
4. Den Builder `grav-builder` legt der Workflow beim ersten Lauf selbst an. Der erste Build dauert länger, weil der Cache leer ist.
5. Testlauf:
   ```bash
   gh workflow run build.yaml --repo websitemacherei/docker-grav -f version=<aktuelle Grav-Version>
   ```

Ohne Runner geht es im Notfall auch lokal:

```bash
docker login -u <user aus Bitwarden>
docker buildx build --build-arg GRAV_VERSION=2.2.45 -t websitemacherei/grav:2.2.45 --push .
```

## 7. Stand und Ausblick

### 7.1 Letzte Anpassungen
- 21.07.2026 (Michi): Build-Cache von GitHub-Actions-Cache auf einen persistenten lokalen Buildx-Builder (`grav-builder`) auf dem Runner umgestellt.
- 15.07.2026 (Michi): Build-Job auf den self-hosted Runner auf GLaDOS umgestellt.
- 15.07.2026 (Michi): GitHub-Actions-Workflow für den automatischen nächtlichen Build eingeführt.
- 19.06.2026 (Felix): Grav 1.7.53 und README-Update.
- 15.09.2025 (Felix, Michi): Grav 1.7.49.
- 13.08.2024 (Michi): `ALLOW_ROBOTS=false` für eine sperrende robots.txt.
- 21.05.2024 (Michi): Imagick und OPcache ergänzt.
- 25.04.2024 (Michi): Umbau auf das heutige Setup mit `php:apache` und wählbarer Grav-Version.

### 7.2 Offene Baustellen und nächste Schritte
- **Umstieg der Seiten von Grav 1.7 auf 2.x:** läuft. Der Image-Build für 2.x funktioniert bereits.
- **`crontest.txt` reparieren:** Die Datei soll nur den letzten Timestamp enthalten. Im `Dockerfile` `>>` durch `>` ersetzen:
  ```dockerfile
  RUN echo '* * * * * www-data date > /var/www/crontest.txt' >> /etc/crontab
  ```
  (Das zweite `>>` hängt die Zeile an die crontab an und bleibt so.)
- **README aktualisieren:** beschreibt noch nginx/h5bp und `GRAV_VERSION` als Laufzeitvariable. Beides stimmt nicht mehr (siehe 8.2).
- **`base/` entfernen:** wird nach Lage der Dateien nicht mehr gebraucht. Vorher kurz prüfen, dass kein Projekt darauf verweist.
- **Verbesserungsideen:** Imagick auf ein Release-Tag pinnen. `cron.log` begrenzen (logrotate oder überschreiben). Prerelease-Tags beim Ermitteln der neuesten Version ausfiltern (siehe 8.2).

## 8. Good to know

### 8.1 Eigenheiten und Inselwissen
- Grav steckt fest im Image, per `git checkout tags/$GRAV_VERSION` zum Build-Zeitpunkt. Die Variable `GRAV_VERSION` in der `docker-compose.yml` einer Seite (wie in der README gezeigt) hat zur Laufzeit keine Wirkung. Die Grav-Version wählst du über das Image-Tag.
- Beim Containerstart laufen jedes Mal `bin/grav install` und `bin/gpm install git-sync -y`. Der Container braucht also beim Start Internetzugang zu GitHub und getgrav.org.
- git-sync wird nur ausgeführt, wenn `user/config/plugins/git-sync.yaml` existiert. Die SSH-Keys kommen aus dem Mount `/var/www/ssh` und werden nach `/var/www/.ssh` kopiert.
- `www-data` hat UID 1000 (passend zum Host-User für die Volume-Rechte) und darf per `sudo` alles ohne Passwort. Das braucht das Entrypoint-Script für `service cron start`.
- Die `1.7.53.x`-Tags auf Docker Hub stammen nicht aus dem Workflow und sind für den Betrieb laut Michi nicht relevant.
- Der Cache wurde bewusst vom GitHub-Actions-Cache weg auf GLaDOS verlegt, weil der GitHub-Cache kostenpflichtig ist.

### 8.2 Fallstricke und Stolpersteine
- **`latest` wandert automatisch** zur neuesten Grav-Version, also inzwischen 2.x. Seiten immer mit festem Tag betreiben, nie mit `latest`, sonst macht ein `docker compose pull` aus einer 1.7-Seite eine 2.x-Seite.
- **Manueller Build überschreibt bestehende Tags.** Ein `workflow_dispatch` mit Version baut immer neu und pusht. Ist das Ergebnis kaputt, ist auch das alte Tag weg.
- **Prerelease-Tags:** Die Versionsermittlung nimmt das höchste Tag aus `getgrav/grav` per Versions-Sortierung, ohne Betas auszufiltern. Taucht dort z. B. `2.3.0-beta.1` auf, wird es gebaut und als `latest` getaggt. Bei einem Beta-Release von Grav einmal auf Docker Hub nachsehen.
- **Ausgelassene Versionen:** Pro Nacht wird nur die neueste Version gebaut. Zwischenversionen fehlen dann (siehe 4).
- **Kein Rebuild bei Dockerfile-Änderungen:** Ein Push auf `master` löst keinen Build aus. Nach Änderungen manuell bauen.
- **PHP-Updates kommen nicht automatisch,** weil das Base-Image fest gepinnt ist (siehe 5.2).
- **Imagick vom git-HEAD:** Builds sind nicht reproduzierbar und können ohne eigene Änderung brechen.
- **Default im Dockerfile** ist noch `GRAV_VERSION=1.7.53`. Für den Workflow egal, bei lokalen Builds ohne `--build-arg` bekommst du aber 1.7.
- `RUN sudo service cron start` im Dockerfile ist wirkungslos (zur Build-Zeit). Cron startet tatsächlich erst über `entrypoint.sh`.
- In `entrypoint.sh` gibt `echo "$FILE exists."` nur " exists." aus, weil `$FILE` nicht gesetzt ist. Rein kosmetisch.

### 8.3 Known Issues
- **`crontest.txt` wächst endlos:** Cron hängt jede Minute einen Timestamp an `/var/www/crontest.txt` an (`>>`), statt die Datei zu überschreiben. Auf lange laufenden Containern wird die Datei groß. Workaround bis zum Fix: `docker compose exec grav truncate -s 0 /var/www/crontest.txt`. Fix siehe 7.2.
- **`/var/www/cron.log` wächst ebenfalls** ohne Rotation (laut Dateien, nicht verifiziert, ob das in der Praxis stört).
- **README veraltet** (nginx/h5bp, `GRAV_VERSION` zur Laufzeit, `ssh_plugin_deployment`-Pfad nur als Beispiel).

## 9. Offene Punkte

Keine.
