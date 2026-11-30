---
title: "06 — RSA: Fattorizzazione, OAEP, Firma Digitale, PKCS#1"
subject: "Sicurezza Informatica"
module: "06"
tags: [sicurezza, rsa, fattorizzazione, oaep, pkcs1, firma-digitale, side-channel, crt]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/06. Crittografia a chiave pubblica e RSA _v2.2.3.pdf"
parent_moc: "[[_MOC]]"
---

# 06 — RSA: Fattorizzazione, OAEP, Firma Digitale, PKCS#1

> **Abstract** — **RSA (Rivest-Shamir-Adleman, 1977)** è il primo crittosistema a chiave pubblica pratico. Questo modulo copre: matematica (Eulero, Teorema Cinese del Resto), generazione chiavi, **OAEP** (Optimal Asymmetric Encryption Padding) per cifratura, **PSS** (Probabilistic Signature Scheme) per firme, **PKCS#1 v2.2**, attacchi (fattorizzazione, side-channel, Bleichenbacher), e migrazione verso **ECC/Post-Quantum**.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Derivare chiavi RSA: $n = pq$, $\phi(n) = (p-1)(q-1)$, $e \cdot d \equiv 1 \pmod{\phi(n)}$
- Spiegare perché **textbook RSA è insicuro** e come **OAEP/PSS** risolvono
- Implementare/verificare **RSA-OAEP** (cifratura) e **RSA-PSS** (firma)
- Usare **CRT (Chinese Remainder Theorem)** per decifratura/firma veloce (4x speedup)
- Analizzare attacchi: **fattorizzazione $n$**, **Bleichenbacher** (padding oracle), **side-channel** (timing, power)
- Scegliere dimensioni chiave: **2048 bit (minimo 2024)**, **3072/4096 bit** (raccomandato), migrazione a **ML-KEM/ML-DSA** (PQC)

---

## 📖 Teoria

### 1. Matematica RSA

#### Generazione Chiavi
1. Scegli **$p, q$** primi grandi, casuali, indipendenti ($|p| \approx |q| \approx |n|/2$)
2. **$n = p \cdot q$** (modulo pubblico, 2048+ bit)
3. **$\phi(n) = (p-1)(q-1)$** (ordine gruppo $\mathbb{Z}_n^*$)
4. Scegli **$e$** (esponente pubblico): $1 < e < \phi(n)$, $\gcd(e, \phi(n)) = 1$
   - Standard: **$e = 65537 = 2^{16} + 1$** (Fermat prime, veloce: 17 moltiplicazioni)
5. Calcola **$d = e^{-1} \bmod \phi(n)$** (esponente privato, extended Euclid)
6. **Chiave pubblica**: $(n, e)$ — **Chiave privata**: $(n, d)$ o **CRT form** $(p, q, d_p, d_q, q_{inv})$

#### Cifratura / Decifratura (Textbook RSA — **NON USARE COSÌ**)
$$
\begin{aligned}
\text{Encrypt: } & c = m^e \bmod n \\
\text{Decrypt: } & m = c^d \bmod n
\end{aligned}
$$
**Correttezza**: $c^d = (m^e)^d = m^{ed} = m^{1 + k\phi(n)} \equiv m \pmod{n}$ (Teorema di Eulero)

#### Firma / Verifica (Textbook — **NON USARE COSÌ**)
$$
\begin{aligned}
\text{Sign: } & s = m^d \bmod n \\
\text{Verify: } & m' = s^e \bmod n \stackrel{?}{=} m
\end{aligned}
$$

> [!WARNING] **Textbook RSA è ROVINATO**
> - **Malleabile**: $c_1 \cdot c_2 = (m_1 m_2)^e$ → attacker combina ciphertext
> - **Deterministico**: stesso $m$ → stesso $c$ → traffic analysis, dictionary attack
> - **Small $e$ attack**: $e=3$, $m < n^{1/3}$ → $c = m^3 < n$ → radice cubica intera
> - **Coppersmith**: partial key exposure, small $d$ (Wiener $d < n^{0.25}$), related messages
> - **Padding Oracle** (Bleichenbacher): PKCS#1 v1.5 decryption oracle → key recovery

### 2. RSA-OAEP (Optimal Asymmetric Encryption Padding) — **Standard Cifratura**

**RFC 8017 / PKCS#1 v2.2** — Cifratura **probabilistica**, **IND-CCA2** secure (random oracle model).

