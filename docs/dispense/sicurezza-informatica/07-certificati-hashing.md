---
title: "07 — Certificati Digitali e Hashing: X.509, PKI, TLS, SHA-2/3"
subject: "Sicurezza Informatica"
module: "07"
tags: [sicurezza, certificati, x509, pki, tls, hashing, sha2, sha3, collisioni]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/07. Certificati digitali e hashing _v3.2.4.pdf"
parent_moc: "[[_MOC]]"
---

# 07 — Certificati Digitali e Hashing: X.509, PKI, TLS, SHA-2/3

> **Abstract** — Questo modulo copre l'infrastrutta a chiave pubblica (**PKI**): certificati **X.509**, catena di fiducia, **TLS/HTTPS**, revoca (CRL, OCSP), **Certificate Transparency**. Hashing: **SHA-2** (SHA-256/384/512), **SHA-3** (Keccak), **collisioni** (SHAttered, chosen-prefix), **HMAC**, **key derivation**. Collegamenti pratici: AWS S3 integrity, TLS labs, Omnia System WAF/Wazuh.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Analizzare un certificato **X.509 v3**: campi, estensioni (SAN, Key Usage, Extended Key Usage, Basic Constraints, AIA, CRL DP)
- Costruire e validare una **catena di fiducia** (root → intermediate → leaf)
- Configurare **TLS 1.2/1.3**: cipher suite, certificati, OCSP stapling, Certificate Transparency
- Gestire **revoca**: CRL, OCSP, OCSP Stapling, CRLite
- Scegliere funzioni **hash**: SHA-256 (default), SHA-384/512, SHA3-256, BLAKE3 — evitare MD5/SHA-1
- Comprendere attacchi **collisione** (SHAttered SHA-1, chosen-prefix) e implicazioni certificati
- Implementare **verifica integrità** file (SHA-256) — collegamento AWS S3 Lab 04

---

## 📖 Teoria

### 1. PKI — Public Key Infrastructure

| Componente | Ruolo |
|---|---|
| **CA** (Certificate Authority) | Emette certificati, firma chiavi pubbliche con propria chiave privata |
| **RA** (Registration Authority) | Verifica identità richiedenti (delegato da CA) |
| **Root CA** | Trust anchor auto-firmato, offline, chiave in HSM |
| **Intermediate CA** | Firmata da Root, emette certificati leaf (online, rotazione periodica) |
| **Leaf/End-Entity** | Certificato server/client/email/code signing (non firma altri) |
| **Repository** | Distribuzione certificati/CRL/OCSP (HTTP, LDAP) |
| **Client/Verifier** | Valida catena, verifica revoca, controlla policy (name constraints, EKU) |

> [!NOTE] **Gerarchia vs Web of Trust**
> - **PKI gerarchica (X.509)**: CA fidate centralizzate (browser/OS trust store ~100 root)
> - **Web of Trust (PGP/GPG)**: Firma reciproca utenti, path finding decentralizzato

### 2. Certificato X.509 v3 (RFC 5280)

```
Certificate ::= SEQUENCE {
  tbsCertificate       TBSCertificate,      -- To Be Signed
  signatureAlgorithm   AlgorithmIdentifier, -- es. sha256WithRSAEncryption
  signatureValue       BIT STRING           -- Firma CA su tbsCertificate
}

TBSCertificate ::= SEQUENCE {
  version         [0]  EXPLICIT Version DEFAULT v1,      -- v3 = 2
  serialNumber         CertificateSerialNumber,           -- Univoco per CA
  signature            AlgorithmIdentifier,               -- DEVE match signatureAlgorithm
  issuer               Name,                              -- DN CA emittente
  validity             Validity,                          -- notBefore, notAfter
  subject              Name,                              -- DN titolare (opzionale se SAN)
  subjectPublicKeyInfo SubjectPublicKeyInfo,              -- Algoritmo + chiave pubblica
  issuerUniqueID  [1]  IMPLICIT UniqueIdentifier OPTIONAL,
  subjectUniqueID [2]  IMPLICIT UniqueIdentifier OPTIONAL,
  extensions      [3]  EXPLICIT Extensions OPTIONAL       -- v3 only
}
```

#### Estensioni Critiche (v3)

