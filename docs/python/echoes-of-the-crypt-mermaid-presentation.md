# Echoes of the Crypt v1.5 — Diagrammi Mermaid per Presentazione

Questi diagrammi coprono l'architettura, i pattern e i concetti Python chiave per rispondere alle domande tecniche durante la presentazione.

---

## 1. Architettura a Moduli (Package Structure)

```mermaid
graph TD
    main[main.py<br/>Entry point + Game Loop]
    main --> Gioco[Gioco class<br/>State Machine]
    Gioco --> giocatore[giocatore.py<br/>Giocatore, PERSONAGGI, ABILITA]
    Gioco --> nemici[nemici.py<br/>Nemico + 5 subclassi, Boss]
    Gioco --> dungeon[dungeon.py<br/>Stanza, Dungeon BFS]
    Gioco --> oggetti[oggetti.py<br/>OGGETTI, SINERGIE, Raccoglibile]
    Gioco --> salvataggio[salvataggio.py<br/>API SQLite v4]
    Gioco --> interfaccia[interfaccia.py<br/>Menu, HUD, CampoTesto]
    Gioco --> grafica[grafica.py<br/>Sprite da codice, luci]
    Gioco --> audio[audio.py<br/>Sintesi onde math+array]
    salvataggio --> database[database.py<br/>Schema v4, WAL, trigger]
    database --> sqlite[(SQLite<br/>profiles, stats, saves, history)]
    Gioco --> test[test_verifica.py<br/>62 unittest]
    
    style main fill:#e1f5fe
    style Gioco fill:#fff3e0
    style database fill:#fce4ec
    style test fill:#e8f5e9
```

---

## 2. Machine a Stati — `Gioco.stato`

```mermaid
stateDiagram-v2
    [*] --> menu
    menu --> scelta_personaggio: Nuova partita / Continua
    scelta_personaggio --> gioco: Personaggio selezionato
    gioco --> pausa: ESC / P
    pausa --> gioco: ESC / P
    gioco --> fine: Vittoria / Sconfitta
    fine --> compendio: Auto
    compendio --> menu: Qualsiasi tasto
    gioco --> compendio: Tasto C (da menu pausa)
    
    state gioco {
        [*] --> piano1
        piano1 --> piano2: Botola piano 1
        piano2 --> piano3: Botola piano 2
        piano3 --> fine: Boss sconfitto piano 3
    }
    
    note right of gioco
        Metodi chiave:
        - nuova_partita(seed)
        - continua_partita()
        - avvia_piano(n)
        - boss_sconfitto()
        - piano_completato()
        - fine_partita(vittoria)
    end note
```

---

## 3. Classi — Ereditarietà e Composizione

### 3.1 Gerarchia `Entita` (astratta)

```mermaid
classDiagram
    class Entita {
        <<abstract>>
        +pos: Vector2
        +dimensione: int
        +velocita: float
        +vita: int
        +colore: tuple
        +sprite: str|None
        +tinta: tuple|None
        +fluttua: bool
        -_hitbox_moltiplicatore: float
        -_hitbox_offset_y: int
        -_flash_danno: float
        -_knockback: Vector2
        +rect: pygame.Rect (property)
        +rect_sprite: pygame.Rect (property)
        +vivo: bool (property)
        +muovi(direzione, dt, limiti, ostacoli)
        +subisce_danno(qta, knockback)
        +aggiorna(dt)
        +disegna(surface, camera)
    }
    
    class Giocatore {
        +cadenza: float
        +gittata: float
        +vel_proiettile: float
        +abilita: str
        +inventario: list[Oggetto]
        +stato_abilita: dict
        +invulnerabile_fino_a: float
        +maestria_attiva: bool
        +spara(direzione)
        +usa_abilita()
        +raccogli(oggetto)
        +applica_oggetti()
    }
    
    class Nemico {
        +tipo: str
        +bersaglio: Giocatore|None
        +timer_sparo: float
        +stato: str
        +aggiorna(dt, giocatore, stanze)
        +_muovi_verso_bersaglio(dt)
        +_spara_se_possibile()
    }
    
    class Proiettile {
        +danno: int
        +proprietario: Entita
        +traversante: bool
        +aggiorna(dt, limiti)
    }
    
    class Boss {
        +fase: int
        +furia_attiva: bool
        +evocazione_timer: float
        +aggiorna(dt, giocatore, stanze)
        +_fase_furia()
        +_evoca_teschi()
    }
    
    class Caricatore {
        +stato_macchina: str
        +timer_carica: float
        +aggiorna(dt, giocatore, stanze)
    }
    
    Entita <|-- Giocatore
    Entita <|-- Nemico
    Entita <|-- Proiettile
    Nemico <|-- Boss
    Nemico <|-- Caricatore
    
    note for Giocatore "Composizione:\n- inventario: list[Oggetto]\n- stato_abilita: dict\n- maestria: bool"
    note for Nemico "Template Method:\naggiorna() chiama\n_muovi_verso_bersaglio()\n_spara_se_possibile()\n(sovrascritte in subclassi)"
```

