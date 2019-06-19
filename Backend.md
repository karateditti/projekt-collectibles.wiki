Das Backend besteht aus mehreren Smart Contracts und ist für die Datenverarbeitung und Bereitstellung für das Frontend verantwortlich. 


## Backend Anforderungen 
Ein großer Teil der Anforderungen fällt in den Bereich des Backends und wird hier genauer behandelt. 

Die hier behandelten Anforderungen wurden jeweils im Kapitel [Anforderungen ](https://github.com/karateditti/projekt-collectibles/wiki/Anforderungen#%C3%9Cbersicht-der-anforderungen) aufgestellt.

### Initiales generieren erster Fraktale
Die Methode `initialMint(uint amount)` in Eigentumsdefinition ist für das Erstellen der ersten Fraktale zuständig. 

### Rückgabe von bestimmten Fraktalen 
Um für das Frontend die unterschiedlichen Fraktale bereitzustellen bedarf es einer Möglichkeit um diese Fraktale und deren Parameter übergeben zu können.
`getFraktalFromId(uint id)` der Klasse [Eigentumsdefinition](https://github.com/karateditti/projekt-collectibles/wiki/Architektur) gibt bei Übergabe der entsprechenden ID das entsprechende Fraktal zurück. 
 
### Seltenheit von Fraktalen


###  