| Estensione | OID | Critica? | Scopo |
|---|---|---|---|
| **Basic Constraints** | 2.5.29.19 | **Sì** (per CA) | `CA:TRUE/FALSE`, `pathLenConstraint` |
| **Key Usage** | 2.5.29.15 | **Sì** | `digitalSignature`, `keyEncipherment`, `keyCertSign`, `cRLSign`... |
| **Extended Key Usage** | 2.5.29.37 | No | `serverAuth` (1.3.6.1.5.5.7.3.1), `clientAuth`, `codeSigning`, `emailProtection`... |
| **Subject Alternative Name (SAN)** | 2.5.29.17 | No | **DNS names, IP, URI, email** — **obbligatorio per TLS moderno** (Chrome richiede SAN) |
| **Authority Key Identifier (AKI)** | 2.5.29.35 | No | Hash chiave pubblica CA (identifica firmatario) |
| **Subject Key Identifier (SKI)** | 2.5.29.14 | No | Hash chiave pubblica soggetto |
| **CRL Distribution Points** | 2.5.29.31 | No | URL per scaricare CRL |
| **Authority Info Access (AIA)** | 1.3.6.1.5.5.7.1.1 | No | URL certificato CA (`caIssuers`), OCSP (`ocsp`) |
| **Certificate Policies** | 2.5.29.32 | No | OID policy (es. DV, OV, EV) |
| **Name Constraints** | 2.5.29.30 | **Sì** (per CA) | Limita nomi emettibili (sottodomini, email) |

> [!IMPORTANT] **SAN vs Common Name (CN)**
> - **CN** deprecato per identificazione host (RFC 2818, 2000; deprecato Chrome 58+ 2017)
> - **SAN (dNSName)** obbligatorio: `DNS:example.com, DNS:www.example.com, IP:192.0.2.1`
> - CN ancora presente per compatibilità ma **ignorado** da browser moderni

### 3. Catena di Fiducia (Chain of Trust)

```
Root CA (auto-firmato, in Trust Store OS/Browser)
    │
    ├── firma ───► Intermediate CA 1
    │                 │
    │                 ├── firma ───► Leaf: server.example.com (serverAuth)
    │                 │
    │                 └── firma ───► Leaf: code.example.com (codeSigning)
    │
    └── firma ───► Intermediate CA 2 (cross-signed)
                      │
                      └── firma ───► Leaf: api.example.com (serverAuth)
```

#### Validazione Catena (RFC 5280 §6)
1. **Trust Anchor**: Root CA in trust store locale
2. **Verifica firma**: Ogni certificato firmato da chiave privata del padre (verifica con chiave pubblica padre)
3. **Validità temporale**: `now ∈ [notBefore, notAfter]` per tutti
4. **Basic Constraints**: Intermediates `CA:TRUE`, pathLen rispettato
5. **Key Usage**: Coerente con ruolo (es. `keyCertSign` per CA, `digitalSignature`/`keyEncipherment` per leaf TLS)
6. **Extended Key Usage**: Leaf ha `serverAuth` (TLS server) o `clientAuth` (TLS client)
7. **Name Constraints**: Rispettati lungo catena
8. **Revoca**: Nessun certificato revocato (CRL/OCSP)
9. **Policy**: Policy OID accettabili

> [!TIP] **OpenSSL Verifica Catena**
> ```bash
> openssl verify -CAfile root.ca.pem -untrusted intermediate.ca.pem leaf.pem
> # -partial_chain: accetta se qualunque certificato catena in trust store
> openssl verify -partial_chain -CAfile truststore.pem leaf.pem
> ```

### 4. Revoca Certificati

| Metodo | Funzionamento | Pro | Contro |
|---|---|---|---|
| **CRL** (Certificate Revocation List) | CA pubblica lista seriali revocate (periodica, firmata) | Semplice, cacheable | Dimensioni grandi, latenza (prossima pubblicazione) |
| **OCSP** (Online Certificate Status Protocol, RFC 6960) | Client chiede a responder: "serial X revocato?" | Tempo reale, risposta breve | Privacy (CA vede chi visita), disponibilità responder, load |
| **OCSP Stapling** (RFC 6066) | Server include risposta OCSP firmata (cacheable, es. 1h) in handshake TLS | Privacy ✅, performance ✅, disponibilità ✅ | Richiede supporto server, configurazione |
| **CRLite** (Mozilla) | Bloom filter di tutti i certificati revocati (Firefox) | Push, privacy, offline | Solo Firefox, dimensioni ~10 MB |

