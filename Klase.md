# Pojam klase i objekta
## Klasa
Klase, u C#-u i objektono orijentisanim programskim jezicima, su nacrt po kojima se instanciraju objekti u softveru.
One sadrže atribute (property), polja (field), konstruktore i metode (method).
### Polje
Polje je privatni član klase u kojem se nalazi neka vrijednost vezana za logiku te klase. 
```
public class Osoba
{
    private string _ime;
    private string _prezime;
}
```
### Atribut
Atribut je javni član klase sa kojim možemo isčitat i postavit vrijednost privatnog polja te klase.
Kroz get i set metode postižemo ovo:
```
public class Osoba
{
    private string _ime;
    private string _prezime;
 
    public string Ime
    {
        get { return _ime; }
        set { _ime = value; }
    }
    public string Prezime
    {
        get { return _prezime; }
        set { _prezime = value; }
    }
}
// ... 
class Program
{
    static void Main(string[] args)
    {
        Osoba stefan = new Osoba();

        stefan.Ime= "Stefan"; // Pozivanje set metode da podesimo _ime
        stefan.Prezime= "Balaban"; // Pozivanje set metode da podesimo _prezime        
 
        string ime = stefan.Ime; // Pozivanje get metode da vratimo vrijednost _ime
        string prezime= stefan.Prezime; // Pozivanje get metode da vratimo vrijednost _prezime
    }
}
```
#### Auto-implemented atribut
Imamo i auto-implemented atribute koje koristimo kada nemamo nikakvu dodatnu logiku za polja i pristup im. Kompajler automatski generiše privatno polje na koje atribut podesešava i vraća vrijednost.
```
public class Osoba
{
    public string Ime {get; set;}
    public string Prezime {get; set;}
}
```
### Konstruktor
Konstruktor je funkcija koja se poziva pri instanciranju jedne klase, kroz njega možemo postaviti objekat sa nekim inicijalnim vrijednostima.
Jedna klasa može imati više kontruktora i ako nismo deklarisali nijedan kompajler će napraviti defaultni.
```
public class Osoba
{
    public Osoba()
    {
    }
    public Osoba(string ime, string prezime)
    {
        Ime = ime;
        Prezime = prezime;
    }
    public string Ime {get; set;}
    public string Prezime {get; set;}
}
```
Sa :this keyword-om možemo iz jednog konstruktora pozvati druge
```
public class Osoba
{
    public Osoba()
    {
    }
    public Osoba(int godine)
    {
        Godine = godine;
    }
    public Osoba(string ime, string prezime, int godine)
        :this(godine)
    {
        Ime = ime;
        Prezime = prezime;
    }
    public int Godine {get; set;}
    public string Ime {get; set;}
    public string Prezime {get; set;}
}
```
#### Instanciranje kolekcija
Ako imamo kolekciju kao atribut ili polje u klasi, best practice je instancirati u konstruktoru. Inače rizikujemo nullreference exception ako probamo pozvat metodu te kolekcije a nije prethodno instancirana.
### Metoda
Metoda je član klase sa kojim definišemo neku logiku koja će klasa izvršavati. Mogu biti javne ili privatne, te mogu vraćati neku vrijednost po pozivu ili biti void odnosno da ne vraćaju nikakvu vrijednost.

## Objekat
Objekat je instanca jedne klase. Da bi instancirali jednu klasu na objekat potrebno je koristiti new operator koji alocira memoriju na heap-u taj objekat. I dok se objekat koristi u aplikaciji, odnosno dok postoji na stack-u referenca na taj objekat on će biti instanciran, kad na stack-u nemamo više referencu na taj objekat on će biti dealociran (obrisan) sa GarbageCollection-om.

Iznimka ovoga su klase deklarisane sa keyword-om static, tokom pokretanja aplikacije postojat će jedna instanca ove klase i njoj pristupamo putem imena te klase.

### Objekt inicijalizator
Sa inicijalizatorom možemo tokom instanciranja podesiti atribute jednog objekta
```
class Program
{
    static void Main(string[] args)
    {
        Osoba stefan = new Osoba()
        {
            Ime = Stefan,
            Prezime = Balaban,
            Godine = 22
        };        
    }
}
```


