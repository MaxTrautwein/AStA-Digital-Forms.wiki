
# Einführung
Alle Formulare lassen sich als PDF exportieren.
Dazu müssen Vorlagen erstellt werden.

## Pfad
Vorlagen müssen unter [Backend/src/main/resources/templates/](https://github.com/MaxTrautwein/AStA-Digital-Forms/tree/master/Backend/src/main/resources/templates) abgelegt werden.

## Format
Die Vorlagen sind als HTML Seiten implementiert, welch auf **Chromium** korrekt dargestellt werden sollen.
_Die Darstellung auf anderen Browsern ist irrelevant für den Export_

die werte Übergabe erfolgt mithilfe von [Thymeleaf](https://www.thymeleaf.org/) mehr dazu unter **INSERT LINK**

## Name
Der Dateiname einer Vorlage sollte keine Leerzeichen oder anderweitige Whitespace / Sonderzeichen enthalten.

Der Name wird bei der Verlinkung zu einem Formular wieder benötigt. (**INSERT LINK**)

## Hilfestellungen
Das Erstellen von Templates kann am Anfang etwas überwältigend und zeitintensiv sein. 
Glücklicherweise wiederholen sich einige Elemente immer wieder.

Einige solcher Elemente sind in der [Readme](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/Readme.md.md) zu finden.
Dabei wird auch ein gemeinsames Stylesheet verwendet, welches neben dem Styling für A4 Seiten auch die Stylings der sich wiederholenden Elemente, welche in der [Readme](https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/https://github.com/MaxTrautwein/AStA-Digital-Forms/blob/master/Backend/src/main/resources/templates/Readme.md.md) beschrieben sind, enthält.

Abgesehen davon kann das orientieren an bereits existierenden Vorlagen hilfreich sein. 


