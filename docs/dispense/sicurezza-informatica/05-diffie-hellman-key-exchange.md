---
title: "05 — Diffie-Hellman-Merkle Key Exchange"
subject: "Sicurezza Informatica"
module: "05"
tags: [sicurezza, diffie-hellman, dh, ecdh, logaritmo-discreto, forward-secrecy, man-in-the-middle, key-exchange]
source_pdf: "Sicurezza_informatica/05. Diffie-Hellman-Merkle Key Exchange _v3.4.4.pdf"
created: 2026-11-30
updated: 2026-11-30
status: "completed"
parent_moc: "[[_MOC]]"
---

# 05 — Diffie-Hellman-Merkle Key Exchange

> [[_MOC|← Torna al MOC Sicurezza Informatica]] | **Precedente:** [[04-crittografia-des-aes|04 — Crittografia DES e AES]] | **Successivo:** [[06-rsa-crittografia-pubblica|06 — RSA Crittografia a Chiave Pubblica]]

---

## 📖 Abstract

Il **Diffie-Hellman-Merkle (DH)** è il protocollo fondativo per lo **scambio chiavi su canale insicuro** (1976). Permette a due parti di derivare un segreto condiviso senza trasmetterlo. Varianti: **DH finito (mod p)**, **ECDH** (curve ellittiche), **X25519/X448** (curve Montgomery, moderne). Base per **Forward Secrecy** in TLS, Signal, WireGuard, SSH. Vulnerabile a **Man-in-the-Middle** senza autenticazione.

---

## 🧠 Teoria

### Problema: Scambio Chiavi su Canale Insicuro

Prima del 1976: distribuzione chiavi simmetriche richiedeva canale sicuro (corriere, incontro fisico). **Diffie, Hellman, Merkle** (e indipendentemente **Ellis, Cocks, Williamson** GCHQ 1969-73, classificato) risolvono: due parti creano segreto condiviso scambiando solo **informazioni pubbliche**.

### DH Classico (Finite Field, $\mathbb{Z}_p^*$)

#### Setup (Parametri Pubblici)
- $p$ = **primo grande** (safe prime: $p = 2q+1$ con $q$ primo), oggi **≥ 2048 bit** (3072/4096 raccomandati)
- $g$ = **generatore** del sottogruppo di ordine $q$ (spesso $g=2$ o $5$ per safe prime)

> [!info] **Safe Prime**
> $p = 2q+1$ dove $q$ primo → sottogruppo ordine $q$ privo di sottogruppi piccoli → resiste attacchi Pohlig-Hellman. RFC 3526 / RFC 7919 definiscono gruppi standard (ffdhe2048, ffdhe3072, ffdhe4096).

#### Protocollo

| Alice (A) | Pubblico | Bob (B) |
|---|---|---|
| Sceglie $a \xleftarrow{\$} [2, q-2]$ | | Sceglie $b \xleftarrow{\$} [2, q-2]$ |
| Calcola $A = g^a \bmod p$ | $A \longrightarrow$ | |
| | $\longleftarrow B$ | Calcola $B = g^b \bmod p$ |
| Calcola $s = B^a \bmod p = g^{ab} \bmod p$ | | Calcola $s = A^b \bmod p = g^{ab} \bmod p$ |

**Segreto condiviso**: $s = g^{ab} \bmod p$ → deriva chiave simmetrica via KDF (HKDF).

#### Sicurezza: Logaritmo Discreto (DLP)

Dato $g, p, g^a \bmod p$ → **trovare $a$** = **Discrete Logarithm Problem (DLP)**.
- **Classico**: sub-esponenziale (Number Field Sieve) → $L_p[1/3]$
- **Quantum (Shor)**: **polinomiale** → **DH rotto da CRQC**

| Dimensione $p$ | Sicurezza classica | Equivalente simmetrico | Stato |
|---|---|---|---|
| 1024 bit | ~80 bit | **Inaccettabile** (Logjam 2015) | ❌ Deprecato |
| 2048 bit | ~112 bit | AES-128 | ⚠️ Legacy, migrare |
| 3072 bit | ~128 bit | AES-128 | ✅ Minimo raccomandato |
| 4096 bit | ~150 bit | AES-192 | ✅ Preferito per nuovo |

> [!warning] **Logjam Attack (2015)**
> Precomputation per gruppi comuni 1024-bit (es. Oakley Group 1, 2) → break in tempo reale. **Non usare gruppi < 2048 bit**. Usa gruppi RFC 7919 (ffdhe2048/3072/4096) o **ECDH**.

### ECDH — Elliptic Curve Diffie-Hellman

Stesso protocollo, gruppo = **punti su curva ellittica** $E(\mathbb{F}_p)$.

$$ E: y^2 = x^3 + ax + b \bmod p $$

