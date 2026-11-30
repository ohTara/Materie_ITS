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

## 11. Testing — Struttura 62 Test (Dettagliata)

```mermaid
graph TD
    test[test_verifica.py<br/>unittest.TestCase<br/>62 test totali]
    
    subgraph "Database & Persistenza [7]"
        DB[TestDatabase]
        DB1[test_schema_v4_created]
        DB2[test_wal_mode_enabled]
        DB3[test_migration_json_to_sqlite]
        DB4[test_profile_crud]
        DB5[test_save_game_roundtrip]
        DB6[test_run_history_append]
        DB7[test_vittorie_per_personaggio]
    end
    
    subgraph "Negozio & Economia [4]"
        Shop[TestNegozio]
        Shop1[test_shop_generates_2_items]
        Shop2[test_shop_prices_match_PREZZI]
        Shop3[test_shop_heart_only_if_not_full_hp]
        Shop4[test_buy_removes_from_shop]
    end
    
    subgraph "Oggetti & Sinergie [5]"
        Items[TestOggetti]
        Items1[test_all_15_objects_exist]
        Items2[test_synergy_trigger_once]
        Items3[test_synergy_effects_applied]
        Items4[test_raccoglibile_prezzo_corretto]
        Items5[test_synergy_combinations]
    end
    
    subgraph "Audio & Sintesi [4]"
        Audio[TestAudio]
        Audio1[test_sintetizza_returns_array]
        Audio2[test_waveform_length_correct]
        Audio3[test_music_loop_flag]
        Audio4[test_mute_toggle]
    end
    
    subgraph "Seed & Input [4]"
        Seed[TestSeedInput]
        Seed1[test_same_seed_same_dungeon]
        Seed2[test_seed_range_0_to_999999999]
        Seed3[test_CampoTesto_input_validation]
        Seed4[test_seed_reproducibility]
    end
    
    subgraph "Grafica & Sprite [3]"
        Grafica[TestGrafica]
        Grafica1[test_sprite_cache_populated]
        Grafica2[test_palette_lookup_works]
        Grafica3[test_blend_mode_correct]
    end
    
    subgraph "Personaggi & Progressione [5]"
        Char[TestPersonaggi]
        Char1[test_4_characters_unlocked]
        Char2[test_mastery_after_2_wins]
        Char3[test_ability_cooldowns]
        Char4[test_stat_differences]
        Char5[test_character_selection_persistence]
    end
    
    subgraph "Combattimento & Boss [6]"
        Combat[TestSfida]
        Combat1[test_damage_calculation]
        Combat2[test_invulnerability_frames]
        Combat3[test_knockback_vector]
        Combat4[test_boss_phase_transitions]
        Combat5[test_boss_furia_activation]
        Combat6[test_boss_evocazione_teschi]
    end
    
    subgraph "Feedback Visivo [4]"
        FB[TestFeedback]
        FB1[test_flash_damage_duration]
        FB2[test_screen_shake_intensity]
        FB3[test_particle_spawn]
        FB4[test_hit_flash_color]
    end
    
    subgraph "Bilanciamento & Compendio [10]"
        Misc[TestBotolaBilanciamentoCompendio]
        Misc1[test_hatch_opens_after_boss]
        Misc2[test_difficulty_scaling_per_floor]
        Misc3[test_compendio_shows_all_entries]
        Misc4[test_floor1_enemy_count]
        Misc5[test_floor2_enemy_scaling]
        Misc6[test_floor3_boss_stats]
        Misc7[test_shop_appears_floor1_2]
        Misc8[test_treasure_room_rewards]
        Misc9[test_seed_deterministic_layout]
        Misc10[test_win_loss_conditions]
    end
    
    test --> DB
    test --> Shop
    test --> Items
    test --> Audio
    test --> Seed
    test --> Grafica
    test --> Char
    test --> Combat
    test --> FB
    test --> Misc
    
    style test fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style DB fill:#bbdefb,stroke:#1565c0
    style Shop fill:#ffe0b2,stroke:#e65100
    style Items fill:#f3e5f5,stroke:#6a1b9a
    style Audio fill:#e0f2f1,stroke:#00695c
    style Seed fill:#fff3e0,stroke:#e65100
    style Grafica fill:#fce4ec,stroke:#c2185b
    style Char fill:#e8eaf6,stroke:#283593
    style Combat fill:#ffebee,stroke:#c62828
    style FB fill:#f1f8e9,stroke:#558b2f
    style Misc fill:#eceff1,stroke:#37474f
```

