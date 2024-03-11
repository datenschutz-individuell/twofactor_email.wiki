# Entwicklungsumgebung einrichten

Hier wird erklärt wie man eine Umgebung auf Linux mit Docker einrichtet, um an twofactor_email zu entwickeln. Die Anleitung orientiert sich an der offiziellen Anleitung von Nextcloud.

## 1. Docker Desktop installieren

Virtualization Support muss nur aktiviert werden, wenn nicht eh schon ist.

Nexctloud Anleitung (Falls Browser nicht automatisch öffnet: "1 Ubuntu install docker app.md"):
- https://cloud.nextcloud.com/s/iyNGp8ryWxc7Efa?dir=undefined&path=%2F1%20Setting%20up%20a%20development%20environment%2FTutorial%20for%20Ubuntu&openfile=6446104

Ausführliche Anleitung:
- https://ostechnix.com/docker-desktop-for-linux/

Originalanleitung von Docker:
- https://docs.docker.com/desktop/install/ubuntu/

## 2. Docker dev image von Nextcloud einrichten

Docker dev image von Nextcloud laden und einrichten:
```
git clone https://github.com/juliushaertl/nextcloud-docker-dev
cd nextcloud-docker-dev
./bootstrap.sh
```

Docker dev image starten (muss immer zum Starten ausgeführt werden):
```
docker compose up nextcloud
```
Mit Strg+C Process wieder beenden

Quelle:
- https://cloud.nextcloud.com/s/iyNGp8ryWxc7Efa?dir=undefined&path=%2F1%20Setting%20up%20a%20development%20environment%2FTutorial%20for%20Ubuntu&openfile=6446103
Repo dazu: https://github.com/juliushaertl/nextcloud-docker-dev

## 3. twofactor_email reinladen

Wir befinden uns im geklonten nextcloud-docker-dev Ordner. Nun in den Apps Ordner wechseln und twofactor_email klonen:
```
cd workspace/server/apps
git clone git@github.com:datenschutz-individuell/twofactor_email.git
```

## 4. JS und PHP Pakete installieren

Composer npm usw. muss bei Bedarf installiert werden.
```
composer i
npm ci
```

## 5. Neues JS builden

Builden von JS (Muss immer gemacht werden, wenn Frontend Dateien geändert wurden (z.B. Vue)
- npm run build or npm run dev [more info](https://docs.nextcloud.com/server/latest/developer_manual/digging_deeper/npm.html)

Nun sollte die twofactor_email App schon in Nextcloud erscheinen und nach Aktivierung funktionieren. Außerdem kann das Projekt bearbeitet und getestet werden.

# Befehle während der Entwicklung

## Mit Nextcloud error log (PHP-Backend) verbinden
```
docker exec -ti master-nextcloud-1 tail -f data/nextcloud.log
```

## Tests ausführen

Dockercontainer betreten:
```
docker exec -it master-nextcloud-1 bash
```

In twofactor_email Ordner wechseln und tests ausführen:
```
cd apps/twofactor_email/
composer run-script test
```

## Docker dev image starten:

Wir befinden uns im geklonten nextcloud-docker-dev Ordner.
```
docker compose up nextcloud
```
Mit Strg+C Process wieder beenden

## Neues JS builden

Builden von JS (Muss immer gemacht werden, wenn Frontend Dateien geändert wurden (z.B. Vue)
```
npm run build
```