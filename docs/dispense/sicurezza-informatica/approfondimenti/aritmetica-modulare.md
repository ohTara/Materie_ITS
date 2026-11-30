---
title: "Approfondimento — Aritmetica Modulare: Base per RSA, DH, ECC"
subject: "Sicurezza Informatica"
module: "approfondimenti/aritmetica-modulare"
tags: [sicurezza, aritmetica-modulare, teoria-numeri, rsa, dh, ecc, gf]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/Approfondimenti e bibliografia/AritmeticaModulare ITS.pdf"
parent_moc: "[[_MOC]]"
---

# Approfondimento — Aritmetica Modulare: Base per RSA, DH, ECC

> **Abstract** — L'aritmetica modulare è il fondamento matematico di **RSA**, **Diffie-Hellman**, **ECC** e **AES** (campi di Galois). Questo modulo copre: congruenze, anelli/campi, inverso moltiplicativo, teorema di Eulero/Fermat, Teorema Cinese del Resto (CRT), generatori/ordini, logaritmo discreto, campi finiti $GF(p)$ e $GF(2^m)$.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Operare con **congruenze** e classi di resto $\mathbb{Z}_n$
- Calcolare **inverso moltiplicativo** con Algoritmo di Euclide Esteso
- Applicare **Teorema di Eulero** ($a^{\phi(n)} \equiv 1 \pmod n$) e **Piccolo Teorema di Fermat**
- Usare **CRT** per calcoli paralleli (RSA decryption 4x speedup)
- Comprendere **ordini** e **generatori** in $\mathbb{Z}_p^*$ (DH)
- Lavorare in **campi finiti** $GF(p)$ e $GF(2^m)$ (AES, ECC)

---

## 📖 Teoria

### 1. Congruenze e Classi di Resto

**Definizione**: $a \equiv b \pmod n \iff n \mid (a - b)$

**Proprietà** (compatibilità con operazioni):
- Se $a \equiv b \pmod n$ e $c \equiv d \pmod n$:
  - $a + c \equiv b + d \pmod n$
  - $a - c \equiv b - d \pmod n$
  - $a \cdot c \equiv b \cdot d \pmod n$
  - $a^k \equiv b^k \pmod n$ per $k \in \mathbb{N}$

**Classi di resto**: $\mathbb{Z}_n = \{[0], [1], ..., [n-1]\}$ con $+_n, \times_n$ forma un **anello commutativo**.

### 2. Inverso Moltiplicativo e Algoritmo di Euclide Esteso

$a \in \mathbb{Z}_n$ ha inverso $\iff \gcd(a, n) = 1$ (cioè $a \in \mathbb{Z}_n^*$)

**Euclide Esteso**: Trova $x, y$ t.c. $ax + ny = \gcd(a, n)$
- Se $\gcd(a, n) = 1$ → $ax \equiv 1 \pmod n$ → $x = a^{-1}$

```python
def egcd(a: int, b: int) -> tuple[int, int, int]:
    """Restituisce (g, x, y) t.c. a*x + b*y = g = gcd(a, b)"""
    if b == 0:
        return (a, 1, 0)
    g, x1, y1 = egcd(b, a % b)
    return (g, y1, x1 - (a // b) * y1)

def modinv(a: int, n: int) -> int:
    g, x, _ = egcd(a, n)
    if g != 1:
        raise ValueError(f"Nessun inverso: gcd({a}, {n}) = {g}")
    return x % n

# Esempio: 17^-1 mod 3233 (RSA toy)
print(modinv(17, 3233))  # 2753
```

### 3. Teorema di Eulero e Piccolo Teorema di Fermat

| Teorema | Formula | Condizioni |
|---|---|---|
| **Eulero** | $a^{\phi(n)} \equiv 1 \pmod n$ | $\gcd(a, n) = 1$ |
| **Fermat** | $a^{p-1} \equiv 1 \pmod p$ | $p$ primo, $p \nmid a$ |
| **Fermat (forma estesa)** | $a^p \equiv a \pmod p$ | $p$ primo, $\forall a$ |

**Funzione $\phi$ di Eulero**:
- $\phi(p) = p-1$ per $p$ primo
- $\phi(p^k) = p^k - p^{k-1} = p^{k-1}(p-1)$
- $\phi(mn) = \phi(m)\phi(n)$ se $\gcd(m,n)=1$ (moltiplicativa)
- $\phi(pq) = (p-1)(q-1)$ per $p,q$ primi distinti → **RSA**

**Applicazione RSA**: $ed \equiv 1 \pmod{\phi(n)}$ → $ed = 1 + k\phi(n)$
$m^{ed} = m^{1+k\phi(n)} = m \cdot (m^{\phi(n)})^k \equiv m \cdot 1^k \equiv m \pmod n$

