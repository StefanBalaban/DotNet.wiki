# Tipovi relacija
Po načinu kako se povezane relacija može biti tight ili loose.
## Tight
Tight relacije su one gdje promjene na jednoj klasi direkno utiče na drugu klasu, što zahtjeva ponovno kompajliranje obje klase.
Primjer ovoga u C#-u je nasljeđivanje, ako izmjenimo baznu klasu sve pod klase moramo također kompajlirat. Također može se deisiti da se mora svaka pod klasa izmjeniti što pravi probleme ako imamo višestruko nasljeđivanje.
## Loose
Sa loose relacijama promjena na jednoj klasi ne utiče direknto i samo sa klasa koja se mijenja se mora ponovo kompajlirat.
Loosely coupled kod možemo slobodnije mijenjat.
Primjer loose relacije je kompozicija, odnosno deklarisanje jedne klase kao atribut ili polje na drugoj klasi.
# Nasljeđivanje
Nasljeđivanje koristimo za Is-A (nešto je nešto) tip relacije. Atributi, polja i metode koje daklerišemo u baznoj klasi ćemo po defaultu imati u pod klasi. 
Konstruktor se ne nasljeđuje ali iz pod klase možemo zvati konstruktor bazne klase koristeći :base keyword.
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