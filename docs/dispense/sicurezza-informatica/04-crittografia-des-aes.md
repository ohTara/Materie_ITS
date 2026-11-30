---
title: "04 — Crittografia DES e AES"
subject: "Sicurezza Informatica"
module: "04"
tags: [sicurezza, des, 3des, aes, rijndael, feistel, spn, key-expansion, modalita, gcm, ccm]
source_pdf: "Sicurezza_informatica/04. Crittografia DES e AES _v3.1.4.pdf"
created: 2026-11-30
updated: 2026-11-30
status: "completed"
parent_moc: "[[_MOC]]"
---

# 04 — Crittografia DES e AES

> [[_MOC|← Torna al MOC Sicurezza Informatica]] | **Precedente:** [[03-introduzione-crittografia|03 — Introduzione alla Crittografia]] | **Successivo:** [[05-diffie-hellman-key-exchange|05 — Diffie-Hellman-Merkle Key Exchange]]

---

## 📖 Abstract

Analisi storica e tecnica dei due pilastri della cifratura simmetrica: **DES** (Data Encryption Standard, 1977) e **AES** (Advanced Encryption Standard, 2001). Struttura **Feistel** (DES) vs **SPN** — Substitution-Permutation Network (AES). Key schedule, modalità operative, attacchi noti (brute force, meet-in-the-middle, related-key, side-channel) e best practice moderne.

---

## 🧠 Teoria

### DES — Data Encryption Standard (1977)

> [!info] **Storia**
> - Sviluppato IBM (Lucifer) → adottato NBS/NIST come FIPS 46
> - Chiave 56 bit + 8 bit parity = 64 bit nominali
> - Blocco 64 bit, 16 round Feistel
> - **Rotto**: EFF Deep Crack (1998) — 56 ore, $250k; COPACOBANA (2006) — 6.4 giorni, $10k

#### Struttura Feistel (DES)

```
Plaintext (64 bit) → Initial Permutation (IP) → L₀ || R₀ (32+32 bit)
                                                    │
                        16 Round Feistel           ▼
                        ┌─────────────────────────────────┐
                        │  Lᵢ = Rᵢ₋₁                      │
                        │  Rᵢ = Lᵢ₋₁ ⊕ f(Rᵢ₋₁, Kᵢ)       │
                        │  f = Expansion(32→48) ⊕ Kᵢ    │
                        │       → S-boxes (48→32)        │
                        │       → Permutation P          │
                        └─────────────────────────────────┘
                                                    │
                              Swap finale (R₁₆ || L₁₆) │
                                                    ▼
                              Inverse Initial Permutation (IP⁻¹)
                                                    │
                                                    ▼
                                            Ciphertext (64 bit)
```

> [!tip] **Proprietà Feistel**
> - Struttura **invertibile** anche se $f$ non lo è
> - Decifratura = stesso algoritmo con subkey ordine inverso ($K_{16} \to K_1$)
> - Metà blocco invariato per round → diffusione più lenta di SPN

#### Key Schedule DES

- Chiave 56 bit → **PC-1** (permuted choice 1) → 28+28 bit (C₀, D₀)
- Per round $i$: **left shift** (1 o 2 posizioni per round) → **PC-2** (48 bit) → $K_i$
- Shift schedule: 1,1,2,2,2,2,2,2,1,2,2,2,2,2,2,1 (totale 28 shift = ciclo completo)
- **Debolezza**: chiavi deboli (4), semi-deboli (12), complementarietà $E_K(P) = \overline{E_{\overline{K}}(\overline{P})}$

### 3DES (Triple DES) — EDE Mode

> [!warning] **Deprecato NIST SP 800-131A (2017), rimosso TLS 1.3**

| Variante | Chiavi effettive | Sicurezza | Note |
|---|---|---|---|
| **3DES-EDE2** | $K_1, K_2, K_1$ | 112 bit | 2 chiavi indipendenti |
| **3DES-EDE3** | $K_1, K_2, K_3$ | 168 bit (112 bit meet-in-the-middle) | 3 chiavi indipendenti |

**Meet-in-the-middle su 3DES-EDE3:**
$$ C = E_{K_3}(D_{K_2}(E_{K_1}(P))) $$
Attacco: calcola $E_{K_1}(P)$ per tutti $K_1$ (2⁵⁶) e $D_{K_3}(C)$ per tutti $K_3$ (2⁵⁶), match su $D_{K_2}$ → complessità ~2¹¹² operazioni, 2⁵⁶ memoria.

**Sweet32 (CVE-2016-2183):** Birthday attack su blocco 64 bit → collisioni dopo ~2³² blocchi (32 GB). Mitigazione: rinegozia chiave spesso, migrare ad AES.

### AES — Advanced Encryption Standard (Rijndael, 2001)

