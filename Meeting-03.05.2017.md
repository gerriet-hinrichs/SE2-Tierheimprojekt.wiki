**Protokollführer Kristian Exß, in Wiki eingetragen von Karsten Böhringer**

User Story Map besprochen

Travis ist nur kostenlos wenn unser Projekt open source ist, folgende Lizenzen stehen zur Auswahl:
- MIT License: Keine Rechte, keine Haftung
- Apache License 2.0: Wie Patentrecht
- GNU GPLv3: Wie MIT License nur jedes Prorgamm, dass Teile unseres Codes verwendet muss auch mit GNU GPL lizensiert sein (Favorit)
- Alle Rechte vorbehalten

Continuous Integration wegen Travis im Verzug.

Rest Testexample wurde mit Developer-Branch gemerged.

Gerriet übernimmt Aufräumen der Readme-Datei.

[[https://github.com/gerriet-hinrichs/SE2-Tierheimprojekt/blob/master/wiki/pictures/Datenbank.png|alt=Datenbank]]

**API Ablauf Fragen und Antworten:**
(01) GET/Question/first  <-  Frage mit Antworten
(02) Post/Question/answer  ->  ID der Frage und ID der Antwort
  <-  Ergebnis [Erfolgsstatus, ID der nächsten Frage (bei null keine nächste Frage)]
(03) GET/Question/{ID}  <-  Frage mit Antwortmöglichkeiten

**API Fragebogen bearbeiten:**
(04) GET/Questions  <-  Liste mit Fragen ohne ihre Antwortmöglichkeiten
(05) GET/Answers/{QuestionID}
(06/07) (POST/PUT)/Question  ->  Frage (Daten für Create, Update)
  <-  Erstellte/Aktualisierte Frage
(08/09) (POST/PUT)/Answer  ->  Antwort
  <-  Erstellte/Aktualisierte Antwort
(10) DELETE/Question/{ID}  <-  Response ohne Daten
(11) DELETE/Answer/{ID}  <-  Response ohne Daten

POST = Update, PUT = Create

[[https://github.com/gerriet-hinrichs/SE2-Tierheimprojekt/blob/master/wiki/pictures/Fachliches%20Datenmodell.png|alt=FachlichesDatenmodell]]

(Bei www.draw.io werden die Methodenköpfe angezeigt, bei den Exporten als .png nicht)