---
title: "03 — Introduzione alla Crittografia: Simmetrica, Asimmetrica, Modalità"
subject: "Sicurezza Informatica"
module: "03"
tags: [sicurezza, crittografia, simmetrica, asimmetrica, modalita-operative, integrita, autenticita]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/03. Introduzione alla crittografia _v2.7.2.pdf"
parent_moc: "[[_MOC]]"
---

# 03 — Introduzione alla Crittografia: Simmetrica, Asimmetrica, Modalità

> **Abstract** — Panoramica dei principi crittografici: crittografia simmetrica (AES, ChaCha20) vs asimmetrica (RSA, ECC), modalità operative (ECB, CBC, GCM, CTR), integrità (MAC, HMAC, AEAD), autenticità e non ripudio. Base per moduli su DES/AES, DH, RSA, certificati.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Distinguere **cifrario a blocchi** vs **cifrario a flusso**
- Scegliere la **modalità operativa** corretta (evitare ECB, usare GCM/CCM)
- Comprendere **AEAD** (Authenticated Encryption with Associated Data)
- Differenziare **confidenzialità**, **integrità**, **autenticità**, **non ripudio**
- Applicare **Key Derivation** (HKDF) per generare chiavi da secret condivisi

---

## 📖 Teoria

### 1. Classificazione Cifrari

| Categoria | Esempi | Dimensione chiave | Velocità | Uso tipico |
|---|---|---|---|---|
| **Simmetrico (blocchi)** | AES-128/192/256, Camellia, ARIA | 128-256 bit | Veloce (HW AES-NI) | Bulk encryption (dati, file, TLS record) |
| **Simmetrico (flusso)** | ChaCha20, Salsa20, RC4 (deprecato) | 256 bit | Veloce (SW) | TLS 1.3, VPN, mobile (no AES-NI) |
| **Asimmetrico (PK)** | RSA-2048/3072/4096, ECDSA/P-256, Ed25519, X25519 | 2048+ bit (RSA), 256 bit (ECC) | Lento (1000x simmetrico) | Key exchange, firme, certificati |

> [!NOTE] **Hybrid Encryption (pratica standard)**
> Asimmetrico per scambiare **chiave di sessione simmetrica** (es. TLS: ECDHE → chiave AES-GCM). Combina efficienza + key management.

### 2. Cifrari a Blocchi: Modalità Operative

Un cifrario a blocchi (es. AES: blocco 128 bit) deve processare messaggi > 128 bit → **modalità operativa**.

| Modalità | IV/Nonce | Parallelizzabile | Integrità | Uso | Note |
|---|---|---|---|---|---|
| **ECB** | No | Sì | ❌ | **MAI** | Blocchi identici → ciphertext identici (pattern visibili) |
| **CBC** | Sì (random) | No (enc) / Sì (dec) | ❌ | Legacy | Padding oracle (POODLE), IV prevedibile = vulnerabile |
| **CTR** | Sì (nonce) | Sì | ❌ | Stream-like | Nonce **mai riutilizzato** con stessa chiave |
| **GCM** | Sì (nonce 96-bit) | Sì | ✅ **AEAD** | **Default moderno** | TLS 1.2/1.3, SSH, IPsec. Max 2³² blocchi per chiave |
| **CCM** | Sì (nonce) | No | ✅ AEAD | Legacy IoT | CBC-MAC + CTR, più lento GCM |
| **OCB** | Sì | Sì | ✅ AEAD | Brevettato (libero uso) | Più efficiente GCM, meno supportato |

#### Perché **EVITARE ECB** — Dimostrazione Visiva
```python
# ECB: stessa chiave, stesso blocco plaintext → stesso ciphertext
# Immagine: pinguino in ECB → silhouette visibile!
# CBC/CTR/GCM: IV/nonce randomizza → rumore indistinguibile
```

