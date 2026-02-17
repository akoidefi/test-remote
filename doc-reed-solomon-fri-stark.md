# Reed-Solomon, FRI & STARKs: Vom Error-Correcting Code zum Zero-Knowledge Proof

## 1. Reed-Solomon Codes

### 1.1 Grundidee

Ein Reed-Solomon (RS) Code ist ein **fehlerkorrigierender Code**, der auf der Auswertung von Polynomen basiert. Die zentrale Einsicht:

> Ein Polynom vom Grad `d` ist durch `d+1` Punkte eindeutig bestimmt.
> Wenn man es an `n >> d+1` Punkten auswertet, enthält der resultierende Vektor **massive Redundanz**.

### 1.2 Konstruktion

Gegeben:
- Ein endlicher Körper **F_q** (z.B. ein Primkörper F_p)
- Eine Nachricht als Koeffizienten eines Polynoms `f(x)` vom Grad `< k`
- Eine Auswertungsdomäne `D = {α_1, α_2, ..., α_n}` mit `n > k`

Der **RS-Codewort** ist:

```
C(f) = ( f(α_1), f(α_2), ..., f(α_n) )
```

**Parameter:**
- Blocklänge: `n = |D|`
- Dimension (Nachrichtenlänge): `k` (Grad + 1)
- Rate: `ρ = k/n`
- Minimaldistanz: `d_min = n - k + 1` (Singleton-Bound, exakt erreicht = MDS-Code)

### 1.3 Beispiel

Über **F_7** (Zahlen mod 7), Nachricht = `[3, 1, 4]` → Polynom `f(x) = 3 + x + 4x²`

Auswertung an `D = {0, 1, 2, 3, 4, 5, 6}`:

```
f(0) = 3
f(1) = 3 + 1 + 4  = 8  = 1  (mod 7)
f(2) = 3 + 2 + 16 = 21 = 0  (mod 7)
f(3) = 3 + 3 + 36 = 42 = 0  (mod 7)
f(4) = 3 + 4 + 64 = 71 = 1  (mod 7)
f(5) = 3 + 5 + 100= 108= 3  (mod 7)
f(6) = 3 + 6 + 144= 153= 6  (mod 7)
```

Codewort: `[3, 1, 0, 0, 1, 3, 6]`

- Nachricht: 3 Symbole (k=3)
- Codewort: 7 Symbole (n=7)
- Rate: ρ = 3/7
- Minimaldistanz: 7 - 3 + 1 = **5** → kann bis zu 2 Fehler korrigieren

### 1.4 Warum RS-Codes besonders sind

| Eigenschaft | Bedeutung |
|---|---|
| **MDS** (Maximum Distance Separable) | Erreicht die theoretische Maximal-Distanz (Singleton-Bound) |
| **Algebraische Struktur** | Basiert auf Polynomen → effiziente Algorithmen (FFT) |
| **Burst-Fehler-Korrektur** | Besonders gut bei zusammenhängenden Fehlern |
| **Flexible Parameter** | Rate ρ frei wählbar |

### 1.5 Dekodierung

- **Eindeutige Dekodierung**: Bis zu `⌊(d_min-1)/2⌋` Fehler korrigierbar (Berlekamp-Welch)
- **Listen-Dekodierung**: Mehr Fehler korrigierbar, gibt Liste möglicher Nachrichten (Sudan, Guruswami-Sudan)
- **Proximity Testing**: Nicht dekodieren, sondern nur prüfen ob ein Wort *nahe* am Code ist → **das ist FRI!**

---

## 2. Von Reed-Solomon zu FRI

### 2.1 Das Proximity-Problem

Die Schlüsselfrage für ZK-Proofs:

> **Reed-Solomon Proximity Testing:**
> Gegeben eine Funktion `f: D → F`, ist `f` "nahe" an einem RS-Codewort?
> D.h., gibt es ein Polynom `p(x)` vom Grad `< k`, sodass `f` und die Auswertung von `p` an höchstens `δ` Stellen differieren?

Naiv müsste man das gesamte Polynom rekonstruieren → `O(n log²n)`.
FRI löst das in **O(n)** mit logarithmisch vielen Interaktionsrunden.

### 2.2 FRI: Fast Reed-Solomon IOP of Proximity

**FRI** (Ben-Sasson, Bentov, Horesh, Riabzev, 2018) ist ein **Interactive Oracle Proof (IOP)** für RS-Proximity-Testing.

#### Kernidee: Grad-Reduktion durch "Folding"

