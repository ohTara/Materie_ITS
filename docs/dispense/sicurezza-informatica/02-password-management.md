---
title: "02 — Password Management: Entropia, Hash, MFA"
subject: "Sicurezza Informatica"
module: "02"
tags: [sicurezza, password, entropia, hashing, bcrypt, argon2, mfa, salting]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/02. Password management _v3.6.1.pdf"
parent_moc: "[[_MOC]]"
---

# 02 — Password Management: Entropia, Hash, MFA

> **Abstract** — Questo modulo copre la gestione sicura delle credenziali: entropia e forza password, funzioni di hash lente (bcrypt, Argon2, PBKDF2), salting, pepper, Multi-Factor Authentication (MFA) e password manager. Fondamentale per authentication sicura in qualsiasi sistema.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Calcolare e interpretare l'**entropia** di una password
- Scegliere e configurare correttamente **bcrypt**, **Argon2**, **PBKDF2**
- Implementare **salting** e **pepper** per difendere da rainbow table
- Progettare flussi **MFA** (TOTP, WebAuthn/FIDO2, push notification)
- Valutare e consigliare **password manager** (Bitwarden, 1Password, KeePassXC)

---

## 📖 Teoria

### 1. Entropia e Forza Password

L'entropia misura l'incertezza (bit) di una password. Per un alfabeto di $N$ simboli e lunghezza $L$:

$$ H = L \times \log_2(N) \text{ bit} $$

