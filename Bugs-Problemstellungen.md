In diesem Kapitel werden noch zu bearbeitende Probleme oder mögliche Risiken aufgeführt. 


### "Synchronisationsproblem"
Im Frontend werden Fraktale und deren Eigenschaften mittels Abruf einzelner Funktionen (Smart Contract) ermittelt und anschließend gezeichnet. Parameter, welche beim Abruf übergeben werden beschreiben hierbei Eigenschaften wie beispielsweise die Farbe oder Form eines Fraktals. Da diese im Frontend als Klartext verarbeitet (Off-Chain) werden besteht die Möglichkeit einzelne Werte zu manipulieren und somit die Erscheinungsform eines bestimmten Fraktals zu verändern. Das ermöglicht unter anderem, dass Fraktale (identifizierbar durch ID), die anderen Nutzern zugeschrieben werden, optisch replizierbar sind. Da die Visualisierung der Fraktale durch den Client (Off-Chain) stattfindet, kann eine Manipulation in diesem Kontext nicht ausgeschlossen werden. Die Besitzzuordnung sowie Eigenschaften der Fraktale im Smart Contract sind davon nicht betroffen und manipulationsgeschützt.

Für eine manipulationsgeschütze Visualisierung könnten beim Abruf der Parameter diese in verschlüsselter Form übergeben werden. Ziel müsste hierbei sein, dass zu keinem Zeitpunkt die Parameter für das Zeichnen eines Fraktals offen liegen (Klartext) und manipuliert werden können. 

### HTML Canvas Element

HTML5 bietet mit dem [Canvas-Element](https://www.w3schools.com/html/html5_canvas.asp) die Möglichkeit, mittels JavaScript innerhalb von Webseiten Grafiken zu zeichnen. Dieses Element wird im Projekt genutzt, um Fraktale auf Basis der Parameter ([Parameter der Fraktale](https://github.com/karateditti/projekt-collectibles/wiki/Digitales-Gut)) zu visualisieren. Während der Entwicklung wurden Einschränkungen dieser Form der Visualisierung festgestellt:

* Die umgesetzte Implementierung ist rechenintensiv, wodurch die Ladezeit der Website proportional zur Anzahl der dargestellten Fraktale ansteigt. Hiervon betroffen sind insbesondere leistungsschwächere Endgeräte wie Smartphones.

* Ein identisches Fraktal (Eigenschaften wie Winkel, Farbe etc.) wird im Canvas Element teilweise unterschiedlich dargestellt. Dies tritt verstärkt auf, sofern viele gleichzeitig dargestellt werden oder die Fraktale eine hohe Anzahl Iterationen aufweisen. Die Parameterkonfiguration eines Fraktals sollte entsprechend zu einer stabilen Visualisierung führen, die unabhängig von externen Faktoren ist.

Eine mögliche Lösung ist im Kapitel [Ideensammlung ](https://github.com/karateditti/projekt-collectibles/wiki/Ideensammlung#caching-von-gerenderten-fraktalen) festgehalten. 


### Zufallszahl: Parsen oder mehrfache API-Aufrufe
Wie im Kapitel [Zufallszahl](https://github.com/karateditti/projekt-collectibles/wiki/Zufallszahl) beschrieben, ist die Nutzung der API von Random.org mit zwei Herausforderungen verbunden: 
1.	Einzelne API-Aufrufe, mit JSON Rückgabewerte benötigt eine Aufwendige bearbeitung (Parse) um ein verwendbaren Datentyp zu erhalten. Dieses Parsen führt zu vielen Operationen, was zu hohen Gaskosten für einen API Abruf führt. 
2.	Als Alternative stellt sich der Aufruf der API mit den einzelnen, bereits verwendbaren Rückgabewerten dar. Allerdings würde das zu einer Vielzahl an Aufrufen führen was sich als Problem darstellt, da Random.org die Anzahl an Anfragen limitiert (1000 Anfragen pro Tag,  10 Anfragen pro Sekunde). 