Ein Polynom `f(x)` vom Grad `< d` kann zerlegt werden in:

```
f(x) = f_even(x²) + x · f_odd(x²)
```

wobei `f_even` und `f_odd` Grad `< d/2` haben.

Für ein zufälliges `α ∈ F` (vom Verifier gewählt) definiere:

```
f'(y) = f_even(y) + α · f_odd(y)
```

**Beobachtung:** `f'` hat Grad `< d/2`, und wenn die Auswertung von `f` nahe an einem RS-Codewort war, dann ist die Auswertung von `f'` nahe an einem RS-Codewort mit halbem Grad.

#### Der Trick mit der Domäne

Wenn `D` eine **multiplikative Untergruppe** der Ordnung `n` ist (also `D = {ω⁰, ω¹, ..., ω^(n-1)}` für eine primitive n-te Einheitswurzel `ω`), dann:

```
D² = {x² : x ∈ D} hat Größe n/2
```

weil `x²  = (-x)²`, und in einer Gruppe der Ordnung n gilt `-x = ω^(n/2) · x`.

Das heißt: Die neue Funktion `f'` lebt auf einer Domäne der **halben Größe**.

### 2.3 FRI-Protokoll im Detail

```
COMMIT-Phase:

    Prover hat f₀: D₀ → F  (behauptet: nahe an Polynom vom Grad < d)

    Runde 1:
        Verifier sendet zufälliges α₁
        Prover berechnet f₁: D₁ → F  mit |D₁| = |D₀|/2
            f₁(y) = (f₀(√y) + f₀(-√y))/2 + α₁ · (f₀(√y) - f₀(-√y))/(2√y)
        Prover committed f₁ (z.B. via Merkle-Baum)

    Runde 2:
        Verifier sendet zufälliges α₂
        Prover berechnet f₂: D₂ → F  mit |D₂| = |D₁|/2
        ...

    Nach log₂(d) Runden:
        f_final ist eine Konstante (Grad 0)
        Prover sendet diese Konstante direkt

QUERY-Phase:

    Verifier wählt zufällige Positionen und prüft Konsistenz:
    Für jede Position x in D₀:
        - Liest f₀(x) und f₀(-x)
        - Berechnet was f₁(x²) sein sollte
        - Liest tatsächliches f₁(x²) aus dem Commitment
        - Prüft Gleichheit
    Wiederholt für f₁ → f₂, etc.
```

### 2.4 Komplexität

| Aspekt | Komplexität |
|---|---|
| Prover-Zeit | O(n log n) |
| Verifier-Zeit | O(n) oder O(log²n) mit Merkle |
| Proof-Größe | O(log²n) |
| Runden | O(log n) |
| Soundness-Error | pro Query: ≈ max(ρ^(1/2), 1-δ) |

### 2.5 Anschauliches Bild

```
Grad < d        Grad < d/2       Grad < d/4    ...    Grad 0
f₀: D₀→F  --α₁-->  f₁: D₁→F  --α₂-->  f₂: D₂→F  --->  Konstante
|D₀| = n       |D₁| = n/2       |D₂| = n/4           |D_k| = 1

Jede Runde:
  - Domäne halbiert sich     (Squaring Map: x ↦ x²)
  - Grad halbiert sich       (Linearkombination mit α)
  - Commitment (Merkle-Baum) auf neue Auswertung
```

---

## 3. STARKs: Wo FRI reinpasst

### 3.1 STARK-Überblick

**STARK** = **S**calable **T**ransparent **AR**gument of **K**nowledge

Ein STARK beweist: "Ich kenne einen Execution Trace, der eine bestimmte Berechnung korrekt ausführt."

```
                    ┌─────────────────────────────────┐
                    │         STARK-Pipeline           │
                    │                                  │
  Berechnung ──►   │  1. Arithmetisierung              │
                    │     (Trace → Polynome)            │
                    │                                  │
                    │  2. Constraint-Polynome           │
                    │     (AIR / RAP)                   │
                    │                                  │
                    │  3. Composition Polynomial        │
                    │     (Alle Constraints → 1 Poly)   │
                    │                                  │
                    │  4. FRI                           │
                    │     (Beweise niedrigen Grad)      │
                    │                                  │
                    └───────────────┬──────────────────┘
                                    │
                                    ▼
                              Proof (π)
```

### 3.2 Schritt für Schritt

#### Schritt 1: Arithmetisierung

Der Execution Trace (z.B. Register-Werte über `T` Zeitschritte) wird als Polynom kodiert:

