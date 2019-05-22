# Fraktale
Fraktale (lat. "fractus" = "gebrochen") sind komplexe geometrische Figuren.
Sie weisen einen hohen Grad an Skaleninvarianz bzw. Selbstähnlichkeit auf. d.h. bei der Vergrößerung eines Ausschnitts die Struktur des Fraktals immer wieder erkennbar ist, weshalb man auch sagt Fragmente haben "Details auf allen Stufen".  
![Visualisierung Koch-Kurve](https://media.giphy.com/media/lQ9KVVuMluZfa/giphy.gif)  
[Visualisierung Koch-Kurve](https://media.giphy.com/media/lQ9KVVuMluZfa/giphy.gif)

## L-Systeme
Zur Erzeugung von Fraktalen, können sog. Lindenmayer-Systeme (L-Systeme) verwendet werden.
Hierbei handelt es sich um ein Ersetzungssystem, bei dem Einzelteile eines Objektes sukzessive ersetzt werden. Hierfür werden sog. Produktionsregeln verwendet.

Insgesamt werden drei Komponenten für ein L-System benötigt (Im folgenden anhand einer Zeichenkette erklärt):
* **Alphabet (V)**: Das Alphabet eines L-Systems besteht aus den gültigen Zeichen, die aufgenommen werden können. Beispielsweise das Alphabet "ABC" setzt voraus, dass jeder gültige "Satz" (eine Zeichenkette) in einem L-System nur diese drei Zeichen enthalten kann.
* **Axiom (ω)**: Das Axiom ist ein Satz (bestehend aus Buchstaben aus dem Alphabet), der den Ausgangszustand des Systems beschreibt. Zum Beispiel sind beim Alphabet "ABC" einige Beispiel-Axiome "AAA" oder "B" oder "ACBAB".
* **Regeln (P)**: Die Regeln eines L-Systems werden auf das Axiom angewendet und dann rekursiv angewendet, wodurch immer wieder neue Sätze entstehen. Eine L-Systemregel beinhaltet zwei Sätze, einen "Vorgänger" und einen "Nachfolger". Beispielsweise wird mit der Regel "A -> AB", wenn ein "A" in einer Zeichenkette gefunden wird, durch "AB" ersetzt.

L-Systeme sind heute allgemein bekannt als parameterbasierte L-Systeme, definiert als Tupel: **G = (V, ω, P)**

Es folgt als Beispiel Lindenmayers ursprüngliches L-System zur Modellierung des Algenwachstums:  
```
Alphabet : A B
Axiom : A
Regeln : (A → AB), (B → A)
```
Hiervon ausgehend werden folgende Zeichenketten erstellt: 
```
n=0:               A             Start (Axiom)
                  / \
n=1:             A   B           Ursprüngliches A wird zu AB (A → AB)
                /|     \
n=2:           A B      A        A wird zu AB (A → AB), B wird zu A
             / | |       | \
n=3:         A B A       A B     ...
           / | | | \     | \ \
n=4:       A B A A B     A B A   ...
```
Setzt man die L-Systeme in Bezug zu den Fraktalen, werden den Buchstaben Aktionen zum Zeichnen der Fraktalen zugeordnet.

Häufig wir das Alphabet "FG+-" verwendet:
```
F: Zeichne eine Linie und gehe vorwärts.
G: Vorwärts bewegen (ohne eine Linie zu zeichnen)
+: Rechts abbiegen
-: Links abbiegen
```
Bei den Parametern + und - ist hierbei zusätzlich noch relevant, in welchem Winkel das Abbiegen erfolgt.
### Modellierung von klassischen Fraktalen 

| Fraktale  | L-System  |  Winkel | Streckenverhältnis  | Visualisierung  |
|:-:|:-:|:-:|:-:|:-:|
| Koch-Flocke  | `Axiom: F--F--F` <br> `Regel: F → F+F--F+F`  | 60°  | 1:1/3  | <img src="http://www.michael-holzapfel.de/schuelerseite/mathenuss/schneeflocke/b_schneefl2.gif" alt="Kochsche Schneeflocke" title="Kochsche Schneeflocke" height="100" />  |
| Sierpinski-Dreieck  | `Axiom: F--F--F` <br> `Regel 1: F → F--F--F--ff` <br> `Regel 2: f → ff`  | 60°  |  1:1/3   | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/80/SierpinskiTriangle.svg/1024px-SierpinskiTriangle.svg.png" alt="Sierpinski Dreieck" title="Sierpinski Dreieck" height="100" />  |
| Lévy-C-Kurve  | `Axiom: F` <br> `Regel: F → +F--F+`  | 45°  | 1:1/1,45  | <img src="https://upload.wikimedia.org/wikipedia/commons/4/4c/C_kurve.png" alt="Lévy-C-Kurve" title="Lévy-C-Kurve" height="100" />   |

Da es sich hierbei um einen rekursiven Aufruf handelt, muss die Anzahl an Iterationen festgelegt werden, um ein Bild darzustellen. Die folgende Abbildung zeigt die Erscheinungsformen der Koch-Kurve, abhängig von den Iterationen.   
<img src="https://fractalfoundation.org/wp-content/uploads/2010/05/kochprog440.jpg" alt="Kochkurve" width="200"/>  