[Zurück zu Data-Definition](../wiki/Data-Definition)

Hier ist ein Beispiel, wie man in MariaDB einen CHECK erstellt, überprüft und wieder löscht:

1. Erstellen eines CHECKs:

`CREATE TABLE students (`
   `id INT NOT NULL,`
   `name VARCHAR(50) NOT NULL,`
   `age TINYINT CHECK (age >= 18 AND age <= 35)`
`);`

2. Überprüfen des CHECKs:

`SHOW CREATE TABLE students;`

3. Löschen des CHECKs:

`ALTER TABLE students MODIFY age TINYINT;`

In diesem Beispiel wird eine Tabelle "students" erstellt, die eine Spalte "age" hat, die auf einen bestimmten Bereich beschränkt ist. Mit dem Befehl "SHOW CREATE TABLE" kann man überprüfen, ob der CHECK erfolgreich erstellt wurde. Schließlich kann man den CHECK mit dem Befehl "ALTER TABLE MODIFY" löschen, indem man die Spalte einfach neu definiert.

