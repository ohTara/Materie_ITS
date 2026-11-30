# C# — Programmazione a Oggetti: Ereditarietà, Polimorfismo, Classi Astratte (30/04/2026)

**Cartella:** `C#/30-04-2026/EsercizioSolidi/` · commit 30/04/2026.

---

## Obiettivo

Modellare una gerarchia di **solidi geometrici** usando:
- **Classe astratta base** (`Solidi`) con metodi astratti obbligatori
- **Classi derivate concrete** (`Cubo`, `Sfera`, `Cilindro`, `Cono`, `Piramide`)
- **Polimorfismo**: array `Solidi[]` → chiamata virtuale `MostraInfo()` su ogni elemento
- **Validazione input** nei costruttori (`ArgumentException`)
- **Override `ToString()`** per rappresentazione compatta

---

## Struttura del codice

| File | Ruolo |
|---|---|
| `Solidi.cs` | Classe `abstract` base: proprietà comuni (`Nome`, `Unita`), 3 metodi `abstract` (`CalcolaVolume`, `CalcolaAreaSuperficie`, `CalcolaPerimetroBase`), 1 `virtual` opzionale (`CalcolaDiagonale`), `MostraInfo()` template method |
| `Cubo.cs` | Derivata: lato, volume = `lato³`, area = `6*lato²`, perimetro base = `4*lato`, diagonale = `lato*√3` |
| `Sfera.cs` | Derivata: raggio, volume = `4/3πr³`, area = `4πr²`, perimetro base = `2πr` (circonferenza max), `CalcolaDiagonale()` → `null` (non applicabile) |
| `Cilindro.cs` | Derivata: raggio + altezza, volume = `πr²h`, area = `2πr(r+h)`, perimetro base = `2πr`, diagonale = `√(4r²+h²)` |
| `Cono.cs` | Derivata: raggio + altezza, volume = `⅓πr²h`, area = `πr(r+√(r²+h²))`, perimetro base = `2πr` |
| `Piramide.cs` | Derivata: lato base + altezza (base quadrata), volume = `⅓lato²h`, area = `lato² + 2*lato*√((lato/2)²+h²)`, perimetro base = `4*lato` |
| `Program.cs` | Main: crea array `Solidi[]`, popola con istanze diverse, itera e chiama `MostraInfo()` |

---

## Classe base `Solidi` (estratta)

```csharp
internal abstract class Solidi
{
    public string Nome { get; protected set; }
    public string Unita { get; protected set; }

    protected Solidi(string nome, string unita = "cm")
    {
        Nome = nome;
        Unita = unita;
    }

    // Obbligatori per ogni derivata
    public abstract double CalcolaVolume();
    public abstract double CalcolaAreaSuperficie();
    public abstract double CalcolaPerimetroBase();

    // Opzionale: default null (es. Sfera non ha diagonale)
    public virtual double? CalcolaDiagonale() => null;

    // Template Method: algoritmo fisso, dettagli delegati alle derivate
    public virtual void MostraInfo()
    {
        Console.WriteLine($"\n╔══════════════════════════════╗");
        Console.WriteLine($"  {Nome}");
        Console.WriteLine($"╚══════════════════════════════╝");
        MostraParametri();                    // override in derivata
        Console.WriteLine($"  {"Volume",-22} {CalcolaVolume(),10:F2} {Unita}");
        Console.WriteLine($"  {"Area Superficie",-22} {CalcolaAreaSuperficie(),10:F2} {Unita}");
        Console.WriteLine($"  {"Perimetro Base",-22} {CalcolaPerimetroBase(),10:F2} {Unita}");

        double? diag = CalcolaDiagonale();
        if (diag.HasValue)
            Console.WriteLine($"  {"Diagonale",-22} {diag.Value,10:F2} {Unita}");
    }

    protected virtual void MostraParametri() { }  // hook per parametri specifici
    public override string ToString() => $"{Nome} [V={CalcolaVolume():F2}, A={CalcolaAreaSuperficie():F2}]";
}
```

---

## Esempio derivata: `Cilindro`

```csharp
internal class Cilindro : Solidi
{
    public double Raggio { get; private set; }
    public double Altezza { get; private set; }

    public Cilindro(double raggio, double altezza) : base("Cilindro")
    {
        if (altezza <= 0) throw new ArgumentException("L'altezza deve essere > 0", nameof(altezza));
        if (raggio <= 0)  throw new ArgumentException("Il raggio deve essere > 0", nameof(raggio));
        Raggio = raggio;
        Altezza = altezza;
    }

    public override double CalcolaVolume() => Math.PI * Math.Pow(Raggio, 2) * Altezza;
    public override double CalcolaAreaSuperficie() => 2 * Math.PI * Raggio * (Raggio + Altezza);
    public override double CalcolaPerimetroBase() => 2 * Math.PI * Raggio;

    // Override opzionale: diagonale del parallelepipedo circoscritto
    public override double? CalcolaDiagonale() => Math.Sqrt(4 * Math.Pow(Raggio, 2) + Math.Pow(Altezza, 2));

    protected override void MostraParametri()
    {
        Console.WriteLine($"  {"Raggio",-22} {Raggio,10:F2}");
        Console.WriteLine($"  {"Altezza",-22} {Altezza,10:F2}");
    }
}
```

