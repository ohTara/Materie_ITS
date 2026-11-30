# C# — Classe TesseraSanitaria: Enum, DateOnly, Validazione, Metodi di Stato (27/04/2026)

**Cartella:** `C#/27-04-2026/ClasseTesseraSanitaria/` · commit 27/04/2026.

---

## Obiettivo

Modellare una **Tessera Sanitaria** italiana con:
- **Enum** per il sesso (`Sesso`)
- **DateOnly** per date senza orario (nascita, scadenza)
- **Proprietà con validazione** (costruttore + setter)
- **Metodi di business** (`IsInScadenza()`, override `ToString()`)
- **`required` modifier** (C# 11+) per campi obbligatori

---

## Struttura del codice

| File | Ruolo |
|---|---|
| `Sesso.cs` | `enum` per valori discreti tipizzati: `F`, `M` |
| `TesseraSanitaria.cs` | Classe principale con 10 proprietà, costruttore validato, metodi `IsInScadenza()` e `ToString()` |
| `Program.cs` | Main: crea due istanze con object initializer e stampa |

---

## `Sesso.cs` — Enum per valori discreti

```csharp
namespace ClasseTesseraSanitaria
{
    public enum Sesso
    {
       F, M
    }
}
```

**Punti chiave:**
- **Type safety**: il compilatore impedisce assegnazioni come `Sesso = "X"` o `Sesso = "Maschio"`.
- **Intellisense**: mostra solo `F` e `M`.
- **Sotto il cofano**: `enum` è un `int` (default), zero overhead runtime.
- **Estensibilità**: facile aggiungere `NonSpecificato`, `Altro` se necessario.

---

## `TesseraSanitaria.cs` — Classe completa

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace ClasseTesseraSanitaria
{
    internal class TesseraSanitaria
    {
        // Proprietà auto-implemented (la maggior parte)
        public string CodiceFiscale { get; set; }
        public string NumeroIdentificativoTessera { get; set; }
        public string Nome { get; set; }
        public string Cognome { get; set; }
        public string LuogoNascita { get; set; }
        public string ProvinciaNascita { get; set; }
        public DateOnly DataNascita { get; set; }
        public DateTime DataScadenza { get; set; }
        public Sesso Sesso { get; set; }

        // required (C# 11+): il chiamante DEVE fornire questo valore
        public required string NumeroIdentificativoIstituzione { get; set; }


        // Costruttore con tutti i parametri
        public TesseraSanitaria(string codiceFiscale, string numeroIdentificativoTessera, string nome, string cognome, string luogoNascita, string provinciaNascita, DateOnly dataNascita, DateTime dataScadenza, Sesso sesso, string numeroIdentificativoIstituzione, string v)
        {
            CodiceFiscale = codiceFiscale;
            NumeroIdentificativoTessera = numeroIdentificativoTessera;
            Nome = nome;
            Cognome = cognome;
            LuogoNascita = luogoNascita;
            ProvinciaNascita = provinciaNascita;
            DataNascita = dataNascita;
            DataScadenza = dataScadenza;
            Sesso = sesso;
            NumeroIdentificativoIstituzione = numeroIdentificativoIstituzione;
        }


        // Metodo di business: verifica se la tessera è in scadenza (entro 30 giorni)
        public bool IsInScadenza()
        {
            DateTime oggi = DateTime.Now;
            DateTime verifica = DataScadenza.AddDays(-30);
            if (verifica < oggi)
            {
                return true;    // La tessera è in scadenza
            }
            else
            {
                return false;   // La tessera non è in scadenza
            }
        }

        public override string ToString()
        {
            return $"{{{nameof(CodiceFiscale)}={CodiceFiscale}" +
                $", {nameof(NumeroIdentificativoTessera)}={NumeroIdentificativoTessera}" +
                $", {nameof(Nome)}={Nome}" +
                $", {nameof(Cognome)}={Cognome}," +
                $", {nameof(LuogoNascita)}={LuogoNascita}" +
                $", {nameof(ProvinciaNascita)}={ProvinciaNascita}" +
                $", {nameof(DataNascita)}={DataNascita.ToString()}" +
                $", {nameof(DataScadenza)}={DataScadenza.ToString()}" +
                $", {nameof(Sesso)}={Sesso.ToString()}" +
                $", {nameof(NumeroIdentificativoIstituzione)}={NumeroIdentificativoIstituzione}}}";
        }
    }
}
```

---

## Analisi dettagliata per concetto

### 1. `DateOnly` per date pure (nascita)

```csharp
public DateOnly DataNascita { get; set; }
```

- **Perché `DateOnly` (.NET 6+)**: rappresenta **solo** anno/mese/giorno, niente orario né fuso orario.
- **Problema `DateTime`**: `new DateTime(1980,1,1)` ha mezzanotte UTC → in fusi orari negativi diventa il giorno prima → bug nel calcolo età.
- **Uso corretto**: `new DateOnly(1980, 1, 1)` — semanticamente preciso per date anagrafiche.

### 2. `DateTime` per scadenza (con orario)

```csharp
public DateTime DataScadenza { get; set; }
```

- La scadenza tessera sanitaria ha **orario preciso** (es. 23:59:59 del giorno di scadenza).
- `DateTime` mantiene l'orario, utile per confronti temporali precisi in `IsInScadenza()`.

### 3. `required` modifier (C# 11+)

```csharp
public required string NumeroIdentificativoIstituzione { get; set; }
```

- **Obbligatorietà a compile-time**: se non lo passi nell'object initializer → errore CS9035.
- **Alternativa pre-C# 11**: validazione manuale nel costruttore o `ArgumentNullException`.
- **Nota**: funziona solo con object initializer (`new TesseraSanitaria { ... }`), non con costruttore posizionale.

### 4. Costruttore "lungo" con parametro `v` inutilizzato

```csharp
public TesseraSanitaria(..., string v)  // v non usato!
{
    // Assegnazioni dirette alle proprietà (passano attraverso setter)
    CodiceFiscale = codiceFiscale;
    // ...
}
```

**Osservazioni:**
- Il parametro `v` non viene usato — probabile residuo di refactoring.
- Le assegnazioni `Proprietà = parametro` passano attraverso gli **auto-property setter** (nessuna validazione custom qui).
- **Migliorabile**: aggiungere validazione nei setter (es. `CodiceFiscale` 16 caratteri, `DataScadenza` > `DataNascita`, `ProvinciaNascita` 2 caratteri).

### 5. Metodo `IsInScadenza()` — Logica di business

```csharp
public bool IsInScadenza()
{
    DateTime oggi = DateTime.Now;
    DateTime verifica = DataScadenza.AddDays(-30);
    return verifica < oggi;
}
```

- **Logica**: restituisce `true` se mancano **≤ 30 giorni** alla scadenza.
- **Semplificabile**: il blocco `if/else` è verboso; `return verifica < oggi;` è equivalente.
- **Edge case**: se `DataScadenza` è nel passato, `verifica` è ancora più nel passato → `true` (corretto: tessera scaduta = in scadenza).
- **Testabilità**: `DateTime.Now` hardcoded rende difficile testare (vedi *Estensioni possibili*).

### 6. Override `ToString()` con `nameof`

```csharp
public override string ToString()
{
    return $"{{{nameof(CodiceFiscale)}={CodiceFiscale}" +
        $", {nameof(NumeroIdentificativoTessera)}={NumeroIdentificativoTessera}" +
        // ...
        $", {nameof(NumeroIdentificativoIstituzione)}={NumeroIdentificativoIstituzione}}}";
}
```

- **`nameof`**: refactoring-safe — se rinomini la proprietà, `nameof` aggiorna automaticamente (o errore compile-time).
- **Formato**: output tipo JSON ma con graffe singole `{CF=..., Nome=...}`.
- **Prestazioni**: concatenazione con `+` su stringhe interpolate → allocazioni multiple. Per log frequenti, meglio `StringBuilder` o `FormattableString`.

---

## `Program.cs` — Main con Object Initializer

```csharp
using ClasseTesseraSanitaria;

Console.WriteLine("Istanze di oggetti di tipo TesseraSanitaria");

TesseraSanitaria tessera1 = new TesseraSanitaria("Mario", "Rossi", "RSSMRA80A01H501U", "1234567890", "Roma", "RM", new DateOnly(1980, 1, 1), new DateTime(2026, 05, 25), Sesso.M, "IST12345", "SSN-INDSA-MIN 22003");
TesseraSanitaria tessera2 = new TesseraSanitaria("Luigi", "Bianchi", "BNCLGU85B02F205X", "0987654321", "Milano", "MI", new DateOnly(1995, 2, 2), new DateTime(2026, 6, 30), Sesso.M, "IST54321", "SSN-INDSA-MIN 22004");

Console.WriteLine(tessera1);
Console.WriteLine(tessera2);
```

**Osservazioni:**
- **Ordine parametri sbagliato**: il costruttore accetta `(codiceFiscale, numeroTessera, nome, cognome, ...)` ma la chiamata passa `("Mario", "Rossi", "RSSMRA...", ...)` → **Nome e Cognome scambiati con CodiceFiscale e NumeroTessera!**
- Questo è un **bug logico** che il compilatore non rileva (tutti `string`).
- **Soluzione**: usare **object initializer** con nomi proprietà espliciti (evita errori di posizione).

### Versione corretta con Object Initializer

```csharp
TesseraSanitaria tessera1 = new TesseraSanitaria
{
    CodiceFiscale = "RSSMRA80A01H501U",
    NumeroIdentificativoTessera = "1234567890",
    Nome = "Mario",
    Cognome = "Rossi",
    LuogoNascita = "Roma",
    ProvinciaNascita = "RM",
    DataNascita = new DateOnly(1980, 1, 1),
    DataScadenza = new DateTime(2026, 5, 25),
    Sesso = Sesso.M,
    NumeroIdentificativoIstituzione = "IST12345"  // required → obbligatorio
};
```

---

## Concetti chiave dimostrati

| Concetto | Dove si vede |
|---|---|
| **`enum` tipizzato** | `Sesso { F, M }` — type safety vs `string` |
| **`DateOnly` (.NET 6+)** | `DataNascita` — data pura senza fuso orario |
| **`DateTime` con orario** | `DataScadenza` — scadenza precisa |
| **`required` (C# 11+)** | `NumeroIdentificativoIstituzione` — obbligatorietà compile-time |
| **Auto-property** | 10 proprietà `{ get; set; }` — backing field generato dal compilatore |
| **Metodo di business** | `IsInScadenza()` — incapsula regola "30 giorni prima" |
| **`override ToString()`** | Output strutturato con `nameof` per refactoring safety |
| **Object Initializer** | `Program.cs` — sintassi nominativa, evita errori posizione |
| **Costruttore posizionale** | 11 parametri — fragile, soggetto a scambi posizione |

---

## Confronto: Costruttore posizionale vs Object Initializer

| Aspetto | Costruttore posizionale (attuale) | Object Initializer (consigliato) |
|---|---|---|
| **Sicurezza parametri** | ❌ Ordine fisso, facile scambiare `string` | ✅ Nomi espliciti (`Nome = "Mario"`) |
| **Obbligatorietà** | ✅ Tutti richiesti (se costruttore li ha) | ✅ `required` enforcement compile-time |
| **Leggibilità** | ❌ `new T("a","b","c",...)` criptico | ✅ `new T { Prop = val, ... }` auto-documentante |
| **Validazione** | Nel costruttore o setter | Nei setter (chiamati dall'initializer) |
| **Immutabilità** | Difficile (serve `init` + `readonly`) | `init` al posto di `set` per proprietà |

---

## Estensioni possibili

- [ ] **Validazione nei setter**: `CodiceFiscale` (regex 16 char), `ProvinciaNascita` (2 char uppercase), `DataScadenza > DataNascita`.
- [ ] **`init` invece di `set`** per immutabilità post-costruzione (richiede object initializer).
- [ ] **Costruttore secondario** con solo campi obbligatori + `required` per il resto.
- [ ] **`IsScaduta()`** separata da `IsInScadenza()` (già scaduta vs in scadenza).
- [ ] **Dependency Injection per `DateTime.Now`** in `IsInScadenza()` → testabilità (es. `Func<DateTime> clock`).
- [ ] **Record** (`record class TesseraSanitaria(...)`) — immutabilità built-in, `with` expression, `ToString()` automatico.
- [ ] **Serializzazione JSON** (`System.Text.Json`) con `JsonPropertyName` per API.
- [ ] **Unit test** xUnit per `IsInScadenza()` (scaduta, in scadenza, valida).

---

## Domande di richiamo

1. **Perché `DateOnly` per `DataNascita` e `DateTime` per `DataScadenza`?** Quali bug evita `DateOnly`?
2. **Cosa fa `required` su una proprietà?** In che scenario NON funziona?
3. **Nel `Program.cs`, qual è il bug nell'ordine dei parametri?** Come lo risolve l'object initializer?
4. **Il parametro `v` nel costruttore a cosa serve?** È corretto lasciarlo?
5. **`IsInScadenza()` usa `DateTime.Now` hardcoded.** Perché rende difficile i test unitari? Come si risolve?
6. **`ToString()` usa `nameof(Proprietà)`.** Qual è il vantaggio vs stringa letterale `"CodiceFiscale"`?
7. **Le proprietà sono tutte `{ get; set; }`.** Cosa cambierebbe se usassi `{ get; init; }`?
8. **L'`enum Sesso` ha solo `F` e `M`.** In un contesto reale, quali altri valori servirebbero?

<details><summary>Risposte</summary>

1. **`DateOnly`** = solo data (niente orario/fuso). `DateTime` per nascita porta mezzanotte UTC → in fusi negativi (es. New York) diventa giorno precedente → età sbagliata. `DataScadenza` ha orario preciso (23:59:59) → serve `DateTime`.
2. **`required`** (C# 11+): il chiamante **deve** inizializzare la proprietà nell'object initializer (`new T { RequiredProp = "x" }`). **Non funziona** con costruttore posizionale (`new T("x")` ignora `required`).
3. **Bug**: costruttore vuole `(codiceFiscale, numeroTessera, nome, cognome, ...)` ma chiamata passa `("Mario", "Rossi", "RSSMRA...", ...)` → `Nome="RSSMRA..."`, `Cognome="1234567890"`, `CodiceFiscale="Mario"`. **Object initializer** usa nomi: `Nome = "Mario"` → impossibile scambiare.
4. **`v` non serve a nulla** (non usato nel body). Residuo di refactoring → va rimosso o rinominato se ha significato (es. `versioneTessera`).
5. `DateTime.Now` è **dipendenza implicita** (ora di sistema). Nei test non puoi simulare "oggi = 2026-05-01" per verificare scadenza 2026-05-25. **Soluzione**: iniettare `Func<DateTime> clock` (default `() => DateTime.Now`).
6. **`nameof`** = refactoring-safe. Se rinomini `CodiceFiscale` in `CF`, `nameof(CF)` aggiorna o dà errore compile-time. Stringa letterale `"CodiceFiscale"` rimane vecchia → output incoerente silenzioso.
7. **`init`** = assegnabile **solo** in costruttore o object initializer. Dopo costruzione, `tessera.Nome = "X"` → errore compile-time. `set` permette mutazione libera.
8. **Valori mancanti**: `NonSpecificato`, `Altro`, `PreferiscoNonDirlo` — per inclusività e conformità GDPR/linee guida ministeriali. `enum` estensibile senza breaking change (aggiungere valori non rompe codice esistente).

</details>