| Proprietà | DH Classico | ECDH |
|---|---|---|
| Gruppo | $\mathbb{Z}_p^*$ (moltiplicativo) | $E(\mathbb{F}_p)$ (additivo) |
| Operazione | $g^a \bmod p$ | $a \cdot G$ (scalar multiplication) |
| DLP | DLP in $\mathbb{Z}_p^*$ | **ECDLP** (Elliptic Curve DLP) |
| Complessità classica | Sub-esponenziale $L[1/3]$ | **Esponenziale** $\mathcal{O}(\sqrt{n})$ |
| Dimensione chiave per 128-bit | 3072 bit | **256 bit** |
| Efficienza | Lento, chiavi grandi | **Veloce, chiavi piccole** |

> [!info] **ECDLP = Difficile**
> Nessun algoritmo sub-esponenziale noto per curve generiche. Attacco migliore: Pollard's Rho $\mathcal{O}(\sqrt{n})$. Curva 256 bit ≈ 128-bit sicurezza.

#### Curve Standard

| Curva | Equazione | Campo | Uso | Stato |
|---|---|---|---|---|
| **NIST P-256** (secp256r1) | $y^2 = x^3 - 3x + b$ | $\mathbb{F}_p$ | TLS, JWT ES256 | ✅ Standard, sospetti NSA (costanti) |
| **NIST P-384** | $y^2 = x^3 - 3x + b$ | $\mathbb{F}_p$ | TLS, alta sicurezza | ✅ |
| **secp256k1** | $y^2 = x^3 + 7$ | $\mathbb{F}_p$ | Bitcoin, Ethereum | ✅ Koblitz, efficiente |
| **Curve25519** (X25519) | $y^2 = x^3 + 486662x^2 + x$ | $\mathbb{F}_{2^{255}-19}$ | **TLS 1.3, Signal, WireGuard, SSH** | ✅ **Preferita moderna** |
| **Curve448** (X448) | Simile | $\mathbb{F}_{2^{448}-2^{224}-1}$ | Alta sicurezza (224-bit) | ✅ RFC 7748 |

> [!checkmark] **Perché X25519/X448 (RFC 7748) sono preferite**
> - **Montgomery ladder**: costante-tempo naturale, side-channel resistant
> - **Nessuna validazione punto** richiesta (coordinate $x$ only)
> - **Twist-secure**: curve twist anche sicure (no invalid curve attacks)
> - **Parametri nothing-up-my-sleeve** (486662 = minimo $A$ tale che ordine $= 4 \times \text{primo}$)
> - **Niente brevetti**, implementazioni diffuse (libsodium, OpenSSL, Go, Rust)

### Ephemeral DH (DHE / ECDHE) — Forward Secrecy

> [!important] **Static DH = NO Forward Secrecy**
> Se chiave privata $a$ compromessa → **tutte sessioni passate** decifrabili (registrate).

| Modalità | Chiave privata | Forward Secrecy | Uso |
|---|---|---|---|
| **Static DH** | Fissa a lungo termine | ❌ | Mai per TLS |
| **Ephemeral (DHE/ECDHE)** | Nuova per sessione | ✅ | **Obbligatorio TLS 1.3** |

**TLS 1.3**: Solo `(EC)DHE` + AEAD. RSA key transport **rimosso**. Chiavi derivate via **HKDF** da shared secret.

### Man-in-the-Middle (MitM) su DH

> [!danger] **DH da solo NON autentica le parti**
> Attacker (Mallory) intercetta $A, B$, sostituisce con $A_M, B_M$ → stabilisce $s_{AM}$ con Alice, $s_{BM}$ con Bob → decifra/rigenera tutto.

```
Alice                    Mallory                    Bob
  │                         │                         │
  ├── A = g^a ─────────────►│                         │
  │                         ├── A_M = g^m ──────────►│
  │                         │◄─────── B_M = g^m ─────┤
  │◄──────── B_M = g^m ────┤                         │
  │                         │                         │
s_AM = g^{am}          s_BM = g^{bm}            s_BM = g^{bm}
```

**Contromisure:**
1. **Autenticazione chiavi pubbliche** → Certificati X.509 (TLS), chiavi pre-condivise (WireGuard), TOFU + verification (Signal)
2. **Firma ephemeral public key** → TLS: `CertificateVerify` firma `ClientHello...ServerHello...params` con chiave privata certificato
3. **PAKE** (Password Authenticated Key Exchange) → SPAKE2, OPAQUE (nessun PKI)

### Key Derivation da Shared Secret

Il shared secret $s = g^{ab}$ (o $x$-coord ECDH) **non è uniformemente casuale** → **HKDF obbligatorio**.

```python
# RFC 5869 HKDF
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

shared_secret = ...  # output ECDH (32 byte per X25519)
salt = os.urandom(16)  # opzionale ma raccomandato
info = b"TLS 1.3 handshake"  # context binding

hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=32 + 32 + 16,  # client_enc + server_enc + auth
    salt=salt,
    info=info
)
key_material = hkdf.derive(shared_secret)
```

