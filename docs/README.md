# Documentazione per materia e lezione

Un file `.md` per lezione, ordinato per data. Ogni file indica cartella dei sorgenti, obiettivo, come è stato risolto, concetti da ricordare e (per i lab cloud) domande di richiamo.

**Livelli di affidabilità:** i documenti di AWS, Azure/Terraform, Virtualizzazione e Sage sono scritti leggendo i file della repo; quelli di Python, C# e C usano tracce e funzioni *estratte dal codice*; quelli delle materie con sole slide/PDF si basano su titoli dei file e date dei commit (indicati come tali). Quando un dato non è deducibile dalla repo è segnato *da verificare*.

Cronologia: [CHANGELOG.md](CHANGELOG.md)


## ☁️ Amazon Web Services

- [2026-10-06-lab01-networking](aws/2026-10-06-lab01-networking.md) — Lab 01 — Networking di base (06/10/2026)
- [2026-10-09-lab02-wifi-vpn](aws/2026-10-09-lab02-wifi-vpn.md) — Lab 02 — Wi-Fi e VPN (09/10/2026)
- [2026-10-14-lab03-protocolli-http-tcp](aws/2026-10-14-lab03-protocolli-http-tcp.md) — Lab 03 — Protocolli: HTTP, TCP e DNS in locale (14/10/2026)
- [2026-10-15-lab04-s3-storage](aws/2026-10-15-lab04-s3-storage.md) — Lab 04 — Cloud storage con Amazon S3 (15/10/2026)
- [2026-10-22-lab05-servizi-cloud](aws/2026-10-22-lab05-servizi-cloud.md) — Lab 05 — Classificare e scegliere servizi cloud (22/10/2026)
- [2026-10-29-lab06-container-to-aws](aws/2026-10-29-lab06-container-to-aws.md) — Lab 06 — Dal container al sito su AWS (29/10/2026)
- [2026-11-02-lab07-docker-k3s-officina-ticket](aws/2026-11-02-lab07-docker-k3s-officina-ticket.md) — Lab 07 — Docker, volumi e K3s su EC2: "Officina Ticket" (02/11/2026)

## 🟦 Google Cloud

- [2026-11-03-sage-rag-gcp-demo](gcp/2026-11-03-sage-rag-gcp-demo.md) — Progetto Sage — RAG su Google Cloud (gcp-demo-sage)
- [2026-11-03-sage-rag-architettura](gcp/2026-11-03-sage-rag-architettura.md) — Architettura dettagliata, flusso RAG, Terraform, deploy, test (dal codice sorgente)

## 🔷 Microsoft Azure

- [2026-07-02-terraform-resource-group](azure/2026-07-02-terraform-resource-group.md) — Terraform su Azure — primo Resource Group (02/07/2026)
- [lezioni-slide](azure/lezioni-slide.md) — Microsoft Azure — indice delle lezioni (slide)

## 🛡️ Project Work — Omnia System

- [2026-11-omnia-system-submodule](omnia-system/2026-11-omnia-system-submodule.md) — Project Work — Omnia System (submodule Git)
- [2026-11-omnia-system-architettura](omnia-system/2026-11-omnia-system-architettura.md) — Architettura di rete, componenti IaaS, flusso dati, guida deploy (dal submodule)
- [2026-11-omnia-system-documentazione-tecnica](omnia-system/2026-11-omnia-system-documentazione-tecnica.md) — Documentazione tecnica Cloud DevSecOps: sicurezza, mitigazione, Checkov, Wazuh rules (dal submodule)
- [2026-11-omnia-system-results-cli](omnia-system/2026-11-omnia-system-results-cli.txt) — Output validazione CLI e test collaudo (dal submodule)

## 🖥️ Sistemi di Virtualizzazione

- [2026-07-09-nginx-load-balancer](virtualizzazione/2026-07-09-nginx-load-balancer.md) — Docker Compose — Nginx come reverse proxy e load balancer (09/07/2026)
- [2026-07-09-postgres-persistenza](virtualizzazione/2026-07-09-postgres-persistenza.md) — Docker Compose — PostgreSQL e persistenza (09/07/2026)

## 🐍 Python