> [!WARNING] **Revoca nella Pratica**
> - Browser **non controllano** sempre revoca (soft-fail default per performance)
> - **OCSP Stapling** = best practice per server TLS
> - **Short-lived certificates** (Let's Encrypt 90 giorni, ACME) riducono bisogno revoca
> - **Certificate Transparency** (vedi sotto) rileva emissioni errate/malintenzionate

### 5. Certificate Transparency (CT, RFC 6962)

**Problema**: CA compromessa/errata → certificati validi per domini altrui (es. DigiNotar 2011, Symantec 2017).

**Soluzione CT**: Log pubblici, append-only, Merkle tree — tutti i certificati **devono** essere loggati.

```
CA emette cert → Invia a Log CT (es. Google Argon, Cloudflare Nimbus, DigiCert)
                    ↓
Log firma SCT (Signed Certificate Timestamp) → Ritorna a CA
                    ↓
CA include SCT in certificato (estensione) O in TLS handshake (OCSP Stapling) O in certificato leaf
                    ↓
Browser verifica: SCT valido da log trusted + certificato in log (audit)
```

| Componente | Descrizione |
|---|---|
| **Log CT** | Append-only, Merkle tree, chiave pubblica nota, auditabili |
| **SCT** (Signed Certificate Timestamp) | Prova inclusione: `timestamp, log_id, signature, version` |
| **Monitor** | Verifica log per emissioni sospette (es. `crt.sh`, `certspotter`) |
| **Auditor** | Verifica coerenza log (Merkle tree consistency proof) |

> [!NOTE] **Policy Browser**
> - **Chrome**: Richiede CT per **tutti** i certificati pubblici (da 2018)
> - **Firefox/Safari**: Richiedono CT per certificati DV/OV (EV aveva requisiti propri)
> - **Let's Encrypt**: Invia automaticamente a multiple log CT

### 6. TLS/HTTPS — Handshake e Certificati

#### TLS 1.2 (RFC 5246) — Legacy ma diffuso
```
ClientHello (cipher suites, extensions: SNI, ALPN, supported_groups, signature_algorithms)
    ►
ServerHello (cipher suite, key_share se DHE/ECDHE) + Certificate + ServerKeyExchange (se DHE/ECDHE) + CertificateRequest (opzionale mTLS) + ServerHelloDone
    ►
ClientKeyExchange (premaster secret cifrato con pubkey server se RSA, o key_share se DHE/ECDHE) + CertificateVerify (se mTLS) + ChangeCipherSpec + Finished
    ►
ChangeCipherSpec + Finished
```

#### TLS 1.3 (RFC 8446) — Moderno, Obbligatorio Forward Secrecy
```
ClientHello (key_share: X25519/P-256, supported_versions, signature_algorithms, SNI, ALPN)
    ►
ServerHello (key_share) + EncryptedExtensions + Certificate + CertificateVerify + Finished
    ►
Finished
```
- **0-RTT** opzionale (early data con PSK, no FS)
- **Cipher suite**: Solo AEAD (`TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, `TLS_AES_128_GCM_SHA256`)
- **Key exchange**: Solo `(EC)DHE` — RSA statico **rimosso**
- **Certificato**: Inviato **cifrato** (dopo `EncryptedExtensions`) — privacy

#### Cipher Suite Naming
```
TLS_AES_256_GCM_SHA384
│    │      │    │
│    │      │    └── PRF Hash (HKDF-SHA384)
│    │      └── AEAD: AES-256-GCM
│    └── Key Exchange: (implcito ECDHE)
└── Protocol: TLS 1.3
```

### 7. Hashing: SHA-2, SHA-3, BLAKE3

| Algoritmo | Output | Struttura | Velocità (SW) | Uso |
|---|---|---|---|---|
| **SHA-256** | 256 bit | Merkle-Damgård (Davies-Meyer) | Base | **Default** (TLS, certificati, Bitcoin, git) |
| **SHA-384** | 384 bit | SHA-512 troncato, IV diverse | ~SHA-512 | TLS 1.3 PRF (SHA384), certificati 384-bit |
| **SHA-512** | 512 bit | Merkle-Damgård, 64-bit word | Veloce su 64-bit | Hashing file, KDF input |
| **SHA3-256** | 256 bit | **Keccak (Sponge)** | Più lento SW | Diversificazione, resistenza side-channel |
| **SHAKE128/256** | Variabile | **XOF (Extendable Output Function)** | Keccak | KDF, PRF, randomness extraction |
| **BLAKE3** | 256 bit | **BLAKE2 + Merkle tree (parallelizzabile)** | **Più veloce SHA-2** | File hashing, checksum, KDF (non standard TLS yet) |

> [!WARNING] **DEPRECATI: MD5, SHA-1**
> - **MD5**: Collisioni banali (2004), chosen-prefix (2009) — **non usare**
> - **SHA-1**: **SHAttered** (Google/CWI 2017) — collisione pratica ($2^{63}$), chosen-prefix (2020, $2^{67}$) — **vietato in certificati** (2017), **git** in migrazione a SHA-256
> - **Certificati SHA-1**: Non trusted da browser dal 2017

### 8. Attacchi Collisione: SHAttered e Chosen-Prefix

#### SHAttered (SHA-1, 2017)
- **Identical-prefix collision**: Due PDF con **stesso prefisso** (header), **suffisso diverso**, **stesso SHA-1**
- Costo: ~$2^{63.1}$ operazioni (~110 GPU-years), ~$100k cloud
- File: `shattered-1.pdf`, `shattered-2.pdf` (stesso hash, contenuto diverso) → `Approfondimenti e bibliografia/shattered-1.pdf` → [[approfondimenti/shattered-sha1-collision]]

#### Chosen-Prefix Collision (SHA-1, 2020)
- **Prefissi scelti dall'attaccante** (es. due certificati con Subject diversi) → collisione
- Costo: ~$2^{67}$ — **certificati rogue CA** pratici (teoricamente)
- **Impatto**: Certificato legittimo → certificato attacker con stesso hash → firma CA valida per entrambi

> [!IMPORTANT] **Perché SHA-256 resiste?**
> - Output 256 bit → collisione generica $2^{128}$ (birthday), chosen-prefix $2^{128}$ (nessun attacco strutturale noto)
> - Struttura Merkle-Damgård ma compression function più forte (SHA-256 usa 64 round vs 80 SHA-1, costanti diverse, word 32-bit)

### 9. HMAC e Key Derivation (HKDF)

#### HMAC (RFC 2104) — Già visto in Modulo 03
$$ HMAC(K, m) = H((K \oplus opad) \| H((K \oplus ipad) \| m)) $$
- Usato: **JWT (HS256)**, **AWS SigV4**, **TLS 1.2 PRF**, **IPsec**, **SSH**

#### HKDF (RFC 5869) — Già visto in Modulo 03/05
```
HKDF-Extract(salt, IKM) → PRK (pseudorandom key)
HKDF-Expand(PRK, info, L) → OKM (output keying material)
```
- Usato: **TLS 1.3 key schedule**, **Signal Double Ratchet**, **age/rage encryption**, **WireGuard**

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Analisi Certificato X.509 (OpenSSL)
```bash
# Scarica certificato (es. github.com)
openssl s_client -connect github.com:443 -servername github.com </dev/null 2>/dev/null | openssl x509 -text -noout

# Campi chiave da verificare:
# - Subject: CN=github.com
# - Subject Alternative Name: DNS:github.com, DNS:www.github.com, ...
# - Issuer: CN=DigiCert TLS RSA SHA256 2020 CA1
# - Validity: Not Before / Not After
# - Public Key Algorithm: rsaEncryption (2048 bit) OPPURE id-ecPublicKey (P-256)
# - Key Usage: Digital Signature, Key Encipherment
# - Extended Key Usage: TLS Web Server Authentication, TLS Web Client Authentication
# - Basic Constraints: CA:FALSE
# - Authority Key Identifier: keyid:...
# - Subject Key Identifier: ...
# - CRL Distribution Points: URI:http://crl.digicert.com/...
# - Authority Information Access: OCSP - URI:http://ocsp.digicert.com/, CA Issuers - URI:http://cacerts.digicert.com/...
# - Certificate Transparency: Signed Certificate Timestamps (SCTs) da log noti
```

### Esercizio 2: Verifica Catena di Fiducia
```bash
# Scarica catena completa
openssl s_client -connect github.com:443 -servername github.com -showcerts </dev/null 2>/dev/null > chain.pem

# Estrai certificati (delimitati da -----BEGIN/END CERTIFICATE-----)
# Verifica catena contro trust store sistema
openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt -untrusted chain.pem leaf.pem

# Verifica parziale (utile se root non in trust store ma intermediate sì)
openssl verify -partial_chain -CAfile /etc/ssl/certs/ca-certificates.crt leaf.pem
```

### Esercizio 3: OCSP Stapling Verifica
```bash
# Richiede OCSP stapling (-status)
openssl s_client -connect github.com:443 -servername github.com -status </dev/null

# Output atteso:
# OCSP Response:
# OCSP Response Data:
#     Response Status: successful (0x0)
#     Cert Status: good
#     This Update: Nov 30 10:00:00 2026 GMT
#     Next Update: Dec  7 10:00:00 2026 GMT
# ...
# Response verify OK
```

### Esercizio 4: Certificate Transparency Log Check (crt.sh)
```bash
# Query CT log per dominio
curl -s "https://crt.sh/?q=%25.github.com&output=json" | jq '.[0] | {issuer_ca_id, issuer_name, not_before, not_after, name_value}'

# Oppure via browser: https://crt.sh/?q=github.com
```

### Esercizio 5: Verifica Integrità File (SHA-256) — Collegamento AWS S3 Lab 04
```python
import hashlib
import requests

def verify_file_integrity(url: str, expected_sha256: str) -> bool:
    """Scarica file e verifica SHA-256 (come AWS S3 ETag per oggetti non-multipart)"""
    resp = requests.get(url, stream=True, timeout=30)
    resp.raise_for_status()
    
    sha256 = hashlib.sha256()
    for chunk in resp.iter_content(chunk_size=8192):
        sha256.update(chunk)
    
    calculated = sha256.hexdigest()
    match = calculated.lower() == expected_sha256.lower()
    
    print(f"Expected: {expected_sha256}")
    print(f"Calculated: {calculated}")
    print(f"Match: {match}")
    return match

# Esempio: AWS S3 restituisce ETag = SHA-256 per oggetti < 5 GB (non multipart)
# verify_file_integrity("https://bucket.s3.region.amazonaws.com/file.zip", "a1b2c3...")
```

### Esercizio 6: Hash Collision Demo (Concettuale — SHA-1 SHAttered)
```python
# NOTA: Non calcoliamo collisione (troppo costoso), ma verifichiamo file SHAttered noti
import hashlib

# File SHAttered noti (da approfondimenti/shattered-1.pdf)
# shattered-1.pdf e shattered-2.pdf hanno stesso SHA-1 ma contenuto diverso

with open("Approfondimenti e bibliografia/shattered-1.pdf", "rb") as f:
    data1 = f.read()

# Simulazione: se avessimo shattered-2.pdf
# sha1_1 = hashlib.sha1(data1).hexdigest()
# sha1_2 = hashlib.sha1(data2).hexdigest()
# assert sha1_1 == sha1_2  # COLLISIONE!
# assert data1 != data2    # Contenuto diverso

# SHA-256: NESSUNA COLLISIONE NOTA
sha256_1 = hashlib.sha256(data1).hexdigest()
print(f"SHA-256 shattered-1: {sha256_1}")
# sha256_2 = hashlib.sha256(data2).hexdigest()
# assert sha256_1 != sha256_2
```

### Esercizio 7: TLS Cipher Suite Enum (Python)
```python
import ssl

# Elenca cipher suite supportate dal sistema
ctx = ssl.create_default_context()
print("Cipher suites TLS 1.2/1.3 supportate:")
for cipher in ctx.get_ciphers():
    print(f"  {cipher['name']:40s} TLSv{cipher['protocol']:3s} Kx={cipher['kex']:8s} Au={cipher['auth']:8s} Enc={cipher['enc']:16s} Mac={cipher['mac']}")

# Filtra solo TLS 1.3 AEAD
print("\nSolo TLS 1.3 AEAD:")
for cipher in ctx.get_ciphers():
    if 'TLSv1.3' in cipher['protocol'] and ('GCM' in cipher['enc'] or 'CHACHA' in cipher['enc']):
        print(f"  {cipher['name']}")
```

---

## ❓ Domande di Richiamo

1. **X.509**: Differenza tra `Key Usage: keyEncipherment` e `keyAgreement`. Quale per RSA? Quale per ECDHE?
2. **SAN**: Perché Chrome ignora `CN` e richiede `SAN`? Cosa succede se certificato ha solo CN?
3. **Catena**: Ordine file in `chain.pem` per `openssl verify -untrusted`? (Hint: leaf first? intermediate first?)
4. **OCSP Stapling**: Chi firma la risposta OCSP? Chi la include nel handshake? Vantaggio privacy?
5. **Certificate Transparency**: Cosa è un **SCT**? Dove può essere incluso (3 modi)?
6. **TLS 1.3**: Perché `Certificate` è **cifrato** (dopo `EncryptedExtensions`)? Cosa guadagna?
7. **SHA-1 vs SHA-256**: SHAttered = identical-prefix collision. Chosen-prefix = più potente. Perché chosen-prefix permette certificati rogue CA?
8. **Hash Length Extension**: `SHA-256(secret || message)` vulnerabile? E `HMAC-SHA-256(secret, message)`?
9. **BLAKE3**: Perché più veloce SHA-2? (Hint: parallelismo, Merkle tree, SIMD)

<details><summary>💡 Risposte</summary>

1. `keyEncipherment` = cifratura chiave (RSA key transport). `keyAgreement` = key agreement (DH/ECDH). RSA → `keyEncipherment`; ECDHE → `keyAgreement` (ma leaf TLS usa `digitalSignature` per firma parametri DH).
2. CN singolo, ambiguità (www vs non-www), no supporto IP/email. SAN: multiple identità, tipizzate (DNS, IP, URI, email). Solo CN → errore `NET::ERR_CERT_COMMON_NAME_INVALID` Chrome 58+.
3. **Leaf first**, poi intermediate(s) in ordine verso root. `openssl verify -untrusted` usa lista per costruire catena verso trust anchor.
4. **CA** firma risposta OCSP (chiave privata CA). **Server TLS** la include in `CertificateStatus` message (extension `status_request`). Privacy: client non contatta OCSP responder → CA non sa chi visita.
5. **SCT** = Signed Certificate Timestamp (prova inclusione in log CT). Modi: (1) Estensione certificato (embedded), (2) TLS extension `signed_certificate_timestamp`, (3) OCSP Stapling response.
6. In TLS 1.2 certificato in chiaro → SNI + certificato rivelano dominio a osservatori passivi. TLS 1.3 cifra tutto post-ServerHello → **Encrypted Client Hello (ECH)** futuro nasconderà anche SNI.
7. Chosen-prefix: attaccante sceglie due Subject diversi (es. `CN=legittimo.com` e `CN=attacker.com`), trova collisione → firma CA su certificato legittimo valida anche per certificato attacker.
8. `SHA-256(secret || message)` **SÌ vulnerabile** (Merkle-Damgård length extension). `HMAC-SHA-256` **NO** (doppia hash con ipad/opad spezza catena).
9. BLAKE3: **Albero di Merkle** + **SIMD** (AVX2/NEON) + **parallelismo** (chunk indipendenti) → scala su core multipli. SHA-2 sequenziale per blocco.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `07. Certificati digitali e hashing _v3.2.4.pdf`
- **RFC 5280** (X.509 v3): <https://www.rfc-editor.org/rfc/rfc5280>
- **RFC 8446** (TLS 1.3): <https://www.rfc-editor.org/rfc/rfc8446>
- **RFC 6962** (Certificate Transparency): <https://www.rfc-editor.org/rfc/rfc6962>
- **RFC 6960** (OCSP): <https://www.rfc-editor.org/rfc/rfc6960>
- **RFC 6066** (TLS Extensions - OCSP Stapling): <https://www.rfc-editor.org/rfc/rfc6066>
- **SHAttered** (Google/CWI 2017): <https://shattered.io/> → `Approfondimenti e bibliografia/shattered-1.pdf` → [[approfondimenti/shattered-sha1-collision]]
- **NIST FIPS 180-4** (SHA-2/3): <https://csrc.nist.gov/publications/detail/fips/180/4/final>
- **BLAKE3**: <https://github.com/BLAKE3-team/BLAKE3>
- **Collegamenti repo**: [[../aws/2026-10-15-lab04-s3-storage]] (S3 ETag = SHA-256), [[../omnia-system/2026-11-omnia-system-architettura]] (TLS su WAF/Juice Shop), [[03-introduzione-crittografia]] (HMAC, HKDF), [[05-diffie-hellman-key-exchange]] (TLS key exchange), [[06-rsa-crittografia-pubblica]] (RSA in certificati)

---

> **Navigazione**: [[_MOC]] ← [[06-rsa-crittografia-pubblica]] | Modulo 07 | [[approfondimenti/aritmetica-modulare]] →