> [!WARNING] **Nonce/IV Riutilizzo = CATASTROFE**
> - **CTR/GCM**: Riutilizzo nonce + stessa chiave → **keystream identico** → `C1 ⊕ C2 = P1 ⊕ P2` → recupero plaintext (two-time pad)
> - **GCM**: Riutilizzo nonce → **forgery tag** possibile (attaccante crea ciphertext validi)
> - **Soluzione**: Contatore persistente (CTR) o nonce random 96-bit (GCM, collisione improbabile: $2^{-32}$ dopo $2^{32}$ messaggi)

### 3. AEAD — Authenticated Encryption with Associated Data

AEAD fornisce **confidenzialità + integrità + autenticità** in un'unica primitiva.

```
Input:  Key, Nonce, Plaintext, AAD (Additional Authenticated Data)
Output: Ciphertext, Auth Tag
```

- **AAD**: Dati non cifrati ma autenticati (es. header TLS, IP src/dst, metadati)
- **Tag**: 128-bit (GCM), 128-bit (CCM), 256-bit (OCB)
- **Verifica**: `decrypt()` fallisce se tag non valida → **reject ciphertext**

> [!TIP] **Standard 2024+**: **AES-GCM** (HW AES-NI) o **ChaCha20-Poly1305** (SW, mobile). Evita `encrypt-then-MAC` manuale (error-prone).

### 4. Integrità e Autenticità: MAC, HMAC, Firma Digitale

| Primitive | Chiave | Proprietà | Uso |
|---|---|---|---|
| **MAC** (Message Auth Code) | Simmetrica | Integrità + Autenticità (no non-repudio) | API auth, cookie, TLS record (legacy) |
| **HMAC** (RFC 2104) | Simmetrica | MAC basato su hash (SHA-256/512) | JWT HS256, AWS SigV4, TLS 1.2 PRF |
| **CMAC** | Simmetrica | MAC basato su cifrario blocchi (AES) | IPsec, 802.11i |
| **Firma Digitale** | Asimmetrica | Integrità + Autenticità + **Non ripudio** | Certificati, documenti, code signing, blockchain |

#### HMAC-SHA256 (Costruzione)
$$ HMAC(K, m) = H((K \oplus opad) \| H((K \oplus ipad) \| m)) $$
- `opad` = 0x5c ripetuto, `ipad` = 0x36 ripetuto
- Resistente a **length extension attack** (a differenza di `H(K \| m)`)

### 5. Key Derivation Functions (KDF)

| KDF | Input | Output | Uso |
|---|---|---|---|
| **HKDF** (RFC 5869) | IKM (Input Key Material), salt, info | Chiavi multiple indipendenti | TLS 1.3 key schedule, derivazione chiavi da ECDHE shared secret |
| **PBKDF2** | Password, salt, iterazioni | Chiave | Password-based encryption (legacy) |
| **Argon2id** | Password, salt, params | Chiave | **Password hashing** (non KDF generico) |

#### HKDF (Extract-then-Expand)
```python
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

# Esempio: derivazione chiavi TLS 1.3 da shared secret ECDHE
ikm = ecdhe_shared_secret  # 32 byte (X25519) o 48 byte (P-256)
salt = b"TLS 1.3 derived"  # o salt da handshake

hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=32,           # output 256 bit
    salt=salt,
    info=b"handshake encryption",  # context separation
)
key = hkdf.derive(ikm)
```

> [!IMPORTANT] **Separazione contesto (info parameter)**
> Stesso IKM + salt → chiavi diverse per scopi diversi (enc, auth, IV). **Mai riutilizzare chiave** per scopi differenti.

### 6. Proprietà di Sicurezza: Definizioni Formali

