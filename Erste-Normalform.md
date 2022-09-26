[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Nullte Normalform](Nullte-Normalform) | [Zweite Normalform](Zweite-Normalform)

### GRUNDREGEL
1. **Jedes Attribut** der Relation muss einen **ATOMAREN Wertebereich** haben, und die **Relation muss frei von Wiederholungsgruppen sein**. 
2. Die **nullte Normalform ist erfüllt**. 

Atomar heißt, dass **zusammengesetzte, mengenwertige oder geschachtelte Wertebereiche** nicht erlaubt sind. In einer Relation, die sich in 1NF befindet, gibt es **kein Attribut, dessen Wertebereich in weitere (sinnvolle) Teilbereiche aufgespaltet werden kann**.

![RechnungPersonFirma](https://user-images.githubusercontent.com/47212214/192138987-3bfd954a-1861-4c08-9118-a4404ef8b139.png)

Ausgangsbasis der erfüllten nullten Normalform:
 
![6 ER Modell - NullteNormalform drawio](https://user-images.githubusercontent.com/47212214/192139313-3b73ef7c-22f9-41e7-8d99-51ca6792d3e8.png)

Folgende Anomalien ergeben sich: 

* Der NAME ist nicht eindeutig - Er besteht in unserem Beispiel aus Titel, Vorname und Nachnahme.
* Die ADRESSE ist nicht eindeutig - Sie besteht aus Strasse, Postleitzahl und Ort
* Im Feld NAMEN ergibt sich ein Widerspruch - Die Firma Mustermann GMBH ist keine Person.
(In unserem Falle lassen wir die Firma auch als Person gelten, da es einen Ansprechpartner geben muss.)

Alle anderen Attribute sind für unseren Zweck zufriedenstellend beschrieben und werden nicht verändert. 

Somit ergeben sich neue Attribute:

![7 ER Modell - ErsteNormalform drawio](https://user-images.githubusercontent.com/47212214/192140120-2632f45e-388c-44da-b4d3-ec2370802a84.png)

Bemerkung: Man könnte nun die Strasse nochmals in Strasse und Hausnummer unterteilen, jedoch interessiert lediglich die Postanschrift als Ganzes.
(Ich möchte anschließend nicht nach Hausnummern suchen, bzw. sortieren.)

**Die ERSTE NORMALFORM ist somit erfüllt.**

[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Nullte Normalform](Nullte-Normalform) | [Zweite Normalform](Zweite-Normalform)
