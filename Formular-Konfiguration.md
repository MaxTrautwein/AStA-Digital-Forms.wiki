# Generell
Formulare müssen derzeit im `DatabaseLoader` konfiguriert werden.


## Formular Vorlage

### Grundlegende Informationen
```java
Form form = new Form();
form.setTemplate(true);
form.setTitel("Mein Titel");
form.setDescription("Meine Passende Bschreibung");
```
Bei der Kategorie kann zwischen `Form.CategoryEnum.ANTRAG` und `Form.CategoryEnum.ABRECHNUNG` gewählt werden.
```java
form.setCategory(Form.CategoryEnum.ABRECHNUNG);
```
### Formular Sektionen
Das Formular ist in einzelne Sektionen unterteilt.
Diese teilen die einzelnen Elemente sinnvoll auf und tragen so zur Übersichtlichkeit bei.
```java
List<FormSection> sections = new ArrayList<>();
```
Erstellen einer neuen Sektion mit 
```java
sections.add(createFormSection(0,"Sektionen 0"));
```
der erste Parameter ist die Sektionsnummer, der zweite der Name dieser Sektion

mit
```java
addFormElement(sections,FormElement.TypeEnum,"Beschreibung"
                ,"hilfe","ID");
```
Kann ein Element der derzeitigen Sektion angefügt werden.

Der zweite Parameter beschreibt den Typen des Elements. 
Es kann zwischen verschiedenen Typen gewählt werden:
* FormElement.TypeEnum.
* FormElement.TypeEnum.



Der letzte Parameter, `ID` identifiziert dieses Feld in diesem Formular eindeutig. Die `ID` wir auch für den [Export verwendet.](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/PDF-Export#thymeleaf-werte-%C3%BCbergeben)









## Formular Vorlage Export Link
Link zwichen Form ID & PDF Vorlage.
Hier wird der name der html benötigt

## Antrag Abrechnungs-Gruppierung
Gruppierung von einem Antrag auf ein oder mehrerer Abrechnungen.
Im Falle von mehreren soll eine Begründung/Brechreibung für die einzelnen hinterlegt werden.