- [2026-09-10-primo-script](python/2026-09-10-primo-script.md) — Python — primo script (10/09/2026)
- [2026-09-14-selezione-iterazione](python/2026-09-14-selezione-iterazione.md) — Python — selezione e iterazione (14–15/09/2026)
- [2026-09-21-riordino-selezione-iterazione](python/2026-09-21-riordino-selezione-iterazione.md) — Python — riordino esercizi di selezione e iterazione (21/09/2026)
- [2026-09-22-funzioni-liste-stringhe](python/2026-09-22-funzioni-liste-stringhe.md) — Python — funzioni, liste e stringhe (22/09/2026)
- [2026-09-30-tuple](python/2026-09-30-tuple.md) — Python — tuple (30/09/2026)
- [2026-10-06-dizionari](python/2026-10-06-dizionari.md) — Python — dizionari (06/10/2026)
- [2026-10-18-polimorfismo-moduli](python/2026-10-18-polimorfismo-moduli.md) — Python — polimorfismo, operator overloading e moduli (18/10/2026)
- [2026-10-19-classi-ereditarieta-file](python/2026-10-19-classi-ereditarieta-file.md) — Python — classi, ereditarietà e file (19/10/2026)
- [2026-10-22-echoes-of-the-crypt](python/2026-10-22-echoes-of-the-crypt.md) — Python — progetto "Echoes of the Crypt" (22–23/10/2026)
- [2026-11-30-echoes-of-the-crypt-v1.5-exam](python/2026-11-30-echoes-of-the-crypt-v1.5-exam.md) — Echoes of the Crypt v1.5 — consegna esame: 4 personaggi, 15 oggetti, 6 sinergie, negozio, seed, profili, SQLite v4, audio/grafica generati, 62 test, PyInstaller (30/11/2026)
- [2026-11-30-echoes-of-the-crypt-mermaid-presentation](python/echoes-of-the-crypt-mermaid-presentation.md) — **Diagrammi Mermaid per presentazione**: architettura moduli, state machine, classi Entita/Giocatore/Nemico, spiegazione self/self._/self.__, @property/@classmethod, pattern (Factory, Template Method, Strategy, Repository), generazione dungeon BFS, schema SQLite v4 ER, audio sintesi, grafica sprite, sinergie oggetti, 62 test structure, 8 risposte pronte domande esame, sequence diagram avvio (30/11/2026)
- [2026-10-27-modulo-os](python/2026-10-27-modulo-os.md) — Python — il modulo `os` (27/10/2026)

## ⚡ C#

- [2026-03-16-csharp](csharp/2026-03-16-csharp.md) — C# — lezione del 16/03/2026 (sintassi, I/O, tipi primitivi)
- [2026-03-25-csharp](csharp/2026-03-25-csharp.md) — C# — lezione del 25/03/2026
- [2026-03-30-csharp](csharp/2026-03-30-csharp.md) — C# — lezione del 30/03/2026
- [2026-04-07-csharp](csharp/2026-04-07-csharp.md) — C# — lezione del 07/04/2026 (ClasseEmail, ClasseProdotto)
- [2026-04-07-csharp-email-prodotto](csharp/2026-04-07-csharp-email-prodotto.md) — Validazione nei setter, enum, object initializer, DateTime? (dal codice)
- [2026-04-08-csharp](csharp/2026-04-08-csharp.md) — C# — lezione del 08/04/2026 (Auto, HardDisk, Persona, Libro/Autore/Editore, Rubrica)
- [2026-04-08-csharp-classi-composte](csharp/2026-04-08-csharp-classi-composte.md) — Classi composte, enum, costruttori multipli, composizione vs ereditarietà (dal codice)
- [2026-04-27-csharp](csharp/2026-04-27-csharp.md) — C# — lezione del 27/04/2026
- [2026-04-27-csharp-tessera-sanitaria](csharp/2026-04-27-csharp-tessera-sanitaria.md) — TesseraSanitaria: enum, DateOnly, required, validazione, IsInScadenza (dal codice)
- [2026-04-30-csharp](csharp/2026-04-30-csharp.md) — C# — lezione del 30/04/2026
- [2026-04-30-csharp-oop-solidi](csharp/2026-04-30-csharp-oop-solidi.md) — OOP: classi astratte, ereditarietà, polimorfismo, template method (EsercizioSolidi, dal codice)

## 💻 Fondamenti di Programmazione (C)

