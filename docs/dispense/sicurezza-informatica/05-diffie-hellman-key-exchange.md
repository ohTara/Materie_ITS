---
title: "05 — Diffie-Hellman-Merkle Key Exchange: DH, ECDH, Forward Secrecy"
subject: "Sicurezza Informatica"
module: "05"
tags: [sicurezza, diffie-hellman, ecdh, key-exchange, forward-secrecy, man-in-the-middle, logaritmo-discreto]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/05. Diffie-Hellman-Merkle Key Exchange _v3.4.4.pdf"
parent_moc: "[[_MOC]]"
---

# 05 — Diffie-Hellman-Merkle Key Exchange: DH, ECDH, Forward Secrecy

> **Abstract** — Il protocollo **Diffie-Hellman-Merkle (1976)** rivoluzionò la crittografia permettendo a due parti di accordarsi su una chiave segreta su canale pubblico. Questo modulo copre: DH classico (gruppi moltiplicativi $Z_p^*$), **ECDH** (curve ellittiche), **logaritmo discreto** come assunzione di sicurezza, **Forward Secrecy**, attacchi **Man-in-the-Middle**, e uso in **TLS 1.3**.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Eseguire a mano uno scambio **DH** e **ECDH** con numeri piccoli
- Spiegare l'**assunzione DLP** (Discrete Logarithm Problem) e **CDH/DDH**
- Distinguere **DH statico** vs **Ephemeral (DHE/ECDHE)** → **Forward Secrecy**
- Analizzare attacco **Man-in-the-Middle** e contromisure (autenticazione, certificati)
- Configurare gruppi DH sicuri (RFC 7919 `ffdhe2048/3072/4096/6144/8192`, curve `X25519`, `P-256`, `P-384`)
- Mappare DH/ECDH in **TLS 1.2/1.3** key schedule

---

## 📖 Teoria

### 1. Il Problema: Key Distribution Prima di DH

Prima del 1976: **Key distribution problem** — come condividere chiave simmetrica su canale insicuro?
- Corriere fisico (costoso, non scalabile)
- Key Distribution Center (KDC, Kerberos) — single point of failure/trust
- Public key crypto (RSA 1977) — ma DH arrivò prima!

> [!NOTE] **Merkle's Puzzles (1974)**
> Ralph Merkle propose schema quadratico: Alice crea $N$ puzzle, Bob ne risolve uno → $O(N)$ lavoro per legittimi, $O(N^2)$ per attacker. Ispirò Diffie-Hellman.

### 2. Diffie-Hellman Classico ($Z_p^*$)

#### Setup (Parametri Pubblici)
- **$p$**: numero primo grande (es. 2048+ bit), **safe prime** $p = 2q + 1$ con $q$ primo
- **$g$**: generatore del sottogruppo di ordine $q$ (es. $g=2$ per safe prime)

#### Protocollo
```
Alice                                    Bob
──────────────────────────────────────────────────────
Sceglie a ←$ {1..q-1}                  Sceglie b ←$ {1..q-1}
Calcola A = g^a mod p                  Calcola B = g^b mod p
        A ──────────────────────►
        ◄────────────────────── B
Calcola s = B^a mod p = g^(ab) mod p   Calcola s = A^b mod p = g^(ab) mod p
```
**Chiave condivisa**: $s = g^{ab} \bmod p$

#### Esempio Numerico (Toy)
$p = 23$, $g = 5$ (generatore modulo 23)
- Alice: $a = 6$ → $A = 5^6 \bmod 23 = 15625 \bmod 23 = 8$
- Bob: $b = 15$ → $B = 5^{15} \bmod 23 = 30517578125 \bmod 23 = 19$
- Alice: $s = 19^6 \bmod 23 = 47045881 \bmod 23 = 2$
- Bob: $s = 8^{15} \bmod 23 = 35184372088832 \bmod 23 = 2$ ✅

