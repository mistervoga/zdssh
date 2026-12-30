[Metrische Räume](../metrische-raeume.md) › [Kapitel 2](../metrische-raeume.md#kapitel-2-abstände-nach-der-lage-der-zahlen) › Knotenpunkt-Metrik

# Die Knotenpunkt-Metrik

## Inhalt

1. [Die Idee](#1-die-idee)
2. [Die allgemeine Definition](#2-die-allgemeine-definition)
3. [Konkret: 50 bis 100 mit Zentrale 75](#3-konkret-50-bis-100-mit-zentrale-75)
4. [Kugeln und Grenzwerte](#4-kugeln-und-grenzwerte)
5. [Wo die Zentrale stehen sollte](#5-wo-die-zentrale-stehen-sollte)
6. [Varianten und Grenzen](#6-varianten-und-grenzen)

---

## 1. Die Idee

Ein Paket von Haus 50 zu Haus 51 fährt selten nur eine Tür weiter. Es geht erst ins Verteilzentrum und von dort zurück. Entscheidend ist dann nicht, wie nah Start und Ziel beieinanderliegen, sondern wie weit beide von der Zentrale entfernt sind. Diesen Abstand misst die Knotenpunkt-Metrik. Bekannt ist sie auch als British-Rail-Metrik, nach der Vorstellung, dass jede Bahnfahrt über London führt.

```mermaid
graph TD
    Z(("Zentrale 75"))
    A["50"] ---|25| Z
    B["51"] ---|24| Z
    Z ---|1| C["74"]
    Z ---|1| D["76"]
    Z ---|25| E["100"]
```

Das Bild ist ein Stern: Der Abstand zweier Punkte ist die Summe der beiden Strecken zur Mitte. Von 50 nach 51 sind es also $25 + 24 = 49$, von 74 nach 76 nur $1 + 1 = 2$.

## 2. Die allgemeine Definition

Gegeben sind ein beliebiger [metrischer Raum](../metrische-raeume.md#metrischer-raum) $(X, \rho)$ und ein Punkt $c$ aus $X$ als Zentrale. Die Knotenpunkt-Metrik zu $c$ ist dann:

$$d_c(x,y) = \rho(x,c) + \rho(c,y) \ \text{ für } x \ne y, \qquad d_c(x,x) = 0$$

Das ist tatsächlich eine [Metrik](../metrische-raeume.md#metrik). Die Symmetrie ist direkt abzulesen. Verschiedene Punkte haben nie Abstand null, weil höchstens einer von beiden die Zentrale sein kann. Und ein Umweg über einen dritten Punkt $y$ kostet zusätzlich den Weg von der Zentrale nach $y$ und zurück:

$$d_c(x,y) + d_c(y,z) = d_c(x,z) + 2\rho(c,y) \ge d_c(x,z) \quad \text{für verschiedene } x, y, z$$

Die Zentrale kann ein Ort in der Stadt, ein Server im Netz oder eine Zahl sein. Gebraucht wird nur ein Aufwand pro Punkt, und dieser darf höchstens bei einem einzigen Punkt null sein.

## 3. Konkret: 50 bis 100 mit Zentrale 75

Auf den Zahlen von 50 bis 100 ist $\rho$ der gewöhnliche Abstand und 75 die Mitte. Damit wird die Formel zu:

$$d_{75}(x,y) = \lvert x-75 \rvert + \lvert y-75 \rvert \ \text{ für } x \ne y$$

Liegen die Zahlen auf verschiedenen Seiten der 75, kommt man ohnehin an der Zentrale vorbei und verliert nichts. Liegen sie auf derselben Seite, fährt man einen Umweg. Er ist doppelt so lang wie die Strecke von der Zentrale zum näheren der beiden Punkte.

| Paar | direkt | über 75 | Umweg |
|---|---:|---:|---:|
| 50, 100 | 50 | 50 | 0 |
| 74, 76 | 2 | 2 | 0 |
| 60, 70 | 10 | 20 | 10 |
| 50, 51 | 1 | 49 | 48 |
| 99, 100 | 1 | 49 | 48 |

## 4. Kugeln und Grenzwerte

Für jeden Punkt außer der Zentrale ist die Zentrale der nächste Nachbar. Von 60 aus kostet es 15, überhaupt bis zur 75 zu kommen. Mit Radius 14 erreicht man daher nur die 60 selbst. Mit Radius 20 bleiben hinter der Zentrale noch 5 übrig, und man erreicht zusätzlich 70 bis 80, aber nicht die 61.

Im ganzen Intervall $[50, 100]$ hat das eine ungewöhnliche Folge. Jeder Punkt außer 75 steht isoliert, und eine Folge kann nur gegen 75 streben oder muss irgendwann konstant sein. Die Folge $60{,}1;\ 60{,}01;\ 60{,}001;\ \dots$ hat hier also nicht den Grenzwert 60, denn ihre Glieder bleiben fast 30 von der 60 entfernt.

Der Raum ist trotzdem [vollständig](../metrische-raeume.md#vollständigkeit), aber anders als mit der [Betragsmetrik](../metrische-raeume.md#betragsmetrik) nicht mehr [kompakt](../metrische-raeume.md#kompaktheit).

## 5. Wo die Zentrale stehen sollte

Ein Stern spart Verbindungen. Um alle 51 Zahlen direkt miteinander zu verbinden, braucht man 1275 Leitungen, mit einer Zentrale nur 50. Der Preis dafür sind längere Wege: Im Mittel über alle Paare steigt der Abstand von 17,3 auf 25,5.

Wie hoch dieser Preis ausfällt, hängt vom Standort ab. In der Summe über alle Paare kommt der Weg jedes Punktes zur Zentrale bei $n$ Punkten genau $(n-1)$-mal vor:

$$\sum_{\text{Paare}} d_c(x,y) = (n-1) \sum_{x} \rho(x,c)$$

Der beste Standort ist also der Punkt mit der kleinsten Summe aller Abstände. Auf dem Zahlenstrahl ist das der Median, hier genau die 75. Mit der Zentrale am Rand bei 50 wäre der mittlere Abstand mit 50 fast doppelt so groß.

## 6. Varianten und Grenzen

Das Modell lässt sich anpassen und bleibt dabei eine Metrik. Kostet jeder Umschlag eine feste Zeit, addiert man sie zu jedem Abstand zwischen verschiedenen Punkten. Bei mehreren Zentralen wählt man für jedes Paar die günstigste. Mit 60 und 90 sinkt der Abstand von 50 und 51 so von 49 auf 19.

Bei der verwandten **französischen Eisenbahnmetrik** darf man auf derselben Strecke direkt fahren und muss nur beim Streckenwechsel über die Zentrale. Auf dem Zahlenstrahl entsteht dadurch wieder der gewöhnliche Abstand. Erst mit vielen Strecken, etwa in der Ebene, ist sie etwas Eigenes.

Die Metrik passt zu Paketnetzen, Flugdrehkreuzen und Netzwerken mit zentralem Switch. Sie passt nicht, wenn direkte Wege erlaubt sind oder Hin- und Rückweg verschieden viel kosten. Außerdem sagt sie nichts über Auslastung und Ausfälle, obwohl an der Zentrale alles hängt.

---

[← Zurück zu Kapitel 2](../metrische-raeume.md#kapitel-2-abstände-nach-der-lage-der-zahlen) · [Inhalt](#inhalt) · [Lexikon](../metrische-raeume.md#lexikon)
