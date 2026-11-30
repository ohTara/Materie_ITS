---
title: "Approfondimento — SHAttered: Collisione SHA-1 Pratica (Google/CWI 2017)"
subject: "Sicurezza Informatica"
module: "approfondimenti/shattered-sha1-collision"
tags: [sicurezza, sha1, collisione, shattered, hash, certificati, pdf]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/Approfondimenti e bibliografia/shattered-1.pdf"
parent_moc: "[[_MOC]]"
---

# Approfondimento — SHAttered: Collisione SHA-1 Pratica (Google/CWI 2017)

> **Abstract** — **SHAttered** (Febbraio 2017) è la prima collisione **pratica** per **SHA-1**: due file PDF distinti con **stesso hash SHA-1**. Questo modulo analizza: struttura attacco *identical-prefix*, differenziale SHA-1, vettori di collisione, implicazioni per certificati X.509, Git, PGP, e migrazione a SHA-256/SHA-3.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Spiegare la differenza tra **collisione**, **second-preimage**, **chosen-prefix collision**
- Analizzare la struttura **identical-prefix** di SHAttered (prefisso comune, suffissi diversi)
- Comprendere il **percorso differenziale** SHA-1 usato (disturbo locale, correzione)
- Valutare impatto su: **certificati X.509**, **Git**, **PGP/GPG**, **TLS**, **firma codice**
- Implementare verifica collisione su file SHAttered noti

---

## 📖 Teoria

### 1. Tipi di Attacchi su Funzioni Hash

| Attacco | Obiettivo | Complessità Generica (n-bit output) |
|---|---|---|
| **Collisione** | Trova $x \neq y$ t.c. $H(x) = H(y)$ | $2^{n/2}$ (Birthday Paradox) |
| **Second Preimage** | Dato $x$, trova $y \neq x$ t.c. $H(y) = H(x)$ | $2^n$ |
| **Chosen-Prefix Collision** | Dati $P_1, P_2$, trova $S_1, S_2$ t.c. $H(P_1\|S_1) = H(P_2\|S_2)$ | $2^{n/2}$ + overhead |

**SHAttered = Identical-Prefix Collision** (caso speciale chosen-prefix con $P_1 = P_2$)

### 2. Struttura SHA-1 (RFC 3174 / FIPS 180-4)

- **Output**: 160 bit (5 × 32-bit words: $H_0..H_4$)
- **Blocco**: 512 bit (16 × 32-bit words $W_0..W_{15}$)
- **Round**: 80 step (4 round × 20 step)
- **Funzione di compressione**: Davies-Meyer su 5 registri ($a,b,c,d,e$)

**Step function** (round $t$):
$$
\begin{aligned}
f_t(B,C,D) &= \begin{cases}
(B \land C) \lor (\lnot B \land D) & 0 \le t \le 19 \\
B \oplus C \oplus D & 20 \le t \le 39 \\
(B \land C) \lor (B \land D) \lor (C \land D) & 40 \le t \le 59 \\
B \oplus C \oplus D & 60 \le t \le 79
\end{cases} \\
K_t &= \begin{cases}
0x5A827999 & 0 \le t \le 19 \\
0x6ED9EBA1 & 20 \le t \le 39 \\
0x8F1BBCDC & 40 \le t \le 59 \\
0xCA62C1D6 & 60 \le t \le 79
\end{cases} \\
\text{Temp} &= \operatorname{ROTL}^5(a) + f_t(b,c,d) + e + W_t + K_t \\
e &= d; \quad d = c; \quad c = \operatorname{ROTL}^{30}(b); \quad b = a; \quad a = \text{Temp}
\end{aligned}
$$

**Message Schedule** (espansione 16→80 parole):
$$ W_t = \operatorname{ROTL}^1(W_{t-3} \oplus W_{t-8} \oplus W_{t-14} \oplus W_{t-16}) \quad \text{per } t \ge 16 $$

### 3. Attacco SHAttered — Identical-Prefix Collision

#### Idea Chiave: **Disturbo Locale + Correzione**
1. **Prefisso identico** $P$ (header PDF uguale)
2. **Blocchi di collisione** $B_1, B_2$ (64 byte cadauno) tali che:
   - $H(P \| B_1) = H(P \| B_2)$
   - $B_1 \neq B_2$ (differenza in pochi byte)
