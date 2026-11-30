---
title: "Approfondimento — Struttura Feistel e AES Key Expansion Dettagliata"
subject: "Sicurezza Informatica"
module: "approfondimenti/feistel-aes-key-expansion"
tags: [sicurezza, feistel, aes, key-expansion, key-schedule, rijndael]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/Approfondimenti e bibliografia/_Feistel-AES_20Key_20expansion.pdf"
parent_moc: "[[_MOC]]"
---

# Approfondimento — Struttura Feistel e AES Key Expansion Dettagliata

> **Abstract** — Analisi matematica della **rete di Feistel** (base di DES, 3DES, Blowfish, Twofish, CAST) e **Key Expansion AES-128/192/256** completa con costanti Rcon, RotWord, SubWord. Include vettori di test FIPS 197, attacchi related-key su AES-256, e confronto Feistel vs SPN (Substitution-Permutation Network).

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Dimostrare perché **decifratura Feistel = cifratura con chiavi inverse**
- Derivare tutte le **round key AES** dai vettori di test FIPS 197
- Spiegare differenze **Key Schedule AES-128 vs 192 vs 256**
- Analizzare **attacchi related-key** su AES-256 (Biryukov et al. 2009)
- Confrontare **Feistel** vs **SPN** (AES) per sicurezza, performance, implementazione

---

## 📖 Teoria

### 1. Rete di Feistel — Generalizzazione

Sia $F: \{0,1\}^n \times \{0,1\}^k \to \{0,1\}^n$ una funzione (round function).
Blocco $2n$ bit diviso in $L_0, R_0 \in \{0,1\}^n$.

**Round $i$ (cifratura)**:
$$
\begin{aligned}
L_i &= R_{i-1} \\
R_i &= L_{i-1} \oplus F(R_{i-1}, K_i)
\end{aligned}
$$

**Round $i$ (decifratura)** — usa **stessa $F$** con sottachiavi ordine inverso:
$$
\begin{aligned}
R_{i-1} &= L_i \\
L_{i-1} &= R_i \oplus F(L_i, K_i)
\end{aligned}
$$

**Dimostrazione correttezza**:
$$
\begin{aligned}
\text{Decifratura: } R_{i-1} &= L_i = R_{i-1} \quad \text{(per definizione cifratura)} \\
L_{i-1} &= R_i \oplus F(L_i, K_i) \\
       &= (L_{i-1} \oplus F(R_{i-1}, K_i)) \oplus F(R_{i-1}, K_i) \\
       &= L_{i-1} \oplus (F \oplus F) = L_{i-1}
\end{aligned}
$$

> [!IMPORTANT] **Proprietà Chiave**
> $F$ **non deve essere invertibile** — può essere qualsiasi funzione (lookup table, S-box, ARX). Questo permette:
> - S-box non biiettive (DES: 6→4 bit)
> - Funzioni complesse non invertibili (Blowfish, Twofish)
> - Stesso codice HW/SW per enc/dec (solo ordine chiavi cambia)

### 2. Feistel vs SPN (Substitution-Permutation Network)

| Caratteristica | **Feistel** (DES, 3DES) | **SPN** (AES, Rijndael, Serpent, Present) |
|---|---|---|
| **Struttura** | $L_i = R_{i-1}$, $R_i = L_{i-1} \oplus F(R_{i-1}, K_i)$ | Tutto blocco processato ogni round: $S \to P \to \oplus K$ |
| **Invertibilità $F$** | Non richiesta | **Richiesta** (S-box biiettive, P permutazione) |
| **Decifratura** | Stessa struttura, chiavi inverse | Operazioni inverse: $S^{-1}, P^{-1}, \oplus K$ |
| **Parallelismo** | Limitato (dipendenza sequenziale $L/R$) | **Alto** (tutto blocco parallelo) |
| **Dimensione blocco** | Tipico 64 bit (DES) | Flessibile (AES 128 bit) |
| **Esempi** | DES, 3DES, Blowfish, Twofish, CAST-128, FEAL | AES, Serpent, Present, LED, Kuznyechik |

> [!NOTE] **Perché AES scelse SPN?**
> - Parallelismo nativo → velocità su CPU moderne (SIMD, AES-NI)
> - Blocco 128 bit → niente birthday bound a $2^{32}$ blocchi (Sweet32)
> - Analisi sicurezza più semplice (wide trail strategy, branch number)
> - Implementazione bitsliced / vettoriale naturale

