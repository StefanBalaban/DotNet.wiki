Extension metode koristimo da proširimo neku klasu kojoj nemamo pristup source kodu.
Deklarišemo prvo statičku klasu i u toj klasi deklarišemo statičku metodu koja kao prvi parametar prima objekat klase koje treba da proširi. 

Klasa u kojoj se nalazi extension metoda treba da bude sufiksirana sa Extensions.
To izgleda ovako:
```
public static class StringExtensions
    {
        public static int PrebrojiRijeci(this String str)
        {
            var niz = str.Split(' ');
            return niz.Length;
        }
    }
```

