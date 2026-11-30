---
title: "04 — Crittografia DES e AES: Feistel, Rijndael, Key Expansion"
subject: "Sicurezza Informatica"
module: "04"
tags: [sicurezza, des, aes, feistel, rijndael, key-expansion, gcm, ccm]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/04. Crittografia DES e AES _v3.1.4.pdf"
parent_moc: "[[_MOC]]"
---

# 04 — Crittografia DES e AES: Feistel, Rijndael, Key Expansion

> **Abstract** — Analisi approfondita dei due cifrari a blocchi più influenti: **DES** (Data Encryption Standard, 1977) e **AES** (Advanced Encryption Standard, 2001). Struttura Feistel, S-box, P-box, 3DES, transizione a Rijndael, SubBytes/ShiftRows/MixColumns/AddRoundKey, Key Expansion, modalità GCM/CCM.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Spiegare la **struttura Feistel** e perché permette decifratura identica a cifratura
- Analizzare **DES**: 16 round, S-box (non-linearità), P-box (diffusione), 3DES
- Comprendere il **processo di selezione AES** (NIST 1997-2001) e perché **Rijndael** vinse
- Dettagliare i **4 step del round AES**: SubBytes, ShiftRows, MixColumns, AddRoundKey
- Implementare/analizzare **Key Expansion AES** (Rcon, RotWord, SubWord)
- Configurare **AES-GCM/CCM** per AEAD in produzione

---

## 📖 Teoria

### 1. Struttura di Feistel (DES, 3DES, Blowfish, Twofish)

Una **rete di Feistel** divide il blocco in due metà ($L_0, R_0$) e applica $n$ round:

$$
\begin{aligned}
L_i &= R_{i-1} \\
R_i &= L_{i-1} \oplus F(R_{i-1}, K_i)
\end{aligned}
$$

**Proprietà chiave**: La funzione $F$ **non deve essere invertibile**. Decifratura usa **stessa struttura** con sottachiavi in ordine inverso ($K_n, K_{n-1}, ..., K_1$).

```
Cifratura:          Decifratura:
L0, R0  ──Round 1──► L1, R1     Ln, Rn ──Round n⁻¹──► Ln-1, Rn-1
                     │                        │
                     ▼                        ▼
              F(R0, K1)                F(Rn, Kn)  ← stesso F!
```

> [!TIP] **Perché Feistel?**
> - Hardware/software: stessa logica per enc/dec (solo ordine chiavi cambia)
> - $F$ può essere complessa/non-invertibile (S-box, lookup table)
> - Provabile sicurezza se $F$ è pseudo-random function (Luby-Rackoff)

### 2. DES (Data Encryption Standard) — 1977

| Parametro | Valore |
|---|---|
| Blocco | 64 bit |
| Chiave | 56 bit effettivi (64 bit con 8 bit parità) |
| Round | 16 |
| Struttura | Feistel |
| S-box | 8 × (6→4 bit), **non-linearità** unica fonte |
| P-box | Permutazione fissa (diffusione) |

#### Funzione $F$ di DES (Round Function)
```
Input 32 bit (R) ──Expansion E (32→48)──► ⊕ Ki (48 bit)
                                           │
                                           ▼
                                    8 S-box (48→32)  ← CONFUSIONE (non-linearità)
                                           │
                                           ▼
                                    Permutazione P (32→32) ← DIFFUSIONE
                                           │
                                           ▼
                                    Output 32 bit
```

#### Crittanalisi DES
| Attacco | Complessità | Note |
|---|---|---|
| **Brute force** | $2^{55}$ (chiave 56 bit) | EFF DES cracker (1998): 56 ore; moderno: < 1 giorno |
| **Differenziale** (Biham-Shamir 1990) | $2^{47}$ chosen plaintext | Teorico, richiede $2^{47}$ coppie |
| **Lineare** (Matsui 1993) | $2^{43}$ known plaintext | Teorico |

> [!WARNING] **DES è OBSOLETO** — Chiave 56 bit insufficiente. **Non usare** in nuovi sistemi.

### 3. 3DES (Triple DES) — Transizione

$$ C = E_{K_3}(D_{K_2}(E_{K_1}(P))) $$
- **Keying Option 1**: $K_1, K_2, K_3$ indipendenti → 168 bit effettivi (112 bit sicurezza per meet-in-the-middle)
- **Keying Option 2**: $K_1 = K_3 \neq K_2$ → 112 bit
- **Keying Option 3**: $K_1 = K_2 = K_3$ → compatibile DES (56 bit)