---

## 4. Spiegazione `self`, `self._`, `self.__` — Convenzioni Python

```mermaid
flowchart LR
    subgraph "Pubblico (API)"
        self_pub[self.nome<br/>self.vita<br/>self.pos]
    end
    
    subgraph "Interno / Protetto (_single)"
        self_prot[self._hitbox_moltiplicatore<br/>self._flash_danno<br/>self._knockback]
    end
    
    subgraph "Name Mangling (__double)"
        self_priv[self.__veramente_privato<br/>→ _ClassName__veramente_privato]
    end
    
    subgraph "Property (getter/setter)"
        self_prop[self.rect  ← @property\nself.vivo   ← @property]
    end
    
    self_pub --> self_prot
    self_prot --> self_priv
    self_pub --> self_prop
```

### Tabella rapida per l'esame

| Sintassi | Significato | Esempio nel codice | Uso consigliato |
|----------|-------------|-------------------|-----------------|
| `self.nome` | Attributo **pubblico** | `self.pos`, `self.vita`, `self.cadenza` | API della classe, accesso esterno OK |
| `self._nome` | **Convenzione "protetto"** (internal use) | `self._hitbox_moltiplicatore`, `self._flash_danno` | Solo metodi della classe/sottoclassi; IDE lo nasconde |
| `self.__nome` | **Name mangling** (privato forte) | *Non usato nel progetto* | Evita collisioni in ereditarietà multipla |
| `@property` | **Getter calcolato** (read-only se solo getter) | `self.rect`, `self.vivo`, `self.rect_sprite` | Espone logica come attributo, valida/trasforma |
| `@nome.setter` | **Setter controllato** | *Non usato (immutabilità preferita)* | Valida input prima di assegnare |
| `@classmethod` | Metodo di **classe** (riceve `cls`) | `Entita.toggle_debug_hitbox()`, `sbloccato()` | Factory, config, stato condiviso classe |
| `@staticmethod` | Funzione **statica** (nessun `self`/`cls`) | *Pochi nel progetto* | Utility pura legata al namespace classe |

---

## 5. Pattern usati nel progetto

```mermaid
graph TD
    subgraph "Creazionali"
        Factory[Factory Method\ncrea_nemico(tipo, x, y, piano)\n→ restituisce sottoclasse Nemico]
        Builder[Object Initializer\ndict PERSONAGGI, ABILITA, OGGETTI\n→ configurazione dichiarativa]
    end
    
    subgraph "Strutturali"
        Composite[Composizione\nGiocatore HAS-A inventario[Oggetto]\nNemico HAS-A stato_macchina]
        Adapter[Adapter\ngrafica.SPRITE + TAVOLOZZA\n→ pygame.Surface runtime]
    end
    
    subgraph "Comportamentali"
        State[State Machine\nGioco.stato: menu→gioco→pausa→fine\nEntita Nemico: stato macchina per Caricatore]
        Template[Template Method\nNemico.aggiorna() chiama\n_muovi_verso_bersaglio() + _spara_se_possibile()]
        Strategy[Strategy\nAbilita: scatto/lame/scudo/esplosione\nswap runtime via dict ABILITA]
        Observer[Observer (eventi)\naudio.suona(evento)\n→ disaccoppia logica da effetti]
    end
    
    subgraph "Architetturali"
        Repository[Repository Pattern\nsalvataggio.py API:\ncarica/salva_partita/registra_partita\nnasconde SQLite]
        Facade[Facade\ngrafica.disegna_stanza()\nnasconde cache, luci, BLEND]
    end
```

---

## 6. Generazione Dungeon — Random Walk + BFS

