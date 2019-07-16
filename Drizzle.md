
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