```
Input: Messaggio M (max k - 2hLen - 2 byte), Label L (opzionale, default "")
Output: Ciphertext C (k byte = |n|)

k = lunghezza modulo in byte (es. 256 per 2048-bit)
hLen = lunghezza hash (es. 32 per SHA-256)

OAEP Encode:
1. lHash = Hash(L)                              (hLen byte)
2. PS = 0x00 ripetuto (k - mLen - 2hLen - 2)    (padding)
3. DB = lHash || PS || 0x01 || M                (k - hLen - 1 byte)
4. seed = random(hLen)                          (hLen byte)
5. dbMask = MGF1(seed, k - hLen - 1)            (mask generation)
6. maskedDB = DB ⊕ dbMask
7. seedMask = MGF1(maskedDB, hLen)
8. maskedSeed = seed ⊕ seedMask
9. EM = 0x00 || maskedSeed || maskedDB          (k byte)
10. C = EM^e mod n  (RSA primitivo)
```

**MGF1** (Mask Generation Function 1): $MGF1(seed, len) = Hash(seed || C_0) || Hash(seed || C_1) || ...$ troncato a `len` byte.

> [!TIP] **Perché OAEP funziona**
> - **Probabilistico**: `seed` random → stesso $M$ → ciphertext diversi
> - **All-or-nothing**: recupero $M$ richiede inversione completa (nessun partial info)
> - **IND-CCA2**: prova nel Random Oracle Model (Bellare-Rogaway 1995, Fujisaki-Okamoto 1999)

### 3. RSA-PSS (Probabilistic Signature Scheme) — **Standard Firma**

**RFC 8017 / PKCS#1 v2.2** — Firma **probabilistica**, **EUF-CMA** secure.

```
Input: Messaggio M, Label L (opzionale)
Output: Firma s (k byte)

PSS Encode:
1. mHash = Hash(M)                              (hLen byte)
2. salt = random(sLen)                          (sLen byte, tipico hLen)
3. M' = 0x00*8 || mHash || salt                 (8 + hLen + sLen byte)
4. H = Hash(M')                                 (hLen byte)
5. PS = 0x00 * (k - sLen - hLen - 2)            (padding)
6. DB = PS || 0x01 || salt                      (k - hLen - 1 byte)
7. dbMask = MGF1(H, k - hLen - 1)
8. maskedDB = DB ⊕ dbMask
9. EM = maskedDB || H || 0xbc                   (k byte, 0xbc = trailer field)
10. s = EM^d mod n  (RSA primitivo con chiave privata)
```

**Verifica**: Ricostruisce $EM$ da $s^e \bmod n$, estrae $H$, $salt$, ricomputa $H'$ da $M$ e $salt$, confronta.

> [!NOTE] **PSS vs PKCS#1 v1.5 Signature**
> - v1.5: deterministico, struttura fissa `00 01 FF...FF 00 ASN.1(H) H` — **ancora ammesso** ma legacy
> - PSS: probabilistico (salt), prova sicurezza (EUF-CMA), **raccomandato nuovo codice**
> - TLS 1.2/1.3: **RSA-PSS** per firme (certificati, `CertificateVerify`)

### 4. Chinese Remainder Theorem (CRT) — Ottimizzazione 4x

Invece di $m = c^d \bmod n$ (modulo 2048-bit), calcola modulo $p$ e $q$ (1024-bit cadauno):

$$
\begin{aligned}
d_p &= d \bmod (p-1) \\
d_q &= d \bmod (q-1) \\
q_{inv} &= q^{-1} \bmod p \\
m_p &= c^{d_p} \bmod p \\
m_q &= c^{d_q} \bmod q \\
h &= (m_p - m_q) \cdot q_{inv} \bmod p \\
m &= m_q + h \cdot q
\end{aligned}
$$

**Speedup**: $2 \times (1/2)^{3} \times 2 = 4\times$ (esponentazione cubica in bit-length, due operazioni parallele).

> [!WARNING] **CRT + Fault Attack** (Bellcore 1997)
> Se errore hardware/software durante calcolo $m_p$ o $m_q$ → $m$ errato → $\gcd(m - m_{corretto}, n) = p$ o $q$ → **fattorizza $n$!**
> **Contromisura**: Verifica $m^e \equiv c \pmod{n}$ prima di restituire (RSA signature verification come sanity check).

