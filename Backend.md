
## Backend Anforderungen 
Ein großer Teil der Anforderungen fällt in den Bereich des Backends und wird hier genauer behandelt. Es besteht aus mehreren Smart Contracts und ist für die Datenverarbeitung und Bereitstellung für das Frontend verantwortlich (siehe [Architektur](https://github.com/karateditti/projekt-collectibles/wiki/Architektur))

Die hier behandelten Anforderungen wurden jeweils im Kapitel [Anforderungen ](https://github.com/karateditti/projekt-collectibles/wiki/Anforderungen#%C3%9Cbersicht-der-anforderungen) aufgestellt.


### Struktur der Fraktale  
[Fraktale](https://github.com/karateditti/projekt-collectibles/wiki/Fraktale) setzen sich aus unterschiedlichen Variablen zusammen. Sie werden genutzt um Einzigartigkeit, Kombinierbarkeit und letztendlich auch die Erscheinung zu bestimmen. Durch [Struct Types](https://solidity.readthedocs.io/en/v0.5.3/structure-of-a-contract.html#struct-types) werden entsprechende Variablen gruppiert.
Definiert in: Erscheinungsform `struct Fraktal{}`, `struct FraktalErscheinung{}` und `struct Farbe{}`. Referenzierend in dieser Reihenfolge: 

<p align="center">
  <img src="https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Fraktal_strukt.jpg" />
</p>

`struct Fraktal{}`: Birgt Informationen über das Interagieren mit Fraktalen (z.B. ob zum Kombinieren freigegeben) und die Historie eines Fraktals (Vorgänger, Generation) <br>
`struct FraktalErscheinung{}`: Graphische Eigenschaften wie Winkel, Spiegelung, die notwendig sind um grundsätzliche Form des Fraktals zeichnen zu können. <br>
`struct Farbe{}`: Gibt die Farbe mittels RGB Integers an. 


### Generierung von Fraktale
Die Methode `initialMint(uint amount)` in Eigentumsdefinition ist für das Erstellen der ersten Fraktale zuständig. 

Findet in der entgegengesetzten Reihenfolge der Referenzieren statt (siehe [Struktur der Fraktale](https://github.com/karateditti/projekt-collectibles/wiki/Backend/struktur-der-fraktale) (1. Farbe, 2. FraktalErscheinung, 3. Fraktal). Verwendung in Eigentumsdefinition `initialmint(uint amount)`

  `Farbe memory farbe = Farbe(…);`	

  `FraktalErscheinung memory erscheinung = FraktalErscheinung(…,farbe,…);`

  `Fraktal memory _fraktal = Fraktal(erscheinung,…);`


Im Anschluss wird durch `push` das Fraktal an den bestehenden Array angehängt (Rückgabewert ist die neue Länge)

Danach ('mint') wird die Token ID dem Besitzer zugewiesen und übergeben.

### Rückgabe von bestimmten Fraktalen 
Um für das Frontend die unterschiedlichen Fraktale bereitzustellen bedarf es einer Möglichkeit um diese Fraktale und deren Parameter übergeben zu können.
`getFraktaleFromUser(address add)`(Eigentumsdefinition)  gibt einen Array zurück, welcher alle Frakal-IDs zurückgibt, die einem bestimmten Nutzer zugewiesen werden können.
`getFraktalFromId(uint id)` der Klasse [Erscheinungsform](https://github.com/karateditti/projekt-collectibles/wiki/Architektur) gibt bei Übergabe der entsprechenden ID das entsprechende Fraktal in Form eines Integer Arrays zurück. 

 
### Seltenheit von Fraktalen
Die Seltenheit von Fraktalen ist durch 'uint raritaet;' in der Struktur des Fraktals festgelegt. 

###  Kombination von Fraktalen

### Tausch von Fraktalen

###  Sicherung von Smart-Contract Methoden
Bestimmte Methoden müssen im Zugang reguliert werden, um somit Sicherheitsrisiken zu vermeiden (bspw. sodass Gütermenge nicht manipuliert wird.)
