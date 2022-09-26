[Zurück zu Home](../wiki/)

Grundlage für die Strukturierung der Daten und ihrer Beziehungen zueinander ist das [Datenbankmodell](https://de.wikipedia.org/wiki/Datenbankmodell), das durch den DBMS-Hersteller festgelegt wird. Je nach Datenbankmodell muss das [Datenbankschema](https://de.wikipedia.org/wiki/Datenbankschema) an bestimmte Strukturierungsmöglichkeiten angepasst werden:

## [hierarchisch](https://de.wikipedia.org/wiki/Hierarchische_Datenbank): 

Die Datenobjekte können ausschließlich in einer Eltern-Kind-Beziehung zueinander stehen.

> [IMS/DB](https://de.wikipedia.org/wiki/Information_Management_System) der Firma [IBM](https://de.wikipedia.org/wiki/IBM)

## [netzwerkartig](https://de.wikipedia.org/wiki/Netzwerkdatenbank): 

Die Datenobjekte werden miteinander in Netzen verbunden.

> UDS (Universal Datenbank System) von [Siemens](https://de.wikipedia.org/wiki/Siemens), 
> DMS (Database Management System) von [Sperry Univac](https://de.wikipedia.org/wiki/Sperry_Univac)

##  [relational](https://de.wikipedia.org/wiki/Relationale_Datenbank): 
Die Daten werden zeilenweise in Tabellen verwaltet. Es kann beliebige Beziehungen zwischen Daten geben. Sie werden durch Werte bestimmter Tabellenspalten festgelegt.

> [MYSQL](https://www.mysql.com/de/), 
> [MARIADB](https://mariadb.org/)

##  [objektorientiert](https://de.wikipedia.org/wiki/Objektdatenbank): 

Die Beziehungen zwischen Datenobjekten werden vom Datenbanksystem selbst verwaltet. Objekte können Eigenschaften und Daten von anderen Objekten erben. Beispielsweise wird eine objektorientierte Programmiersprache dazu verwendet, Klassen zu definieren. Diese werden dann mit Ihren Attributen als auch Methoden direkt in der Datenbank abgebildet. 

> [MICROSOFT ENTITY FRAMEWORK](https://learn.microsoft.com/en-us/ef/) 
## [dokumentenorientiert](https://de.wikipedia.org/wiki/Dokumentenorientierte_Datenbank): 
Die zu speichernden Objekte werden als Dokumente mit möglicherweise verschiedenen Attributen, d. h. ohne die Voraussetzung der Strukturgleichheit, gespeichert. Eine Ausprägung ist die NoSQL Datenbank. Diese verwendet nicht SQL für den Datenzugriff. Dateizugriffe sind sehr schnell. 

> NOSQL:
> * verzichten auf die starren Schemata der Tabellen
> * Key-Value-Datenbanken, Eintrage als Schlüssel und Wertepaare, z.B. Redis
> * Dokumentenorientierte DB, Einträge in Dokumentenform (z.B. JSON, XML in MongoDB)
> * spaltenorientierte Datenbanken (z.B. Cassandra)

## Es existiert eine Vielzahl von Misch- und Nebenformen, wie zum Beispiel das [objektrelationale](https://de.wikipedia.org/wiki/Objektrelationale_Datenbank) Modell.