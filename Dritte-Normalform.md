[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform) 

### GRUNDREGEL
1. **KEINE TRANSTIVE ABHÄNGIGKEIT:**
**Kein Schlüssel-Attribut(PK) hängt gleichzeitig **EINDEUTIG** von einem Zweitem, als auch von einem Dritten ab innerhalb einer Entität (Tabelle). Ansonst ist sie in eine neue Entität überzuführen.** 
2. Die **zweite Normalform ist erfüllt**. 


***
Einfache Erklärung: 

Die Überführung in die dritte Normalform erfolgt ähnlich wie die Überführung in die zweite Normalform (2NF), mit dem Unterschied, dass bei der 3NF auch **transitive funktionale Abhängigkeiten im Nichtschlüsselattributbereich aufgelöst** werden. **Wir wollen [Redundanzen](https://www.datenbanken-verstehen.de/datenmodellierung/normalisierung/redundanz-datenbank/) vermeiden!**










[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform) 