### 4. Teorema Cinese del Resto (CRT)

**Teorema**: Sistema
$$
\begin{cases}
x \equiv a_1 \pmod{n_1} \\
x \equiv a_2 \pmod{n_2} \\
\vdots \\
x \equiv a_k \pmod{n_k}
\end{cases}
$$
ha soluzione unica modulo $N = n_1 n_2 \cdots n_k$ se $n_i$ a due a due coprimi.

**Costruzione esplicita**:
$$ x = \sum_{i=1}^k a_i \cdot N_i \cdot N_i^{-1} \pmod N $$
dove $N_i = N/n_i$ e $N_i^{-1}$ è inverso di $N_i$ modulo $n_i$.

**Applicazione RSA-CRT** (già visto Modulo 06):
- $n = pq$, calcola modulo $p$ e $q$ (1024-bit) invece che modulo $n$ (2048-bit)
- Speedup $\approx 4\times$

### 5. Gruppo Moltiplicativo $\mathbb{Z}_n^*$ e Generatori

$\mathbb{Z}_n^* = \{a \in \mathbb{Z}_n : \gcd(a,n)=1\}$, ordine $\phi(n)$

**Ordine di un elemento**: $\operatorname{ord}_n(a) = \min\{k > 0 : a^k \equiv 1 \pmod n\}$
- **Lagrange**: $\operatorname{ord}_n(a) \mid \phi(n)$

**Generatore (radice primitiva)**: $g$ t.c. $\operatorname{ord}_n(g) = \phi(n)$
- Esiste $\iff n \in \{2, 4, p^k, 2p^k\}$ con $p$ primo dispari
- Per $p$ primo: $\mathbb{Z}_p^*$ **ciclico** → esistono $\phi(p-1)$ generatori

**Safe Prime**: $p = 2q + 1$ con $q$ primo
- $\mathbb{Z}_p^*$ ha ordine $2q$
- Sottogruppi: ordine $1$ ($\{1\}$), $2$ ($\{1, -1\}$), $q$, $2q$
- $g=2$ genera spesso sottogruppo ordine $q$ (usato in DH RFC 7919)

### 6. Logaritmo Discreto (DLP)

**Problema**: Dato $g, h \in \mathbb{Z}_p^*$, trova $x$ t.c. $g^x \equiv h \pmod p$

**Algoritmi**:
| Algoritmo | Complessità | Note |
|---|---|---|
| **Brute force** | $O(p)$ | Impraticabile |
| **Baby-step Giant-step** (Shanks) | $O(\sqrt{p})$ tempo, $O(\sqrt{p})$ spazio | Meet-in-the-middle |
| **Pollard's Rho** | $O(\sqrt{p})$ tempo, $O(1)$ spazio | Randomizzato, parallellizzabile |
| **Pohlig-Hellman** | $O(\sum \sqrt{q_i})$ | Se ordine $g$ ha fattori piccoli $q_i$ → **usa safe prime!** |
| **Index Calculus** | $L_p[1/2]$ sub-esponenziale | $\mathbb{Z}_p^*$ solo |
| **Number Field Sieve (NFS)** | $L_p[1/3]$ | $\mathbb{Z}_p^*$, record fattorizzazione/DLP |

