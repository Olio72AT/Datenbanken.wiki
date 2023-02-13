[Zurück zu Data-Definition](../wiki/Data-Definition)

* Sichere zunächst eine bestehende Datenbank mit dem Befehl:

`mysqldump -u username -p dbname > dbname_backup.sql`

* Dann erstelle eine Tabelle namens "orders", die eine Foreign Key-Beziehung zu einer Tabelle namens "customers" hat:

<code>
`CREATE TABLE customers (`
  `customer_id INT PRIMARY KEY,`
  `name VARCHAR(50),`
  `email VARCHAR(50)`
`);`


`CREATE TABLE orders (`
  `order_id INT PRIMARY KEY,`
  `customer_id INT,`
  `order_date DATE,`
  `FOREIGN KEY (customer_id) REFERENCES customers(customer_id)`
`);`
</code>

Wenn du dir die Foreign Key-Beziehungen in der Datenbank ansehen möchtest, kannst du den folgenden Befehl verwenden:

<code>
`SHOW CREATE TABLE orders;`
</code>