```mermaid
flowchart TD
    A[Inizio: stanza_iniziale (0,0)] --> B[Random Walk\nn_stanze volte:\n- scegli dir casuale\n- se libera → nuova stanza]
    B --> C{Stanze\ngenerate == n_stanze?}
    C -- No --> B
    C -- Sì --> D[BFS da stanza_iniziale\ncalcola distanze[]]
    D --> E{Tutte raggiunte?}
    E -- No --> B[Rigenera]
    E -- Sì --> F[Assegna ruoli:\n1 iniziale, 1 tesoro, 1 negozio, 1 boss\nresto = normali]
    F --> G[Crea porte adiacenti\nbidirezionali]
    G --> H[Restituisce Dungeon\ncon stanze connesse]
    
    style A fill:#e8f5e9
    style H fill:#e1f5fe
```

---

## 7. Salvataggio — Schema SQLite v4 + Repository Pattern

```mermaid
erDiagram
    profiles ||--o{ game_stats : "1 profilo = 1 stat"
    profiles ||--o{ save_games : "1 profilo = N checkpoint"
    profiles ||--o{ run_history : "1 profilo = N partite"
    
    profiles {
        int id PK
        string name UK
        datetime created_at
        datetime updated_at
    }
    
    game_stats {
        int profilo_id PK,FK
        int partite_giocate
        int vittorie
        int sconfitte
        int uccisioni_totali
        int piano_max
        float tempo_totale
        datetime updated_at
    }
    
    save_games {
        int profilo_id PK,FK
        int piano
        int seed_partita
        float tempo
        text stato_giocatore_JSON
        int stanza_corrente
        text stanze_visitate_JSON
        datetime updated_at
    }
    
    run_history {
        int id PK
        int profilo_id FK
        string personaggio
        int seed_partita
        boolean vittoria
        int piano_raggiunto
        int uccisioni
        float tempo
        datetime data
    }
    
    schema_version {
        int version PK "= 4"
    }
```

### API Repository (`salvataggio.py`)

```mermaid
classDiagram
    class SalvataggioAPI {
        +carica() -> dict
        +salva_partita(profilo_id, piano, seed, tempo, stato_giocatore, stanza, stanze_visitate)
        +carica_partita(profilo_id) -> dict|None
        +registra_partita(profilo_id, personaggio, seed, vittoria, piano, uccisioni, tempo)
        +crea_profilo(nome) -> int|None
        +get_profili() -> list[dict]
        +seleziona_profilo(nome) -> int|None
        +vittorie_per_personaggio(profilo_id) -> dict
        +migra_da_json() -> bool
    }
    
    class Database {
        -conn: sqlite3.Connection
        -_init_schema()
        -_migrate_from_json()
        +execute(sql, params)
        +fetchone(sql, params)
        +fetchall(sql, params)
    }
    
    SalvataggioAPI ..> Database : usa
```

---

## 8. Audio — Sintesi da Codice (Zero Asset Esterni)

```mermaid
flowchart LR
    subgraph "audio.py"
        A[tratto(freq, durata, onda)\n→ array float32 -1.0..1.0]
        B[sintetizza(nome, **params)\n→ lookup table 20+ effetti]
        C[sintetizza_musica()\n→ loop 4 accordi + arpeggio]
        D[inizializza()\n→ pygame.mixer + cache dict]
        E[suona(nome)\n→ Sound da cache → play]
        F[avvia_musica()\n→ Music loop -1]
        G[cambia_muto()\n→ toggle volume 0.0/1.0]
    end
    
    A --> B
    B --> D
    C --> D
    D --> E
    D --> F
    E --> G
    F --> G
    
    note right of A
        Onde supportate:
        - sine (pura)
        - square (retro)
        - saw (aggressiva)
        - noise (esplosioni)
        - ADSR envelope
    end note
```

---

## 9. Grafica — Sprite Pixel Art da Griglie Caratteri

```mermaid
flowchart TD
    A[SPRITE dict\nchiave → lista stringhe\n'█░░\n░█░\n░░█'] --> B[TAVOLOZZA dict\nchar → RGB\n'█': (255,255,255)\n'░': (100,100,100)]
    B --> C[grafica._build_sprites()\nall'avvio modulo]
    C --> D[pygame.Surface\nper sprite + tinta]
    D --> E[Cache _SPRITE_CACHE\n{chiave: {tinta: Surface}}]
    E --> F[disegna_stanza(surface, camera, stanza)\n- cache sfondo stanza\n- BLEND_RGBA_SUB per luci\n- macchie nemici\n- HUD pixel art]
    
    style A fill:#f3e5f5
    style F fill:#e1f5fe
```

---

## 10. Sinergie Oggetti — Sistema a Combinazioni

