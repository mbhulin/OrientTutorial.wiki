## Wo befinden sich die Daten zur Objekterkennung?

In der Datenbank als Link zu einer Datei in der Datenbank.

## Wie wird der Zusammenhang von Objekten für bestimmte Aktionen gespeichert?
Beispiel: "Bring mir ein Glas Milch." Welches Glas ist für Milch geeignet?

* Abstrakte Klassen: Objekt "Saftglas Leonardo Salute" IS_A Glas für Milch IS_A Glas für Flüssigkeiten IS_A Behälter
* Property Concept suitable_for mit den Property Instances Milch, Saft, Softdrink
* Relation suitable_for zwischen Objekt(klassen), z.B. "Saftglas Leonardo Salute" suitable_for "Milk"

## Inventarisierung von Gegenständen
Nur rudimentär mit Wahrscheinlichkeiten: Objekt-Instanzen einer Wohnung zuordnen.