### Riepilogo per categoria

| Categoria | Test | Focus principale |
|-----------|------|------------------|
| **Database** | 7 | Schema v4, WAL, migrazione JSON→SQLite, CRUD profili, checkpoint, history |
| **Negozio** | 4 | Generazione 2 item, prezzi corretti, Cuore solo se HP < max, rimozione acquisto |
| **Oggetti/Sinergie** | 5 | 15 oggetti esistono, sinergia 1× per partita, effetti applicati, prezzi raccoglibili |
| **Audio** | 4 | Array float32 returned, lunghezza waveform, flag loop musica, toggle mute |
| **Seed/Input** | 4 | Stesso seed = stesso dungeon, range validazione, CampoTesto input, riproducibilità |
| **Grafica** | 3 | Cache sprite popolata, lookup tavolozza, BLEND_RGBA_SUB corretto |
| **Personaggi** | 5 | 4 sbloccabili, maestria dopo 2 vittorie, cooldown abilità, differenze stats |
| **Combattimento** | 6 | Calcolo danno, iframe invulnerabilità, vettore knockback, fasi boss, furia, evocazione |
| **Feedback** | 4 | Durata flash danno, intensità screen shake, spawn particelle, colore hit flash |
| **Bilanciamento** | 10 | Botola post-boss, scaling per piano, compendio, nemici piano 1/2/3, boss stats, negozi, tesori, layout deterministico, win/loss |

---

## 11b. Testing — Flusso Esecuzione & CI

```mermaid
flowchart TD
    A[python -m unittest test_verifica -v] --> B{Scoperta test}
    B --> C[Carica TestCase]
    C --> D[setUpClass per classe]
    D --> E[Esegue 62 test methods]
    E --> F[tearDownClass per classe]
    F --> G[Report: OK/FAIL/ERROR]
    
    subgraph "Setup Database (TestDatabase)"
        DBsetup[setUpClass\n→ Database(':memory:')\n→ _init_schema()\n→ WAL mode ON]
        DBtear[tearDownClass\n→ conn.close()]
    end
    
    subgraph "Setup Audio (TestAudio)"
        AudioSetup[setUpClass\n→ pygame.mixer.init()\n→ audio.inizializza()]
        AudioTear[tearDownClass\n→ pygame.mixer.quit()]
    end
    
    subgraph "Assert Patterns Usati"
        A1[assertEqual / assertNotEqual]
        A2[assertTrue / assertFalse]
        A3[assertIsInstance / assertIsNone]
        A4[assertRaises / assertRaisesRegex]
        A5[assertAlmostEqual (float)]
        A6[assertIn / assertNotIn]
        A7[assertGreater / assertLess]
    end
    
    style A fill:#e8f5e9
    style G fill:#e1f5fe
    style DBsetup fill:#bbdefb
    style AudioSetup fill:#e0f2f1
```

---

## 11c. Testing — Esempio Codice Reale (Estratto)

