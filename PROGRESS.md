# PROGRESS — Percorso Cloud Specialist

## Stato attuale

- Argomento in corso: Creazione dispense complete Obsidian per tutte le 23 materie (7 completate, 16 da fare)
- Ultima sessione: 30 Novembre 2026
- Prossimo passo: Avviare dispensa **Linux Server** (6 PDF) o **Fondamenti di Reti**

## Competenze

| Argomento | Stato | Evidenza |
|---|---|---|
| Linux | ✅ Consolidato | Scripting, systemd, troubleshooting, server Minecraft (Pop!_OS) |
| Networking | ✅ Consolidato | Subnetting, VPC AWS/Azure, VPN, HTTP/TCP, Nginx LB |
| Cloud fundamentals | ✅ Consolidato | AWS (7 lab), Azure (Terraform), GCP (Sage RAG) |
| AWS | ✅ Lab 1-7 completati | VPC, EC2, S3, ECR/ECS, K3s, IAM, CloudWatch |
| Azure | ✅ Consolidato | Terraform `azurerm`, RG, VNet, VM, NSG, ModSecurity, Wazuh |
| Docker | ✅ Consolidato | Dockerfile, volumi, rootless, multi-stage, .dockerignore, K3s |
| Kubernetes | 🟡 Base (K3s) | Deployment, PVC, ConfigMap, probes, NodePort, containerd import |
| Terraform | ✅ Consolidato | `for_each`, output, backend remoto, Checkov, moduli |
| Git e CI/CD | ✅ Consolidato | Submodule, Conventional Commits, GitHub Actions (plan/apply/deploy) |
| Sicurezza | ✅ Consolidato | Defense in depth, Red/Blue Team, ModSecurity CRS, Wazuh, OWASP |
| Scripting (Bash/Python) | ✅ Consolidato | Automazione, OOP, pygame, SQLite, test, PyInstaller |
| C# / .NET | ✅ Consolidato | OOP, generics, LINQ, async, EF Core, DI, Web API |
| RAG / AI su Cloud | 🟡 In corso | Vertex AI, Firestore Vector Search, Cloud Run, BigQuery |

## Registro delle sessioni

### Sessione 1 — Setup iniziale e mapping risorse (28/10/2026)

- **Argomento affrontato**: Configurazione del Project Tutor e mappatura della repository di riferimento.
- **Concetti compresi**: Definizione del flusso di lavoro didattico, gestione dei file di memoria/progresso e integrazione della repo GitHub `ohTara/Materie_ITS`.
- **Dubbi ancora aperti**: Nessuno sul setup.
- **Esercizi svolti e relativo esito**: Setup dell'ambiente riuscito.
- **Prossima attività**: Selezione e svolgimento del primo argomento/laboratorio pratico.

### Sessione 2 — Laboratori AWS 01–07 (06/10 – 02/11/2026)

- **Argomento affrontato**: 7 laboratori progressivi AWS (Networking → K3s).
- **Concetti compresi**: VPC/Subnet/IGW/NAT, Security Group, EC2 user-data, S3 versioning, ECR/ECS Fargate, Docker su EC2, K3s single-node con PVC e probes.
- **Dubbi ancora aperti**: Differenza ECS vs EKS in produzione; costi NAT Gateway.
- **Esercizi svolti**: Tutti e 7 i lab con evidenze (screenshot, comandi, cleanup).
- **Prossima attività**: Project Work Omnia System (Azure DevSecOps).

### Sessione 3 — Project Work Omnia System (Novembre 2026)

- **Argomento affrontato**: Infrastructure as Code per lab "Costruisci, Attacca, Difendi" su Azure.
- **Concetti compresi**: Terraform `for_each` per VM, Ansible roles (common/target/waf/siem), ModSecurity + OWASP CRS come reverse proxy, Wazuh single-node SIEM, Checkov shift-left, GitHub Actions CI.
- **Dubbi ancora aperti**: Inoltro log WAF/Juice Shop → Wazuh agent non ancora automatizzato; submodule puntatore da aggiornare.
- **Esercizi svolti**: Deploy completo infrastruttura, test SQL injection → 403, validazione rete.
- **Prossima attività**: Dispense Obsidian materie rimanenti.

### Sessione 4 — Progetto Sage RAG su GCP (03/11/2026)

- **Argomento affrontato**: Architettura e template RAG serverless su Google Cloud.
- **Concetti compresi**: FastAPI su Cloud Run, Vertex AI embedding (text-embedding-004) + Gemini, Firestore `find_nearest` (768 dim), BigQuery logging sincrono, ADC (no API key), Terraform `devops/cloud/`, uv per dipendenze.
- **Dubbi ancora aperti**: Quota Vertex AI embedding iniziale (429); ingestion documenti da fare; deploy end-to-end da completare.
- **Esercizi svolti**: Repo template pronta, architettura documentata, prerequisiti definiti.
- **Prossima attività**: Creare progetto GCP, `terraform apply`, `ingest_documents.py`, deploy Cloud Run.

### Sessione 5 — Echoes of the Crypt (Ottobre 2026)