### 3. Assunzioni di Sicurezza

| Problema | Definizione | Relazione |
|---|---|---|
| **DLP** (Discrete Log Problem) | Dato $g, g^x \bmod p$, trovare $x$ | Base |
| **CDH** (Computational DH) | Dato $g, g^a, g^b$, calcolare $g^{ab}$ | DLP → CDH |
| **DDH** (Decisional DH) | Distinguere $(g^a, g^b, g^{ab})$ da $(g^a, g^b, g^c)$ casuale | CDH → DDH (più forte) |

> [!IMPORTANT] **Sicurezza DH = DLP in $Z_p^*$**
> - **Index Calculus** (sub-esponenziale): $L_p[1/3, c]$ → richiede $p$ ≥ 2048 bit (2024), 3072+ bit raccomandato
> - **Number Field Sieve (NFS)**: algoritmo più efficiente per DLP in $Z_p^*$
> - **Logjam attack (2015)**: precomputazione per $p$ 512/1024 bit comuni → **usa gruppi RFC 7919 standardizzati**

### 4. Elliptic Curve Diffie-Hellman (ECDH)

Stesso protocollo, gruppo = **punti su curva ellittica** $E(\mathbb{F}_p)$.

#### Curve Standard (NIST / IETF)
| Curva | Equazione | Campo | Bit sicurezza | Uso |
|---|---|---|---|---|
| **P-256** (secp256r1) | $y^2 = x^3 - 3x + b$ | $\mathbb{F}_p$ ($p \approx 2^{256}$) | 128 | TLS 1.2/1.3, JWT, WebAuthn |
| **P-384** (secp384r1) | simile | $\mathbb{F}_p$ | 192 | Top secret (NSA Suite B) |
| **P-521** (secp521r1) | simile | $\mathbb{F}_p$ | 256 | Raro (lento) |
| **X25519** (Curve25519) | $y^2 = x^3 + 486662x^2 + x$ | $\mathbb{F}_{2^{255}-19}$ | 128 | **Default moderno** (TLS 1.3, Signal, WireGuard, SSH) |
| **X448** (Curve448) | simile | $\mathbb{F}_{2^{448}-2^{224}-1}$ | 224 | Alta sicurezza |

> [!TIP] **Perché X25519 > P-256?**
> - **Montgomery ladder**: constant-time by design (no branch su bit segreto)
> - **No parameter validation** richiesta (punti sempre su curva/twist sicuro)
> - **Performance**: ~3x più veloce P-256 software
> - **Nessun seed NIST sospetto** (nothing-up-my-sleeve: $A=486662$)

#### ECDH Protocollo
```
Alice                                    Bob
──────────────────────────────────────────────────────
Sceglie a ←$ {1..n-1}                  Sceglie b ←$ {1..n-1}
Calcola A = a·G (scalar mult)          Calcola B = b·G
        A ──────────────────────►
        ◄────────────────────── B
Calcola s = a·B = ab·G                 Calcola s = b·A = ab·G
```
- $G$ = generatore (base point), ordine $n$ (primo)
- Chiave condivisa = coordinata $x$ di $s$ (poi KDF → chiave simmetrica)

### 5. Static vs Ephemeral — Forward Secrecy

| Tipo | Chiave | Forward Secrecy | Uso |
|---|---|---|---|
| **DH statico** | $a, b$ fissi, certificati | ❌ No | Raro (email encryption legacy) |
| **DHE** (DH Ephemeral) | $a, b$ nuovi per sessione | ✅ Sì | TLS 1.2 `DHE_RSA`, `DHE_DSS` |
| **ECDHE** (EC DH Ephemeral) | $a, b$ nuovi per sessione | ✅ Sì | **TLS 1.2/1.3 default** |

