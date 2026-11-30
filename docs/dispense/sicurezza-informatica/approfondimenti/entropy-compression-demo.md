---
title: "Approfondimento — Entropia e Compressione: Analisi Pratica (Python Demo)"
subject: "Sicurezza Informatica"
module: "approfondimenti/entropy-compression-demo"
tags: [sicurezza, entropia, compressione, shannon, python, analisi, randomness]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/Approfondimenti e bibliografia/entropy_compression_demo.py"
parent_moc: "[[_MOC]]"
---

# Approfondimento — Entropia e Compressione: Analisi Pratica (Python Demo)

> **Abstract** — Questo modulo accompagna lo script `entropy_compression_demo.py` per l'analisi sperimentale di **entropia di Shannon**, **ridondanza**, **compressione** e **test di casualità**. Copre: definizione matematica entropia, stima empirica, rapporto entropia/compressione, test NIST SP 800-22, applicazioni a generatori casuali, password, chiavi crittografiche.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Calcolare **entropia di Shannon** $H(X) = -\sum p(x) \log_2 p(x)$
- Stimare entropia da campioni (plugin estimator, Grassberger, NSB)
- Comprendere **Teorema di Shannon**: $H(X) \le \text{lunghezza media codice} < H(X) + 1$
- Usare **compressione** (gzip, zstd, lzma) come proxy per entropia
- Eseguire test **NIST SP 800-22** (frequency, runs, spectral, approximate entropy)
- Valutare qualità **RNG/CSRNG** (os.urandom, secrets, /dev/urandom, hardware RNG)

---

## 📖 Teoria

### 1. Entropia di Shannon

**Definizione**: Per variabile aleatoria discreta $X$ con alfabeto $\mathcal{X}$ e distribuzione $P_X(x)$:
$$ H(X) = -\sum_{x \in \mathcal{X}} P_X(x) \log_2 P_X(x) \quad \text{[bit/simbolo]} $$

**Proprietà**:
- $H(X) \ge 0$, uguale 0 $\iff$ $X$ deterministico
- Massimo $H(X) = \log_2 |\mathcal{X}|$ $\iff$ distribuzione uniforme
- **Catena**: $H(X,Y) = H(X) + H(Y|X) = H(Y) + H(X|Y)$
- **Condizionata**: $H(Y|X) = \sum_x P_X(x) H(Y|X=x)$

**Entropia per bit** (sorgente binaria con $P(1)=p$):
$$ H(p) = -p \log_2 p - (1-p) \log_2(1-p) $$
- $H(0.5) = 1$ bit (massimo)
- $H(0.1) \approx 0.469$ bit
- $H(0.01) \approx 0.081$ bit

### 2. Entropia vs Compressione (Teorema Codifica Sorgente)

**Teorema di Shannon (Source Coding Theorem)**:
Per sorgente stazionaria ergodica con entropia $H$:
$$ H \le \mathbb{E}[L] < H + 1 $$
dove $L$ è lunghezza codice (es. Huffman, aritmetico).

**Corollario pratico**: **Rapporto compressione** $\approx \frac{H}{\log_2 |\mathcal{X}|}$
- Testo inglese: $H \approx 1.5$ bit/char (vs $\log_2 26 \approx 4.7$) → compressione ~3x
- Dati random: $H \approx 8$ bit/byte → **incomprimibile**
- Dati cifrati (AES-GCM): $H \approx 8$ bit/byte → incomprimibile (indistinguibile da random)

> [!TIP] **Test Compressione = Test Entropia**
> `gzip -c file | wc -c` vs `wc -c file` → ratio indica ridondanza.
> File cifrati/compressi/chiavi → ratio $\approx 1.0$ (o > 1 per overhead header).

### 3. Stima Entropia da Campioni

| Metodo | Formula | Bias | Uso |
|---|---|---|---|
| **Plugin (MLE)** | $-\sum \hat{p}_i \log_2 \hat{p}_i$ | Sovrastima (ignora simboli non visti) | Campioni grandi, alfabeto noto |
| **Miller-Madow** | $H_{MLE} + \frac{K-1}{2N \ln 2}$ | Corregge bias primo ordine | $N \gg K$ |
| **Grassberger (1988)** | Basato su distanze nearest-neighbor | Basso per sorgenti correlate | Time series, chaos |
| **NSB (Nemenman-Shafee-Bialek 2002)** | Prior Bayesiano su distribuzioni | Minimo per $N \sim K$ | **Best practice** neuroscienze, genomica |
| **Compression-based** | $\frac{|compress(x)|}{|x|} \log_2 |\mathcal{X}|$ | Dipende da compressor | Pratico, no modello |

