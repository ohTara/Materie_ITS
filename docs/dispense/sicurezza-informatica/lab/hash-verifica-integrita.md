---
title: "Laboratorio — Verifica Integrità con SHA-256 (Collegamento AWS S3 Lab 04)"
subject: "Sicurezza Informatica"
module: "lab/hash-verifica-integrita"
tags: [sicurezza, laboratorio, hash, sha256, integrita, aws, s3, etag, verifiche]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_folder: "Amazon Web Services (AWS)/"
parent_moc: "[[_MOC]]"
---

# Laboratorio — Verifica Integrità con SHA-256 (Collegamento AWS S3 Lab 04)

> **Abstract** — Laboratorio pratico per la verifica di integrità file usando **SHA-256**. Collega la teoria dell'hashing (Modulo 03, 07) alla pratica cloud: **Amazon S3 ETag = SHA-256** per oggetti non-multipart. Include: calcolo hash locale, confronto con ETag S3, verifica download, scripting automazione, best practice per pipeline CI/CD.

---

## 🎯 Obiettivi del Laboratorio

- Calcolare **SHA-256** di file locali (CLI e Python)
- Comprendere relazione **S3 ETag ↔ SHA-256** (oggetti < 5 GB, non multipart)
- Verificare integrità **download da S3** confrontando hash locale vs ETag
- Automatizzare verifica in script **CI/CD** (GitHub Actions, GitLab CI)
- Gestire **multipart upload** (ETag ≠ SHA-256, richiede logica diversa)
- Documentare catena di custodia hash per compliance

---

## 📖 Teoria: S3 ETag e SHA-256

### 1. Cosa è l'ETag S3?

L'**ETag** (Entity Tag) è un identificatore opaco che S3 restituisce per ogni oggetto. Per oggetti caricati con **PUT singolo** (non multipart, < 5 GB):

> **ETag = SHA-256 hash del contenuto** (esadecimale, lowercase, senza prefix)

```http
HTTP/1.1 200 OK
ETag: "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
Content-Length: 1048576
```

### 2. Eccezioni: Quando ETag ≠ SHA-256

| Scenario | ETag Formula | Note |
|---|---|---|
| **Single PUT** (< 5 GB) | `SHA-256(content)` | **Standard** |
| **Multipart Upload** | `MD5(part1) ⊕ MD5(part2) ⊕ ...` poi `MD5(result + part-count)` | **Non SHA-256!** Formato: `md5hash-N` |
| **SSE-C** (Customer Key) | `MD5(content)` | Forza MD5 per compatibilità |
| **SSE-KMS / SSE-S3** | `SHA-256(content)` | Normale |

> [!WARNING] **Multipart Upload Detection**
> Se ETag contiene `-` (es. `d41d8cd98f00b204e9800998ecf8427e-4`), è multipart → **non confrontabile con SHA-256 locale**.

### 3. Catena di Custodia Hash (Compliance)

```
File creato ──────────────────► SHA-256 calcolato ──────────────► Registrato in DB/Log
      │                                                        │
      ▼                                                        ▼
Download da S3 ──────────► SHA-256 ricalcolato ──────────► Confrontato con ETag/DB
      │                                                        │
      ▼                                                        ▼
MATCH ✅ → Integrità OK      MISMATCH ❌ → ALLARME / Indagine
```

---

## 🧪 Laboratorio: Step-by-Step

### Prerequisiti
- AWS CLI configurato (`aws configure`)
- Bucket S3 di test (es. `s3://mia-bucket-test/`)
- File di test (es. `test-file.bin`, 10 MB)

### Step 1: Upload File su S3 (Single PUT)
```bash
# Crea file test (10 MB random)
dd if=/dev/urandom of=test-file.bin bs=1M count=10

# Calcola SHA-256 locale
sha256sum test-file.bin
# Output: a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456  test-file.bin

# Upload su S3 (single PUT automatico per < 5 GB)
aws s3 cp test-file.bin s3://mia-bucket-test/test-file.bin

# Verifica ETag restituito
aws s3api head-object --bucket mia-bucket-test --key test-file.bin --query 'ETag' --output text
# Output: "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"

# CONFRONTA: sha256sum locale == ETag S3 (senza virgolette)
```

