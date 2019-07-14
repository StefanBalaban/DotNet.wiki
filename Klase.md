# Pojam klase i objekta
## Klasa
Klase, u C#-u i objektno orijentisanim programskim jezicima, su nacrt po kojima se instanciraju objekti u aplikaciji.
One sadrže atribute (property), polja (field), konstruktore (constructor) i metode (method).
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
Imamo i auto-implemented atribute koje koristimo kada nemamo nikakvu dodatnu logiku za polja sem podešavanja i vraćanja vrijednosti. Kompajler automatski generiše privatno polje na koje atribut podesešava i vraća vrijednost.
```
public class Osoba
{
    public string Ime {get; set;}
    public string Prezime {get; set;}
}
```
### Konstruktor
Konstruktor je član klase koji se poziva pri instanciranju jedne klase, kroz njega možemo postaviti inicijalne vrijednosti objekta
Jedna klasa može imati više kontruktora. A ako nismo deklarisali nijedan konstruktor, kompajler će napraviti defaultni.
```
public class Osoba
{
    public Osoba() // Defaultni - ne prima ni jedan parametar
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
    public Osoba(int godine)
    {
        Godine = godine;
    }
    public Osoba(string ime, string prezime, int godine) 
        :this(godine) // Ovaj konstruktor će pozvati ovog iznad sebe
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
Ako imamo kolekciju kao atribut ili polje u klasi, best practice je instancirati u konstruktoru ili u istoj liniji gdje je deklarisana. Inače rizikujemo nullreference exception ako probamo pozvat neku metodu, tipa .Add(), te kolekcije.
### Metoda
Metoda je član klase sa kojim definišemo neku logiku koja će klasa izvršavati. Mogu biti javne ili privatne, te mogu vraćati neku vrijednost po pozivu ili biti void odnosno da ne vraćaju nikakvu vrijednost.

Potpis metode je njeno ime, tip podatka koji vraća (ili void) i broj parametara.
#### Params modifier
Sa params keyword-om u parametru metode naglašavamo da je broj parametara varijabilan i da se kao parametar šalje array.
#### Ref modifier
Sa ref keyword-om u parametru metode omogućavamo da parametar se proslijedi po referenci. To znači da u metodu možemo proslijediti neku vrijednost koja će se izmjeniti u metodi i kad se metoda završi ta vrijednost će ostati izmjenjena.
### Access modifier
Sa access modifier-ima određujemo kako i odakle se može pristupiti klasi, poljima, atributima i metodama.
Imamo ih 4:
- Public - javni pristup
- Private - pristup samo unutar klase
- Protected - pristup samo unutar klase i klasa koje nasljeđuju ovu klasu
- Internal - pristup samo unutar class libary-a
## Objekat
Objekat je instanca jedne klase. Da bi instancirali jednu klasu na objekat potrebno je koristiti new operator koji alocira memoriju na heap-u taj objekat. I dok se objekat koristi u aplikaciji, odnosno dok postoji na stack-u referenca na taj objekat on će biti instanciran. Kad na stack-u nemamo više referencu na taj objekat on će biti dealociran (obrisan) sa GarbageCollection-om.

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