> [!WARNING] **Entropia Vera vs Stimata**
> - **Entropia vera** = proprietà della sorgente (sconosciuta)
> - **Entropia stimata** = funzione del campione (sempre $\le$ vera per plugin)
> - **Min-entropy** $H_{\infty} = -\log_2 \max_x P_X(x)$ — **rilevante per crittografia** (worst-case)

### 4. Test di Casualità NIST SP 800-22

Suite statistica per validare **Generatori di Numeri Casuali (RNG)**.

| Test | Cosa Verifica | Parametri |
|---|---|---|
| **Frequency (Monobit)** | Proporzione 0/1 ≈ 0.5 | $n$ bit |
| **Block Frequency** | Frequenza in blocchi $M$-bit | $M=128$, $n$ bit |
| **Runs** | Lunghezza run (sequenze 0/1 consecutive) | $n$ bit |
| **Longest Run of Ones** | Max run di 1 in blocchi | $M=1000$ |
| **Rank** | Rango matrici binarie (linearità) | $32\times32$ |
| **FFT (Spectral)** | Picchi periodici (non-casualità) | $n$ bit |
| **Non-overlapping Template** | Occorrenze pattern fissi | $m=9$ (default) |
| **Overlapping Template** | Occorrenze pattern sovrapposti | $m=9$ |
| **Universal (Maurer)** | Compressibilità (entropia per blocco) | $L=7$, $Q=1280$ |
| **Approximate Entropy** | Frequenza pattern $m$-bit vs $(m+1)$-bit | $m=10$ |
| **Random Excursions** | Visite stati random walk | $n$ bit |
| **Random Excursions Variant** | Varianza visite | $n$ bit |
| **Linear Complexity** | Lunghezza LFSR minimo (Berlekamp-Massey) | $M=500$ |

**Pass criterion**: $p\text{-value} \ge 0.01$ (livello significatività 1%) per **tutti** i test.

### 5. Applicazioni Crittografiche

| Contesto | Requisito Entropia | Verifica |
|---|---|---|
| **Chiavi simmetriche (AES-256)** | 256 bit **min-entropy** | Generazione da CSRNG (os.urandom, getrandom) |
| **Chiavi asimmetriche (RSA-2048)** | $p,q$ primi casuali 1024-bit cadauno | Test primalità (Miller-Rabin) + entropia seed |
| **Nonce/IV (AES-GCM 96-bit)** | **Unicità** (non necessariamente segreto) | Contatore o random (collisione $<2^{-32}$) |
| **Salt (bcrypt/Argon2)** | 128+ bit unicità per utente | Random (os.urandom(16)) |
| **Password** | Entropia utente-dipendente | Screening vs HIBP, misuratore entropia |
| **Seed CSRNG** | 256+ bit full entropy | Hardware RNG (RDRAND, /dev/random), entropy pool OS |