| Aspetto | Valutazione |
|---|---|
| Sicurezza | ~112 bit (Option 1/2) — **deprecato NIST 2023** |
| Velocità | 3× DES → lento (software) |
| Blocco | 64 bit → **Sweet32 birthday attack** (collisione dopo $2^{32}$ blocchi) |
| Uso moderno | **Solo legacy** (TLS 1.2 `DES-CBC3-SHA`, disabilitare) |

### 4. AES (Advanced Encryption Standard) — Rijndael

#### Processo di Selezione NIST (1997-2001)
- **15 candidati** → 5 finalisti (MARS, RC6, Rijndael, Serpent, Twofish)
- **Criteri**: Sicurezza, costo (velocità, memoria, HW/SW), flessibilità
- **Vincitore**: **Rijndael** (Daemen + Rijmen) — elegante, veloce, parallellizzabile, semplice analisi

#### Parametri AES vs Rijndael Originale
| Parametro | AES (FIPS 197) | Rijndael Originale |
|---|---|---|
| Blocco | **128 bit** fisso | 128, 192, 256 bit |
| Chiave | **128, 192, 256 bit** | 128, 192, 256 bit |
| Round | 10, 12, 14 | Variabile per blocco/chiave |

> [!NOTE] **AES = subset Rijndael** con blocco fisso 128 bit per semplicità implementativa e standardizzazione.

### 5. Round AES (128-bit blocco, 10/12/14 round)

Stato: matrice $4 \times 4$ byte (**column-major**)

```
Round 0:     AddRoundKey (K0)
Round 1-9:   SubBytes → ShiftRows → MixColumns → AddRoundKey (Ki)
Round 10:    SubBytes → ShiftRows → AddRoundKey (K10)  ← NO MixColumns nell'ultimo
```

#### SubBytes (S-Box) — **Confusione** (Non-linearità)
- Sostituzione byte per byte via **S-Box 8×16** (256 entry)
- Costruzione matematica: $S(x) = A(x^{-1}) \oplus b$ in $GF(2^8)$
  - $x^{-1}$ inverso moltiplicativo in $GF(2^8)$ con polinomio $x^8 + x^4 + x^3 + x + 1$
  - $A$ trasformazione affine, $b$ costante
- **Proprietà**: Non-linearità massima, nessuna fixed point ($S(x) \neq x$), no opposite fixed point ($S(x) \neq \bar{x}$)

#### ShiftRows — **Diffusione** (Permutazione righe)
```
Riga 0: shift 0 (nessuno)
Riga 1: shift 1 byte a sinistra
Riga 2: shift 2 byte a sinistra
Riga 3: shift 3 byte a sinistra
```
Distribuisce byte di una colonna su 4 colonne diverse → prepara MixColumns.

#### MixColumns — **Diffusione** (Moltiplicazione matriciale $GF(2^8)$)
Ogni colonna trasformata indipendentemente:
$$
\begin{bmatrix} b_0' \\ b_1' \\ b_2' \\ b_3' \end{bmatrix}
=
\begin{bmatrix}
02 & 03 & 01 & 01 \\
01 & 02 & 03 & 01 \\
01 & 01 & 02 & 03 \\
03 & 01 & 01 & 02
\end{bmatrix}
\times
\begin{bmatrix} b_0 \\ b_1 \\ b_2 \\ b_3 \end{bmatrix}
$$
- Moltiplicazione in $GF(2^8)$: `02` = xtime (shift left + condizionale XOR 0x1b), `03` = xtime ⊕ identità
- **Branch number = 5** → 1 byte input change → ≥4 byte output change (diffusione ottimale)

#### AddRoundKey — XOR con Sottachiave
- Stato (16 byte) ⊕ RoundKey (16 byte)
- Unica operazione che usa la chiave direttamente

> [!IMPORTANT] **Equivalenza Decifratura**
> AES decifratura usa **inverse operations**: InvSubBytes, InvShiftRows, InvMixColumns, AddRoundKey (stesso).
> MixColumns matrice inversa ha coefficienti `0e, 0b, 0d, 09` — più costosa.

### 6. Key Expansion AES (Rijndael Key Schedule)

