# General
Es wird davon ausgegangen, dass Keycloak verwendet wird.
Solange pkce unterstützt wird, könnten allerdings auch andere Auth Backends verwendet werden.
_Einstellungen für andere Auth Backends sind hier nicht näher beschrieben._

## Realm
Es ist ein `DigitalForms` Realm zu erstellen.

## Client

In dem Erstellten Realm soll ein `df` client erstellt werden.

### Client Config

Es muss auf `pkce` konfiguriert sein. Bei Keycloak ist das derzeit der Standard bei einem neuen client.

`Web origins` sollte auf die Frontend-Domain eingestellt werden.
Eine `*` Einstellung ist möglich, stellt aber ein Sicherheitsrisiko dar.

Selbiges gilt für `Valid redirect URIs`
