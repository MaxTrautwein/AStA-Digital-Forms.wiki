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

#### Parameter Form-Element

Der zweite Parameter beschreibt den Typen des Elements. 
Es kann zwischen verschiedenen Typen gewählt werden:
* FormElement.TypeEnum.TEXT
* FormElement.TypeEnum.ADDRESS
* FormElement.TypeEnum.IBAN
* FormElement.TypeEnum.DATE
* FormElement.TypeEnum.MONEY
* FormElement.TypeEnum.TEXTMULTILINE
* FormElement.TypeEnum.BOOL

`Beschreibung` beschreibt das Element.

`hilfe` kann zum Anzeigen von Hilfetexten verwendet werden, soll keiner angezeigt werden, so ist es auf `null` zu setzen.

Der letzte Parameter, `ID` identifiziert dieses Feld in diesem Formular eindeutig. Die `ID` wir auch für den [Export verwendet.](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/PDF-Export#thymeleaf-werte-%C3%BCbergeben)

**Note:** _Die `ID` darf nur aus `A` bis `Z` (klein und groß) sowie `_` zusammensetzen_

Sind alle Sektionen erstellt, so können diese angefügt werden
```java
form.setForm(sections);
```

### Anhänge
Anhänge sind zusätzliche Elemente, welche dem Formular beizufügen sind.

```java
List<Attachment> attachments = new ArrayList<>();
```

Es kann nun zwischen 3 Typen von Anhängen unterscheiden werden.
#### User-Attachment
Sind, Anhänge, welche eventuell angefügt werden müssen.
Dies kann nicht automatisiert festgestellt werden.
Erstellen mit:
```java
attachments.add(createUserAttachment("ID",
                "Bescheibungen",
                "Hilfe"));
```

#### Required-Attachment
Sind Anhänge, welche immer beizufügen sind.
Erstellen mit:
```java
attachments.add(createRequierdAttachment("ID",
                "Bescheibungen",
                "Hilfe"));
```
#### Conditional-Attachment
Sind Anhänge, welche unter bestimmten, automatisch feststellbaren Bedingungen benötigt werden.

Erstellen mit:
```java
attachments.add(createAttachment("ID","Bescheibungen",
                "Hilfe",
                Attachment.RequiredEnum.CONDITIONAL,"Referenz","Bedingung"));
```

#### Parameter Erklärung
`ID` eindeutige ID des Anhangs innerhalb des Formulars

`Bescheibungen` Beschreibung zu dem Anhang

`Hilfe` Hilfestellung zu dem Anhang, kann, falls nicht, benötigt auf `null` gesetzt werden.

`Referenz` Referenziert eine Element `ID` aus diesem Formular [(Element ID)](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/Formular-Konfiguration#parameter-form-element)

`Bedingung` definiert die Match-Bedingung zu dem referenzierten Element.
Ohne ein spezielles Präfix werden die Werte auf Gleichheit geprüft.

Folgende Präfixe ist implementiert:
* `>` Größer
* `<` Kleiner
* `=` Gleich
* `!` Ungleich

Sind alle Anhänge erstellt, so können diese dem Formular beigefügt werden mit:
```java
form.setAttachments(attachments);
```

### Speichern
Speicher mit:
```java
Form newForm = repository.save(form);
```

`newForm` ist die gespeicherte Vorlage. Die Variable wird im folgenden Schritt verwendet, um die ID des Formulars zu erhalten.

## Formular Vorlage Export Link
Link zwischen [Form ID](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/Formular-Konfiguration#speichern) & PDF Vorlage.
Hier wird der [name der html](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/PDF-Export#name) benötigt.

Speichern und Erstellen mit:
```java
pdfRepository.save(new TemplatePDF(newForm.getId(), "name der html"));
```
`newForm.getId()` greift auf die ID aus dem vorherigen Schritt zu.

`name der html` ist der Name aus [PDF Export](https://github.com/MaxTrautwein/AStA-Digital-Forms/wiki/PDF-Export#name)

## Antrag Abrechnungs-Gruppierung
Gruppierung von einem Antrag auf ein oder mehrerer Abrechnungen.
Im Falle von mehreren soll eine Begründung/Brechreibung für die einzelnen hinterlegt werden.

### Erstellen
```
tg = createTemplateGroup("Titel", "Beschribung", newForm.getId());
```
`Titel` Titel der Gruppierung

`Beschribung` Beschreibung der Gruppierung

`newForm.getId()` ID des Antrags

### Abrechnung(en) Beifügen

```java
tg.getRechnungen().add(Id_Erstattung);
```

`Id_Erstattung` ID des Erstattungsformulars

Bei mehr als einer möglichen Abrechnung ist eine Wahlbegründung beizufügen:
```java
tg.getReasons().add("Begründung");
```

`Begründung` Soll dem Nutzer vermitteln, warum diese Option im vergeblich zu den anderen zu wählen ist.
 
### Speichern
```java
tgRepository.save(tg);
```

## Änderungen übernehmen
Um Änderungen zu übernehmen, muss die derzeitige Datenbank komplett geleert werden.

Aus dem Repository mit: 
```
sudo rm -rf ./DB/data/
```