# C# — Classi con Validazione, Enum, Object Initializer (07/04/2026)

**Cartella:** `C#/07-04-2026/` · commit 07/04/2026.

---

## Progetti della lezione

| Progetto | Classi | Concetti chiave |
|---|---|---|
| `ClasseEmail` | `Email`, `Priorità` (enum) | Proprietà con **validazione nel setter**, costruttore con parametri opzionali, `DateTime?`, enum |
| `ClasseProdotto` | `Prodotto` | **Object initializer**, metodi di stato, override `ToString()`, formattazione output |

---

## `ClasseEmail` — Validazione nei property setter

```csharp
internal enum Priorità { BASSA, NORMALE, ALTA }

internal class Email
{
    // Backing fields privati
    private string _da = string.Empty;
    private string _a = string.Empty;
    private string _cc = string.Empty;
    private string _bcc = string.Empty;

    // Proprietà con VALIDAZIONE nel setter
    public string DA
    {
        get => _da;
        set
        {
            if (!string.IsNullOrEmpty(value) && (value.Contains(",") || value.Contains(";")))
                throw new ArgumentException("DA può contenere solo un indirizzo email");
            _da = value;
        }
    }

    public string A { get => _a; set { /* stessa validazione */ _a = value; } }
    public string CC { get => _cc; set { /* stessa validazione */ _cc = value; } }
    public string BCC { get => _bcc; set { /* stessa validazione */ _bcc = value; } }

    // Proprietà semplici (auto-implemented)
    public string Oggetto { get; set; } = string.Empty;
    public string Messaggio { get; set; } = string.Empty;
    public DateTime? Data { get; set; }           // Nullable: data opzionale
    public Priorità Priorità { get; set; }        // Enum

    // Costruttore con parametri opzionali (default values)
    public Email(string da, string a, string cc = "", string bcc = "",
                 string oggetto = "", string messaggio = "",
                 DateTime? data = null, Priorità priorità = Priorità.NORMALE)
    {
        DA = da;        // Passa attraverso il setter → validazione!
        A = a;
        CC = cc;
        BCC = bcc;
        Oggetto = oggetto;
        Messaggio = messaggio;
        Data = data ?? DateTime.Now;  // Coalescing null: se null usa Now
        Priorità = priorità;
    }

    public override string ToString() => $"DA: {DA}\nA: {A}\nCC: {CC}\nBCC: {BCC}\nOggetto: {Oggetto}\nMessaggio: {Messaggio}\nData: {Data:dd/MM/yyyy HH:mm}\nPriorità: {Priorità}";
}
```

### Punti chiave

| Concetto | Esempio |
|---|---|
| **Validazione nel setter** | `set { if (value.Contains(",")) throw ...; _da = value; }` — blocca input non valido **sia da costruttore che da assegnazione diretta** |
| **Backing field esplicito** | `private string _da` + property `DA` — necessario per logica custom nel `set` |
| **Parametri opzionali** | `string cc = ""` — chiamabile come `new Email("a@b.com", "c@d.com")` o con tutti i campi |
| **Null-coalescing `??`** | `data ?? DateTime.Now` — default se `null` |
| **`DateTime?` (nullable)** | `DateTime? Data` — data opzionale, distingue "non impostata" da "impostata a mezzanotte" |
| **Enum come tipo proprietà** | `Priorità Priorità` — type-safe, solo valori `BASSA/NORMALE/ALTA` |
| **Eccezione semantica** | `ArgumentException` per violazione regola business (non `Exception` generica) |

---

## `ClasseProdotto` — Object Initializer e metodi di business

```csharp
internal class Prodotto
{
    // Auto-implemented properties
    public int Codice { get; set; }
    public string Denominazione { get; set; }
    public string Descrizione { get; set; }
    public double Prezzo { get; set; }
    public int Giacenza { get; set; }

    // Metodi di stato (business logic)
    public bool GiacenzaBassa() => Giacenza >= 1 && Giacenza <= 9;
    public bool InScortaOvvero() => Giacenza >= 10;
    public bool EsauritoOvvero() => Giacenza == 0;
    public double CalcolaValoreScorta() => Prezzo * Giacenza;

    // Output formattato
    public void StampaLineare() => Console.WriteLine($"[{Codice}] {Denominazione} - €{Prezzo:F2} - Qty: {Giacenza}");
    public void StampaDettaglio()
    {
        Console.WriteLine($"Codice: {Codice}");
        Console.WriteLine($"Nome: {Denominazione}");
        Console.WriteLine($"Descrizione: {Descrizione}");
        Console.WriteLine($"Prezzo: €{Prezzo:F2}");
        Console.WriteLine($"Giacenza: {Giacenza} unità");
        Console.WriteLine($"Stato: {GetStockStatusDetail()}");
    }

    private string GetStockStatusDetail() => EsauritoOvvero() ? "ESAURITO" : GiacenzaBassa() ? "BASSA GIACENZA" : "DISPONIBILE";

    public override string ToString() => $"Prodotto: {Denominazione} (cod. {Codice}) - Prezzo: €{Prezzo:F2} - Disponibilità: {Giacenza} pz";
}
```

### Main: **Object Initializer** syntax

