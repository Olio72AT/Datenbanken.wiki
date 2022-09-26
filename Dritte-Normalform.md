[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform) | [Boyce Codd Normalform](Boyce-Codd-Normalform-%283-1-2-Normalform%29)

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

**HALT: Könnte es nicht sein, dass die PLZ als Schlüssel für den Ort genommen werden kann?**
(Die PLZ 3593 ist immer der Stadt Neupölla zuzuordnen. Wäre somit transitiv abhängig.)

Schauen wir im Internet nach ... 

https://secure.umweltbundesamt.at/edm_portal/redaList.do?seqCode=598c5vaxpkprtj&d-49520-p=11&display=plain
 
![image](https://user-images.githubusercontent.com/47212214/192236358-18af7880-36da-4bee-8e5f-05ccb6595e51.png)

Die Lösung: NEIN, sie ist nicht transitiv abhängig, da eine PLZ auch mehrere Städte beinhalten kann. 
Ich kann somit den Ort, die Strasse, und die PLZ **nicht als eigenen Schlüssel in der Untergruppe identifizieren**. 

**SOMIT IST KEINE TRANSITIVE ABHÄNGIGKEIT ZU FINDEN.**


![10 ER Modell - ZweiteNormalform C drawio](https://user-images.githubusercontent.com/47212214/192213208-2e8933c4-a99a-4f13-ad7f-5775d15b8fab.png)

**Unser Datenbankentwurf ist somit fertig und ERFÜLLT NUN DIE DRITTE NORMALFORM.**



[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform) | [Boyce Codd Normalform](Boyce-Codd-Normalform-%283-1-2-Normalform%29)
