Hier ist ein Beispiel, wie man in MariaDB einen CHECK erstellt, überprüft und wieder löscht:

Erstellen eines CHECKs:

`
CREATE TABLE students (
   id INT NOT NULL,
   name VARCHAR(50) NOT NULL,
   age TINYINT CHECK (age >= 18 AND age <= 35)
);

`