---

## 🧪 Laboratorio / Esempi Pratici

### Python: X25519 ECDH con cryptography

```python
# pip install cryptography
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes
import os

# Alice genera coppia chiavi
alice_private = X25519PrivateKey.generate()
alice_public = alice_private.public_key()

# Bob genera coppia chiavi
bob_private = X25519PrivateKey.generate()
bob_public = bob_private.public_key()

# Scambio chiavi pubbliche (su canale pubblico)
# Alice calcola shared secret
alice_shared = alice_private.exchange(bob_public)

# Bob calcola shared secret (identico)
bob_shared = bob_private.exchange(alice_public)

assert alice_shared == bob_shared
print(f"Shared secret: {alice_shared.hex()}")

# Deriva chiavi simmetriche con HKDF
salt = os.urandom(16)
info = b"my-app-session-v1"

hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=64,  # 32 enc + 32 mac
    salt=salt,
    info=info
)
key_material = hkdf.derive(alice_shared)

enc_key = key_material[:32]
mac_key = key_material[32:]
print(f"Enc key: {enc_key.hex()}")
print(f"MAC key: {mac_key.hex()}")
```

### Python: DH Classico (Finite Field) — Solo Didattico

```python
# SOLO SCOPO EDUCATIVO — USA X25519 IN PRODUZIONE
from cryptography.hazmat.primitives.asymmetric import dh
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes
import os

# Parametri RFC 3526 Group 14 (2048-bit MODP)
# p = 2^2048 - 2^1984 - 1 + 2^64 * { [2^1918 pi] + 124476 }
# g = 2
parameters = dh.DHParameterNumbers(
    p=0xFFFFFFFFFFFFFFFFC90FDAA22168C234C4C6628B80DC1CD129024E088A67CC74020BBEA63B139B22514A08798E3404DDEF9519B3CD3A431B302B0A6DF25F14374FE1356D6D51C245E485B576625E7EC6F44C42E9A637ED6B0BFF5CB6F406B7EDEE386BFB5A899FA5AE9F24117C4B1FE649286651ECE45B3DC2007CB8A163BF0598DA48361C55D39A69163FA8FD24CF5F83655D23DCA3AD961C62F356208552BB9ED529077096966D670C354E4ABC9804F1746C08CA18217C32905E462E36CE3BE39E772C180E86039B2783A2EC07A28FB5C55DF06F4C52C9DE2BCBF6955817183995497CEA956AE515D2261898FA051015728E5A8AACAA68FFFFFFFFFFFFFFFF,
    g=2
).parameters()

# Generazione chiavi
alice_private = parameters.generate_private_key()
bob_private = parameters.generate_private_key()

alice_public = alice_private.public_key()
bob_public = bob_private.public_key()

# Shared secret
alice_shared = alice_private.exchange(bob_public)
bob_shared = bob_private.exchange(alice_public)

assert alice_shared == bob_shared
print(f"DH-2048 shared secret: {alice_shared.hex()[:64]}...")

# HKDF
hkdf = HKDF(algorithm=hashes.SHA256(), length=32, salt=os.urandom(16), info=b"dh-demo")
key = hkdf.derive(alice_shared)
print(f"Derived key: {key.hex()}")
```

### Bash: OpenSSL DH/ECDH Demo

```bash
#!/usr/bin/env bash
# openssl-dh-demo.sh — Richiede OpenSSL 3.0+

echo "=== Generazione parametri DH (RFC 7919 ffdhe2048) ==="
# OpenSSL 3.0+ ha gruppi named
openssl genpkey -algorithm DH -pkeyopt dh_paramgen_prime_len:2048 -pkeyopt dh_paramgen_generator:2 -out dhparams.pem 2>/dev/null

echo "=== Generazione chiavi Alice/Bob ==="
openssl pkey -in dhparams.pem -pubout -out alice_pub.pem 2>/dev/null
openssl pkey -in dhparams.pem -pubout -out bob_pub.pem 2>/dev/null

# Per ECDH (X25519)
echo -e "\n=== ECDH X25519 ==="
openssl genpkey -algorithm X25519 -out alice_x25519.pem 2>/dev/null
openssl genpkey -algorithm X25519 -out bob_x25519.pem 2>/dev/null

openssl pkey -in alice_x25519.pem -pubout -out alice_x25519_pub.pem 2>/dev/null
openssl pkey -in bob_x25519.pem -pubout -out bob_x25519_pub.pem 2>/dev/null

# Derive shared secret
echo "=== Shared Secret Alice (con chiave pub Bob) ==="
openssl pkeyutl -derive -inkey alice_x25519.pem -peerkey bob_x25519_pub.pem -out alice_shared.bin 2>/dev/null
echo "Shared (hex): $(xxd -p -c 256 alice_shared.bin)"

echo "=== Shared Secret Bob (con chiave pub Alice) ==="
openssl pkeyutl -derive -inkey bob_x25519.pem -peerkey alice_x25519_pub.pem -out bob_shared.bin 2>/dev/null
echo "Shared (hex): $(xxd -p -c 256 bob_shared.bin)"

# Verifica uguaglianza
if cmp -s alice_shared.bin bob_shared.bin; then
    echo "✅ Shared secrets match!"
else
    echo "❌ Mismatch!"
fi
```

