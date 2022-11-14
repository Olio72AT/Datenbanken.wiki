Wenn eine Ausgabe über mehrere Entitäten erfolgen soll, benötigt man JOINS. 

![14 Select JOINS drawio (2)](https://user-images.githubusercontent.com/47212214/201786894-1045399b-f2ce-4ab6-ae21-cc8687592b8b.png)


1. Es muss zumindest 1 Attribut in beiden (oder mehreren) Entitäten geben, dass sich vergleichen lässt. 
2. Wir unterscheiden danach zwischen folgenden JOIN Typen: 


***

### INNER JOIN - Es werden nur die Daten berücksichtigt, welche beide Entitäten gemeinsam haben. 

![15 Select Inner Join drawio (1)](https://user-images.githubusercontent.com/47212214/201786783-41715742-6d2b-4351-85d6-c29fa854c86c.png)

**SELECT * FROM A INNER JOIN B ON A.ID = B.ID;**

***


### LEFT JOIN - Es werden nur die Daten berücksichtigt, welche beide Entitäten gemeinsam haben und **alle Daten** von ENTITÄT A

![16 Select Left Join drawio](https://user-images.githubusercontent.com/47212214/201787803-63a23e1d-fa26-4d64-9764-38d24f5748a1.png)

**SELECT * FROM A LEFT JOIN B ON A.ID = B.ID;**


***

### RIGHT JOIN - Es werden nur die Daten berücksichtigt, welche beide Entitäten gemeinsam haben und **alle Daten** von ENTITÄT B

**SELECT * FROM A RIGHT JOIN B ON A.ID = B.ID;**


![17 Select Right Join drawio](https://user-images.githubusercontent.com/47212214/201788218-b4d8b034-1c13-422b-b05a-ab2a6eb634f6.png)