### Step 2: Download e Verifica Integrità
```bash
# Scarica file
aws s3 cp s3://mia-bucket-test/test-file.bin downloaded-file.bin

# Verifica integrità
sha256sum downloaded-file.bin
# Deve matchare hash originale E S3 ETag

# Script verifica automatica
#!/bin/bash
# verify_s3_integrity.sh
BUCKET=$1
KEY=$2
LOCAL_FILE=$3

ETAG=$(aws s3api head-object --bucket "$BUCKET" --key "$KEY" --query 'ETag' --output text | tr -d '"')
LOCAL_HASH=$(sha256sum "$LOCAL_FILE" | cut -d' ' -f1)

if [[ "$ETAG" == "$LOCAL_HASH" ]]; then
    echo "✅ INTEGRITÀ VERIFICATA: $LOCAL_FILE"
    exit 0
else
    echo "❌ INTEGRITÀ COMPROMESSA!"
    echo "  S3 ETag:   $ETAG"
    echo "  Local SHA: $LOCAL_HASH"
    exit 1
fi

# Uso: ./verify_s3_integrity.sh mia-bucket-test test-file.bin downloaded-file.bin
```

### Step 3: Python Script per Verifica Batch (CI/CD)
```python
#!/usr/bin/env python3
"""
verify_s3_integrity_batch.py
Verifica integrità multipli file S3 vs locale.
Uso: python3 verify_s3_integrity_batch.py --bucket my-bucket --prefix data/ --local-dir ./downloads
"""

import argparse
import hashlib
import boto3
import os
import sys
from concurrent.futures import ThreadPoolExecutor, as_completed
from pathlib import Path

s3 = boto3.client('s3')

def sha256_file(filepath: Path) -> str:
    """Calcola SHA-256 in streaming (memoria costante)"""
    h = hashlib.sha256()
    with open(filepath, 'rb') as f:
        for chunk in iter(lambda: f.read(8192), b''):
            h.update(chunk)
    return h.hexdigest()

def get_s3_etag(bucket: str, key: str) -> str:
    """Recupera ETag da S3 (rimuove virgolette)"""
    resp = s3.head_object(Bucket=bucket, Key=key)
    return resp['ETag'].strip('"')

def is_multipart_etag(etag: str) -> bool:
    """Verifica se ETag indica multipart upload (contiene -N finale)"""
    return '-' in etag and etag.split('-')[-1].isdigit()

def verify_file(bucket: str, key: str, local_path: Path) -> tuple[str, bool, str]:
    """Verifica singolo file. Ritorna (key, success, message)"""
    try:
        etag = get_s3_etag(bucket, key)
        
        if is_multipart_etag(etag):
            return (key, False, f"MULTIPART ETag ({etag}) - skip automatico, richiede logica custom")
        
        local_hash = sha256_file(local_path)
        
        if etag.lower() == local_hash.lower():
            return (key, True, "OK")
        else:
            return (key, False, f"HASH MISMATCH: S3={etag} Local={local_hash}")
    
    except Exception as e:
        return (key, False, f"ERROR: {e}")

def main():
    parser = argparse.ArgumentParser(description='Batch S3 integrity verification')
    parser.add_argument('--bucket', required=True, help='S3 bucket name')
    parser.add_argument('--prefix', default='', help='S3 key prefix (folder)')
    parser.add_argument('--local-dir', required=True, help='Local directory with downloaded files')
    parser.add_argument('--workers', type=int, default=4, help='Parallel workers')
    args = parser.parse_args()
    
    local_dir = Path(args.local_dir)
    if not local_dir.exists():
        print(f"❌ Local dir not found: {local_dir}")
        sys.exit(1)
    
    # Lista file S3
    paginator = s3.get_paginator('list_objects_v2')
    s3_keys = []
    for page in paginator.paginate(Bucket=args.bucket, Prefix=args.prefix):
        for obj in page.get('Contents', []):
            s3_keys.append(obj['Key'])
    
    print(f"Trovati {len(s3_keys)} oggetti in s3://{args.bucket}/{args.prefix}")
    
    # Verifica parallela
    failed = 0
    multipart_skipped = 0
    
    with ThreadPoolExecutor(max_workers=args.workers) as executor:
        futures = {}
        for key in s3_keys:
            local_path = local_dir / key
            if local_path.exists():
                futures[executor.submit(verify_file, args.bucket, key, local_path)] = key
            else:
                print(f"⚠️  SKIP (non locale): {key}")
        
        for future in as_completed(futures):
            key, success, msg = future.result()
            if success:
                print(f"✅ {key}: {msg}")
            elif "MULTIPART" in msg:
                print(f"⚠️  {key}: {msg}")
                multipart_skipped += 1
            else:
                print(f"❌ {key}: {msg}")
                failed += 1
    
    print(f"\n=== RISULTATI ===")
    print(f"Totale verificati: {len(futures)}")
    print(f"Successi: {len(futures) - failed - multipart_skipped}")
    print(f"Falliti: {failed}")
    print(f"Multipart (skip): {multipart_skipped}")
    
    sys.exit(1 if failed > 0 else 0)

if __name__ == '__main__':
    main()
```