### 5. Attacchi a RSA

| Attacco | Target | Complessità | Mitigazione |
|---|---|---|---|
| **Fattorizzazione $n$** (NFS) | Chiave privata da pubblica | Sub-exp $L_n[1/3]$ | $n \ge 2048$ (2024), 3072+ (long-term) |
| **Wiener** ($d < n^{0.25}$) | Small private exponent | Polinomiale (continued fractions) | $d$ grande (default), o $e$ grande |
| **Boneh-Durfee** ($d < n^{0.292}$) | Small $d$ esteso | Lattice reduction | $d$ casuale grande |
| **Coppersmith** | Partial key exposure, small $m$ | Lattice | Padding corretto (OAEP), $m$ random |
| **Bleichenbacher (1998)** | PKCS#1 v1.5 decryption oracle | $2^{20}$ query | **OAEP**, constant-time decryption |
| **Manger (2001)** | OAEP oracle (teorico) | $O(k)$ query | Constant-time, no error distinction |
| **Timing Attack** (Kocher 1996) | $d$ bit per bit via tempo | $O(\log n)$ misure | **Constant-time**, blinding ($c \cdot r^e$) |
| **Power/EM Analysis** | $d$ via consumi/fughe | Pratico (smartcard) | Masking, hiding, dual-rail |
| **ROCA (2017)** | Infineon RSALib: $p, q$ generati male | Fattorizzazione pratica | Verifica chiavi (test ROCA), rigenera |

> [!IMPORTANT] **Stato Fattorizzazione 2024**
> - **RSA-2048**: ~112-bit security, **non rotto** (record: RSA-250 829 bit, 2020, 2700 core-years)
> - **RSA-1024**: **Rotto** (stimato < $10^6$ USD, nation-state) — **disabilitare ovunque**
> - **Migrazione**: NIST PQC standardization → **ML-KEM (Kyber)** per KEM, **ML-DSA (Dilithium)** per firme. Ibrido RSA/ECC + PQC durante transizione.

### 6. PKCS#1 v2.2 (RFC 8017) — Riepilogo Strutture

| Operazione | Padding | Identificatore OID | Uso |
|---|---|---|---|
| **Cifratura** | **RSAES-OAEP** | `rsaEncryption` (1.2.840.113549.1.1.1) + params `sha256` | **Default** |
| | RSAES-PKCS1-v1_5 | `rsaEncryption` (legacy) | Solo compatibilità |
| **Firma** | **RSASSA-PSS** | `RSASSA-PSS` (1.2.840.113549.1.1.10) + params `sha256`, `mgf1` | **Default** |
| | RSASSA-PKCS1-v1_5 | `sha256WithRSAEncryption` (1.2.840.113549.1.1.11) | Legacy, certificati vecchi |

**Parametri OAEP/PSS** (ASN.1):
```asn1
RSAES-OAEP-params ::= SEQUENCE {
  hashAlgorithm      [0] AlgorithmIdentifier DEFAULT sha256,
  maskGenAlgorithm   [1] AlgorithmIdentifier DEFAULT mgf1SHA256,
  pSourceAlgorithm   [2] AlgorithmIdentifier DEFAULT pSpecifiedEmpty
}

RSASSA-PSS-params ::= SEQUENCE {
  hashAlgorithm      [0] AlgorithmIdentifier DEFAULT sha256,
  maskGenAlgorithm   [1] AlgorithmIdentifier DEFAULT mgf1SHA256,
  saltLength         [2] INTEGER DEFAULT 32,  -- hLen
  trailerField       [3] INTEGER DEFAULT 1    -- 0xbc
}
```

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: RSA Key Generation + OAEP (cryptography)
```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes, serialization

# Generazione chiave (2048 bit, e=65537)
private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048,
)
public_key = private_key.public_key()

# Serializzazione (PEM)
pem_private = private_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.NoEncryption()
)
pem_public = public_key.public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo
)
print(pem_public.decode())

# Cifratura OAEP (SHA-256, MGF1-SHA256)
message = b"Segreto: la password e' Correct-Horse-Battery-Staple!"
ciphertext = public_key.encrypt(
    message,
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),
        algorithm=hashes.SHA256(),
        label=None
    )
)
print(f"Ciphertext: {ciphertext.hex()[:64]}... ({len(ciphertext)} byte)")

# Decifratura
plaintext = private_key.decrypt(
    ciphertext,
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),
        algorithm=hashes.SHA256(),
        label=None
    )
)
print(f"Decrypted: {plaintext}")
assert plaintext == message
```

