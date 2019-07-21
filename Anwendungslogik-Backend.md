Das Backend setzt sich aus mehreren Smart Contracts zusammen die unterschiedliche Funktionen übernehmen: 

![Architektur_Backend](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Architektur_Backend.JPG)

o	FullContract: Dient als Schnittstelle für das Frontend. Während dem Entwicklungsprozess konnten hierdurch flexibel Smart Contracts hinzugefügt und entfernt werden. 

o	Hilfsmethoden: Beinhaltet Hilfsmethoden wie bspw. Methoden zum Zerteilen von Strings

o	RandomNumber: Ermöglicht die Nutzung eines Oracles zur Generierung einer Zufallszahl, mittels der Random.org API. (Beschrieben in [Zufallszahl]( https://github.com/karateditti/projekt-collectibles/wiki/Zufallszahl)

o	Eigentumsdefinition: Zuordnung von Fraktalen und Nutzern.  

o	Erscheinungsform: Beschreibt die Erscheinungsform eines Fraktals. 

o	Generierung: Funktionalitäten zur Kombination von zwei Fraktalen, um hieraus ein neues Fraktal zu erzeugen. 

o	Interaktion: Methoden für die Interaktion zwischen Benutzern (z.B. zur Kombination freigeben). 

o	Zugangsbeschränkung: Beschränkung von Funktionalitäten auf ausgewählte Accounts (Verwaltende Einheit)

Das [Frontend](https://github.com/karateditti/projekt-collectibles/wiki/Anwendungslogik-Frontend) wird in einem anderen Kapitel genauer behandelt.


### MetaMask 
[MetaMask](https://metamask.io/) wird in diesem Projekt einerseits als **Bridge** und andererseits als **Wallet** verwendet.

Als **Bridge** erlaub MetaMask, Dapps in herkömmlichen Browsern zu nutzen ohne, dass eine "full node" betrieben werden muss. 

Als **Wallet** (in Programmform) hat MetaMask die Aufgabe (public und/oder private) Keys zu verwalten. Zusätzlich dient MetaMask zur Signierung (Bestätigung) einzelner Transaktionen.
Das Tatsächliche Guthaben eines Keys wird nicht auf der Wallet gespeichert sonder ergibt sich dur die auf der Blockchain abgespeicherten Transaktionen.  

<p align="right">
<a href="https://github.com/karateditti/projekt-collectibles/wiki/Anwendungslogik-Frontend">Nächste Seite</a>
</p>


