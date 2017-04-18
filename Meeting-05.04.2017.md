## Protokoll

Allgemeines:

* Termin für die erste Abnahme: 12.04.2017 16:00 Uhr
* Wöchentliche Treffen: Mittwochs 16:00 Uhr
  -> Firma Hanseaticsoft, Frankenstraße 12, 20097 Hammerbrook
* Einwöchige Sprints für konkrete Tasks
* In den Meetings gemeinsam aktuellen Stand und anstehende Aufgaben besprechen

Rollen und Verantwortung:

* Product Owner: Karsten
  -> Kundenkontakt, Kundenwünsche, Priorisieren von Anforderungen
     (Was brauchen die wirklich, was is "nice to have"?)

* Projektleiter: Gerriet
  -> Organisation, Boards, Aufgaben & Sprints

* Architekt: Adrian
  -> Software-Architektur, Technologien, Interfaces

* Designer: Viktor
  -> "Das was der User sieht"

* Qualitätssicherung: Felix (hauptverantwortlich) und Kristian
  -> Testen (Blackbox-Tests, Abnahmetests, etc)
     "Ist das Ergebnis richtig?"

Offene Fragen:

* In welcher Form müssen wir unsere Ergebnisse vorstellen?
* Sollen wir Prof. Sarstedt zu unseren Treffen einladen?

Plan B:

* Falls die Kooperation mit dem Tierheim nicht klappt
* Kristian unterstützt den Product Owner und übernimmt teilweise die Rolle
  des Tierheims

Produkt:

1. Unterstützung bei der Tierfindung vermittelbarer Tiere
2. Kontakt zur Vermittlung herstellen
3. Fragebogen mit Auswertung der nachträglich angepasst werden kann

Epics:

1. Kunde möchte einen Vorschlag zu Tieren, die zu ihm passen, haben
2. Kunde möchte Kontakt zum Tierheim herstellen
3. Mitarbeiter (des Tierheims) möchte die Vorschlagfindung pflegen

Userstories:

1.1. Kunde möchte Fragebogen ausfüllen

1.2. Kunde möchte Tiervorschläge als Ergebnis haben

1.3. Kunde möchte Tiervorschläge gruppiert und strukturiert erhalten

2.1. Kunde möchte seine Kontaktdaten angeben

2.2. Kunde möchte Anfrage ans Tierheim stellen

2.3. Kunde möchte die Auswertung (des Fragebogens) ans Tierheim übermitteln

3.1. Mitarbeiter möchte Tiere hinzufügen und entfernen

3.2. Mitarbeiter möchte Fragen und deren Auswertung anpassen können

Technologie:

* Webapplication
* Backend:
  -> Java
  -> Spring Webframework (Spring Boot)
  -> Hibernate (SQL Datenbank)
* Frontend:
  -> HTML5 via KnockoutHTML
  -> Javascript via TypeScript
  -> CSS3 via Less
* Backend to Frontent Kommunikation:
  -> REST mit JSON
* System für Builds und Dependency-Management:
  -> Gradle

Aufgaben bis zum nächsten Meeting:

* Mail an Prof. Sarstedt bezüglich angefragter Informationen
* Fragen ans Tierheim:
  -> Welche Programme werden dort genutzt?
  -> Können wir Daten über eine API oder über Exporte bekommen?
* Technologischer Durchstoß
* Grobe Entwürfe für das Layout

Themen für das nächste Meeting:

* Vorstellen der Technologien
* Kurzer Überblick über das Projekt-Setup
* Dokumentation (LaTeX?)