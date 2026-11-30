---
title: "Laboratorio — Analisi File Cifrati (.enc) in Fondamenti-Di-CyberSecurity"
subject: "Sicurezza Informatica"
module: "lab/cifratura-file-enc"
tags: [sicurezza, laboratorio, cifratura, analisi, enc, aes, openssl, python]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_folder: "Sicurezza_informatica/Fondamenti-Di-CyberSecurity/"
parent_moc: "[[_MOC]]"
---

# Laboratorio — Analisi File Cifrati (.enc) in Fondamenti-Di-CyberSecurity

> **Abstract** — Analisi pratica dei file `file.enc`, `file1.enc`, `file2.enc` e `messaggio.txt` presenti in `Sicurezza_informatica/Fondamenti-Di-CyberSecurity/`. Obiettivo: identificare algoritmo, modalità, chiave/IV usati, e decifrare i file. Il metodo di cifratura **non è documentato** nella repo: **da verificare** tramite analisi.

---

## 🎯 Obiettivi del Laboratorio

- Esaminare file `.enc` (header, dimensioni, entropia)
- Testare algoritmi comuni (AES-128/256 CBC/GCM, ChaCha20-Poly1305, 3DES)
- Identificare formato: OpenSSL `Salted__`, raw ciphertext, custom
- Recuperare chiave/IV se derivati da password (PBKDF2, scrypt, bcrypt)
- Documentare processo e risultati per riproducibilità

---

## 📖 Teoria: Formati Comuni File Cifrati

### 1. OpenSSL Legacy (PBKDF1 + MD5)
```
Header: "Salted__" (8 byte) + salt (8 byte) = 16 byte header
Ciphertext: segue
Derivazione: MD5(password + salt) → key + IV
Comando: openssl enc -aes-256-cbc -md md5 -in file -out file.enc
```

### 2. OpenSSL Moderno (PBKDF2 + SHA-256, -iter)
```
Header: "Salted__" (8 byte) + salt (8 byte) = 16 byte header
Derivazione: PBKDF2-HMAC-SHA256(password, salt, iter=10000 default) → key + IV
Comando: openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -in file -out file.enc
```

### 3. OpenSSL AES-GCM (AEAD)
```
Header: "Salted__" + salt (16 byte) + nonce (12 byte) + tag (16 byte) + ciphertext
Nota: -aes-256-gcm richiede OpenSSL 1.1.1+
```

### 4. Raw Ciphertext (No Header)
- Solo ciphertext (nessun salt, nessun header)
- Chiave/IV noti o hardcoded
- Comune in esercizi didattici, malware, custom tools

### 5. Age / Rage (Modern File Encryption)
```
Header: "age-encryption.org/v1" + recipient(s) + payload
https://github.com/FiloSottile/age
```

---

## 🧪 Laboratorio: Analisi Step-by-Step

### Step 1: Esame Iniziale File
```bash
cd "Sicurezza_informatica/Fondamenti-Di-CyberSecurity/"

# Dimensioni e tipo
ls -la *.enc messaggio.txt
file *.enc
file messaggio.txt

# Header (primi 32 byte)
xxd -l 32 file.enc
xxd -l 32 file1.enc
xxd -l 32 file2.enc

# Contenuto messaggio.txt (plaintext noto)
cat messaggio.txt
```

**Output Atteso (da verificare)**:
```
file.enc:      48 byte
file1.enc:     48 byte
file2.enc:     48 byte
messaggio.txt: 30 byte (testo in chiaro)

Header file.enc:    53 61 6c 74 65 64 5f 5f  XX XX XX XX XX XX XX XX  ...  → "Salted__" + 8 byte salt
Header file1.enc:  53 61 6c 74 65 64 5f 5f  YY YY YY YY YY YY YY YY  ...  → "Salted__" + salt diverso
Header file2.enc:  53 61 6c 74 65 64 5f 5f  ZZ ZZ ZZ ZZ ZZ ZZ ZZ ZZ  ...  → "Salted__" + salt diverso
```

