In diesem Kapitel werden noch zu bearbetende Probleme oder mögliche Risiken aufgeführt. 

| Nr. | Beschreibung |  Front-/Backend |
| ------------- | ------------- | ------------- |
|1. | Canvase | Frontend| 


### Synchronisationsproblem
Im Frontend werden Fraktale und deren Eigenschaften mittels Abruf einzelner Funktionen (Smart Contract) ermittelt und anschließend gezeichnet. Parameter, welche beim Abruf übergeben werden beschreiben hierbei Eigenschaften wie bspw. die Farbe oder Form eines Fraktals. Da diese im Frontend als Klartext verarbeitet (Off-Chain) werden besteht die Möglichkeit einzelne Werte zu manipulieren und somit die Erscheinungsform eines bestimmten Fraktals zu verändern. Das ermöglicht unteranderem, dass Fraktale (identifizierbar durch ID), die anderen Nutzern zugeschrieben werden, optisch replizierbar sind. Nichts desto trotz ist die Besitzzuordnung der Fraktale klar festgelegt und wird nur über die definierten Methoden der Smart Contracts editiert. D.h. die Manipulation des Frontend würde keine Auswirkungen auf die tatsächlichen Güter (und ihre Besitzzuordnung) haben.

Für eine robustere Visualisierung könnte beim Abruf der Parameter, diese in verschlüsselter Form übergeben werden. Ziel müsste hierbei sein, dass zu keinem Zeitpunkt die Parameter für das Zeichnen eines Fraktals offen liegen (Klartext) und manipuliert werden können. 

### HTML Canvas Element