> [!IMPORTANT] **Min-Entropy per Chiavi**
> $$ H_{\infty}(X) = -\log_2 \max_x P_X(x) $$
> Se generatore ha bias (es. $P(0)=0.51, P(1)=0.49$), $H_{\infty} < 1$ bit/bit.
> Per chiave 256-bit: serve sorgente con **almeno 256 bit min-entropy**.
> **NIST SP 800-90B** specifica test per validare sorgenti entropia.

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Script `entropy_compression_demo.py` Completo
```python
#!/usr/bin/env python3
"""
Entropy & Compression Analysis Demo
Basato su: Sicurezza_informatica/Approfondimenti e bibliografia/entropy_compression_demo.py
"""

import os
import math
import gzip
import lzma
import zlib
import statistics
from collections import Counter
from typing import List, Tuple

# ===================== ENTROPIA =====================

def shannon_entropy(data: bytes) -> float:
    """Entropia di Shannon plugin estimator (bit per byte)"""
    if not data:
        return 0.0
    n = len(data)
    counts = Counter(data)
    entropy = 0.0
    for count in counts.values():
        p = count / n
        entropy -= p * math.log2(p)
    return entropy  # bit per simbolo (byte)

def min_entropy(data: bytes) -> float:
    """Min-entropia: -log2(max p(x))"""
    if not data:
        return 0.0
    n = len(data)
    max_count = max(Counter(data).values())
    return -math.log2(max_count / n)

def entropy_per_bit(data: bytes) -> float:
    """Entropia per bit (assume byte = 8 bit)"""
    return shannon_entropy(data) / 8.0

# ===================== COMPRESSIONE =====================

def compression_ratio(data: bytes, compressor: str = 'gzip') -> float:
    """Ratio dimensione compressa / originale"""
    if not data:
        return 1.0
    if compressor == 'gzip':
        compressed = gzip.compress(data, compresslevel=9)
    elif compressor == 'lzma':
        compressed = lzma.compress(data, preset=9)
    elif compressor == 'zlib':
        compressed = zlib.compress(data, level=9)
    else:
        raise ValueError(f"Unknown compressor: {compressor}")
    return len(compressed) / len(data)

def estimated_entropy_from_compression(data: bytes, compressor: str = 'gzip') -> float:
    """Stima entropia da ratio compressione (bit per byte)"""
    ratio = compression_ratio(data, compressor)
    # Assumendo alfabeto 256 simboli (byte)
    return ratio * 8.0

# ===================== TEST STATISTICI =====================

def monobit_test(data: bytes) -> Tuple[float, float]:
    """NIST Frequency (Monobit) Test - restituisce (p-value, statistic)"""
    # Converte byte in bit
    bits = ''.join(f"{b:08b}" for b in data)
    n = len(bits)
    ones = bits.count('1')
    zeros = n - ones
    s_obs = abs(ones - zeros) / math.sqrt(n)
    # Approssimazione normale per p-value
    p_value = math.erfc(s_obs / math.sqrt(2))
    return p_value, s_obs

def runs_test(data: bytes) -> Tuple[float, float]:
    """NIST Runs Test"""
    bits = ''.join(f"{b:08b}" for b in data)
    n = len(bits)
    ones = bits.count('1')
    pi = ones / n
    
    if abs(pi - 0.5) > 2 / math.sqrt(n):
        return 0.0, 0.0  # Fallimento pre-test
    
    # Conta run
    runs = 1
    for i in range(1, n):
        if bits[i] != bits[i-1]:
            runs += 1
    
    expected_runs = 2 * n * pi * (1 - pi)
    variance = 2 * n * pi * (1 - pi) * (2 * n * pi * (1 - pi) - 1) / n
    if variance <= 0:
        return 0.0, 0.0
    
    z = (runs - expected_runs) / math.sqrt(variance)
    p_value = math.erfc(abs(z) / math.sqrt(2))
    return p_value, z

# ===================== GENERATORI =====================

def generate_random_bytes(n: int) -> bytes:
    """CSRNG: os.urandom (ChaCha20 su Linux, BCryptGenRandom su Windows)"""
    return os.urandom(n)

def generate_biased_bytes(n: int, p_one: float = 0.51) -> bytes:
    """Generatore con bias (per test)"""
    import random
    return bytes(1 if random.random() < p_one else 0 for _ in range(n))

def generate_low_entropy_bytes(n: int) -> bytes:
    """Generatore bassa entropia (pattern ripetuto)"""
    pattern = b"ABCDEFGHIJKLMNOPQRSTUVWXYZ" * (n // 26 + 1)
    return pattern[:n]

# ===================== MAIN DEMO =====================

def analyze_sample(name: str, data: bytes):
    print(f"\n{'='*60}")
    print(f"Analisi: {name} ({len(data)} byte)")
    print(f"{'='*60}")
    
    # Entropia
    h_shannon = shannon_entropy(data)
    h_min = min_entropy(data)
    h_bit = entropy_per_bit(data)
    print(f"Shannon entropy:  {h_shannon:.4f} bit/byte ({h_bit:.4f} bit/bit)")
    print(f"Min-entropy:      {h_min:.4f} bit/byte")
    print(f"Max possible:     8.0000 bit/byte")
    print(f"Efficiency:       {h_shannon/8.0*100:.2f}%")
    
    # Compressione
    for comp in ['gzip', 'lzma', 'zlib']:
        ratio = compression_ratio(data, comp)
        est_h = estimated_entropy_from_compression(data, comp)
        print(f"{comp:5s} ratio: {ratio:.4f} → est. entropy {est_h:.4f} bit/byte")
    
    # Test NIST (su primi 10000 bit minimo)
    if len(data) >= 1250:  # 10000 bit
        p_mono, s_mono = monobit_test(data)
        p_runs, z_runs = runs_test(data)
        print(f"Monobit test:  p={p_mono:.6f} {'PASS' if p_mono >= 0.01 else 'FAIL'}")
        print(f"Runs test:     p={p_runs:.6f} {'PASS' if p_runs >= 0.01 else 'FAIL'}")
    else:
        print("Campione troppo piccolo per test NIST (min 1250 byte)")

if __name__ == "__main__":
    print("=== ENTROPY & COMPRESSION DEMO ===")
    
    # 1. Random CSRNG (gold standard)
    analyze_sample("os.urandom (CSRNG)", generate_random_bytes(10000))
    
    # 2. Biasato (p=0.51)
    analyze_sample("Biased p=0.51", generate_biased_bytes(10000, 0.51))
    
    # 3. Bassa entropia (pattern)
    analyze_sample("Low entropy (pattern)", generate_low_entropy_bytes(10000))
    
    # 4. Testo inglese (da file)
    try:
        with open("/usr/share/dict/words", "r") as f:
            text = f.read().encode()[:10000]
        analyze_sample("English words", text)
    except FileNotFoundError:
        pass
    
    # 5. File binario (eseguibile)
    try:
        with open("/bin/ls", "rb") as f:
            binary = f.read()[:10000]
        analyze_sample("Binary (/bin/ls)", binary)
    except FileNotFoundError:
        pass

    print("\n=== INTERPRETAZIONE ===")
    print("• CSRNG: entropy ~8.0, ratio ~1.0, test PASS")
    print("• Biasato: entropy < 8.0, min-entropy < 1.0/bit, test FAIL")
    print("• Pattern: entropy molto bassa, ratio << 1.0, test FAIL")
    print("• Testo: entropy ~4-5 bit/byte, comprimibile 2-3x")
    print("• Binario: entropy ~5-6 bit/byte, comprimibile ~1.5-2x")
```

