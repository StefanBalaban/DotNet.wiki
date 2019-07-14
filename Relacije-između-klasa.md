# Tipovi relacija
Po načinu kako su povezane, relacija može biti tight ili loose.
## Tight
Tight relacije su one gdje promjene na jednoj klasi direkno utiče na drugu klasu, što zahtjeva ponovno kompajliranje obje klase.

Primjer ovoga u C#-u je nasljeđivanje, ako izmjenimo baznu klasu sve pod klase moramo također kompajlirat. Također može se deisiti da se mora svaka podklasa izmjeniti što pravi probleme ako imamo višestruko nasljeđivanje.
## Loose
Sa loose relacijama promjena na jednoj klasi ne utiče direknto na klase sa kojima je u relaciji, i samo klasa koja se mijenja se mora ponovo kompajlirat.
Loosely coupled kod možemo slobodnije mijenjat.

Primjer loose relacije je kompozicija, odnosno deklarisanje jedne klase kao atribut ili polje na drugoj klasi.
# Nasljeđivanje
Nasljeđivanje koristimo za Is-A (nešto je nešto) tip relacije. Atributi, polja i metode koje deklarišemo u baznoj klasi ćemo po defaultu imati u podklasi. 

Konstruktor se ne nasljeđuje ali iz podklase možemo zvati konstruktor bazne klase koristeći :base keyword.
```
    class Zaposlenik
    {
        public Zaposlenik(string ime, int plata)
        {
            Ime = ime;
            Plata = plata;
        }
        public string Ime { get; set; }
        public int Plata { get; set; }
    }
    class Manager : Zaposlenik
    {
        public Manager(string ime, int plata)
            :base(ime, plata)
        {

        }
        private List<Zaposlenik> Podredjeni = new List<Zaposlenik>();
    }
```
## Upcasting
Upcasting je proces gdje pretvaramo podklasu u baznu klasu, to radimo putem implicitne konverzije. 
U pozadini, kada kreiramo baznu klasu iz implicitne konverzije podklase, imat ćemo objekat koji je samo referenca na podklasu.
```
    class Program
    {
        static void Main(string[] args)
        {
            Manager podklasa = new Manager();
            Zaposlenik baznaKlasa = podklasa;
        }
    }
```
## Downcasting
Downcasting je proces gdje pretvaramo baznu klasu u podklasu, to radimo putem eksplicitne konverzije. Također možemo koristiti as keyword da izbjegnemo casting, koji može izazvati error.
```
    class Program
    {
        static void Main(string[] args)
        {
            Zaposlenik baznaKlasa = new Zaposlenik();
            Manager podklasa = (Manager)baznaKlasa;
            podklasa = (baznaKlasa as Manager);
        }
    }
```
# Kompozicija
Kopmoziciju koristimo gdje imamo Has-A (nešto ima nešto) tip relacije. Kompozitnu klasu deklarišemo kao atribut ili polje na drugoj klasi, ta klasa će onda moći koristit sve funkcionalnosti te klase.

Kompozitnu klasu je potrebno instancirati da bi je mogli pozivati, inače dobijamo nullreference exception.
Best practice je inicijalizirati u konstruktoru ili u samoj deklaraciji.
```
    class Motor
    {
        public string Model { get; set; }
        public int Snaga { get; set; }
        public void PokreniMotor()
        {
            // Logika za pokretanje motora
        }

    }
    class Auto
    {
        public string Proizvdjac { get; set; }
        public int Godiste { get; set; }
        public Motor Motor { get; set; } = new Motor(); // Instanciranje u deklaraciji
        public Auto(Motor motor)
        {
            Motor = motor; // Instanciranje u konstruktoru
        }
        public void UpaliAuto()
        {
            Motor.PokreniMotor();
        }
    }
```