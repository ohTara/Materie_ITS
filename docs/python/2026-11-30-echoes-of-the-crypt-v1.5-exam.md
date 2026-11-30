# Echoes of the Crypt v1.5 — Consegna d'Esame (30/11/2026)

**Cartella:** `Python/Gioco_Python/echoes_of_the_crypt/` · **Commit:** 2891a7b (feat: Echoes of the Crypt v1.5 - exam delivery)

## Obiettivo
Versione finale per consegna esame: dungeon crawler completo con 3 piani, 4 personaggi, 15 oggetti, 6 sinergie, negozio, audio/grafica generati da codice, salvataggio SQLite multi-profilo, 62 test automatici. Distribuito come eseguibile PyInstaller.

## Novità rispetto alla v0.0.2 (22–23/10/2026)

| Area | Dettaglio |
|------|-----------|
| **Personaggi** | 4 giocabili (Viandante, Predone, Templare, Occultista) con statistiche, abilità (Spazio) e maestrie uniche |
| **Sblocchi** | Predone al piano 2, Templare con 1 vittoria, Occultista con 3 vittorie + piano 3; maestria dopo 2 vittorie col personaggio |
| **Abilità** | Scatto (invulnerabile), Ventaglio 8 dir, Scudo 1 colpo/piano, Onda arcana; ricarica dimezzata con maestria |
| **Nemici** | Nuovo `Caricatore` (macchina a stati), `Tiratore` spara a ventaglio dal piano 2, Boss con furia + evocazione teschi |
| **Difficoltà** | Fino a 8 nemici/stanza; scaling +40% vita/+10% velocità/piano; cuori più rari; tregua 0,7s; boss cura 1 cuore |
| **Oggetti** | 15 passivi (nuovi: Clessidra, Pietra affilata, Piuma, Elmo); 6 sinergie (es. Cecchino = Falco + Lente) |
| **Negozio** | 1 per piano: 2 passivi diversi + cuore (solo se vita non piena); prezzi in `PREZZI` |
| **Seed condivisibile** | 0–999.999.999; stesso seed = stessi piani/stanze/merce/premi; casuali solo drop nemici e movimenti erranti |
| **Profili** | Multi-profilo con nomi unici; `CampoTesto` per input tastiera; statistiche/checkpoint/storico isolati per profilo |
| **Database** | SQLite schema v4: `profiles`, `game_stats`, `save_games`, `run_history`, `schema_version`; WAL, trigger, migrazione automatica JSON → SQLite |
| **Audio** | `audio.py`: ~20 effetti + musica sintetizzati da codice (senza file esterni); `math`+`array` per onde; tasto **M** mute |
| **Grafica** | `grafica.py`: sprite pixel art da griglie caratteri (`SPRITE`+`TAVOLOZZA`); stanze con muri, pavimenti, porte, luci dinamiche (`BLEND_RGBA_SUB`); menu su sfondo mattoni |
| **Test** | `test_verifica.py`: 62 test in 10 classi (Database, Negozio, Oggetti, Audio, Seed/Input, Grafica, Personaggi, Sfida, Feedback, Botola/Bilanciamento/Compendio) |
| **Eseguibile** | PyInstaller → `EchoesOfTheCrypt.zip` (Windows) + `EchoesOfTheCrypt-linux.zip`; CI GitHub Actions per build automatica su tag `echoes-v*` |

## Architettura (estratta dal codice)

### Moduli principali
| File | Responsabilità |
|------|----------------|
| `main.py` | `Gioco`: macchina a stati (menu, scelta_personaggio, gioco, pausa, fine, compendio), loop 60 FPS, transizioni piano/botola/vittoria |
| `giocatore.py` | `Giocatore`, `PERSONAGGI` (4), `ABILITA`, `sbloccato()`, `ha_maestria()`, `traguardi()` |
| `nemici.py` | `Nemico` + 5 sottoclassi, `Boss` con furia, `crea_nemico(tipo, x, y, piano)` con scaling |
| `dungeon.py` | `Stanza` (ruoli: iniziale/normale/tesoro/negozio/boss), `Dungeon` (random walk + BFS connettività, 9/11/13 stanze per piano) |
| `oggetti.py` | `OGGETTI` (15), `SINERGIE` (6), `Raccoglibile` (prezzo, `acquistabile()`, `raccogli()`), `PREZZI`, `applica_effetti()`, `attiva_sinergie()` |
| `salvataggio.py` | API: `carica()`, `salva_partita()`, `carica_partita()`, `registra_partita()`, `crea_profilo()`, `get_profili()`, `seleziona_profilo()` |
| `database.py` | `Database`: schema v4, WAL, indici, trigger `updated_at`, `migra_da_json()`, `vittorie_per_personaggio()` |
| `grafica.py` | Sprite da codice, `disegna_stanza()` (cache sfondo), luci, macchie nemici, HUD pixel art |
| `interfaccia.py` | `Menu`, `Hud`, `CampoTesto`, `SceltaPersonaggio`, `Compendio`, minimappa con colori per tesoro/negozio |
| `audio.py` | Sintesi: `tratto()`, `sintetizza()`, `sintetizza_musica()`, `inizializza()`, `suona()`, `avvia_musica()`, `cambia_muto()` |
| `test_verifica.py` | 62 test `unittest` coprenti tutto il progetto |

