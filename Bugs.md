In diesem Kapitel werden noch zu bearbetende Probleme oder mögliche Risiken aufgeführt. 


### Synchronisationsproblem
Im Frontend werden Fraktale und deren Eigenschaften mittels Abruf einzelner Funktionen (Smart Contract) ermittelt und anschließend gezeichnet. Parameter, welche beim Abruf übergeben werden beschreiben hierbei Eigenschaften wie bspw. die Farbe oder Form eines Fraktals. Da diese im Frontend als Klartext verarbeitet (Off-Chain) werden besteht die Möglichkeit einzelne Werte zu manipulieren und somit die Erscheinungsform eines bestimmten Fraktals zu verändern. Das ermöglicht unteranderem, dass Fraktale (identifizierbar durch ID), die anderen Nutzern zugeschrieben werden, optisch replizierbar sind. Nichts desto trotz ist die Besitzzuordnung der Fraktale klar festgelegt und wird nur über die definierten Methoden der Smart Contracts editiert. D.h. die Manipulation des Frontend würde keine Auswirkungen auf die tatsächlichen Güter (und ihre Besitzzuordnung) haben.

Für eine robustere Visualisierung könnte beim Abruf der Parameter, diese in verschlüsselter Form übergeben werden. Ziel müsste hierbei sein, dass zu keinem Zeitpunkt die Parameter für das Zeichnen eines Fraktals offen liegen (Klartext) und manipuliert werden können. 

### HTML Canvas Element

HTML5 bietet mit Canvas die Möglichkeit auf Webseiten Grafiken zeichnen zu lassen. Dieses Element wird im Projekt genutzt, um die Fraktale anzeigen zu lassen. Beim Testen der Oberfläche konnte jedoch festgestellt werden, dass durch das Canvas Element zwei Problemstellungen entstehen:
1.	Trotz identischer Fraktale (Eigenschaften wie Winkel, Farbe etc.) werden diese (durch Canvas-Element) unterschiedlich dargestellt. Aufgrund der Einzigartigkeit, welche durch alle ID etc. gegeben ist, sollte das nicht der Fall sein. Der Nutzer entscheidet durch die Erscheinung eines Fraktals ob er dieses kombiniert (frei gibt etc.) und sollte daher das Fraktal konstant richtig angezeigt bekommen. 

2.	Die Geschwindigkeit/Performance des Canvas ist bei vielen und besonders bei aufwendigen Fraktalen zu niedrig um diese auf der Oberfläche schnell genug zeichnen zu können. Gerade die Tiefe hat sich als kritischer Faktor, für die Überlastung des Canvas herausgestellt.
 
Eine mögliche Lösung ist im Kapitel [Ideensammlung ](https://github.com/karateditti/projekt-collectibles/wiki/Ideensammlung#caching-von-gerenderten-fraktalen) festgehalten. 

