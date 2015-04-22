## Wo befinden sich die Daten zur Objekterkennung?
In der Datenbank als Link zu einer Datei in der Datenbank.

## Wie wird der Zusammenhang von Objekten für bestimmte Aktionen gespeichert?
Beispiel: "Bring mir ein Glas Milch." Welches Glas ist für Milch geeignet?

* Abstrakte Klassen: Objekt "Saftglas Leonardo Salute" IS_A Glas für Milch IS_A Glas für Flüssigkeiten IS_A Behälter
* Property Concept suitable_for mit den Property Instances Milch, Saft, Softdrink
* Relation suitable_for zwischen Objekt(klassen), z.B. "Saftglas Leonardo Salute" suitable_for "Milk"

## Inventarisierung von Gegenständen
Nur rudimentär mit Wahrscheinlichkeiten: Objekt-Instanzen einer Wohnung zuordnen mit Relation amount_estimate mit dem Attribut quantity. Beispiel: K-Klassik Vollmilch 1L --amount_estimate: 2--> Wohnung Herr Huber

## Unterschied zwischen Ort zum Stehen und Ort zum Stellen
Es gibt nur Place Instances, an die der Roboter fahren kann. Orte zum Stellen findet er durch seine Sensoren.  
Alternative: Über eine Etage wird ein Raster-Netz von Orten gezogen.

## Wie sind die Koordinaten gespeichert?
Es gibt derzeit nur ein 2D-Modell. Die Höhe wird durch Sensoren erkannt.

Problem Regal: Regalboden IS_PART_OF Regal.
## Simulation von Robotern
V-Rep: http://www.coppeliarobotics.com/

## Alternative Projekte für Weltmodell von Robotern
KnowRob: Objekterkenung http://www.knowrob.org/  
RoboEarth: Wissensbasis für Roboter; Roboter helfen Robotern: http://roboearth.org/