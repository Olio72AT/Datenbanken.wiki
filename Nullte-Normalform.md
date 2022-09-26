[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Erste Normalform](Erste-Normalform)

### GRUNDREGEL
Eine Relationstyp (Tabelle) befindet sich in der **nullten Normalform**, wenn **alle Datenelemente der realen Welt in einer Tabelle zusammengefasst** und aufgelistet sind. **Die Tabelle ist in der Nullten Normalform, d. h. unnormalisiert**.

**_Wichtig dabei ist: Was soll meine Datenbank überhaupt abbilden? Welchen Zweck erfüllt sie._**


***

Wie Sie sehen können, gibt es sehr viele Attribute, die zu einer Rechnung gehören. (siehe unten)
Die Abbildung in einer Datenbank kann somit sehr schwierig werden, wenn wir nicht den 
Zweck der Datenbank festlegen.

**1. Zweck der Datenbank: _Erfassung aller Personen / Firmen, die etwas mit der Firma zu tun haben._**

**2. Alle relevanten Daten müssen in EINER Tabelle erfasst sein.** 


![6 ER Modell - NullteNormalform drawio](https://user-images.githubusercontent.com/47212214/192138077-2ee268c0-c41f-4f24-bd35-c27b469b32e9.png)

**Grundsätzlich wäre die NULLTE NORMALFORM erfüllt.** Doch scheinen doch immer noch diverse Zusammenhänge falsch abgebildet sein. 
Beispiel: NAME - Einerseits ist es eine Privatperson, andererseits auch zugleich eine Firma.  

Weiter gehts zur [Erste Normalform](Erste-Normalform)
***

Beispiel einer Rechnung:

![Rechnung](https://user-images.githubusercontent.com/47212214/192137044-d3b5c9c2-7a4d-495f-8f28-607334508bd0.png)

[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Erste Normalform](Erste-Normalform)
