Durch die Kombination von Fraktalen können zwei Mehrwerte für die Anwendung geschaffen werden: Zum einen wird durch das Kombinieren von Fraktalen neue Fraktale geschaffen was dazu führt, dass nicht durch die verwaltende Einheit „künstlich“ neue Fraktale erzeugt und verteilt werden müssen. Als zweiter Punkt ist zu nennen, dass die Möglichkeit der Kombination die Anwendung interaktiver darstellen lässt. 

Orientiert wurde sich bei der Kombination von Fraktalen an genetische Algorithmen (andere genetische Algorithmen wären Mutation oder Selektion). Ziel ist es dabei, dass Attribute die bei Vorgängern (in diesem Fall Fraktale) vorzufinden sind den entsprechenden Nachfolgern weitergegeben werden. Durch Nachkommen verteilen sich somit Attribute über die Menge der Fraktale. 

Durch die Wahl des Nutzers welche Fraktale kombiniert werden und welche nicht findet zudem eine Art natürliche Selektion statt.  

### **Kombination (single point crossover)**

Als Operator von genetischen Algorithmen wurde in diesem Projekt das des „single point crossover“ gewählt.  Dabei werden die Chromosomen (hier Eigenschaften der Fraktale wie Winkel etc.) der einzelnen Vorgänger zufällig aufgelistet und gegenübergestellt. Danach wird eine zufällige Stelle (Random position k=3) des Cross-Overs gewählt die zwischen der ersten und letzten Chromosomenstelle liegen muss. Durch die zufällige Position des Cross-Overs wird vermieden das neue Fraktal vorherzusehen. Alle Chromosomen, die auf eine Stelle nach dem festgehalten Cross-Overs liegen werden mit den Chromosomen des anderen Objekts ausgetauscht. 
![SPCO](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/SinglePCO.JPG)

Die zwei neu entstandenen Offsprings (Zusammensetzung aller Chromosomen der neuen Objekte) können nun als Eigenschaften des neuen Fraktals genutzt werden. In diesem Projekt wird jeweils immer nur vom ersten Offspring Gebrauch gemacht.  

### Restriktionen 
Trotz der zufällig gewählten Cross-Overs und die Nutzung von unterschiedlichen Fraktalen besteht allerdings die Möglichkeit, dass Fraktale entstehen, welche sich gegenseitig sehr ähneln oder sogar identisch sind. 
Daher sollte bei der Kombination beachtet werden welche Fraktale miteinander kombiniert werden um so keine identischen Fraktale zu erzeugen. In diesem Projekt wurden deshalb zwei Restriktionen zur Kombination aufgestellt und implementiert: 
1.	Wurde Elternteil A bereits mit Elternteil B kombiniert? Falls ja, ist die Komibiation nicht möglich (Trotzdem der der zufällig gewählten Corss-Over Position)
2.	Ist A oder B ein Elternteil von A oder B? Falls ja ist auch hier die Kombination nicht möglich.

### Kombination eigener und fremder Fraktale
In diesem Projekt ist es möglich, die Kombination von Fraktalen auf eigene Fraktale und externe Fraktale (von anderen Nutzern bereitgestellt) durchzuführen. Hierfür muss das externe Fraktal zuvor freigegeben (share) werden um bei anderen Nutzern als potentiell kombinierbares Fraktal zu erscheinen. 
