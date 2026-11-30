---
title: "Approfondimento — L'Arte dell'Inganno: Social Engineering, Phishing, Pretexting"
subject: "Sicurezza Informatica"
module: "approfondimenti/arte-inganno"
tags: [sicurezza, social-engineering, phishing, pretexting, vishing, smishing, awareness]
created: 2026-11-30
updated: 2026-11-30
status: "completed"
source_pdf: "Sicurezza_informatica/Approfondimenti e bibliografia/arte inganno.pdf"
parent_moc: "[[_MOC]]"
---

# Approfondimento — L'Arte dell'Inganno: Social Engineering, Phishing, Pretexting

> **Abstract** — Il **fattore umano** è spesso l'anello più debole della sicurezza. Questo modulo analizza le tecniche di **Social Engineering**: phishing (email, spear, whaling), vishing (voice), smishing (SMS), pretexting, baiting, tailgating, quid pro quo. Include psicologia dell'inganno (Cialdini), indicatori di compromissio (IOC), difese tecniche (DMARC, SPF, DKIM, MFA) e programmi awareness.

---

## 🎯 Obiettivi di Apprendimento

Al termine del modulo sarai in grado di:
- Classificare attacchi **Social Engineering** per vettore e tecnica
- Applicare i **6 principi di Cialdini** (reciprocità, scarsità, autorità, coerenza, simpatia, consenso) ad analisi attacchi
- Identificare **red flags** in email, chiamate, messaggi (phishing, vishing, smishing)
- Configurare **difese email**: SPF, DKIM, DMARC, BIMI, quarantena
- Progettare programma **Security Awareness** efficace (simulazioni, training, metriche)
- Collegare social engineering a **kill chain** (MITRE ATT&CK: T1566, T1598, T1534)

---

## 📖 Teoria

### 1. Social Engineering — Definizione e Modello

**Definizione**: Manipolazione psicologica per indurre persone a compiere azioni o divulgare informazioni riservate.

**Modello di Attacco (Kill Chain Umana)**:
```
1. Ricognizione (OSINT: LinkedIn, sito azienda, dump credenziali)
   ↓
2. Arma (Creazione email/call script, dominio typosquatting, allegato malware)
   ↓
3. Consegna (Email, SMS, chiamata, LinkedIn message, USB drop)
   ↓
4. Sfruttamento (Click link, apertura allegato, rivelazione credenziali, bonifico)
   ↓
5. Installazione (Malware, reverse shell, persistence)
   ↓
6. Command & Control (Beaconing, data exfil)
   ↓
7. Azioni su Obiettivi (Ransomware, furto IP, frode CEO, accesso rete)
```

### 2. Principi di Persuasione (Cialdini) Applicati ad Attacchi

| Principio | Descrizione | Esempio Attacco |
|---|---|---|
| **Reciprocità** | "Ti do qualcosa → ti senti in dovere di ricambiare" | "Ti invio report gratuito → clicca per scaricare" (malware) |
| **Scarsità** | "Offerta limitata → agisci ora" | "Ultimi 3 posti per corso sicurezza → iscriviti subito" (phishing) |
| **Autorità** | "Figura autorevole → obbedienza" | "Sono IT Support / CEO / Polizia → dammi password / fai bonifico" |
| **Coerenza/Impegno** | "Hai detto sì prima → devi essere coerente" | "Hai confermato email? → conferma anche credenziali" |
| **Simpatia** | "Mi piaci / siamo simili → ti fidi" | "Anche io tifo [squadra] / sono di [città] → fidati di me" |
| **Consenso/Prova Sociale** | "Altri lo fanno → è giusto" | "10.000 utenti hanno scaricato → scarica anche tu" (malware) |

> [!NOTE] **Settimo Principio: Unità (Unity) - Cialdini 2016**
> "Appartenenza a stesso gruppo (azienda, famiglia, nazione) → fiducia automatica"
> Es: "Sono del tuo stesso dipartimento IT" / "Lavoro per [partner fidato]"

### 3. Tipologia Attacchi per Vettore

