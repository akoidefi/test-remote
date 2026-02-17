# Reed-Solomon Error Correction Codes

## Grundidee

Reed-Solomon (RS) Codes sind eine Klasse von **nicht-binären zyklischen Codes** über endlichen Körpern. Sie wurden 1960 von Irving Reed und Gustave Solomon eingeführt und sind besonders effektiv gegen **Burst-Fehler**.

Die zentrale Idee: Eine Nachricht wird als Koeffizienten eines Polynoms interpretiert, und die Kodierung erfolgt durch Evaluation dieses Polynoms an verschiedenen Punkten des endlichen Körpers.

---

## Algebraische Grundlagen

### Der endliche Körper $\mathbb{F}_q$

Sei $q = p^m$ eine Primzahlpotenz (in der Praxis meist $q = 2^m$). Dann existiert bis auf Isomorphie genau ein Körper mit $q$ Elementen, bezeichnet mit $\mathbb{F}_q$ oder $\mathrm{GF}(q)$.

**Konstruktion von $\mathbb{F}_{2^m}$:** Wir konstruieren $\mathbb{F}_{2^m}$ als Quotientenring. Dazu benötigen wir den Begriff der Restklasse.

#### Der Polynomring $\mathbb{F}_2[x]$

**Was ist ein Polynom?** Es gibt zwei äquivalente Sichtweisen:

**Sichtweise 1 (Folgen):** Ein Polynom über $\mathbb{F}_2$ ist eine Folge $(a_0, a_1, a_2, \ldots)$ von Elementen aus $\mathbb{F}_2 = \{0, 1\}$, bei der nur endlich viele Glieder von Null verschieden sind.

Formal:
$$
\mathbb{F}_2[x] := \{(a_i)_{i \in \mathbb{N}_0} : a_i \in \mathbb{F}_2, \, |\{i : a_i \neq 0\}| < \infty\}
$$

**Ringoperationen auf Folgen:**
- Addition: $(a_i) + (b_i) := (a_i + b_i)$, wobei $+$ in $\mathbb{F}_2$ (also mod 2)
- Multiplikation (Cauchy-Produkt): $(a_i) \cdot (b_i) := (c_k)$ mit $c_k := \sum_{i+j=k} a_i b_j$

**Sichtweise 2 (Unbestimmte):** Wir führen ein formales Symbol $x$ ein, genannt **Unbestimmte** oder **Indeterminate**. Dieses $x$ ist kein Element von $\mathbb{F}_2$, sondern ein abstraktes Symbol.

Die Schreibweise $a_0 + a_1 x + a_2 x^2 + \cdots + a_n x^n$ ist dann eine **Kurzschreibweise** für die Folge $(a_0, a_1, a_2, \ldots, a_n, 0, 0, \ldots)$.

Die Potenzen $x^i$ sind definiert durch:
- $x^0 := (1, 0, 0, 0, \ldots)$ (das Einselement)
- $x^1 := (0, 1, 0, 0, \ldots)$
- $x^2 := (0, 0, 1, 0, \ldots)$
- allgemein: $x^i := (\delta_{ij})_{j \in \mathbb{N}_0}$, wobei $\delta_{ij}$ das Kronecker-Delta ist

Dann ist jede Folge $(a_0, a_1, \ldots, a_n, 0, 0, \ldots)$ darstellbar als:
$$
(a_0, a_1, \ldots, a_n, 0, \ldots) = a_0 \cdot x^0 + a_1 \cdot x^1 + \cdots + a_n \cdot x^n = \sum_{i=0}^{n} a_i x^i
$$

**Zusammenfassung:** Der Ring $\mathbb{F}_2[x]$ ist die Menge aller endlichen formalen Summen:

$$
\mathbb{F}_2[x] = \left\{ \sum_{i=0}^{n} a_i x^i : n \in \mathbb{N}_0, \, a_i \in \mathbb{F}_2 \right\}
$$

wobei $x$ ein formales Symbol ist (keine Zahl, kein Element von $\mathbb{F}_2$). Addition und Multiplikation sind die üblichen Polynomoperationen, wobei die Koeffizienten in $\mathbb{F}_2$ liegen (also $1 + 1 = 0$).

**Der Grad:** Für $f = \sum_{i=0}^{n} a_i x^i \neq 0$ ist $\deg(f) := \max\{i : a_i \neq 0\}$. Per Konvention: $\deg(0) := -\infty$.

#### Evaluation von Polynomen

**Scheinbarer Widerspruch:** Wir haben gesagt, $x$ sei ein formales Symbol, in das man "nichts einsetzt". Aber bei Reed-Solomon evaluieren wir $m(\alpha^i)$ – wir setzen also doch etwas ein?

**Auflösung:** Es gibt zwei verschiedene Dinge:

1. **Das Polynom als Objekt:** $f(x) = a_0 + a_1 x + \cdots + a_n x^n \in \mathbb{F}_q[x]$ ist eine formale Summe (oder Folge). Das $x$ ist hier ein Symbol, kein Element von $\mathbb{F}_q$.

2. **Die Evaluationsabbildung:** Für jedes $\beta \in \mathbb{F}_q$ definieren wir eine Abbildung $\mathrm{ev}_\beta: \mathbb{F}_q[x] \to \mathbb{F}_q$ durch:

$$
\mathrm{ev}_\beta(f) := \sum_{i=0}^{n} a_i \beta^i \in \mathbb{F}_q
$$

Hier ist $\beta^i$ eine Potenz in $\mathbb{F}_q$ (nicht das formale Symbol $x^i$), und die Summe ist eine Summe in $\mathbb{F}_q$.

**Notation:** Statt $\mathrm{ev}_\beta(f)$ schreiben wir $f(\beta)$. Das ist eine *Konvention*, die suggeriert, wir würden "$\beta$ für $x$ einsetzen". Präziser: Wir wenden die Evaluationsabbildung $\mathrm{ev}_\beta$ auf $f$ an.

**Satz:** Die Evaluationsabbildung $\mathrm{ev}_\beta: \mathbb{F}_q[x] \to \mathbb{F}_q$ ist ein Ringhomomorphismus, d.h.:
- $\mathrm{ev}_\beta(f + g) = \mathrm{ev}_\beta(f) + \mathrm{ev}_\beta(g)$
- $\mathrm{ev}_\beta(f \cdot g) = \mathrm{ev}_\beta(f) \cdot \mathrm{ev}_\beta(g)$
- $\mathrm{ev}_\beta(1) = 1$

**Zusammenfassung:** 
- Das Polynom $f(x) \in \mathbb{F}_q[x]$ ist ein formales Objekt (eine Folge von Koeffizienten)
- Die Evaluation $f(\beta) \in \mathbb{F}_q$ ist das Ergebnis einer Abbildung, die dieses formale Objekt nimmt und eine konkrete Zahl in $\mathbb{F}_q$ berechnet
- Die Schreibweise $f(\beta)$ ist bequem, aber man muss verstehen, dass $f$ und $f(\beta)$ verschiedene Dinge sind: $f$ ist ein Polynom, $f(\beta)$ ist ein Element von $\mathbb{F}_q$

#### Äquivalenzrelation und Restklassen

Sei $f(x) \in \mathbb{F}_2[x]$ ein festes Polynom vom Grad $m \geq 1$. Wir definieren eine Relation $\sim_f$ auf $\mathbb{F}_2[x]$:

$$
g(x) \sim_f h(x) \quad :\Longleftrightarrow \quad f(x) \mid (g(x) - h(x))
$$