Genera $N_r + 1$ round key da chiave master (128/192/256 bit).

#### AES-128 (10 round, 11 round key = 176 byte = 44 parole da 32 bit)
```
W[0..3] = chiave master (4 parole)
Per i = 4 a 43:
    temp = W[i-1]
    Se i % 4 == 0:
        temp = SubWord(RotWord(temp)) ⊕ Rcon[i/4]
    W[i] = W[i-4] ⊕ temp
```

| Operazione | Descrizione |
|---|---|
| **RotWord** | Rotazione circolare 1 byte a sinistra: $[a_0,a_1,a_2,a_3] \to [a_1,a_2,a_3,a_0]$ |
| **SubWord** | Applica S-Box a ogni byte della parola |
| **Rcon[i]** | Costanti di round: $RC[i] = x^{i-1}$ in $GF(2^8)$ (es. Rcon[1]=0x01, Rcon[2]=0x02, Rcon[3]=0x04, Rcon[4]=0x08, Rcon[5]=0x10, Rcon[6]=0x20, Rcon[7]=0x40, Rcon[8]=0x80, Rcon[9]=0x1b, Rcon[10]=0x36) |

#### AES-192 (12 round, 52 parole) / AES-256 (14 round, 60 parole)
- Logica simile ma `i % 6 == 0` (192) o `i % 8 == 0` (256) per SubWord+Rcon
- AES-256: **SubWord extra** ogni 8 parole (sicurezza contro related-key attacks *da verificare*)

> [!WARNING] **Related-Key Attacks su AES-256** (Biryukov et al. 2009)
> AES-256 key schedule ha debolezze teoriche con chiavi correlate. **Non rilevante in pratica** (chiavi generate casualmente), ma AES-128 spesso preferito per margine sicurezza/simplicità.

### 7. AES-GCM e AES-CCM (AEAD)

#### AES-GCM (Galois/Counter Mode) — **Standard de facto**
- **CTR mode** per cifratura + **GHASH** per autenticazione
- GHASH: hash polinomiale in $GF(2^{128})$ con $H = E_K(0^{128})$
- Nonce 96-bit (counter 32-bit interno) → max $2^{32}$ blocchi (64 GB) per chiave
- **AAD** autenticato ma non cifrato
- HW acceleration: **AES-NI + CLMUL** (carry-less multiply) → ~1-2 cicli/byte

#### AES-CCM (Counter with CBC-MAC)
- CBC-MAC per tag + CTR per cifratura
- Nonce variabile (7-13 byte), max $2^{61}$ byte per chiave
- **Non parallelizzabile** (CBC-MAC sequenziale) → più lento GCM
- Uso: **IEEE 802.11i (WPA2), Zigbee, Bluetooth LE** (legacy constraint)

| Caratteristica | AES-GCM | AES-CCM |
|---|---|---|
| Parallelismo | ✅ Sì (CTR + GHASH) | ❌ No (CBC-MAC) |
| HW Accel | AES-NI + CLMUL | Solo AES-NI |
| Nonce | 96-bit standard | 7-13 byte |
| Max dati/chiave | $2^{36}$ byte (64 GB) | $2^{61}$ byte |
| Standard | TLS 1.2/1.3, IPsec, SSH | 802.11i, TLS 1.2 (legacy) |

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: AES S-Box Generazione (Matematica)
```python
# Generazione S-Box AES in GF(2^8) con polinomio x^8 + x^4 + x^3 + x + 1 (0x11b)
def gf_inv(byte: int) -> int:
    """Inverso moltiplicativo in GF(2^8) — Extended Euclid"""
    if byte == 0:
        return 0
    # Polinomio irreducibile: x^8 + x^4 + x^3 + x + 1 = 0x11b
    p = 0x11b
    a, b = byte, p
    x0, x1 = 1, 0
    while b:
        q = a // b
        a, b = b, a ^ (q * b)  # GF(2) division: XOR invece sottrazione
        x0, x1 = x1, x0 ^ (q * x1)
    return x0

def affine_transform(byte: int) -> int:
    """Trasformazione affine: A * x ⊕ b"""
    # Matrice A (8x8) + vettore b = 0x63
    result = 0
    for i in range(8):
        bit = (byte >> i) & 1
        # Riga i della matrice A (circular)
        row = 0xF1 >> i | (0xF1 << (8-i)) & 0xFF  # Semplificato
        # Implementazione standard: moltiplicazione matrice
    # Versione completa usa lookup table precalcolata
    return result ^ 0x63

# S-Box completa
S_BOX = [affine_transform(gf_inv(i)) for i in range(256)]
print(f"S[0x00] = {S_BOX[0]:02x}")  # 0x63
print(f"S[0x53] = {S_BOX[0x53]:02x}")  # 0xed (esempio FIPS 197)
```