```
Trace:  [a₀, a₁, a₂, ..., a_{T-1}]

→ Polynom t(x) mit t(ωⁱ) = aᵢ  für i = 0, ..., T-1

  (Interpolation über die Domäne D = {ω⁰, ω¹, ..., ω^(T-1)})
```

#### Schritt 2: Constraint-Polynome

Für jede Berechnungsregel (z.B. Fibonacci: `a_{i+2} = a_{i+1} + a_i`):

```
C(x) = t(ω²·x) - t(ω·x) - t(x)

Wenn der Trace korrekt ist, dann C(ωⁱ) = 0 für alle i.
→ C(x) ist teilbar durch den Vanishing Polynomial Z_D(x) = ∏(x - ωⁱ)
```

Definiere den **Quotienten:**

```
Q(x) = C(x) / Z_D(x)
```

Wenn der Trace korrekt ist, ist `Q(x)` ein Polynom (keine Polstellen).
Und sein Grad ist bekannt: `deg(Q) = deg(C) - deg(Z_D)`.

#### Schritt 3: Composition Polynomial

Mehrere Constraints werden mit zufälligen Gewichten `β_i` kombiniert:

```
CP(x) = β₁ · Q₁(x) + β₂ · Q₂(x) + ... + β_m · Q_m(x)
```

**Die zentrale Behauptung reduziert sich auf:**
> `CP(x)` ist ein Polynom vom Grad `< d_max`.

#### Schritt 4: FRI beweist den niedrigen Grad

Genau hier kommt FRI ins Spiel:

```
Prover evaluiert CP(x) auf einer erweiterten Domäne D* (|D*| = ρ⁻¹ · d_max)
     → Das ist ein Reed-Solomon Codewort (wenn CP wirklich Grad < d_max hat)

FRI beweist: Die Auswertung ist nahe an einem RS-Codewort
     → Also ist CP ein Polynom niedrigen Grades
     → Also sind die Constraint-Quotienten Polynome
     → Also sind die Constraints erfüllt
     → Also ist der Trace korrekt
```

### 3.3 Warum "Transparent"?

STARKs brauchen **kein Trusted Setup** (im Gegensatz zu Groth16/SNARKs):

| | STARK | SNARK (Groth16) |
|---|---|---|
| Setup | Transparent (nur Hash-Funktion) | Trusted Setup (toxischer Abfall) |
| Annahme | Kollisionsresistenz von Hash | Bilineare Paarungen, Knowledge-of-Exponent |
| Post-Quantum | Ja (nur Hashes) | Nein (diskrete Logarithmen) |
| Proof-Größe | ~100-400 KB | ~200 Bytes |
| Verifier-Zeit | O(log²n) | O(1) (3 Pairings) |

### 3.4 Der Zusammenhang als Diagramm

```
Reed-Solomon Code
    │
    │  "Ist diese Funktion nahe an
    │   einem Codewort (= niedriggradiges Polynom)?"
    │
    ▼
FRI (Proximity Test)
    │
    │  "Das Composition Polynomial hat
    │   niedrigen Grad → Constraints erfüllt"
    │
    ▼
STARK
    │
    │  "Die Berechnung wurde korrekt
    │   ausgeführt, Zero-Knowledge"
    │
    ▼
Verifizierbarer Beweis
```

---

## 4. Technische Details

### 4.1 Soundness von FRI

Die Soundness von FRI hängt ab von:

1. **Johnson-Bound**: Für einen RS-Code mit Rate ρ ist die Johnson-Distanz:
   ```
   δ_J = 1 - √ρ
   ```

2. **Proximity-Parameter**: FRI ist sound für `δ < δ_J`. Bei `ρ = 1/4`:
   ```
   δ_J = 1 - √(1/4) = 1 - 1/2 = 1/2
   ```
   → Kann bis zu 50% korrumpierte Positionen erkennen.

3. **Pro Query Soundness-Error**: Ungefähr `max(1/|F|, ρ^(1/4))` in neueren Analysen (DEEP-FRI).

4. **Gesamter Soundness-Error**: Nach `t` Queries: `ε^t` → exponentieller Abfall.

### 4.2 DEEP-FRI (Erweiterung)

DEEP-FRI (Domain Extending for Eliminating Pretenders) verbessert FRI:

- Verifier wählt zufälligen Punkt `z ∉ D`
- Prover öffnet `f(z)` → eliminiert "Pretender"-Polynome
- Bessere Soundness-Bounds
- Verwendet in: StarkWare (Cairo/STARK), Plonky2, Winterfell