In Worten: $g$ und $h$ stehen in Relation $\sim_f$, wenn ihre Differenz durch $f$ teilbar ist. Äquivalent: $g$ und $h$ haben denselben Rest bei Division durch $f$.

**Wichtig:** Die Relation $\sim_f$ hängt von der Wahl von $f$ ab! Verschiedene Polynome $f$ liefern verschiedene Relationen.

**Beispiel:** Seien $g(x) = x^3$ und $h(x) = x$.
- Für $f_1(x) = x^2$: $g - h = x^3 - x = x(x^2 - 1)$. Ist $x^2 \mid x(x^2-1)$? Nein. Also $g \not\sim_{f_1} h$.
- Für $f_2(x) = x^2 - 1$: $g - h = x^3 - x = x(x-1)(x+1) = x(x^2-1)$. Ist $(x^2-1) \mid x(x^2-1)$? Ja. Also $g \sim_{f_2} h$.

Im Folgenden fixieren wir ein $f$ und schreiben der Lesbarkeit halber oft nur $\sim$ statt $\sim_f$, wenn $f$ aus dem Kontext klar ist.

**Behauptung:** $\sim_f$ ist eine **Äquivalenzrelation** auf $\mathbb{F}_2[x]$.

**Nachweis der Äquivalenzrelation-Eigenschaften:**
1. **Reflexivität:** $g \sim g$, denn $f \mid (g - g) = 0$ ✓
2. **Symmetrie:** $g \sim h \Rightarrow h \sim g$, denn $f \mid (g-h) \Rightarrow f \mid (h-g)$ ✓
3. **Transitivität:** $g \sim h$ und $h \sim k \Rightarrow g \sim k$, denn $f \mid (g-h)$ und $f \mid (h-k)$ impliziert $f \mid ((g-h) + (h-k)) = (g-k)$ ✓

**Definition (Restklasse):** Die **Restklasse** (oder Äquivalenzklasse) von $g(x)$ bezüglich $\sim$ ist:

$$
[g(x)] := \{h(x) \in \mathbb{F}_2[x] : h(x) \sim g(x)\} = \{g(x) + f(x) \cdot q(x) : q(x) \in \mathbb{F}_2[x]\}
$$

Das ist die Menge aller Polynome, die bei Division durch $f(x)$ denselben Rest wie $g(x)$ haben.

**Satz (Kanonischer Repräsentant):** Jede Restklasse $[g(x)]$ enthält genau ein Polynom $r(x)$ mit $\deg(r) < m$ (oder $r = 0$). Dieses $r(x)$ ist der Rest von $g(x)$ bei Division durch $f(x)$.

**Beweis:** Division mit Rest in $\mathbb{F}_2[x]$ liefert eindeutige $q(x), r(x)$ mit $g(x) = f(x) \cdot q(x) + r(x)$ und $\deg(r) < \deg(f) = m$. Dann ist $g(x) - r(x) = f(x) \cdot q(x)$, also $f \mid (g - r)$, also $g \sim r$. Die Eindeutigkeit folgt daraus, dass zwei verschiedene Polynome vom Grad $< m$ nicht äquivalent sein können (ihre Differenz hat Grad $< m$, kann also nicht durch $f$ vom Grad $m$ teilbar sein, außer sie ist 0). $\square$

#### Der Quotientenring $\mathbb{F}_2[x]/(f(x))$

**Definition:** Der **Quotientenring** ist die Menge aller Restklassen:

$$
\mathbb{F}_2[x]/(f(x)) := \{[g(x)] : g(x) \in \mathbb{F}_2[x]\}
$$

Da jede Restklasse einen eindeutigen Repräsentanten vom Grad $< m$ hat, können wir schreiben:

$$
\mathbb{F}_2[x]/(f(x)) = \{[r(x)] : r(x) \in \mathbb{F}_2[x], \deg(r) < m\}
$$

**Anzahl der Elemente:** Polynome vom Grad $< m$ über $\mathbb{F}_2$ haben die Form $a_0 + a_1 x + \cdots + a_{m-1} x^{m-1}$ mit $a_i \in \{0,1\}$. Es gibt $2^m$ solche Polynome, also $|\mathbb{F}_2[x]/(f(x))| = 2^m$.

**Ringoperationen:** Addition und Multiplikation sind wohldefiniert auf Restklassen:

$$
[g] + [h] := [g + h], \qquad [g] \cdot [h] := [g \cdot h]
$$

In der Praxis: Addiere/multipliziere die Repräsentanten und reduziere modulo $f(x)$.

#### Wie allgemein ist diese Konstruktion?

| Aussage | Gilt für welche $f$? |
|---------|---------------------|
| $\sim_f$ ist eine Äquivalenzrelation | **Jedes** $f$ mit $\deg(f) \geq 1$ |
| $\mathbb{F}_2[x]/(f)$ ist ein Ring | **Jedes** $f$ mit $\deg(f) \geq 1$ |
| $\mathbb{F}_2[x]/(f)$ hat $2^m$ Elemente | **Jedes** $f$ mit $\deg(f) = m$ |
| $\mathbb{F}_2[x]/(f)$ ist ein **Körper** | **Nur** wenn $f$ irreduzibel |

Die Konstruktion funktioniert also völlig allgemein für jeden Polynomring $R[x]$ und jedes Polynom $f \in R[x]$. Das ist ein Spezialfall der allgemeinen Quotientenring-Konstruktion $R/I$ für ein Ideal $I \subseteq R$.

**Beispiel (reduzibler Fall):** Sei $f(x) = x^2 + x = x(x+1) \in \mathbb{F}_2[x]$. Dann:
- $\mathbb{F}_2[x]/(f)$ hat $2^2 = 4$ Elemente: $\{[0], [1], [x], [x+1]\}$
- **Aber:** $[x] \cdot [x+1] = [x^2 + x] = [f] = [0]$
- Also: $[x] \neq [0]$ und $[x+1] \neq [0]$, aber ihr Produkt ist $[0]$
- Das sind **Nullteiler** → kein Körper, nur ein Ring

**Warum brauchen wir Irreduzibilität für Körper?** In einem Körper muss jedes Element $\neq 0$ ein multiplikatives Inverses haben. Nullteiler verhindern das: Wenn $a \cdot b = 0$ mit $a, b \neq 0$, dann kann $a$ kein Inverses haben (sonst wäre $b = a^{-1} \cdot a \cdot b = a^{-1} \cdot 0 = 0$, Widerspruch).

#### Wann ist der Quotientenring ein Körper?

**Satz:** $\mathbb{F}_2[x]/(f(x))$ ist ein Körper genau dann, wenn $f(x)$ **irreduzibel** über $\mathbb{F}_2$ ist.

Ein Polynom $f(x) \in \mathbb{F}_2[x]$ heißt irreduzibel, wenn es Grad $\geq 1$ hat und nicht als Produkt zweier Polynome kleineren Grades (beide $\geq 1$) geschrieben werden kann.

**Beweis-Idee:** In einem Körper hat jedes Element $\neq 0$ ein multiplikatives Inverses. 

Falls $f$ irreduzibel: Für $[g] \neq [0]$ gilt $\gcd(g, f) = 1$ (da $f$ irreduzibel und $f \nmid g$). Der erweiterte euklidische Algorithmus liefert $a, b$ mit $a \cdot g + b \cdot f = 1$. Dann ist $[a] \cdot [g] = [a \cdot g] = [1 - b \cdot f] = [1]$, also $[a] = [g]^{-1}$.

