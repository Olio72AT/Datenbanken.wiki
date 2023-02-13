[Zurück zu Data-Definition](../wiki/Data-Definition)

Hier ist ein Beispiel, wie man in MariaDB einen CHECK erstellt, überprüft und wieder löscht:

* Erstellen eines CHECKs:

<pre>
CREATE TABLE students (
   id INT NOT NULL,
   name VARCHAR(50) NOT NULL,
   age TINYINT CHECK (age >= 18 AND age <= 35)
);
</pre>

* Überprüfen des CHECKs:

<pre>
SHOW CREATE TABLE students;
</pre>

* Löschen des CHECKs:

<pre>
ALTER TABLE students MODIFY age TINYINT;
</pre>

In diesem Beispiel wird eine Tabelle "students" erstellt, die eine Spalte "age" hat, die auf einen bestimmten Bereich beschränkt ist. Mit dem Befehl "SHOW CREATE TABLE" kann man überprüfen, ob der CHECK erfolgreich erstellt wurde. Schließlich kann man den CHECK mit dem Befehl "ALTER TABLE MODIFY" löschen, indem man die Spalte einfach neu definiert.

