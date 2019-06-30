Hier wird eine Übersicht an Anforderungen nach unterschiedlichen Rollen aufgestellt. 

* Verwaltende Einheit (Contract Owner)
* Sammler

Die hier genannten Anforderungen, können teilweiße für direkt Code-Referenzierung genutzt werden. 
Anforderungen können funktional, wie auch nicht funktional sein.


### Verwaltende Einheit 
Die verwaltende Einheit zielt im Kern darauf ab eine Umgebung zu schaffen, in der es für Sammler möglich ist Güter zu sammeln und zu interagieren. Hierbei ist zu beachten, dass dar Zustand der "Sammelwürdigkeit" von Gütern stets im Fokus liegt. 

Maßnahmen der verwaltenden Einheit können sich auf das Backend (editieren des Codes, bspw. Reduzierung der initialen Gütermenge) oder auf Frontend (bspw. Seltenheitsgrad des Gutes wird angezeigt) beziehen. 


### Sammler 
Der Sammler stellt den klassischen Nutzer dar. 


### Übersicht der Anforderungen 

 
| Nr. | Beschreibung Anforderung | Betroffene Rolle | Funktional/Nicht-Funktional| Front-/Backend
| ------------- | ------------- | ------------- | ------------- | ------------- |
1.|Initiale Erstellung von Fraktalen | Verwaltende Einheit | Funktional | N/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#GenerierungvonFraktale)
2.|Fraktale in einer Übersicht | Sammler | Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#%C3%9Cbersicht-der-fraktale)/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#r%C3%BCckgabe-von-bestimmten-fraktalen)
3.|Darstellung der Seltenheit eines bestimmten Fraktals| Sammler | Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#seltenheit)/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#seltenheit-von-fraktalen)
4.|Intuitive Bedienoberfläche| Sammler | Nicht-Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#intuitive-bedienoberfl%C3%A4che)/N
5.|Nachträgliche Änderung der Gütermenge|Verwaltende Einheit|Funktional|N/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#generierung-von-fraktale)|
6.|Regulierter Seltenheit|Verwaltende Einheit|Funktional|N/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#seltenheit-von-fraktalen)|
7.|Verwendung/Betrachtung des Fraktals|Sammler|Funktional|[Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend/%C3%9Cbersicht-der-fraktale)/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend/r%C3%BCckgabe-von-bestimmten-fraktalen)|
8.|Fraktale zum Tausch anbieten|Sammler|Funktional|[Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#tauschen-von-fraktalen)/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#tausch-von-fraktalen)|
9.|Fraktale kombinieren|Sammler|Funktional|[Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#kombination-von-fraktalen)/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#kombination-von-fraktalen)|
10.|Ursprüngliche Zuweisung von einem Set von Fraktalen|Sammler|Funktional|[Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#erstes-erhalten-von-fraktalen)/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#generierung-von-fraktale)|
11.|Darstellung von Fraktal-Eigenschaften|Sammler|Funktional|[Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#eigenschaften-eines-fraktals)/N|
12.|Sicherung von Smart-Contract Methoden|Verwaltende Einheit|Funktional|N/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#sicherung-von-smart-contract-methoden)|
X.|Sample|Rolle|Funktional|[Y](#)/[Y](#)|