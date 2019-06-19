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
1.| Zu Beginn soll eine bestimmte Menge an Fraktalen initial generiert werden | Verwaltende Einheit | Funktional | N/[Y](https://github.com/karateditti/projekt-collectibles/wiki/Backend#intiales-generieren-erster-fraktale)
2.| Der Sammler soll die eigenen Fraktale in einer Übersicht sehen können | Sammler | Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#%C3%9Cbersicht-der-fraktale)/[Y](#)
3.| Der Sammler soll sehen können, ob wie selten ein bestimmtes Fraktal ist | Sammler | Funktional | [Y](#)/[Y](#)
4.| Die Bedienoberfläche sollte intuitiv und übersichtlich gestaltet sein | Sammler | Nicht-Funktional | [Y](https://github.com/karateditti/projekt-collectibles/wiki/Frontend#intuitive-bedienoberfl%C3%A4che)/N
5.|Nachträgliche Änderung der Gütermenge|Verwaltende Einheit|Funktional|N/[Y](#)|
6.|Gütererzeugung soll zu regulierter Seltenheit führen|Verwaltende Einheit|Funktional|N/[Y](#)|
7.|Als Sammler möchte ich das Gut verwenden können (Sammelwürdigkeit)|Sammler|Funktional|[Y](#)/[Y](#)|
8.|Eigene Güter sollen zum Verkauf weitergegeben können |Sammler|Funktional|[Y](#)/[Y](#)|
X.|Sample|Rolle|Funktional|[Y](#)/[Y](#)|