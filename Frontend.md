Das Frontend baut sich aus mehreren einzelnen Komponenten zusammen und formt eine einseitige WebApp. 


## Frontend Anforderungen 
Die hier behandelten Anforderungen wurden jeweils im Kapitel [Anforderungen ](https://github.com/karateditti/projekt-collectibles/wiki/Anforderungen#%C3%9Cbersicht-der-anforderungen) aufgestellt.

### Übersicht der Fraktale 

In der Übersicht können die eigenen Fraktale schnell überblickt werden. Das Auswählen eines Fraktals lässt die Vergrößerung und genauere (oder auch animiert) Betrachtung zu. 


In FractalsOfUser.js werden die im Backend definierten [Methoden](https://github.com/karateditti/projekt-collectibles/wiki/Backend#r%C3%BCckgabe-von-bestimmten-fraktalen) ('getFraktaleFromUser(address add)' und 'getFraktalFromId(uint id)') mit den entsprechenden Parametern aufgeruften und die zurückgegebenen Fraktale angezeigt.

![Übersicht der Fraktale](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/uebersichtFraktale.JPG)



### Intuitive Bedienoberfläche 
![Layout_Onepager](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Layout_Onepager.jpg)


### Eigenschaften eines Fraktals
Fraktale definieren sich durch unterschiedliche Eigenschaften. Einige Eigenschaften sind im Frontend für den Nutzer ersichtlich. Hierzu gehören: 
* Generation (Wie viele Kombinationen führten zu diesem Fraktal) 
* [Seltenheit](https://github.com/karateditti/projekt-collectibles/wiki/Frontend/seltenheit)
* [Animation](https://github.com/karateditti/projekt-collectibles/wiki/Frontend/seltenheit) (ja/nein)
* Vorgänger Fraktale (Kombinations-Paar) 


#### Seltenheit
Die Seltenheit von Fraktalen bestimmt sich durch unterschiedliche Parameter, welche im Backend als Index berechnet werden. 
Im Frontend wird dieser Index dem Nutzer zu dem entsprechenden Fraktal angezeigt.  

#### Animation
Fraktale lassen sich animiert darstellen. Hierfür wird das JavaScript Canvas Element genutzt. 

### Erstes Erhalten von Fraktalen
Falls der entsprechende Nutzer noch keine Fraktale besitzt wird durch auf der Oberfläche durch einen Butten das Ausschütten einer ersten Menge von Fraktalen ermöglicht.


### Tauschen von Fraktalen
Eigene Fraktale können unter den anderen Nutzern zum Tausch angeboten werden. Die eigenen Fraktale werden hierbei einzeln zum Tausch für andere Nutzer freigegeben. In einer Übersicht können von anderen Nutzern angebotene Fraktale eingesehen und Tauschangebote abgegeben werden. 

### Kombination von Fraktalen
Es besteht die Möglichkeit zwei Fraktale zu kombinieren, um hieraus ein weiteres Fraktal zu erzeugen. Hierbei wird von zwei unterschiedlichen Nutzern jeweils ein Fraktal zur Kombination bereits gestellt (ähnlich wie bei [Fraktale zum Tausch anbieten](https://github.com/karateditti/projekt-collectibles/wiki/Frontend/tauschen-von-Fraktalen)). 
Die Kombination der zwei Fraktale wird im [Backend](https://github.com/karateditti/projekt-collectibles/wiki/Backend/kombination-von-fraktalen) realisiert.