### 3. AES Key Expansion — Formalizzazione Completa

Sia:
- $N_k$ = parole chiave master (4 per AES-128, 6 per AES-192, 8 per AES-256)
- $N_b = 4$ = parole per blocco (sempre 4 per AES, 128 bit)
- $N_r$ = round (10, 12, 14)
- $W[0 \dots N_b(N_r+1)-1]$ = array parole round key (44, 52, 60 parole)

**Algoritmo Generale**:
```python
# W[0..Nk-1] = chiave master
for i in range(Nk, N_b * (N_r + 1)):
    temp = W[i-1]
    if i % Nk == 0:
        temp = SubWord(RotWord(temp)) ^ Rcon[i//Nk]
    elif Nk > 6 and i % Nk == 4:  # Solo AES-256
        temp = SubWord(temp)
    W[i] = W[i-Nk] ^ temp
```

#### Operazioni Ausiliarie

| Operazione | Definizione |
|---|---|
| **RotWord**($[a_0,a_1,a_2,a_3]$) | $[a_1,a_2,a_3,a_0]$ (rotazione circolare 1 byte sinistra) |
| **SubWord**($w$) | Applica S-Box AES a ogni byte di $w$ |
| **Rcon**[$i$] | $[x^{i-1}, 0, 0, 0]$ in $GF(2^8)$ con $m(x)=x^8+x^4+x^3+x+1$ |

#### Tabella Rcon (AES-128/192/256 usano primi 10/8/7 valori)
| $i$ | $x^{i-1}$ (hex) | $i$ | $x^{i-1}$ (hex) |
|---|---|---|---|
| 1 | 0x01 | 6 | 0x20 |
| 2 | 0x02 | 7 | 0x40 |
| 3 | 0x04 | 8 | 0x80 |
| 4 | 0x08 | 9 | 0x1b |
| 5 | 0x10 | 10 | 0x36 |

> **Derivazione**: $x^0=1$, $x^1=x$, $x^2$, $x^3$, $x^4$, $x^5$, $x^6$, $x^7$, $x^8 \equiv x^4+x^3+x+1 = \mathtt{0x1b}$, $x^9 \equiv x \cdot \mathtt{0x1b} = \mathtt{0x36}$, ...

### 4. AES-128 Key Expansion (Dettaglio Completo)

**Parametri**: $N_k=4$, $N_r=10$, $W[0..43]$ (44 parole = 11 round key × 4 parole)

```
Master Key: W[0] W[1] W[2] W[3]

i=4:  temp=W[3] → i%4==0 → RotWord, SubWord, ^Rcon[1] → W[4]=W[0]^temp
i=5:  temp=W[4] → W[5]=W[1]^temp
i=6:  temp=W[5] → W[6]=W[2]^temp
i=7:  temp=W[6] → W[7]=W[3]^temp
i=8:  temp=W[7] → i%4==0 → RotWord, SubWord, ^Rcon[2] → W[8]=W[4]^temp
...
i=40: temp=W[39] → i%4==0 → ^Rcon[10] → W[40]=W[36]^temp
i=41: W[41]=W[37]^W[40]
i=42: W[42]=W[38]^W[41]
i=43: W[43]=W[39]^W[42]
```

**Round Key $K_j$** = $W[4j], W[4j+1], W[4j+2], W[4j+3]$ per $j=0..10$

### 5. AES-192 Key Expansion

**Parametri**: $N_k=6$, $N_r=12$, $W[0..51]$ (52 parole = 13 round key × 4 parole)

Condizione `i % Nk == 0` → ogni 6 parole (i=6, 12, 18, 24, 30, 36, 42, 48)
- Usa `Rcon[1..8]` (8 valori per 12 round + 1 iniziale = 13 round key)

### 6. AES-256 Key Expansion

**Parametri**: $N_k=8$, $N_r=14$, $W[0..59]$ (60 parole = 15 round key × 4 parole)

**Due condizioni speciali**:
1. `i % 8 == 0` → RotWord, SubWord, ^Rcon[i/8] (i=8, 16, 24, 32, 40, 48, 56) — usa `Rcon[1..7]`
2. `i % 8 == 4` → **Solo SubWord** (extra non-linearietà) (i=12, 20, 28, 36, 44, 52)