3. **Suffissi** $S_1, S_2$ tali che file completi $P \| B_1 \| S_1$ e $P \| B_2 \| S_2$ siano **PDF validi diversi**

#### Percorso Differenziale (Stevens et al. 2013, migliorato 2017)
- **Caratteristica differenziale** su ~10 round iniziali
- **Disturbo** introdotto in $W_t$ → propagazione controllata attraverso registri
- **Correzione** nei round successivi per annullare differenze (usando libertà gradi in $W_t$)
- **Complessità**: $2^{63.1}$ chiamate compressione SHA-1 (~110 GPU-years NVIDIA GTX 970)

#### Vettori di Collisione (SHAttered)
```
Prefisso PDF comune (circa 320 byte): %PDF-1.7 ... stream ...
Blocco collisione 1 (64 byte):  ... differisce in byte 0, 10, 20, 30, 40, 50 ...
Blocco collisione 2 (64 byte):  ... valori diversi negli stessi offset ...
Suffisso 1: ... contenuto PDF "SHAttered-1" ...
Suffisso 2: ... contenuto PDF "SHAttered-2" ...
```

> [!NOTE] **File SHAttered**
> - `shattered-1.pdf`: Visualizza "SHAttered-1" + immagine
> - `shattered-2.pdf`: Visualizza "SHAttered-2" + immagine diversa
> - **Stesso SHA-1**: `38762cf7f55934b34d179ae6a4c80cadccbb7f0a`
> - **SHA-256 DIVERSI** (nessuna collisione SHA-256 nota)

### 4. Impatto Pratico

| Sistema | Impatto SHAttered | Mitigazione |
|---|---|---|
| **Certificati X.509** | **Chosen-prefix** (non identical-prefix) permette certificati rogue CA. SHAttered non basta da solo, ma apre la strada (2020: chosen-prefix pratico $2^{67}$) | **SHA-1 vietato in certificati** dal 2017 (Chrome, Firefox, Safari, Edge). CA/B Forum Baseline Requirements. |
| **Git** | Commit identificati da SHA-1. Collisione → due commit diversi con stesso hash → history corruption | **Git in migrazione a SHA-256** (v2.29+ 2020, `--object-format=sha256`). Transizione graduale. |
| **PGP/GPG** | Firme su hash SHA-1. Collisione → firma valida per documento diverso | **Deprecato SHA-1** in OpenPGP (RFC 4880bis). Usa SHA-256/SHA-512. |
| **TLS/SSL** | Certificati SHA-1 non trusted da 2017. Handshake usa SHA-256+ per PRF, firme | **TLS 1.2/1.3**: SHA-256 minimum. Nessun impatto diretto. |
| **Firma Codice (Authenticode, APK, etc.)** | Hash SHA-1 per integrità. Collisione → malware con hash legittimo | **Migrazione a SHA-256** (Microsoft, Android, Apple). |

### 5. Chosen-Prefix Collision SHA-1 (2020, Leurent & Peyrin)

**Differenza da SHAttered**: Prefissi **scelti dall'attaccante** ($P_1 \neq P_2$)
- Es: $P_1$ = certificato legittimo `CN=google.com`, $P_2$ = certificato attacker `CN=attacker.com`
- Trova $S_1, S_2$ t.c. $H(P_1\|S_1) = H(P_2\|S_2)$
- **Complessità**: $2^{67.1}$ (~$45k$ cloud, 2020)
- **Impatto**: **Certificati rogue CA pratici** (teoricamente). Richiede CA che firma senza verificare SAN/estensione — mitigato da CA/B Forum policy (verifica SAN, no wildcard arbitrari).

### 6. Perché SHA-256 Resiste?

| Proprietà | SHA-1 | SHA-256 |
|---|---|---|
| Output | 160 bit | 256 bit |
| Round | 80 | 64 |
| Word size | 32 bit | 32 bit |
| Costanti | 4 valori | 64 valori (prime frazionarie $\sqrt[3]{p}$) |
| Funzione $f_t$ | 4 tipi (IF, XOR, MAJ, XOR) | 2 tipi (CH, MAJ) — più regolari |
| Schedule | Lineare (ROTL^1 XOR) | Non-lineare ($\sigma_0, \sigma_1$) |
| Best collision attack | **Pratica** ($2^{63}$) | **Nessuna** (generica $2^{128}$) |