> [!NOTE] **Analisi**
> - Tutti e 3 i file `.enc` hanno header **`Salted__`** (OpenSSL legacy/moderno)
> - Salt **diverso** per ogni file → corretto (salting per file)
> - Dimensione 48 byte = 16 byte header + 32 byte ciphertext (2 blocchi AES-128/256)
> - `messaggio.txt` = plaintext noto (30 byte) → known-plaintext attack possibile!

### Step 2: Identificazione Algoritmo e Parametri
```bash
# Prova decifratura con vari algoritmi (richiede password)
# Se password nota (es. "password", "test", "123456", "secret")

# OpenSSL legacy (MD5, default iter=1)
for alg in aes-128-cbc aes-256-cbc aes-128-ecb aes-256-ecb des-ede3-cbf; do
  echo "Trying $alg..."
  openssl enc -d -$alg -md md5 -in file.enc -out /tmp/dec_$alg -pass pass:"password" 2>/dev/null && echo "SUCCESS: $alg"
done

# OpenSSL moderno (PBKDF2 SHA-256, iter=10000)
for alg in aes-128-cbc aes-256-cbc; do
  echo "Trying $alg (PBKDF2)..."
  openssl enc -d -$alg -pbkdf2 -iter 10000 -in file.enc -out /tmp/dec_$alg -pass pass:"password" 2>/dev/null && echo "SUCCESS: $alg"
done

# Se nessuna password funziona → brute force dizionario
```

### Step 3: Known-Plaintext Attack (KPA) con messaggio.txt
```python
#!/usr/bin/env python3
"""
Known-Plaintext Attack su file.enc
Se messaggio.txt è plaintext di file.enc, possiamo recuperare keystream/chiave.
"""

from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import os

# Leggi file
with open("messaggio.txt", "rb") as f:
    plaintext = f.read()
with open("file.enc", "rb") as f:
    enc_data = f.read()

print(f"Plaintext: {plaintext} ({len(plaintext)} byte)")
print(f"Ciphertext (with header): {enc_data.hex()} ({len(enc_data)} byte)")

# Se header OpenSSL "Salted__" (16 byte)
if enc_data.startswith(b"Salted__"):
    salt = enc_data[8:16]
    ciphertext = enc_data[16:]
    print(f"Salt: {salt.hex()}")
    print(f"Actual ciphertext: {ciphertext.hex()} ({len(ciphertext)} byte)")
    
    # Plaintext 30 byte → con padding PKCS7 → 32 byte (2 blocchi AES)
    # Ciphertext 32 byte = 2 blocchi → conferma AES block cipher
    
    # Prova derivazione chiave con password candidate
    passwords = [b"password", b"test", b"secret", b"123456", b"admin", b"", b"its", b"cybersecurity"]
    
    for pwd in passwords:
        # PBKDF1 (MD5) - OpenSSL legacy
        # key + IV = MD5(pwd + salt) + MD5(prev + pwd + salt) ...
        from hashlib import md5
        d = md5(pwd + salt).digest()
        key_iv = d
        while len(key_iv) < 48:  # 32 key + 16 IV per AES-256-CBC
            d = md5(d + pwd + salt).digest()
            key_iv += d
        key = key_iv[:32]
        iv = key_iv[32:48]
        
        try:
            cipher = Cipher(algorithms.AES(key), modes.CBC(iv))
            decryptor = cipher.decryptor()
            pt = decryptor.update(ciphertext) + decryptor.finalize()
            # Rimuovi padding PKCS7
            pad_len = pt[-1]
            if 1 <= pad_len <= 16:
                pt = pt[:-pad_len]
            if pt == plaintext:
                print(f"✅ FOUND (MD5 legacy): password={pwd.decode()}")
                print(f"   Key: {key.hex()}")
                print(f"   IV:  {iv.hex()}")
                break
        except:
            pass
        
        # PBKDF2 (SHA-256) - OpenSSL moderno
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=48,  # key(32) + IV(16)
            salt=salt,
            iterations=10000,
        )
        key_iv = kdf.derive(pwd)
        key = key_iv[:32]
        iv = key_iv[32:48]
        
        try:
            cipher = Cipher(algorithms.AES(key), modes.CBC(iv))
            decryptor = cipher.decryptor()
            pt = decryptor.update(ciphertext) + decryptor.finalize()
            pad_len = pt[-1]
            if 1 <= pad_len <= 16:
                pt = pt[:-pad_len]
            if pt == plaintext:
                print(f"✅ FOUND (PBKDF2 SHA256): password={pwd.decode()}")
                print(f"   Key: {key.hex()}")
                print(f"   IV:  {iv.hex()}")
                break
        except:
            pass
    
    # Se nessuna password trovata → dizionario esteso / rockyou
else:
    print("Header non riconosciuto")
```

