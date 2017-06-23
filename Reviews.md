## Review 1
### Name des Reviewers
Paul Frost
### Name des Entwicklers
Max Musterstudent
### Dateien
registration.cpp
### git-Revision (git log)
09f4f6d2233f17be0311c8f1991350a674bc3f98
### Untersuchte Funktionalität
Registrierung von Benutzern über RFID
### Reviewergebnisse
* Benennung der Funktionen sind einleuchtend
* Parameter str_size könnte konstant sein
* Parameter str_size evtl. unnötig, da nur Tags mit einer Länge von 4 berücksichtigt werden
* Keine Kommentare vorhanden
* registerPerson(...) schließt das Löschen direkt mit ein. Etwas unglücklich formuliert

***



