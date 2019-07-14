# Tip podatka u memoriji
## Value tip
Value tipovi su smješteni na stack, koji je manji komad memorije, ali brži je je bliži procesoru.
## Reference tip
Reference tipovi su smješteni na heap-u, koji je veći komad memorije. Na na njih imamo reference sa stack-a, odnosno na stack-u imamo pokazivače koji pokazuju na memorijsku adresu na heap-u gdje se nalazi taj podatak.
# Boxing
Boxing je proces gdje smještamo neku value tip vrijednost u objekat i onda baratamo tim objektom da bi pristupili toj vrijednosti. Ovaj proces ima penal na performansu aplikacije.
```
    class Program
    {
        static void Main(string[] args)
        {
            int value = 10;
            object reference = value;
        }
    }
```
# Unboxing
Unboxing je obrnut proces gdje eksplicitno cast-amo neku reference tip vrijednost na value tip. Ovaj proces također ima penal na performansu aplikacije.
```
    class Program
    {
        static void Main(string[] args)
        {           
            object reference = 10;
            int value = (int)reference;

        }
    }
```