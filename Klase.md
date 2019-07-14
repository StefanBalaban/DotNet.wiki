# Pojam klase i objekta
## Klasa
Klase, u C#-u i objektono orijentisanim programskim jezicima, su nacrt po kojima se instanciraju objekti u softveru.
One sadrže atribute (property), polja (field) i metode (method).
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