> [!info] **Selezione NIST (1997-2001)**
> 15 candidati → 5 finalisti (MARS, RC6, Rijndael, Serpent, Twofish) → **Rijndael** (Daemen, Rijmen) vince per: sicurezza, prestazioni SW/HW, flessibilità, semplicità.

#### Parametri AES (subset Rijndael)

| Parametro | Valore |
|---|---|
| **Dimensione blocco** | **128 bit** fisso (Rijndael supportava 128/192/256) |
| **Dimensione chiave** | **128, 192, 256 bit** (AES-128, AES-192, AES-256) |
| **Round** | 10 (128), 12 (192), 14 (256) |
| **Struttura** | **SPN** (Substitution-Permutation Network) |

#### Struttura Round AES (SPN)

```
State (4×4 byte = 128 bit)
    │
    ├── SubBytes    → S-box non-lineare (GF(2⁸) inverso + affine)
    ├── ShiftRows   → Permutazione righe (diffusione orizzontale)
    ├── MixColumns  → Moltiplicazione matrice GF(2⁸) (diffusione verticale)
    └── AddRoundKey → XOR con subkey round
```

**Ultimo round:** No MixColumns (solo SubBytes, ShiftRows, AddRoundKey).
**Primo round:** Solo AddRoundKey (whitening).

#### S-box AES (SubBytes)

- Basata su **inverso moltiplicativo in GF(2⁸)** + trasformazione affine
- $S(x) = A(x^{-1}) \oplus b$ per $x \neq 0$, $S(0) = b$
- Proprietà: non-linearità massima, resistenza attacchi differenziali/lineari
- **Niente "nothing-up-my-sleeve"** — costanti matematiche derivate

#### MixColumns

- Moltiplicazione matrice circolante su GF(2⁸) con polinomio $x^4+1$
- Ogni colonna trasformata indipendentemente
- Matrice MDS (Maximum Distance Separable) → **branch number 5** (diffusione ottimale)
- Implementazione efficiente: `xtime` (moltiplicazione per $x$ = shift + conditional XOR 0x1b)

#### Key Expansion (Key Schedule)

| Chiave | Round | Parole (32-bit) | Espansione |
|---|---|---|---|
| AES-128 | 10 | 44 (4×11) | $W[i] = W[i-4] \oplus T(W[i-1])$ ogni 4 parole |
| AES-192 | 12 | 52 (4×13) | $W[i] = W[i-6] \oplus T(W[i-1])$ ogni 6 parole |
| AES-256 | 14 | 60 (4×15) | $W[i] = W[i-8] \oplus T(W[i-1])$ ogni 8 parole (+ SubBytes extra) |

**Funzione T (per generazione subkey):**
```
T(W) = SubBytes(RotWord(W)) ⊕ Rcon[i/4]
```
- **RotWord**: rotazione byte sinistra [a,b,c,d] → [b,c,d,a]
- **Rcon**: costanti round ($x^{i-1}$ in GF(2⁸)) — nothing-up-my-sleeve

> [!warning] **Attacchi Related-Key su AES-192/256**
> Key schedule AES-256 ha struttura più debole → attacchi related-key (Birukov et al. 2009) complessità 2⁹⁹. **Non rilevante in pratica** (richiede chiavi correlate scelte da attacker). AES-128 key schedule più robusto. Per new designs: **AES-128** o **ChaCha20** preferiti.

### Modalità Operative AES (Riepilogo Pratico)