> [!WARNING] **Related-Key Attacks su AES-256** (Biryukov, Khovratovich, Nikolić 2009)
> - **Key schedule AES-256 ha simmetrie** sfruttabili con chiavi correlate
> - Attacco: $2^{99.5}$ tempo, $2^{77}$ memoria, $2^{64}$ dati (related-key)
> - **Non pratico** (richiede chiavi con relazione nota, non chiavi casuali)
> - **AES-128 non affetto** (key schedule più semplice, no extra SubWord)
> - **Raccomandazione**: Usa AES-128 per nuova implementazione (margine sicurezza sufficiente, key schedule più robusto), o deriva chiavi con HKDF da master key

### 5. Vettori di Test FIPS 197 Appendix A (AES-128)

**Master Key**: `2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c`

**Round Key 0 (K0)**: `2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c` (= master key)
**Round Key 1 (K1)**: `a0 fa fe 17 88 54 2c b1 23 a3 39 39 2a 6c 76 05`
**Round Key 2 (K2)**: `62 6f 3c 94 1a 7f 0f 4f 3a e5 57 7a 01 4d 9f 6b`
...
**Round Key 10 (K10)**: `d6 aa 74 fd d2 af 72 fa da a6 78 f1 d6 ab 76 fe`

**Plaintext**: `6b c1 be e2 2e 40 9f 96 e9 3d 7e 11 73 93 17 2a`
**Ciphertext**: `3a d7 7b b4 0d 7a 36 60 a8 9e ca f3 24 66 ef 97`

### 6. Key Schedule Equivalente per Decifratura

Per decifratura AES, serve **InvMixColumns** che usa costanti `0e, 0b, 0d, 09`.
Invece di calcolare inverse round key, si può usare **Equivalent Inverse Cipher**:

```python
# Pre-compute "decryption round keys" = InvMixColumns(encryption round keys)
# K0_dec = K10
# K1_dec = InvMixColumns(K9)
# K2_dec = InvMixColumns(K8)
# ...
# K9_dec = InvMixColumns(K1)
# K10_dec = K0
```

