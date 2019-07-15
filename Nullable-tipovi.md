U C#-u value tipovi ne mogu biti null. Za to nam služe nullable tipovi.
Deklaracija nullable tipa se može uraditi na sljedeća dva načina:
```
        DateTime? nullableDatum; // Bolji način, čišći kod
	Nullable<DateTime> nullableDatum;

```

Svi nullabletipovi imaju sljedeće tri metode:
- GetValueOrDefault (Vraća vrijednost objekta ako nije ili defaultnu vrijednost type-a)
- HasValue (Bool)
- Value (Vrijednost objekta, dobiješ exception ako je null)

Null coalescing operator (??) je korisna stvar kad radimo sa nullable type-ovima.
Koristi se ovako:
`DateTime datum = nullableDatum ?? DateTime.Today;`

Čita se na sljedeći način: koristi nullableDatum ako nije null, inače koristi DateTime.Today.

Također možemo koristiti i ternary operator ( ? : ), i to na sljedeći način:
```
	DateTime datum = 
		(nullableDatum != null) ? 
		nullableDatum.GetValueOrDefault() : 
		DateTime.Today
```

Ovaj primjer se isto čita kao i onaj sa null coalescing operatorom.




