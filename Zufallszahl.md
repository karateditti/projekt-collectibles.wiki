Für die initiale Erzeugung und Kombination von Fraktalen werden Zufallszahlen benötigt um einzelne Abläufe und Schritte unvorhersehbar zu machen. Beispielsweiße wird bei der initialen Ausschüttung der Fraktale ein Set an Zufallszahlen benötigt um Eigenschaften wie Farbe, Winkel etc. nicht vorhersehbar zu bestimmen. Allerdings besitzt Ethereum besitzt keine eigene Funktion zur Generierung von Zufallszahlen. In der Entwicklung des Projekts wurden zwei mögliche Optionen zur Erzeugung von Zufallszahlen genutzt: 

### Hashwert vorheriger Blocks 
Bei der ersten Option wurde der Hashwert des zuvor erstellen Blocks dafür genutzt um einen Wert zu erhalten mit dem man diese Merkmale ableiten kann. Dabei wurden zwei Schwierigkeiten festgestellt: 

* 	Wenn initial mehere Fraktale erzeug werden, ist es notwendig mehrere unterschiedliche Zufallszahlen zu erhalten um keine identischen Fraktale zu erzeugen. Existiert allerding nur ein Block kann auch nur ein Hashwert genutzt werden was zu identischen Fraktalen führen würde 
*	Über mehrere vorangegangene Blöcke könnte dieses Problem behoben werden. Jedoch würde das eine gewisse mindestlänge von der aktuellen Chain voraussetzen was bedeutet, dass anfänglich nicht genügend Blocks für das Erzeugen erster Fraktale existieren würden.  


### Oracle und [Random.org](https://www.random.org/) API:
Oracles bieten die Möglichkeit auf Informationen, außerhalb des Smart-Contracts zuzugreifen. Web Services wie Random.org können hierüber genutzt werden um bestimmt Informationen zu erhalten. So auch [Random.org](https://www.random.org/), ein Webservice der einen „random number generator“ (RNG) nutzt um Zufallszahlen (basierend auf atmosphärische Geräusche)  zu generieren und auszugeben. 

Bei dieser Methode wurden ebenfalls Nachteile festgestellt: 
*	Beim Aufruf von [Random.org](https://www.random.org/) wird der Rückgabewert im JSON Format zurückgegeben. Dieses Format kann von Solidity nicht direkt verarbeitet werden und führt dazu, dass der Wert in einen String zu umgewandelt (Parsen) werden muss. Dieses Parsen benötigen in der Praxis einige Operationen, welche somit auch zu einem hohen Gasverbrauch führen.
Eine andere Option stellt das Aufrufen einzelner Werte, welche direkt verarbeitet werden können. Allerdings würde das bedeuten, dass für jede Zahl ein API Aufruf gemacht werden müsste, was eine lange Wartezeit mit sich bringen würde. 
*	Das Abrufen der Random.org API ist seitens Random.org limitiert(1000 Anfragen pro Tag, 10 Anfragen pro Sekunde)  was bedeutet, dass bei größeren Nutzerzahlen die Anzahl an Anfragen nicht ausreichen würden. 

**Fazit:**
Beide Optionen bieten die Möglichkeit an (Zufalls-)Zahlen zu gelangen, welche für die Generierung von Fraktalen geeignet sind. Allerdings besteht durch die erläuterten Nachteile aktuell noch keine optimale Lösung für das Generieren von Zufallszahlen. Beide beschriebenen Methoden wurden umgesetzt und bieten unterschiedliche Vor- und Nachteile. 
