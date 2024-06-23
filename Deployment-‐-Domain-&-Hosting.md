# Allgemein
Die Verwendung eines Reverce Proxies, zur Sicherheit und Bereitstellung von HTTPS wird dringend empfohlen.
_Hier wird dies am Beispiel von Traefik gezeigt._

Die Script gegen von folgender Ordnerstruktur aus:

~<br>
~/Deployment<br>
~/Deployment/AUTH_DOMAIN<br>
~/Deployment/BACKEND_DOMAIN<br>
~/Deployment/FRONTEND_DOMAIN<br>
~/Deployment/docker-compose.yaml<br>
~/Deployment/DeployFromGit.sh<br>
~/Git/AStA-Digital-Forms/<br>

_Bei Abweichungen müssen Anpassungen gemacht werden_

## Erstellen von A und AAAA Records
Das Beispiel geht von 3 separaten Domains für Auth, Backend und Frontend aus.

## Vorbereiten der Docker-Compose für Traefik
Template unter: [docker-compose.yaml](https://gist.githubusercontent.com/MaxTrautwein/59dcb203f85922b0fb344470b36d0a3f/raw/9b68f8555d49ece3d7a96f0ad5fcaa8f0282a517/docker-compose.yaml)

Ersetze `{YOUR_DOMAIN}` mit deiner Domain.

### DNS API
Im Beispiel wird die Hetzner API verwendet.
Je nach Arbeiter muss `--certificatesresolvers.letsencrypt.acme.dnschallenge.provider` angepasst werden
der API-Key wird unter `../.key/api` relativ von der Docker-Compose erwartet.


## DeployFromGit.sh Vorbereitung
Erstelle `FRONTEND_DOMAIN`, `AUTH_DOMAIN` und `BACKEND_DOMAIN`. 
Der Inhalt sollte die eigene vollständige Domain enthalten.

Lader [DeployFromGit.sh](https://gist.githubusercontent.com/MaxTrautwein/59dcb203f85922b0fb344470b36d0a3f/raw/9b68f8555d49ece3d7a96f0ad5fcaa8f0282a517/DeployFromGit.sh) herunter.

### Note
Es ist eine Anpassung zu machen, sodass die URL der OpenAPI Spezifikation der eigenen BACKEND_DOMAIN` gleicht siehe: [openapi.yaml#L13](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/openapi.yaml#L13)

Es ist ebenfalls nötig in den [application.properties](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/b4ab1c8695a6919f958f01b5880cd3b5bc56e85f/Backend/src/main/resources/application.properties#L5-L7) `spring.security.oauth2.resourceserver.jwt.issuer-uri` und `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` auf die `AUTH_DOMAIN` anzupassen.
Sollte das Realm von Keycloak nicht `DigitalForms`, so muss dies ebenfalls angepasst werden.
`cors.allowed.origins`sollte `FRONTEND_DOMAIN` erlauben.

Abgesehen davon ist in [auth.config.ts](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Frontend/src/app/auth.config.ts) `issuer` auf `AUTH_DOMAIN` anzupassen und bei Bedarf das Realm anzupassen.
Sollte die `clientId` im Realm nicht `df` entsprechen, so ist dies ebenfalls hier anzupassen.

## Deploy

Durch Ausführen von `./DeployFromGit.sh`