```csharp
static void Main()
{
    // Object initializer: imposta proprietà DOPO new(), SENZA costruttore dedicato
    Prodotto prodotto1 = new Prodotto
    {
        Codice = 101,
        Denominazione = "Laptop",
        Descrizione = "Laptop ad alte prestazioni per professionisti",
        Prezzo = 1299.99,
        Giacenza = 5
    };

    Prodotto prodotto2 = new Prodotto
    {
        Codice = 102,
        Denominazione = "Mouse",
        Descrizione = "Mouse wireless ergonomico",
        Prezzo = 29.99,
        Giacenza = 0
    };

    // Uso metodi
    prodotto1.StampaLineare();
    prodotto1.StampaDettaglio();
    Console.WriteLine(prodotto1.ToString());
    Console.WriteLine($"Bassa giacenza: {prodotto1.GiacenzaBassa()}");
    Console.WriteLine($"Valore scorta: €{prodotto1.CalcolaValoreScorta():F2}");
}
```

### Punti chiave

| Concetto | Esempio |
|---|---|
| **Object Initializer** | `new Prodotto { Prop = val, ... }` — non richiede costruttore con parametri, leggibile, ordina proprietà liberamente |
| **Metodi booleani di stato** | `GiacenzaBassa()`, `InScortaOvvero()`, `EsauritoOvvero()` — incapsulano logica business, riutilizzabili |
| **Metodo calcolo derivato** | `CalcolaValoreScorta()` → `Prezzo * Giacenza` — niente campo `ValoreScorta` duplicato |
| **Helper `private`** | `GetStockStatusDetail()` — logica condivisa tra `StampaDettaglio()` e metodi booleani |
| **Formattazione composita** | `$"{Prezzo:F2}"` (2 decimali), `$"{Data:dd/MM/yyyy HH:mm}"` |
| **Expression-bodied methods** | `public bool GiacenzaBassa() => Giacenza >= 1 && Giacenza <= 9;` — conciso per one-liner |

---

## Confronto: Costruttore vs Object Initializer

| Aspetto | Costruttore (`ClasseEmail`) | Object Initializer (`ClasseProdotto`) |
|---|---|---|
| **Validazione** | Nel setter (chiamato da costruttore) | Solo se setter ha logica; altrimenti **nessuna** |
| **Obbligatorietà campi** | Imposta via parametri `required` (C# 11+) o validazione manuale | Niente — tutte proprietà opzionali |
| **Leggibilità** | Buona per pochi parametri | Migliore per molti parametri (nomi espliciti) |
| **Immutabilità** | Facile (`init` o `readonly` backing field) | Difficile (richiede `init` + costruttore) |
| **Uso tipico** | Entità con invarianti forti (Email, Persona) | DTO, configurazione, oggetti dati semplici |

---

## Domande di richiamo

1. In `Email`, la validazione `value.Contains(",")` è nel **setter**. Cosa succede se si fa `email.DA = "a@b.com, c@d.com"` dopo la costruzione?
2. Perché `Data` è `DateTime?` (nullable) invece di `DateTime` con `DateTime.MinValue` come default?
3. In `Prodotto`, `GiacenzaBassa()`, `InScortaOvvero()`, `EsauritoOvvero()` sono **mutuamente esclusive**? Cosa succede se `Giacenza = -5`?
4. Qual è la differenza tra `get; set;` (auto-property) e `get { return _field; } set { _field = value; }` (backing field esplicito)?
5. In `Email`, il costruttore chiama `DA = da;`. Passa attraverso il setter? Perché è importante?
6. `Priorità` è un `enum`. Perché non usare `string` con valori `"BASSA"`, `"NORMALE"`, `"ALTA"`?
7. In `Prodotto`, `CalcolaValoreScorta()` non salva il risultato in un campo. Perché?

<details><summary>Risposte</summary>

1. **Sì, la validazione scatta**: il setter viene chiamato **ogni volta** che si assegna la proprietà, non solo nel costruttore. L'eccezione `ArgumentException` viene lanciata ugualmente.
2. `DateTime?` distingue semanticamente **"non impostata"** (`null`) da **"impostata a una data specifica"** (anche `DateTime.MinValue`). Con `MinValue` non sapresti se l'utente ha davvero messo quella data o è il default.
3. **No, non sono mutualmente esclusive** per `Giacenza < 0`: tutte e tre restituirebbero `false`. Il codice assume `Giacenza >= 0` (invarianza non enforzata). Meglio validare nel setter `Giacenza` (`if (value < 0) throw...`).
4. **Auto-property**: compiler genera backing field nascosto, niente logica custom. **Backing field esplicito**: tu controlli `get`/`set`, puoi aggiungere validazione, logging, lazy init, notifiche (`INotifyPropertyChanged`).
5. **Sì, passa attraverso il setter**. È **fondamentale**: la validazione viene eseguita **anche** per i valori passati al costruttore. Senza questo, `new Email("a@b.com,c@d.com", "x@y.com")` bypasserebbe il controllo.
6. **Enum = type safety**: compilatore impedisce `Priorità = "URGENTE"` (stringa qualsiasi). Intellisense mostra solo valori validi. `switch` su enum è exhaustive (compilatore avvisa se manca un case). Performance: enum è `int` sotto il cofano.
7. **Derivato, non memorizzato**: `ValoreScorta = Prezzo * Giacenza` cambia se cambia `Prezzo` o `Giacenza`. Salvarlo creerebbe **inconsistenza** (dato duplicato). Regola: *non memorizzare ciò che si può calcolare*.
</details>