> [!WARNING] **Forward Secrecy = Protezione Storico**
> - **Con FS**: Compromissione chiave privata server **oggi** ≠ decifra sessioni **passate** (chiavi effimere distrutte)
> - **Senza FS** (RSA key exchange): Chiave privata server decifra **tutto il traffico registrato** (premaster secret cifrato con chiave pubblica)
> - **TLS 1.3**: **Solo ECDHE/DHE** — RSA key exchange **rimosso**

### 6. Man-in-the-Middle (MitM) su DH

DH **non autentica** le parti → vulnerabile a MitM passivo/attivo.

```
Alice                                    Mallory                                    Bob
──────────────────────────────────────────────────────────────────────────────────
Sceglie a                              Intercetta A
Calcola A = g^a                        Sceglie m_A
        A ──────────────────────►      Calcola M_A = g^m_A
                                       M_A ──────────────────────►
                                       ◄────────────────────── B
                                       Sceglie m_B
                                       Calcola M_B = g^m_B
                                       M_B ──────────────────────►
Calcola s_A = M_A^a                    Calcola s_B = M_B^b
                                       Calcola s_M_A = A^m_A, s_M_B = B^m_B
```
**Risultato**: Alice condivide $s_A$ con Mallory, Bob condivide $s_B$ con Mallory. Mallory decifra/rigira tutto.

#### Contromisure: Autenticazione
| Metodo | Descrizione | Esempio |
|---|---|---|
| **Firma digitale** | Alice firma $A$, Bob firma $B$ con chiavi private a lungo termine | TLS: certificato + `CertificateVerify` |
| **PSK** (Pre-Shared Key) | Chiave simmetrica pre-condivisa autentica scambio | TLS-PSK, WireGuard |
| **PAKE** (Password-Authenticated KE) | Password bassa entropia → chiave alta entropia (SRP, OPAQUE) | SRP (TLS-SRP), OPAQUE (moderno) |
| **TOFU** (Trust On First Use) | Accetta prima chiave, verifica successive | SSH (known_hosts) |

### 7. Gruppi DH Sicuri (RFC 7919) — **Usa Questi!**

| Gruppo | Primo $p$ | Generatore $g$ | Bit sicurezza | TLS name |
|---|---|---|---|---|
| **ffdhe2048** | 2048 bit | 2 | 112 | `ffdhe2048` |
| **ffdhe3072** | 3072 bit | 2 | 128 | `ffdhe3072` |
| **ffdhe4096** | 4096 bit | 2 | 150 | `ffdhe4096` |
| **ffdhe6144** | 6144 bit | 2 | 176 | `ffdhe6144` |
| **ffdhe8192** | 8192 bit | 2 | 200 | `ffdhe8192` |

> [!NOTE] **Perché $g=2$?**
> Per safe prime $p = 2q+1$, $g=2$ genera sottogruppo ordine $q$ (evita small subgroup attacks). Standardizzato, testato, no "nothing-up-my-sleeve" dubbi.

### 8. TLS 1.3 Key Schedule con (EC)DHE

```
ClientHello (key_share: X25519 pubkey)  ──────►
                                              ServerHello (key_share: X25519 pubkey)
                                              Certificate + CertificateVerify
                                              Finished
◄────────────────────────────────────────
Client Finished
```
- **ECDHE** obbligatorio (X25519 preferito, P-256 fallback)
- **0-RTT** (early data) usa PSK, **non ha FS** per dati 0-RTT
- **Key Schedule**: HKDF-Extract/Expand da `ECDHE shared secret` + `PSK` (se presente) → `handshake_traffic_secret` → `client/server_handshake_traffic_secret` → `application_traffic_secret`

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: DH Classico a Mano (Numeri Piccoli)
```python
def mod_pow(base: int, exp: int, mod: int) -> int:
    result = 1
    base %= mod
    while exp > 0:
        if exp & 1:
            result = (result * base) % mod
        base = (base * base) % mod
        exp >>= 1
    return result

# Parametri toy
p = 23
g = 5

# Alice
a = 6
A = mod_pow(g, a, p)
print(f"Alice: a={a}, A={A}")

# Bob
b = 15
B = mod_pow(g, b, p)
print(f"Bob: b={b}, B={B}")

# Shared secret
s_alice = mod_pow(B, a, p)
s_bob = mod_pow(A, b, p)
print(f"Shared secret Alice: {s_alice}")
print(f"Shared secret Bob: {s_bob}")
assert s_alice == s_bob == 2
```

