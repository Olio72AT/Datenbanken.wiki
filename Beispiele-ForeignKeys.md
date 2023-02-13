[Zurück zu Data-Definition](../wiki/Data-Definition)

* Sichere zunächst eine bestehende Datenbank mit dem Befehl:

`mysqldump -u username -p dbname > dbname_backup.sql`

* Dann erstelle eine Tabelle namens "orders", die eine Foreign Key-Beziehung zu einer Tabelle namens "customers" hat: