[Zurück zu Data-Definition](../wiki/Data-Definition)

Hier ist ein Beispiel, wie man in MariaDB einen UNIQUE-Index erstellt, überprüft und wieder löscht:

* Erstelle eine Tabelle namens "employees", die eine Spalte mit einem UNIQUE-Index hat:

<pre>
CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  name VARCHAR(50),
  email VARCHAR(50) UNIQUE,
  hire_date DATE
);
</pre>

* Wenn du dir die Definition der Tabelle ansehen möchtest, einschließlich des UNIQUE-Index, kannst du den folgenden Befehl verwenden:

<pre>
SHOW CREATE TABLE employees;
</pre>

* Dies wird die Definition der Tabelle "employees" anzeigen, einschließlich des UNIQUE-Index.
Wenn du einen UNIQUE-Index zu einer bestehenden Tabelle hinzufügen möchtest, kannst du den folgenden Befehl verwenden:

<pre>
ALTER TABLE employees ADD UNIQUE (email);
</pre>

Wenn du den UNIQUE-Index ändern möchtest, z.B. um weitere Spalten hinzuzufügen, kannst du den folgenden Befehl verwenden:

<pre>
ALTER TABLE employees DROP INDEX email;

ALTER TABLE employees ADD UNIQUE (email, hire_date);
</pre>

Wenn du den UNIQUE-Index löschen möchtest, kannst du den folgenden Befehl verwenden:

<pre>
ALTER TABLE employees DROP INDEX email;
</pre>