Falls $f = g \cdot h$ mit $1 \leq \deg(g), \deg(h) < m$: Dann $[g] \neq [0]$ und $[h] \neq [0]$, aber $[g] \cdot [h] = [f] = [0]$. Also gibt es Nullteiler, kein Körper. $\square$

#### Konkretes Beispiel: $\mathbb{F}_8 = \mathbb{F}_{2^3}$

Wähle das irreduzible Polynom $f(x) = x^3 + x + 1 \in \mathbb{F}_2[x]$. 

(Nachweis der Irreduzibilität: Ein Polynom vom Grad 3 über $\mathbb{F}_2$ ist reduzibel genau dann, wenn es eine Nullstelle in $\mathbb{F}_2$ hat. Prüfe: $f(0) = 1 \neq 0$, $f(1) = 1 + 1 + 1 = 1 \neq 0$. Also irreduzibel.)

Die 8 Elemente von $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ mit kanonischen Repräsentanten:

| Element | Repräsentant |
|---------|--------------|
| $[0]$ | $0$ |
| $[1]$ | $1$ |
| $[x]$ | $x$ |
| $[x+1]$ | $x + 1$ |
| $[x^2]$ | $x^2$ |
| $[x^2+1]$ | $x^2 + 1$ |
| $[x^2+x]$ | $x^2 + x$ |
| $[x^2+x+1]$ | $x^2 + x + 1$ |

**Beispielrechnung (Multiplikation):** Berechne $[x^2] \cdot [x^2 + x]$ in $\mathbb{F}_8$.

1. Multipliziere Repräsentanten: $x^2 \cdot (x^2 + x) = x^4 + x^3$
2. Reduziere modulo $f(x) = x^3 + x + 1$:
   - $x^3 \equiv x + 1 \pmod{f}$ (da $x^3 + x + 1 = 0$ in $\mathbb{F}_8$, also $x^3 = -x - 1 = x + 1$)
   - $x^4 = x \cdot x^3 \equiv x \cdot (x+1) = x^2 + x \pmod{f}$
   - Also: $x^4 + x^3 \equiv (x^2 + x) + (x + 1) = x^2 + 1 \pmod{f}$
3. Ergebnis: $[x^2] \cdot [x^2 + x] = [x^2 + 1]$

**Primitives Element:** In $\mathbb{F}_8$ ist $\alpha := [x]$ ein primitives Element. Die Potenzen:

| $i$ | $\alpha^i$ | Repräsentant |
|-----|-----------|--------------|
| 0 | $\alpha^0$ | $1$ |
| 1 | $\alpha^1$ | $x$ |
| 2 | $\alpha^2$ | $x^2$ |
| 3 | $\alpha^3$ | $x + 1$ |
| 4 | $\alpha^4$ | $x^2 + x$ |
| 5 | $\alpha^5$ | $x^2 + x + 1$ |
| 6 | $\alpha^6$ | $x^2 + 1$ |
| 7 | $\alpha^7$ | $1$ (zurück bei $\alpha^0$) |

Die 7 Elemente $\alpha^0, \ldots, \alpha^6$ sind paarweise verschieden und bilden $\mathbb{F}_8^*$.

### Die multiplikative Gruppe $\mathbb{F}_q^*$

Die Menge der von Null verschiedenen Elemente bildet unter Multiplikation eine Gruppe:

$$
\mathbb{F}_q^* := \mathbb{F}_q \setminus \{0\} = \{a \in \mathbb{F}_q : a \neq 0\}
$$

**Satz:** $\mathbb{F}_q^*$ ist zyklisch der Ordnung $q-1$.

Das heißt: Es existiert ein Element $\alpha \in \mathbb{F}_q^*$, sodass

$$
\mathbb{F}_q^* = \langle \alpha \rangle = \{\alpha^0, \alpha^1, \alpha^2, \ldots, \alpha^{q-2}\}
$$

Ein solches $\alpha$ heißt **primitives Element** (oder Erzeuger) von $\mathbb{F}_q^*$.

### Eigenschaften des primitiven Elements

Sei $\alpha \in \mathbb{F}_q^*$ primitiv. Dann gilt:

1. **Ordnung:** $\mathrm{ord}(\alpha) = q-1$, d.h. $\alpha^{q-1} = 1$ und $\alpha^j \neq 1$ für $0 < j < q-1$
2. **Verschiedenheit:** Die Elemente $\alpha^0, \alpha^1, \ldots, \alpha^{q-2}$ sind paarweise verschieden
3. **Vollständigkeit:** Jedes $a \in \mathbb{F}_q^*$ lässt sich eindeutig schreiben als $a = \alpha^j$ für ein $j \in \{0, 1, \ldots, q-2\}$

**Beweis der Verschiedenheit:** Angenommen $\alpha^i = \alpha^j$ für $0 \leq i < j \leq q-2$. Dann $\alpha^{j-i} = 1$ mit $0 < j-i < q-1$, Widerspruch zu $\mathrm{ord}(\alpha) = q-1$.

**Konsequenz:** Die Menge $\{\alpha^0, \alpha^1, \ldots, \alpha^{q-2}\}$ hat genau $q-1$ Elemente und erschöpft $\mathbb{F}_q^*$ vollständig.

---

## Mathematische Konstruktion des RS-Codes

### Setup und Parameter

**Gegeben:**
- Ein endlicher Körper $\mathbb{F}_q$ mit $q$ Elementen
- Ein primitives Element $\alpha \in \mathbb{F}_q^*$ (fest gewählt)
- Designparameter: $k \in \mathbb{N}$ mit $1 \leq k < q$

**Definiere:**
- **Blocklänge:** $n := q - 1$ (die Anzahl der Elemente in $\mathbb{F}_q^*$)
- **Nachrichtenlänge:** $k$ (frei wählbar, bestimmt den Grad der Nachrichtenpolynome)
- **Redundanz:** $n - k = q - 1 - k$
- **Korrekturfähigkeit:** $t := \lfloor (n-k)/2 \rfloor$ Symbolfehler

Typischerweise wählt man $n - k = 2t$ gerade, sodass $t = (n-k)/2$.

### Die Evaluationsdomäne

Wir definieren die **Evaluationsdomäne** als:

$$
D := \{\alpha^0, \alpha^1, \alpha^2, \ldots, \alpha^{n-1}\} = \{\alpha^i : i = 0, 1, \ldots, q-2\} = \mathbb{F}_q^*
$$

Nach den obigen Überlegungen hat $D$ genau $n = q-1$ paarweise verschiedene Elemente.

**Bemerkung:** Wir indizieren die Positionen eines Codeworts mit $\{0, 1, \ldots, n-1\}$, wobei Position $i$ dem Evaluationspunkt $\alpha^i \in D$ entspricht.

### Der Nachrichtenraum

**Definition:** Sei $\mathbf{m} = (m_0, m_1, \ldots, m_{k-1}) \in \mathbb{F}_q^k$ ein **Nachrichtenvektor**, d.h. ein geordnetes $k$-Tupel mit:
- $m_i \in \mathbb{F}_q$ für jedes $i \in \{0, 1, \ldots, k-1\}$

Wir assoziieren mit $\mathbf{m}$ das **Nachrichtenpolynom** $m(X) \in \mathbb{F}_q[X]$:

$$
m(X) := \sum_{i=0}^{k-1} m_i X^i = m_0 + m_1 X + m_2 X^2 + \cdots + m_{k-1} X^{k-1}
$$