---

## Main: Polimorfismo in azione

```csharp
static void Main(string[] args)
{
    Solidi[] solidi =
    {
        new Cubo(5),
        new Sfera(3),
        new Cilindro(2, 10),
        new Cono(4, 6),
        new Piramide(5, 8)
    };

    foreach (var s in solidi)
    {
        s.MostraInfo();      // dispatch dinamico → implementazione concreta
        Console.WriteLine(s); // ToString() override
    }
}
```

**Output** (esempio):
```
  ╔══════════════════════════════╗
    Cubo
  ╚══════════════════════════════╝
    Lato                   5.00
    Volume               125.00 cm
    Area Superficie      150.00 cm
    Perimetro Base        20.00 cm
    Diagonale              8.66 cm
Cubo [V=125.00, A=150.00]

  ╔══════════════════════════════╗
    Sfera
  ╚══════════════════════════════╝
    Raggio                  3.00
    Volume               113.10 cm
    Area Superficie      113.10 cm
    Perimetro Base        18.85 cm
Sfera [V=113.10, A=113.10]
...
```

---

## Concetti chiave dimostrati

| Concetto | Dove si vede |
|---|---|
| **Classe `abstract`** | `Solidi` non istanziabile, forza implementazione in derivate |
| **Metodi `abstract`** | `CalcolaVolume()`, `CalcolaAreaSuperficie()`, `CalcolaPerimetroBase()` |
| **Metodo `virtual` + `override`** | `CalcolaDiagonale()` (default `null`), `MostraInfo()`, `MostraParametri()`, `ToString()` |
| **Costruttore `protected`** | `Solidi(string nome)` chiamato via `: base("Nome")` nelle derivate |
| **Proprietà `init`/`private set`** | `Raggio`, `Altezza`, `Lato` immutabili dopo costruzione |
| **Validazione `ArgumentException`** | Nei costruttori derivate (`raggio <= 0`, `altezza <= 0`) |
| **Template Method Pattern** | `MostraInfo()` definisce scheletro, `MostraParametri()` è hook |
| **Polimorfismo (late binding)** | `Solidi[]` array → `s.MostraInfo()` chiama implementazione concreta |
| **Covarianza array** | `Solidi[]` accetta `Cubo`, `Sfera`, `Cilindro`... (reference conversion) |
| **Nullable `double?`** | `CalcolaDiagonale()` restituisce `null` per Sfera, valore per altri |
| **Formattazione composita** | `Console.WriteLine($"  {"Volume",-22} {val,10:F2} {Unita}")` allineamento colonna |

---

## Estensioni possibili

- [ ] Interfaccia `ISolido3D` separata dalla classe base (Composition over Inheritance).
- [ ] Aggiungere `IComparable<Solidi>` per ordinare per Volume/Area.
- [ ] Serializzazione JSON (`System.Text.Json`) con `$type` discriminator per deserializzare array polimorfico.
- [ ] Unit test (xUnit) per ogni formula geometrica.
- [ ] Pattern Strategy per algoritmi di calcolo scambiabili (es. diverse formule per area).
- [ ] Factory `SolidiFactory.Create(tipo, parametri)` per istanziare senza `new` diretto.

---

## Domande di richiamo

1. Perché `Solidi` è `abstract` e non una classe concreta con implementazioni di default che lanciano `NotImplementedException`?
2. Qual è la differenza tra `virtual` e `abstract`? Quando usare l'uno vs l'altro?
3. In `MostraInfo()`, perché `CalcolaDiagonale()` restituisce `double?` (nullable) invece di `double`?
4. Cosa succede se si rimuove `override` da `CalcolaVolume()` in `Cilindro`?
5. Perché le proprietà `Raggio`, `Altezza` hanno `private set` invece di `public set`?
6. In `Program.cs`, `Solidi[] solidi = { new Cubo(...), new Sfera(...) }` funziona perché...?

<details><summary>Risposte</summary>

1. **`abstract`** impedisce istanziazione diretta (`new Solidi()` → errore compile-time) e **forza** le derivate a implementare i metodi astratti. Con `NotImplementedException` l'errore sarebbe solo a runtime.
2. `abstract` = **obbligatorio** implementare nella derivata (no default). `virtual` = **opzionale** override (c'è implementazione base). Usa `abstract` per contratti vincolanti, `virtual` per estensioni facoltative.
3. `Sfera` non ha diagonale geometrica significativa → `null` rappresenta "non applicabile" meglio di un valore magico (es. `-1` o `0`). `double?` forza il caller a gestire l'assenza (`HasValue`).
4. Errore compile-time: `'Cilindro.CalcolaVolume()': no suitable method found to override` — il metodo base è `abstract`, quindi **deve** essere implementato.
5. **Immutabilità**: i valori geometrici non cambiano dopo la costruzione. `private set` permette assegnazione solo nel costruttore, impedendo `cilindro.Raggio = -5` dall'esterno.
6. **Covarianza array**: in C# gli array di reference type sono covarianti. `Cubo` è `Solidi` (is-a), quindi `Cubo[]` è `Solidi[]`. Attenzione: `solidi[0] = new Sfera()` compila ma lancia `ArrayTypeMismatchException` a runtime.
</details>