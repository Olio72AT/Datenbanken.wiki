[Zurück zu Home](../wiki/)

Data Definition (Datendefinition) in mariadb bezieht sich auf die Definition der Struktur der Datenbank und der Tabellen innerhalb der Datenbank. Es umfasst die Definition von Datentypen, Attributen, Spalten, Primärschlüsseln, Fremdschlüsseln, Indizes und anderen Elementen, die die Struktur und Organisation der Daten in der Datenbank beschreiben.

Data Definition wird durch SQL-Anweisungen wie CREATE TABLE, ALTER TABLE, DROP TABLE usw. durchgeführt. Diese Anweisungen werden verwendet, um die Datenbankstruktur zu erstellen, zu ändern oder zu löschen.

Durch die Definition der Struktur der Datenbank werden die Daten organisiert, um effizient verwaltet und abgefragt werden zu können. Es ist ein wichtiger Teil des Datenbankdesigns und sollte sorgfältig geplant und ausgeführt werden, um eine effektive und effiziente Verwaltung von Daten in der Datenbank zu gewährleisten.

[CREATE](https://mariadb.com/kb/en/create/) - Eine Vielzahl von Datenbank relevanten Objekten, wie DATABASEs, TABLEs, VIEWs usw. können hiermit erzeugt werden. Wir beschäftigen uns hauptsächlich heuer mit den 3 genannten Typen. 


[ALTER](https://mariadb.com/kb/en/alter/) - ALTER in mariadb bezieht sich auf die Änderung der Struktur einer bestehenden Tabelle oder Datenbank in der Datenbank. Mit der ALTER-Anweisung können Sie bestehende Tabellen, Indizes, Spalten, Primärschlüssel, Fremdschlüssel und andere Elemente ändern.

Zum Beispiel können Sie mit ALTER die Namen von Spalten ändern, neue Spalten hinzufügen, bestehende Spalten entfernen, den Datentyp einer Spalte ändern oder den Primärschlüssel einer Tabelle neu definieren.

Die ALTER-Anweisung ist ein wichtiger Teil des Datenbankmanagements, da es ermöglicht, die Struktur einer Datenbank an die sich ändernden Geschäftsanforderungen anzupassen. Es ist jedoch wichtig, vorsichtig bei der Verwendung der ALTER-Anweisung zu sein, da Änderungen an der Datenbankstruktur Auswirkungen auf alle bestehenden Abfragen, Anwendungen und Daten haben können. Es wird daher empfohlen, eine Datensicherung zu erstellen, bevor Sie eine ALTER-Anweisung ausführen.

[DROP](https://mariadb.com/kb/en/drop/) - DROP in mariadb bezieht sich auf das Löschen von Elementen aus der Datenbank, wie Tabellen, Indizes, Spalten, Primärschlüssel, Fremdschlüssel usw. Die DROP-Anweisung wird verwendet, um unerwünschte oder nicht mehr benötigte Elemente aus der Datenbank zu entfernen.

Zum Beispiel können Sie mit DROP eine Tabelle löschen, einen Primärschlüssel aus einer Tabelle entfernen, einen Fremdschlüssel aus einer Tabelle entfernen oder einen Index aus einer Tabelle entfernen.

Es ist wichtig zu beachten, dass das Löschen von Elementen aus der Datenbank endgültig ist und nicht rückgängig gemacht werden kann. Es wird daher empfohlen, eine Datensicherung zu erstellen, bevor Sie eine DROP-Anweisung ausführen. Verwenden Sie die DROP-Anweisung sorgfältig und stellen Sie sicher, dass Sie sich der Auswirkungen bewusst sind, bevor Sie Elemente aus der Datenbank entfernen.



[Zurück zu Home](../wiki/)