### Step 4: Decifratura Tutti i File (Se Password Trovata)
```bash
# Assumendo password="password" e algoritmo=aes-256-cbc PBKDF2 (esempio)
PASSWORD="password"
ALG="aes-256-cbc"

for f in file.enc file1.enc file2.enc; do
  echo "=== $f ==="
  openssl enc -d -$ALG -pbkdf2 -iter 10000 -in "$f" -pass pass:"$PASSWORD" 2>/dev/null
  echo ""
done
```

### Step 5: Analisi Entropia (Verifica Cifratura Corretta)
```python
import math
from collections import Counter

def shannon_entropy(data: bytes) -> float:
    if not data: return 0.0
    n = len(data)
    counts = Counter(data)
    return -sum((c/n) * math.log2(c/n) for c in counts.values())

for fname in ["file.enc", "file1.enc", "file2.enc"]:
    with open(fname, "rb") as f:
        data = f.read()
    # Solo ciphertext (skip header se presente)
    if data.startswith(b"Salted__"):
        ct = data[16:]
    else:
        ct = data
    h = shannon_entropy(ct)
    print(f"{fname}: ciphertext entropy = {h:.4f} bit/byte (max 8.0)")
    # Atteso: ~7.9-8.0 se cifratura corretta
```

---

## 📋 Checklist Risultati

| File | Header | Salt | Algoritmo | Password | Plaintext Recuperato |
|---|---|---|---|---|---|
| `file.enc` | `Salted__` | **da verificare** | **da verificare** | **da verificare** | **da verificare** |
| `file1.enc` | `Salted__` | **da verificare** | **da verificare** | **da verificare** | **da verificare** |
| `file2.enc` | `Salted__` | **da verificare** | **da verificare** | **da verificare** | **da verificare** |
| `messaggio.txt` | N/A | N/A | N/A | N/A | **Testo in chiaro noto** |

> [!IMPORTANT] **Stato Attuale: DA VERIFICARE**
> Il metodo di cifratura esatto (algoritmo, modalità, KDF, password) **non è documentato** nella repo. Questo laboratorio serve a scoprirlo.

---

## 🔧 Tool Utilizzati

| Tool | Comando | Scopo |
|---|---|---|
| `xxd` / `hexdump` | `xxd -l 32 file.enc` | Header analysis |
| `file` | `file *.enc` | Magic bytes detection |
| `openssl enc` | `openssl enc -d -aes-256-cbc -pbkdf2 -in file.enc -pass pass:pwd` | Decifratura test |
| `python3` + `cryptography` | Script KPA | Known-plaintext attack automatizzato |
| `entropy` | Custom script | Verifica qualità ciphertext |

---

## 📚 Riferimenti

- **Cartella sorgente**: `Sicurezza_informatica/Fondamenti-Di-CyberSecurity/`
- **OpenSSL enc man page**: `man enc` / <https://www.openssl.org/docs/man1.1/man1/enc.html>
- **OpenSSL Key Derivation**: <https://www.openssl.org/docs/man1.1/man7/EVP_KDF.html>
- **PBKDF1 vs PBKDF2**: RFC 2898 / RFC 8018
- **Known-Plaintext Attack**: <https://en.wikipedia.org/wiki/Known-plaintext_attack>
- **Collegamenti repo**: [[04-crittografia-des-aes]] (AES CBC mode), [[02-password-management]] (PBKDF2, password hashing), [[approfondimenti/entropy-compression-demo]] (entropia ciphertext)

---

> **Navigazione**: [[_MOC]] ← [[approfondimenti/rsa-paper]] | Laboratorio File .enc | [[lab/hash-verifica-integrita]] →