Questo permette di usare **stessa struttura round** per enc/dec (solo chiavi diverse).

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Key Expansion AES-128 Completa (Python)
```python
# S-Box AES (precalcolata)
S_BOX = [
    0x63, 0x7c, 0x77, 0x7b, 0xf2, 0x6b, 0x6f, 0xc5, 0x30, 0x01, 0x67, 0x2b, 0xfe, 0xd7, 0xab, 0x76,
    0xca, 0x82, 0xc9, 0x7d, 0xfa, 0x59, 0x47, 0xf0, 0xad, 0xd4, 0xa2, 0xaf, 0x9c, 0xa4, 0x72, 0xc0,
    0xb7, 0xfd, 0x93, 0x26, 0x36, 0x3f, 0xf7, 0xcc, 0x34, 0xa5, 0xe5, 0xf1, 0x71, 0xd8, 0x31, 0x15,
    0x04, 0xc7, 0x23, 0xc3, 0x18, 0x96, 0x05, 0x9a, 0x07, 0x12, 0x80, 0xe2, 0xeb, 0x27, 0xb2, 0x75,
    0x09, 0x83, 0x2c, 0x1a, 0x1b, 0x6e, 0x5a, 0xa0, 0x52, 0x3b, 0xd6, 0xb3, 0x29, 0xe3, 0x2f, 0x84,
    0x53, 0xd1, 0x00, 0xed, 0x20, 0xfc, 0xb1, 0x5b, 0x6a, 0xcb, 0xbe, 0x39, 0x4a, 0x4c, 0x58, 0xcf,
    0xd0, 0xef, 0xaa, 0xfb, 0x43, 0x4d, 0x33, 0x85, 0x45, 0xf9, 0x02, 0x7f, 0x50, 0x3c, 0x9f, 0xa8,
    0x51, 0xa3, 0x40, 0x8f, 0x92, 0x9d, 0x38, 0xf5, 0xbc, 0xb6, 0xda, 0x21, 0x10, 0xff, 0xf3, 0xd2,
    0xcd, 0x0c, 0x13, 0xec, 0x5f, 0x97, 0x44, 0x17, 0xc4, 0xa7, 0x7e, 0x3d, 0x64, 0x5d, 0x19, 0x73,
    0x60, 0x81, 0x4f, 0xdc, 0x22, 0x2a, 0x90, 0x88, 0x46, 0xee, 0xb8, 0x14, 0xde, 0x5e, 0x0b, 0xdb,
    0xe0, 0x32, 0x3a, 0x0a, 0x49, 0x06, 0x24, 0x5c, 0xc2, 0xd3, 0xac, 0x62, 0x91, 0x95, 0xe4, 0x79,
    0xe7, 0xc8, 0x37, 0x6d, 0x8d, 0xd5, 0x4e, 0xa9, 0x6c, 0x56, 0xf4, 0xea, 0x65, 0x7a, 0xae, 0x08,
    0xba, 0x78, 0x25, 0x2e, 0x1c, 0xa6, 0xb4, 0xc6, 0xe8, 0xdd, 0x74, 0x1f, 0x4b, 0xbd, 0x8b, 0x8a,
    0x70, 0x3e, 0xb5, 0x66, 0x48, 0x03, 0xf6, 0x0e, 0x61, 0x35, 0x57, 0xb9, 0x86, 0xc1, 0x1d, 0x9e,
    0xe1, 0xf8, 0x98, 0x11, 0x69, 0xd9, 0x8e, 0x94, 0x9b, 0x1e, 0x87, 0xe9, 0xce, 0x55, 0x28, 0xdf,
    0x8c, 0xa1, 0x89, 0x0d, 0xbf, 0xe6, 0x42, 0x68, 0x41, 0x99, 0x2d, 0x0f, 0xb0, 0x54, 0xbb, 0x16,
]

RCON = [0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80, 0x1b, 0x36]

def rot_word(w: int) -> int:
    return ((w << 8) & 0xFFFFFFFF) | (w >> 24)

def sub_word(w: int) -> int:
    return (S_BOX[(w >> 24) & 0xFF] << 24) | \
           (S_BOX[(w >> 16) & 0xFF] << 16) | \
           (S_BOX[(w >> 8) & 0xFF] << 8) | \
           S_BOX[w & 0xFF]

def key_expansion_128(master_key: bytes) -> list[int]:
    """Restituisce W[0..43] come interi 32-bit"""
    assert len(master_key) == 16
    W = [int.from_bytes(master_key[i:i+4], 'big') for i in range(0, 16, 4)]
    
    for i in range(4, 44):
        temp = W[i-1]
        if i % 4 == 0:
            temp = sub_word(rot_word(temp)) ^ (RCON[i//4 - 1] << 24)
        W.append(W[i-4] ^ temp)
    return W

# Test FIPS 197
master = bytes.fromhex("2b7e151628aed2a6abf7158809cf4f3c")
W = key_expansion_128(master)

print("Round Keys (hex):")
for r in range(11):
    rk = [f"{W[4*r+j]:08x}" for j in range(4)]
    print(f"  K{r}: {' '.join(rk)}")

# Verifica K1
assert W[4] == 0xa0fafe17
assert W[5] == 0x88542cb1
assert W[6] == 0x23a33939
assert W[7] == 0x2a6c7605
print("✅ K1 matches FIPS 197")
```

### Esercizio 2: AES-256 Key Expansion (Extra SubWord)
```python
def key_expansion_256(master_key: bytes) -> list[int]:
    assert len(master_key) == 32
    W = [int.from_bytes(master_key[i:i+4], 'big') for i in range(0, 32, 4)]
    
    for i in range(8, 60):
        temp = W[i-1]
        if i % 8 == 0:
            temp = sub_word(rot_word(temp)) ^ (RCON[i//8 - 1] << 24)
        elif i % 8 == 4:
            temp = sub_word(temp)  # EXTRA SubWord per AES-256
        W.append(W[i-8] ^ temp)
    return W

# Test: verifica che extra SubWord rompe simmetrie
# Se due chiavi master differiscono solo in W[4..7], 
# extra SubWord propaga differenza diversamente
```