### Esercizio 2: RSA-PSS Firma + Verifica
```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

message = b"Documento da firmare: contratto 2026-11-30"

# Firma PSS (SHA-256, MGF1-SHA256, salt_length=32 = hLen)
signature = private_key.sign(
    message,
    padding.PSS(
        mgf=padding.MGF1(hashes.SHA256()),
        salt_length=padding.PSS.MAX_LENGTH  # = hLen = 32
    ),
    hashes.SHA256()
)
print(f"Signature: {signature.hex()[:64]}... ({len(signature)} byte)")

# Verifica
try:
    public_key.verify(
        signature,
        message,
        padding.PSS(
            mgf=padding.MGF1(hashes.SHA256()),
            salt_length=padding.PSS.MAX_LENGTH
        ),
        hashes.SHA256()
    )
    print("✅ Firma valida")
except Exception as e:
    print(f"❌ Firma non valida: {e}")

# Nota: PSS è probabilistico → firme diverse per stesso messaggio
sig2 = private_key.sign(message, padding.PSS(...), hashes.SHA256())
assert sig2 != signature  # Salt diverso!
```

### Esercizio 3: CRT Manual Implementation (Didattico)
```python
def rsa_crt_decrypt(c: int, p: int, q: int, d_p: int, d_q: int, q_inv: int) -> int:
    """Decifratura RSA con CRT - solo didattico, usa libreria in produzione!"""
    # m_p = c^d_p mod p
    m_p = pow(c, d_p, p)
    # m_q = c^d_q mod q
    m_q = pow(c, d_q, q)
    # h = (m_p - m_q) * q_inv mod p
    h = (m_p - m_q) * q_inv % p
    # m = m_q + h * q
    m = m_q + h * q
    return m

# Test con chiave toy (p=61, q=53, n=3233, e=17, d=2753)
# d_p = d mod (p-1) = 2753 mod 60 = 53
# d_q = d mod (q-1) = 2753 mod 52 = 41
# q_inv = q^-1 mod p = 53^-1 mod 61 = 38
c = 1234  # ciphertext esempio
m = rsa_crt_decrypt(c, 61, 53, 53, 41, 38)
print(f"Decrypted: {m}")
# Verifica: m^e mod n = c?
assert pow(m, 17, 3233) == c
```

### Esercizio 4: Bleichenbacher Padding Oracle (Concettuale)
```python
# ATTACCO: PKCS#1 v1.5 padding oracle
# Struttura plaintext PKCS#1 v1.5: 00 02 [PS non-zero] 00 [DATA]
# Oracle: server restituisce "padding error" vs "decryption error" (o timing)

def pkcs1_v15_padding_oracle_attack():
    """
    1. Attacker ha ciphertext c = m^e mod n (target)
    2. Moltiplica c per s^e mod n → c' = (m*s)^e mod n
    3. Invia c' a oracle → se "valid padding" → m*s mod n ha forma 00 02 ...
    4. Raccoglie intervalli per m → restringe fino a recuperare m
    5. Complessità: ~2^20 query (Bleichenbacher 1998), migliorato a ~10^4 (Manger)
    """
    pass

# MITIGAZIONI:
# 1. USARE OAEP (nessun padding oracle noto pratico)
# 2. Constant-time decryption: stesso codice path per valid/invalid padding
# 3. No error distinction: stesso messaggio errore generico
# 4. Rate limiting / account lockout su decryption failures
```

### Esercizio 5: Constant-Time RSA Decryption (Blinding)
```python
def rsa_decrypt_blinded(private_key, ciphertext: int) -> int:
    """
    Blinding: previene timing attack su d
    c' = c * r^e mod n
    m' = (c')^d mod n = c^d * r^(ed) = m * r mod n
    m = m' * r^-1 mod n
    """
    n = private_key.public_numbers().n
    e = private_key.public_numbers().e
    d = private_key.private_numbers().d
    
    # Random r coprimo con n
    import secrets, math
    while True:
        r = secrets.randbelow(n - 2) + 2
        if math.gcd(r, n) == 1:
            break
    
    r_inv = pow(r, -1, n)  # Python 3.8+
    
    # Blind
    c_blinded = (ciphertext * pow(r, e, n)) % n
    
    # Decrypt (tempo costante: sempre stessa operazione)
    m_blinded = pow(c_blinded, d, n)
    
    # Unblind
    m = (m_blinded * r_inv) % n
    return m
```