| Proprietà | Definizione informale | Primitive che la forniscono |
|---|---|---|
| **Confidenzialità** (IND-CPA) | Ciphertext non rivela info su plaintext | AES-GCM, ChaCha20-Poly1305, RSA-OAEP |
| **Integrità** (INT-CTXT) | Impossibile creare ciphertext valido senza chiave | AES-GCM tag, HMAC, firma digitale |
| **Autenticità** | Mittente verificato | HMAC (simmetrico), Firma (asimmetrico) |
| **Non ripudio** | Mittente non può negare | **Solo firma digitale** (chiave privata unica) |
| **Forward Secrecy** | Compromissione chiave a lungo termine ≠ compromissione sessioni passate | ECDHE (ephemeral), non RSA statico |

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: AES-GCM vs ECB Visualizzazione
```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import padding
import os

def encrypt_ecb(key: bytes, plaintext: bytes) -> bytes:
    cipher = Cipher(algorithms.AES(key), modes.ECB())
    padder = padding.PKCS7(128).padder()
    padded = padder.update(plaintext) + padder.finalize()
    return cipher.encryptor().update(padded) + cipher.encryptor().finalize()

def encrypt_gcm(key: bytes, plaintext: bytes) -> tuple[bytes, bytes, bytes]:
    nonce = os.urandom(12)  # 96-bit
    cipher = Cipher(algorithms.AES(key), modes.GCM(nonce))
    encryptor = cipher.encryptor()
    ciphertext = encryptor.update(plaintext) + encryptor.finalize()
    return nonce, ciphertext, encryptor.tag

# Test con pattern ripetuto (es. header BMP + dati)
key = os.urandom(16)
plaintext = b"A" * 1000  # blocchi identici

ecb_ct = encrypt_ecb(key, plaintext)
gcm_nonce, gcm_ct, gcm_tag = encrypt_gcm(key, plaintext)

print(f"ECB: blocchi identici? {len(set(ecb_ct[i:i+16] for i in range(0, len(ecb_ct), 16)))} unici")
# ECB: 1 unico (tutti uguali!)
print(f"GCM: blocchi identici? {len(set(gcm_ct[i:i+16] for i in range(0, len(gcm_ct), 16)))} unici")
# GCM: molti unici (randomizzati da nonce + counter)
```

### Esercizio 2: HKDF Key Separation
```python
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

shared_secret = b"x" * 32  # Simulato ECDHE shared secret

# Deriva chiavi separate per scopi diversi
hkdf_enc = HKDF(hashes.SHA256(), 32, b"salt", b"encryption key")
hkdf_auth = HKDF(hashes.SHA256(), 32, b"salt", b"authentication key")
hkdf_iv = HKDF(hashes.SHA256(), 12, b"salt", b"IV generation")

enc_key = hkdf_enc.derive(shared_secret)
auth_key = hkdf_auth.derive(shared_secret)
iv = hkdf_iv.derive(shared_secret)

print(f"Enc key: {enc_key.hex()[:32]}...")
print(f"Auth key: {auth_key.hex()[:32]}...")
print(f"IV: {iv.hex()}")
# Chiavi completamente diverse nonostante stesso shared_secret
```

### Esercizio 3: HMAC vs Length Extension Attack
```python
import hashlib
import hmac

secret = b"secret-key"
message = b"amount=100&to=alice"

# VULNERABILE: H(secret || message) — length extension attack
# Attaccante può calcolare H(secret || message || padding || extra) senza conoscere secret
vuln_mac = hashlib.sha256(secret + message).hexdigest()

# SICURO: HMAC
safe_mac = hmac.new(secret, message, hashlib.sha256).hexdigest()

print(f"Vuln MAC: {vuln_mac}")
print(f"Safe MAC: {safe_mac}")
```

### Esercizio 4: Forward Secrecy Demo (Concettuale)
```
Scenario: Server usa RSA statico per key exchange (NO forward secrecy)
1. Attacker registra tutto traffico TLS (PCAP)
2. Anni dopo: attacker ottiene chiave privata server (furto, sequestro, fattorizzazione)
3. Attacker decifra TUTTE le sessioni registrate → compromette storico

Scenario: Server usa ECDHE (ephemeral) — HAS forward secrecy
1. Attacker registra traffico
2. Attacker ottiene chiave privata server (certificato)
3. Sessioni passate SICURE: chiavi di sessione derivate da effimeri ECDHE distrutti
```

