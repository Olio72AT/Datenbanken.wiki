
Die wesentlichen Funktionen von heutigen Datenbankmanagementsystemen sind:
* Speicherung, Überschreibung und Löschung von Daten
* Verwaltung der [[Metadaten]]
* Vorkehrungen zur [[Datensicherheit]]
* Vorkehrungen zum [[Datenschutz]]
* Vorkehrungen zur [[Konsistenz (Datenspeicherung)#Konsistenz in klassischen relationalen Datenbanken|Datenintegrität]]
* Ermöglichung des [[Mehrbenutzerbetrieb]]s durch das [[Transaktion (Informatik)|Transaktionskonzept]]
* Optimierung von Abfragen
* Ermöglichung von [[Datenbanktrigger|Triggern]] und ''[[Stored Procedures]]''
* Bereitstellung von Kennzahlen über Technik und Betrieb des DBMS


Datensicherheit
Das RDBMS speichert die relationalen Daten auf einem [Speichermedium](https://de.wikipedia.org/wiki/Datenspeicher). Neben den eigentlichen Daten werden ebenfalls Informationen über die [Datenbankschemata](https://de.wikipedia.org/wiki/Schema_(Informatik)) und [Zugriffsrechte](https://de.wikipedia.org/wiki/Zugriffsrecht) von Benutzern gespeichert. Letztere sind wichtig, um die [Datensicherheit](https://de.wikipedia.org/wiki/Datensicherheit) zu garantieren. Dazu gehört sowohl Schutz gegen Datenverlust als auch Schutz gegen unerlaubten Zugriff. Die Metadaten eines DBMS werden auch als das [data dictionary oder Katalog](https://de.wikipedia.org/wiki/Data-Dictionary) des Systems bezeichnet.

Ein weiterer wichtiger Aspekt von Datenbanken ist das Sichern des Datenbestandes durch [Backups](https://de.wikipedia.org/wiki/Backup). In der Praxis ist dies oft ein nicht zu vernachlässigendes Performance-Problem, da während eines Backups Daten nur sehr eingeschränkt modifiziert werden dürfen.

