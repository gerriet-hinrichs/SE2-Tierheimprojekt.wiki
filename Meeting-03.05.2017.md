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


**API Ablauf Fragen und Antworten:**
GET/Question/first  <-  Frage mit Antworten
Post/Question/answer  ->  ID der Frage und ID der Antwort
  <-  Ergebnis [Erfolgsstatus, ID der nächsten Frage (bei null keine nächste Frage)]
GET/Question/{ID}  <-  Frage mit Antwortmöglichkeiten

**API Fragebogen bearbeiten:**
GET/Questions  <-  Liste mit Fragen ohne ihre Antwortmöglichkeiten
GET/Answers/{QuestionID}
(POST/PUT)/Question  ->  Frage (Daten für Create, Update)
  <-  Erstellte/Aktualisierte Frage
(POST/PUT)/Answer  ->  Antwort
  <-  Erstellte/Aktualisierte Antwort
DELETE/Question/{ID}  <-  Response ohne Daten
DELETE/Answer/{ID}  <-  Response ohne Daten

POST = Update, PUT = Create