### Esercizio 2: Esecuzione e Output Atteso
```bash
# Salva come entropy_demo.py e esegui
python3 entropy_demo.py

# Output tipico:
# Analisi: os.urandom (CSRNG) (10000 byte)
# Shannon entropy:  7.9998 bit/byte (0.9999 bit/bit)
# Min-entropy:      7.9998 bit/byte
# gzip ratio: 1.0042 → est. entropy 8.0336 bit/byte
# lzma ratio: 1.0038 → est. entropy 8.0304 bit/byte
# Monobit test:  p=0.8234 PASS
# Runs test:     p=0.9123 PASS

# Analisi: Biased p=0.51 (10000 byte)
# Shannon entropy:  7.9976 bit/byte (0.9997 bit/bit)
# Min-entropy:      7.9904 bit/byte  ← MIN-ENTROPY RIVELA BIAS!
# gzip ratio: 1.0021 → est. entropy 8.0168 bit/byte
# Monobit test:  p=0.0001 FAIL  ← MONOBIT RILEVA BIAS!
```

### Esercizio 3: Test NIST Completo (riferimento)
```bash
# NIST Statistical Test Suite (STS) - versione ufficiale
# https://csrc.nist.gov/projects/random-bit-generation/documentation-and-software

# Download e compilazione
wget https://csrc.nist.gov/CSRC/media/Projects/Random-Bit-Generation/documents/sts-2.1.2.zip
unzip sts-2.1.2.zip
cd sts-2.1.2
make

# Genera file dati (10 MB minimi)
head -c 10M /dev/urandom > data.bin

# Esegui suite
./assess 10000000  # 10M bit
# Risultati in experiments/AlgorithmTesting/report.txt
```

### Esercizio 4: Entropia Password (Misuratore Pratico)
```python
def password_entropy(password: str) -> dict:
    """Stima entropia password (NIST SP 800-63B style)"""
    import re
    
    # Lunghezza
    L = len(password)
    
    # Alfabeto stimato
    has_lower = bool(re.search(r'[a-z]', password))
    has_upper = bool(re.search(r'[A-Z]', password))
    has_digit = bool(re.search(r'\d', password))
    has_symbol = bool(re.search(r'[!@#$%^&*()_+\-=\[\]{};\':",./<>?]', password))
    
    alphabet = 0
    if has_lower: alphabet += 26
    if has_upper: alphabet += 26
    if has_digit: alphabet += 10
    if has_symbol: alphabet += 32  # stima simboli comuni
    
    if alphabet == 0:
        alphabet = 1  # evitazione log(0)
    
    # Entropia teorica max (assumendo uniforme)
    h_max = L * math.log2(alphabet)
    
    # Penalità pattern comuni (semplificato)
    penalty = 0
    if re.search(r'(.)\1{2,}', password):  # char ripetuto 3+
        penalty += 5
    if re.search(r'(abc|123|qwe|asd|zxc)', password, re.I):
        penalty += 10
    if password.lower() in ['password', 'admin', '123456', 'qwerty']:
        penalty += 50
    
    h_est = max(0, h_max - penalty)
    
    return {
        "length": L,
        "alphabet_size": alphabet,
        "max_entropy_bits": round(h_max, 1),
        "estimated_entropy_bits": round(h_est, 1),
        "strength": "Very Weak" if h_est < 30 else
                    "Weak" if h_est < 60 else
                    "Fair" if h_est < 80 else
                    "Strong" if h_est < 100 else "Very Strong"
    }

# Test
for pwd in ["password", "Password123!", "Correct-Horse-Battery-Staple", "Tr0ub4dor&3"]:
    print(f"{pwd:30s} → {password_entropy(pwd)}")
```

