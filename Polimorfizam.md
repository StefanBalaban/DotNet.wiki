Polimorfizam je mogućnost korištenje jedinstvenog interfejsa za različite implementacije klasa i metoda. U ovom članku ću navesti načine implementacije polimorfizma u C#-u.
# Method overriding
Kada napravimo klasu koja nasljeđuje drugu klasu, metodu iz bazne klase možemo override. To znači da podklasa može imati metodu istog potpisa kako metoda iz bazne klase ali da je taj metod drugačije implementiran u podklasi.

Ovo postižemo koristeći virtual i override keyword-e. Metoda u baznoj klasi će imati metodu prefiksanu sa virtual keyword-om a podklasa će istu tu metodu imati prefiksanu sa override keyword-om
```
class Zaposlenik
    {
        public virtual void ProvjeriStatus()
        {
            Console.WriteLine("Status: zaposlenik");
        }
    }
    class Manager : Zaposlenik
    {
        public override void ProvjeriStatus()
        {
            Console.WriteLine("Status: manager");
        }
    }
```
## Korištenje jedinstvenog interfejsa
Za gornji slučaj mogli bi imati `List<Zaposlenik>` kolekciju koja bi sardžavala i zaposlenike i menadžere, i onda bi kroz jedan foreachloop imali poziv na ProvjeriStatus() metodu svakog člana kolekcije. Na taj način bi mogli provjeriti status i zaposlenika i menadžera koristeći jedinstven interfejs.
# Abstract klase
Klase sa abstract keyword-om ne mogu biti instancirane, njih možemo samo nasljediti.

Abstract klasa može sadržavati abstract metode koje nemaju svoju implementaciju već samo deklarisan potpis metode. Svaka klasa koja nasljedi abstract klasu sa abstract metodom mora override tu metodu i napisati implementaciju za nju.
```
abstract public class Oblik
    {
        public void Pozicija(int x, int y)
        {
            Console.WriteLine($"Objekat se trenutno nalazi {x}:{y}");
        }
        abstract public float Povrsina();
    }
    public class Pravougaonik : Oblik
    {
        private float _duzina;
        private float _sirina;
        public override float Povrsina()
        {
            return _sirina * _duzina;
        }
    }
```
# Interface
Interface je ugovor sa kojim definišemo atribute i metode koje klasa, koja implementira interface, mora imati implementirane. U interface-u deklarišemo samo poptis metode. Za razliku od abstract klasa jedna klasa može implementirati više interface-a.

Interface-i su nam korisni kada želimo definisati neke funkcionalnosti koje su univerzalne, a implementacija tih funkcionalnosti može biti drugačija. Također se postiže loosely coupled kod kada koristimo interface-e.

Konvencija je da se naziv interface-a prefiksira sa slovom I.
```
    public interface IKafic
    {
        public void PosluziKafu();
    }
    public interface ISlasticarna
    {
        public void NapraviTortu();
    }
    public class PalmaSarajevo : IKafic, ISlasticarna
    {
        public void PosluziKafu()
        {
            Console.WriteLine("Kafa poslužena");
        }
        public void NapraviTortu()
        {
            Console.WriteLine("Torta palma napravljena");
        }
    }
    public class KupDobrinja : ISlasticarna
    {
        public void NapraviTortu()
        {
            Console.WriteLine("Čokoladna torta napravljena");
        }
    }
    public class VatraSarajevo : IKafic
    {
        public void PosluziKafu()
        {
            Console.WriteLine("Kafa poslužena");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            List<ISlasticarna> slasticarne = new List<ISlasticarna>()
            {
                new KupDobrinja(),
                new PalmaSarajevo()
            };
            for (int i = 0; i < slasticarne.Count; i++)
            {
                slasticarne[i].NapraviTortu();
            }

            List<IKafic> kafici = new List<IKafic>()
            {
                new VatraSarajevo(),
                new PalmaSarajevo()
            };
            foreach(var kafic in kafici)
            {
                kafic.PosluziKafu();
            }
        }
    }
```