### Esercizio 2: ECDH con X25519 (cryptography)
```python
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

# Generazione chiavi
alice_priv = X25519PrivateKey.generate()
bob_priv = X25519PrivateKey.generate()

alice_pub = alice_priv.public_key()
bob_pub = bob_priv.public_key()

# Scambio (simulato rete)
alice_shared = alice_priv.exchange(bob_pub)  # 32 byte
bob_shared = bob_priv.exchange(alice_pub)    # 32 byte

assert alice_shared == bob_shared
print(f"Shared secret (x-coord): {alice_shared.hex()}")

# KDF per chiavi simmetriche (come TLS)
hkdf = HKDF(hashes.SHA256(), 32, b"tls13 key expansion", b"handshake traffic secret")
key = hkdf.derive(alice_shared)
print(f"Derived key: {key.hex()}")
```

### Esercizio 3: Validazione Parametri DH (Anti-Small-Subgroup)
```python
# Server deve validare chiave pubblica client in DH classico
def validate_dh_public_key(y: int, p: int, q: int) -> bool:
    """
    Verifica: 1 < y < p-1  E  y^q ≡ 1 (mod p)
    Prevenzione: small subgroup attack, invalid curve attack
    """
    if not (1 < y < p - 1):
        return False
    # Verifica ordine: y^q ≡ 1 mod p (appartiene a sottogruppo ordine q)
    return pow(y, q, p) == 1

# In ECDH (X25519): validazione AUTOMATICA!
# Montgomery ladder accetta qualsiasi 32 byte come public key
# Punti non sulla curva → twist sicuro (ordine 4·p') → contributo nullo
# Nessuna validazione esplicita necessaria → **grande vantaggio X25519**
```

### Esercizio 4: Forward Secrecy Demo Concettuale
```python
# Scenario: Server compromesso DOPO sessioni

# SENZA Forward Secrecy (RSA key exchange - TLS 1.2 legacy)
# 1. Client genera premaster secret (48 byte)
# 2. Cifra con public key server (RSA) → invia
# 3. Server decifra con private key → premaster secret
# 4. Deriva session keys
# ANNI DOPO: Attacker ottiene private key server → decifra TUTTI premaster secret registrati → TUTTE session keys

# CON Forward Secrecy (ECDHE - TLS 1.3)
# 1. Client/Server generano chiavi ECDHE EFFIMERE (nuove ogni sessione)
# 2. Scambiano public key → shared secret = x25519(priv, peer_pub)
# 3. Distruggono chiavi private effimere DOPO handshake
# 4. Derivano session keys da shared secret + HKDF
# ANNI DOPO: Attacker ottiene chiave privata server (certificato)
#   → Può firmare NUOVI handshake (impersonazione)
#   → NON può decifrare sessioni PASSATE (chiavi effimere distrutte, shared secret non recuperabile)
```

---

## ❓ Domande di Richiamo

1. **DLP vs CDH vs DDH**: Ordine di difficoltà. Se DDH facile → CDH facile? E viceversa?
2. **Safe Prime**: Perché $p = 2q + 1$ con $q$ primo? Cosa succede con $p$ non safe?
3. **ECDH vs DH**: A parità di bit sicurezza (128 bit), confronto dimensioni chiavi e performance.
4. **Forward Secrecy**: TLS 1.2 con `ECDHE_RSA` ha FS? E `RSA` (statico)? TLS 1.3?
5. **MitM**: In DH, Mallory intercetta $g^a$ e $g^b$, invia $g^{m_A}$ e $g^{m_B}$. Quante chiavi condivise calcola Mallory?
6. **X25519**: Perché non serve validare public key? Cosa succede se attacker invia punto su twist?
7. **RFC 7919**: Perché gruppi standardizzati meglio di parametri custom? (Hint: Logjam)
8. **TLS 1.3 0-RTT**: Ha Forward Secrecy? Perché sì/no?