> [!IMPORTANT] **Nessuna debolezza strutturale nota su SHA-256**
> - 64 round vs 80 SHA-1, ma funzioni più forti
> - Schedule non lineare previene propagazione differenziale controllata
> - Costanti "nothing-up-my-sleeve" (radici cubiche primi)

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Verifica Collisione SHAttered (File Noti)
```python
import hashlib

# File SHAttered disponibili in: 
# https://shattered.io/static/shattered-1.pdf
# https://shattered.io/static/shattered-2.pdf
# O in repo: "Approfondimenti e bibliografia/shattered-1.pdf"

def verify_shattered(file1: str, file2: str):
    with open(file1, "rb") as f:
        data1 = f.read()
    with open(file2, "rb") as f:
        data2 = f.read()
    
    sha1_1 = hashlib.sha1(data1).hexdigest()
    sha1_2 = hashlib.sha1(data2).hexdigest()
    sha256_1 = hashlib.sha256(data1).hexdigest()
    sha256_2 = hashlib.sha256(data2).hexdigest()
    
    print(f"File 1: {file1} ({len(data1)} byte)")
    print(f"File 2: {file2} ({len(data2)} byte)")
    print(f"SHA-1  1: {sha1_1}")
    print(f"SHA-1  2: {sha1_2}")
    print(f"SHA-1 MATCH: {sha1_1 == sha1_2}")
    print(f"SHA-256 1: {sha256_1}")
    print(f"SHA-256 2: {sha256_2}")
    print(f"SHA-256 MATCH: {sha256_1 == sha256_2}")
    print(f"Content equal: {data1 == data2}")

# verify_shattered("shattered-1.pdf", "shattered-2.pdf")
# Output atteso:
# SHA-1 MATCH: True
# SHA-256 MATCH: False
# Content equal: False
```

### Esercizio 2: Estrazione Blocchi Collisione PDF
```python
def analyze_pdf_structure(pdf_data: bytes):
    """Analizza struttura PDF per trovare blocchi collisione"""
    # PDF header
    assert pdf_data.startswith(b"%PDF-")
    
    # Trova oggetti stream (contenuto collisione)
    import re
    streams = [(m.start(), m.end()) for m in re.finditer(b"stream\r?\n", pdf_data)]
    
    print(f"Trovati {len(streams)} stream objects")
    for i, (start, end) in enumerate(streams):
        # Legge lunghezza stream (da /Length in dizionario precedente)
        # Semplificato: cerca endstream
        endstream_pos = pdf_data.find(b"endstream", end)
        if endstream_pos > 0:
            stream_data = pdf_data[end:endstream_pos]
            print(f"  Stream {i}: offset {start}-{endstream_pos}, len={len(stream_data)}")
            # Primi 64 byte = blocco collisione probabile
            if len(stream_data) >= 64:
                print(f"    First 64 bytes: {stream_data[:64].hex()}")

# analyze_pdf_structure(data1)
# analyze_pdf_structure(data2)
# Confronta: blocchi collisione diversi, resto identico
```

### Esercizio 3: Birthday Paradox Demo (Perché $2^{n/2}$?)
```python
import random
import hashlib

def birthday_attack_simulation(hash_bits: int, trials: int = 10000) -> float:
    """Simula birthday attack su hash troncato"""
    mask = (1 << hash_bits) - 1
    collisions = 0
    
    for _ in range(trials):
        seen = set()
        attempts = 0
        while True:
            # Hash casuale (simula output hash)
            h = random.getrandbits(hash_bits)
            if h in seen:
                collisions += attempts
                break
            seen.add(h)
            attempts += 1
    
    return collisions / trials

# Teorico: ~sqrt(pi/2 * 2^n) = 1.25 * 2^(n/2)
for bits in [16, 20, 24]:
    avg = birthday_attack_simulation(bits, 1000)
    theoretical = 1.25 * (2 ** (bits / 2))
    print(f"{bits}-bit: simulato={avg:.0f}, teorico={theoretical:.0f}")

# SHA-1 (160-bit): 2^80 generico, ma struttura debole → 2^63.1
# SHA-256 (256-bit): 2^128 generico, nessuna debolezza nota
```

### Esercizio 4: Git SHA-1 Migration Check
```bash
# Verifica formato repository Git
git config --get extensions.objectFormat
# Vuoto = SHA-1 (default), sha256 = SHA-256

# Inizializza repo SHA-256 (Git 2.29+)
git init --object-format=sha256

# Migrazione esistente (sperimentale, richiede git-filter-repo)
# git filter-repo --hash=sha256
```

