Die [Truffle Suite](https://www.trufflesuite.com/) besteht im Wesentlichen aus drei Komponenten: 

* [Truffle](https://github.com/karateditti/projekt-collectibles/wiki/Truffle)
* [Ganache](https://github.com/karateditti/projekt-collectibles/wiki/Drizzle)
* [Drizzle](https://github.com/karateditti/projekt-collectibles/wiki/Ganache)

Durch diese drei Werkzeuge lassen sich Dapps entwickeln, testen, anwenden und editieren. 
In diesem Kapitel werden die Werkzeuge im Kontext dieses Projekts erläutert. Zusätzlich wird im weiterfolgenden Kapitel [React](https://github.com/karateditti/projekt-collectibles/wiki/React-Native), im Zusammenhang mit drizzle erklärt. 




## Truffle

<img src="https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Truffle_logo.JPG" alt="Truffle"  align="right"> 

[Truffle](https://github.com/trufflesuite/truffle) stellt ein Entwicklungsumfeld für Ethereum Smart Contracts dar. Mittels Truffle können Smart Contracts kompiliert migriert werden. Hierdurch können entwickelte Smart Contracts auf öffentliche oder private Netzwerke angewendet werden. Zusätzlich bringt Truffle eine Projektstruktur mit sich, welche das Schreiben des ersten Smart Contracts erleichtert (Verzeichnisse, Strukturen, Config-Dateien). 

Gerade das Testen von Smart Contracts ist eine zentrale Eigenschaft einer Entwicklungsumgebung. Durch in JavaScript oder Solidity geschriebene Testdateien können dazu genutzt werden automatisiert Testfälle zu definieren und so das entwickeln erleichtern.

Durch eine der umfänglichsten Dokumentationen für Smart Contracts und weniger Alternativen wurde für dieses Projekt Truffle gewählt. 

## Ganache
<img src="https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/ganache_logo.JPG" alt="Ganache"  align="right">


[Ganache](https://github.com/trufflesuite/ganache) ermöglicht die Instanziierung einer privaten Ethereum Blockchain auf einem ausgewählten Netzwerk. Diese private Blockchain erlaubt es Smart Contracts, wie auf einem öffentlichen Netzwerk zu migrieren, und einzelne Funktionen anzuwenden. 

In Kombination mit Truffle bietet Ganache, die für das Projekt passende Testumgebung.
Zu Beachten ist jedoch: Ganache imitiert keine Miner, bspw. wird hierdurch die Block-Height nicht durch Mining beeinflusst.
. 






## Drizzle

<img src="https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/drizzle_logo.JPG" alt="Drizzle"  align="right">


[Drizzle](https://github.com/trufflesuite/drizzle) stellt eine Bibliothek (Framework)  dar, welche dazu dient (Ethereum) dapp Frontends zu entwickeln. Als npm-Package stellt es eines der wenigen Frontendframeworks für Dapps dar. 
Im Vergleich zu web3 kann mit Drizzle mit weniger Aufwendungen (Config-Files, Smart Contract integration) ein funktionierendes Frontend erstellt werden. 

Drizzle muss nicht zwangsweise mit den anderen Truffle Suite Tools (Ganache, Truffle). Jedoch sind diese Werkzeuge aufeinander abgestimmt und stellen sich dadurch als am attraktivsten dar. 
Notwendig für Drizzle ist es Node.js zu installieren und ein funktionierendes Ethereum-Netzwerk (bspw. Ganache) zur Verfügung zu haben. 


Drizzle verfolgt einen modularen Aufbau und bietet daher die Möglichkeit von Erweiterungen. 
Drizzle ermöglicht es, die auf der Blockchain gespeicherten Informationen synchron mit dem Status der Dapp zu halten.  Damit wird die Oberfläche aktuell gehalten und eine bessere Userexperience geschaffen. 

Drizzle kann in Kombination mit [React](https://reactjs.org/) (JavaScript Bibliothek für Front-End Entwicklung) genutzt werden. 
[React](https://reactjs.org/) bildet ein JavaScript Verzeichnis, mit welchem Userinterfaces erstellt werden können. Dabei werden, basierend auf den vorherigen Code-Zustand, veränderte Komponenten übertragen (render).  


<img src="https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/drizzle_structure.jpg" alt="Drizzle"  align="center">
<br>

Basierend auf [redux](https://redux.js.org/), [redux-saga](https://github.com/redux-saga/redux-saga) und [web3]( https://web3js.readthedocs.io/en/1.0/) werden alle Eigenschaften in Drizzle mit aufgenommen (daher keine extra web3 Installation notwendig). 

Drizzle-react fasst die Kernfunktionalitäten (DrizzleProvider Komponente und DrizzleConnect Hilfs-Methode) von Drizzle in anwendbare React Komponenten zusammen. 

[Drizzle-react Komponenten](https://github.com/trufflesuite/drizzle-react-components): 
Diese Komponenten bieten weitere Set an Hilfsmethoden wie bspw. LoadingContainer, ContractData etc..


<br>
<p align="right">
<a href="https://github.com/karateditti/projekt-collectibles/wiki/Anwendungslogik">Nächste Seite</a>
</p>