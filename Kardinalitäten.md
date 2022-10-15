[Zurück zu Home](../wiki/)  | [[Entity Relationship Modell]]



## 1:1
Hier wird der [Primärschlüssel](https://de.wikipedia.org/wiki/Prim%C3%A4rschl%C3%BCssel) einer der beiden Tabellen als [Fremdschlüssel](https://de.wikipedia.org/wiki/Fremdschl%C3%BCssel) der anderen Tabelle in eine zusätzliche Spalte aufgenommen. Bei welcher der Tabellen das geschieht, ist technisch irrelevant. Praktisch versucht man die reale Abhängigkeit darzustellen, indem man den **Primärschlüssel der Haupttabelle** in eine **zusätzliche Spalte der Detail-Tabelle** aufnimmt. Zusätzlich muss sichergestellt werden, dass die Werte in der Spalte mit dem Fremdschlüssel nur einmal vorkommen (z. B. durch [Trigger](https://de.wikipedia.org/wiki/Datenbanktrigger), UNIQUE-[Constraints](https://de.wikipedia.org/wiki/Constraint) o. ä.).

## 1:n
Die Detail-Tabelle erhält eine zusätzliche Spalte, die als **Fremdschlüssel den Primärschlüssel der Haupttabelle** aufnimmt. Bei einer 1:n-Beziehung nennt man die Entität, die mehrere „Instanzen“ haben kann, also jene der n-Seite 'Mehrwertige Entität'.

## n:m
n:m-Beziehungen können in den meisten [relationalen Datenbanken](https://de.wikipedia.org/wiki/Relationale_Datenbank) **nicht direkt umgesetzt werden**. Zur **Realisierung wird eine zusätzliche Tabelle erstellt, welche als Hilfstabelle bezeichnet wird**. Diese **Hilfstabelle enthält die Primärschlüssel beider Tabellen als Fremdschlüssel**. Die n:m-Beziehung wird also durch die Hilfstabelle aufgelöst, man erhält eine weitere Datenbanktabelle, die in Folge zwei unmittelbar in Relation zueinander stehende 1:n-Beziehungen realisiert.

Oft werden für die Bezeichnung der die n:m-Beziehung realisierenden Tabelle die Bezeichnungen der beiden daran beteiligten Tabellen verwendet; bei den Tabellen _„Student“ und „Professor“_ könnte so die zusätzliche Tabelle _„StudentProfessor“_ heißen.

Gehören zur n:m-Beziehung weitere Attribute, so wird häufig bereits im ER-Modell ein eigener Entitätstyp gebildet, womit zwei getrennte 1:n-Beziehungen entstehen. Beispiel: Hotel ist reserviert für Person; neuer Entitätstyp 'Reservierung' – mit n:1-Beziehungen zu Person und Hotel und weiteren Attributen wie Reservierungszeitraum, Reservierungsstatus etc.

## 0:m
Es kann vorkommen, dass **Werte-Beziehungen aktuell keine inhaltliche Verbindung aufweisen**. (Vater XY hat keinen Sohn) Dann kann eine semantische Verbindung entstehen, muss es aber laut Datenmodellierung nicht. 




![2 Relationen ER Modell drawio](https://user-images.githubusercontent.com/47212214/192133852-618335cd-385b-41c9-8de5-e38460f4267c.png)

## Übungszettel Kardinalitäten

[13 Kardinalitäten.drawio.pdf](https://github.com/Olio72AT/Datenbanken/files/9793254/13.Kardinalitaten.drawio.pdf)


[Weiterführende Literatur](https://de.wikipedia.org/wiki/Kardinalit%C3%A4t_(Datenbankmodellierung))
