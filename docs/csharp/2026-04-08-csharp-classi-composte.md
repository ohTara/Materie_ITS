# C# — Classi Composte, Enum, Costruttori Multipli (08/04/2026)

**Cartella:** `C#/08-04-2026/` · commit 08/04/2026.

---

## Progetti della lezione

| Progetto | Classi | Concetti chiave |
|---|---|---|
| `ClasseAuto` | `Auto`, `TipoCarburante` (enum) | Enum, proprietà calcolate, costruttore con validazione |
| `ClasseHardDisk` | `HardDisk` | Costruttore multiplo, proprietà readonly, formattazione output |
| `ClassePersona` | `Persona`, `TipoSesso` (enum) | Enum, `DateOnly`, calcolo età, overload costruttori |
| `LibroAutoriEditore` | `Libro`, `Autore`, `Editore`, `Indirizzo` | **Composizione** (oggetti dentro oggetti), relazioni 1-N, 1-1 |
| `Rubrica` | `Contatto`, `Indirizzo` | Composizione, costruttori opzionali, `ToString`/`SchedaCompleta` |

---

## `ClasseAuto` — Enum e proprietà calcolate

```csharp
public enum TipoCarburante { Benzina, Diesel, Elettrico, Ibrido, GPL, Metano }

internal class Auto
{
    public string Marca { get; }
    public string Modello { get; }
    public int AnnoImmatricolazione { get; }
    public TipoCarburante Carburante { get; }
    public double Cilindrata { get; }
    public int PotenzaKW { get; }

    // Proprietà calcolata (read-only)
    public int Eta => DateTime.Now.Year - AnnoImmatricolazione;
    public bool Storica => Eta >= 20;
    public double PotenzaCV => Math.Round(PotenzaKW * 1.36, 1);

    public Auto(string marca, string modello, int anno, TipoCarburante carburante, double cilindrata, int potenzaKW)
    {
        if (anno < 1886 || anno > DateTime.Now.Year + 1)
            throw new ArgumentOutOfRangeException(nameof(anno), "Anno non valido");
        if (cilindrata <= 0) throw new ArgumentException("Cilindrata > 0", nameof(cilindrata));
        if (potenzaKW <= 0) throw new ArgumentException("Potenza > 0", nameof(potenzaKW));

        Marca = marca; Modello = modello; AnnoImmatricolazione = anno;
        Carburante = carburante; Cilindrata = cilindrata; PotenzaKW = potenzaKW;
    }

    public override string ToString() => $"{Marca} {Modello} ({AnnoImmatricolazione}) - {Carburante} - {PotenzaKW} kW / {PotenzaCV} CV";
}
```

**Punti chiave:**
- `enum` per valori discreti tipizzati (`TipoCarburante`).
- Proprietà **read-only** (`{ get; }`): immutabilità dopo costruzione.
- **Proprietà calcolate** (`Eta`, `Storica`, `PotenzaCV`) → niente campi backing, logica inline.
- Validazione nel costruttore con `ArgumentException` / `ArgumentOutOfRangeException`.

---

## `ClasseHardDisk` — Costruttori multipli e `readonly`

```csharp
internal class HardDisk
{
    public string Modello { get; }
    public string Interfaccia { get; }        // SATA, NVMe, SAS...
    public long CapacitaByte { get; }         // bytes (long per > 2 TB)
    public int VelocitaRPM { get; }           // 0 per SSD
    public bool IsSSD => VelocitaRPM == 0;

    // Costruttore completo
    public HardDisk(string modello, string interfaccia, long capacitaByte, int velocitaRPM)
    {
        Modello = modello; Interfaccia = interfaccia; CapacitaByte = capacitaByte; VelocitaRPM = velocitaRPM;
    }

    // Costruttore semplificato per SSD (velocità = 0)
    public HardDisk(string modello, string interfaccia, long capacitaByte) : this(modello, interfaccia, capacitaByte, 0) { }

    public string CapacitaFormattata => CapacitaByte >= 1_099_511_627_776
        ? $"{CapacitaByte / 1_099_511_627_776.0:F2} TB"
        : $"{CapacitaByte / 1_073_741_824.0:F2} GB";

    public override string ToString() => $"{Modello} ({Interfaccia}) - {CapacitaFormattata} - {(IsSSD ? "SSD" : $"{VelocitaRPM} RPM")}";
}
```

