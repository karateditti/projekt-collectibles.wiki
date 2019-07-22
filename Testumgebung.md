Für Testzwecke wurd dieses Projekt als Image übergebe
  
Dieses Image ist ausführbar in einer Sanbox wie bspw. [Virtualbox](https://www.virtualbox.org/). Diese [Anleitung](https://www.youtube.com/watch?v=sB_5fqiysi4) beschreibt alle Schritte, die zur Konfiguration und Installation des Images und starten der Sandbox notwendig sind.

## Konfiguration: 
* Name: Fractals on Blockchain
* Type: Microsoft Windows 
* Version: Windows 10(64-bit)
* Memory Size: 1024 MB
* Harddisk file type: VDI
* Storage on physical hard disk: Dynamically allocated
* File location size: 3 GB 
 
## Zugangsdaten

``Username: project``

``Passwort: project``

``MetaMask Passwort: project123``

## Startvorgang

Sobald die VM gestartet wird, werden alle notwendigen Schritte automatisiert durchgeführt.
Diese sind:
1. Ganache starten
2. Smart Contract kompilieren
3. Smart Contract migrieren
4. Frontend starten
5. Browser öffnen

Der Startvorgang entspricht weitestgehend den in der [ReadMe](https://github.com/karateditti/projekt-collectibles/blob/master/README.md) beschriebenen manuellen Schritten.
Abweichend wird die Kommandozeilen-Version von Ganache ([ganache-cli](https://github.com/trufflesuite/ganache-cli)) ausgeführt. Des Weiteren ist MetaMask bereits installiert und mit einem Testaccount und dem Ganache Netzwerk vorkonfiguriert.

## Fehlerbehandlung

* Wenn die Blockchain neu gestartet wird, muss die Transaktionshistorie in MetaMask zurückgesetzt werden, um Transaktionen durchführen zu können (In MetaMask: _Settings_ -> _Advanced_ -> _Reset Account_).
