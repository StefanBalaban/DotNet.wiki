Event, u principu, je samo viša apstrakcija delegata. Deklariše se kaopolje, dodjeljuju mu se metode kao i delegatu te koristimo metodu da ga pozovemo.

Imamo klase publisher-e i klase subscriber-e. Publisheri sadržavaju deklaraciju i poziv event-a. Subscriberi sadržavaju metode koje se dodjeljuje event-u.

Da deklarišemo event moramo prvo ili deklarisati void delegat koji prima, kao parametre, klase object i EventArgs ili koristiti EventHandler delegat.
Primjer deklaracije publisher i subscriber klasa te kako se koriste u praksi:
```
    public class Publisher
    {
        public event EventHandler EventFired;

        protected virtual void OnEventFired()
        {
            // Prvi parametar šaljemo trenutni objekat, klase Publisher
            // Drugi parametar šaljemo prazne EventArgs iz stat metode .Empty
            EventFired?.Invoke(this, EventArgs.Empty);
        }

        public void Fire()
        {
            // Kod
            OnEventFired();
        }
    }

    public class Subscriber
    {
        public void OnEventFired(object source, EventArgs e)
        {
            Console.WriteLine("// Kod");

        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            var publisher = new Publisher();
            var subscriber = new Subscriber();

            publisher.EventFired += subscriber.OnEventFired;
            publisher.Fire(); // Ispis konzole će biti "// Kod"
        }

    }
```	
# Slanje podataka putem event-a
Ako hoćemo da šaljemo neke objekte ili podatke putem event-ova onda možemo deklarisati sopstvenu klasu derive-iranjem EventArgs klase:
```
    public class SopstvenaEventArgs : EventArgs
    {
        // Neka klasa (NekaKlasa) kao property
        // U constructoru inicijaliziramo te property-je
    }
```
Onda će nam deklaracija event-a izgledat ovako:
`public event EventHandler<SopstvenaEventArgs> SopstveniEventFired;`

A deklaracije metode za pozivanje event-a:
```
	protected virtual void OnSopstveniEventFired(NekaKlasa nekaKlasa)
	{
		SopstveniEventFired?.Invoke(this, new SopstvenaEventArgs(nekaKlasa);
	}
```
A subscriber metoda:
```
	public void OnSopstveniEventFired(object source, SopstvenaEventArgs e)
	{
		// Kod
		// e.NekaKlasa...
	}
```


