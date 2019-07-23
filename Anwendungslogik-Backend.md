Das Backend setzt sich aus mehreren Smart Contracts zusammen die unterschiedliche Funktionen übernehmen: 

![Architektur_Backend](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Architektur_Backend.JPG)

| Name | Beschreibung |
| ------------- | ------------- |
|FullContract|Dient als Schnittstelle für das Frontend. Während dem Entwicklungsprozess konnten hierdurch flexibel Smart Contracts hinzugefügt und entfernt werden.|
|Interaktion|Methoden für die Interaktion zwischen Benutzern (z.B. zur Kombination freigeben). |
|Generierung|Funktionalitäten zur Kombination von zwei Fraktalen, um hieraus ein neues Fraktal zu erzeugen.|
|Eigentumsdefinition|Zuordnung von Fraktalen und Nutzern.  |
|ERC721 (Interface)|Stellt Hauptmethoden des ERC721 zur Verfügung (bspw. balanceOf). Diese können dann genutzt oder in Eigentumsdefinition neu definiert werden.|
|Erscheinungsform|Beschreibt die Erscheinungsform eines Fraktals. |
|Hilfsmethoden|Beinhaltet Hilfsmethoden wie bspw. Methoden zum Zerteilen von Strings.|
|RandomNumber|Ermöglicht die Nutzung eines Oracles zur Generierung einer Zufallszahl, mittels der Random.org API (Beschrieben in [Zufallszahl]( https://github.com/karateditti/projekt-collectibles/wiki/Zufallszahl)).|
|OraclizeAPI (Interface)|API für das Ansprechen von Random.org ([Zufallszahl]( https://github.com/karateditti/projekt-collectibles/wiki/Zufallszahl)). |
|Zugangsbeschränkung|Beschränkung von Funktionalitäten auf ausgewählte Accounts (Verwaltende Einheit).|

Das [Frontend](https://github.com/karateditti/projekt-collectibles/wiki/Anwendungslogik-Frontend) wird in einem anderen Kapitel genauer behandelt.


### MetaMask 
[MetaMask](https://metamask.io/) wird in diesem Projekt einerseits als **Bridge** und andererseits als **Wallet** verwendet.

Als **Bridge** erlaub MetaMask, Dapps in herkömmlichen Browsern zu nutzen ohne dass eine "full node" betrieben werden muss. Full Nodes sind verantwortlich für das Verifizieren und Vermitteln von Transaktionen und Blocks. Sie laden jede Transaktion (damit auch jeden Block) und werden bspw. von Minern betrieben.


Als **Wallet** hat MetaMask die Aufgabe (public und/oder private) Keys zu verwalten. Zusätzlich dient MetaMask der Signierung (Bestätigung) einzelner Transaktionen.
Das tatsächliche Guthaben eines Nutzers wird nicht auf der Wallet gespeichert sondern berechnet sich durch die auf der Blockchain abgespeicherten Transaktionen.  

<p align="right">
<a href="https://github.com/karateditti/projekt-collectibles/wiki/Anwendungslogik-Frontend">Nächste Seite</a>
</p>