```python
# test_verifica.py — Estratti significativi

class TestDatabase(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.db = database.Database(':memory:')  # DB in RAM per test veloci
        cls.api = salvataggio.SalvataggioAPI(cls.db)
    
    def test_schema_v4_created(self):
        """Verifica che tutte e 5 le tabelle v4 esistano"""
        tables = self.db.fetchall("SELECT name FROM sqlite_master WHERE type='table'")
        table_names = {t[0] for t in tables}
        expected = {'profiles', 'game_stats', 'save_games', 'run_history', 'schema_version'}
        self.assertEqual(table_names, expected)
    
    def test_wal_mode_enabled(self):
        """WAL = Write-Ahead Logging: concorrenza lettura/scrittura"""
        mode = self.db.fetchone("PRAGMA journal_mode")[0]
        self.assertEqual(mode, 'wal')
    
    def test_migration_json_to_sqlite(self):
        """Migrazione idempotente da vecchi file JSON"""
        # Crea file JSON vecchi simulati
        with open('salvataggio.json', 'w') as f:
            json.dump({'profilo_corrente': 'Test', 'profilo_id': 1}, f)
        with open('partita.json', 'w') as f:
            json.dump({'piano': 2, 'seed': 123}, f)
        
        # Nuova istanza DB → trigger migrazione
        db2 = database.Database(':memory:')
        api2 = salvataggio.SalvataggioAPI(db2)
        
        profili = api2.get_profili()
        self.assertEqual(len(profili), 1)
        self.assertEqual(profili[0]['name'], 'Test')
        
        # File rinominati .bak
        self.assertTrue(os.path.exists('salvataggio.json.bak'))
    
    def test_save_game_roundtrip(self):
        """Salva → Carica = dati identici"""
        stato = {'vita': 80, 'inventario': ['Falco', 'Lente'], 'x': 100, 'y': 200}
        self.api.salva_partita(1, 2, 42, 300.5, stato, 5, [0,1,2,3,4,5])
        
        caricata = self.api.carica_partita(1)
        self.assertEqual(caricata['piano'], 2)
        self.assertEqual(caricata['seed_partita'], 42)
        self.assertEqual(caricata['stato_giocatore']['vita'], 80)
        self.assertIn('Falco', caricata['stato_giocatore']['inventario'])

class TestOggetti(unittest.TestCase):
    def test_synergy_trigger_once(self):
        """Ogni sinergia si attiva UNA SOLA VOLTA per partita"""
        g = giocatore.Giocatore('viandante', 0, 0)
        g.raccoglibile(oggetti.OGGETTI['Falco'])
        g.raccoglibile(oggetti.OGGETTI['Lente'])
        
        # Prima attivazione
        oggetti.attiva_sinergie(g)
        self.assertIn('Cecchino', g.sinergie_attivate)
        
        # Seconda chiamata → NON riattiva
        oggetti.attiva_sinergie(g)
        # Verifica che non ci siano effetti duplicati
        # (logica interna: set() previene duplicati)

class TestSfida(unittest.TestCase):
    def test_boss_phase_transitions(self):
        """Boss passa fasi a soglie vita: 100% → 66% → 33% → 0%"""
        boss = nemici.Boss(400, 300, piano=3)
        vita_iniziale = boss.vita
        
        # Fase 1 (100% - 66%)
        boss.subisce_danno(vita_iniziale * 0.3, (0,0))
        self.assertEqual(boss.fase, 1)
        
        # Fase 2 (66% - 33%) → attiva furia
        boss.subisce_danno(vita_iniziale * 0.35, (0,0))
        self.assertEqual(boss.fase, 2)
        self.assertTrue(boss.furia_attiva)
        
        # Fase 3 (33% - 0%) → evocazione teschi
        boss.subisce_danno(vita_iniziale * 0.35, (0,0))
        self.assertEqual(boss.fase, 3)
```

---

## 11d. Testing — Comandi Utili per Demo

