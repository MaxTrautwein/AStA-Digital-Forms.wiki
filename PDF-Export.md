
# Einführung
Alle Formulare lassen sich als PDF exportieren.
Dazu müssen Vorlagen erstellt werden.

## Pfad
Vorlagen müssen unter [Backend/src/main/resources/templates/](https://github.com/MaxTrautwein/AStA-Digital-Forms/tree/master/Backend/src/main/resources/templates) abgelegt werden.

## Format
Die Vorlagen sind als HTML Seiten implementiert, welch auf **Chromium** korrekt dargestellt werden sollen.
_Die Darstellung auf anderen Browsern ist irrelevant für den Export_

die werte Übergabe erfolgt mithilfe von [Thymeleaf](https://www.thymeleaf.org/) mehr dazu unter [Thymeleaf werte Übergeben](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/PDF-Export#thymeleaf-werte-%C3%BCbergeben)

## Name
Der Dateiname einer Vorlage sollte keine Leerzeichen oder anderweitige Whitespace / Sonderzeichen enthalten.

Der Name wird bei der Verlinkung zu einem Formular wieder benötigt. ([Formular Vorlage Export link](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/Formular-Konfiguration#formular-vorlage-export-link))

## Hilfestellungen
Das Erstellen von Templates kann am Anfang etwas überwältigend und zeitintensiv sein. 
Glücklicherweise wiederholen sich einige Elemente immer wieder.

Einige solcher Elemente sind in der [Readme](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/Readme.md.md) zu finden.
Dabei wird auch ein gemeinsames Stylesheet verwendet, welches neben dem Styling für A4 Seiten auch die Stylings der sich wiederholenden Elemente, welche in der [Readme](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/Readme.md.md) beschrieben sind, enthält.

Abgesehen davon kann das orientieren an bereits existierenden Vorlagen hilfreich sein. 

## Thymeleaf Werte übergeben
Um die Werte von Formularen übergeben zu können wird [Thymeleaf](https://www.thymeleaf.org/) eingesetzt.

Das sieht dann etwa so aus:
```html
<input class="FirstPageGeneral" type="text" th:value="${bez}">
```

dabei ist für Thymeleaf folgender teil relevant: `th:value="${bez}"`

`bez` ist die variable auf welcher der wert erwartet wird.
Technisch muss dieser Wert der `id` des zugehörigen FormElements entsprechen, welche unter [Formular Vorlage](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/Formular-Konfiguration#formular-vorlage) konfiguriert wird.

### Sonderfälle
Nicht alle Element lassen sich so 1:1 gleich abbilden. In welchem Format Sonderfälle erwartet werden, ist in diesem Teil beschrieben

#### BOOL
Bei vielen Formularen ist zwischen Haken für Ja und Nein zu unterscheiden.
* `th:checked="${id + _YES}"` für den Ja-Fall
* `th:checked="${id + _NO}"` für den Nein-Fall

#### TEXTMULTILINE
`th:text="${id}"`

#### IBAN
Für jedes Feld aufgeteilt:
```
th:value="${id + _1}"
th:value="${id + _2}"
th:value="${id + _3}"
th:value="${id + _4}"
th:value="${id + _5}"
th:value="${id + _6}"
```