---

## ❓ Domande di Richiamo

1. **Textbook RSA**: Perché $e=3$ con $m < n^{1/3}$ permette recupero $m$ senza chiave privata?
2. **OAEP**: Ruolo di `seed` e `MGF1`. Cosa succede se `seed` non è random (es. fisso)?
3. **PSS**: Differenza chiave tra PSS e PKCS#1 v1.5 signature. Perché `salt` serve?
4. **CRT**: Speedup 4x da dove viene? (Hint: bit-length dimezzato, esponentazione cubica)
5. **Bellcore Attack**: Errore in $m_p$ → $\gcd(m - m_{corretto}, n) = p$. Perché?
6. **Bleichenbacher**: Oracle distingue "padding error" da "decryption error". Come mitigare SENZA cambiare padding?
7. **Key Size**: RSA-2048 ≈ 112-bit security. Perché NIST raccomanda 3072 bit per >2030?
8. **Post-Quantum**: Shor's algorithm rompe RSA in tempo polinomiale su QC. Cosa sta standardizzando NIST (ML-KEM, ML-DSA)?

<details><summary>💡 Risposte</summary>

1. $c = m^3 \bmod n$. Se $m < n^{1/3}$ allora $m^3 < n$ → $c = m^3$ (senza modulo) → $m = \sqrt[3]{c}$ (radice cubica intera esatta).
2. `seed` randomizza encoding → stesso messaggio → ciphertext diversi (probabilistico). `MGF1` espande seed a maschera lunghezza DB. Seed fisso → deterministico → dictionary attack, malleabilità.
3. v1.5: deterministico, struttura fissa. PSS: **probabilistico** (salt random), prova EUF-CMA. Salt impedisce precomputation/rainbow table su firme, rende firma non-malleabile.
4. Esponentazione modulare cubica in bit-length: $(k/2)^3 \times 2 = k^3/4$ vs $k^3$ → 4x. Due operazioni parallele su $p$ e $q$ (1024-bit cadauno).
5. $m = m_q + h \cdot q$. Se $m_p$ errato → $h$ errato → $m - m_{corretto} = (h_{err} - h_{corr}) \cdot q$ → multiplo di $q$ ma non di $p$ → $\gcd = q$.
6. **Constant-time decryption**: stesso percorso codice, stesso tempo, stesso output generico per valid/invalid. Blinding (randomizza input) + no error distinction.
7. NFS complexity $L_n[1/3, c]$: sicurezza cresce sub-esponenzialmente. 2048→112 bit, 3072→128 bit, 4096→150 bit. Per long-term (2030+) serve 128+ bit → 3072 minimo.
8. **ML-KEM (Kyber)** = KEM (key encapsulation) per key exchange. **ML-DSA (Dilithium)** = firme digitali. **SLH-DSA (SPHINCS+)** = firme hash-based (backup). Ibrido: ECDHE + ML-KEM in TLS 1.3 (draft).
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `06. Crittografia a chiave pubblica e RSA _v2.2.3.pdf`
- **RFC 8017** (PKCS#1 v2.2): <https://www.rfc-editor.org/rfc/rfc8017>
- **RSA Paper 1978** (CACM): <https://people.csail.mit.edu/rivest/Rsapaper.pdf> → `Approfondimenti e bibliografia/Rsapaper.pdf` → [[approfondimenti/rsa-paper]]
- **Bleichenbacher 1998**: "Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1"
- **Bellcore Attack 1997**: Boneh, DeMillo, Lipton — "On the Importance of Checking Cryptographic Protocols for Faults"
- **NIST PQC Standardization**: <https://csrc.nist.gov/projects/post-quantum-cryptography>
- **FIPS 203** (ML-KEM), **FIPS 204** (ML-DSA), **FIPS 205** (SLH-DSA) — 2024
- **Collegamenti repo**: [[05-diffie-hellman-key-exchange]] (DH vs RSA key exchange), [[07-certificati-hashing]] (RSA in certificati X.509)

---

> **Navigazione**: [[_MOC]] ← [[05-diffie-hellman-key-exchange]] | Modulo 06 | [[07-certificati-hashing]] →