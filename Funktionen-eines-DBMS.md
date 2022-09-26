[<- Zurück zu Home](../wiki/)

Die wesentlichen Funktionen von heutigen Datenbankmanagementsystemen sind:

* Speicherung, Überschreibung und Löschung von Daten
* Verwaltung der [Metadaten](https://de.wikipedia.org/wiki/Metadaten)
* Vorkehrungen zur [Datensicherheit](https://de.wikipedia.org/wiki/Datensicherheit)
* Vorkehrungen zum [Datenschutz](https://de.wikipedia.org/wiki/Datenschutz)
* Vorkehrungen zur [Datenintegrität](https://de.wikipedia.org/wiki/Konsistenz_(Datenspeicherung)#Konsistenz_in_klassischen_relationalen_Datenbanken)
* Ermöglichung des [Mehrbenutzerbetriebs](https://de.wikipedia.org/wiki/Mehrbenutzerbetrieb) durch das [Transaktionskonzept](https://de.wikipedia.org/wiki/Transaktion_(Informatik))
* Optimierung von Abfragen
* Ermöglichung von [Triggern](https://de.wikipedia.org/wiki/Datenbanktrigger) und [Stored Procedures](https://de.wikipedia.org/wiki/Stored_Procedures)
* Bereitstellung von Kennzahlen über Technik und Betrieb des DBMS

## Datensicherheit

**SCHUTZ VOR VERLUST UND DATENDIEBSTAHL**

Das RDBMS speichert die relationalen Daten auf einem [Speichermedium](https://de.wikipedia.org/wiki/Datenspeicher). Neben den eigentlichen Daten werden ebenfalls Informationen über die [Datenbankschemata](https://de.wikipedia.org/wiki/Schema_(Informatik)) und [Zugriffsrechte](https://de.wikipedia.org/wiki/Zugriffsrecht) von Benutzern gespeichert. Letztere sind wichtig, um die [Datensicherheit](https://de.wikipedia.org/wiki/Datensicherheit) zu garantieren. Dazu gehört sowohl Schutz gegen Datenverlust als auch Schutz gegen unerlaubten Zugriff. Die Metadaten eines DBMS werden auch als das [data dictionary oder Katalog](https://de.wikipedia.org/wiki/Data-Dictionary) des Systems bezeichnet.

Ein weiterer wichtiger Aspekt von Datenbanken ist das Sichern des Datenbestandes durch [Backups](https://de.wikipedia.org/wiki/Backup). In der Praxis ist dies oft ein nicht zu vernachlässigendes Performance-Problem, da während eines Backups Daten nur sehr eingeschränkt modifiziert werden dürfen.

## Transaktionen

**ES DÜRFEN VIELE LESEN, ABER NUR EINER DARF ZUR SELBEN ZEIT SCHREIBEN**

Ein weiterer wichtiger Teil der Datensicherheit ist das [Transaktionskonzept](https://de.wikipedia.org/wiki/Transaktion_(Informatik)), das Daten gegen [Race Conditions](https://de.wikipedia.org/wiki/Race_Condition) durch den parallelen Zugriff mehrerer Benutzer schützt. Andernfalls könnten Daten von verschiedenen Benutzern gleichzeitig geändert werden. Das Ergebnis der Änderungen würde dann vom Zufall abhängen oder Daten könnten inkonsistent werden. Vereinfacht dargestellt, sperren Transaktionen Daten vorübergehend für den Zugriff durch andere Benutzer, bis eine Transaktion durch einen [Commit](https://de.wikipedia.org/wiki/Commit) beendet wird oder erfolgte Änderungen durch einen [Rollback](https://de.wikipedia.org/wiki/Rollback) unwirksam gemacht werden. Danach sind die Daten wieder für andere Transaktionen frei.

## Abfrageoptimierung

**EIN SCHNELLER ZUGRIFF AUF DIE DATEN EINER DATENBANK ERFORDERN OPTIMIERUNG**

[Auswertungsplan](https://de.wikipedia.org/wiki/Auswertungsplan) in Form eines Operatorbaums
Damit Daten abgefragt und verändert werden können, stellt das DBMS eine Datenbanksprache zur Verfügung. Eine Abfrage an das Datenbanksystem wird dabei zunächst in die logischen Operationen der relationalen Algebra übersetzt. Danach werden sogenannte [Datenbankoperatoren](https://de.wikipedia.org/wiki/Datenbankoperator) ausgewählt, die die logische Operation tatsächlich auf den Daten ausführt. Die Wahl der Operatoren und die Reihenfolge ihrer Ausführung nennt man das Erstellen eines Ausführungsplans durch den [Abfrageoptimierer](https://de.wikipedia.org/wiki/Abfrageoptimierer). Der Optimierer ist ein besonders komplexer Teil der Datenbanksoftware und hat wesentlichen Einfluss auf die Effizienz des Gesamtsystems.

Bei der Abfrageoptimierung spielen [Indizes](https://de.wikipedia.org/wiki/Datenbankindex) eine wichtige Rolle. Sie dienen dazu, schnell einen bestimmten Datensatz zu finden. Welche Daten einen Index erhalten, wird mit dem Datenbankschema festgelegt, kann aber später von einem Datenbankadministrator angepasst werden.

## Anwendungsunterstützung

**JEDER APPLIKATION KANN OPTIMAL IN DER AUSFÜHRUNG UNTERSTÜTZT WERDEN** 

Zur Unterstützung von Datenbankapplikationen bieten Datenbanksysteme [Trigger](https://de.wikipedia.org/wiki/Datenbanktrigger) und [Stored Procedures](https://de.wikipedia.org/wiki/Stored_Procedure) an. Ein Trigger löst eine Aktion in der Datenbank aus, wenn ein bestimmtes Ereignis eingetreten ist, häufig bei Einfüge- oder Änderungsoperationen. Stored Procedures dienen dem Ausführen von [Scripten](https://de.wikipedia.org/wiki/Skriptsprache) in der Datenbank. Da Stored Procedures innerhalb des Datenbanksystems ausgeführt werden, sind sie oft der effizienteste Weg, Daten zu manipulieren. Datenbanken, die Trigger und Stored Procedures unterstützen, heißen auch aktive Datenbanken.

## Sprachen

Eine Datenbank stellt als Schnittstelle eine [Datenbanksprache](https://de.wikipedia.org/wiki/Datenbanksprache) für die folgenden Zwecke zur Verfügung:

* Datenabfrage und -manipulation ([DML](https://de.wikipedia.org/wiki/Data_Manipulation_Language))
* Verwaltung der Datenbank und Definition der Datenstrukturen ([DDL](https://de.wikipedia.org/wiki/Data_Definition_Language))
* Berechtigungssteuerung ([DCL](https://de.wikipedia.org/wiki/Data_Control_Language))

Bei den relationalen DBMS sind diese Kategorien in einer Sprache ([SQL](https://de.wikipedia.org/wiki/SQL)) vereint, bei anderen Systemen existiert aber durchaus eine Trennung in Form unterschiedlicher Sprachen.

## Mehrbenutzerfähigkeit

**JEDER NUTZER BEKOMMT NUR DIE RECHTE, DIE IHM ZUSTEHEN**

Für den Zugriff auf die Daten werden Berechtigungen verwaltet. Ohne Berechtigung kann die entsprechende Operation nicht durchgeführt werden.

Für den (pseudo-)gleichzeitigen Zugriff mehrerer Anwendungen bzw. Anwender regelt das DBMS Konkurrenzsituationen.

* Es werden [Sperren](https://de.wikipedia.org/wiki/Lock) (engl. locks) verwaltet.
* Es werden Systemprotokolle (engl. logs bzw. log files) verwaltet.
* Die Datenbank arbeitet [transaktionsorientiert](https://de.wikipedia.org/wiki/Transaktion_(Informatik)).

Diese Gruppe von Anforderungen zeichnet Datenbanksysteme im engeren Sinne gegenüber funktional erweiterten Dateisystemen aus.

Fehler in einer Datenbank, die durch unzulässigen parallelen Datenbankzugriff auftreten, werden [Anomalien im Mehrbenutzerbetrieb](https://de.wikipedia.org/wiki/Anomalie_(Informatik)#Anomalien_im_Mehrbenutzerbetrieb) genannt.