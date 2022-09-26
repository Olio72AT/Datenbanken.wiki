[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Dritte Normalform](Dritte-Normalform) 

### GRUNDREGEL
1. **KEINE FUNKTIONALE ABHÄNGIGKEIT:**
**Kein Nichtschlüssel-Attribut hängt gleichzeitig **funktional** von einem Zweitem Nichtschlüssel-Attribut innerhalb einer Entität (Tabelle) ab. Ansonst ist sie in eine neue Entität überzuführen.** 
2. Die **Dritte Normalform ist erfüllt**. 


***

Nehmen wir unser Beispiel zur Veranschaulichung: 

![10 ER Modell - ZweiteNormalform C drawio](https://user-images.githubusercontent.com/47212214/192213208-2e8933c4-a99a-4f13-ad7f-5775d15b8fab.png)

Wir haben festgestellt, dass die Entität Adresse die DRITTE NORMALFORM erfüllt, jedoch 
trotzdem die Gefahr birgt, dass **gleiche Daten mehrfach abgelegt** werden.

**PLZ und ORT** kommen mehrfach vor und sind somit **REDUNDANZEN**, da gleiche Daten OFT **in der gleichen Tabelle** abgespeichert werden. 

* Wenn jemand irrtümlich in der Datenbank die Stadt ändern möchte, weil sie ab sofort "WIEN NEU" und nicht mehr "WIEN" heisst, MUSS er alle Datensätze nachziehen. **REDUNDANZEN**
* Wenn jemand in der Datenbank einen neuen Datensatz eingibt, sich aber beim Stadtnamen irrt - "Wein" - entsteht nun einen neue Stadt, ohne dass er es wollte. **INKONSITENZEN**


***

* Der ORT ist funktional der Strasse abhängig, wenn auch nicht transitiv (3.NF). 
* Der PLZ ist funktional der Strasse abhängig, wenn auch nicht transitiv (3.NF).
* Der PLZ ist funktional vom Ort abhängig, wenn auch nicht transitiv (3.NF).

Somit KANN man diese Attribute als eigene unabhängige Entitäten betrachten: 


 
![12 ER Modell - BCNormalform drawio](https://user-images.githubusercontent.com/47212214/192249962-93b3d546-eccb-49f7-be7f-881bacc0cd62.png)


Wie sie sehen können, haben wir die Boyce Codd Normalform bereits in der zweiten
Normalform bereits einmal für WWW angewendet. Somit haben wir hier nichts mehr zu tun.  


**SOMIT IST DIE BOYCE CODD NORMALFORM ERFÜLLT!**

[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Dritte Normalform](Dritte-Normalform) 