# Aufsetzen eines Servers für ein Deployment
_Diese Anleitung ist unter anderem aus dem Deployment auf einer VPS der BW-Cloud entstanden.
Diese sind teilweise etwas vorkonfiguriert. Wichtige Konfigurationsschritte, welcher bereits erledigt sind, hier erwähnt, allerdings nicht im Detail beschrieben._

## Betriebssystem
Diese Anleitung nimmt an, dass es sich bei dem System um eine neue VPS Instanz mit Debian 12 handelt.
Das Setup ist sicherlich auch mit anderen Betriebssystemen möglich, jedoch können andere und oder weitere Schritte notwendig sein.

_In jedem Falle wird empfohlen, ein aktuelles Betriebssystem tu verwenden._

## Updates

```
Apt update
apt upgrade
```

## Unattend Upgrades
Bei BW-Cloud per Default aktiviert

## ssh login
Die Anmeldung mit Username und Passwort sollte unbedingt Verboten sein.
Der Login sollte ausschließlich per SSH key möglich sein.

## fail2ban
Um Angriffen zusätzlich entgegenzuwirken, sollte fail2ban verwendet werden.
```
apt install fail2ban
```

Die Konfiguration ist bei BW-Cloud bereits abgeschlossen. _(Individuell Prüfen)_

## Rootless Docker
Installation vorn Docker Rootless siehe: https://docs.docker.com/engine/security/rootless/

_Derzeit:_
```
sudo apt-get install -y dbus-user-session

sudo apt-get install -y fuse-overlayfs

sudo apt-get install -y slirp4netns

apt-get install -y uidmap

curl -fsSL https://get.docker.com/rootless | sh

reboot
```

Testen mit 

```
docker run hello-world
```

### Echte IP's

```
 mkdir -p ~/.config/systemd/user/docker.service.d
 
 cd ~/.config/systemd/user/docker.service.d
 
 nano override.conf 
 
 cat override.conf 
[Service]
Environment="DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER=slirp4netns"
```

### Compose
Sihe: https://docs.docker.com/compose/install/linux/#install-using-the-repository


## Port Freigabe für nicht root user
add `net.ipv4.ip_unprivileged_port_start=0` to `/etc/sysctl.conf`

run: `sudo sysctl --system`

## Install Git
_für Continuous Deployment_
```
apt install git
```

### Clone Repo
```
cd ~
mkdir Git
cd Git/
git clone https://github.com/MaxTrautwein/AStA-Digital-Forms.git
```

## Install nvm & node
see: https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install node
```

## Install Java
Required for openapi-generator-cli
```
 sudo apt install default-jre
```

## openapi-generator-cl
Zum Generieren der Frontend-API Implementation
```
npm install @openapitools/openapi-generator-cli -g
```

## allow ligering
für nicht root Nutzer.
`sudo loginctl enable-linger $(whoami)`





