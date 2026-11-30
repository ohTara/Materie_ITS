# MEMORY — Profilo di apprendimento

## Profilo

- Percorso: Cloud Specialist, ITS ICT Piemonte
- Lingua preferita: italiano
- Obiettivo: comprendere a fondo e applicare le conoscenze in autonomia

## Preferenze di apprendimento

- Spiegazioni progressive (Intuizione → Definizione → Internals → Esempio)
- Esempi pratici e laboratori basati su casi reali
- Collegamenti trasversali tra le materie
- Verifica attiva tramite domande ed esercizi guidati

## Livello attuale

- **Stato: Studio attivo** — Dispense create per 5 materie principali + Omnia System; lab AWS 1-7 completati; progetti Sage ed Echoes of the Crypt in avanzamento.

## Competenze consolidate

| Argomento | Evidenza pratica |
|---|---|
| **Linux & Bash** | Scripting, amministrazione sistema, unit systemd, troubleshooting |
| **Reti & Networking** | Subnetting, VPC, VPN, HTTP/TCP/DNS, load balancing Nginx |
| **Docker & Container** | Dockerfile, volumi, .dockerignore, multi-stage, rootless, K3s, health probe |
| **Terraform & IaC** | Resource Group Azure, VNet/VM/NSG, for_each, output, backend remoto, Checkov |
| **Ansible** | Ruoli common/target/waf/siem, inventory dinamico, template config |
| **Git & CI/CD** | Submodule, Conventional Commits, GitHub Actions (terraform, deploy, checkov) |
| **Python** | OOP, pygame-ce, SQLite, file I/O, test automatizzati, PyInstaller |
| **C#** | Sintassi, OOP, generics, LINQ, async, EF Core, DI, Web API |
| **Cloud Security** | Defense in depth: NSG → WAF (ModSecurity/CRS) → SIEM (Wazuh); Red/Blue Team |
| **GCP & RAG** | Vertex AI, Firestore Vector Search, Cloud Run, BigQuery, ADC, uv |

## Argomenti da approfondire

- Kubernetes avanzato (oltre K3s single-node: Helm, Operators, CNI)
- Azure DevOps / GitHub Actions avanzate (matrix, environments, approval gates)
- Observability completa: Prometheus, Grafana, OpenTelemetry, distributed tracing
- Sicurezza offensiva avanzata: exploitation, post-exploitation, C2
- Terraform modules & testing (terratest)
- Serverless patterns: Cloud Run, Functions, Eventarc, Pub/Sub

## Progetti e laboratori

- Repository ufficiale di riferimento: `https://github.com/ohTara/Materie_ITS` (indice lezioni in `docs/README.md`)
- **Project Work Omnia System** (`modulo-omnia-system/` submodule): lab Cloud Security & DevSecOps su Azure con Terraform, Ansible, ModSecurity + OWASP CRS, Wazuh. Repo: `https://github.com/ohTara/Project-Work---Omnia-System`
- **Sage** (`Cloud_Specialist/gcp-demo-sage/`): RAG su Google Cloud con FastAPI, Vertex AI (embedding + Gemini), Firestore Vector Search (768 dim), BigQuery logging, Terraform in `devops/cloud/`, regione `europe-west6`, uv per dipendenze. Nessuna API key (ADC).
- **Echoes of the Crypt** (`Python/Gioco_Python/echoes_of_the_crypt/`): Dungeon crawler roguelike in Python con `pygame-ce`: 4 personaggi sbloccabili, 15 oggetti + 6 sinergie, 5 nemici + boss, 3 piani generati proceduralmente, salvataggi SQLite, profili persistenti, Compendio, seed condivisibili, eseguibile PyInstaller. 53 test in `test_verifica.py`.
- **Lab AWS 01–07** (`Amazon Web Services (AWS)/`): Networking base, Wi-Fi/VPN, simulazione HTTP/TCP/DNS, S3, classificazione servizi, container → ECR/ECS, Docker + K3s su EC2 ("Officina Ticket").
- **API REST Node.js** (`RESTFul_API/`): `libreriaOnline` (file-based) e `libreriaOnlineV2` (SQLite + architettura a livelli).
- **Azure IaC** (`Microsoft_Azure/` + `modulo-omnia-system/terraform/`): Terraform `azurerm` per RG, VNet, VM, NSG, IP pubblici.

## Errori ricorrenti e concetti difficili

- **Terraform state**: `terraformstate.tfstate` finito in cronologia (rimosso 04/11/2026) — *verificare contenuti sensibili; se presenti, riscrivere history*
- **AWS Account ID** in `consegna06.md` (URI ECR) — *sostituire con `<ACCOUNT_ID>`*
- **Credenziali hardcoded** `admin/admin` e porta 5432 in `postgres-main` — *accettabile solo in locale; usare `.env` non versionato altrove*
- **Submodule out of sync**: puntatore fermo a commit precedente all'ultimo `main` — *usare `git submodule update --remote modulo-omnia-system` e commitare il nuovo puntatore*
- **Lab 07**: `consegna07.md` vuoto (0 byte) — *compilarlo o rimuoverlo*
- **Nomi cartelle con spazi**: `Amazon Web Services (AWS)`, `Sistemi di Virtualizzazione` — *funzionano ma richiedono quoting in script/bash*
- **ZIP GitHub non include submodule** — *documentare `git clone --recurse-submodules`*

## Obiettivi prossimi

- [ ] Completare dispense Obsidian per le 17 materie rimanenti (partendo da Sicurezza_informatica)
- [ ] Approfondire Kubernetes: Helm, Operators, GitOps (ArgoCD/Flux)
- [ ] Implementare observability stack completa su Omnia System (Prometheus + Grafana + Wazuh)
- [ ] Completare progetto Sage: ingestion documenti, deploy Cloud Run end-to-end, test RAG
- [ ] Rigenerare eseguibile `EchoesOfTheCrypt.zip` con build attuale (include negozio, sinergie, audio, grafica, personaggi)
- [ ] Pulire cronologia git se `terraformstate.tfstate` contiene segreti