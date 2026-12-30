# Metrische Räume auf den Zahlen von 50 bis 100

## Inhalt

1. [Was ein metrischer Raum ist](#kapitel-1-was-ein-metrischer-raum-ist)
2. [Abstände nach der Lage der Zahlen](#kapitel-2-abstände-nach-der-lage-der-zahlen)
   - Vertiefung: [Die Knotenpunkt-Metrik](metrische-raeume/knotenpunkt-metrik.md)
3. [Abstände nach dem Aufbau der Zahlen](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen)
4. [Wie man die Räume darstellt](#kapitel-4-wie-man-die-räume-darstellt)
5. [Nähe, Grenzwerte und Vollständigkeit](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)
6. [Was sich damit beschreiben lässt](#kapitel-6-was-sich-damit-beschreiben-lässt)

Anhang: [Lexikon](#lexikon) mit allen Fachbegriffen von A bis Z. Verlinkte Begriffe im Text führen direkt zum passenden Eintrag.

---

## Kapitel 1: Was ein metrischer Raum ist

Wie weit ist 50 von 100 entfernt? Naheliegend ist 50, möglich sind aber auch 1, 4 oder ½. Es hängt davon ab, was „Abstand“ bedeuten soll. Ein [metrischer Raum](#metrischer-raum) $(X, d)$ besteht aus einer Menge $X$ und einer Abstandsfunktion $d$. Hier ist $X = \lbrace 50, 51, \dots, 100 \rbrace$, also 51 ganze Zahlen, oder das ganze Intervall $[50, 100]$.

Eine solche Abstandsfunktion, kurz [Metrik](#metrik), ist nie negativ und erfüllt für alle $x, y, z$ aus $X$ drei Regeln: Nur gleiche Punkte haben Abstand null, Hin- und Rückweg sind gleich lang, und ein Umweg ist nie kürzer ([Dreiecksungleichung](#dreiecksungleichung)).

$$d(x,y) = 0 \Leftrightarrow x = y, \qquad d(x,y) = d(y,x), \qquad d(x,z) \le d(x,y) + d(y,z)$$

Nicht jede Idee besteht diesen Test. Bei der quadrierten Differenz $(x-y)^2$ kostet der Weg von 50 nach 100 direkt 2500, über 75 aber nur $625 + 625 = 1250$. Die prozentuale Abweichung ist nicht symmetrisch: Von 50 auf 100 sind es +100 %, zurück nur −50 %.

[Inhalt](#inhalt) · [Kapitel 2 →](#kapitel-2-abstände-nach-der-lage-der-zahlen)

---

## Kapitel 2: Abstände nach der Lage der Zahlen

Die **[Betragsmetrik](#betragsmetrik)** misst die Differenz, die **[logarithmische Metrik](#logarithmische-metrik)** das Verhältnis. Weil 100 das Doppelte von 50 ist, beträgt der logarithmische Abstand der beiden genau 1, also eine Verdopplung.

$$d_{\text{Betrag}}(x,y) = \lvert x-y \rvert, \qquad d_{\log}(x,y) = \lvert \log_2 x - \log_2 y \rvert$$

Die **[zyklische Metrik](#zyklische-metrik)** biegt den Zahlenstrahl zum Ring, sodass auf 100 wieder 50 folgt. Bei der **[Knotenpunkt-Metrik](#knotenpunkt-metrik)** führt jeder Weg zwischen verschiedenen Zahlen über die Zentrale 75. Mehr dazu steht im [Artikel zur Knotenpunkt-Metrik](metrische-raeume/knotenpunkt-metrik.md).

$$d_{\text{Ring}}(x,y) = \min(\lvert x-y \rvert,\ 51 - \lvert x-y \rvert), \qquad d_{75}(x,y) = \lvert x-75 \rvert + \lvert y-75 \rvert \ \text{ für } x \ne y$$

Am einfachsten ist die **[diskrete Metrik](#diskrete-metrik)**: Gleiche Zahlen haben Abstand 0, verschiedene immer Abstand 1. Sie passt, wenn Zahlen bloße Namen sind, etwa Buslinien.

[← Kapitel 1](#kapitel-1-was-ein-metrischer-raum-ist) · [Inhalt](#inhalt) · [Kapitel 3 →](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen)

---

## Kapitel 3: Abstände nach dem Aufbau der Zahlen

Die **[Hamming-Metrik](#hamming-metrik)** zählt, an wie vielen Binärstellen sich zwei Zahlen unterscheiden. Die Nachbarn $63 = 0111111_2$ und $64 = 1000000_2$ haben so den größtmöglichen Abstand 7.

Die **[zweiadische Metrik](#zweiadische-metrik)** nennt Zahlen nah, wenn ihre Differenz oft durch 2 teilbar ist. Die **[Primfaktor-Metrik](#primfaktor-metrik)** zählt, wie viele Primfaktoren man hinzufügen oder entfernen muss. Dabei ist $v_p(n)$ der Exponent der Primzahl $p$ in $n$.

$$d_2(x,y) = 2^{-v_2(x-y)} \ \text{ für } x \ne y, \qquad d_{\text{Prim}}(x,y) = \sum_p \lvert v_p(x) - v_p(y) \rvert$$

So sind 64 und 96 zweiadisch nur 1/32 voneinander entfernt, denn ihre Differenz ist $32 = 2^5$. Von 50 nach 100 genügt der eine Primfaktor 2, von $64 = 2^6$ nach $81 = 3^4$ braucht es $6 + 4 = 10$ Schritte.

Die zweiadische Metrik erfüllt sogar $d(x,z) \le \max(d(x,y), d(y,z))$. Solche Räume heißen [ultrametrisch](#ultrametrik) und lassen sich als Baum zeichnen.

[← Kapitel 2](#kapitel-2-abstände-nach-der-lage-der-zahlen) · [Inhalt](#inhalt) · [Kapitel 4 →](#kapitel-4-wie-man-die-räume-darstellt)

---

## Kapitel 4: Wie man die Räume darstellt

Jeder endliche metrische Raum lässt sich als [Abstandsmatrix](#abstandsmatrix) schreiben. Bei 51 Zahlen sind das $51 \cdot 50 / 2 = 1275$ Abstände. Anschaulicher ist oft ein passendes Bild: eine Strecke für den Betrag, eine logarithmische Skala für Verhältnisse, ein Ring für Zyklen, ein Stern für den Knotenpunkt, ein siebendimensionaler Würfel für Hamming und ein Baum für die zweiadische Metrik.

Wie stark die Wahl der Metrik das Ergebnis verändert, zeigen dieselben Zahlenpaare im Vergleich:

| Paar | Betrag | log₂ | Ring | Knoten 75 | Hamming | zweiadisch | Primfaktor |
|---|---:|---:|---:|---:|---:|---:|---:|
| 50, 51 | 1 | 0,029 | 1 | 49 | 1 | 1 | 5 |
| 50, 100 | 50 | 1 | 1 | 50 | 4 | 1/2 | 1 |
| 63, 64 | 1 | 0,023 | 1 | 23 | 7 | 1 | 9 |
| 64, 96 | 32 | 0,585 | 19 | 32 | 1 | 1/32 | 2 |

[← Kapitel 3](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen) · [Inhalt](#inhalt) · [Kapitel 5 →](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

---

## Kapitel 5: Nähe, Grenzwerte und Vollständigkeit

Die 51 ganzen Zahlen bilden mit jeder Metrik einen [kompakten](#kompaktheit) und [vollständigen](#vollständigkeit) Raum. Interessanter ist das Intervall $[50, 100]$ mit der Betragsmetrik: Es ist ebenfalls kompakt und vollständig, jede [Cauchy-Folge](#cauchy-folge) hat also einen Grenzwert im Intervall. Nimmt man nur die rationalen Zahlen, fehlt zum Beispiel $\sqrt{5000} \approx 70{,}71$, obwohl rationale Folgen beliebig nah herankommen.

Vollständigkeit ist praktisch nützlich. Die folgende Abbildung führt $[50, 100]$ in sich selbst über und verkleinert jeden Abstand mindestens auf die Hälfte, ist also eine [Kontraktion](#kontraktion):

$$f(x) = \frac{1}{2}\left(x + \frac{5000}{x}\right)$$

Nach dem [Fixpunktsatz von Banach](#fixpunktsatz-von-banach) gibt es deshalb genau einen [Fixpunkt](#fixpunkt), und jeder Startwert im Intervall führt dorthin:

$$100 \to 75 \to 70{,}8333 \to 70{,}7108 \to \dots \to \sqrt{5000}$$

[← Kapitel 4](#kapitel-4-wie-man-die-räume-darstellt) · [Inhalt](#inhalt) · [Kapitel 6 →](#kapitel-6-was-sich-damit-beschreiben-lässt)

---

## Kapitel 6: Was sich damit beschreiben lässt

Jede Metrik passt zu einer Art von Daten. Der Betrag beschreibt Temperaturen und Punktzahlen, der Logarithmus Tonhöhen (50 bis 100 Hz ist genau eine Oktave) und Kursänderungen, der Ring Uhrzeiten und Winkel. Die Knotenpunkt-Metrik passt zu Netzen mit Zentrallager, Hamming zu Übertragungsfehlern, Ultrametriken zu Stammbäumen und Clustern, die Primfaktor-Metrik zu Teilbarkeit und Zahlenverhältnissen.

Aus den Zahlen lassen sich auch größere Räume bauen. Paare wie (Temperatur, Luftfeuchte) werden zu Punkten der Ebene, stetige Messkurven vergleicht man über ihre größte Abweichung und Verteilungen über die [Wasserstein-Metrik](#wasserstein-metrik), also über den Aufwand, die eine in die andere umzuschichten.

Die Metrik ist damit immer eine Modellentscheidung: Sie legt fest, was als ähnlich gilt, und damit auch, was „nächster Nachbar“, „Ausreißer“ oder „Konvergenz“ bedeuten.

[← Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit) · [Inhalt](#inhalt) · [Lexikon →](#lexikon)

---

## Lexikon

[Abstandsmatrix](#abstandsmatrix) · [Betragsmetrik](#betragsmetrik) · [Cauchy-Folge](#cauchy-folge) · [Diskrete Metrik](#diskrete-metrik) · [Dreiecksungleichung](#dreiecksungleichung) · [Fixpunkt](#fixpunkt) · [Fixpunktsatz von Banach](#fixpunktsatz-von-banach) · [Hamming-Metrik](#hamming-metrik) · [Knotenpunkt-Metrik](#knotenpunkt-metrik) · [Kompaktheit](#kompaktheit) · [Kontraktion](#kontraktion) · [Logarithmische Metrik](#logarithmische-metrik) · [Metrik](#metrik) · [Metrischer Raum](#metrischer-raum) · [Primfaktor-Metrik](#primfaktor-metrik) · [Ultrametrik](#ultrametrik) · [Vollständigkeit](#vollständigkeit) · [Wasserstein-Metrik](#wasserstein-metrik) · [Zweiadische Metrik](#zweiadische-metrik) · [Zyklische Metrik](#zyklische-metrik)

### Abstandsmatrix

Tabelle mit den Abständen aller Punktepaare. Sie ist symmetrisch und hat Nullen auf der Diagonalen. → [Kapitel 4](#kapitel-4-wie-man-die-räume-darstellt)

### Betragsmetrik

Der gewöhnliche Abstand auf dem Zahlenstrahl: die Differenz ohne Vorzeichen. Von 50 nach 100 sind es 50. → [Kapitel 2](#kapitel-2-abstände-nach-der-lage-der-zahlen)

### Cauchy-Folge

Folge, deren Glieder einander schließlich beliebig nahe kommen. Ob sie einen Grenzwert im Raum hat, ist die Frage der [Vollständigkeit](#vollständigkeit). → [Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

### Diskrete Metrik

Verschiedene Punkte haben immer Abstand 1, gleiche 0. Sie unterscheidet nur „gleich“ und „verschieden“. → [Kapitel 2](#kapitel-2-abstände-nach-der-lage-der-zahlen)

### Dreiecksungleichung

Der direkte Weg ist nie länger als ein Umweg über einen dritten Punkt. → [Kapitel 1](#kapitel-1-was-ein-metrischer-raum-ist)

### Fixpunkt

Punkt, den eine Abbildung nicht verändert, also $f(x) = x$. → [Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

### Fixpunktsatz von Banach

In einem nichtleeren [vollständigen](#vollständigkeit) metrischen Raum hat jede [Kontraktion](#kontraktion) genau einen [Fixpunkt](#fixpunkt), und wiederholtes Anwenden führt von jedem Startwert dorthin. → [Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

### Hamming-Metrik

Anzahl der Stellen, an denen sich zwei gleich lange Zeichenfolgen unterscheiden, hier Binärzahlen mit sieben Stellen. → [Kapitel 3](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen)

### Knotenpunkt-Metrik

Jeder Weg zwischen verschiedenen Punkten führt über eine Zentrale, hier die 75. Ausführlich im [eigenen Artikel](metrische-raeume/knotenpunkt-metrik.md). → [Kapitel 2](#kapitel-2-abstände-nach-der-lage-der-zahlen)

### Kompaktheit

In einem kompakten metrischen Raum hat jede Folge eine Teilfolge mit Grenzwert im Raum. Das gilt für jeden endlichen Raum und für $[50, 100]$ mit der [Betragsmetrik](#betragsmetrik). → [Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

### Kontraktion

Abbildung eines Raums in sich selbst, die alle Abstände mindestens um einen festen Faktor kleiner als 1 verkürzt. → [Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

### Logarithmische Metrik

Misst Verhältnisse statt Differenzen. Mit dem Logarithmus zur Basis 2 entspricht Abstand 1 einer Verdopplung. → [Kapitel 2](#kapitel-2-abstände-nach-der-lage-der-zahlen)

### Metrik

Abstandsfunktion, bei der nur gleiche Punkte Abstand null haben, die symmetrisch ist und die [Dreiecksungleichung](#dreiecksungleichung) erfüllt. → [Kapitel 1](#kapitel-1-was-ein-metrischer-raum-ist)

### Metrischer Raum

Eine Menge zusammen mit einer [Metrik](#metrik). Dieselbe Menge ergibt mit einer anderen Metrik einen anderen Raum. → [Kapitel 1](#kapitel-1-was-ein-metrischer-raum-ist)

### Primfaktor-Metrik

Zählt, wie viele Primfaktoren man hinzufügen oder entfernen muss, um von einer Zahl zur anderen zu kommen. → [Kapitel 3](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen)

### Ultrametrik

[Metrik](#metrik) mit verschärfter [Dreiecksungleichung](#dreiecksungleichung): Ein Abstand ist nie größer als der größere der beiden Umwegabschnitte. Sie passt zu Bäumen und Hierarchien. → [Kapitel 3](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen)

### Vollständigkeit

Ein Raum ist vollständig, wenn jede [Cauchy-Folge](#cauchy-folge) einen Grenzwert im Raum hat. → [Kapitel 5](#kapitel-5-nähe-grenzwerte-und-vollständigkeit)

### Wasserstein-Metrik

Abstand zwischen Verteilungen: der kleinste Aufwand, um die eine in die andere umzuschichten. → [Kapitel 6](#kapitel-6-was-sich-damit-beschreiben-lässt)

### Zweiadische Metrik

Zahlen sind nah, wenn ihre Differenz durch eine hohe Zweierpotenz teilbar ist. Sie ist eine [Ultrametrik](#ultrametrik). → [Kapitel 3](#kapitel-3-abstände-nach-dem-aufbau-der-zahlen)

### Zyklische Metrik

Abstand auf einem Ring: Es zählt der kürzere der beiden Wege. → [Kapitel 2](#kapitel-2-abstände-nach-der-lage-der-zahlen)

[← Kapitel 6](#kapitel-6-was-sich-damit-beschreiben-lässt) · [Inhalt](#inhalt)
