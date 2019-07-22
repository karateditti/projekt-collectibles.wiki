Für die initiale Erzeugung und Kombination von Fraktalen werden Zufallszahlen benötigt um einzelne Abläufe (bspw. die Erscheinungsform von Fraktalen) unvorhersehbar zu machen. Beispielsweise wird bei der initialen Ausschüttung der Fraktale eine Reihe an Zufallszahlen benötigt um Eigenschaften wie Farbe, Winkel etc. zu bestimmen. Allerdings besitzt Ethereum keine eigene Funktion zur Generierung von Zufallszahlen, da durch die Nutzung einzelner Nodes (deterministisch,denzentral) keine Funktionen wie Zeitstempel zur Verfügung stehen. In der Entwicklung des Projekts wurden zwei mögliche Optionen zur Erzeugung von Zufallszahlen genutzt: 

### Hashwert vorheriger Blocks 
Bei der ersten Option wurde der Hashwert des zuvor generierten Blocks dafür genutzt um einen Wert zu erhalten mit dem man diese Merkmale definieren kann. 

Wenn initial mehrere Fraktale erzeugt werden, ist es notwendig unterschiedliche Zufallszahlen zu erhalten um keine identischen Fraktale zu erzeugen. Existiert allerding nur ein Block, kann auch nur ein Hashwert genutzt werden, was zu identischen Fraktalen führen würde. Über mehrere Hashwerte von vorangegangene  Blöcke könnte dieses Problem behoben werden. Jedoch würde das eine gewisse mindestlänge von der aktuellen Kette voraussetzen was bedeutet, dass anfänglich nicht genügend Blöcke für das Erzeugen erster Fraktale existieren würden.  


### Oracle und [Random.org](https://www.random.org/) API:
Oracles bieten die Möglichkeit, außerhalb der Blockchain, auf Informationen aus der realen Welt zuzugreifen. Web Services können hierüber genutzt werden um bestimmte Informationen zu erhalten. So auch [Random.org](https://www.random.org/), ein Webservice der einen „random number generator“ (RNG) nutzt um Zufallszahlen (basierend auf atmosphärische Rauschen) zu generieren und auszugeben. 

Die [Random.org](https://www.random.org/) API kann unterschiedliche aufgerufen werden. Zum einen ist es möglich, mehrere Zufallsvariablen mittels JSON zu erhalten, zum anderen lassen sich durch  API Aufrufe auch einzelne Werte ausgeben. 
 
Herausforderungen der einzelnen Methoden: 
*	Das Format JSON, welches mehrere Zufallszahlen in **einem Call** übermitteln lässt, kann von Solidity nicht direkt verarbeitet werden und führt dazu, dass der Wert in einen String zu umgewandelt (Parsen) werden muss. Dieses Parsen benötigen einige Operationen, welche somit auch zu einem hohen Gasverbrauch führen.
*	Die zweite Option ist das **Aufrufen einzelner Werte**, welche direkt verarbeitet werden können. Allerdings würde das bedeuten, dass für jede Zahl ein API Aufruf gemacht werden müsste, was eine lange Wartezeit mit sich bringen würde. Das Abrufen der Random.org API ist seitens Random.org limitiert (1000 Anfragen pro Tag, 10 Anfragen pro Sekunde)  was bedeutet, dass bei steigendem Bedarf von Zufallszahlen (bspw. durch Kombinationen von Fraktalen) die Anzahl an Anfragen nicht ausreichen würden. 


**Fazit:**
Beide Optionen bieten die Möglichkeit an Zufallszahlen zu gelangen, welche für unterschiedliche Schritte (bspw.  initiale Erzeugung und Kombination von Fraktalen) in diesem Projekt notwendig sind. Allerdings besteht durch die erläuterten Nachteile aktuell noch keine optimale Lösung für das Generieren von Zufallszahlen. 