- [2026-01-27-esercizi-c](fondamenti-programmazione-c/2026-01-27-esercizi-c.md) — Fondamenti di Programmazione (C) — 27-01-2026
- [2026-01-28-esercizi-c](fondamenti-programmazione-c/2026-01-28-esercizi-c.md) — Fondamenti di Programmazione (C) — 28-01
- [2026-02-18-esercizi-c](fondamenti-programmazione-c/2026-02-18-esercizi-c.md) — Fondamenti di Programmazione (C) — 18-02
- [2026-02-24-esercizi-c](fondamenti-programmazione-c/2026-02-24-esercizi-c.md) — Fondamenti di Programmazione (C) — 24-02
- [2026-02-27-esercizi-c](fondamenti-programmazione-c/2026-02-27-esercizi-c.md) — Fondamenti di Programmazione (C) — 27-02-2026
- [2026-03-06-esercizi-c](fondamenti-programmazione-c/2026-03-06-esercizi-c.md) — Fondamenti di Programmazione (C) — 06-03-2026
- [2026-03-11-esercizi-c](fondamenti-programmazione-c/2026-03-11-esercizi-c.md) — Fondamenti di Programmazione (C) — 11-03-2026
- [2026-03-18-esercizi-c](fondamenti-programmazione-c/2026-03-18-esercizi-c.md) — Fondamenti di Programmazione (C) — 18-03-2026
- [2026-03-29-esercizi-c](fondamenti-programmazione-c/2026-03-29-esercizi-c.md) — Fondamenti di Programmazione (C) — 29-03
- [2026-03-31-esercizi-c](fondamenti-programmazione-c/2026-03-31-esercizi-c.md) — Fondamenti di Programmazione (C) — 31-03
- [guide-didattiche](fondamenti-programmazione-c/guide-didattiche.md) — Fondamenti di Programmazione (C) — guide didattiche

## 🌐 Fondamenti di Reti

- [2026-02-09-subnetting-e-packet-tracer](fondamenti-reti/2026-02-09-subnetting-e-packet-tracer.md) — Fondamenti di Reti — subnetting e Packet Tracer

## 🐧 Linux Server

- [2026-03-linux-server](linux-server/2026-03-linux-server.md) — Linux Server — dispense

## 🛡️ Sicurezza informatica

- [2026-03-sicurezza-informatica](sicurezza-informatica/2026-03-sicurezza-informatica.md) — Sicurezza informatica (dispense originali PDF + riassunto)

### 📚 Dispense Sicurezza Informatica (da 7 PDF corso + approfondimenti, 30/11/2026)
- [_MOC](dispense/sicurezza-informatica/_MOC.md) — **Map of Content**: indice navigazione completa (7 moduli + 6 approfondimenti + 2 lab)
- [01-cybersecurity-fondamenti](dispense/sicurezza-informatica/01-cybersecurity-fondamenti.md) — Modulo 01: CIA triad, threat modeling (STRIDE/PASTA/ATT&CK), risk assessment, framework (NIST CSF, ISO 27001, CIS Controls)
- [02-password-management](dispense/sicurezza-informatica/02-password-management.md) — Modulo 02: Entropia, hashing lento (Argon2id, bcrypt, PBKDF2), salting, pepper, MFA (FIDO2/TOTP), password manager
- [03-introduzione-crittografia](dispense/sicurezza-informatica/03-introduzione-crittografia.md) — Modulo 03: Simmetrica vs asimmetrica, modalità operative (ECB/CBC/CTR/GCM/CCM), AEAD, integrità/autenticità
- [04-crittografia-des-aes](dispense/sicurezza-informatica/04-crittografia-des-aes.md) — Modulo 04: Feistel (DES/3DES), SPN (AES/Rijndael), S-Box, MixColumns, key expansion, GCM/CCM
- [05-diffie-hellman-key-exchange](dispense/sicurezza-informatica/05-diffie-hellman-key-exchange.md) — Modulo 05: DH classico, ECDH (X25519/P-256), forward secrecy (DHE/ECDHE), MitM, TLS 1.3
- [06-rsa-crittografia-pubblica](dispense/sicurezza-informatica/06-rsa-crittografia-pubblica.md) — Modulo 06: Fattorizzazione, OAEP/PSS padding, CRT, Bleichenbacher, side-channel, PQC migration
- [07-certificati-hashing](dispense/sicurezza-informatica/07-certificati-hashing.md) — Modulo 07: X.509 v3, PKI, catena fiducia, CRL/OCSP/CT, SHA-2/3, SHAttered, TLS certs