**Punti chiave:**
- **Costruttore concatenato** (`: this(...)`): riutilizzo logica, evita duplicazione.
- `long` per capacità (oltre `int` 2 GB).
- Proprietà calcolata `IsSSD` basata su `VelocitaRPM == 0`.
- Formattazione TB/GB automatica in `CapacitaFormattata`.

---

## `ClassePersona` — `DateOnly`, calcolo età, enum

```csharp
public enum TipoSesso { Maschile, Femminile, Altro, NonSpecificato }

internal class Persona
{
    public string Nome { get; }
    public string Cognome { get; }
    public DateOnly DataNascita { get; }
    public TipoSesso Sesso { get; }
    public string CodiceFiscale { get; }  // solo esempio, non calcolato

    // Costruttore completo
    public Persona(string nome, string cognome, DateOnly dataNascita, TipoSesso sesso, string codiceFiscale)
    {
        Nome = nome; Cognome = cognome; DataNascita = dataNascita; Sesso = sesso; CodiceFiscale = codiceFiscale;
    }

    // Overload: solo nome, cognome, data nascita
    public Persona(string nome, string cognome, DateOnly dataNascita) : this(nome, cognome, dataNascita, TipoSesso.NonSpecificato, "") { }

    public int Eta => CalcolaEta();
    public bool Maggiorenne => Eta >= 18;

    private int CalcolaEta()
    {
        var oggi = DateOnly.FromDateTime(DateTime.Today);
        int eta = oggi.Year - DataNascita.Year;
        if (DataNascita.Month > oggi.Month || (DataNascita.Month == oggi.Month && DataNascita.Day > oggi.Day))
            eta--;
        return eta;
    }

    public override string ToString() => $"{Nome} {Cognome}, {Eta} anni, {Sesso}";
}
```

**Punti chiave:**
- `DateOnly` (.NET 6+) per date senza orario → più corretto per date di nascita.
- **Costruttore overload** con `: this(...)` per default parametri opzionali.
- Calcolo età corretto (considera mese/giorno, non solo anno).
- `enum TipoSesso` con valori inclusivi.

---

## `LibroAutoriEditore` — **Composizione** (oggetti dentro oggetti)

```csharp
internal class Indirizzo
{
    public string Via { get; }
    public string CAP { get; }
    public string Citta { get; }
    public string Provincia { get; }
    public Indirizzo(string via, string cap, string citta, string provincia) { ... }
    public override string ToString() => $"{Via}, {CAP} {Citta} ({Provincia})";
}

internal class Autore
{
    public string Nome { get; }
    public string Cognome { get; }
    public DateOnly DataNascita { get; }
    public string Nazionalita { get; }
    public Autore(string nome, string cognome, DateOnly dataNascita, string nazionalita) { ... }
    public override string ToString() => $"{Nome} {Cognome} ({Nazionalita})";
}

internal class Editore
{
    public string Nome { get; }
    public Indirizzo Sede { get; }           // Composizione: Editore HA UN Indirizzo
    public string SitoWeb { get; }
    public Editore(string nome, Indirizzo sede, string sitoWeb) { ... }
    public override string ToString() => $"{Nome} - {Sede}";
}

internal class Libro
{
    public string Titolo { get; }
    public string ISBN { get; }
    public Autore Autore { get; }            // Composizione: Libro HA UN Autore
    public Editore Editore { get; }          // Composizione: Libro HA UN Editore
    public int AnnoPubblicazione { get; }
    public int NumeroPagine { get; }
    public double Prezzo { get; }

    public Libro(string titolo, string isbn, Autore autore, Editore editore, int anno, int pagine, double prezzo) { ... }

    public override string ToString() =>
        $"\"{Titolo}\" di {Autore} | {Editore} | {AnnoPubblicazione} | {NumeroPagine} pag. | €{Prezzo:F2}";
}
```

**Relazioni:**
```
Libro ──────► Autore        (1:1, composizione forte)
    │
    └──────► Editore ──────► Indirizzo   (1:1, catena composizione)
```

**Punti chiave:**
- **Composizione** vs Ereditarietà: `Libro` non *è un* `Autore`, *ha un* `Autore`.
- Oggetti immutabili (`{ get; }` only) → thread-safe, prevedibili.
- `ToString()` a cascata: `Libro.ToString()` chiama `Autore.ToString()` e `Editore.ToString()` che chiama `Indirizzo.ToString()`.

---

## `Rubrica` — Contatto con indirizzo opzionale