Es gilt $\deg(m) \leq k-1$ (mit Gleichheit, falls $m_{k-1} \neq 0$).

### Die Reed-Solomon-Kodierung

**Definition (RS-Kodierung):** Die Abbildung $\mathrm{Enc}: \mathbb{F}_q^k \to \mathbb{F}_q^n$ ist definiert durch:

$$
\mathrm{Enc}(\mathbf{m}) := (m(\alpha^0), m(\alpha^1), \ldots, m(\alpha^{n-1}))
$$

Das Bild $\mathbf{c} := \mathrm{Enc}(\mathbf{m}) \in \mathbb{F}_q^n$ heißt **Codewort**. Explizit:

$$
\mathbf{c} = (c_0, c_1, \ldots, c_{n-1}) \quad \text{mit} \quad c_i := m(\alpha^i) \in \mathbb{F}_q
$$

**Definition (RS-Code):** Der Reed-Solomon-Code ist das Bild der Kodierung:

$$
\mathcal{C} := \mathrm{Enc}(\mathbb{F}_q^k) = \{(m(\alpha^0), \ldots, m(\alpha^{n-1})) : m(X) \in \mathbb{F}_q[X], \deg(m) \leq k-1\}
$$

### Eigenschaften der Kodierung

**Satz:** Die Abbildung $\mathrm{Enc}: \mathbb{F}_q^k \to \mathbb{F}_q^n$ ist:

1. **$\mathbb{F}_q$-linear:** Für alle $\mathbf{m}, \mathbf{m}' \in \mathbb{F}_q^k$ und $\lambda \in \mathbb{F}_q$:
   - $\mathrm{Enc}(\mathbf{m} + \mathbf{m}') = \mathrm{Enc}(\mathbf{m}) + \mathrm{Enc}(\mathbf{m}')$
   - $\mathrm{Enc}(\lambda \mathbf{m}) = \lambda \cdot \mathrm{Enc}(\mathbf{m})$

2. **Injektiv:** $\mathrm{Enc}(\mathbf{m}) = \mathrm{Enc}(\mathbf{m}') \Rightarrow \mathbf{m} = \mathbf{m}'$

**Beweis der Injektivität:** Seien $\mathbf{m}, \mathbf{m}' \in \mathbb{F}_q^k$ mit $\mathrm{Enc}(\mathbf{m}) = \mathrm{Enc}(\mathbf{m}')$. 

Wir zeigen $\mathbf{m} = \mathbf{m}'$.

