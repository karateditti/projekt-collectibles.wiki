<img src="https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Components_structure.jpg" alt="Components_structure"  align="right"> 

| Name | Beschreibung (Smart Contract Methode)
| ------------- | ------------- |
|FractalBalance|Abruf der Anzahl an Fraktalen, die im Besitz des Nutzers sind (`balanceOf`) |
|FractalDetailView|Vergrößerte Ansicht eines Fraktals (`-`) |
|ShowBalance| Darstellung der Anzahl an Fraktalen, die im Besitz des Nutzers sind im Frontend (`-`)|
|FractalsOfUser| Abruf der IDs der Fraktale, die dem Nutzer zugeordnet sind (`getFraktaleFromUser`)|
|FractalIsShared| Überprüft, ob ein bestimmtes Fraktal zur Kombination freigegeben ist (`getZumKombinieren`) |
|FractalDisplay| Darstellung eines Fraktals im Frontend anhand seiner ID (`getFraktalFromId`) |
|FractalMergeControl| Steuert die Kombinationsfunktionalität mit eigenen Fraktalen im Frontend (`-`) |
|FractalFirstMint| Zeigt eine Schaltfläche an, um erste Fraktale zu erhalten (`firstMint`) |
|FractalCanCombine| Prüft, ob ausgewählte Fraktale kombinierbar sind (`canCombine`)|
|FractalMerge| Zeigte eine Schaltfläche an, um die Kombination von zwei Fraktalen auszulösen (`combineInternal / combineExternal`) |
FractalShareControl| Steuert die Freigabefunktionalität im Frontend (`-`) |
|FractalShare| Zeigt eine Schaltfläche an, um ein Fraktal freizugeben oder nicht mehr freizugeben  (`zurKombinationFreigeben / zurKombinationEntfernen`) |
|FractalStore| Darstellung der durch andere Nutzer freigegebene Fraktale (`getAllzurKombinationFreigegebenExklusiveEigene`) |
|FractalStoreMergeControl| Steuert die Kombinationsfunktionalität mit freigegebenen Fraktalen im Frontend (`-`) |
|FractalStoreMerge| Zeigt eine Schaltfläche an, um ein eigenes Fraktal mit einem freigegebenen Fraktal zu kombinieren (`-`) |