```csharp
internal class Contatto
{
    public string Nome { get; }
    public string Cognome { get; }
    public string Telefono { get; }
    public string Email { get; }
    public Indirizzo? Indirizzo { get; }   // Nullable: indirizzo opzionale

    // Costruttore completo
    public Contatto(string nome, string cognome, string telefono, string email, Indirizzo indirizzo) { ... }

    // Overload: solo nome e cognome (altri campi null/empty)
    public Contatto(string nome, string cognome) : this(nome, cognome, "", "", null) { }

    public string SchedaCompleta() => $"""
        Nome: {Nome}
        Cognome: {Cognome}
        Telefono: {Telefono}
        Email: {Email}
        Indirizzo: {Indirizzo?.ToString() ?? "Non specificato"}
        """;

    public override string ToString() => $"{Nome} {Cognome} ({Telefono})";
}
```

**Punti chiave:**
- `Indirizzo?` (nullable reference type) → indirizzo opzionale.
- **String interpolation multilinea** (`$""" ... """`) per `SchedaCompleta()`.
- Null-conditional `Indirizzo?.ToString()` + null-coalescing `?? "Non specificato"`.

---

## Tabella riassuntiva concetti per progetto

| Concetto | Auto | HardDisk | Persona | LibroAutoriEditore | Rubrica |
|---|---|---|---|---|---|
| `enum` | ✅ | | ✅ | | |
| Proprietà calcolate | ✅ | ✅ | ✅ | | |
| Costruttore validazione | ✅ | | ✅ | ✅ | ✅ |
| Costruttore concatenato (`: this`) | | ✅ | ✅ | | ✅ |
| `DateOnly` | | | ✅ | ✅ | |
| `long` per valori grandi | | ✅ | | | |
| **Composizione** (oggetto in oggetto) | | | | ✅ | ✅ |
| `ToString()` override | ✅ | ✅ | ✅ | ✅ | ✅ |
| Nullable reference (`?`) | | | | | ✅ |
| String interpolation multilinea | | | | | ✅ |

---

## Domande di richiamo

1. Qual è la differenza tra **ereditarietà** (`class A : B`) e **composizione** (`class A { B Prop }`)? Quando usare ciascuna?
2. Perché `Autore`, `Editore`, `Indirizzo` sono classi separate invece di mettere tutto in `Libro`?
3. In `HardDisk`, perché usare `long` per `CapacitaByte` invece di `int`?
4. Cosa fa `: this(...)` in un costruttore? Quali vantaggi dà?
5. In `Persona`, perché `DateOnly` è meglio di `DateTime` per la data di nascita?
6. In `Rubrica`, `Indirizzo?` con `?` cosa significa? Come si accede in modo sicuro a `ToString()`?
7. Le proprietà `Eta`, `Storica`, `PotenzaCV` in `Auto` hanno un backing field? Perché no?

<details><summary>Risposte</summary>

1. **Ereditarietà** = "è-un" (is-a): `Cane : Animale`. **Composizione** = "ha-un" (has-a): `Auto { Motore }`. Usa composizione per default (più flessibile, meno accoppiamento); ereditarietà solo per vera specializzazione comportamentale.
2. **Separazione responsabilità**: `Autore` può essere riutilizzato in più `Libro`; `Editore` ha dati propri (sede, sito); `Indirizzo` riutilizzabile per autori, editori, contatti. Evita duplicazione e inconsistente.
3. `int` max = 2.147.483.647 byte ≈ 2 GB. `long` serve per dischi > 2 GB (oggi standard sono 500 GB–8 TB+).
4. **Costruttore concatenato**: chiama un altro costruttore della stessa classe. Evita duplicazione codice, centralizza logica inizializzazione, rende overload più puliti.
5. `DateOnly` = solo data (anno/mese/giorno), niente orario/fuso orario. `DateTime` porta mezzanotte UTC che può spostare il giorno in altri fusi → bug calcolo età. `DateOnly` è semanticamente corretto.
6. `Indirizzo?` = **nullable reference type** (C# 8+): il valore può essere `null`. Accesso sicuro: `Indirizzo?.ToString()` (null-conditional) → restituisce `null` se `Indirizzo` è null, poi `?? "default"` per fallback.
7. **No backing field**: sono **expression-bodied properties** (calcolate al volo). `get => DateTime.Now.Year - AnnoImmatricolazione;`. Vantaggi: sempre aggiornate, niente sincronizzazione campi, meno memoria.
</details>