| Vettore | Nome | Caratteristiche | Esempio |
|---|---|---|---|
| **Email** | **Phishing** | Massa, generico, "spray and pray" | "Aggiorna password conto bancario" |
| | **Spear Phishing** | Mirato, personalizzato, OSINT | "Ciao Mario, allegato fattura #12345" |
| | **Whaling** | Target: C-level, VIP | "CEO urges CFO: urgent wire transfer" |
| | **Business Email Compromise (BEC)** | Frode bonifici, invoice manipulation | "Cambia IBAN fornitore X" |
| **Voce** | **Vishing** (Voice Phishing) | Chiamata telefonica, spoofing caller ID | "Microsoft Support: virus rilevato" |
| **SMS** | **Smishing** | SMS con link shortener, urgenza | "Poste: pacco in giacenza, clicca qui" |
| **Messaggistica** | **Quishing** (QR Phishing) | QR code in email/fisico → sito phishing | QR su volantino "WiFi gratis" |
| **Fisico** | **Tailgating/Piggybacking** | Segue dipendente in area riservata | "Ho dimenticato badge, tieni porta?" |
| | **Baiting** | Lascia USB/malware in parcheggio | USB "Salary_2024.xlsx" in reception |
| | **Pretexting** | Crea scenario falso (pretesto) per info | "Survey sicurezza: conferma badge number" |
| | **Quid Pro Quo** | "Ti do X se mi dai Y" | "Ti installio tool gratis se mi dai accesso" |

### 4. Anatomia Email Phishing (Indicatori - IOC)

```
From: "Ufficio Sicurezza" <security@paypal-services-xyz.com>  ← DOMINIO TYPOSQUATTING
Reply-To: attacker@evil.com                                    ← DIVERSO DA FROM
Subject: [URGENTE] Il tuo account sarà chiuso tra 24h!        ← URGENZA + MINACCIA
Date: Mon, 30 Nov 2026 10:00:00 +0100
To: vittima@azienda.com

Ciao Utente,

Abbiamo rilevato accessi sospetti al tuo account PayPal.
Per sicurezza, DEVI confermare la tua identità ENTRO 24 ORE
cliccando il link sotto:

https://paypal-verify-account.xyz.com/login?user=vittima  ← LINK MALEVOLO
   (hover mostra: http://evil.com/phish?token=abc)

Se non agisci, l'account sarà PERMANENTEMENTE CHIUSO.

Cordiali saluti,
Team Sicurezza PayPal
```

**Red Flags Checklist**:
- [ ] **Dominio mittente** ≠ organizzazione dichiarata (subdomini sospetti: `security.paypal.com.evil.com`)
- [ ] **Reply-To** diverso da `From`
- [ ] **Urgeneza/minaccia** ("entro 24h", "chiusura account", "azione legale")
- [ ] **Saluto generico** ("Ciao Utente", "Gentile Cliente") vs nome personale
- [ ] **Errori grammaticali/sintattici** (ma spear phishing può essere perfetto)
- [ ] **Link hover** ≠ testo link (URL shortener: bit.ly, tinyurl, t.co)
- [ ] **Allegati inaspettati** (.exe, .zip, .scr, .pdf con macro, .iso, .img)
- [ ] **Richiesta credenziali/OTP/bonifici** via email (legittimi non lo fanno)

### 5. Difese Tecniche Email

| Tecnologia | Funzione | Record DNS | Policy |
|---|---|---|---|
| **SPF** (Sender Policy Framework) | Autorizza IP mittenti per dominio | `TXT @ "v=spf1 ip4:1.2.3.4 include:_spf.google.com -all"` | `-all` = reject, `~all` = softfail |
| **DKIM** (DomainKeys Identified Mail) | Firma crittografica header/body | `TXT selector._domainkey "v=DKIM1; k=rsa; p=PUBLIC_KEY"` | Verifica integrità + autenticità |
| **DMARC** (Domain-based Message Authentication, Reporting, Conformance) | Policy su allineamento SPF/DKIM + reporting | `TXT _dmarc "v=DMARC1; p=reject; rua=mailto:dmarc@domain.com; ruf=mailto:dmarc@domain.com; sp=reject; adkim=s; aspf=s"` | `p=none/quarantine/reject` |
| **BIMI** (Brand Indicators for Message Identification) | Logo brand in inbox (richiede DMARC `p=quarantine/reject` + VMC) | `TXT default._bimi "v=BIMI1; l=https://domain.com/logo.svg; a=https://domain.com/vmc.pem"` | Visibilità brand, fiducia utente |
| **ARC** (Authenticated Received Chain) | Preserva autenticità attraverso forwarder/mailing list | Header `ARC-Authentication-Results`, `ARC-Seal`, `ARC-Message-Signature` | Catena fiducia |

> [!TIP] **Configurazione DMARC Consigliata (Progressiva)**
> 1. `p=none; rua=mailto:dmarc@domain.com` → **Solo monitoraggio** (2-4 settimane)
> 2. `p=quarantine; pct=10` → **Quarantena 10%** (aumentare gradualmente)
> 3. `p=quarantine; pct=100` → **Quarantena totale**
> 4. `p=reject; pct=100` → **Rifiuto** (blocco consegna)

### 6. Difese Umane: Security Awareness Program

