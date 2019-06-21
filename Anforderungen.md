Hier wird eine Übersicht an Anforderungen nach unterschiedlichen Rollen aufgestellt. 

* Verwaltende Einheit (Contract Owner)
* Sammler

Die hier genannten Anforderungen, können teilweiße für direkt Code-Referenzierung genutzt werden. 
Anforderungen können funktional, wie auch nicht funktional sein.


### Verwaltende Einheit 
Die verwaltende Einheit zielt im Kern darauf ab eine Umgebung zu schaffen, in der es für Sammler möglich ist Güter zu sammeln und zu interagieren. Hierbei ist zu beachten, dass das Zustand der "Sammelwürdigkeit" von Gütern stets im Fokus liegt. 

Maßnahmen der verwaltenden Einheit können sich auf das Backend (editieren des Codes, bspw. Reduzierung der initialen Gütermenge) oder auf Frontend (bspw. Seltenheitsgrad des Gutes wird angezeigt) beziehen. 


### Sammler 
Der Sammler stellt den klassischen Nutzer dar. 


### Übersicht der Anforderungen 

 
| Nr. | Beschreibung Anforderung | Betroffene Rolle | Funktional/Nicht-Funktional| Front-/Backend
| ------------- | ------------- | ------------- | ------------- | ------------- |
1.|Initiale Erstellung von Fraktalen | Verwaltende Einheit | Funktional | N/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#intiales-generieren-erster-fraktale)
2.|Fraktale in einer Übersicht | Sammler | Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#%C3%9Cbersicht-der-fraktale)/[Y](#)
3.|Darstellung der Seltenheit eines bestimmten Fraktals| Sammler | Funktional | [Y](#)/[Y](#)
4.|Intuitive Bedienoberfläche| Sammler | Nicht-Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#intuitive-bedienoberfl%C3%A4che)/N
5.|Nachträgliche Änderung der Gütermenge|Verwaltende Einheit|Funktional|N/[Y](#)|
6.|Regulierter Seltenheit|Verwaltende Einheit|Funktional|N/[Y](#)|
7.|Verwendung/Betrachtung des Fraktals|Sammler|Funktional|[Y](#)/[Y](#)|
8.|Fraktale zum Tausch anbieten|Sammler|Funktional|[Y](#)/[Y](#)|
9.|Ursprüngliche Zuweisung von einem Set von Fraktalen|Sammler|Funktional|[Y](#)/[Y](#)|
X.|Sample|Rolle|Funktional|[Y](#)/[Y](#)|