### Step 4: GitHub Actions CI/CD Integration
```yaml
# .github/workflows/s3-integrity-check.yml
name: S3 Integrity Check

on:
  schedule:
    - cron: '0 2 * * *'  # Ogni notte alle 02:00
  workflow_dispatch:  # Manual trigger

jobs:
  verify-integrity:
    runs-on: ubuntu-latest
    permissions:
      id-token: write  # Per OIDC AWS
      contents: read
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActions-S3ReadOnly
          aws-region: eu-west-1
      
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install boto3
      
      - name: Download files from S3 (sync)
        run: |
          aws s3 sync s3://mia-bucket-test/ ./downloads/ --no-progress
      
      - name: Run integrity verification
        run: |
          python3 verify_s3_integrity_batch.py \
            --bucket mia-bucket-test \
            --prefix "" \
            --local-dir ./downloads \
            --workers 8
      
      - name: Upload verification report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: integrity-report
          path: |
            verify_s3_integrity_batch.py
            downloads/
```

### Step 5: Test Multipart Upload (ETag ≠ SHA-256)
```bash
# Crea file grande (> 5 MB per forzare multipart con aws cli default)
dd if=/dev/urandom of=large-file.bin bs=1M count=100

# Upload con multipart (aws cli usa multipart automatico per > 8 MB default)
aws s3 cp large-file.bin s3://mia-bucket-test/large-file.bin

# Verifica ETag
ETAG=$(aws s3api head-object --bucket mia-bucket-test --key large-file.bin --query 'ETag' --output text)
echo "ETag: $ETAG"
# Output: "d41d8cd98f00b204e9800998ecf8427e-8"  ← CONTIENE -8 = 8 parti!

# Calcola SHA-256 locale
sha256sum large-file.bin
# Output: a1b2c3... (DIVERSO da ETag!)

# Per verificare multipart: serve ricomporre MD5 delle parti
# aws s3api list-parts --bucket mia-bucket-test --key large-file.bin --upload-id <UPLOAD_ID>
# Poi: MD5(MD5(part1) || MD5(part2) || ... || MD5(partN) || N)
```

---

## 📋 Checklist Verifica Integrità

| Fase | Azione | Comando/Script | Risultato Atteso |
|---|---|---|---|
| **1. Pre-upload** | Calcola SHA-256 locale | `sha256sum file` | Hash registrato |
| **2. Upload** | `aws s3 cp` single PUT | `aws s3 cp file s3://bucket/` | ETag = SHA-256 |
| **3. Post-upload** | Confronta ETag vs locale | `aws s3api head-object` | **MATCH** |
| **4. Download** | `aws s3 cp` download | `aws s3 cp s3://bucket/file ./` | File scaricato |
| **5. Post-download** | Verifica hash scaricato | `sha256sum ./file` | **MATCH** originale |
| **6. Periodico** | Batch verification CI/CD | GitHub Actions nightly | **Tutti PASS** |

---

## 🔧 Tool e Comandi Utili

| Tool | Comando | Scopo |
|---|---|---|
| `sha256sum` / `shasum -a 256` | `sha256sum file` | Hash locale veloce (Coreutils) |
| `openssl dgst` | `openssl dgst -sha256 file` | Hash con OpenSSL (portabile) |
| `aws s3api head-object` | `aws s3api head-object --bucket b --key k` | Recupera metadati + ETag |
| `aws s3 cp` | `aws s3 cp s3://b/k ./file` | Download/upload |
| `aws s3 sync` | `aws s3 sync s3://b/ ./dir` | Sync ricorsivo |
| `boto3` (Python) | `s3.head_object()` | SDK programmatico |
| `jq` | `aws s3api ... | jq -r .ETag` | Parsing JSON CLI |

---

## 📚 Riferimenti

- **AWS S3 ETag Documentation**: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html#object-entity-tag>
- **AWS S3 Multipart Upload**: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html>
- **S3 Checksums (nuovo 2023)**: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html> — Algoritmi: CRC32, CRC32C, SHA-1, SHA-256
- **NIST FIPS 180-4** (SHA-2): <https://csrc.nist.gov/publications/detail/fips/180/4/final>
- **Lab AWS 04 Originale**: `Amazon Web Services (AWS)/2026-10-15-lab04-s3-storage.md` → [[../aws/2026-10-15-lab04-s3-storage]]
- **Collegamenti repo**: [[03-introduzione-crittografia]] (hash properties), [[07-certificati-hashing]] (SHA-256, collisioni), [[approfondimenti/entropy-compression-demo]] (entropia file)

---

> **Navigazione**: [[_MOC]] ← [[lab/cifratura-file-enc]] | Laboratorio Hash Integrità | [[01-cybersecurity-fondamenti]] →