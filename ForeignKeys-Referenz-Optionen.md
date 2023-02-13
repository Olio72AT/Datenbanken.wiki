[Zurück zu Data-Definition](../wiki/Data-Definition)

Referenz Optionen:  RESTRICT | CASCADE | SET NULL | NO ACTION | SET DEFAULT

Die Referenzoptionen in MariaDB geben an, was mit den verknüpften Zeilen in einer Tabelle passieren soll, wenn eine verknüpfte Zeile in der anderen Tabelle geändert oder gelöscht wird.

* RESTRICT: Verhindert das Ändern oder Löschen einer verknüpften Zeile in der anderen Tabelle, solange es noch verknüpfte Zeilen gibt.
* CASCADE: Ändert oder löscht automatisch alle verknüpften Zeilen in der anderen Tabelle, wenn eine Zeile geändert oder gelöscht wird.
* SET NULL: Setzt alle verknüpften Spalten in der anderen Tabelle auf NULL, wenn eine Zeile geändert oder gelöscht wird.
* NO ACTION: Gibt an, dass keine Aktion durchgeführt werden soll, wenn eine Zeile geändert oder gelöscht wird. Dies entspricht RESTRICT, ist aber optional.
* SET DEFAULT: Setzt alle verknüpften Spalten in der anderen Tabelle auf den Standardwert, wenn eine Zeile geändert oder gelöscht wird.


Zum Beispiel, wenn wir eine Tabelle "orders" mit einer Foreign Key-Beziehung zur Tabelle "customers" haben und wir eine Referenzoption setzen möchten, können wir es wie folgt tun:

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
    ON DELETE CASCADE
);
</pre>

In diesem Beispiel wird "CASCADE" verwendet, um alle verknüpften Zeilen in der Tabelle "orders" zu löschen, wenn eine Zeile in der Tabelle "customers" gelöscht wird.