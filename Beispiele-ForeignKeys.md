[Zurück zu Data-Definition](../wiki/Data-Definition)

* Sichere zunächst eine bestehende Datenbank mit dem Befehl:

`mysqldump -u username -p dbname > dbname_backup.sql`

* Dann erstelle eine Tabelle namens "orders", die eine Foreign Key-Beziehung zu einer Tabelle namens "customers" hat:

<pre>
CREATE TABLE customers (
  customer_id INT PRIMARY KEY,
  name VARCHAR(50),
  email VARCHAR(50)
);

CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT,
  order_date DATE,
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
</pre>

Wenn du dir die Foreign Key-Beziehungen in der Datenbank ansehen möchtest, kannst du den folgenden Befehl verwenden:

<pre>
SHOW CREATE TABLE orders;
</pre>

Dies wird die Definition der Tabelle "orders" anzeigen, einschließlich der Foreign Key-Beziehung.

Wenn du eine bestehende Tabelle ändern möchtest, um eine Foreign Key-Beziehung hinzuzufügen, kannst du den folgenden Befehl verwenden:

<pre>
ALTER TABLE orders ADD CONSTRAINT fk_orders_customers
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id);
</pre>


Wenn du eine Foreign Key-Beziehung ändern möchtest, z.B. um eine andere Spalte in der Referenztabelle zu verwenden, kannst du den folgenden Befehl verwenden:

<pre>
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customers;

ALTER TABLE orders ADD CONSTRAINT fk_orders_customers
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id_new_column);
</pre>


Wenn du eine Foreign Key-Beziehung löschen möchtest, kannst du den folgenden Befehl verwenden:

<pre>
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customers;
</pre>