---

## ❓ Domande di Richiamo

<details>
<summary><strong>1. Perché DH classico richiede safe prime ($p = 2q+1$)?</strong></summary>

Per evitare **attacchi Pohlig-Hellman**: se $p-1$ ha fattori piccoli, DLP si riduce a DLP nei sottogruppi (Chinese Remainder Theorem). Safe prime garantisce $p-1 = 2q$ con $q$ primo → un solo sottogruppo grande ordine $q$. RFC 3526 / RFC 7919 forniscono safe prime standardizzate.
</details>

<details>
<summary><strong>2. Differenza tra DHE e ECDHE in TLS?</strong></summary>

**DHE**: DH finito modulo $p$ (2048-4096 bit), lento, chiavi grandi, sub-esponenziale classico. **ECDHE**: DH su curve ellittiche (256-384 bit), veloce, chiavi piccole, esponenziale classico. **TLS 1.3 preferisce ECDHE** (X25519, P-256). DHE ancora supportato per compatibilità ma deprecato per nuovo deploy.
</details>

<details>
<summary><strong>3. Cos'è la Forward Secrecy e perché RSA key transport non ce l'ha?</strong></summary>

**Forward Secrecy**: compromissione chiavi a lungo termine **non** permette decifrare sessioni passate. Richiede chiavi **ephemeral** per sessione (DHE/ECDHE). **RSA key transport**: client cifra pre-master secret con chiave pubblica server (statica) → se chiave privata server rubata → **tutte sessioni registrate decifrabili**. TLS 1.3 rimuove RSA key transport per questo.
</details>

<details>
<summary><strong>4. Perché X25519 è preferita su NIST P-256?</strong></summary>

- **Montgomery ladder**: costante-tempo intrinseco (no branch su bit segreto)
- **Solo coordinata $x$**: nessuna validazione punto $y$ richiesta (evita invalid curve attacks)
- **Twist-secure**: curva twist ordine $4 \times \text{primo}$ → punti su twist non rivelano info
- **Parametri nothing-up-my-sleeve**: $A=486662$ minimo per ordine corretto
- **Nessun brevetto**, implementazioni standard (libsodium, OpenSSL, Go, Rust, Zig)
- **RFC 7748** standard IETF
</details>

<details>
<summary><strong>5. A cosa serve HKDF dopo DH/ECDH?</strong></summary>

Output DH **non uniformemente casuale** (es. coordinata $x$ curva non copre tutto $[0, p-1]$). HKDF:
1. **Extract**: condensa entropia con salt → PRK (pseudorandom key)
2. **Expand**: deriva **chiavi multiple indipendenti** da PRK via `info` context binding
3. **Key separation**: chiavi cifratura, MAC, auth derivati indipendentemente
Senza HKDF: related-key attacks, key reuse, nessuna separazione dominio.
</details>

---

## 📚 Riferimenti

- **PDF Sorgente**: `Sicurezza_informatica/05. Diffie-Hellman-Merkle Key Exchange _v3.4.4.pdf`
- **Diffie, Hellman, Merkle** (1976): "New Directions in Cryptography" — IEEE IT-22(6)
- **RFC 3526** (MODP Groups): <https://www.rfc-editor.org/rfc/rfc3526>
- **RFC 7919** (Negotiated FFDHE): <https://www.rfc-editor.org/rfc/rfc7919>
- **RFC 7748** (X25519, X448): <https://www.rfc-editor.org/rfc/rfc7748>
- **RFC 8446** (TLS 1.3): Solo (EC)DHE, HKDF — <https://www.rfc-editor.org/rfc/rfc8446>
- **Logjam Attack** (2015): <https://weakdh.org/>
- **Signal Protocol** (Double Ratchet): <https://signal.org/docs/specifications/doubleratchet/>
- **WireGuard** (Noise_IK): <https://www.wireguard.com/protocol/>
- **Serious Cryptography** (Aumasson) — Cap. 7, 8

---

> [!note] **Prossimo modulo**: [[06-rsa-crittografia-pubblica|06 — RSA Crittografia a Chiave Pubblica]] — Fattorizzazione, OAEP, firma digitale, PKCS#1, attacchi a canale laterale.