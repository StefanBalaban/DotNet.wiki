Lambda izraz je anonimni metod. Sa ovim metodama sužavamo kod i olakšavamo pisanje istog.

Lambda se sastoji od dva dijela, lijevi dio je parametar metode a desni dio je return metode:
`broj => broj + broj // Vratit će zbir broja sa njim samim`

Lambdu možemo deklarisati bez parametra, sa jednim parametrom i sa više parametara:
```
	() => // Bez parametara
	Jedan => // Jedan parametar
	(jedan, dva, tri) => // Više parametara
```

Lambdu možemo spojiti sa delegatom na sljedeći način:
`Func<int, int> kvadrat = broj => broj*broj;`

Lambda se često koristi u kolekcijama. Skoro sve ugrađene metode od kolekcija traže predicate<T>. Predicate je delegat koji prima jedan parametar i vraća bool. U kolekcijama predicate prima objekat istog tipa kojeg je kolekcija i vraća bool, po nekom uslovu.
```
	var kolekcija = new List<int> { 1, 2, 3}
	var jedan = kolekcija.Where(broj => broj < 2);
```
U ovom primjeru iznad predicate metoda prima stavku liste, kao int parametar, i provjerava taj parametar po uslovu da li je manji od 2. Ako je manji od 2 predicate vraća true i ta stavka će biti vraćena iz ove .Where metode.
