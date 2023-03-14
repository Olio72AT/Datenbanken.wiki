Privilegien sind Rechte, die ein User vergeben kann. 

In MariaDB gibt es eine Vielzahl von Privilegien, die Sie Benutzern gewähren oder entziehen können. 

Hier sind die wichtigsten Privilegien und ihre Funktionen:

<pre>
ALL PRIVILEGES: Gewährt alle Privilegien, außer dem GRANT OPTION Privileg.
ALTER: Erlaubt dem Benutzer, Tabellenstrukturen zu ändern.
ALTER ROUTINE: Erlaubt dem Benutzer, gespeicherte Routinen zu ändern oder zu löschen.
CREATE: Erlaubt dem Benutzer, neue Tabellen oder Datenbanken zu erstellen.
CREATE ROUTINE: Erlaubt dem Benutzer, gespeicherte Routinen zu erstellen.
CREATE TEMPORARY TABLES: Erlaubt dem Benutzer, temporäre Tabellen zu erstellen.
CREATE USER: Erlaubt dem Benutzer, neue Benutzerkonten zu erstellen und zu löschen.
CREATE VIEW: Erlaubt dem Benutzer, Views zu erstellen.
DELETE: Erlaubt dem Benutzer, Datensätze zu löschen.
DROP: Erlaubt dem Benutzer, Tabellen oder Datenbanken zu löschen.
EVENT: Erlaubt dem Benutzer, Ereignisse (Events) zu erstellen, zu ändern oder zu löschen.
EXECUTE: Erlaubt dem Benutzer, gespeicherte Routinen auszuführen.
FILE: Erlaubt dem Benutzer, Dateien auf dem Server zu lesen und zu schreiben.
GRANT OPTION: Erlaubt dem Benutzer, Privilegien an andere Benutzer zu gewähren und zu entziehen.
INDEX: Erlaubt dem Benutzer, Indizes zu erstellen und zu löschen.
INSERT: Erlaubt dem Benutzer, neue Datensätze hinzuzufügen.
LOCK TABLES: Erlaubt dem Benutzer, Tabellensperren zu setzen.
PROCESS: Erlaubt dem Benutzer, Informationen über laufende Prozesse anzuzeigen.
REFERENCES: Erlaubt dem Benutzer, Fremdschlüsselbeziehungen zu definieren.
RELOAD: Erlaubt dem Benutzer, den Server neu zu starten oder Cache-Speicher zu leeren.
REPLICATION CLIENT: Erlaubt dem Benutzer, Informationen zur Master- und Slave-Replikation abzurufen.
REPLICATION SLAVE: Erlaubt dem Benutzer, die Replikation von einem Master-Server durchzuführen.
SELECT: Erlaubt dem Benutzer, Daten aus Tabellen abzurufen.
SHOW DATABASES: Erlaubt dem Benutzer, alle Datenbanken anzuzeigen.
SHOW VIEW: Erlaubt dem Benutzer, die Definition von Views anzuzeigen.
SHUTDOWN: Erlaubt dem Benutzer, den MariaDB-Server herunterzufahren.
SUPER: Erlaubt dem Benutzer, globale Variablen zu ändern und Prozesse von anderen Benutzern zu beenden.
TRIGGER: Erlaubt dem Benutzer, Trigger zu erstellen, zu ändern oder zu löschen.
UPDATE: Erlaubt dem Benutzer, bestehende Datensätze zu ändern.
USAGE: Gewährt keine Privilegien, aber kann verwendet werden, um Benutzer zu erstellen, ohne ihnen Privilegien zuzuweisen.
</pre>


Bei MariaDB gibt es mehrere Kommandos, um Benutzerrechte zu verwalten. Die wichtigsten Kommandos sind CREATE USER, GRANT, REVOKE und SHOW GRANTS. Hier sind Beispiele für die Verwendung dieser Kommandos:

**Benutzer erstellen:**

`CREATE USER 'benutzername'@'host' IDENTIFIED BY 'passwort';`

Ersetzen Sie 'benutzername', 'host' und 'passwort' durch die gewünschten Werte. Der Host kann entweder eine IP-Adresse, ein Domain-Name oder '%' (für jeden Host) sein.

**Rechte gewähren:**

`GRANT privileg1, privileg2 ON datenbank.tabelle TO 'benutzername'@'host';`

Ersetzen Sie 'privileg1' und 'privileg2' durch die gewünschten Privilegien, 'datenbank' und 'tabelle' durch die entsprechende Datenbank und Tabelle und 'benutzername' und 'host' durch die zuvor angegebenen Werte. Wenn Sie alle Rechte gewähren möchten, verwenden Sie ALL PRIVILEGES anstelle der einzelnen Privilegien. Um die Rechte auf alle Datenbanken und Tabellen anzuwenden, verwenden Sie *.* anstelle von 'datenbank.tabelle'.

**Rechte entziehen:**

`REVOKE privileg1, privileg2 ON datenbank.tabelle FROM 'benutzername'@'host';`

Ersetzen Sie 'privileg1', 'privileg2', 'datenbank', 'tabelle', 'benutzername' und 'host' entsprechend. Um alle Rechte zu entziehen, verwenden Sie ALL PRIVILEGES anstelle der einzelnen Privilegien.

**Rechte anzeigen:**

`SHOW GRANTS FOR 'benutzername'@'host';`

Ersetzen Sie 'benutzername' und 'host' durch die gewünschten Werte, um eine Liste der Rechte für den angegebenen Benutzer anzuzeigen.

Vergessen Sie nicht, die Privilegien nach jeder Änderung der Rechte zu aktualisieren, indem Sie den folgenden Befehl ausführen:

`FLUSH PRIVILEGES;`

**Dadurch wird sichergestellt, dass die Änderungen sofort wirksam werden.**