<details><summary>💡 Risposte</summary>

1. **DLP ≥ CDH ≥ DDH** (DDH più forte = più difficile). Se DDH facile → distinguisci $g^{ab}$ da random → calcoli $g^{ab}$ (CDH facile). Viceversa non vale: CDH facile non implica DDH facile.
2. Safe prime garantisce sottogruppo ordine $q$ (primo grande) → no small subgroups (ordine 2, fattori piccoli). Senza: attacker forza chiave in sottogruppo piccolo → leak bit chiave privata (Pohlig-Hellman).
3. **DH-3072** (128-bit sec) vs **X25519** (128-bit sec): chiave pubblica 384 byte vs 32 byte; calcolo ~1000x più lento per DH. X25519 vince in tutto (banda, CPU, memoria, implementazione sicura).
4. `ECDHE_RSA`: **SÌ** FS (chiave RSA firma parametri ECDHE effimeri). `RSA` statico: **NO** FS. **TLS 1.3**: Solo (EC)DHE → **FS obbligatorio**.
5. Mallory calcola **2 chiavi condivise**: $s_{A} = (g^{m_A})^a$ con Alice, $s_{B} = (g^{m_B})^b$ con Bob. Decifra traffico Alice↔Mallory e Mallory↔Bob separatamente.
6. X25519: Montgomery ladder calcola $x$-coordinate only. Qualsiasi 32-byte input → punto su curva **o** twist quadratico (ordine $4 \cdot p'$, $p'$ primo). Twist contribution = 0 (scalar × punto ordine 4 = 0 per scalar multipli di 4). Nessun leak.
7. **Logjam (2015)**: Precomputazione NFS per primi 512/1024 bit comuni (usati da 80%+ server HTTPS). RFC 7919: primi standardizzati, verificati, nessuno "weak" noto. Prevenzione downgrade a export-grade.
8. **0-RTT NO FS**: Dati 0-RTT cifrati con chiave derivata da **PSK** (resumption), non da ECDHE fresco. Se PSK compromessa → dati 0-RTT passati decifrabili. Dati 1-RTT (post-handshake) SÌ FS.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `05. Diffie-Hellman-Merkle Key Exchange _v3.4.4.pdf`
- **Diffie & Hellman 1976**: "New Directions in Cryptography" — <https://www-ee.stanford.edu/~hellman/publications/24.pdf>
- **RFC 7919** (Negotiated FFDH Groups): <https://www.rfc-editor.org/rfc/rfc7919>
- **RFC 7748** (X25519, X448): <https://www.rfc-editor.org/rfc/rfc7748>
- **RFC 8446** (TLS 1.3) §7.4 (Key Schedule): <https://www.rfc-editor.org/rfc/rfc8446#section-7.4>
- **Logjam Attack**: <https://weakdh.org/>
- **SafeCurves** (Bernstein, Lange): <https://safecurves.cr.yp.to/>
- **Approfondimento repo**: `Approfondimenti e bibliografia/AritmeticaModulare ITS.pdf` → [[approfondimenti/aritmetica-modulare]]
- **Collegamenti repo**: [[03-introduzione-crittografia]] (AEAD, HKDF), [[06-rsa-crittografia-pubblica]] (RSA vs DH), [[07-certificati-hashing]] (TLS certificati autenticano DH)

---

> **Navigazione**: [[_MOC]] ← [[04-crittografia-des-aes]] | Modulo 05 | [[06-rsa-crittografia-pubblica]] →