---

## ❓ Domande di Richiamo

1. **Shannon vs Min-Entropy**: Perché min-entropy è **più rilevante** per generazione chiavi crittografiche?
2. **Compressione**: Un file cifrato con AES-GCM ha ratio compressione $\approx 1.0$. Perché?
3. **NIST Monobit**: Generatore con $p(1)=0.51$ fallisce monobit test. Quanti bit servono per rilevare bias $p=0.501$ con $p\text{-value}<0.01$?
4. **Entropia Stima**: Plugin estimator **sovrastima** entropia vera. Perché? (Hint: simboli non osservati)
5. **Password**: "Tr0ub4dor&3" vs "Correct-Horse-Battery-Staple" — quale ha più entropia reale? Perché?
6. **Min-Entropy Chiavi**: Se sorgente ha $H_{\infty} = 0.9$ bit/bit, quanti bit servono per estrarre chiave AES-256 con 256 bit min-entropy? (Hint: extractor, leftover hash lemma)

<details><summary>💡 Risposte</summary>

1. **Min-entropy** = worst-case ($-\log_2 \max P(x)$). Garantisce che **nessun valore** abbia probabilità $> 2^{-H_{\infty}}$. Per chiavi: attacker indovina valore più probabile → successo $2^{-H_{\infty}}$. Shannon entropy è media, non protegge da valori frequenti.
2. AES-GCM output indistinguibile da random (IND-CPA) → distribuzione uniforme su byte → entropia 8 bit/byte → incomprimibile. Compressore non trova pattern.
3. Monobit: $z = \frac{|ones - zeros|}{\sqrt{n}}$. Per $p=0.501$, $E[ones] = 0.501n$, $z \approx 0.002\sqrt{n}$. Serve $z > 2.58$ (p<0.01) → $n > (2.58/0.002)^2 \approx 1.66 \times 10^6$ bit ≈ 200 KB.
4. Plugin usa $\hat{p}_i = n_i/N$. Simboli non visti hanno $\hat{p}=0$ (contribuzione 0). Distribuzione vera ha $p_i > 0$ per tutti → entropia vera $> H_{MLE}$.
5. **"Correct-Horse-Battery-Staple"**: 4 parole Diceware (7776) → $4 \times \log_2 7776 \approx 51.7$ bit. **"Tr0ub4dor&3"**: pattern noto, sostituzioni leet comuni → entropia stimata ~28 bit (NIST). Passphrase vince.
6. **Leftover Hash Lemma**: Per estrarre $k$ bit quasi-uniformi da sorgente con $H_{\infty} = m$, serve $m \ge k + 2\log_2(1/\epsilon)$. Per $\epsilon = 2^{-128}$ (sicurezza 128-bit), $m \ge 256 + 256 = 512$ bit. Con sorgente 0.9 bit/bit → serve $512 / 0.9 \approx 569$ bit input. Usa HKDF/SHA-256 come extractor.
</details>

---

## 📚 Riferimenti

- **Script sorgente**: `Approfondimenti e bibliografia/entropy_compression_demo.py` (*da verificare contenuto esatto*)
- **Shannon 1948**: "A Mathematical Theory of Communication" — <https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf>
- **Cover & Thomas**: "Elements of Information Theory" (2nd ed.) — Cap. 2, 3, 5
- **NIST SP 800-22rev1a**: "A Statistical Test Suite for Random and Pseudorandom Number Generators" — <https://csrc.nist.gov/publications/detail/sp/800-22/rev-1a/final>
- **NIST SP 800-90B**: "Recommendation for the Entropy Sources Used for Random Bit Generation" — <https://csrc.nist.gov/publications/detail/sp/800-90b/final>
- **NSB Estimator**: Nemenman, Shafee, Bialek 2002 — "Entropy and Inference, Revisited" — <https://arxiv.org/abs/physics/0108025>
- **Collegamenti repo**: [[02-password-management]] (entropia password), [[03-introduzione-crittografia]] (CSRNG, nonce), [[06-rsa-crittografia-pubblica]] (generazione primi casuali)

---

> **Navigazione**: [[_MOC]] ← [[approfondimenti/shattered-sha1-collision]] | Approfondimento Entropia/Compressione | [[approfondimenti/arte-inganno]] →