```mermaid
graph LR
    subgraph "15 Oggetti Passivi (OGGETTI)"
        O1[Falco\n+danno]
        O2[Lente\n+gittata]
        O3[Cuore\n+vita max]
        O4[Stivale\n+velocità]
        O5[Clessidra\n-cadenza]
        O6[Pietra_affilata\n+danno critico]
        O7[Piuma\n+velocità movimento]
        O8[Elmo\n+resistenza]
        O9[...altri 7]
    end
    
    subgraph "6 Sinergie (SINERGIE)"
        S1[Cecchino\nFalco + Lente\n→ proiettili istantanei]
        S2[Berserker\nCuore + Pietra_affilata\n→ danno × vita mancante]
        S3[Vento\nStivale + Piuma\n→ scatto gratuito]
        S4[Titano\nCuore + Elmo\n→ immunità knockback]
        S5[Assassino\nFalco + Clessidra\n→ critico garantito]
        S6[Arcangelo\nLente + Elmo\n→ scudo auto]
    end
    
    O1 --> S1
    O2 --> S1
    O3 --> S2
    O6 --> S2
    O4 --> S3
    O7 --> S3
    O3 --> S4
    O8 --> S4
    O1 --> S5
    O5 --> S5
    O2 --> S6
    O8 --> S6
    
    note right of S1
        Attivazione:
        - applica_effetti() somma bonus
        - attiva_sinergie() controlla combinazioni
        - Ogni sinergia UNA SOLA VOLTA per partita
        - Flag in giocatore.sinergie_attivate[set]
    end note
```

---

## 11. Testing — Struttura 62 Test

```mermaid
graph TD
    test[test_verifica.py\nunittest.TestCase]
    
    test --> DB[TestDatabase\n- schema_v4_created\n- wal_mode_enabled\n- migration_json_to_sqlite\n- profile_crud\n- save_game_roundtrip\n- run_history_append\n- vittorie_per_personaggio]
    
    test --> Shop[TestNegozio\n- shop_generates_2_items\n- shop_prices_match_PREZZI\n- shop_heart_only_if_not_full_hp\n- buy_removes_from_shop]
    
    test --> Items[TestOggetti\n- all_15_objects_exist\n- synergy_trigger_once\n- synergy_effects_applied\n- raccoglibile_prezzo_corretto]
    
    test --> Audio[TestAudio\n- sintetizza_returns_array\n- waveform_length_correct\n- music_loop_flag\n- mute_toggle]
    
    test --> Seed[TestSeedInput\n- same_seed_same_dungeon\n- seed_range_0_to_999999999\n- CampoTesto_input_validation]
    
    test --> Grafica[TestGrafica\n- sprite_cache_populated\n- palette_lookup_works\n- blend_mode_correct]
    
    test --> Char[TestPersonaggi\n- 4_characters_unlocked\n- mastery_after_2_wins\n- ability_cooldowns\n- stat_differences]
    
    test --> Combat[TestSfida\n- damage_calculation\n- invulnerability_frames\n- knockback_vector\n- boss_phase_transitions]
    
    test --> FB[TestFeedback\n- flash_damage_duration\n- screen_shake_intensity\n- particle_spawn]
    
    test --> Misc[TestBotolaBilanciamentoCompendio\n- hatch_opens_after_boss\n- difficulty_scaling_per_floor\n- compendio_shows_all_entries]
```

---

## 12. Domande Tipiche Esame — Risposte Pronte

### Q: "Cosa significa `self._hitbox_moltiplicatore`?"

> **Risposta:** È un attributo **interno** (convenzione `_single_underscore`). Indica che è "protetto": serve solo ai metodi della classe `Entita` e sottoclassi (`Giocatore`, `Nemico`, `Boss`). Non fa parte dell'API pubblica. In `rect` (property) viene usato per calcolare l'hitbox ridotta (es. 0.7 = 70% dello sprite) per collisioni più "perdonabili".

### Q: "Differenza tra `self.rect` e `self.rect_sprite`?"

> **Risposta:** Entrambi sono **`@property`** (getter calcolati, non attributi memorizzati).
> - `self.rect` → **Hitbox** per collisioni: dimensioni `dimensione * _hitbox_moltiplicatore`, centrata su `pos` + `_hitbox_offset_y` (spesso offset piedi).
> - `self.rect_sprite` → **Rettangolo grafico** per disegno: sempre `dimensione × dimensione`, centrato su `pos` esatto.