**Schritt 1:** Was bedeutet $\mathrm{Enc}(\mathbf{m}) = \mathrm{Enc}(\mathbf{m}')$?

Per Definition der Kodierung:
$$
\mathrm{Enc}(\mathbf{m}) = (m(\alpha^0), m(\alpha^1), \ldots, m(\alpha^{n-1}))
$$
$$
\mathrm{Enc}(\mathbf{m}') = (m'(\alpha^0), m'(\alpha^1), \ldots, m'(\alpha^{n-1}))
$$

Gleichheit dieser Tupel bedeutet: $m(\alpha^i) = m'(\alpha^i)$ für alle $i \in \{0, 1, \ldots, n-1\}$.

**Schritt 2:** Definiere das Differenzpolynom $h(X) := m(X) - m'(X) \in \mathbb{F}_q[X]$.

- **Grad von $h$:** Da $\deg(m) \leq k-1$ und $\deg(m') \leq k-1$, folgt $\deg(h) \leq k-1$.

- **Nullstellen von $h$:** Für jedes $i \in \{0, 1, \ldots, n-1\}$ gilt:
$$
h(\alpha^i) = m(\alpha^i) - m'(\alpha^i) = 0
$$
  (Die letzte Gleichheit folgt aus Schritt 1.)

  Also ist jedes $\alpha^i$ eine Nullstelle von $h(X)$.

- **Anzahl der Nullstellen:** Die Elemente $\alpha^0, \alpha^1, \ldots, \alpha^{n-1}$ sind paarweise verschieden (das haben wir im Abschnitt über primitive Elemente bewiesen). Also hat $h(X)$ mindestens $n$ verschiedene Nullstellen.

**Schritt 3:** Anwendung des Fundamentalsatzes der Algebra über Körpern.

**Satz:** Ein Polynom $p(X) \in K[X]$ vom Grad $d \geq 0$ über einem Körper $K$ hat höchstens $d$ Nullstellen in $K$.

Angewandt auf $h(X)$: Falls $h \neq 0$, dann hat $h$ höchstens $\deg(h) \leq k-1$ Nullstellen.

Aber wir haben gezeigt: $h$ hat mindestens $n \geq k$ Nullstellen.

Da $k-1 < k \leq n$, ist das ein Widerspruch – es sei denn, $h = 0$ (das Nullpolynom).

**Schritt 4:** Schlussfolgerung.

$h(X) = 0$ bedeutet $m(X) - m'(X) = 0$, also $m(X) = m'(X)$.

Gleichheit der Polynome bedeutet Gleichheit aller Koeffizienten, also $m_i = m'_i$ für alle $i$, also $\mathbf{m} = \mathbf{m}'$. $\square$

### Generatorpolynom-Sichtweise (BCH-Formulierung)

Es gibt eine äquivalente Charakterisierung des RS-Codes, die für die Dekodierung zentral ist.

**Definition (Generatorpolynom):** Definiere $g(X) \in \mathbb{F}_q[X]$ als:

$$
g(X) := \prod_{i=1}^{n-k} (X - \alpha^i) = (X - \alpha)(X - \alpha^2) \cdots (X - \alpha^{n-k})
$$

Es gilt $\deg(g) = n - k$ und die Nullstellen von $g$ sind genau $\{\alpha, \alpha^2, \ldots, \alpha^{n-k}\}$.

**Satz (Äquivalente Code-Definition):** Ein Vektor $\mathbf{c} = (c_0, \ldots, c_{n-1}) \in \mathbb{F}_q^n$ ist genau dann ein Codewort, wenn das zugehörige Polynom

$$
c(X) := \sum_{i=0}^{n-1} c_i X^i
$$

durch $g(X)$ teilbar ist, d.h. $g(X) \mid c(X)$.

**Äquivalent:** $\mathbf{c} \in \mathcal{C}$ genau dann, wenn $c(\alpha^i) = 0$ für alle $i = 1, \ldots, n-k$.

**Beweis:** Wir zeigen: Wenn $\mathbf{c} = \mathrm{Enc}(\mathbf{m})$ für ein Nachrichtenpolynom $m(X)$ mit $\deg(m) \leq k-1$, dann gilt $c(\alpha^i) = 0$ für $i = 1, \ldots, n-k$.

**Schritt 1: Setup und Notation.**

Das Codewort ist $\mathbf{c} = (c_0, c_1, \ldots, c_{n-1})$ mit $c_j = m(\alpha^j)$.

Das zugehörige Polynom ist $c(X) = \sum_{j=0}^{n-1} c_j X^j$.

**Achtung:** Hier haben wir zwei verschiedene Polynome:
- $m(X) \in \mathbb{F}_q[X]$ mit $\deg(m) \leq k-1$ – das **Nachrichtenpolynom**
- $c(X) \in \mathbb{F}_q[X]$ mit $\deg(c) \leq n-1$ – das **Codewort-Polynom** (Koeffizienten sind die Einträge von $\mathbf{c}$)

**Schritt 2: Berechnung von $c(\alpha^i)$.**

Für $i \in \{1, \ldots, n-k\}$ berechnen wir:

$$
c(\alpha^i) = \sum_{j=0}^{n-1} c_j \cdot (\alpha^i)^j = \sum_{j=0}^{n-1} c_j \cdot \alpha^{ij}
$$

Da $c_j = m(\alpha^j)$ und $m(X) = \sum_{\ell=0}^{k-1} m_\ell X^\ell$, haben wir:

$$
c_j = m(\alpha^j) = \sum_{\ell=0}^{k-1} m_\ell \cdot \alpha^{j\ell}
$$

Einsetzen:

$$
c(\alpha^i) = \sum_{j=0}^{n-1} \left( \sum_{\ell=0}^{k-1} m_\ell \cdot \alpha^{j\ell} \right) \cdot \alpha^{ij}
$$

Vertauschen der Summationsreihenfolge (endliche Summen, also erlaubt):

$$
c(\alpha^i) = \sum_{\ell=0}^{k-1} m_\ell \cdot \underbrace{\sum_{j=0}^{n-1} \alpha^{j\ell} \cdot \alpha^{ij}}_{=: S_{\ell,i}} = \sum_{\ell=0}^{k-1} m_\ell \cdot \sum_{j=0}^{n-1} \alpha^{j(\ell + i)}
$$

**Schritt 3: Die innere Summe $\sum_{j=0}^{n-1} \alpha^{j(\ell + i)}$.**

Setze $\beta := \alpha^{\ell + i} \in \mathbb{F}_q^*$. Dann ist die innere Summe:

$$
\sum_{j=0}^{n-1} \beta^j
$$

**Fall 1:** $\beta = 1$, d.h. $\alpha^{\ell+i} = 1$.

Da $\alpha$ primitiv mit $\mathrm{ord}(\alpha) = n = q-1$, gilt $\alpha^{\ell+i} = 1$ genau dann, wenn $(\ell + i) \equiv 0 \pmod{n}$.

**Fall 2:** $\beta \neq 1$.

Dann ist die Summe eine geometrische Reihe:

$$
\sum_{j=0}^{n-1} \beta^j = \frac{\beta^n - 1}{\beta - 1} = \frac{(\alpha^{\ell+i})^n - 1}{\alpha^{\ell+i} - 1} = \frac{\alpha^{n(\ell+i)} - 1}{\alpha^{\ell+i} - 1} = \frac{(\alpha^n)^{\ell+i} - 1}{\alpha^{\ell+i} - 1}
$$

Da $\alpha^n = \alpha^{q-1} = 1$ (Ordnung des primitiven Elements), folgt:

$$
\sum_{j=0}^{n-1} \beta^j = \frac{1^{\ell+i} - 1}{\alpha^{\ell+i} - 1} = \frac{1 - 1}{\alpha^{\ell+i} - 1} = \frac{0}{\alpha^{\ell+i} - 1} = 0
$$

**Schritt 4: Welcher Fall tritt ein?**

Wir haben $\ell \in \{0, 1, \ldots, k-1\}$ und $i \in \{1, 2, \ldots, n-k\}$.

Also: $\ell + i \in \{0 + 1, \ldots, (k-1) + (n-k)\} = \{1, 2, \ldots, n-1\}$.

Da $1 \leq \ell + i \leq n-1 < n$, ist $\ell + i \not\equiv 0 \pmod{n}$.

Also tritt **immer Fall 2** ein: $\alpha^{\ell+i} \neq 1$, und die innere Summe ist $0$.

**Schritt 5: Schlussfolgerung.**

$$
c(\alpha^i) = \sum_{\ell=0}^{k-1} m_\ell \cdot 0 = 0
$$

Dies gilt für alle $i \in \{1, \ldots, n-k\}$. $\square$

**Wichtige Konsequenz für die Dekodierung:** Für jedes Codewort $\mathbf{c} \in \mathcal{C}$ gilt:

$$
c(\alpha^i) = 0 \quad \text{für } i = 1, 2, \ldots, n-k
$$

Diese Eigenschaft wird bei der Syndromberechnung ausgenutzt.

---

## Dekodierung

Die Dekodierung ist algorithmisch anspruchsvoller. Der klassische Ablauf:

### 1. Syndromberechnung

**Situation:** Ein Codewort $\mathbf{c} \in \mathcal{C}$ wird gesendet. Durch Kanalfehler wird der Vektor $\mathbf{r} \in \mathbb{F}_q^n$ empfangen.

**Definition (Fehlervektor):** Der **Fehlervektor** $\mathbf{e} \in \mathbb{F}_q^n$ ist definiert durch:

$$
\mathbf{e} := \mathbf{r} - \mathbf{c}, \quad \text{d.h.} \quad e_i := r_i - c_i \text{ für } i = 0, \ldots, n-1
$$

Äquivalent: $\mathbf{r} = \mathbf{c} + \mathbf{e}$ (komponentenweise Addition in $\mathbb{F}_q$).

**Ziel der Dekodierung:** Aus $\mathbf{r}$ den Fehlervektor $\mathbf{e}$ rekonstruieren (dann ist $\mathbf{c} = \mathbf{r} - \mathbf{e}$).

**Definition (Syndrome):** Für $i = 1, \ldots, n-k$ definiere das $i$-te **Syndrom** als:

$$
S_i := \sum_{j=0}^{n-1} r_j \cdot (\alpha^i)^j = r(\alpha^i) \in \mathbb{F}_q
$$

wobei $r(X) := \sum_{j=0}^{n-1} r_j X^j$ das zu $\mathbf{r}$ assoziierte Polynom ist.

**Satz (Syndrome hängen nur von $\mathbf{e}$ ab):** Es gilt $S_i = e(\alpha^i)$ für alle $i = 1, \ldots, n-k$.

**Beweis:** Mit $\mathbf{r} = \mathbf{c} + \mathbf{e}$ folgt $r(X) = c(X) + e(X)$. Also:

$$
S_i = r(\alpha^i) = c(\alpha^i) + e(\alpha^i) = 0 + e(\alpha^i) = e(\alpha^i)
$$

Die vorletzte Gleichheit nutzt $c(\alpha^i) = 0$ für $i = 1, \ldots, n-k$ (siehe Generatorpolynom-Sichtweise). $\square$

**Konsequenz:** Die Syndrome sind aus $\mathbf{r}$ berechenbar und enthalten die gesamte Information über $\mathbf{e}$, unabhängig davon, welches Codewort $\mathbf{c}$ gesendet wurde.

### 2. Fehlerlokalisation (Berlekamp-Massey oder Euklid)

**Was wir kennen vs. was wir suchen:**

| Kennen wir? | Objekt | Beschreibung |
|-------------|--------|--------------|
| ✓ Ja | $\mathbf{r} = (r_0, \ldots, r_{n-1})$ | Empfangenes Wort |
| ✓ Ja | $S_1, \ldots, S_{2t}$ | Syndrome (aus $\mathbf{r}$ berechenbar) |
| ✗ Nein | $\mathbf{c}$ | Gesendetes Codewort |
| ✗ Nein | $\mathbf{e} = (e_0, \ldots, e_{n-1})$ | Fehlervektor |
| ✗ Nein | $\mathcal{E} = \{j : e_j \neq 0\}$ | Fehlerpositionen |
| ✗ Nein | $e_j$ für $j \in \mathcal{E}$ | Fehlerwerte |

**Das Ziel:** Aus den Syndromen $S_1, \ldots, S_{2t}$ die Fehlerpositionen $\mathcal{E}$ und die Fehlerwerte $e_j$ rekonstruieren.

**Definition (Error Locator Polynomial):** *Falls* wir $\mathcal{E}$ kennen würden, könnten wir definieren:

$$
\Lambda(X) := \prod_{j \in \mathcal{E}} (1 - \alpha^j X)
$$

Die Nullstellen von $\Lambda(X)$ wären dann $\{\alpha^{-j} : j \in \mathcal{E}\}$, und $\deg(\Lambda) = |\mathcal{E}| \leq t$.

**Das Problem:** Diese Definition ist nicht konstruktiv! Sie verwendet $\mathcal{E}$, das wir nicht kennen.

**Die Lösung:** Man kann zeigen, dass $\Lambda(X)$ die *eindeutige* Lösung einer Gleichung ist, die **nur die Syndrome** verwendet:

$$
S(X) \cdot \Lambda(X) \equiv \Omega(X) \pmod{X^{2t}}
$$

wobei:
- $S(X) := \sum_{i=1}^{2t} S_i X^{i-1}$ das **Syndrompolynom** (bekannt!)
- $\Omega(X)$ das **Error Evaluator Polynomial** (auch unbekannt, wird mitbestimmt)
- Nebenbedingungen: $\deg(\Omega) < \deg(\Lambda) \leq t$

**Aber wie lösen wir das, wenn $\Omega$ auch unbekannt ist?**

Die Schlüsselgleichung hat zwei Unbekannte: $\Lambda(X)$ und $\Omega(X)$. Das sieht nach einem unterbestimmten System aus. Warum ist die Lösung trotzdem eindeutig?

**Die Nebenbedingungen machen das System bestimmt:**
- $\deg(\Lambda) \leq t$
- $\deg(\Omega) < \deg(\Lambda)$
- $\Lambda(0) = 1$ (Normierung, damit $\Lambda$ eindeutig ist)

**Umformulierung:** Die Schlüsselgleichung $S(X) \cdot \Lambda(X) \equiv \Omega(X) \pmod{X^{2t}}$ bedeutet:

$$
S(X) \cdot \Lambda(X) = \Omega(X) + X^{2t} \cdot Q(X)
$$

für ein Polynom $Q(X)$. Umgestellt:

$$
S(X) \cdot \Lambda(X) - X^{2t} \cdot Q(X) = \Omega(X)
$$

Das ist eine **Bezout-Identität** für $S(X)$ und $X^{2t}$!

#### Lösung via erweitertem euklidischen Algorithmus

Der erweiterte euklidische Algorithmus berechnet für zwei Polynome $a(X), b(X)$ Polynome $u(X), v(X)$ mit:

$$
a(X) \cdot u(X) + b(X) \cdot v(X) = \gcd(a, b)
$$

**Anwendung:** Setze $a(X) := X^{2t}$ und $b(X) := S(X)$. Der Algorithmus erzeugt eine Folge von Resten $r_0, r_1, r_2, \ldots$ mit fallenden Graden.

**Abbruchkriterium:** Stoppe, sobald $\deg(r_i) < t$.

**Ergebnis:** Die zugehörigen Bezout-Koeffizienten liefern $\Lambda(X)$ und $\Omega(X)$.

**Warum funktioniert das?** Die Gradbedingungen ($\deg(\Lambda) \leq t$, $\deg(\Omega) < t$) bestimmen genau, an welcher Stelle im euklidischen Algorithmus wir stoppen müssen. An dieser Stelle sind die Bezout-Koeffizienten genau $\Lambda$ und $\Omega$.

#### Lösung via Berlekamp-Massey-Algorithmus

Eine alternative Sichtweise: Die Schlüsselgleichung ist äquivalent zu einem **linearen Rekursionsproblem**.

Schreibe $\Lambda(X) = 1 + \lambda_1 X + \lambda_2 X^2 + \cdots + \lambda_\nu X^\nu$ mit $\nu = \deg(\Lambda) \leq t$.

Die Gleichung $S(X) \cdot \Lambda(X) \equiv \Omega(X) \pmod{X^{2t}}$ mit $\deg(\Omega) < \nu$ impliziert, dass die Koeffizienten von $X^\nu, X^{\nu+1}, \ldots, X^{2t-1}$ auf der linken Seite verschwinden müssen.

Das liefert die **Rekursionsgleichungen:** Für $\ell = \nu, \nu+1, \ldots, 2t-1$:

$$
S_{\ell+1} + \lambda_1 S_\ell + \lambda_2 S_{\ell-1} + \cdots + \lambda_\nu S_{\ell-\nu+1} = 0
$$

Die Syndrome $S_1, \ldots, S_{2t}$ erfüllen also eine **lineare Rekursion** mit Koeffizienten $\lambda_1, \ldots, \lambda_\nu$.

Der **Berlekamp-Massey-Algorithmus** findet die kürzeste lineare Rekursion (= kleinstes $\nu$), die die Syndromfolge erzeugt. Er verarbeitet die Syndrome $S_1, S_2, \ldots$ nacheinander und aktualisiert $\Lambda$ jeweils.

**Komplexität:** $O(t^2)$ Operationen in $\mathbb{F}_q$.

#### Zusammenfassung

| Methode | Idee | Komplexität |
|---------|------|-------------|
| Erweiterter Euklid | Bezout-Koeffizienten von $(X^{2t}, S(X))$ | $O(t^2)$ |
| Berlekamp-Massey | Kürzeste lineare Rekursion für $(S_1, \ldots, S_{2t})$ | $O(t^2)$ |

Beide Methoden liefern $\Lambda(X)$ (und $\Omega(X)$ als Nebenprodukt), ohne dass wir $\Omega$ vorher kennen müssen.

### 3. Chien-Search

Teste alle $\alpha^i$ für $i = 0, \ldots, n-1$ als Nullstellen von $\Lambda(X)$:

$$
\Lambda(\alpha^{-i}) = 0 \quad \Rightarrow \quad \text{Position } i \text{ ist fehlerhaft}
$$

Dies ist effizient parallelisierbar in Hardware.

### 4. Forney-Algorithmus

Nachdem $\mathcal{E}$ bekannt ist, müssen die Fehlerwerte $e_j \in \mathbb{F}_q$ für $j \in \mathcal{E}$ bestimmt werden.

Definiere das **Error Evaluator Polynomial** $\Omega(X) \in \mathbb{F}_q[X]$ durch die Schlüsselgleichung:

$$
S(X) \cdot \Lambda(X) \equiv \Omega(X) \pmod{X^{2t}}
$$

wobei $S(X) := \sum_{i=1}^{2t} S_i X^{i-1}$ das Syndrompolynom ist und $\deg(\Omega) < \deg(\Lambda)$.

Der **Forney-Algorithmus** liefert dann für jedes $j \in \mathcal{E}$:

$$
e_j = -\frac{\Omega(\alpha^{-j})}{\Lambda'(\alpha^{-j})}
$$

Hierbei ist $\Lambda'(X) = \frac{d}{dX}\Lambda(X)$ die formale Ableitung (im Sinne von $\frac{d}{dX}X^n = nX^{n-1}$ mit $n \in \mathbb{F}_q$).

---

## Eigenschaften

### Minimaldistanz und MDS-Eigenschaft

**Definition (Hamming-Distanz):** Für $\mathbf{x}, \mathbf{y} \in \mathbb{F}_q^n$ ist die **Hamming-Distanz**:

$$
d_H(\mathbf{x}, \mathbf{y}) := |\{i \in \{0, \ldots, n-1\} : x_i \neq y_i\}|
$$

**Definition (Minimaldistanz eines Codes):** Die **Minimaldistanz** eines Codes $\mathcal{C} \subseteq \mathbb{F}_q^n$ ist:

$$
d_{\min}(\mathcal{C}) := \min\{d_H(\mathbf{c}, \mathbf{c}') : \mathbf{c}, \mathbf{c}' \in \mathcal{C}, \mathbf{c} \neq \mathbf{c}'\}
$$

Für lineare Codes gilt äquivalent $d_{\min} = \min\{|\mathrm{supp}(\mathbf{c})| : \mathbf{c} \in \mathcal{C}, \mathbf{c} \neq \mathbf{0}\}$, wobei $\mathrm{supp}(\mathbf{c}) := \{i : c_i \neq 0\}$.

**Satz (Singleton-Schranke):** Für jeden $[n, k]$-Code $\mathcal{C}$ über $\mathbb{F}_q$ gilt:

$$
d_{\min}(\mathcal{C}) \leq n - k + 1
$$

**Beweis:** Projiziere $\mathcal{C}$ auf die ersten $k-1$ Koordinaten. Das Bild hat $\leq q^{k-1}$ Elemente, aber $|\mathcal{C}| = q^k$. Nach Schubfachprinzip gibt es $\mathbf{c} \neq \mathbf{c}' \in \mathcal{C}$ mit gleichen ersten $k-1$ Koordinaten. Also $d_H(\mathbf{c}, \mathbf{c}') \leq n - (k-1) = n - k + 1$. $\square$

**Definition (MDS-Code):** Ein Code heißt **MDS (Maximum Distance Separable)**, wenn die Singleton-Schranke mit Gleichheit erreicht wird.

**Satz:** Der Reed-Solomon-Code ist MDS mit:

$$
d_{\min}(\mathcal{C}) = n - k + 1
$$

**Beweis:** Sei $\mathbf{c} \in \mathcal{C}$ mit $\mathbf{c} \neq \mathbf{0}$. Dann ist $\mathbf{c} = \mathrm{Enc}(\mathbf{m})$ für ein $\mathbf{m} \neq \mathbf{0}$, also $m(X) \neq 0$.

Das Polynom $m(X)$ hat Grad $\leq k-1$, also höchstens $k-1$ Nullstellen in $\mathbb{F}_q$.

Die Anzahl der Nullpositionen von $\mathbf{c}$ (d.h. $|\{i : c_i = 0\}|$) ist gleich der Anzahl der Nullstellen von $m(X)$ in $D = \{\alpha^0, \ldots, \alpha^{n-1}\}$, also $\leq k-1$.

Somit $|\mathrm{supp}(\mathbf{c})| \geq n - (k-1) = n - k + 1$. Mit der Singleton-Schranke folgt $d_{\min} = n - k + 1$. $\square$

**Korrekturfähigkeit:** Ein Code mit Minimaldistanz $d$ kann bis zu $t = \lfloor (d-1)/2 \rfloor$ Fehler korrigieren.

**Warum genau $t = \lfloor (d-1)/2 \rfloor$?**

**Geometrische Sichtweise (Kugelpackung):**

Definiere die **Hamming-Kugel** mit Radius $r$ um einen Vektor $\mathbf{x}$:

$$
B_r(\mathbf{x}) := \{\mathbf{y} \in \mathbb{F}_q^n : d_H(\mathbf{x}, \mathbf{y}) \leq r\}
$$

Das sind alle Vektoren, die sich in höchstens $r$ Positionen von $\mathbf{x}$ unterscheiden.

**Satz:** Seien $\mathbf{c}, \mathbf{c}' \in \mathcal{C}$ zwei verschiedene Codeworte. Dann sind die Kugeln $B_t(\mathbf{c})$ und $B_t(\mathbf{c}')$ disjunkt, wenn $t \leq \lfloor (d-1)/2 \rfloor$.

**Beweis:** Angenommen $\mathbf{r} \in B_t(\mathbf{c}) \cap B_t(\mathbf{c}')$. Dann:
$$
d_H(\mathbf{c}, \mathbf{c}') \leq d_H(\mathbf{c}, \mathbf{r}) + d_H(\mathbf{r}, \mathbf{c}') \leq t + t = 2t
$$
(Dreiecksungleichung für Hamming-Distanz)

Wenn $t \leq \lfloor (d-1)/2 \rfloor$, dann $2t \leq d - 1 < d \leq d_H(\mathbf{c}, \mathbf{c}')$. Widerspruch! $\square$

**Dekodierung als "nächster Nachbar":**

```
                    B_t(c)              B_t(c')
                   ╭──────╮            ╭──────╮
                  ╱        ╲          ╱        ╲
                 │    c ●   │        │   ● c'   │
                 │      ↖   │        │          │
                 │       r  │        │          │
                  ╲   ●    ╱          ╲        ╱
                   ╰──────╯            ╰──────╯
                   
    Wenn r höchstens t Fehler hat, liegt r in genau einer Kugel.
    → Eindeutige Dekodierung zu c möglich.
```

**Warum nicht mehr als $t$ Fehler?**

Wenn $\mathbf{r}$ genau $t+1$ Fehler hat (relativ zu $\mathbf{c}$), könnte es ein anderes Codewort $\mathbf{c}'$ geben mit $d_H(\mathbf{r}, \mathbf{c}') \leq t$. Dann wäre unklar, ob $\mathbf{c}$ oder $\mathbf{c}'$ gesendet wurde.

**Was bedeutet "korrigieren"?**

Bei $\leq t$ Fehlern gilt:
1. Das empfangene $\mathbf{r}$ liegt in der Kugel $B_t(\mathbf{c})$ um das gesendete Codewort
2. Da die Kugeln disjunkt sind, ist $\mathbf{c}$ das **eindeutig nächste** Codewort zu $\mathbf{r}$
3. Der Decoder kann $\mathbf{c}$ identifizieren und damit $\mathbf{e} = \mathbf{r} - \mathbf{c}$ berechnen

**Für RS-Codes:** Mit $d = n - k + 1$ ergibt sich:

$$
t = \left\lfloor \frac{d - 1}{2} \right\rfloor = \left\lfloor \frac{n - k}{2} \right\rfloor
$$

### Erasure-Korrektur

- Bis zu $2t$ **Auslöschungen** (bekannte Fehlerpositionen) korrigierbar
- Beliebige Kombinationen möglich: $2e + s \leq 2t$ für $e$ Fehler und $s$ Auslöschungen
- Bei reinen Auslöschungen reduziert sich die Dekodierung auf Polynominterpolation

### Burst-Fehler-Resistenz

Ein einzelner Symbolfehler in $\mathbb{F}_{2^m}$ entspricht bis zu $m$ Bitfehlern. Dies macht RS-Codes ideal für Kanäle mit geclusterten Fehlern (z.B. CDs, DVDs, QR-Codes).

---

## Anwendungen in der Kryptographie

### 1. Secret Sharing (Shamir)

Shamirs Secret Sharing basiert direkt auf Polynominterpolation über endlichen Körpern – die mathematische Grundlage ist identisch mit RS-Codes:

- Geheimnis $s$ ist $p(0)$ eines zufälligen Polynoms vom Grad $t-1$
- Shares sind Evaluationen $(i, p(i))$ an verschiedenen Punkten
- Jede Teilmenge von $t$ Shares rekonstruiert $p(X)$ via Lagrange-Interpolation

### 2. Verifiable Secret Sharing

Die RS-Struktur ermöglicht Konsistenzprüfungen ohne das Geheimnis zu enthüllen (z.B. Feldman VSS, Pedersen VSS).

### 3. STARKs und zkSNARKs

Reed-Solomon Codes sind fundamental für moderne Zero-Knowledge-Proof-Systeme:

#### Low Degree Testing (FRI-Protokoll)

**Setting:** Sei $\mathbb{F}$ ein endlicher Körper und $D \subset \mathbb{F}$ eine multiplikative Untergruppe mit $|D| = 2^\ell$ (z.B. die Menge der $2^\ell$-ten Einheitswurzeln). Sei $\rho \in (0,1)$ die **Rate** und $d := \rho \cdot |D|$ der maximale Polynomgrad.

**Problem (Low Degree Testing):** Gegeben eine Funktion $f: D \to \mathbb{F}$ (als Orakel), entscheide, ob $f$ die Einschränkung eines Polynoms $p(X) \in \mathbb{F}[X]$ mit $\deg(p) < d$ ist.

Das **FRI-Protokoll** (Fast Reed-Solomon IOP of Proximity) löst dieses Problem:

**Schritt 1 (Commit):** Der Prover sendet einen Merkle-Baum-Commitment auf die Werte $(f(\omega^0), f(\omega^1), \ldots, f(\omega^{|D|-1}))$, wobei $\omega$ ein Erzeuger von $D$ ist.

**Schritt 2 (Fold):** In Runde $i$ wählt der Verifier ein zufälliges $\beta_i \in \mathbb{F}$. Der Prover berechnet:

$$
f^{(i+1)}(y) := \frac{f^{(i)}(\sqrt{y}) + f^{(i)}(-\sqrt{y})}{2} + \beta_i \cdot \frac{f^{(i)}(\sqrt{y}) - f^{(i)}(-\sqrt{y})}{2\sqrt{y}}
$$

Die neue Funktion $f^{(i+1)}$ lebt auf der Domäne $D^{(i+1)} := \{x^2 : x \in D^{(i)}\}$ mit $|D^{(i+1)}| = |D^{(i)}|/2$.

**Schritt 3 (Query):** Der Verifier wählt zufällige Indizes und prüft Konsistenz zwischen aufeinanderfolgenden Schichten.

**Sicherheit:** Falls $f$ Hamming-Distanz $> \delta \cdot |D|$ von allen Polynomen vom Grad $< d$ hat, wird dies mit Wahrscheinlichkeit $\geq 1 - \varepsilon$ erkannt. Dies folgt aus der MDS-Eigenschaft: Die Menge aller Evaluationen von Grad-$<d$-Polynomen auf $D$ bildet einen RS-Code mit Distanz $|D| - d + 1$.

#### Polynomial Commitment Schemes

RS-basierte Commitments ermöglichen:
- Commitment auf ein Polynom $p(X)$
- Öffnung an beliebigen Punkten $p(z)$ mit Beweis
- Soundness durch RS-Distanz garantiert

### 4. Data Availability Sampling (Blockchain)

Für Ethereum Danksharding und ähnliche Systeme:

- Daten werden als RS-Codewort kodiert
- Nodes samplen zufällige Chunks
- Mit hoher Wahrscheinlichkeit: Wenn genug Chunks verfügbar, sind alle Daten rekonstruierbar
- Basiert auf: Ein RS-Codewort, das an $> n-k$ Positionen korrekt ist, kann eindeutig dekodiert werden

### 5. Fehlertolerante MPC

In Multi-Party Computation:
- Shares werden RS-kodiert verteilt
- Bis zu $t$ byzantinische Parteien können toleriert werden
- Rekonstruktion durch RS-Dekodierung mit Fehlerkorrektur

---

## Algebraisch-geometrische Verallgemeinerung

*Dieser Abschnitt setzt Grundkenntnisse in algebraischer Geometrie voraus.*

RS-Codes lassen sich als Spezialfall einer allgemeineren Konstruktion verstehen:

**Setup:** Sei $\mathcal{X}$ eine glatte, projektive, absolut irreduzible Kurve über $\mathbb{F}_q$ vom **Genus** $g \geq 0$. Der Genus ist eine topologische Invariante; intuitiv: die Anzahl der "Löcher" der Kurve.

**Beispiele:**
- $\mathbb{P}^1$ (projektive Gerade): $g = 0$
- Elliptische Kurven: $g = 1$
- Hyperelliptische Kurven $y^2 = f(x)$ mit $\deg(f) = 2g+1$: Genus $g$

**Konstruktion (AG-Code):** Seien $P_1, \ldots, P_n \in \mathcal{X}(\mathbb{F}_q)$ paarweise verschiedene rationale Punkte. Sei $D := P_1 + \cdots + P_n$ der zugehörige **Divisor** (formale Summe von Punkten). Sei $G$ ein weiterer Divisor mit $\mathrm{supp}(G) \cap \{P_1, \ldots, P_n\} = \emptyset$.

Der **Riemann-Roch-Raum** $L(G)$ besteht aus rationalen Funktionen $f$ auf $\mathcal{X}$ mit $(f) + G \geq 0$ (Polordnungen durch $G$ beschränkt), plus der Nullfunktion:

$$
L(G) := \{f \in \mathbb{F}_q(\mathcal{X})^* : (f) + G \geq 0\} \cup \{0\}
$$

Der **AG-Code** ist:

$$
C_L(D, G) := \{(f(P_1), \ldots, f(P_n)) : f \in L(G)\} \subseteq \mathbb{F}_q^n
$$

**Parameter (via Riemann-Roch):**
- Dimension: $k = \dim_{\mathbb{F}_q} L(G) \geq \deg(G) + 1 - g$ (mit Gleichheit für $\deg(G) > 2g - 2$)
- Minimaldistanz: $d \geq n - \deg(G)$

**Spezialisierung zu RS:** Für $\mathcal{X} = \mathbb{P}^1$ (also $g = 0$) und geeignete Wahl von $D$, $G$ erhält man exakt den Reed-Solomon-Code.

**Asymptotik:** Die **Drinfeld-Vladut-Schranke** besagt $|\mathcal{X}(\mathbb{F}_q)| \leq q - 1 + 2g\sqrt{q}$. Kurven, die diese Schranke erreichen (z.B. über Türme von Funktionenkörpern), liefern asymptotisch gute Codes, die die **Gilbert-Varshamov-Schranke** übertreffen.

---

## Implementierungsaspekte

### Körperarithmetik in $\mathbb{F}_{2^8}$

Für praktische Anwendungen (QR-Codes, CD/DVD):

- Addition: XOR
- Multiplikation: Lookup-Tabellen oder carry-less multiplication (PCLMULQDQ)
- Irreduzibles Polynom für $\mathbb{F}_{2^8}$: typisch $x^8 + x^4 + x^3 + x^2 + 1$

### Effiziente FFT-basierte Kodierung

Für große Blocklängen kann die RS-Kodierung via FFT in $O(n \log n)$ erfolgen (statt $O(n^2)$ für naive Evaluation).

---

## Referenzen

- Reed, I.S. & Solomon, G. (1960). "Polynomial Codes over Certain Finite Fields"
- Berlekamp, E.R. (1968). "Algebraic Coding Theory"
- Ben-Sasson et al. (2018). "Fast Reed-Solomon Interactive Oracle Proofs of Proximity"
- Buterin, V. (2024). "Danksharding and Data Availability"
