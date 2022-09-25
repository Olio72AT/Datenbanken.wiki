[Zurück - Konzeptioneller Datenbankentwurf](Datenbankentwurf#konzeptioneller-datenbankentwurf) | [Zweite Normalform](Zweite-Normalform)

### GRUNDREGEL
1. **Jedes Attribut** der Relation muss einen **ATOMAREN Wertebereich** haben, und die **Relation muss frei von Wiederholungsgruppen sein**. 
2. Die **nullte Normalform ist erfüllt**. 

Atomar heißt, dass **zusammengesetzte, mengenwertige oder geschachtelte Wertebereiche** nicht erlaubt sind. In einer Relation, die sich in 1NF befindet, gibt es **kein Attribut, dessen Wertebereich in weitere (sinnvolle) Teilbereiche aufgespaltet werden kann**.

![RechnungPersonFirma](https://user-images.githubusercontent.com/47212214/192138987-3bfd954a-1861-4c08-9118-a4404ef8b139.png)

Ausgangsbasis der erfüllten nullten Normalform:
 
![6 ER Modell - NullteNormalform drawio](https://user-images.githubusercontent.com/47212214/192139313-3b73ef7c-22f9-41e7-8d99-51ca6792d3e8.png)
