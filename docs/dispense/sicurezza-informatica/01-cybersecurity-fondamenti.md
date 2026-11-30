---
title: "01 — Cybersecurity: Fondamenti e CIA Triad"
subject: "Sicurezza Informatica"
module: "01"
tags: [sicurezza, cybersecurity, cia-triad, threat-modeling, risk-assessment, framework]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/01. Cybersecurity _v3.3.5.pdf"
parent_moc: "[[_MOC]]"
---

# 01 — Cybersecurity: Fondamenti e CIA Triad

> **Abstract** — Questo modulo introduce i concetti fondamentali della sicurezza informatica: la triade CIA (Confidenzialità, Integrità, Disponibilità), il threat modeling, la risk assessment e i principali framework di riferimento (NIST, ISO 27001). Base per tutti i moduli successivi.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Definire e distinguere i tre pilastri **CIA** con esempi concreti
- Applicare un modello di **threat modeling** (STRIDE, PASTA)
- Eseguire una **risk assessment** qualitativa e quantitativa
- Orientarsi tra i principali **framework** (NIST CSF, ISO/IEC 27001, CIS Controls)
- Collegare i concetti ai laboratori AWS/Azure/Omnia System

---

## 📖 Teoria

### 1. La Triade CIA

| Pilastro | Definizione | Esempio di violazione | Contromisure tipiche |
|---|---|---|---|
| **Confidentiality** (Confidenzialità) | Solo soggetti autorizzati accedono all'informazione | Accesso non autorizzato a DB, sniffing rete, social engineering | Crittografia (TLS, AES), ACL, MFA, classificazione dati |
| **Integrity** (Integrità) | L'informazione è accurata e non modificata impropriamente | Manomissione log, SQL injection, ransomware che cifra file | Hash (SHA-256), firme digitali, WAF (ModSecurity), versioning |
| **Availability** (Disponibilità) | Sistemi e dati accessibili quando servono | DoS/DDoS, guasto hardware, ransomware | HA/DR, backup, load balancing, rate limiting, K3s probes |

> [!NOTE] **Estensione: Modello Parkeriano**
> Oltre alla CIA, il modello di Donn Parker aggiunge: **Possession/Control** (controllo fisico/logico), **Authenticity** (verifica origine), **Utility** (utilizzabilità, es. chiave persa = dato inutile).

### 2. Threat Modeling

#### STRIDE (Microsoft)
| Categoria | Descrizione | Esempio | Mitigazione |
|---|---|---|---|
| **S**poofing | Falsificazione identità | Email phishing, ARP spoofing | MFA, certificati, DNSSEC |
| **T**ampering | Modifica dati non autorizzata | SQL injection, manomissione parametri | Input validation, WAF, hash integrità |
| **R**epudiation | Negazione azione compiuta | Log cancellati, "non ho inviato quel bonifico" | Audit trail immutabili, firme digitali |
| **I**nformation Disclosure | Esposizione info sensibili | Errori verbose, directory listing, S3 public | Least privilege, error handling, encryption |
| **D**enial of Service | Indisponibilità servizio | Flood SYN, zip bomb, regex DoS | Rate limiting, WAF, auto-scaling, circuit breaker |
| **E**levation of Privilege | Accesso oltre i propri diritti | Sudo exploit, kernel exploit, pass-the-hash | Patch management, least privilege, PAM |

> [!TIP] **Applicazione pratica (Omnia System)**
> Nel Project Work Omnia System: **STRIDE** applicato a Juice Shop (target) → WAF (Mitigazione T/I) → Wazuh (Detection S/R/D/E).

#### PASTA (Process for Attack Simulation and Threat Analysis)
7 fasi: 1) Definizione obiettivi → 2) Definizione superficie d'attacco → 3) Decomposizione applicazione → 4) Analisi minacce → 5) Analisi vulnerabilità → 6) Attacco simulato → 7) Risk assessment.

### 3. Risk Assessment

$$ \text{Rischio} = \text{Probabilità} \times \text{Impatto} $$

| Livello | Probabilità | Impatto | Azione |
|---|---|---|---|
| **Critico** | Alta | Alto | Mitigazione immediata, piano risposta |
| **Alto** | Alta/Media | Alto/Media | Mitigazione pianificata (sprint) |
| **Medio** | Media | Medio | Controlli compensativi, monitoraggio |
| **Basso** | Bassa | Basso | Accettazione documentata |

**Metodo qualitativo**: Matrice rischio (heat map) con stakeholder.
**Metodo quantitativo**: ALE (Annualized Loss Expectancy) = SLE × ARO.

> [!EXAMPLE] **Esempio ALE**
> - Asset: Server DB produzione (valore €500k)
> - SLE (Single Loss Expectancy): €50k (10% valore, downtime + recovery)
> - ARO (Annualized Rate of Occurrence): 0.2 (1 ogni 5 anni)
> - **ALE = €50k × 0.2 = €10k/anno** → Budget max per contromisura = €10k/anno

### 4. Framework di Riferimento