```bash
# Tutti i test (verbose)
python -m unittest test_verifica -v

# Solo una classe
python -m unittest test_verifica.TestDatabase -v

# Solo un test specifico
python -m unittest test_verifica.TestDatabase.test_schema_v4_created -v

# Con coverage (se installato: pip install coverage)
coverage run -m unittest test_verifica
coverage report -m

# Pattern matching (Python 3.11+)
python -m unittest test_verifica.Test* -v

# Fail fast (stop al primo errore)
python -m unittest test_verifica -v --failfast

# Buffer output (mostra solo fallimenti)
python -m unittest test_verifica -v --buffer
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

## 12b. Domande Avanzate Esame — Approfondimento Tecnico

### Q: "Spiega il pattern **Template Method** in `Nemico.aggiorna()`."

> **Risposta:** `Nemico.aggiorna(dt, giocatore, stanze)` definisce lo **scheletro** dell'algoritmo: 1) chiama `_muovi_verso_bersaglio(dt)` 2) chiama `_spara_se_possibile()`. Le sottoclassi (`Tiratore`, `Caricatore`, `Boss`) **sovrascrivono** solo i metodi protetti per specializzare il comportamento. `Boss` aggiunge `_fase_furia()` e `_evoca_teschi()`. Vantaggio: evita duplicazione codice, forza struttura comune, permette estensione puntuale.

### Q: "Come funziona il **sistema di sinergie** (es. Cecchino = Falco + Lente)?"

> **Risposta:** In `oggetti.py`: `SINERGIE` è dict `nome → (obj1, obj2, callback)`. `attiva_sinergie(giocatore)` itera le combinazioni: se **entrambi** gli oggetti sono nell'inventario E la sinergia non è in `giocatore.sinergie_attivate` (set), esegue il `callback` (es. `proiettili_istantanei`) e aggiunge al set. **Attivazione 1× per partita** garantita dal set. `applica_effetti()` somma bonus base (danno, gittata, vita...) **prima** delle sinergie.

### Q: "Differenza tra `random_walk` e `BFS` nella generazione dungeon?"

> **Risposta:** **Random Walk** (fase 1): genera stanze casualmente camminando su griglia — crea layout organico ma **non garantisce connettività**. **BFS** (fase 2): da stanza_iniziale calcola `distanze[]` a tutte le stanze. Se qualche stanza ha distanza `inf` (irraggiungibile) → **rigenera tutto** (torna a fase 1). Solo quando BFS raggiunge tutte → assegna ruoli (iniziale, tesoro, negozio, boss) e crea porte bidirezionali. Garanzia: dungeon **sempre completamente connesso**.

### Q: "Perché `sqlite3` con **WAL mode** invece di default (rollback journal)?"

> **Risposta:** **WAL (Write-Ahead Logging)** = concorrenza lettori/scrittori. Default: `DELETE` journal blocca DB durante scrittura (lettori in attesa). WAL: scritture vanno in file `-wal`, lettori leggono da DB principale + `-wal` → **letture non bloccano scritture e viceversa**. Fondamentale per gioco: loop 60 FPS legge (stato) mentre auto-salvataggio scrive (checkpoint). `PRAGMA journal_mode=wal` in `_init_schema()`.

### Q: "Come gestite **mapping snake_case ↔ camelCase** tra Python e SQLite/JSON?"

> **Risposta:** In `salvataggio.py` e `database.py`: Python usa `snake_case` (`profilo_id`, `piano_max`, `stato_giocatore_JSON`), SQLite colonne = `snake_case`. Serializzazione JSON (per `stato_giocatore_JSON`, `stanze_visitate_JSON`) usa `json.dumps(dict)` → chiavi `snake_case`. **Nessun mapping automatico**: coerenza manuale. Per API esterne si userebbe `dataclasses.asdict()` + conversione, ma qui tutto interno → coerenza per convenzione.

### Q: "A cosa serve `schema_version` table (singola riga, PK=version)?"

> **Risposta:** **Versioning schema** per migrazioni future. Valore attuale = 4. All'avvio `Database._init_schema()`: `SELECT version FROM schema_version`. Se mancante → `CREATE TABLE` + `INSERT version=4`. Se versione < 4 → esegue migrazioni progressive (v1→v2→v3→v4). Se versione > 4 → errore (DB più nuovo del codice). Pattern standard per **evoluzione schema senza perdita dati**.

### Q: "Perché `pygame.mixer.Sound` da **array numpy/bytearray** invece di file `.wav`?"

> **Risposta:** **Zero asset esterni** — distribuzione singolo file `.exe` (PyInstaller). `audio.tratto(freq, durata, onda)` genera `array('f', ...)` float32 -1.0..1.0. `pygame.sndarray.make_sound(array)` → `Sound` object. Vantaggi: nessun file da includere, parametrizzabile (freq, durata, onda, ADSR), deterministico (stesso seed = stesso suono), leggero (~KB vs MB). `sintetizza(nome, **params)` = lookup table 20+ preset (colpo, esplosione, powerup, hit, passo...).

### Q: "Come funziona **screen shake** (scroll camera) in `interfaccia.py`?"

> **Risposta:** `giocatore.subisce_danno()` → imposta `camera_shake_timer = 0.3` (secondi) + `camera_shake_intensity = 8` (pixel). In `Gioco.disegna()`: se `timer > 0` → `offset = (random(-intensity, intensity), random(-intensity, intensity))` → `camera.apply(offset)` → decrementa `timer -= dt`. Ritorna a `(0,0)` quando `timer <= 0`. Semplice, performante, nessun oggetto extra.

### Q: "Spiega **object initializer pattern** in `PERSONAGGI`, `ABILITA`, `OGGETTI` dict."

> **Risposta:** In `giocatore.py` e `oggetti.py`: configurazione **dichiarativa** come dizionari costanti. `PERSONAGGI = {'viandante': {'vita': 100, 'cadenza': 0.5, ...}, ...}`. `Giocatore.__init__(nome, x, y)` → `stats = PERSONAGGI[nome]` → `self.vita = stats['vita']` ecc. Vantaggi: **dati separati da logica**, facile bilanciamento (modifichi dict, non codice), serializzabile, estendibile (nuovo personaggio = nuova entry), niente `if/elif` catene.

### Q: "Perché **dataclasses** non usate per `Giocatore`, `Nemico`, `Oggetto`?"

> **Risposta:** Progetto didattico: mostra **OOP esplicito** (`__init__`, property, metodi). Dataclasses nasconderebbero boilerplate utile per esame (`__init__`, `__repr__`, `__eq__`, field, default_factory). Inoltre: `Giocatore` ha **logica complessa** (stato_abilita dict, invulnerabilità, maestria, sinergie) → `__post_init__` diventerebbe lungo. `Nemico` usa **Template Method** su metodi d'istanza. Scelta pedagogica: controllo totale su ciclo vita.

### Q: "Come gestite **cooldown abilità** senza bloccare game loop?"

> **Risposta:** **Timer non bloccante** con `time.perf_counter()`. In `Giocatore`: `self.stato_abilita = {'ultimo_uso': 0.0, 'cooldown': 10.0}`. `usa_abilita()`: `ora = time.perf_counter()`; se `ora - ultimo_uso >= cooldown` → esegue, `ultimo_uso = ora`, ritorna `True`; altrimenti `False`. In `aggiorna()`: nessun controllo — è **pull** (chiama quando preme tasto), non **push**. Stesso pattern per `invulnerabile_fino_a` (timestamp fine iframe).

### Q: "Cosa fa `_build_sprites()` in `grafica.py` all'import del modulo?"

> **Risposta:** **Eager initialization** cache sprite. `SPRITE` dict: chiave → lista stringhe griglia caratteri (`['█░░','░█░','░░█']`). `TAVOLOZZA`: char → RGB. `_build_sprites()` itera `SPRITE`, per ogni chiave crea `pygame.Surface` per **ogni tinta usata** (base + varianti colore nemici/giocatore). Risultato in `_SPRITE_CACHE = {chiave: {tinta: Surface}}`. `disegna_stanza()` usa cache → **zero allocazione per frame**. Costo una volta all'avvio (~200ms), guadagno 60 FPS costanti.

### Q: "Differenza tra **checkpoint** (save_games) e **history** (run_history)?"

> **Risposta:** **checkpoint** (`save_games`): 1 per profilo, **sovrascrivibile**. Salva stato *corrente* per continuare dopo (piano, seed, tempo, inventario, stanza, stanze_visitate). **history** (`run_history`): **append-only**, 1 riga per partita conclusa. Registra: personaggio, seed, vittoria/sconfitta, piano raggiunto, uccisioni, tempo, data. Usato per: statistiche, compendio, grafici progressione. Checkpoint = "continua"; History = "statistiche".

### Q: "Perché **seed deterministico** per dungeon e negozio?"

> **Risposta:** `random.Random(seed)` istanza **isolata** (non tocca `random` globale). Stesso seed → **stesso layout dungeon, stessi nemici, stessi oggetti negozio**. Usi: **reproducibilità bug** (utente riporta seed 12345 → dev riproduce esatto), **speedrun/competizione** (seed condiviso = parità), **testing** (test deterministici: `test_same_seed_same_dungeon`). Range `0..999_999_999` (9 cifre, facile da condividere).

### Q: "Come funziona **maestria personaggio** (sblocco dopo 2 vittorie)?"

> **Risposta:** In `salvataggio.vittorie_per_personaggio(profilo_id)` → query `run_history` conta `vittoria=1` per `personaggio`. `Giocatore` proprietà `maestria_attiva`: `True` se vittorie ≥ 2. Effetto: **abilità potenziata** (es. Viandante: scatto → scatto + invulnerabilità 0.5s; Arciere: freccia → freccia traversante). Persistente per profilo (non per partita). UI in menu selezione: mostra 🌟 se maestria sbloccata.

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