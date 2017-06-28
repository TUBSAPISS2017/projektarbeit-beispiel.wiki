## Zielbestimmung
### Musskriterien
* Die Registrierung von Studenten muss automatisch erfolgen.
* Der Kunde soll in der Lage sein, fehlerhafte Daten zu überschreiben.
* Die Daten der Registrierung müssen persistent gespeichert werden. 
* Der Dozent soll in der Lage sein die registrierten Studenten in ein noch zu definierendes Format exportieren zu können
### Wunschkriterien
* Studierende sollen die Möglichkeit erhalten defekte Bauteile zu melden.
### Abgrenzungskriterien
* Die Software umfasst keine statistischen Auswertungen
* Der Dozent erhält keine Mitteilung, falls eine Abgabe nicht erfolgt ist 
### Produkteinsatz
[]() | []()
--- | ---
Anwendungsbereich | Bildungswesen
Zielgruppen | Dozenten und Studierende
Betriebsbedingugnen | Der Einsatz dieser Applikation erfolgt fast ausschließlich tagsüber. Die automatischen Prozesse werden vom Benutzer initiiert. 

## Funktionsbeschreibung

F010| Auslesen der E-Mails
---|---
Anforderung | A02
Autor | Paul Frost
Kategorie | primär
Vorbedingung | E-Mail Registrierung der Studierenden
Nachbedingung Erfolg | Daten der Studierenden liegen vor
Nachbedingung Fehlschlag | Nachbearbeitung durch Dozent erforderlich (siehe F020)
Akteure | Dozent
Auslöser | Manueller Aufruf durch Dozent
Beschreibung | Die E-Mails werden sequentiell ausgelesen und die daraus erhaltenen Daten werden temporär zwischengespeichert. 
Erweiterung | Keine
Alternative | Manuelle Eingabe der Daten

## Funktionsspezifikation

### zu F010 (_Paul Frost_):
![Aktivitätsdiagramm zu F010](images/F010.jpg)