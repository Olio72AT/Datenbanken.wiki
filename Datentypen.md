MariaDB verwendet viele Datentypen. [Liste aller Typen](https://mariadb.com/kb/en/data-types/)

Die gängigsten Typen sind: 

## Numeric Data Types

[TINYINT](https://mariadb.com/kb/en/tinyint/) - Eine sehr kleine ganze Zahl (https://mariadb.com/kb/en/sql_language-data_types-int/) . Der vorzeichenbehaftete Bereich liegt zwischen -128 und 127. Der vorzeichenlose Bereich liegt zwischen 0 und 255.

[BOOLEAN](https://mariadb.com/kb/en/boolean/) - Diese Typen sind Synonyme für [TINYINT(1)](https://mariadb.com/kb/en/sql_language-data_types-tinyint/) . Ein Wert von Null wird als falsch angesehen. Nicht-Null-Werte werden als wahr betrachtet.

Die Werte TRUE und FALSE sind jedoch lediglich Aliase für 1 und 0. Siehe [Boolesche Literale](https://mariadb.com/kb/en/sql-language-structure-boolean-literals/) sowie den [IS-Operator](https://mariadb.com/kb/en/is/) zum Testen von Werten gegen einen booleschen Wert.

[SMALLINT](https://mariadb.com/kb/en/smallint/) - Eine kleine [ganze Zahl](https://mariadb.com/kb/en/sql_language-data_types-int/) . Der vorzeichenbehaftete Bereich ist -32768 bis 32767. Der vorzeichenlose Bereich ist 0 bis 65535.

[INT](https://mariadb.com/kb/en/int/) - Eine Ganzzahl normaler Größe. Wenn es als UNSIGNED markiert ist, reicht es von 0 bis 4294967295, andernfalls ist sein Bereich -2147483648 bis 2147483647 (SIGNED ist die Standardeinstellung).

[DOUBLE](https://mariadb.com/kb/en/double/) - Eine Gleitkommazahl mit normaler Größe (doppelte Genauigkeit) (siehe [FLOAT](https://mariadb.com/kb/en/float/) für eine Gleitkommazahl mit einfacher Genauigkeit).

Zulässige Werte sind: -1.7976931348623157E+308 zu -2.2250738585072014E-308

[DECIMAL](https://mariadb.com/kb/en/decimal/) - Eine gepackte "exakte" Festkommazahl. Wird mit der Gesamtzahl der Stellen (die Genauigkeit) und nach der Anzahl der Stellen nach dem Dezimalkomma (die Skala) angegeben.


## [String Data Types](https://mariadb.com/kb/en/string-data-types/)

[BLOB](https://mariadb.com/kb/en/blob/) - Eine BLOB Spalte mit einer maximalen Länge von 65,535( ) Bytes. Jeder Wert wird mit einem zwei Byte langen Präfix gespeichert, das die Anzahl der Bytes im Wert angibt.

[VARCHAR](https://mariadb.com/kb/en/varchar/) - Eine Zeichenfolge mit variabler Länge. M steht für die maximale Spaltenlänge in Zeichen. Der Bereich von M ist 0 bis 65.532.


## [Date and Time Data Types](https://mariadb.com/kb/en/date-and-time-data-types/)

[DATE](https://mariadb.com/kb/en/date/) - Der unterstützte Bereich ist „ 1000-01-01“ bis „ 9999-12-31“

[TIME](https://mariadb.com/kb/en/time/) - MariaDB zeigt TIMEWerte im 'HH:MM:SS.ssssss'Format an, ermöglicht aber die Zuweisung von Zeiten in lockereren Formaten, einschließlich „D HH:MM:SS“, „HH:MM:SS“, „HH:MM“, „D HH:MM“, „D HH“. , 'SS' oder 'HHMMSS' sowie das Weglassen aller führenden Nullen, wenn ein Trennzeichen angegeben ist, z. B. '3:9:10'. Einzelheiten finden Sie unter [Datums- und Zeitliterale](https://mariadb.com/kb/en/date-and-time-literals/) .

[DATETIME](https://mariadb.com/kb/en/datetime/) - Eine Kombination aus Datum und Uhrzeit.
MariaDB zeigt DATETIMEWerte im ' YYYY-MM-DD HH:MM:SS.ffffff'-Format an.