---

## ❓ Domande di Richiamo

1. **Collisione vs Second-Preimage**: Perché collisione è $2^{n/2}$ e second-preimage $2^n$?
2. **Identical-Prefix vs Chosen-Prefix**: Quale è più potente? Perché chosen-prefix permette certificati rogue CA?
3. **SHAttered**: I due PDF hanno **stesso prefisso**. Come fa attacker a far visualizzare contenuti diversi? (Hint: PDF rendering, oggetti stream)
4. **SHA-1 Differenziale**: Attacco usa "disturbo locale + correzione". Cosa significa in termini di registri $a,b,c,d,e$?
5. **Git**: Se due commit hanno stesso SHA-1, cosa succede a `git log`, `git checkout`, `git push`?
6. **Certificati**: Perché chosen-prefix collision SHA-1 (2020) è minaccia per CA, ma SHAttered (identical-prefix, 2017) non lo era direttamente?
7. **SHA-256**: Quali cambiamenti architetturali (vs SHA-1) impediscono attacchi differenziali pratici?

<details><summary>💡 Risposte</summary>

1. **Birthday Paradox**: $k$ campioni → $k(k-1)/2 \approx k^2/2$ coppie. Probabilità collisione $\approx 1 - e^{-k^2/2^{n+1}}$. Per $p=0.5$, $k \approx 1.17 \cdot 2^{n/2}$. Second-preimage: fixed target, nessuna coppia → $2^n$.
2. **Chosen-prefix** più potente: attaccante sceglie due prefissi semanticamente diversi (es. due Subject DN diversi). Identical-prefix: prefisso deve essere identico (meno controllo).
3. PDF: Prefisso identico definisce struttura. Blocchi collisione in **stream objects** (contenuto compresso/renderizzato). Suffissi diversi → renderer mostra pagine diverse. Parser PDF ignora byte "spazzatura" in stream se non referenziati.
4. Disturbo: differenza in $W_t$ → propaga a $a,b,c,d,e$ nei round. Correzione: usa gradi libertà in $W_{t+1}..W_{t+k}$ per annullare differenze nei registri prima fine round.
5. Git usa hash come **identificatore univoco** (content-addressable). Collisione → due oggetti diversi con stesso ID → corruption: `git log` mostra uno solo, `checkout` ambiguo, `push` rifiuta o corrompe remote.
6. Chosen-prefix: Attacker sceglie $P_1$ = TBSCertificate legittimo, $P_2$ = TBSCertificate rogue. CA firma $P_1$ → firma valida anche per $P_2$ (stesso hash). Identical-prefix richiederebbe CA che firma certificato con prefisso scelto da attacker (improbabile).
7. SHA-256: (a) 64 round con funzioni CH/MAJ più regolari, (b) Schedule non-lineare ($\sigma_0, \sigma_1$ con shift/XOR) vs lineare SHA-1, (c) 64 costanti diverse vs 4, (d) 256-bit output → birthday bound $2^{128}$.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `Approfondimenti e bibliografia/shattered-1.pdf` (file PDF collisione)
- **SHAttered Official**: <https://shattered.io/> — Paper, file, tool
- **Stevens, Karpman, Peyrin 2013**: "Freestart Collision for Full SHA-1" — <https://eprint.iacr.org/2013/308>
- **Stevens et al. 2017**: "The First Collision for Full SHA-1" — <https://eprint.iacr.org/2017/190>
- **Leurent & Peyrin 2020**: "SHA-1 is a Shambles: First Chosen-Prefix Collision" — <https://eprint.iacr.org/2020/014>
- **CA/B Forum**: Ballot 159 (SHA-1 deprecation) — <https://cabforum.org/>
- **Git SHA-256 Transition**: <https://github.com/git/git/blob/master/Documentation/technical/hash-function-transition.txt>
- **Collegamenti repo**: [[07-certificati-hashing]] (SHA-1 deprecazione certificati), [[approfondimenti/arte-inganno]] (social engineering con hash)

---

> **Navigazione**: [[_MOC]] ← [[approfondimenti/feistel-aes-key-expansion]] | Approfondimento SHAttered | [[approfondimenti/entropy-compression-demo]] →