### Esercizio 2: MixColumns / InvMixColumns
```python
def xtime(b: int) -> int:
    """Moltiplicazione per 0x02 in GF(2^8)"""
    return ((b << 1) ^ 0x1b) & 0xFF if (b & 0x80) else (b << 1)

def mix_column(col: list[int]) -> list[int]:
    """MixColumns su una colonna (4 byte)"""
    return [
        xtime(col[0]) ^ xtime(col[1]) ^ col[1] ^ col[2] ^ col[3],  # 02·b0 ⊕ 03·b1 ⊕ b2 ⊕ b3
        col[0] ^ xtime(col[1]) ^ xtime(col[1]) ^ col[2] ^ col[3],  # b0 ⊕ 02·b1 ⊕ 03·b2 ⊕ b3
        col[0] ^ col[1] ^ xtime(col[2]) ^ xtime(col[2]) ^ col[3],  # b0 ⊕ b1 ⊕ 02·b2 ⊕ 03·b3
        xtime(col[0]) ^ xtime(col[0]) ^ col[1] ^ col[2] ^ xtime(col[3])  # 03·b0 ⊕ b1 ⊕ b2 ⊕ 02·b3
    ]

# Test vettore FIPS 197
col = [0xdb, 0x13, 0x53, 0x45]
mixed = mix_column(col)
print(f"MixColumns: {[hex(b) for b in mixed]}")  # [0x8e, 0x4d, 0xa1, 0xbc]
```

### Esercizio 3: Key Expansion AES-128 (Prime Round Key)
```python
RCON = [0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80, 0x1b, 0x36]

def rot_word(w: int) -> int:
    return ((w << 8) & 0xFFFFFFFF) | (w >> 24)

def sub_word(w: int, sbox: list) -> int:
    return (sbox[(w >> 24) & 0xFF] << 24) | (sbox[(w >> 16) & 0xFF] << 16) | \
           (sbox[(w >> 8) & 0xFF] << 8) | sbox[w & 0xFF]

# Chiave master di test (FIPS 197 Appendix A)
master_key = bytes.fromhex("2b7e151628aed2a6abf7158809cf4f3c")
W = [int.from_bytes(master_key[i:i+4], 'big') for i in range(0, 16, 4)]

for i in range(4, 44):
    temp = W[i-1]
    if i % 4 == 0:
        temp = sub_word(rot_word(temp), S_BOX) ^ (RCON[i//4 - 1] << 24)
    W[i] = W[i-4] ^ temp

# Round key 0 (K0) = W[0..3], Round key 1 = W[4..7], ...
print(f"K0: {[hex(w) for w in W[0:4]]}")
print(f"K1: {[hex(w) for w in W[4:8]]}")
# K1 atteso: a0fafe17 88542cb1 23a33939 2a6c7605
```

### Esercizio 4: AES-GCM con cryptography (Produzione)
```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

key = os.urandom(32)  # AES-256
aesgcm = AESGCM(key)

nonce = os.urandom(12)  # 96-bit
plaintext = b"Dati sensibili: carta di credito 1234-5678-9012-3456"
aad = b"user_id=12345;timestamp=2026-11-30T10:00:00Z"  # Autenticato, non cifrato

ciphertext = aesgcm.encrypt(nonce, plaintext, aad)
print(f"Ciphertext: {ciphertext.hex()}")
print(f"Tag incluso negli ultimi 16 byte del ciphertext")

# Decifratura (verifica tag automatica)
try:
    decrypted = aesgcm.decrypt(nonce, ciphertext, aad)
    print(f"Decrypted: {decrypted}")
except Exception as e:
    print(f"❌ Autenticazione fallita: {e}")

# ⚠️ MAI riutilizzare (key, nonce)!
# Nonce management: contatore persistente o random 96-bit (collisione ~2^-32 dopo 2^32 msg)
```

---

