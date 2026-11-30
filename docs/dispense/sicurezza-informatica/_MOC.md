---
title: "Sicurezza Informatica — MOC"
subject: "Sicurezza Informatica"
tags: [sicurezza, cybersecurity, crittografia, ITS, dispense]
created: 2026-11-30
updated: 2026-11-30
status: "in progress"
source_folder: "Sicurezza_informatica/"
source_docs: "docs/sicurezza-informatica/2026-03-sicurezza-informatica.md"
---

# 🛡️ Sicurezza Informatica — Map of Content (MOC)

> **Indice navigazione rapida** — Usa i wikilinks `[[...]]` per saltare tra moduli. Ogni modulo ha la struttura: **Abstract → Teoria → Laboratorio/Esempi → Domande di richiamo → Riferimenti**.

---

## 📚 Moduli Principali

| N. | Modulo | File | Argomenti Chiave | Stato |
|---|---|---|---|---|
| 01 | [[01-cybersecurity-fondamenti]] | `01-cybersecurity-fondamenti.md` | CIA triad, threat modeling, risk assessment, security frameworks | ✅ |
| 02 | [[02-password-management]] | `02-password-management.md` | Entropia, hash (bcrypt/Argon2), salting, MFA, password manager | ✅ |
| 03 | [[03-introduzione-crittografia]] | `03-introduzione-crittografia.md` | Simmetrica vs asimmetrica, modalità operative, integrità, autenticità | ✅ |
| 04 | [[04-crittografia-des-aes]] | `04-crittografia-des-aes.md` | Feistel, DES, 3DES, AES (Rijndael), key expansion, modalità GCM/CCM | ✅ |
| 05 | [[05-diffie-hellman-key-exchange]] | `05-diffie-hellman-key-exchange.md` | DH-Merkle, logaritmo discreto, ECDH, forward secrecy, man-in-the-middle | ✅ |
| 06 | [[06-rsa-crittografia-pubblica]] | `06-rsa-crittografia-pubblica.md` | Fattorizzazione, OAEP, firma digitale, PKCS#1, attacchi a canale laterale | ✅ |
| 07 | [[07-certificati-hashing]] | `07-certificati-hashing.md` | X.509, PKI, catena di fiducia, SHA-2/3, collisioni, certificati TLS | ✅ |

---

## 📂 Materiale Aggiuntivo (Approfondimenti)

| Argomento | File | Descrizione |
|---|---|---|
| [[approfondimenti/aritmetica-modulare]] | `approfondimenti/aritmetica-modulare.md` | Base matematica per RSA, DH, ECC (*da verificare*) |
| [[approfondimenti/feistel-aes-key-expansion]] | `approfondimenti/feistel-aes-key-expansion.md` | Struttura Feistel e key schedule AES dettagliato |
| [[approfondimenti/shattered-sha1-collision]] | `approfondimenti/shattered-sha1-collision.md` | Attacco collisione SHA-1 (Google CWI, 2017) |
| [[approfondimenti/entropy-compression-demo]] | `approfondimenti/entropy-compression-demo.md` | Script Python per analisi entropia/compressione |
| [[approfondimenti/arte-inganno]] | `approfondimenti/arte-inganno.md` | Social engineering, phishing, pretexting (*da verificare*) |
| [[approfondimenti/rsa-paper]] | `approfondimenti/rsa-paper.md` | Paper originale Rivest-Shamir-Adleman (1978) |

---

## 🧪 Laboratori Pratici / Esercizi

| Laboratorio | File | Descrizione |
|---|---|---|
| [[lab/cifratura-file-enc]] | `lab/cifratura-file-enc.md` | Analisi file `.enc` in `Fondamenti-Di-CyberSecurity/` — metodo **da verificare** |
| [[lab/hash-verifica-integrita]] | `lab/hash-verifica-integrita.md` | Verifica integrità con SHA-256 (collegamento AWS S3 Lab 04) |

---

## 🔗 Collegamenti Trasversali

- **AWS Labs**: TLS/HTTPS nei lab AWS ([[../aws/2026-10-06-lab01-networking]]), hash SHA-256 per verifica file S3 ([[../aws/2026-10-15-lab04-s3-storage]])
- **Omnia System**: ModSecurity/CRS (WAF) + Wazuh (SIEM) → defense in depth [[../omnia-system/2026-11-omnia-system-architettura]]
- **Sage RAG**: ADC (Application Default Credentials) vs API key — gestione segreti [[../gcp/2026-11-03-sage-rag-gcp-demo]]
- **Linux Server**: Permessi, utenti, sudo, hardening [[../linux-server/2026-03-linux-server]]
- **Fondamenti di Reti**: Subnetting, firewall, VPN [[../fondamenti-reti/2026-02-09-subnetting-e-packet-tracer]]

---

## 📋 Tracker Stato Moduli

- [x] 01 - Cybersecurity Fondamenti
- [x] 02 - Password Management
- [x] 03 - Introduzione alla Crittografia
- [x] 04 - Crittografia DES e AES
- [x] 05 - Diffie-Hellman-Merkle Key Exchange
- [x] 06 - RSA Crittografia a Chiave Pubblica
- [x] 07 - Certificati Digitali e Hashing
- [ ] Approfondimenti (6 file)
- [ ] Laboratori pratici (2 file)
- [ ] Revisione incrociata wikilinks
- [ ] Aggiunta tag Obsidian coerenti

---

> **Nota**: I moduli sono basati sui 7 PDF ufficiali in `Sicurezza_informatica/` + cartelle `Approfondimenti e bibliografia/` e `Fondamenti-Di-CyberSecurity/`. Dati non confermati dai sorgenti segnati con `*da verificare*`.