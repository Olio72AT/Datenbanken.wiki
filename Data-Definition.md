[Zurück zu Home](../wiki/)

Data Definition (Datendefinition) in mariadb bezieht sich auf die Definition der Struktur der Datenbank und der Tabellen innerhalb der Datenbank. Es umfasst die Definition von Datentypen, Attributen, Spalten, Primärschlüsseln, Fremdschlüsseln, Indizes und anderen Elementen, die die Struktur und Organisation der Daten in der Datenbank beschreiben.

Data Definition wird durch SQL-Anweisungen wie CREATE TABLE, ALTER TABLE, DROP TABLE usw. durchgeführt. Diese Anweisungen werden verwendet, um die Datenbankstruktur zu erstellen, zu ändern oder zu löschen.

Durch die Definition der Struktur der Datenbank werden die Daten organisiert, um effizient verwaltet und abgefragt werden zu können. Es ist ein wichtiger Teil des Datenbankdesigns und sollte sorgfältig geplant und ausgeführt werden, um eine effektive und effiziente Verwaltung von Daten in der Datenbank zu gewährleisten.

Wichtig: Sichere zunächst eine bestehende Datenbank mit dem Befehl:

<pre>
mysqldump -u username -p dbname > dbname_backup.sql
</pre>

<hr>

[CREATE](https://mariadb.com/kb/en/create/) - Eine Vielzahl von Datenbank relevanten Objekten, wie DATABASEs, TABLEs, VIEWs usw. können hiermit erzeugt werden. Wir beschäftigen uns hauptsächlich heuer mit den 3 genannten Typen. 

<hr>

[ALTER](https://mariadb.com/kb/en/alter/) - ALTER in mariadb bezieht sich auf die Änderung der Struktur einer bestehenden Tabelle oder Datenbank in der Datenbank. Mit der ALTER-Anweisung können Sie bestehende Tabellen, Indizes, Spalten, Primärschlüssel, Fremdschlüssel und andere Elemente ändern.

Zum Beispiel können Sie mit ALTER die Namen von Spalten ändern, neue Spalten hinzufügen, bestehende Spalten entfernen, den Datentyp einer Spalte ändern oder den Primärschlüssel einer Tabelle neu definieren.

Die ALTER-Anweisung ist ein wichtiger Teil des Datenbankmanagements, da es ermöglicht, die Struktur einer Datenbank an die sich ändernden Geschäftsanforderungen anzupassen. Es ist jedoch wichtig, vorsichtig bei der Verwendung der ALTER-Anweisung zu sein, da Änderungen an der Datenbankstruktur Auswirkungen auf alle bestehenden Abfragen, Anwendungen und Daten haben können. Es wird daher empfohlen, eine Datensicherung zu erstellen, bevor Sie eine ALTER-Anweisung ausführen.

<hr>

[DROP](https://mariadb.com/kb/en/drop/) - DROP in mariadb bezieht sich auf das Löschen von Elementen aus der Datenbank, wie Tabellen, Indizes, Spalten, Primärschlüssel, Fremdschlüssel usw. Die DROP-Anweisung wird verwendet, um unerwünschte oder nicht mehr benötigte Elemente aus der Datenbank zu entfernen.

Zum Beispiel können Sie mit DROP eine Tabelle löschen, einen Primärschlüssel aus einer Tabelle entfernen, einen Fremdschlüssel aus einer Tabelle entfernen oder einen Index aus einer Tabelle entfernen.

Es ist wichtig zu beachten, dass das Löschen von Elementen aus der Datenbank endgültig ist und nicht rückgängig gemacht werden kann. Es wird daher empfohlen, eine Datensicherung zu erstellen, bevor Sie eine DROP-Anweisung ausführen. Verwenden Sie die DROP-Anweisung sorgfältig und stellen Sie sicher, dass Sie sich der Auswirkungen bewusst sind, bevor Sie Elemente aus der Datenbank entfernen.

<hr>

[CONSTRAINTS](https://mariadb.com/kb/en/constraint/) - Constraints (Einschränkungen) in mariadb sind Regeln, die auf eine Tabelle oder eine Spalte angewendet werden, um sicherzustellen, dass die Daten in der Datenbank korrekt und konsistent sind. Constraints beschränken die Art und Weise, wie Daten in die Tabelle eingefügt, aktualisiert oder gelöscht werden können.

<pre>
Einige Beispiele für Constraints in mariadb sind:

NOT NULL: Diese Einschränkung stellt sicher, dass eine Spalte 
          nicht Null sein darf.

UNIQUE:   Diese Einschränkung stellt sicher, dass keine Duplikate 
          in einer Spalte vorhanden sind.

PRIMARY KEY: Diese Einschränkung stellt sicher, dass jeder Datensatz 
          in einer Tabelle einen eindeutigen Primärschlüssel hat.

FOREIGN KEY: Diese Einschränkung stellt eine Beziehung zwischen zwei 
          Tabellen her und stellt sicher, dass ein Fremdschlüssel in 
          einer Tabelle mit dem Primärschlüssel einer anderen Tabelle 
          übereinstimmt.

CHECK:    Diese Einschränkung stellt sicher, dass eine bestimmte Bedingung 
          für Dateneinträge in einer Spalte erfüllt ist.
</pre>

Constraints sind ein wichtiger Bestandteil des Datenbankdesigns und können verwendet werden, um sicherzustellen, dass die Daten in der Datenbank konsistent, korrekt und vollständig sind. Es ist wichtig, sorgfältig zu überlegen, welche Constraints für eine Tabelle oder eine Spalte erforderlich sind, um die Integrität der Daten in der Datenbank zu gewährleisten.

[[Beispiele-Checks]]
[[Beispiele-ForeignKeys]]
[[Beispiele-Unique]]

[[ForeignKeys-ReferenzOptionen]]

<hr>

[INFORMATION SCHEMA](https://mariadb.com/kb/en/information-schema-tables/) - Das Information Schema in MariaDB ist eine virtuelle Datenbank, die Informationen über alle in der MariaDB-Instanz verfügbaren Datenbanken, Tabellen, Spalten, Indizes, Benutzerrechte usw. bereitstellt. Es ermöglicht es Anwendern und Administratoren, die Struktur und den Inhalt einer MariaDB-Datenbank einfach und schnell zu überprüfen. Die Daten im Information Schema werden automatisch aktualisiert, sobald sich die Datenbankstruktur ändert. Dies macht es einfach, die Struktur einer Datenbank zu verstehen und bei Bedarf Anpassungen vorzunehmen.

[Zurück zu Home](../wiki/)