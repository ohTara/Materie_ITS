---
title: "Approfondimento — RSA Paper Originale (Rivest, Shamir, Adleman 1978)"
subject: "Sicurezza Informatica"
module: "approfondimenti/rsa-paper"
tags: [sicurezza, rsa, storia, rivest, shamir, adleman, public-key, firma-digitale]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/Approfondimenti e bibliografia/Rsapaper.pdf"
parent_moc: "[[_MOC]]"
---

# Approfondimento — RSA Paper Originale (Rivest, Shamir, Adleman 1978)

> **Abstract** — Analisi del paper storico **"A Method for Obtaining Digital Signatures and Public-Key Cryptosystems"** (Rivest, Shamir, Adleman, *Communications of the ACM*, Vol. 21, No. 2, Febbraio 1978). Questo documento pose le basi della crittografia a chiave pubblica pratica. Il modulo copre: contesto storico (Diffie-Hellman 1976, Merkle puzzles), contributi chiave del paper, matematica RSA, applicazioni (cifratura, firme, key exchange), limitazioni note, e evoluzione verso standard moderni (PKCS#1, OAEP, PSS, TLS).

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Contestualizzare RSA nella storia della crittografia (pre/post Diffie-Hellman)
- Spiegare i **3 problemi** che RSA risolveva: key distribution, digital signatures, authentication
- Derivare la matematica RSA dal paper originale (Teorema di Eulero, inverso modulare)
- Analizzare le **applicazioni proposte**: privacy, autenticazione, firme, email sicura
- Identificare **limitazioni del paper originale** (nessun padding, "textbook RSA", small exponent)
- Tracciare evoluzione: Paper 1978 → PKCS#1 v1.5 (1993) → OAEP (1994) → PSS (1996) → FIPS 186 / RFC 8017

---

## 📖 Teoria

### 1. Contesto Storico (Pre-1978)

| Anno | Evento | Significato |
|---|---|---|
| **1974** | **Merkle's Puzzles** (Ralph Merkle, progetto Stanford) | Primo key exchange su canale pubblico ($O(N^2)$ attacker vs $O(N)$ utenti) |
| **1976** | **Diffie-Hellman** ("New Directions in Cryptography") | **Key exchange** pubblico pratico (DLP in $\mathbb{Z}_p^*$), **non** cifratura/firme |
| **1977** | **RSA** (scoperto da Rivest, Shamir, Adleman a MIT) | **Primo crittosistema a chiave pubblica completo** (cifratura + firme) |
| **1978** | **Paper CACM** pubblicato | Diffusione accademica, nascita PKC come campo |
| **1983** | **RSA brevettato** (US 4,405,829) | Scaduto 2000 — aperto a tutti |

> [!NOTE] **Precedenza Britannica (Classificata)**
> - **1970**: James Ellis (GCHQ) concepisce "non-secret encryption"
> - **1973**: Clifford Cocks (GCHQ) deriva **RSA** matematicamente
> - **1974**: Malcolm Williamson (GCHQ) deriva **Diffie-Hellman**
> - **Declassificato 1997** — Rivest, Shamir, Adleman scoprirono indipendentemente

### 2. I Tre Problemi Risolti dal Paper

Il paper apre citando **Diffie-Hellman 1976** e identifica 3 problemi aperti:

1. **Key Distribution Problem**: Come condividere chiavi simmetriche su canale insicuro senza KDC?
2. **Digital Signatures**: Come firmare documento digitalmente con **non-repudio**?
3. **Authentication**: Come verificare identità senza condividere segreti a priori?

**Soluzione RSA**: Una singola primitiva matematica risolve **tutti e tre**.

### 3. Matematica del Paper Originale

#### Generazione Chiavi (Sezione IV del paper)
1. Scegli **due grandi numeri primi casuali** $p$ e $q$
2. Calcola **$n = p \cdot q$** (modulo pubblico)
3. Calcola **$\phi(n) = (p-1)(q-1)$** (funzione di Eulero)
4. Scegli **$e$** (encryption exponent) t.c. $\gcd(e, \phi(n)) = 1$
   - Paper: "$e$ relatively prime to $\phi(n)$"
   - Suggerimento: $e$ piccolo per velocità (es. 3, 17, 65537)
5. Calcola **$d = e^{-1} \bmod \phi(n)$** (decryption exponent)
   - Extended Euclidean Algorithm
6. **Pubblica**: $(n, e)$ — **Mantieni segreto**: $(p, q, d, \phi(n))$

#### Cifratura/Decifratura (Sezione V)
- **Messaggio $M$** come intero $0 \le M < n$
- **Cifratura**: $C = M^e \bmod n$
- **Decifratura**: $M = C^d \bmod n$

**Correttezza** (Teorema di Eulero):
$$ C^d = (M^e)^d = M^{ed} = M^{1 + k\phi(n)} \equiv M \cdot (M^{\phi(n)})^k \equiv M \pmod n $$
Richiede $\gcd(M, n) = 1$ (paper nota: probabilità trascurabile per $M$ multiplo di $p$ o $q$)

#### Firma Digitale (Sezione VI) — **Innovazione Chiave**
- **Firma**: $S = M^d \bmod n$ (usa chiave **privata**)
- **Verifica**: $M' = S^e \bmod n$ (usa chiave **pubblica**)
- **Proprietà**: Solo possessore $d$ può firmare, chiunque può verificare → **Non-repudio**

> [!IMPORTANT] **Paper: "Signatures and Secrecy"**
> - Cifratura: $M \to C$ con chiave **pubblica** destinatario → solo destinatario decifra
> - Firma: $M \to S$ con chiave **propria privata** → chiunque verifica con chiave pubblica
> - **Combinazione**: Firma **poi** cifra (o cifra poi firma) per privacy + autenticità

### 4. Applicazioni Proposte (Sezione VII)

| Applicazione | Descrizione | Protocollo Moderno Equivalente |
|---|---|---|
| **Privacy (Email)** | Alice cifra con chiave pubblica Bob → solo Bob legge | PGP/GPG, S/MIME, TLS |
| **Autenticazione** | Alice firma challenge con sua chiave privata → Bob verifica | TLS client cert, SSH keys, WebAuthn |
| **Firme Documenti** | Hash documento → firma → allega | DocuSign, Adobe Sign, blockchain |
| **Key Exchange** | Alice genera chiave sessione $K$, cifra con pubkey Bob → Bob decifra | TLS RSA key exchange (legacy), CMS |
| **Certificati** | CA firma chiave pubblica utente → certificato | X.509, PKI, TLS certificates |

### 5. Considerazioni Pratiche del Paper (Sezione VIII)

| Aspetto | Raccomandazione Paper 1978 | Realta Moderna |
|---|---|---|
| **Dimensione $p,q$** | 100 cifre decimali (~330 bit) | **2048+ bit** (1024+ bit cadauno) |
| **Generazione primi** | Test probabilistico (Solovay-Strassen) | Miller-Rabin (40+ round), Baillie-PSW |
| **$e$ piccolo** | $e=3$ o $17$ per velocità cifratura | **$e=65537$** (evita attacchi $e=3$) |
| **Padding** | **Nessuno menzionato** (textbook RSA) | **OAEP (cifratura), PSS (firme)** — OBBLIGATORIO |
| **Fattorizzazione** | Difficoltà stimata $O(e^{\sqrt{\ln n \ln \ln n}})$ | NFS: $L_n[1/3, (64/9)^{1/3}]$ — sub-esponenziale |
| **Firme su hash** | Paper: firma direttamente $M$ | **Hash-then-sign**: $H(M) \to$ firma (efficienza, sicurezza) |

> [!WARNING] **Textbook RSA = Insicuro (Paper non affronta)**
> - **Malleabilità**: $C_1 \cdot C_2 = (M_1 M_2)^e$
> - **Deterministico**: Stesso $M$ → stesso $C$
> - **Small $e$ attack**: $e=3$, $M < n^{1/3}$ → radice cubica
> - **Padding Oracle** (Bleichenbacher 1998): PKCS#1 v1.5 decryption oracle
> - **Tutti risolti da OAEP/PSS (1994/1996)**

### 6. Evoluzione Standard: Paper → PKCS#1 → RFC 8017

| Standard | Anno | Contributo Chiave |
|---|---|---|
| **RSA Paper** | 1978 | Matematica base, 3 applicazioni |
| **PKCS#1 v1.0** | 1991 | Prima standardizzazione industriale (RSA Labs) |
| **PKCS#1 v1.5** | 1993 | Padding per cifratura (type 02) e firme (type 01) — **ancora usato in certificati legacy** |
| **OAEP** (Bellare-Rogaway) | 1994 | **Optimal Asymmetric Encryption Padding** — IND-CCA2 (Random Oracle) |
| **PSS** (Bellare-Rogaway) | 1996 | **Probabilistic Signature Scheme** — EUF-CMA |
| **PKCS#1 v2.0** | 1998 | Integra OAEP + PSS |
| **PKCS#1 v2.1** | 2002 | Aggiornamenti (SHA-256, MGF1) |
| **RFC 3447** | 2003 | PKCS#1 v2.1 come RFC |
| **RFC 8017** | 2017 | **PKCS#1 v2.2** — Attuale (SHA-2, deprecazione SHA-1, parametri espliciti) |
| **FIPS 186-5** | 2023 | Standard NIST per firme (RSA, DSA, ECDSA, EdDSA, ML-DSA) |

### 7. Attacchi Storici Post-Paper

| Anno | Attacco | Target | Impatto |
|---|---|---|---|
| **1998** | **Bleichenbacher** (CRYPTO) | PKCS#1 v1.5 decryption oracle | **Padding oracle** → key recovery. Mitigazione: OAEP, constant-time. |
| **1999** | **Coppersmith** | Small private exponent $d < n^{0.292}$ | Lattice attack. $d$ deve essere grande. |
| **2003** | **Boneh-Durfee** | Estende Wiener ($d < n^{0.25}$) | $d < n^{0.292}$ vulnerabile. |
| **2012** | **Factorable.net** (Heninger et al.) | Chiavi RSA con entropia bassa (embedded) | Fattorizzazione via GCD condiviso. |
| **2017** | **ROCA** (Infineon RSALib) | Generazione primi difettosa | Fattorizzazione pratica chiavi 2048-bit. |
| **2020+** | **Post-Quantum** (Shor) | QC sufficientemente grande | RSA rotto in tempo polinomiale. Migrazione a ML-KEM/ML-DSA. |

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: RSA Paper Implementation (Textbook - Solo Didattico)
```python
# Implementazione esatta come descritto nel paper 1978
# SOLO PER SCOPI DIDATTICI — NON USARE IN PRODUZIONE!

import random
import math

def is_probable_prime(n: int, k: int = 40) -> bool:
    """Miller-Rabin primality test"""
    if n < 2: return False
    if n % 2 == 0: return n == 2
    # n-1 = 2^s * d
    s, d = 0, n - 1
    while d % 2 == 0:
        s += 1; d //= 2
    for _ in range(k):
        a = random.randrange(2, n - 1)
        x = pow(a, d, n)
        if x == 1 or x == n - 1:
            continue
        for _ in range(s - 1):
            x = (x * x) % n
            if x == n - 1:
                break
        else:
            return False
    return True

def generate_prime(bits: int) -> int:
    while True:
        # Imposta bit più alto e basso (odd)
        p = random.getrandbits(bits) | (1 << (bits - 1)) | 1
        if is_probable_prime(p):
            return p

def egcd(a: int, b: int) -> tuple[int, int, int]:
    if b == 0: return (a, 1, 0)
    g, x1, y1 = egcd(b, a % b)
    return (g, y1, x1 - (a // b) * y1)

def modinv(a: int, m: int) -> int:
    g, x, _ = egcd(a, m)
    if g != 1: raise ValueError("No inverse")
    return x % m

# Generazione chiavi come paper (Sezione IV)
def generate_keypair(bits: int = 1024):  # Paper: ~330 bit; moderno: 2048+
    p = generate_prime(bits // 2)
    q = generate_prime(bits // 2)
    while q == p:
        q = generate_prime(bits // 2)
    
    n = p * q
    phi = (p - 1) * (q - 1)
    
    e = 65537  # Paper suggeriva 3 o 17; 65537 standard moderno
    if math.gcd(e, phi) != 1:
        # Trova e valido
        for e_candidate in [3, 17, 65537, 257]:
            if math.gcd(e_candidate, phi) == 1:
                e = e_candidate
                break
    
    d = modinv(e, phi)
    
    return (n, e), (n, d, p, q, phi)

# Cifratura/Decifratura (Sezione V)
def encrypt(pubkey: tuple, m: int) -> int:
    n, e = pubkey
    if not (0 <= m < n):
        raise ValueError("Message too large")
    return pow(m, e, n)

def decrypt(privkey: tuple, c: int) -> int:
    n, d, *_ = privkey
    return pow(c, d, n)

# Firma/Verifica (Sezione VI)
def sign(privkey: tuple, m: int) -> int:
    return decrypt(privkey, m)  # Stessa operazione: m^d mod n

def verify(pubkey: tuple, m: int, s: int) -> bool:
    return encrypt(pubkey, s) == m  # s^e mod n == m

# Demo
pub, priv = generate_keypair(512)  # Piccolo per demo
message = 42
cipher = encrypt(pub, message)
plain = decrypt(priv, cipher)
sig = sign(priv, message)
valid = verify(pub, message, sig)

print(f"Public:  n={pub[0]}, e={pub[1]}")
print(f"Private: d={priv[1]}")
print(f"Message: {message}")
print(f"Cipher:  {cipher}")
print(f"Decrypt: {plain}")
print(f"Sign:    {sig}")
print(f"Verify:  {valid}")
```

### Esercizio 2: Attacco Small Exponent $e=3$ (Paper non considera)
```python
# Paper suggeriva e=3 per velocità. VULNERABILE!

def small_e_attack():
    """Se e=3 e m < n^(1/3), c = m^3 < n → radice cubica intera"""
    n = 1000003 * 1000033  # n ~ 10^12
    e = 3
    m = 1000  # m < n^(1/3) ≈ 10000
    c = pow(m, e, n)
    
    print(f"n = {n}")
    print(f"m = {m}, c = m^3 mod n = {c}")
    print(f"m^3 = {m**3} < n? {m**3 < n}")
    
    # Attaccante calcola radice cubica intera
    m_recovered = round(c ** (1/3))
    print(f"Recovered m = {m_recovered}")
    assert m_recovered == m

# Mitigazione: PADDING (OAEP) — rende m ≈ n
# O usa e=65537
```

### Esercizio 3: Confronto Paper vs Standard Moderno (PKCS#1 v2.2)
```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes, serialization

# Generazione chiave moderna (2048 bit, e=65537)
private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

# Cifratura OAEP (Standard moderno - IND-CCA2)
message = b"Messaggio riservato come da paper Section VII"
ciphertext = public_key.encrypt(
    message,
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),
        algorithm=hashes.SHA256(),
        label=None
    )
)

# Decifratura
plaintext = private_key.decrypt(
    ciphertext,
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),
        algorithm=hashes.SHA256(),
        label=None
    )
)
assert plaintext == message

# Firma PSS (Standard moderno - EUF-CMA)
signature = private_key.sign(
    message,
    padding.PSS(
        mgf=padding.MGF1(hashes.SHA256()),
        salt_length=padding.PSS.MAX_LENGTH
    ),
    hashes.SHA256()
)

# Verifica
public_key.verify(
    signature,
    message,
    padding.PSS(
        mgf=padding.MGF1(hashes.SHA256()),
        salt_length=padding.PSS.MAX_LENGTH
    ),
    hashes.SHA256()
)

print("✅ OAEP + PSS funziona - Paper 1978 realizzato con sicurezza moderna")
```

---

## ❓ Domande di Richiamo

1. **Contesto**: Quale problema Diffie-Hellman 1976 **non** risolveva, che RSA risolve?
2. **Paper**: Perché paper usa $M$ direttamente come intero per firma, e non hash? (Hint: efficienza, hash non standardizzati 1978)
3. **Evoluzione**: Da Paper 1978 a PKCS#1 v2.2 — quale aggiunta **più critica** per sicurezza?
4. **Bleichenbacher**: Attacco a PKCS#1 v1.5 (1998). Perché OAEP lo previene?
5. **ROCA 2017**: Vulnerabilità in libreria Infineon. Cosa generava male? (Primi $p,q$)
6. **Quantum**: Shor's algorithm rompe RSA. Quale proprietà matematica sfrutta? (Period finding → fattorizzazione → calcolo $d$)
7. **Firme**: Paper propone "firma poi cifra" per privacy+auth. Ordine corretto moderno? (Firma poi cifra = **sign-then-encrypt** per non-repudio + privacy; **encrypt-then-sign** ha problemi)

<details><summary>💡 Risposte</summary>

1. **Digital Signatures / Non-repudio**. DH fa solo key exchange. RSA fa cifratura + firme + auth.
2. Hash non standardizzati nel 1978 (MD4 1990, MD5 1991, SHA-1 1993). Paper firma $M$ direttamente — inefficiente per documenti grandi, malleabile. Moderno: **hash-then-sign**.
3. **Padding (OAEP/PSS)**. Paper = textbook RSA (deterministico, malleabile, vulnerable). OAEP/PSS = probabilistico, IND-CCA2/EUF-CMA.
4. OAEP usa **random seed** + **MGF1** + struttura all-or-nothing → nessun oracle di padding utilizzabile (nessuna distinzione errori).
5. Generazione primi $p,q$ con **pattern prevedibile** (RSALib usava $p = k \cdot M + r$ con $M$ fisso) → fattorizzazione via Coppersmith/GCD.
6. Shor: Trova periodo $r$ di $f(x) = a^x \bmod n$ su quantum computer → fattorizza $n$ in tempo polinomiale → calcola $\phi(n)$ → calcola $d = e^{-1} \bmod \phi(n)$.
7. **Sign-then-encrypt** (firma con propria chiave privata, poi cifra con pubkey destinatario) → preserva non-repudio (firma verificabile da chiunque dopo decifratura) + privacy. Encrypt-then-sign: chiunque può rimuovere firma e ri-firmare → perdita non-repudio.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `Approfondimenti e bibliografia/Rsapaper.pdf` — Paper originale CACM 1978
- **Paper Originale**: Rivest, Shamir, Adleman, "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems", *CACM* Vol. 21 No. 2, Feb 1978, pp. 120-126 — <https://people.csail.mit.edu/rivest/Rsapaper.pdf>
- **Diffie-Hellman 1976**: "New Directions in Cryptography" — <https://www-ee.stanford.edu/~hellman/publications/24.pdf>
- **GCHQ Declassification 1997**: "The Possibility of Secure Non-Secret Digital Encryption" — <https://www.gchq.gov.uk/information/early-work-public-key-cryptography>
- **PKCS#1 v2.2** (RFC 8017): <https://www.rfc-editor.org/rfc/rfc8017>
- **OAEP**: Bellare, Rogaway 1994 — "Optimal Asymmetric Encryption" — <https://eprint.iacr.org/1994/009>
- **PSS**: Bellare, Rogaway 1996 — "The Exact Security of Digital Signatures" — <https://eprint.iacr.org/1996/016>
- **Bleichenbacher 1998**: "Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1"
- **ROCA 2017**: "Return of Coppersmith's Attack: Practical Factorization of Widely Used RSA Moduli" — <https://eprint.iacr.org/2017/637>
- **Collegamenti repo**: [[06-rsa-crittografia-pubblica]] (RSA moderno OAEP/PSS/CRT), [[07-certificati-hashing]] (RSA in X.509), [[05-diffie-hellman-key-exchange]] (DH vs RSA key exchange)

---

> **Navigazione**: [[_MOC]] ← [[approfondimenti/arte-inganno]] | Approfondimento RSA Paper | [[lab/cifratura-file-enc]] →