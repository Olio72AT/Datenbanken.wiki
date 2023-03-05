## Datenmodelle: Was ist **Wohlgeformtheit**?

Wohlgeformtheit bezieht sich in Datenmodellen auf die Übereinstimmung eines Datensatzes mit den formalen Regeln oder Vorgaben, die für dessen Struktur definiert wurden. 

Wohlgeformte Daten erfüllen alle syntaktischen und semantischen Anforderungen, die in einem Datenmodell festgelegt sind.

## Datenmodelle: Was ist **Validität**?

Validität bezieht sich in Datenmodellen auf die Übereinstimmung eines Datensatzes mit den inhaltlichen Regeln oder Vorgaben, die für dessen Inhalt definiert wurden. 

Valide Daten sind korrekt und entsprechen den gültigen Geschäftsregeln und -bedingungen.

## Datenmodelle: Was ist **Konsistenz** und **Integrität**?

Konsistenz bezieht sich auf die Übereinstimmung von Daten innerhalb eines Systems oder einer Datenbank, insbesondere im Hinblick auf Regeln, Beziehungen und Abhängigkeiten, die im Datenmodell definiert wurden. Ein konsistenter Datensatz entspricht allen integritätsbezogenen Regeln und garantiert eine einheitliche Darstellung der Daten.

Integrität von Daten bezieht sich auf die Genauigkeit und Vollständigkeit der Daten sowie auf die Einhaltung von Regeln, die die Integrität der Daten garantieren sollen. 

Integrität von Daten sichert, dass keine inkonsistenten oder widersprüchlichen Informationen vorliegen und dass die Daten korrekt und aktuell sind.

## Was sind **Entities**,  **Attribute**, **Beziehungen**, **Kardinalitäten**?

Entities: In einer Datenbank bezieht sich das Wort "Entities" auf reale oder abstrakte Objekte, die in der Datenbank dargestellt werden. Zum Beispiel kann eine Entity eine Person, ein Produkt oder ein Unternehmen sein.

Attribute: Ein Attribut beschreibt ein Merkmal oder eine Eigenschaft einer Entity. Beispiele für Attribute einer Person könnten Name, Adresse und Alter sein.

Beziehungen: Beziehungen beschreiben, wie Entities miteinander verbunden sind. Zum Beispiel kann eine Beziehung zwischen einer Person und einem Unternehmen darstellen, dass die Person bei dem Unternehmen beschäftigt ist.

Kardinalitäten: Kardinalitäten beschreiben die Anzahl der Entities, die an einer Beziehung beteiligt sind. Zum Beispiel kann eine Kardinalität 1:n (eins zu n) besagen, dass eine Entity (z. B. eine Person) mit mehreren anderen Entities (z. B. Projekten) verbunden ist.

## Was ist **Generalisierung**, **Aggregation**?

Generalisierung: Generalisierung bezieht sich auf das Abstraktionsprinzip in der Datenmodellierung, bei dem ähnliche Entities zu einer höheren Ebene von Abstraktion zusammengefasst werden. Beispielsweise könnten spezifische Arten von Autos (z. B. Limousine, SUV, Cabrio) zu einer allgemeineren Entity "Auto" generalisiert werden.

Aggregation: Aggregation bezieht sich auf den Prozess, bei dem Daten aus mehreren Entities zu einer einzigen, zusammengefassten Entity zusammengeführt werden. Aggregation kann verwendet werden, um Informationen zu konsolidieren und zusammenzufassen, um bessere Entscheidungen zu treffen oder um Daten besser zu verstehen.

## Was sind **Relationenschemas**, **Domänen**, **Schlüssel**?

Relationenschemas: Ein Relationenschema beschreibt die Struktur einer Relation (auch Tabelle genannt) in einer relationalen Datenbank. Es definiert die Attribute einer Relation (Spalten) und deren Datentypen sowie die Beziehungen zwischen den Relationen.

Domänen: Eine Domäne ist eine Menge von möglichen Werten, die ein bestimmtes Attribut in einer Relation annehmen kann. Beispielsweise kann die Domäne für das Alter einer Person Zahlen von 0 bis 120 sein.

Schlüssel: Ein Schlüssel ist ein oder mehrere Attribute einer Relation, die eindeutig jede Entity in der Relation identifizieren. Es gibt verschiedene Arten von Schlüsseln, wie z.B. Primärschlüssel, Fremdschlüssel und Kandidatenschlüssel. 

Primärschlüssel ist der Hauptschlüssel einer Relation und dient zur eindeutigen Identifizierung von Entities. 

Fremdschlüssel bezieht sich auf einen Schlüssel einer anderen Relation, der in der aktuellen Relation verwendet wird, um Beziehungen herzustellen. 

Kandidatenschlüssel ist ein Attribut oder eine Kombination von Attributen, die als Primärschlüssel verwendet werden können.

## Was sind **NULL-Werte**, **Transformationsregeln**?

NULL-Werte: Ein NULL-Wert in einer Datenbank steht für den Fall, dass ein bestimmter Wert für ein Attribut fehlt oder nicht bekannt ist. In relationalen Datenbanken kann ein NULL-Wert verwendet werden, um unvollständige oder fehlende Daten zu kennzeichnen.

Transformationsregeln: Transformationsregeln sind Regeln, die verwendet werden, um Daten aus einer Quelle in ein Zielformat zu transformieren. Diese Regeln beschreiben, wie die Daten aus der Quelle in das Zielformat übertragen werden, einschließlich der Anwendung von Berechnungen, der Umwandlung von Datentypen und der Konvertierung von Daten in ein anderes Format. Transformationsregeln können verwendet werden, um Daten in ein bestimmtes Format für Analyse- oder Reportingzwecke zu bringen oder um Daten für eine Integration mit einer anderen Datenquelle vorzubereiten.