| Fase | Attività | Frequenza | Metriche |
|---|---|---|---|
| **Baseline** | Simulazione phishing (no training) | Una volta | Click rate, report rate, credential submit rate |
| **Training** | Moduli e-learning (phishing, password, MFA, fisico) | Trimestrale | Completion rate, quiz score |
| **Simulazione** | Phishing simulato (varia difficoltà, vettori) | Mensile | Click rate ↓, Report rate ↑ |
| **Feedback** | Risultati immediati (teachable moment) | Ad ogni click | Time-to-report, recidivi |
| **Culture** | Gamification, champion network, leadership buy-in | Continuo | Phish-prone % trend, incidenti reali ↓ |

**KPI Chiave**:
- **Phish-Prone Percentage (PPP)**: % dipendenti che cliccano in simulazione
- **Report Rate**: % che segnalano email sospette (target > 20%)
- **Credential Submit Rate**: % che inseriscono credenziali in pagina phishing (target 0%)
- **Mean Time to Report**: Tempo medio segnalazione (target < 1h)

### 7. MITRE ATT&CK Mapping

| Technique ID | Name | Descrizione |
|---|---|---|
| **T1566** | Phishing | Email, spearphishing, whaling, vishing, smishing |
| **T1566.001** | Phishing: Spearphishing Attachment | Allegato malware |
| **T1566.002** | Phishing: Spearphishing Link | Link a sito credenziali/malware |
| **T1566.003** | Phishing: Spearphishing via Service | LinkedIn, Teams, Slack, WhatsApp |
| **T1598** | Phishing for Information | Ricognizione via phishing (credenziali, info org) |
| **T1534** | Internal Spearphishing | Da account compromesso interno → lateral movement |
| **T1091** | Replication Through Removable Media | USB drop (baiting) |
| **T1560** | Archive Collected Data | Esfiltrazione via email compromessa |

---

## 🧪 Laboratorio / Esempi Pratici

### Esercizio 1: Analisi Header Email (Phishing Reale)
```bash
# Salva email .eml e analizza header
# In Outlook: File → Proprietà → Header Internet
# In Gmail: ⋮ → Mostra originale

# Tool CLI: msgparse, email-parser
pip install msgparse
msgparse phishing.eml --headers

# Controlli chiave:
# - Received: chain (ultimo = tuo server, primo = origine)
# - Authentication-Results: spf=pass/fail, dkim=pass/fail, dmarc=pass/fail
# - Return-Path: indirizzo bounce (spesso ≠ From)
# - X-Originating-IP: IP reale mittente (se non rimosso)
```

### Esercizio 2: Configurazione SPF/DKIM/DMARC (Esempio)
```dns
; SPF - Autorizza Google Workspace + server aziendale (1.2.3.4)
@  IN  TXT  "v=spf1 ip4:1.2.3.4 include:_spf.google.com -all"

; DKIM - Chiave pubblica (generata da provider email)
selector1._domainkey  IN  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..."

; DMARC - Policy reject + report
_dmarc  IN  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc@azienda.com; ruf=mailto:dmarc@azienda.com; sp=reject; adkim=s; aspf=s; fo=1"

; BIMI - Logo (richiede VMC - Verified Mark Certificate)
default._bimi  IN  TXT  "v=BIMI1; l=https://azienda.com/logo.svg; a=https://azienda.com/vmc.pem"
```

### Esercizio 3: Simulazione Phishing (GoPhish / King Phisher)
```bash
# GoPhish - Framework phishing simulation open source
# https://getgophish.com/

# 1. Download binary
wget https://github.com/gophish/gophish/releases/download/v0.12.1/gophish-v0.12.1-linux-64bit.zip
unzip gophish-v0.12.1-linux-64bit.zip

# 2. Config (modifica admin_server.listen_url: 0.0.0.0:3333)
./gophish

# 3. Web UI: https://localhost:3333 (default admin/gophish)
#    - Crea template email (HTML + variabili {{.FirstName}}, {{.URL}})
#    - Crea landing page (clone login page, cattura credenziali)
#    - Crea gruppo target (CSV: first_name,last_name,email,position)
#    - Lancia campagna
#    - Monitora: Sent, Opened, Clicked, Submitted Data, Reported

# Metriche dashboard: PPP, Report Rate, Credential Submit Rate
```

### Esercizio 4: Typosquatting Detection (dnstwist)
```bash
# dnstwist - Trova domini simili (typosquatting, homograph, bitsquatting)
pip install dnstwist

# Scan dominio
dnstwist --registered --ssdeep --mxcheck --geoip azienda.com

# Output esempio:
# Domain                    Type        IP            Registrar     SSDeep
# azienda.com               original    1.2.3.4       MarkMonitor   -
# azlenda.com               omission    5.6.7.8       NameCheap     98%
# azienda-services.com      addition    9.10.11.12    GoDaddy       45%
# xn--azenda-9ua.com        homograph   13.14.15.16   Porkbun       12%
```