### Esercizio 3: Feistel Decryption = Encryption with Reversed Keys
```python
def feistel_encrypt(plaintext: int, keys: list[int], rounds: int, F) -> int:
    """Feistel encryption - block size = 2 * word_size"""
    n = 32  # half-block size (example)
    mask = (1 << n) - 1
    L = (plaintext >> n) & mask
    R = plaintext & mask
    
    for i in range(rounds):
        L, R = R, L ^ F(R, keys[i])
    
    return (L << n) | R  # Note: final swap NOT done in some definitions

def feistel_decrypt(ciphertext: int, keys: list[int], rounds: int, F) -> int:
    """Feistel decryption - SAME F, REVERSED keys"""
    n = 32
    mask = (1 << n) - 1
    L = (ciphertext >> n) & mask
    R = ciphertext & mask
    
    for i in reversed(range(rounds)):
        L, R = R ^ F(L, keys[i]), L  # Inverse operations
    
    return (L << n) | R

# Test con F semplice
def F_simple(x: int, k: int) -> int:
    return (x * 31 + k) & 0xFFFFFFFF  # Non-invertibile!

keys = [0x12345678, 0x9abcdef0, 0x13579bdf, 0x2468ace0]
plaintext = 0xdeadbeefcafebabe

ct = feistel_encrypt(plaintext, keys, 4, F_simple)
pt = feistel_decrypt(ct, keys, 4, F_simple)

assert pt == plaintext
print("✅ Feistel decryption works with reversed keys!")
```

---

## ❓ Domande di Richiamo

1. **Feistel**: Perché decifratura usa **stessa $F$** con chiavi inverse? Dimostra per 1 round.
2. **Key Expansion AES-128**: Quante volte viene applicato `SubWord` + `RotWord` + `Rcon`? (Hint: $N_r$ volte)
3. **AES-256 Extra SubWord**: A cosa serve `SubWord` extra quando `i % 8 == 4`?
4. **Related-Key AES-256**: L'attacco di Biryukov et al. è pratico per chiavi generate casualmente? Perché?
5. **Rcon**: Calcola `Rcon[5]` manualmente in $GF(2^8)$ con $m(x)=x^8+x^4+x^3+x+1$.
6. **Equivalent Inverse Cipher**: Perché `InvMixColumns` si applica alle round key 1..9 ma non a K0 e K10?
7. **Feistel vs SPN**: Quale struttura permette parallelismo completo su tutto il blocco?

<details><summary>💡 Risposte</summary>

1. Cifratura: $L_1=R_0$, $R_1=L_0 \oplus F(R_0,K_1)$. Decifratura: $R_0=L_1$, $L_0=R_1 \oplus F(L_1,K_1) = (L_0 \oplus F(R_0,K_1)) \oplus F(R_0,K_1) = L_0$.
2. **10 volte** (per $i=4,8,12,16,20,24,28,32,36,40$ → $i/4 = 1..10$ = $N_r$ volte).
3. Rompe simmetrie nel key schedule, aumenta non-linearità, mitiga (parzialmente) related-key attacks. Senza, schedule AES-256 avrebbe pattern periodici ogni 8 parole.
4. **No, non pratico**: richiede $2^{64}$ testi scelti con chiavi correlate (relazione nota). Chiavi casuali → nessuna relazione nota. Ma AES-128 preferito per margine sicurezza.
5. $x^4 = 0x10$, $x^5 = x \cdot 0x10 = 0x20$ (xtime). In GF(2^8): xtime(0x10) = 0x20. Quindi Rcon[5] = 0x20.
6. K0 e K10 usati solo per `AddRoundKey` (prima e ultima) — `InvMixColumns` non serve perché non c'è `MixColumns` prima di K0 né dopo K10.
7. **SPN (AES)**: tutto blocco 128-bit processato parallelmente ogni round. **Feistel**: solo metà blocco per round, dipendenza sequenziale L/R.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `Approfondimenti e bibliografia/_Feistel-AES_20Key_20expansion.pdf` (*da verificare*)
- **FIPS 197** (AES) Appendix A: <https://csrc.nist.gov/publications/detail/fips/197/final>
- **The Design of Rijndael** (Daemen, Rijmen) — Cap. 3 (Key Schedule), Cap. 7 (Wide Trail)
- **Biryukov, Khovratovich, Nikolić 2009**: "Related-Key Cryptanalysis of the Full AES-192 and AES-256" — <https://eprint.iacr.org/2009/317>
- **NIST SP 800-38A** (Block Cipher Modes) — Appendix per key schedule
- **Collegamenti repo**: [[04-crittografia-des-aes]] (AES round, S-Box, MixColumns), [[06-rsa-crittografia-pubblica]] (CRT parallelo simile a SPN)

---

> **Navigazione**: [[_MOC]] ← [[approfondimenti/aritmetica-modulare]] | Approfondimento Feistel/AES Key Expansion | [[approfondimenti/shattered-sha1-collision]] →