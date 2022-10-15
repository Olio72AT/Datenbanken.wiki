[Zurück zu Home](../wiki/)

**Konzeptuelle Struktur:** 
Ausgehend von der Betrachtung eines Ausschnitts der realen Welt werden die relevanten Objekte mit allen relevanten Eigenschaften und die relevanten Beziehungen zwischen ihnen erhoben, analysiert sowie **grafisch und textuell formuliert**. Grundlage dazu sind Vorgaben oder Aussagen zur gegebenen Aufgabenstellung (= Kontext), die bei Bedarf durch Erörterung mit den Auftraggebern präzisiert werden.

_Wir verwenden dazu MS Excel und DrawIO, um Datenbankentwürfe herzustellen._

### Siehe [Kardinaliäten](Kardinalitäten)

***

Welche **logische Struktur** soll die Datenbank haben, d. h., welche Sichten werden auf die Datenbank benötigt und wie können diese in einem gemeinsamen Schema zusammen-gefasst werden? 

Da Tabellen atomar und eindeutig definiert werden müssen, ist es für den Anwender aber schwer erfassbar. 
(Tabelle Person - gibt nur Personendaten aus. Tabelle Lieferadresse gibt nur die Lieferdetais aus.)

_Somit ist es unerlässlich, Sichten zu bauen, damit in einer Datenbank-Abfrage Details aus Personen und Lieferdetails ermöglichen. ->_
_VIEW Lieferanschrift (Vorname, Nachname, Adresse, PLZ, Ort)_


***


Wie soll die **physische Struktur** der Datenbank aussehen, d. h., in welcher Form werden die Daten gespeichert und wie soll darauf zugegriffen werden? 

Welche zusätzlichen Bedingungen müssen eingehalten werden, d. h., gibt es vonseiten der Anwendungen Bedingungen, Einschränkungen usw.? 

_Das tatsächliche Abbild der Daten in der Datenbank. Themen sind in Themenbereiche (Entitäten) getrennt._



***

Diese drei Schritte sind notwendig, um eine Datenbank zu designen. Beginnen wir mit dem 
## Konzeptioneller Datenbankentwurf

### [Nullte Normalform](Nullte-Normalform)
### [Erste Normalform](Erste-Normalform)
### [Zweite Normalform](Zweite-Normalform)
### [Dritte Normalform](Dritte-Normalform)
### [Boyce Codd Normalform](Boyce-Codd-Normalform)

[Zurück zu Home](../wiki/)