### Esercizio 5: Pretexting Call Script Analysis
```
ATTACCANTE: "Pronto, sono Marco dell'IT. Stiamo facendo un audit sicurezza.
            Ho bisogno di verificare che la tua password rispetti la policy.
            Puoi dirmela così la controllo?"

VITTIMA: "Ehm... è sicura?"

ATTACCANTE: "Sì, sono autorizzato. Vedo qui il tuo badge #12345.
            Se non collabori, il tuo account verrà bloccato per policy.
            È per la tua sicurezza."

ANALISI:
- Pretext: "Audit sicurezza" (plausibile, autorità)
- Urgenza/Minaccia: "Account bloccato"
- Info OSINT: Badge # (da LinkedIn, badge foto)
- Richiesta: Password (MAI legittima)
- Contromisura: "Richiamerò al numero interno IT ufficiale" / "Ticket sistema"
```

---

## ❓ Domande di Richiamo

1. **Cialdini**: Attacco: "Solo per oggi, corso sicurezza gratis se clicchi qui". Quali principi? (Scarsità + Reciprocità)
2. **Spear vs Whaling**: Differenza principale? (Target: specifico individuo vs C-level/VIP)
3. **DMARC**: `p=reject` con `pct=50` cosa significa? (Rifiuta 50% email non allineate, quarantena resto)
4. **SPF/DKIM/DMARC**: Ordine verifica ricevente? (SPF → DKIM → DMARC allineamento)
5. **BIMI**: Prerequisiti per logo in inbox? (DMARC `p=quarantine/reject` + VMC certificato)
6. **Vishing**: Chiamata da "Microsoft Support" dice "virus rilevato, installa TeamViewer". Red flags? (Microsoft non chiama, urgenza, remote access request)
7. **Metrics**: PPP 30% → 5% dopo training. Report rate 2% → 25%. Cosa indica? (Awareness funziona, cultura segnalazione cresciuta)
8. **Kill Chain**: Social Engineering in quale fase MITRE ATT&CK? (Initial Access: T1566)

<details><summary>💡 Risposte</summary>

1. **Scarsità** ("solo per oggi"), **Reciprocità** ("gratis" → obbligo ricambiare click).
2. **Spear**: target specifico (es. Mario Rossi, contabile). **Whaling**: target alto profilo (CEO, CFO, VIP).
3. `pct=50`: Applica policy `reject` solo al 50% dei messaggi non allineati (gradual rollout). Resto: `quarantine` (default se `p=reject` senza pct).
4. 1. SPF (IP mittente autorizzato?) 2. DKIM (firma valida?) 3. DMARC (allineamento: `From` domain ≡ SPF domain? ≡ DKIM `d=` domain?)
5. DMARC `p=quarantine` o `p=reject` + **VMC** (Verified Mark Certificate) da CA autorizzata (DigiCert, Entrust) + file SVG logo HTTPS.
6. Microsoft non fa cold call per virus. Richiesta remote access (TeamViewer, AnyDesk) = controllo PC. Urgenza/paura. Nessun ticket/reference number verificabile.
7. Click rate crollato (training efficace), report rate salito (cultura "see something, say something" radicata).
8. **Initial Access (TA0001)** → **T1566 Phishing** (e sub-technique). Precede Execution, Persistence, etc.
</details>

---

## 📚 Riferimenti

- **PDF sorgente**: `Approfondimenti e bibliografia/arte inganno.pdf` (*da verificare contenuto esatto*)
- **Cialdini, R. 1984/2006/2016**: "Influence: The Psychology of Persuasion" / "Pre-Suasion"
- **MITRE ATT&CK**: <https://attack.mitre.org/techniques/T1566/>
- **NIST SP 800-53**: AT-2 (Awareness Training), AT-3 (Role-Based Training)
- **ENISA**: "Phishing Guide" — <https://www.enisa.europa.eu/publications/phishing-guide>
- **GoPhish**: <https://getgophish.com/> — Framework simulazione open source
- **KnowBe4 / Proofpoint / Cofense**: Piattaforme awareness enterprise
- **dnstwist**: <https://github.com/elceef/dnstwist> — Typosquatting detection
- **Collegamenti repo**: [[02-password-management]] (credential phishing → password reuse), [[07-certificati-hashing]] (DMARC/DKIM/SPF → PKI email), [[05-diffie-hellman-key-exchange]] (MITM phishing → session hijack)

---

> **Navigazione**: [[_MOC]] ← [[approfondimenti/entropy-compression-demo]] | Approfondimento Social Engineering | [[approfondimenti/rsa-paper]] →