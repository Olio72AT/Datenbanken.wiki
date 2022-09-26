[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform) 

### GRUNDREGEL
1. **KEINE TRANSTIVE ABHÄNGIGKEIT:**
**Kein Schlüssel-Attribut(PK) hängt gleichzeitig **EINDEUTIG** von einem Zweitem, als auch von einem Dritten ab innerhalb einer Entität (Tabelle). Ansonst ist sie in eine neue Entität überzuführen.** 
2. Die **zweite Normalform ist erfüllt**. 


***
Einfache Erklärung: 

Die Überführung in die dritte Normalform erfolgt ähnlich wie die Überführung in die zweite Normalform (2NF), mit dem Unterschied, dass bei der 3NF auch **transitive funktionale Abhängigkeiten im Nichtschlüsselattributbereich aufgelöst** werden. **Wir wollen [Redundanzen](https://www.datenbanken-verstehen.de/datenmodellierung/normalisierung/redundanz-datenbank/) vermeiden!**

Nehmen wir das Beispiel unserer Adressen: 


![11 ER Modell - DritteNormalform A drawio](https://user-images.githubusercontent.com/47212214/192232939-79078456-8194-4790-b4e7-46ad3433a9c4.png)

Gibt es NICHT-Schlüsselattribute untereinander, die Schlüssel für das andere Attribut 
NICHT-Schlüsselattribut sein können?

* Muss die Strasse _Auffenbaum 81_ immer in Wien sein? NEIN. Es könnte auch eine andere Stadt sein.
* Muss die Strasse _Auffenbaum 81_ immer in der PLZ sein? NEIN. Es könnte auch eine andere Stadt sein, somit auch eine andere PLZ.
* Muss die PLZ immer in Wien sein? NEIN. Es könnte auch eine andere Stadt sein.
* Wien hat mehrere PLZ. 
* Die PLZ hat mehrere Strassen. 








[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform) 