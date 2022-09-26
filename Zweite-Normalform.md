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
Wir sehen, dass im dem Bezirk mit der gleichen PLZ nicht eindeutig hervorgeht, wer dort wohnt. 

Personen werden grundsätzlich mit dem Titel, dem Vor- und Nachnamen eindeutig identifiziert. Da keiner der drei Attribute das eindeutige Zuordnen einer Person ermöglicht, führen wir einen PK für die Person hinzu. Die Personen ID (als eindeutige Ganzzahl).

![8 ER Modell - ZweiteNormalform A drawio](https://user-images.githubusercontent.com/47212214/192142025-1fc2f6ff-2c68-4132-8599-290072ea341a.png) 

Auch die Strasse, die PLZ und der Ort, beziehen sich nicht eindeutig auf eine Person, deshalb gliedern wir sie aus. Auch hier werden wir einen PK hinzufügen, damit eine Eindeutigkeit einer Adresse besteht. (Eine Strasse könnte auch in einer anderen Stadt mit dem gleichen Strassennamen existieren).

Auch die Emailadresse, die Telefonnummer, nehmen einen Rückschluss auf die Person, die Homepage jedoch nicht. (Eventuell arbeiten mehrere Personen 
in einer Firma mit der gleichen Homepage Adresse.)


![9 ER Modell - ZweiteNormalform B drawio](https://user-images.githubusercontent.com/47212214/192210654-393791ca-dca2-4510-a7bd-4a32b5073b3f.png)

Die Entitäten (Tabellen) wurden nun geteilt in drei Bereiche. 

* PERSONEN: Jedes Attribut ist "vollfunktional" von der Personen ID abhängig. (Es gibt nur einen Primärschlüssel.)
* ADRESSE: Das gilt nun auch für die Adresse mit Hilfe der Adresse ID.
* WWW: Wir erinnern uns: Die Webseite www.mustermann.com können mehrere Personen gleich haben, deshalb ist www nun eine eigene Entität mit PK ID.


***

Was wir nun noch benötigen, ist die Verknüpfung zwischen den Entitäten. Diese realisieren wir mit PKs (Primary keys) und mit FKs (Foreign keys).

![10 ER Modell - ZweiteNormalform C drawio](https://user-images.githubusercontent.com/47212214/192213208-2e8933c4-a99a-4f13-ad7f-5775d15b8fab.png)


**DIE ZWEITE NORMALFORM IST SOMIT ERFÜLLT.**