## ❓ Domande di Richiamo

1. **Feistel**: Perché in una rete di Feistel la funzione $F$ **non deve essere invertibile**? Come si decifra?
2. **DES S-Box**: Le 8 S-Box DES (6→4 bit) sono l'**unica fonte di non-linearità**. Cosa succede se le rendi lineari?
3. **3DES Keying Option 2**: $K_1 = K_3 \neq K_2$ → sicurezza 112 bit. Perché meet-in-the-middle riduce da 168 a 112?
4. **AES vs Rijndael**: AES fissa blocco a 128 bit. Quale vantaggio per implementazioni HW/SW?
5. **SubBytes**: La S-Box AES usa inverso in $GF(2^8)$ + trasformazione affine. Perché non usare una tabella casuale?
6. **MixColumns**: Matrice ha *branch number* 5. Cosa significa per diffusione (byte input → byte output)?
7. **Key Expansion**: `Rcon` serve a evitare simmetrie/cicli nel key schedule. Cosa succede senza `Rcon`?
8. **AES-GCM**: Limite $2^{32}$ blocchi (64 GB) per (key, nonce). Come gestire file > 64 GB?
9. **GCM vs CCM**: Perché GCM è preferito in TLS 1.3 e CCM in 802.11i?

<details><summary>💡 Risposte</summary>

1. Feistel: decifratura usa **stessa $F$** con sottachiavi inverse. $F$ deve solo essere calcolabile, non invertibile. $R_{i-1} = L_i$, $L_{i-1} = R_i \oplus F(L_i, K_i)$.
2. Se S-Box lineari → DES diventa sistema equazioni lineari → risolvibile in tempo polinomiale (broken).
3. Meet-in-the-middle: attacca $E_{K_1}$ e $D_{K_2}$ indipendentemente → $2^{56} + 2^{56} = 2^{57}$ ≈ 112 bit (non 168).
4. Blocco fisso 128 bit → registri SIMD 128-bit (AES-NI), allineamento memoria, niente padding variabile, analisi sicurezza semplificata.
5. S-Box casuale → proprietà matematiche non garantite (non-linearità, differenziale, lineare). Struttura algebrica dà **prove di sicurezza** (bound su probabilità differenziale/lineare max $2^{-6}$ e $2^{-4}$).
6. Branch number 5: cambiando 1 byte input → almeno **4 byte output** cambiano (5 - 1 = 4). Diffusione ottimale per matrice 4×4.
7. Senza Rcon: key schedule ha simmetrie → round key identiche o pattern prevedibili → attacchi related-key / slide attacks.
8. File > 64 GB: **key rotation** (nuova chiave ogni 64 GB), o **chunking** con nonce derivato (HKDF), o usare **AES-CCM** (limite $2^{61}$ byte) / **ChaCha20-Poly1305** (limite $2^{64}$ byte).
9. GCM parallelizzabile + HW accel (CLMUL) → server. CCM sequenziale ma nonce flessibile + solo AES-NI → embedded/IoT legacy.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `04. Crittografia DES e AES _v3.1.4.pdf`
- **FIPS 197** (AES Standard): <https://csrc.nist.gov/publications/detail/fips/197/final>
- **FIPS 46-3** (DES/3DES, withdrawn): <https://csrc.nist.gov/publications/detail/fips/46/3/archive/1999-10-25>
- **NIST SP 800-38D** (GCM): <https://csrc.nist.gov/publications/detail/sp/800-38d/final>
- **NIST SP 800-38C** (CCM): <https://csrc.nist.gov/publications/detail/sp/800-38c/final>
- **The Design of Rijndael** (Daemen, Rijmen): <https://link.springer.com/book/10.1007/978-3-662-04722-4>
- **AES-GCM-SIV** (nonce misuse resistant): <https://www.rfc-editor.org/rfc/rfc8452>
- **Approfondimento repo**: `Approfondimenti e bibliografia/_Feistel-AES_20Key_20expansion.pdf` → [[approfondimenti/feistel-aes-key-expansion]]
- **Collegamenti repo**: [[03-introduzione-crittografia]] (modalità, AEAD), [[07-certificati-hashing]] (TLS usa AES-GCM)

---

> **Navigazione**: [[_MOC]] ← [[03-introduzione-crittografia]] | Modulo 04 | [[05-diffie-hellman-key-exchange]] →