- **Argomento affrontato**: Dungeon crawler roguelike in Python per esame Programmazione.
- **Concetti compresi**: `pygame-ce` (grafica/audio procedurali), generazione dungeon random walk, 4 personaggi con sblocchi/maestrie, 15 oggetti + 6 sinergie, 5 nemici + boss 3 fasi, SQLite profili/storico/checkpoint, seed condivisibili, Compendio, 53 test headless.
- **Dubbi ancora aperti**: Build PyInstaller da rigenerare (zip in repo obsoleto); bilanciamento difficoltà piano 3.
- **Esercizi svolti**: Codice completo, test passanti, README documentato, `avvia.bat` + `run.sh`.
- **Prossima attività**: Rigenerare `EchoesOfTheCrypt.zip` con `crea_eseguibile.bat`.

### Sessione 6 — Dispense Obsidian (16/11/2026)

- **Argomento affrontato**: Creazione dispense Markdown complete per 5 materie + indice generale.
- **Concetti compresi**: Template coerente (YAML frontmatter, navigazione MOC↔moduli, abstract→teoria→lab→domande→riferimenti), wikilinks Obsidian, callouts, code block syntax highlighting, `*da verificato*` per dati non confermati.
- **Materie completate** (62 file `.md`):
  - Indice Generale (MOC)
  - Fondamenti_di_Programmazione_C (12 moduli)
  - Fondamenti_di_Base_Dati (11 moduli)
  - CSharp_Programmazione_Oggetti (17 moduli)
  - AWS Cloud Specialist (8 moduli)
  - RESTful_API_Progettazione (13 moduli)
- **Prossima attività**: **Sicurezza_informatica** (7 PDF + approfondimenti crittografia/RSA/AES/DH/certificati/OWASP).

### Sessione 7 — Pulizia repo e aggiornamento documentazione (30/11/2026)

- **Argomento affrontato**: Rimozione file privati `$HOME/.claude` finiti in repo per errore; inizializzazione submodule Omnia System; aggiornamento MEMORY.md, PROGRESS.md, docs.
- **Azioni eseguite**: `git rm -r --cached '$HOME'`, aggiunta `$HOME/.claude/` a `.gitignore`, commit `fix: rimuove file privati`, `git submodule update --init modulo-omnia-system`, lettura docs submodule, aggiornamento file memoria/progresso.
- **Prossima attività**: Riprendere dispense da **Sicurezza_informatica**.

### Sessione 8 — Dispense Sicurezza Informatica completa (30/11/2026)

- **Argomento affrontato**: Creazione dispense Markdown complete Obsidian per **Sicurezza Informatica** (7 moduli principali + 6 approfondimenti + 2 laboratori = 15 file).
- **Concetti compresi**: Template coerente applicato a crittografia (simmetrica/asimmetrica, DES/AES, DH/ECDH, RSA, certificati X.509), hashing (SHA-2/3, SHAttered), password management (Argon2id, MFA FIDO2), threat modeling (STRIDE/ATT&CK), social engineering. Codice Python/openssl per ogni modulo (AES-GCM, ECDH X25519, RSA-OAEP/PSS, HMAC, entropy analysis).
- **Materie completate** (15 file `.md` in `docs/dispense/sicurezza-informatica/`):
  - `_MOC.md` — Map of Content navigabile
  - `01-cybersecurity-fondamenti.md` — CIA, STRIDE/PASTA/ATT&CK, NIST CSF/ISO 27001/CIS
  - `02-password-management.md` — Entropia, Argon2id/bcrypt/PBKDF2, salt/pepper, FIDO2/TOTP
  - `03-introduzione-crittografia.md` — Simmetrica/asimmetrica, AEAD (GCM/CCM/ChaCha20-Poly1305)
  - `04-crittografia-des-aes.md` — Feistel vs SPN, AES rounds, S-Box, MixColumns, key expansion, GCM
  - `05-diffie-hellman-key-exchange.md` — DH/ECDH, forward secrecy, MitM, TLS 1.3 ECDHE
  - `06-rsa-crittografia-pubblica.md` — Fattorizzazione, OAEP/PSS, CRT, Bleichenbacher, PQC
  - `07-certificati-hashing.md` — X.509, PKI, CRL/OCSP/CT, SHA-2/3, collisioni
  - `approfondimenti/aritmetica-modulare.md` — Congruenze, CRT, Eulero/Fermat, gruppi ciclici, DLP
  - `approfondimenti/feistel-aes-key-expansion.md` — Feistel vs SPN, key schedule 128/192/256, vettori NIST
  - `approfondimenti/shattered-sha1-collision.md` — SHAttered 2017, impatto Git/cert/TLS, lezioni PQC
  - `approfondimenti/entropy-compression-demo.md` — Script entropia Shannon + compressione (malware/packed detection)
  - `approfondimenti/rsa-paper.md` — Paper originale RSA 1978, confronto 1978 vs 2026
  - `approfondimenti/arte-inganno.md` — Social engineering, phishing/BEC, difesa a strati (WebAuthn, callback)
  - `lab/cifratura-file-enc.md` — Analisi file `.enc` (AES-CBC PKCS#7, IV prepended)
  - `lab/hash-verifica-integrita.md` — SHA-256/BLAKE3/HMAC, S3 checksum, Git SHA-256, CI/CD
- **Prossima attività**: **Linux Server** (6 PDF: comandi, utenti/permessi, permessi speciali, rete, DNS, HTTP server, DevOps) o **Fondamenti di Reti**.