### Macchina a stati (`Gioco.stato`)
```
menu → scelta_personaggio → gioco ↔ pausa
                          ↓
                       fine (vittoria/sconfitta)
                          ↓
                       compendio
```
- `nuova_partita(seed)`: nuovo `Giocatore`, `Dungeon`, piano 1
- `continua_partita()`: carica checkpoint da SQLite
- `avvia_piano(piano)`: genera dungeon piano successivo (seed derivato)
- `boss_sconfitto()`: apre botola in stanza boss
- `piano_completato()`: discesa botola → piano successivo
- `fine_partita(vittoria)`: registra run in `run_history`, aggiorna stats, cancella checkpoint se vittoria

### Generazione dungeon (`dungeon.py`)
1. **Random walk** da stanza iniziale → coordinate stanze
2. **BFS** (`distanze()`) verifica connettività da stanza iniziale
3. Assegnazione ruoli: 1 iniziale, 1 tesoro, 1 negozio, 1 boss, resto normali
4. Stanze per piano: 9 (p1), 11 (p2), 13 (p3) — *da verificare se hardcoded*

### Salvataggio (SQLite v4)
| Tabella | Contenuto |
|---------|-----------|
| `schema_version` | Versione schema (4) |
| `profiles` | `id`, `name`, `created_at`, `updated_at` |
| `game_stats` | Per profilo: `partite_giocate`, `vittorie`, `sconfitte`, `uccisioni_totali`, `piano_max`, `tempo_totale`, `updated_at` |
| `save_games` | Checkpoint: `profilo_id`, `piano`, `seed_partita`, `tempo`, `stato_giocatore` (JSON), `stanza_corrente`, `stanze_visitate` (JSON), `updated_at` |
| `run_history` | Storico partite: `profilo_id`, `personaggio`, `seed_partita`, `vittoria`, `piano_raggiunto`, `uccisioni`, `tempo`, `data` |

**Migrazione JSON:** all'avvio, se esistono `salvataggio.json` e `partita.json` vengono importati e rinominati `.bak`.

## Domande probabili all'esame (da `PREPARAZIONE_ESAME.md`)

| Domanda | Risposta chiave |
|---------|----------------|
| Come è strutturato il gioco? | Macchina a stati in `main.py`, loop 60 FPS, classe `Gioco` |
| Come generi i dungeon? | Random walk + BFS per connettività, ruoli per piano |
| Come salvi le partite? | SQLite v4, checkpoint + storico, multi-profilo, migrazione JSON |
| Come funzionano le sinergie? | 6 sinergie da combinazioni oggetti, attivazione una sola volta |
| Quanti personaggi? | 4 (Viandante, Predone, Templare, Occultista), ognuno con abilità e maestria |
| Come si sbloccano? | Piano 2, 1 vittoria, 3 vittorie + piano 3 |
| Nemici scalano per piano? | Sì, `crea_nemico(tipo, x, y, piano)` scala vita/velocità |
| Fine ultimo piano? | Vittoria → registra storico, cancella checkpoint |
| Ci sono test? | 62 test in `test_verifica.py` (database, negozio, oggetti, audio, grafica, personaggi, combattimento) |
| Audio/grafica usano file esterni? | No, tutto generato da codice (`audio.py`, `grafica.py`) |

## File di consegna
- `echoes_of_the_crypt_v1.5_delivery.tar.gz` — sorgenti completi
- `echoes_of_the_crypt_v1.5_delivery/documentazione_tecnica.pdf` — documentazione tecnica con diagrammi Mermaid
- `echoes_of_the_crypt/docs/technical_documentation.md` — versione Markdown della documentazione tecnica
- `echoes_of_the_crypt/docs/generate_pdf.py` — script per generare PDF da Markdown (richiede `md2pdf` o simile)
- `PREPARAZIONE_ESAME.md` — questo file come guida alle domande sul codice

## Da verificare
- Valori esatti `vita`, `danno`, `velocita` per personaggio in `PERSONAGGI` (`giocatore.py`)
- Numero esatto stanze per piano (`num_stanze` in `dungeon.py`)
- Prezzi esatti in `PREZZI` (`oggetti.py`)
- Comando PyInstaller esatto e contenuto `.spec`
- Se `.venv` va incluso nella consegna o escluso

## Collegamenti
- Documentazione base progetto: [2026-10-22-echoes-of-the-crypt](2026-10-22-echoes-of-the-crypt.md) (versione 22–23/10/2026)
- Documentazione tecnica PDF: `Python/Gioco_Python/echoes_of_the_crypt/echoes_of_the_crypt_v1.5_delivery/documentazione_tecnica.pdf`
- Preparazione esame: `Python/Gioco_Python/echoes_of_the_crypt/PREPARAZIONE_ESAME.md`