Sa exception handling spriječavamo našu aplikaciju da puknezbog unhandled exception-a.

To se izvodi koristeči try catch bloka. Kod će se nalaziti unutar try bloka, i ako se desi exception kod unutar catch bloka će biti izvršen.
```
	try
	{
		var nemoguce = 5 / 0;
	}
	catch (Exception ex)
	{
		Console.WriteLine(ex.Message) 
	}
	// U ovom slučaju konzola će nam ispisati Exception za dijeljenje sa nulom
```
# Finally i using iskazi
Ako dođe do exceptiona u try catch bloku može se desiti da neki objekti ne budu uništeni, odnosno da ih zaobiđe garbage collection
Sa finally iskazom koji će se izvršiti u svakom slučaju, sa i bez exceptiona, možemo pozvat .Dispose() metodu na objekte koje instanciramo u try catch bloku.

Sa using iskazom ne moramo koristiti finally block jer je using statement interno jedan try finally blok koji uništi objekte koji su instancirani u njemu.
```
	try
	{
		using ( var datoteka = new StreamReader(@”c:\datoteka.txt”)
		{
			return datoteka;
		}
	}
	catch (Exception ex)
	{
		throw;
	}
	// U try bloku pokušavamo isčitat tekst datoteku adrese c:\datoteka.txt	
	// Šta god da se desi na kraju varijabla datoteka će biti uništena putem .Dispose()
```
# Custom exception
Po potrebi mi možemo deklarisati svoju exception klasu.
```
	public class CustomException : Exception
	{
		public CustomException(string message, Exception innerException)
		:base(message, innerException)
		{
		}
	}
```
# Throw ili throw new
## Throw
Ako imamo metodu, sa try catch blokom, čiji se poziv nalazi unutar druge metode, koja je također zaštićena sa try catch blokom. Onda koristimo samo throw keyword, tako će se exception iz donje metode proslijediti gornjoj gdje će ga njen try catch blok uhvatit.

Na ovaj način možemo na višem nivou definisati logger metodu koja će hvatati sve exceptione iz aplikacije, ovo radimo da bi izbjegli logiranje exceptiona u svakoj metodi.

## Throw sa new
U ovom slučaju, try catch blok sa new Exception() će biti jedini koji će se izvršiti.

