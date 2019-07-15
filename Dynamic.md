C# je inače statički jezik (statically-typed), u compile time-u se moraju koristiti pravilni tipovi.

Sa dynamic keyword-om možemo deklarisati objekte kojima se tip definira u run time-u, inače bi morali koristit reflection za oblasti u kojima sad koristimo dynamic.

```
	dynamic dinamo = “String”; // Breakpoint u ovoj liniji će prikazat dinamo kao string
	dinamo = 10; // Breakpoint u ovoj liniji će prikazat dinamo kao int	
```
Dynamic language runtime nam daje magije dynamic-a u common language runtime.

Vrijednosti dynamic objekata se implicitno castaju ako ih dodijelimu drugačijem tipu od onog što je dynamic dobio u run time-u.
```
	int integer = 5;
	dynamic dinamo = i;
	long dugi = dinamo; // dugi će biti vrijednosti 5
```



