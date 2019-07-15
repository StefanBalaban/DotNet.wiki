Sa generic osiguravamo type safety, odnosno možemo praviti klase i metode kojima unaprijed deklarišemo tip na koji će radit.

# Izvedba
Deklarišemo klasu sa uglastim zagradama na kraju imena, unutar uglastih zagrada pišemo placeholdere za tipove vrijednosti. Te placeholdere onda koristimo unutar klase na metodama i atributama.

Možemo imati obične klase koje sadrže generic metode.
 
Kada instanciramo klasu na objekat potrebno je unutar uglastih zagrada navesti tip podatka koji će se koristiti u klasi.
```
    public class GenericClass<K, T>
    {
        public void Metoda(K kljuc, T vrijednost)
        {
            // Kod
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            var genericInt = new GenericClass<int, int>();
            genericInt.Metoda(0, 1);

            var genericString = new GenericClass<int, string>();
            genericString.Metoda(0, "string");
        }
    }
```