### Q: "Perché `@property` su `vivo` invece di `self.vita > 0` ovunque?"

> **Risposta:** **Incapsulamento**. Se domani cambi la logica (es. `vita <= 0` ma `immortale == True`), cambi solo il getter. Evita duplicazione logica (`self.vita > 0` sparso in 20 punti). È read-only: non puoi fare `entita.vivo = False` (errore `AttributeError`).

### Q: "A cosa serve `@classmethod` in `Entita.toggle_debug_hitbox()`?"

> **Risposta:** Modifica **stato di classe** (`_debug_hitbox`), condiviso da **tutte le istanze** di `Entita` e sottoclassi. Chiamata come `Entita.toggle_debug_hitbox()` o `Giocatore.toggle_debug_hitbox()` — stessa variabile di classe. Non serve `self` (istanza).

### Q: "Come funziona `crea_nemico(tipo, x, y, piano)`?"

> **Risposta:** **Factory Method**. Mappa stringa `tipo` → classe concreta (`Nemico`, `Tiratore`, `Caricatore`, `Boss`). Applica **scaling per piano**: `vita *= 1.4^piano`, `velocita *= 1.1^piano`. Restituisce istanza polimorfica (tutte sottoclassi `Nemico` → `Entita`).

### Q: "Cosa fa `BLEND_RGBA_SUB` in `grafica.disegna_stanza()`?"

> **Risposta:** **Blend mode sottrattivo** di Pygame. `surface.blit(light_surface, pos, special_flags=BLEND_RGBA_SUB)` sottrae i valori RGB → crea **ombre/luci dinamiche**. Usato per: luci intorno al giocatore, macchie sangue nemici, fade-in/out stanze. Più performante di shader per pixel art 2D.

### Q: "Come gestite la migrazione JSON → SQLite?"

> **Risposta:** In `Database.__init__()` → `_migrate_from_json()`. Se esistono `salvataggio.json` e `partita.json` (vecchio formato v1), li legge, importa in SQLite v4, poi li rinomina `.bak`. Idempotente: se SQLite ha già dati, salta. `schema_version` table traccia versione (attuale = 4).

### Q: "Perché 62 test e non pytest?"

> **Risposta:** Requisito esame: **`unittest` standard library** (zero dipendenze esterne). `test_verifica.py` gira con `python -m unittest` su qualsiasi Python 3.10+. Copre: DB (7), Negozio (4), Oggetti/Sinergie (5), Audio (4), Seed/Input (4), Grafica (3), Personaggi (5), Combattimento (6), Feedback (4), Bilanciamento/Compendio (10) = **62 test**.

---

## 13. Cheatsheet Comandi Presentazione

```bash
# Esegui gioco
cd echoes_of_the_crypt
python main.py

# Esegui test (tutti)
python -m unittest test_verifica -v

# Esegui solo test database
python -m unittest test_verifica.TestDatabase -v

# Build eseguibile (PyInstaller)
pyinstaller --onefile --windowed --add-data "grafica.py;." --add-data "audio.py;." main.py

# Debug hitbox (in gioco: tasto F3 o H)
```

---

## 14. Diagramma Sequenza — Avvio Partita

```mermaid
sequenceDiagram
    participant User
    participant main
    participant Gioco
    participant Salvataggio
    participant Database
    participant Dungeon
    participant Giocatore
    
    User->>main: python main.py
    main->>Gioco: Gioco()
    Gioco->>Salvataggio: carica()
    Salvataggio->>Database: SELECT * FROM profiles
    Database-->>Salvataggio: lista profili
    Salvataggio-->>Gioco: dict profili + stats
    Gioco->>Gioco: stato = "menu"
    loop Game Loop 60 FPS
        Gioco->>Gioco: gestisci_eventi()
        Gioco->>Gioco: aggiorna(dt)
        Gioco->>Gioco: disegna(screen)
    end
    User->>Gioco: Seleziona "Nuova partita"
    Gioco->>Gioco: scelta_personaggio()
    User->>Gioco: Sceglie Viandante
    Gioco->>Gioco: nuova_partita(seed=12345)
    Gioco->>Dungeon: Dungeon(piano=1, seed)
    Dungeon->>Dungeon: random_walk + BFS + ruoli
    Gioco->>Giocatore: Giocatore(viandante, x, y)
    Gioco->>Gioco: stato = "gioco"
```

---

*Generato per presentazione esame Echoes of the Crypt v1.5 — 30/11/2026*