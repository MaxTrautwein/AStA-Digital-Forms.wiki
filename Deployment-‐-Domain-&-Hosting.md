# Allgemein
Die Verwendung eines Reverce Proxies, zur Sicherheit und Bereitstellung von HTTPS wird dringend empfohlen.
_Hier wird dies am Beispiel von Traefik gezeigt._

Die Script gegen von folgender Ordnerstruktur aus:

~
~/Deployment
~/Deployment/AUTH_DOMAIN
~/Deployment/BACKEND_DOMAIN
~/Deployment/FRONTEND_DOMAIN
~/Deployment/docker-compose.yaml 
~/Deployment/DeployFromGit.sh
~/Git/AStA-Digital-Forms/

_Bei Abweichungen müssen Anpassungen gemacht werden_

## Erstellen von A und AAAA Records
Das Beispiel geht von 3 separaten Domains für Auth, Backend und Frontend aus.

## Vorbereiten der Docker-Compose für Traefik
Template unter: [docker-compose.yaml](https://gist.githubusercontent.com/MaxTrautwein/59dcb203f85922b0fb344470b36d0a3f/raw/9b68f8555d49ece3d7a96f0ad5fcaa8f0282a517/docker-compose.yaml)

Ersetze `{YOUR_DOMAIN}` mit deiner Domain.

### DNS API
Im Beispiel wird die Hetzner API verwendet.
Je nach Arbeiter muss `--certificatesresolvers.letsencrypt.acme.dnschallenge.provider` angepasst werden
der API-Key wird unter `../.key/api` relativ von der Docker-Compose erwartet


## DeployFromGit.sh Vorbereitung
Erstelle `FRONTEND_DOMAIN`, `AUTH_DOMAIN` und `BACKEND_DOMAIN`. 
Der Inhalt sollte die eigene vollständige Domain enthalten

Lader [DeployFromGit.sh](https://gist.githubusercontent.com/MaxTrautwein/59dcb203f85922b0fb344470b36d0a3f/raw/9b68f8555d49ece3d7a96f0ad5fcaa8f0282a517/DeployFromGit.sh) herunter.

### Note
Es ist eine Anpassung zu machen, sodass die url der OpenAPI Spezifikation der eigenen BACKEND_DOMAIN` gleicht sihe: [openapi.yaml#L13](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/openapi.yaml#L13)

Es ...





