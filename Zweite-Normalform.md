[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Erste Normalform](Erste-Normalform) | [Dritte Normalform](Dritte-Normalform)

### GRUNDREGEL
1. Kein Nichtprimärattribut (Attribut, das nicht Teil eines [Schlüsselkandidaten](https://de.wikipedia.org/wiki/Schl%C3%BCsselkandidat) ist) funktional von einer echten Teilmenge eines Schlüsselkandidaten abhängt. 
2. Die **erste Normalform ist erfüllt**. 


***
Erklärung: Jedes nicht-primäre Attribut (nicht Teil eines Schlüssels) ist jeweils von allen ganzen Schlüsseln abhängig, nicht nur von einem Teil eines Schlüssels. Wichtig ist hierbei, dass die Nichtschlüsselattribute wirklich von allen Schlüsseln vollständig abhängen.

Gehen wir dabei von unserer ersten Normalform aus: 

![7 ER Modell - ErsteNormalform drawio](https://user-images.githubusercontent.com/47212214/192141108-fdb83f84-009d-44c2-b9cf-f7819471ed2a.png)


***

Kommen wir zunächst zum dem Begriff PRIMÄRSCHLÜSSEL (PK - Primary Key): 

Der **Primärschlüssel kommt in relationalen Datenbanken zum Einsatz** und wird zur **eindeutigen Identifizierung eines Datensatzes verwendet**. In einer normalisierten Datenbank besitzen **alle Tabellen EINEN Primärschlüssel**.

Der Wert eines Primärschlüssels muss in einer Tabelle **einmalig** sein, da er jeden Datensatz eindeutig kennzeichnet. Eindeutig bedeutet, dass niemals zwei gleiche Primärschlüssel in einer Tabelle existieren dürfen. 


***

In unserem Fall beginnen wir mit der Entität Person, da sie bereits vorgegeben ist. Was identifiziert eine Person? Die Strasse? Die PLZ? Der Ort? NEIN.

Personen werden grundsätzlich mit dem Titel, dem Vor- und Nachnamen eindeutig identifiziert. Da keiner der drei Attribute das eindeutige Zuordnen einer Person ermöglicht, führen wir einen PK für die Person hinzu. Die Personen ID (als eindeutige Ganzzahl).


  
![8 ER Modell - ZweiteNormalform A drawio](https://user-images.githubusercontent.com/47212214/192141707-c8a51c28-cc37-49fb-88bb-a60ddeaf79ea.png)


