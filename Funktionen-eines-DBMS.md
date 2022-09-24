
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


=== Datensicherheit ===
Das RDBMS speichert die relationalen Daten auf einem [[Datenspeicher|Speichermedium]]. Neben den eigentlichen Daten werden ebenfalls Informationen über die [[Schema_(Informatik)|Datenbankschemata]] und [[Zugriffsrecht]]e von Benutzern gespeichert. Letztere sind wichtig, um die [[Datensicherheit]] zu garantieren. Dazu gehört sowohl Schutz gegen Datenverlust als auch Schutz gegen unerlaubten Zugriff. Die Metadaten eines DBMS werden auch als das [[Data-Dictionary|''{{lang|en|data dictionary}}'' oder Katalog]] des Systems bezeichnet.

Ein weiterer wichtiger Aspekt von Datenbanken ist das Sichern des Datenbestandes durch [[Backup]]s. In der Praxis ist dies oft ein nicht zu vernachlässigendes Performance-Problem, da während eines Backups Daten nur sehr eingeschränkt modifiziert werden dürfen.

=== Transaktionen ===
Ein weiterer wichtiger Teil der Datensicherheit ist das [[Transaktion (Informatik)|Transaktionskonzept]], das Daten gegen ''{{lang|en|[[Race Condition]]s}}'' durch den parallelen Zugriff mehrerer Benutzer schützt. Andernfalls könnten Daten von verschiedenen Benutzern gleichzeitig geändert werden. Das Ergebnis der Änderungen würde dann vom Zufall abhängen oder Daten könnten inkonsistent werden. Vereinfacht dargestellt, sperren Transaktionen Daten vorübergehend für den Zugriff durch andere Benutzer, bis eine Transaktion durch einen [[Commit]] beendet wird oder erfolgte Änderungen durch einen [[Rollback]] unwirksam gemacht werden. Danach sind die Daten wieder für andere Transaktionen frei.

=== Datenintegrität ===
Die [[Konsistenz (Datenspeicherung)#Konsistenz in klassischen relationalen Datenbanken|Integrität]] der Daten kann durch [[Constraint]]s sichergestellt werden. Dies sind Regeln im Managementsystem, die beschreiben, wie Daten verändert werden dürfen. Der wichtigste Vertreter bei relationalen Datenbanksystemen ist der ''{{lang|en|Foreign Key Constraint}}''. Dieser verhindert, dass Daten gelöscht werden können, die von einer anderen Tabelle noch benötigt, d.&nbsp;h. über einen ''{{lang|en|Foreign Key}}'' referenziert werden. Siehe Hauptartikel [[referentielle Integrität]].

Andere Integritätsbedingungen regeln zum Beispiel, ob Duplikate erlaubt sind oder welche Inhalte einzelne Datenfelder enthalten dürfen („Bereichsintegrität“, inkl. Prüfung auf erlaubte Leerinhalte).

=== Abfrageoptimierung ===
[[Datei:Datenbankoperatoren.svg|mini|[[Auswertungsplan]] in Form eines Operatorbaums]]

Damit Daten abgefragt und verändert werden können, stellt das DBMS eine Datenbanksprache zur Verfügung. Eine Abfrage an das Datenbanksystem wird dabei zunächst in die logischen Operationen der relationalen Algebra übersetzt. Danach werden sogenannte [[Datenbankoperator]]en ausgewählt, die die logische Operation tatsächlich auf den Daten ausführt. Die Wahl der Operatoren und die Reihenfolge ihrer Ausführung nennt man das Erstellen eines Ausführungsplans durch den [[Abfrageoptimierer]]. Der Optimierer ist ein besonders komplexer Teil der Datenbanksoftware und hat wesentlichen Einfluss auf die Effizienz des Gesamtsystems.

Bei der Abfrageoptimierung spielen [[Datenbankindex|Indizes]] eine wichtige Rolle. Sie dienen dazu, schnell einen bestimmten Datensatz zu finden. Welche Daten einen Index erhalten, wird mit dem Datenbankschema festgelegt, kann aber später von einem Datenbankadministrator angepasst werden.

=== Anwendungsunterstützung ===
Zur Unterstützung von Datenbankapplikationen bieten Datenbanksysteme [[Datenbanktrigger|Trigger]] und ''{{lang|en|[[Stored Procedure]]s}}'' an. Ein Trigger löst eine Aktion in der Datenbank aus, wenn ein bestimmtes Ereignis eingetreten ist, häufig bei Einfüge- oder Änderungsoperationen. ''{{lang|en|Stored Procedures}}'' dienen dem Ausführen von [[Skriptsprache|Scripten]] in der Datenbank. Da ''{{lang|en|Stored Procedures}}'' innerhalb des Datenbanksystems ausgeführt werden, sind sie oft der effizienteste Weg, Daten zu manipulieren. Datenbanken, die Trigger und ''{{lang|en|Stored Procedures}}'' unterstützen, heißen auch aktive Datenbanken.

=== Sprachen ===
Eine Datenbank stellt als Schnittstelle eine [[Datenbanksprache]] für die folgenden Zwecke zur Verfügung:
* Datenabfrage und -manipulation ([[Data Manipulation Language|DML]])
* Verwaltung der Datenbank und Definition der Datenstrukturen ([[Data Definition Language|DDL]])
* Berechtigungssteuerung ([[Data Control Language|DCL]])
Bei den relationalen DBMS sind diese Kategorien in einer Sprache ([[SQL]]) vereint, bei anderen Systemen existiert aber durchaus eine Trennung in Form unterschiedlicher Sprachen.

=== Mehrbenutzerfähigkeit ===
Für den Zugriff auf die Daten werden Berechtigungen verwaltet. Ohne Berechtigung kann die entsprechende Operation nicht durchgeführt werden.

Für den (pseudo-)gleichzeitigen Zugriff mehrerer Anwendungen bzw. Anwender regelt das DBMS Konkurrenzsituationen.
* Es werden ''[[Lock|Sperren]]'' (engl. ''locks'') verwaltet.
* Es werden ''Systemprotokolle'' (engl. ''logs'' bzw. ''log files'') verwaltet.
* Die Datenbank arbeitet [[Transaktion (Informatik)|transaktionsorientiert]].
Diese Gruppe von Anforderungen zeichnet Datenbanksysteme im engeren Sinne gegenüber funktional erweiterten Dateisystemen aus.

Fehler in einer Datenbank, die durch unzulässigen parallelen Datenbankzugriff auftreten, werden [[Anomalie (Informatik)#Anomalien im Mehrbenutzerbetrieb|Anomalien im Mehrbenutzerbetrieb]] genannt.