# Digitales Gut

Digitale Güter bestehen aus Binärdaten und dienen der Bedürfnisbefriedigung. Informationsgüter können ebenfalls in Form von digitalen Gütern vorliegen und sind häufig durch ihre Beschaffenheit oft leicht zu vervielfältigen. Diese Problematik im Umgang mit digitalen Gütern besteht nun schon seit einigen Jahren. So stellt es sich als extrem schwer heraus Güter wie Musikdateien zu schützen und damit die Gütermenge kontrollieren zu können. Durch diesen Umstand gelten digitale Güter als schwer sammelbar. Allerdings gibt es Lösungen, wie die Spiele [CSGO]( https://csgostash.com/)(mittels Skins) und CryptoKitties, um das Sammeln von digitalen Gütern möglich zu machen.

## Eigenschaften 
Die Besonderheit am Projekt CryptoKitties stellt die technische Umsetzung dar. Durch das Verwenden von Tokens, gespeichert über die Blockchain, besteht die Möglichkeit, digitale Katzen Besitzern klar zuzuordnen. Zudem besteht die Möglichkeit neue Katzen zu generieren, indem man durch Kombination bestimmter Eigenschaften neue Katzen erzeugt. Die grafischen Eigenschaften einer Katze werden hierbei unterschiedlich kategorisiert und durch einen Algorithmus kombiniert (Farbe, Gesicht, etc.).
Die **grafische Darstellung** und die **Möglichkeit der Kombination** (Interaktion) stellten sich als zwei wesentliche Merkmale für die Wahl eines möglichen Gutes heraus. 
Als geeignetes Gut wurden [Fraktale](https://github.com/karateditti/projekt-collectibles/wiki/Fraktale) ausgewählt. Fraktale lassen sich digital darstellen und besitzen eine Vielzahl an Merkmalen, die zur Kombination mit anderen Fraktalen genutzt werden können. 


## Anforderungen
### Gene
Die Erscheinungsform des digitalen Guts soll durch ein Integer beschrieben werden.
Hierbei handelt es sich um die Anreihung der Ausprägungen der verschiedenen Merkmale des Guts.
![Beispiel Gene](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Beispiel%20Gene.PNG)
Im Fall von [Fraktalen](https://github.com/karateditti/projekt-collectibles/wiki/Fraktale), sind die verschiedenen Merkmale:
* `Winkel` - Ausprägung zwischen 0 und 360°
* `Polygon` - Anzahl der Seiten eines Polygons. Ausprägung zwischen 1 und ...
* `Segmente`- 
* `Spiegelung` - Ausprägung zwischen 0 (nein) und 1 (ja)
* `Iterationen`- Ausprägung zwischen 1 und ...
* `Farbe (RGB)`- 3 x Ausprägung zwischen 0 und 255
* `Rarität` - Ausprägung zwischen 1 und ...

![Beispiel für ein Fraktalgen](https://github.com/karateditti/projekt-collectibles/blob/master/imgWiki/Gene%20Fraktal.PNG)

### Kombination
