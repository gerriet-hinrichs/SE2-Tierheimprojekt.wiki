# Technologie Übersicht

Webapplication
* Backend: -> Java -> Spring Webframework (Spring Boot) -> Hibernate (SQL Datenbank)
    * Spring Webframework(Spring Boot) [(getting started)](https://spring.io/guides/gs/serving-web-content/): 
        * Schreiben Sie sauberen, testbaren Code für die Infrastrukturkomponenten Ihrer Wahl und erledigen Sie jede Aufgabe - ohne das Rad neu zu erfinden.

    * Hibernate(SQL Datenbank) [(Tutorial)](http://hibernate.org/orm/documentation/getting-started/)
        * Hibernate ORM ermöglicht es Entwicklern, Anwendungen, deren Daten den Anwendungsprozess überleben,  einfacher zu schreiben. Als Objekt / Relational Mapping (ORM) Framework beschäftigt sich Hibernate mit der Datenpersistenz, wie es für relationale Datenbanken (über JDBC) gilt. 

* Frontend: -> HTML5 via KnockoutHTML -> Javascript via TypeScript -> CSS3 via Less
    * HTML5
        * KnockoutHTML [(Tutorial)](http://learn.knockoutjs.com/#/?tutorial=intro)
            * Knockout ist eine JavaScript-Bibliothek, die Ihnen hilft, reiche, ansprechende Display- und Editor-Benutzeroberflächen mit einem sauberen, zugrunde liegenden Datenmodell zu erstellen. Jedes Mal, wenn Sie Abschnitte der Benutzeroberfläche haben, die dynamisch aktualisieren (z. B. ändern sich je nach den Aktionen des Benutzers oder wenn eine externe Datenquelle ändert), kann KO Ihnen helfen, es einfacher und pflegevoll zu implementieren.
    * Javascript
        * Typescript [(Tutorial)](https://www.typescriptlang.org/docs/tutorial.html)
            * TypScript startet mit der gleichen Syntax und Semantik, die Millionen von JavaScript-Entwicklern heute kennen. Verwenden Sie vorhandenen JavaScript-Code, integrieren Sie populäre JavaScript-Bibliotheken und rufen Sie den TypScript-Code aus JavaScript auf.
            * TypeScript kompiliert auf sauberen, einfachen JavaScript-Code, der auf jedem Browser läuft, in Node.js oder in einer JavaScript-Engine, die ECMAScript 3 (oder neuer) unterstützt.

    * CSS3
        * Less [(getting started)](http://lesscss.org/)
            * ist ein CSS-Pre-Prozessor, was bedeutet, dass es die CSS-Sprache erweitert und Features hinzugefügt, 
            * erlaubt Variablen, Mixins, Funktionen und viele andere Techniken 
            * ermöglicht CSS zu erstellen, das mehr Wartbarkeit, thematisch und erweiterbar ist.
* Backend to Frontent Kommunikation: -> REST mit JSON
    * REST [(Tutorial)](http://www.restapitutorial.com/)
        * 
    * JSON [(Tutorial point)](https://www.tutorialspoint.com/json/)
        * Die JavaScript Object Notation, kurz JSON , ist ein kompaktes Datenformat in einer einfach lesbaren Textform zum Zweck des Datenaustauschs zwischen Anwendungen. Jedes gültige JSON-Dokument soll ein gültiges JavaScript sein und per eval() interpretiert werden können. Aufgrund kleiner Abweichungen in der Menge der erlaubten Unicode-Zeichen ist es jedoch möglich, JSON-Objekte zu erzeugen, die von einem normkonformen JavaScript-Interpreter nicht akzeptiert werden. Davon abgesehen ist JSON aber unabhängig von der Programmiersprache. Parser existieren in praktisch allen verbreiteten Sprachen.
* System für Builds und Dependency-Management: -> Gradle
    * Gradle [(tutorial point)](http://www.tutorialspoint.com/gradle/) [(tutorial)](http://www.vogella.com/tutorials/Gradle/article.html)
        * Gradle ist ein Open-Source Allzweck-Build-Management-System. Es ist auf ANT, Maven und Lvy Repositories aufgebaut. Es unterstützt Groovy basierte Domain Specific Language (DSL) über XML.


* Coding Styles
    * [html/css guide](https://google.github.io/styleguide/htmlcssguide.html)
    * [javescript](https://google.github.io/styleguide/jsguide.html)
    * [Installing the google style settings in intellij and eclipse](https://github.com/HPI-Information-Systems/Metanome/wiki/Installing-the-google-styleguide-settings-in-intellij-and-eclipse)



# Anleitung

## Setup
- Git-Repository clonen
- Git-Flow initialisieren: [Git-Flow Cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/)
  - Standart-Konfiguration verwenden (alles default)
- IDE-Projekt über Gradle erstellen
  - Windows:
    - IntelliJ: `gradlew.bat idea`
    - Eclipse: `gradlew.bat eclipse`
  - Linux / Unix:
    - IntelliJ: `./gradlew idea`
    - Eclipse: `./gradlew eclipse` 
- Erstelltes Projekt über die IDE öffnen (nicht importieren, etc.)
- Konfiguration für die Datenbank findet sich in den Dateien im Ordner `database`. Dort befinden sich Beispieldateien für die Konfiguration.

## Laufende Entwicklung
### Server bauen & starten
- Script dafür:
  - Windows: `start-server.bat`
  - Linux / Unix: `./start-server`
- Das Script kann über `Ctrl + C` beendet werden und stoppt dann auch den laufenden Server
  - Hinweis dazu: Unter Cygwin auf Windows wird der Server beim Beenden des Scripts nicht gestoppt. Unter Windows sollte daher die Bat-Datei verwendet werden.
- Der Server ist über [Port 8080 auf localhost](http://localhost:8080) erreichbar.
### Client bauen
- Script dafür:
  - Windows: `build-client.bat`
  - Linux / Unix: `./build-client`
- Solange das Script läuft werden Änderungen erkannt und direkt compiled. Es ist nicht nötig den Server neu zu starten, ein Refresh der Website reicht aus.
- Das Script kann über `Ctrl + C` beendet werden.