| Modalità | IV/Nonce | Auth | Uso Raccomandato |
|---|---|---|---|
| **AES-GCM** | 96-bit nonce | ✅ AEAD | **Default** TLS 1.3, SSH, database, file |
| **AES-CCM** | 56-104 bit nonce | ✅ AEAD | IoT, constrained (più lento) |
| **AES-CTR** | 96-bit nonce + ctr | ❌ (add HMAC) | Disk encryption, stream-like |
| **AES-CBC** | 128-bit IV random | ❌ (add HMAC) | **Solo legacy** (PKCS#7 padding) |
| **AES-XTS** | 128-bit tweak | ❌ (solo conf.) | **Solo disk encryption** (IEEE 1619) |

> [!danger] **GCM Nonce Reuse = Catastrofico**
> - Stesso nonce + stessa chiave → keystream identico → $P_1 \oplus P_2$ recuperabile
> - Tag forgery banale ($H = E_K(0)$ noto)
> - **Soluzioni**: contatore persistente (DB, file), KDF per-nonce, XChaCha20-Poly1305 (nonce 192-bit random-safe)

### Attacchi Noti su AES

| Attacco | Target | Complessità | Pratico? |
|---|---|---|---|
| **Brute force** | AES-128 | 2¹²⁸ | ❌ No (energia > sole) |
| **Biclique** | AES-128/192/256 | 2¹²⁶.¹ / 2¹⁸⁹.⁷ / 2²⁵⁴.⁴ | ❌ No (marginal gain) |
| **Related-key** | AES-192/256 | 2⁹⁹ / 2⁹⁹ | ❌ Modello irrealistico |
| **Side-channel** (timing, cache, power) | Implementazioni SW/HW | Variabile | ✅ **SÌ** — mitigazione: constant-time, AES-NI, masking |
| **Fault injection** | HW (smartcard, HSM) | Variabile | ✅ Sì — countermeasures: redundant computation |

> [!checklist] **Best Practice AES 2024+**
> - [ ] Usa **AES-GCM** (o ChaCha20-Poly1305) per tutto — AEAD obbligatorio
> - [ ] **AES-128** sufficiente per 99% casi (margin sicurezza enorme, key schedule robusto)
> - [ ] **AES-NI** obbligatorio su server (constant-time, veloce, no cache-timing)
> - [ ] Nonce GCM: **contatore persistente** o **HKDF per-session** — mai random per volumi > 2³² messaggi
> - [ ] Per disk encryption: **AES-XTS** (standard IEEE 1619) o **Adiantum** (no AES-NI)
> - [ ] Evita AES-CBC — padding oracle, no auth, IV unpredictable richiesto

---

## 🧪 Laboratorio / Esempi Pratici

### Python: AES-GCM con cryptography (best practice)

```python
# pip install cryptography
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

def encrypt_aes_gcm(key: bytes, plaintext: bytes, aad: bytes = b"") -> tuple[bytes, bytes]:
    """Ritorna (nonce, ciphertext||tag)"""
    nonce = os.urandom(12)  # 96 bit
    aesgcm = AESGCM(key)
    ciphertext = aesgcm.encrypt(nonce, plaintext, aad)
    return nonce, ciphertext

def decrypt_aes_gcm(key: bytes, nonce: bytes, ciphertext: bytes, aad: bytes = b"") -> bytes:
    aesgcm = AESGCM(key)
    return aesgcm.decrypt(nonce, ciphertext, aad)

# Uso
key = os.urandom(32)  # AES-256
nonce, ct = encrypt_aes_gcm(key, b"Dati sensibili", b"header-v1")
pt = decrypt_aes_gcm(key, nonce, ct, b"header-v1")
print(f"Decifrato: {pt.decode()}")

# ⚠️ NON RIUTILIZZARE nonce con stessa chiave!
```

### Python: AES Key Expansion (didattico)

```python
# AES-128 Key Expansion dimostrativo (solo scopo educativo)
# Usa cryptography.hazmat.primitives.ciphers.Cipher per produzione

SBOX = [
    0x63, 0x7c, 0x77, 0x7b, 0xf2, 0x6b, 0x6f, 0xc5, 0x30, 0x01, 0x67, 0x2b, 0xfe, 0xd7, 0xab, 0x76,
    # ... (256 valori, vedi FIPS-197)
]

RCON = [0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80, 0x1b, 0x36]

def sub_word(w: int) -> int:
    return (SBOX[(w >> 24) & 0xff] << 24) | (SBOX[(w >> 16) & 0xff] << 16) | \
           (SBOX[(w >> 8) & 0xff] << 8) | SBOX[w & 0xff]

def rot_word(w: int) -> int:
    return ((w << 8) & 0xffffffff) | (w >> 24)

def key_expansion_128(key_bytes: bytes) -> list[int]:
    """Genera 44 parole (32-bit) per AES-128 (10 round + 1)"""
    assert len(key_bytes) == 16
    w = [int.from_bytes(key_bytes[i:i+4], 'big') for i in range(0, 16, 4)]  # w[0..3]
    
    for i in range(4, 44):
        temp = w[i-1]
        if i % 4 == 0:
            temp = sub_word(rot_word(temp)) ^ (RCON[i//4 - 1] << 24)
        w.append(w[i-4] ^ temp)
    return w

# Test con vettore FIPS-197 Appendix A
key = bytes.fromhex("2b7e151628aed2a6abf7158809cf4f3c")
expanded = key_expansion_128(key)
print(f"Round key 0:  {[hex(x) for x in expanded[0:4]]}")
print(f"Round key 10: {[hex(x) for x in expanded[40:44]]}")
# Dovrebbe matchare vettori ufficiali
```

### Bash: OpenSSL AES-GCM e benchmark

```bash
#!/usr/bin/env bash
# openssl-aes-benchmark.sh

echo "=== OpenSSL AES-GCM Benchmark ==="
# Richiede OpenSSL 3.0+ per -aes-256-gcm
openssl speed -evp aes-256-gcm -elapsed 2>/dev/null | tail -10

echo -e "\n=== Test cifratura/decifratura ==="
KEY=$(openssl rand -hex 32)
IV=$(openssl rand -hex 12)
DATA=$(head -c 1048576 /dev/urandom | base64)  # 1MB random

# Cifratura
echo "$DATA" | openssl enc -aes-256-gcm -K "$KEY" -iv "$IV" -a -nosalt -out /tmp/enc.bin 2>/dev/null
echo "Cifrato: $(wc -c < /tmp/enc.bin) bytes"

# Decifratura
openssl enc -d -aes-256-gcm -K "$KEY" -iv "$IV" -a -nosalt -in /tmp/enc.bin 2>/dev/null | head -c 100
echo "..."
```

---

## ❓ Domande di Richiamo

<details>
<summary><strong>1. Differenza strutturale fondamentale tra Feistel (DES) e SPN (AES)?</strong></summary>

**Feistel**: elabora metà blocco per round ($L_i = R_{i-1}$, $R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$). Funzione $f$ **non deve essere invertibile**. Decifratura = stesso circuito con subkey ordine inverso. **SPN**: elabora **tutto il blocco** ogni round tramite strati Substitution (S-box) + Permutation (P-layer) + Key Mixing. Strati **invertibili individualmente**. SPN ha diffusione più rapida (tutto il blocco attivo dopo 2 round).
</details>

<details>
<summary><strong>2. Perché DES ha chiave 56 bit e non 64?</strong></summary>

8 bit sono **parity bit** (1 per byte, bit 8) per rilevazione errori trasmissione, non entropia. Chiave effettiva = 56 bit. Nel 1977 considerato sufficiente; già 1990 diffidato (Wiener macchina $1M → 3.5 ore). Oggi brute force < 1 giorno con HW economico.
</details>

<details>
<summary><strong>3. Cos'è il "branch number" in MixColumns e perché 5 è ottimale?</strong></summary>

**Branch number** = minimo $(w_{in} + w_{out})$ per input/output non-nulli (peso di Hamming byte). Misura diffusione: quanti byte output cambiano per byte input modificato. **MDS (Maximum Distance Separable)** → branch number = $m+1$ dove $m$ = numero byte colonna (4). Quindi **5** = diffusione massima possibile: 1 byte input → 4 byte output cambiano (o viceversa). Garantisce resistenza ottimale ad attacchi differenziali/lineari.
</details>

<details>
<summary><strong>4. Perché AES-256 key schedule è considerato più debole di AES-128?</strong></summary>

AES-256 usa 8 parole per ciclo key schedule con SubBytes extra ogni 8 parole. Struttura permette **related-key attacks** (scelta chiavi correlate $K, K \oplus \Delta$) con complessità 2⁹⁹ (Birukov, Khovratovich, Nikolic 2009). AES-128 key schedule (ciclo 4 parole, SubBytes ogni 4) più semplice e robusto. **In pratica irrilevante** (modello related-key irrealistico), ma per new designs AES-128 o ChaCha20 preferiti.
</details>

<details>
<summary><strong>5. Differenza tra AES-GCM e AES-CCM? Quando usare CCM?</strong></summary>

Entrambi AEAD basati su AES. **GCM**: CTR + GHASH (polinomiale GF(2¹²⁸)), parallelizzabile, HW acceleration (PCLMULQDQ), nonce 96-bit standard. **CCM**: CBC-MAC + CTR, **sequenziale** (non parallelizzabile), nonce 56-104 bit, più lento. **CCM per**: dispositivi constrained (IoT, smartcard) senza PCLMULQDQ, dove codice GCM troppo grande. **GCM per**: tutto il resto (server, mobile, TLS 1.3).
</details>

---

## 📚 Riferimenti

- **PDF Sorgente**: `Sicurezza_informatica/04. Crittografia DES e AES _v3.1.4.pdf`
- **FIPS 46-3** (DES/3DES): <https://csrc.nist.gov/publications/detail/fips/46/3/final>
- **FIPS 197** (AES): <https://csrc.nist.gov/publications/detail/fips/197/final>
- **NIST SP 800-38A** (Modes): <https://csrc.nist.gov/publications/detail/sp/800-38a/final>
- **NIST SP 800-38D** (GCM): <https://csrc.nist.gov/publications/detail/sp/800-38d/final>
- **NIST SP 800-38C** (CCM): <https://csrc.nist.gov/publications/detail/sp/800-38c/final>
- **Rijndael Specification** (Daemen, Rijmen): <https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/rijndael-ammended.pdf>
- **The Design of Rijndael** (libro Daemen & Rijmen, Springer)
- **Serious Cryptography** (Aumasson, No Starch Press) — Cap. 4, 5

---

> [!note] **Prossimo modulo**: [[05-diffie-hellman-key-exchange|05 — Diffie-Hellman-Merkle Key Exchange]] — DH-Merkle, logaritmo discreto, ECDH, forward secrecy, man-in-the-middle.