> [!NOTE] **DLP in Curve Ellittiche (ECDLP)**
> Gruppo = punti su curva $E(\mathbb{F}_p)$
> **Nessun algoritmo sub-esponenziale noto** (eccetto curve deboli)
> Complessità best-known: $O(\sqrt{n})$ (Pollard's Rho) → **stessa sicurezza con chiavi molto più corte** (256 bit vs 3072 bit)

### 7. Campi Finiti (Galois Fields)

#### $GF(p)$ — Campo Primo
- Elementi: $\{0, 1, ..., p-1\}$
- Operazioni: $+_p, \times_p$
- **Tutto** funziona come $\mathbb{Z}_p$ (è un campo $\iff p$ primo)

#### $GF(2^m)$ — Campo Estensione Binario (AES, ECC binarie)
- Elementi: polinomi grado $< m$ coefficienti in $\{0,1\}$
- Addizione: XOR coefficienti (degree-wise mod 2)
- Moltiplicazione: polinomiale modulo **polinomio irriducibile** grado $m$

**AES usa $GF(2^8)$** con polinomio irriducibile:
$$ m(x) = x^8 + x^4 + x^3 + x + 1 \quad (\text{esadecimale: } \mathtt{0x11b}) $$

**Moltiplicazione per $x$ (xtime)**:
```python
def xtime(b: int) -> int:
    """Moltiplica per x in GF(2^8) modulo x^8+x^4+x^3+x+1"""
    return ((b << 1) ^ 0x1b) & 0xFF if (b & 0x80) else (b << 1)

# Esempio: 0x57 * 0x02 = xtime(0x57) = 0xae
# 0x57 * 0x03 = xtime(0x57) ^ 0x57 = 0xae ^ 0x57 = 0xf9
```

**Inverso in $GF(2^8)$** (per S-Box AES):
- Esteso Euclide per polinomi
- O tabella precalcolata (256 entry)

### 8. Curve Ellittiche su Campi Finiti

**Equazione Weierstrass breve** (caratteristica $\neq 2,3$):
$$ y^2 = x^3 + ax + b \quad \text{con } 4a^3 + 27b^2 \neq 0 $$

**Punti**: $(x,y)$ soddisfacenti equazione + **punto all'infinito** $\mathcal{O}$ (identità)

**Addizione punti** (legge della corda-e-tangente):
- $P + Q = R$: linea per $P,Q$ interseca curva in $-R$, riflessione asse x
- $P + P = 2P$: tangente in $P$

**Scalar multiplication**: $k \cdot P = \underbrace{P + P + \cdots + P}_{k \text{ volte}}$
- **Double-and-add** (binario): $O(\log k)$ addizioni
- **Montgomery ladder** (X25519): constant-time, solo coordinate $x$

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Euclide Esteso e Inversi
```python
# Verifica inversi RSA toy (p=61, q=53, n=3233, phi=3120, e=17, d=2753)
assert (17 * 2753) % 3120 == 1

# Calcola d dato e, phi
def compute_d(e: int, phi: int) -> int:
    return modinv(e, phi)

print(f"d = {compute_d(17, 3120)}")  # 2753

# CRT coefficienti
# d_p = d mod (p-1) = 2753 mod 60 = 53
# d_q = d mod (q-1) = 2753 mod 52 = 41
# q_inv = q^-1 mod p = 53^-1 mod 61 = 38
assert modinv(53, 61) == 38
```

### Esercizio 2: Ordini e Generatori in $\mathbb{Z}_p^*$
```python
def order(a: int, p: int) -> int:
    """Ordine di a modulo p (p primo)"""
    if a % p == 0:
        return 0
    phi = p - 1
    # Ordine divide phi
    for d in sorted(divisors(phi)):
        if pow(a, d, p) == 1:
            return d
    return phi

def divisors(n: int) -> list[int]:
    divs = []
    for i in range(1, int(n**0.5) + 1):
        if n % i == 0:
            divs.append(i)
            if i != n // i:
                divs.append(n // i)
    return divs

# Test p=23 (safe prime: 23=2*11+1)
p = 23
print("Ordini in Z_23*:")
for a in range(1, p):
    o = order(a, p)
    if o == p - 1:
        print(f"  {a}: ordine {o} ← GENERATORE")
    elif o in (11, 2, 1):
        print(f"  {a}: ordine {o} (sottogruppo)")

# Generatori: 5, 7, 10, 11, 14, 15, 17, 19, 20, 21, 22 (phi(22)=10 generatori)
```

### Esercizio 3: Aritmetica $GF(2^8)$ per AES
```python
# Polinomio irriducibile: x^8 + x^4 + x^3 + x + 1 = 0x11b
IRRED = 0x11b

def gf_add(a: int, b: int) -> int:
    return a ^ b  # XOR = addizione in GF(2)

def gf_mul(a: int, b: int) -> int:
    """Moltiplicazione in GF(2^8) - Russian peasant"""
    result = 0
    while b:
        if b & 1:
            result ^= a
        b >>= 1
        a = xtime(a)
    return result

def gf_pow(a: int, n: int) -> int:
    result = 1
    while n:
        if n & 1:
            result = gf_mul(result, a)
        a = gf_mul(a, a)
        n >>= 1
    return result

def gf_inv(a: int) -> int:
    """Inverso moltiplicativo: a^(254) per Fermat (2^8-2)"""
    return gf_pow(a, 254)

# Test vettori AES
assert gf_mul(0x57, 0x02) == 0xae
assert gf_mul(0x57, 0x03) == 0xf9
assert gf_mul(0xae, 0x02) == 0x47
assert gf_inv(0x53) == 0xca  # S-Box[0x53] = 0xed, ma inv(0x53) = 0xca
# Nota: S-Box = affine(inv(x)), non solo inv(x)
```

### Esercizio 4: ECDH Scalar Multiplication (Double-and-Add)
```python
# Curva toy: y^2 = x^3 + 2x + 3 mod 97
# Generatore G = (3, 6), ordine n = 5 (per demo)

p = 97
a = 2
b = 3

def point_add(P, Q):
    if P is None: return Q
    if Q is None: return P
    x1, y1 = P
    x2, y2 = Q
    if x1 == x2 and (y1 + y2) % p == 0:
        return None  # P + (-P) = O
    if P == Q:
        # Point doubling
        lam = (3 * x1 * x1 + a) * modinv(2 * y1, p) % p
    else:
        # Point addition
        lam = (y2 - y1) * modinv(x2 - x1, p) % p
    x3 = (lam * lam - x1 - x2) % p
    y3 = (lam * (x1 - x3) - y1) % p
    return (x3, y3)

def scalar_mul(k: int, P):
    """Double-and-add"""
    result = None
    addend = P
    while k:
        if k & 1:
            result = point_add(result, addend)
        addend = point_add(addend, addend)
        k >>= 1
    return result

G = (3, 6)
print(f"G = {G}")
print(f"2G = {scalar_mul(2, G)}")
print(f"3G = {scalar_mul(3, G)}")
print(f"4G = {scalar_mul(4, G)}")
print(f"5G = {scalar_mul(5, G)}")  # Should be None (point at infinity)
```

---

## ❓ Domande di Richiamo

1. **Inverso Modulare**: Perché $a^{-1} \bmod n$ esiste $\iff \gcd(a,n)=1$?
2. **CRT**: In RSA-CRT, perché calcolare modulo $p$ e $q$ separatamente è 4x più veloce?
3. **Generatori DH**: Perché usare **safe prime** $p=2q+1$ per DH classico? Cosa succede con $p$ non safe?
4. **DLP vs ECDLP**: Perché ECDLP richiede chiavi molto più corte per stessa sicurezza?
5. **GF(2^8)**: In AES, `xtime(0x80) = 0x1b`. Perché? (Hint: $x^8 \equiv x^4+x^3+x+1$)
6. **Curve Ellittiche**: Condizione $4a^3 + 27b^2 \neq 0$ — a cosa serve?
7. **Montgomery Ladder**: Perché X25519 usa solo coordinate $x$ e Montgomery ladder?

<details><summary>💡 Risposte</summary>

1. Se $\gcd(a,n)=d>1$, allora $a = d \cdot a'$, $n = d \cdot n'$. Se esistesse $x$ t.c. $ax \equiv 1$, allora $d a' x \equiv 1 \pmod{d n'}$ → $d \mid 1$, assurdo.
2. Esponentazione modulare: complessità $O(k^3)$ per $k$ bit. $n$ 2048-bit → $(2048)^3$. $p,q$ 1024-bit → $2 \times (1024)^3 = (2048)^3 / 4$.
3. Safe prime garantisce sottogruppo ordine $q$ (primo grande). Senza: fattori piccoli in $p-1$ → Pohlig-Hellman riduce DLP a sottogruppi piccoli → leak bit chiave privata.
4. ECDLP: gruppo non ha struttura "liscia" per Index Calculus/NFS. Best attack = Pollard's Rho $O(\sqrt{n})$. Per 128-bit security: $\sqrt{2^{256}} = 2^{128}$ ops → chiave 256 bit. DH classico: NFS sub-esponenziale → serve 3072 bit per 128-bit.
5. $x^8 \equiv x^4 + x^3 + x + 1 \pmod{m(x)}$. $0x80 = x^7$. $x \cdot x^7 = x^8 \equiv x^4+x^3+x+1 = 0b1_1011 = 0x1b$.
6. Discriminante $\neq 0$ → curva **non singolare** (niente cuspidi/nodi) → gruppo ben definito, legge corda-tangente funziona.
7. Montgomery ladder: scala $x$-coordinate only, **constant-time** (no branch su bit segreto), resiste a timing/simple power analysis. Twist security: punti non su curva → twist quadratico ordine $4 \cdot p'$ → contributo nullo.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `Approfondimenti e bibliografia/AritmeticaModulare ITS.pdf` (*da verificare contenuto esatto*)
- **A Course in Number Theory and Cryptography** (Neal Koblitz)
- **Handbook of Applied Cryptography** (Menezes, van Oorschot, Vanstone) — Cap. 2, 3, 4
- **Introduction to Modern Cryptography** (Katz, Lindell) — Cap. 8, 9
- **FIPS 186-5** (DSS) — Appendice per generazione primi, parametri curva
- **Collegamenti repo**: [[04-crittografia-des-aes]] (GF(2^8) in AES), [[05-diffie-hellman-key-exchange]] (DLP, safe prime), [[06-rsa-crittografia-pubblica]] (CRT, Teorema Eulero)

---

> **Navigazione**: [[_MOC]] ← [[07-certificati-hashing]] | Approfondimento Aritmetica Modulare | [[approfondimenti/feistel-aes-key-expansion]] →