#### 📂 Approfondimenti
- [aritmetica-modulare](dispense/sicurezza-informatica/approfondimenti/aritmetica-modulare.md) — Base matematica: congruenze, inverso modulare, CRT, Eulero/Fermat, gruppi ciclici, campi finiti, DLP
- [feistel-aes-key-expansion](dispense/sicurezza-informatica/approfondimenti/feistel-aes-key-expansion.md) — Feistel vs SPN, AES key schedule dettagliato (128/192/256), RotWord/SubWord/Rcon, vettori test NIST
- [shattered-sha1-collision](dispense/sicurezza-informatica/approfondimenti/shattered-sha1-collision.md) — SHAttered 2017: collisione identica-prefisso SHA-1 (2^63), impatto Git/cert/TLS, lezioni PQC
- [entropy-compression-demo](dispense/sicurezza-informatica/approfondimenti/entropy-compression-demo.md) — Script Python analisi entropia Shannon + compressione (rileva cifrato/packed/malware)
- [rsa-paper](dispense/sicurezza-informatica/approfondimenti/rsa-paper.md) — Paper originale Rivest-Shamir-Adleman 1978 (CACM), confronto 1978 vs 2026
- [arte-inganno](dispense/sicurezza-informatica/approfondimenti/arte-inganno.md) — Social engineering: phishing/spear/whaling/vishing/smishing/pretexting/baiting, BEC, difesa a strati

#### 🧪 Laboratori
- [cifratura-file-enc](dispense/sicurezza-informatica/lab/cifratura-file-enc.md) — Analisi 3 file `.enc` (48 byte) vs `messaggio.txt` (30 byte): identifica AES-CBC + PKCS#7, IV, chiave
- [hash-verifica-integrita](dispense/sicurezza-informatica/lab/hash-verifica-integrita.md) — Verifica integrità: SHA-256/BLAKE3/HMAC, AWS S3 checksum, Git SHA-256 migration, CI/CD

## 🌐 RESTful API

- [2026-03-restful-api](restful-api/2026-03-restful-api.md) — RESTful API con Node.js (panoramica V1 + V2)
- [2026-04-30-restful-api-libreria-online-v2](restful-api/2026-04-30-restful-api-libreria-online-v2.md) — libreriaOnlineV2: Express 5 + SQLite, CRUD completo, architettura a livelli (dal codice)

## 🗄️ Basi Dati

- [2026-03-basi-dati](basi-dati/2026-03-basi-dati.md) — Fondamenti di Basi Dati

## 🔀 Version Control

- [2026-02-19-workflow-e-primo-push](version-control/2026-02-19-workflow-e-primo-push.md) — Version Control — workflow e primo push

## 📚 Altre materie

- [indice-altre-materie](altre-materie/indice-altre-materie.md) — Altre materie (solo materiale, nessun esercizio verificabile)


## Manutenzione della repo
Osservazioni emerse leggendo `log.txt` e `struttura.txt`:

| Tema | Osservazione | Azione suggerita |
|---|---|---|
| `terraformstate.tfstate` | non più tracciato dal 04/11/2026, ma presente nella cronologia | verificare i contenuti; se sensibili, riscrivere la storia |
| ID account AWS | in `cosegna06.md` nell'URI ECR | sostituire con `<ACCOUNT_ID>` |
| Credenziali di lab | `admin/admin` e porta 5432 in `postgres-main` | accettabile in locale; usare `.env` non versionato altrove |
| Artefatti (risolto) | `node_modules/`, `build/`+`dist/` del gioco, `*.bak`, `.pyc` non più tracciati dal 04/11/2026 | restano nella cronologia; copia dei `.bak` fuori da Git (cloud personale o disco esterno) |
| Documenti personali | curriculum, certificato di frequenza, borsa di studio | repo privato |
| Nomi cartelle (risolto) | `Microsoft Azure` unita a `Microsoft_Azure` il 13/11/2026 | restano con spazi `Amazon Web Services (AWS)` e `Sistemi di Virtualizzazione` |
| Cartella `Selezione/` Python (risolto) | `es4_selezione_triangolo_erone.py` spostato in `Selezione/` il 13/11/2026 | — |
| Nomi file | alcuni nomi non adatti a una repo pubblica (es. in `28-01/`) | rinominare |
| `.env` di Sage | non più tracciato dal 04/11/2026 (conteneva solo configurazione, nessuna chiave) | tenere un `.env.example` |
| Submodule | `modulo-omnia-system` non è incluso negli ZIP di GitHub e punta a un commit precedente all'ultimo `main` | `git clone --recurse-submodules`; aggiornare con `git submodule update --remote modulo-omnia-system` |
| Workflow CI (risolto) | `c-cpp.yml` eseguiva `./configure` e `make`, che nella repo non esistono | sostituito da un controllo di sintassi su tutti i file `.c` |
| Conflitto di merge (risolto) | `Fondamenti_di_programmazione/06-03-2026/Esercizio_1.c` conteneva i marcatori `<<<<<<<` | risolto tenendo la versione `HEAD` |
| Lab 07 | `consegna07.md` vuoto (0 byte) | compilarlo o rimuoverlo |