### 4.3 Blow-Up Factor

Der **Blow-Up Factor** (= 1/ρ) bestimmt den Trade-off:

```
Blow-Up = |Evaluation Domain| / |Trace Domain| = n / k = 1/ρ
```

| Blow-Up | Rate ρ | Proof-Größe | Prover-Kosten | Security |
|---|---|---|---|---|
| 2 | 1/2 | Kleiner | Schneller | Schwächer |
| 4 | 1/4 | Mittel | Mittel | Standard |
| 8 | 1/8 | Größer | Langsamer | Stärker |
| 16 | 1/16 | Sehr groß | Sehr langsam | Sehr stark |

Typisch in der Praxis: Blow-Up = 4 oder 8.

---

## 5. Implementierungen in der Praxis

### 5.1 StarkWare (Cairo / Stone Prover)

- Verwendet STARK mit FRI über einem großen Primkörper (Felt252: p = 2²⁵¹ + 17·2¹⁹² + 1)
- AIR (Algebraic Intermediate Representation) für Constraints
- DEEP-FRI mit Blow-Up 4-16
- Einsatz: StarkNet, StarkEx (dYdX, Immutable X)

### 5.2 Plonky2 / Plonky3 (Polygon)

- FRI über dem Goldilocks-Feld (p = 2⁶⁴ - 2³² + 1)
- Kombination: PLONK-artiges Constraint-System + FRI statt KZG
- Rekursion: STARK-in-STARK (ein STARK verifiziert einen anderen)
- Extrem schneller Prover durch Field-Arithmetic-Optimierung

### 5.3 Winterfell (Facebook/Noether)

- Rust-Library für STARKs
- RAP (Randomized AIR with Preprocessing)
- Flexible Feld-Wahl

### 5.4 RISC Zero

- STARK für RISC-V Execution Traces
- FRI-basiert
- Rekursiver STARK → finaler SNARK (Groth16) für on-chain Verifikation
- Ähnliches Pattern wie bei Jolt (aber anderer Ansatz für die VM)

---

## 6. Bezug zu WonderJolt

### 6.1 Jolt verwendet KEIN FRI

Jolt (a]a Lasso) basiert auf einem **anderen** Polynomial Commitment Scheme:

| | Jolt/Lasso | STARK |
|---|---|---|
| PCS | Hyrax / Dory (MSM-basiert) | FRI (Hash-basiert) |
| Polynom-Typ | Multilineare Polynome | Univariate Polynome |
| Basis | Elliptische Kurven / IPA | Reed-Solomon Codes |
| Trusted Setup | SRS (strukturiert, aber transparent bei Hyrax) | Keines |
| Post-Quantum | Nein | Ja |

### 6.2 Warum der Vergleich relevant ist

In WonderJolt transpilieren wir den Jolt-Verifier nach Groth16. Der Verifier enthält:
- **Hyrax/Dory IPA** (Inner Product Argument) statt FRI
- **Multilineare Polynome** (über den Boolean-Hypercube) statt univariate
- **Sumcheck-Protokoll** statt FRI-Folding

Aber die **Grundidee** ist verwandt:
- FRI: "Beweis dass eine Funktion nahe an einem niedriggradigen univariaten Polynom ist"
- Sumcheck: "Beweis dass die Summe eines multilinearen Polynoms einen bestimmten Wert hat"

Beide reduzieren eine globale Aussage auf lokale Prüfungen.

---

## 7. Zusammenfassung

```
Reed-Solomon Code
    = Polynom-Auswertung als fehlerkorrigierender Code
    = Redundanz durch Überabtastung (n >> k Punkte)
    ↓
FRI (Fast RS IOP of Proximity)
    = Effizienter Test: "Ist f nahe an einem niedriggradigen Polynom?"
    = Folding: Grad halbiert sich in jeder Runde
    = O(log n) Runden, O(n) Prover, O(log²n) Verifier
    ↓
STARK
    = Berechnung → Trace → Polynome → Constraints → FRI
    = Transparent (kein Trusted Setup)
    = Post-Quantum sicher
    = Große Proofs, schneller Prover

Die Kette: Korrekte Berechnung
    ↔ Constraints erfüllt
    ↔ Quotienten sind Polynome
    ↔ Composition Polynomial hat niedrigen Grad
    ↔ Auswertung ist RS-Codewort
    ↔ FRI akzeptiert
```