---

## ❓ Domande di Richiamo

1. **Modalità**: Perché ECB rivela pattern nei dati (es. immagini)? Cosa succede a due blocchi plaintext identici?
2. **Nonce GCM**: Qual è la lunghezza raccomandata del nonce per AES-GCM? Cosa succede se si riutilizza?
3. **AEAD**: Cosa significa "AAD" in AES-GCM? Esempio pratico in TLS?
4. **HMAC vs Hash**: Perché `SHA256(key || message)` è vulnerabile a *length extension attack* e HMAC no?
5. **HKDF**: A cosa serve il parametro `info`? Cosa succede se lo ometti e usi stesso IKM per enc + auth?
6. **Forward Secrecy**: TLS 1.2 con `RSA` key exchange ha forward secrecy? E con `ECDHE_RSA`?
7. **Cifrario a flusso**: ChaCha20-Poly1305 vs AES-GCM — quando preferire ChaCha20?

<details><summary>💡 Risposte</summary>

1. ECB cifra ogni blocco indipendentemente: stesso plaintext → stesso ciphertext. In immagini, aree uniformi (cielo, sfondo) producono pattern visibili nel ciphertext.
2. **96 bit (12 byte)**. Riutilizzo → keystream identico → `C1 ⊕ C2 = P1 ⊕ P2` (recupero plaintext) + **forgery tag** (attaccante crea ciphertext validi).
3. **Additional Authenticated Data**: dati autenticati ma non cifrati. In TLS: header record (content type, versione, lunghezza) + sequence number → previene riordinamento/rimozione record.
4. `H(K || m)` vulnerabile perché Merkle-Damgård permette estensione: dato `H(K || m)`, si calcola `H(K || m || pad || m')` senza conoscere `K`. HMAC usa doppia hash con `ipad`/`opad` che spezza la catena.
5. `info` separa contesti: stesso IKM + salt → chiavi diverse per `enc`, `auth`, `iv`. Senza `info`, stessa chiave per tutto → violazione separazione compiti, attacchi cross-protocol.
6. **RSA statico: NO** — chiave privata decifra premaster secret di tutte le sessioni. **ECDHE_RSA: SÌ** — chiave RSA firma solo parametri DH effimeri; session key da ECDHE effimero distrutto.
7. **ChaCha20-Poly1305** quando: no AES-NI (mobile, embedded, vecchi CPU), side-channel resistance SW, performance SW > HW. **AES-GCM** quando: AES-NI disponibile (server moderni), standard compliance, HW acceleration.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `03. Introduzione alla crittografia _v2.7.2.pdf`
- **NIST SP 800-38D** (GCM): <https://csrc.nist.gov/publications/detail/sp/800-38d/final>
- **RFC 5116** (AEAD Interface): <https://www.rfc-editor.org/rfc/rfc5116>
- **RFC 5869** (HKDF): <https://www.rfc-editor.org/rfc/rfc5869>
- **RFC 2104** (HMAC): <https://www.rfc-editor.org/rfc/rfc2104>
- **TLS 1.3 Key Schedule** (RFC 8446 §7.1): <https://www.rfc-editor.org/rfc/rfc8446#section-7.1>
- **ChaCha20-Poly1305** (RFC 8439): <https://www.rfc-editor.org/rfc/rfc8439>
- **Collegamenti repo**: [[04-crittografia-des-aes]] (AES dettaglio), [[05-diffie-hellman-key-exchange]] (ECDHE), [[06-rsa-crittografia-pubblica]] (RSA), [[07-certificati-hashing]] (TLS certificati)

---

> **Navigazione**: [[_MOC]] ← [[02-password-management]] | Modulo 03 | [[04-crittografia-des-aes]] →