| Tipo password | Alfabeto (N) | Lunghezza (L) | Entropia | Tempo crack (GPU moderna, *da verificare*) |
|---|---|---|---|---|
| Solo minuscole | 26 | 8 | 37.6 bit | ~secondi |
| Alfanumerico (a-z, A-Z, 0-9) | 62 | 12 | 71.4 bit | ~anni |
| **+ Simboli** (!@#$%) | ~95 | 16 | 105.7 bit | > secolo |
| **Passphrase** (4 parole diceware) | 7776 | 4 | 51.7 bit | ~mesi/anni |
| **Passphrase** (6 parole diceware) | 7776 | 6 | 77.5 bit | > secolo |

> [!NOTE] **Entropia vs Complessità**
> NIST SP 800-63B raccomanda **lunghezza minima 8**, max 64, **no regole composizione** (es. "almeno una maiuscola"), screening vs liste password compromesse (HaveIBeenPwned), **preferire passphrase**.

### 2. Funzioni di Hash Lente (Password Hashing)

> [!WARNING] **Non usare MAI** MD5, SHA-1, SHA-256, SHA-512 **da soli** per password — troppo veloci (miliardi hash/sec su GPU).

| Algoritmo | Tipo | Parametri chiave | Uso raccomandato 2024+ |
|---|---|---|---|
| **Argon2id** | Memory-hard (vincitore PHC 2015) | `t` (iterazioni), `m` (memoria KB), `p` (parallelismo) | **Default** — resistente GPU/ASIC |
| **bcrypt** | CPU-hard (Blowfish-based) | `cost` (work factor, default 10-12) | Legacy OK, migrare ad Argon2id |
| **PBKDF2-HMAC-SHA256** | CPU-hard (iterativo) | `iterations` (min 600k 2024) | Compliance FIPS, legacy |
| **scrypt** | Memory-hard (predecessore Argon2) | `N`, `r`, `p` | Alternative ad Argon2 |

#### Configurazioni Raccomandate (OWASP 2024)

```python
# Argon2id (lib: argon2-cffi)
argon2.PasswordHasher(
    time_cost=3,        # iterazioni
    memory_cost=65536,  # 64 MB
    parallelism=4,      # thread
    hash_len=32,        # 256 bit
    salt_len=16         # 128 bit
)

# bcrypt (lib: bcrypt)
bcrypt.gensalt(rounds=12)  # cost factor 12 ≈ 250ms su CPU 2024

# PBKDF2 (stdlib: hashlib)
hashlib.pbkdf2_hmac('sha256', password, salt, 600_000, dklen=32)
```

> [!TIP] **Work Factor Tuning**
> Target: **100-300ms** per hash su hardware di produzione. Test con `time bcrypt.hashpw()` e adatta `cost`/`memory_cost`.

### 3. Salting e Pepper

| Concetto | Descrizione | Implementazione |
|---|---|---|
| **Salt** | Valore casuale **univoco per utente**, non segreto, memorizzato con hash | `os.urandom(16)` → `hash = argon2.hash(password + salt)` |
| **Pepper** | Segreto **globale applicazione**, non in DB (in env/HSM), aggiunto prima di hash | `hash = argon2.hash(password + salt + pepper)` |

```sql
-- Schema tabella utenti (esempio)
CREATE TABLE users (
    id          UUID PRIMARY KEY,
    email       TEXT UNIQUE NOT NULL,
    password_hash   TEXT NOT NULL,  -- include: $argon2id$v=19$m=65536,t=3,p=4$salt$hash
    salt            BYTEA NOT NULL, -- redundante: già nell'hash, ma utile per migrazioni
    created_at  TIMESTAMPTZ DEFAULT now()
);
-- Pepper NON in DB: letto da ENV/HSM al runtime
```

> [!IMPORTANT] **Perché salt univoco per utente?**
> Impedisce **rainbow table** e attacchi batch: stessa password → hash diversi. Senza salt, utenti con stessa password hanno hash identico → crack simultaneo.

### 4. Multi-Factor Authentication (MFA)

| Fattore | Esempio | Pro | Contro |
|---|---|---|---|
| **Knowledge** (qualcosa che sai) | Password, PIN | Facile | Phishing, keylogger, riutilizzo |
| **Possession** (qualcosa che hai) | TOTP (Google Auth), YubiKey, SMS | Resistente phishing (WebAuthn) | Perdita device, SIM swap (SMS) |
| **Inherence** (qualcosa che sei) | Biometria (impronta, FaceID) | Comodo | Non revocabile, privacy, false accept |

#### TOTP (RFC 6238) — Time-based One-Time Password
- **Shared secret** (base32) + **timestamp** (step 30s) → HMAC-SHA1 → truncation → 6 cifre
- **Clock drift** tollerato: ±1 step (server accetta T-1, T, T+1)

#### WebAuthn / FIDO2 (Passwordless)
- **Public key cryptography**: Private key nel **authenticator** (YubiKey, TPM, Secure Enclave), public key sul server
- **Origin-bound**: phishing impossibile (browser verifica origine)
- **User verification**: PIN/biometria sull'authenticator (UV flag)

> [!TIP] **Architettura MFA consigliata 2024+**
> 1. **Primo fattore**: Passphrase o password + Argon2id
> 2. **Secondo fattore**: WebAuthn/FIDO2 (hardware key) **preferito**; fallback TOTP app
> 3. **Recovery**: Backup codes (stampati) + email verificata + supporto umano

### 5. Password Manager

| Caratteristica | Bitwarden | 1Password | KeePassXC |
|---|---|---|---|
| **Open Source** | ✅ (client + server) | ❌ | ✅ |
| **Self-hosted** | ✅ (Vaultwarden) | ❌ | N/A (file locale) |
| **Sync** | Cloud/self-hosted | Cloud (1Password.com) | Manual (Syncthing, Nextcloud) |
| **Browser integration** | ✅ Eccellente | ✅ Eccellente | ✅ (KeePassXC-Browser) |
| **Passkey/WebAuthn storage** | ✅ | ✅ | 🟡 Parziale |
| **Breach monitoring** | ✅ (HIBP API) | ✅ (Watchtower) | 🟡 Manual |

> [!NOTE] **Enterprise**: Bitwarden + Vaultwarden self-hosted è standard de facto per team che vogliono controllo dati.

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Calcolo Entropia
```python
import math

def entropy(alphabet_size: int, length: int) -> float:
    return length * math.log2(alphabet_size)

# Esempi
print(f"8 char lowercase:     {entropy(26, 8):.1f} bit")
print(f"12 char alphanumeric: {entropy(62, 12):.1f} bit")
print(f"16 char full ASCII:   {entropy(95, 16):.1f} bit")
print(f"4 parole Diceware:    {entropy(7776, 4):.1f} bit")
print(f"6 parole Diceware:    {entropy(7776, 6):.1f} bit")
```

### Esercizio 2: Hash Verification con Argon2id
```python
from argon2 import PasswordHasher
import secrets

ph = PasswordHasher(
    time_cost=3, memory_cost=65536, parallelism=4,
    hash_len=32, salt_len=16
)

password = "Correct-Horse-Battery-Staple-2024!"
hash = ph.hash(password)
print(f"Hash: {hash}")
# $argon2id$v=19$m=65536,t=3,p=4$c2FsdHRhbHQ$hash...

# Verifica
try:
    ph.verify(hash, password)
    print("✅ Password corretta")
except Exception as e:
    print(f"❌ {e}")

# Timing attack safe: verify() usa tempo costante
```

### Esercizio 3: TOTP Generation (RFC 6238)
```python
import hmac, hashlib, base64, time, struct

def totp(secret_base32: str, digits: int = 6, step: int = 30) -> str:
    key = base64.b32decode(secret_base32, casefold=True)
    counter = int(time.time()) // step
    msg = struct.pack(">Q", counter)
    hmac_hash = hmac.new(key, msg, hashlib.sha1).digest()
    offset = hmac_hash[-1] & 0x0F
    code = (struct.unpack(">I", hmac_hash[offset:offset+4])[0] & 0x7FFFFFFF) % (10 ** digits)
    return f"{code:0{digits}d}"

# Test con secret esempio (base32)
secret = "JBSWY3DPEHPK3PXP"  # "Hello World" in base32
print(f"TOTP attuale: {totp(secret)}")
```

### Esercizio 4: Password Policy Check (NIST 800-63B)
```python
import re
import requests  # per HIBP API

def check_password(password: str, hibp_check: bool = True) -> dict:
    issues = []
    
    # Lunghezza
    if len(password) < 8:
        issues.append("Minimo 8 caratteri")
    if len(password) > 64:
        issues.append("Massimo 64 caratteri")
    
    # No composizione forzata (NIST)
    # Screening vs HIBP
    if hibp_check:
        sha1 = hashlib.sha1(password.encode()).hexdigest().upper()
        prefix, suffix = sha1[:5], sha1[5:]
        resp = requests.get(f"https://api.pwnedpasswords.com/range/{prefix}", timeout=5)
        for line in resp.text.splitlines():
            h, count = line.split(":")
            if h == suffix:
                issues.append(f"Trovata in {count} breach (HIBP)")
                break
    
    return {"valid": len(issues) == 0, "issues": issues}

print(check_password("Password123!"))
print(check_password("Correct-Horse-Battery-Staple-2024!"))
```

---

## ❓ Domande di Richiamo

1. **Entropia**: Una passphrase di 5 parole Diceware (7776 parole) ha entropia ~64.6 bit. Quante parole servono per ≥80 bit?
2. **Hashing**: Perché `bcrypt` tronca password a **72 byte**? Implicazione per passphrase lunghe?
3. **Salting**: Se due utenti hanno la stessa password e **stesso salt**, gli hash coincidono? Perché è grave?
4. **Pepper**: Dove memorizzare il pepper in produzione? (Hint: non nel DB, non nel codice)
5. **MFA**: Differenza tra **TOTP** e **WebAuthn** resistenza al phishing. Perché WebAuthn è "origin-bound"?
6. **Argon2id vs bcrypt**: Parametro `memory_cost` in Argon2id — a cosa serve e perché bcrypt non ce l'ha?
7. **NIST 800-63B**: La policy "almeno una maiuscola, un numero, un simbolo" è **raccomandata** o **sconsigliata**? Perché?

<details><summary>💡 Risposte</summary>

1. **7 parole** (77.5 bit) per ≥80 bit servono 7 parole; 6 parole = 77.5 bit (vicino). Formula: $L \ge 80 / \log_2(7776) \approx 6.94$.
2. **Limite Blowfish**: bcrypt usa chiave max 72 byte. Passphrase > 72 char → troncata silenziosamente. Soluzione: pre-hash (SHA-256) → bcrypt(hash).
3. **Sì, hash identici**. Grave perché: (a) rivela password riusate, (b) crack uno = crack tutti, (c) rainbow table efficace.
4. **HSM** (Hardware Security Module), **KMS** (AWS KMS, Azure Key Vault), **env var** (solo se gestito via secret manager), **file** fuori webroot con permessi ristretti.
5. TOTP: codice valido su **qualsiasi** sito che accetta quel secret → phishing funziona. WebAuthn: browser firma challenge **solo per l'origine registrata** (es. `github.com`) → phishing site `githhub.com` fallisce.
6. `memory_cost` forza uso RAM (es. 64 MB) → rallenta GPU/ASIC che hanno poca VRAM per core. bcrypt è solo CPU-hard (Blowfish key schedule).
7. **Sconsigliata** — riduce spazio password (utenti usano pattern prevedibili `P@ssw0rd`), non aumenta entropia reale. NIST: screening vs HIBP + lunghezza minima.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `02. Password management _v3.6.1.pdf`
- **NIST SP 800-63B**: <https://pages.nist.gov/800-63-3/sp800-63b.html>
- **OWASP Password Storage Cheat Sheet**: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
- **Argon2 RFC 9106**: <https://www.rfc-editor.org/rfc/rfc9106>
- **RFC 6238 (TOTP)**: <https://www.rfc-editor.org/rfc/rfc6238>
- **WebAuthn Level 2**: <https://www.w3.org/TR/webauthn-2/>
- **HaveIBeenPwned API**: <https://haveibeenpwned.com/API/v3>
- **Diceware**: <https://theworld.com/~reinhold/diceware.html>
- **Collegamenti repo**: [[../aws/2026-10-22-lab05-servizi-cloud]] (IAM policies), [[../omnia-system/2026-11-omnia-system-architettura]] (Wazuh auth)

---

> **Navigazione**: [[_MOC]] ← [[01-cybersecurity-fondamenti]] | Modulo 02 | [[03-introduzione-crittografia]] →