| Framework | Ente | Focus | Struttura |
|---|---|---|---|
| **NIST CSF 2.0** | NIST (USA) | Governance, Identify, Protect, Detect, Respond, Recover | 6 Funzioni → 22 Categorie → 106 Sottocategorie |
| **ISO/IEC 27001:2022** | ISO/IEC | ISMS (Information Security Management System) | 4 Clause + Annex A (93 controlli in 4 temi) |
| **CIS Controls v8** | CIS | Prioritized, actionable best practices | 18 Controlli (IG1/IG2/IG3) |
| **MITRE ATT&CK** | MITRE | Knowledge base tattiche/tecniche avversari | Matrix Enterprise/Mobile/ICS |

> [!IMPORTANT] **Collegamento Omnia System**
> - **NIST CSF** → mappato su: Identify (asset inventory Terraform), Protect (NSG, WAF), Detect (Wazuh), Respond (playbook), Recover (backup)
> - **MITRE ATT&CK** → SQL injection (T1190), WAF evasion (T1650), log tampering (T1562.001)

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Classificazione CIA
Data una lista di scenari, classifica la violazione primaria (C, I, o A):

| Scenario | Violazione Primaria | Giustificazione |
|---|---|---|
| Attaccante legge email aziendali via phishing | **C** | Accesso non autorizzato a info riservate |
| Ransomware cifra file server | **A** (e **I**) | Dati non disponibili + integrità compromessa |
| Dipendente modifica stipendio in DB | **I** | Alterazione non autorizzata |
| Sito e-commerce down per DDoS | **A** | Servizio non raggiungibile |
| Certificato TLS scaduto non rinnovato | **C/I** | Canale non sicuro (C) + fiducia compromessa (I) |

### Esercizio 2: Threat Modeling STRIDE su Architettura Semplice
Architettura: `Client → Internet → ALB → App (EC2) → RDS`

| Componente | Spoofing | Tampering | Repudiation | Info Disclosure | DoS | Elevation |
|---|---|---|---|---|---|---|
| Client | ✅ MFA | ✅ TLS 1.3 | ✅ Audit log | ✅ No cache sensitive | ⚠️ Rate limit | ✅ Least priv |
| ALB | ✅ Certificati | ✅ WAF | ✅ Access log | ✅ Headers security | ✅ Shield/WAF | ✅ SG restrict |
| App | ✅ JWT valid | ✅ Input val | ✅ Structured log | ✅ Error handling | ✅ Circuit break | ✅ No root |
| RDS | ✅ IAM auth | ✅ Encryption | ✅ Binlog | ✅ No public access | ✅ Multi-AZ | ✅ Min grants |

### Esercizio 3: Risk Assessment Mini-Case
**Contesto**: Startup SaaS, 5 dev, 1 DB PostgreSQL su AWS RDS, zero WAF, backup giornaliero.
**Asset critico**: DB clienti (PII + fatturazione).
**Minaccia**: SQL injection su endpoint search (esposto pubblico).

| Fattore | Valutazione |
|---|---|
| Probabilità | **Alta** (endpoint pubblico, no WAF, no input validation nota) |
| Impatto | **Critico** (GDPR, fiducia, frode finanziaria) |
| **Rischio** | **CRITICO** |
| Contromisure immediate | 1. WAF (AWS WAF + managed rules OWASP) 2. Parameterized queries 3. Audit log attivo 4. Pen test pianificato |

---

## ❓ Domande di Richiamo

1. **CIA vs Parkeriano**: Quale pilastro Parkeriano copre il caso "chiave di cifratura persa = dati inutilizzabili"?
2. **STRIDE**: In un'API REST, un attacker modifica il `user_id` nel JWT per accedere a dati altrui. Quale categoria STRIDE?
3. **Risk Assessment**: Differenza tra **SLE**, **ARO**, **ALE**. Se ALE = €5k e costo contromisura = €8k/anno, ha senso implementarla?
4. **Framework**: NIST CSF 2.0 ha 6 funzioni. Quale funzione include "Supply Chain Risk Management"?
5. **Applicazione**: Nel lab AWS Officina Ticket (K3s su EC2), quale controllo CIS v8 IG1 mappa su "assicurare che i container non girino come root"?

<details><summary>💡 Risposte</summary>

1. **Utility** (utilizzabilità) — il dato esiste ma non è utilizzabile senza chiave.
2. **Spoofing** (falsificazione identità) + **Elevation of Privilege** (accesso oltre i propri diritti).
3. SLE = perdita per singolo evento; ARO = frequenza annua attesa; ALE = SLE × ARO. **No**: costo (€8k) > ALE (€5k), a meno di requisiti compliance/regolatori.
4. **Govern (GV)** — nuova in CSF 2.0, include GV.SC (Supply Chain).
5. **CIS 4.1** (Secure Configuration of Enterprise Assets and Software) → specificamente *container run as non-root*.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `01. Cybersecurity _v3.3.5.pdf` (slide corso ITS)
- **NIST CSF 2.0**: <https://www.nist.gov/cyberframework>
- **ISO/IEC 27001:2022**: Annex A controls mapping
- **CIS Controls v8**: <https://www.cisecurity.org/controls>
- **MITRE ATT&CK**: <https://attack.mitre.org>
- **Microsoft STRIDE**: <https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats>
- **Collegamenti repo**: [[../aws/2026-11-02-lab07-docker-k3s-officina-ticket]], [[../omnia-system/2026-11-omnia-system-architettura]]

---

> **Navigazione**: [[_MOC]] ← Modulo 01 → [[02-password-management]]