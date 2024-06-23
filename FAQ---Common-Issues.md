## Grandelw failed Permission denied
```
cd Backend
chmod o+x gradlew
```

## Auth cant Execute initEnv.sh
```
cd Auth
chmod o+x initEnv.sh
```

## OpenAPI Client Generieren  
mit
```
openapi-generator-cli generate -i ../Backend/src/main/resources/openapi.yaml -g typescript-angular -o ./src/app/api-client
```


# Windows
## crlf
Unter Windows könnte es zusätzlich erforderlich sein, in Git 'autocrlf' abzuschalten. Um nicht versehentlich bash scipts zu beschädigen.
```
git config core.autocrlf false
```

## Patch tut nicht
Sicherstellen, dass die `.patch` Files in UTF-8 formatiert sind.

## Docker Support
Unter Windows sind nicht alle Docker Features vollständig unterstützt.
Daher kann für die Entwicklung darauf [Windows_LocalTest.patch](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Windows_LocalTest.patch) verwendet werden.

