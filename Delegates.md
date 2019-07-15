Delegati su pointer na metode. Jedan delegat može sadržavati više takvih pointera.

Imamo dva delegata koji dolaze uz sami .NET a to su Action i Func. Action nam služi za void metode a Func nam služi za metode koje vraćaju neku vrijednost.

Delegati su slični interface-ima. I neki developeri će prije koristiti jedno no drugo. Delegate ćemo koristiti u slučaju kad ne trebamo pristupiti drugim atributima i metodama objekta na čiji metod pozivamo delegat.

```
    public class KlasaSaMetodom
    {
        public void IspisiKvadrat(int broj)
        {
            Console.WriteLine(broj * broj);
        }
        public void IspisiZbir(int broj)
        {
            Console.WriteLine(broj + broj);
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            KlasaSaMetodom klasaSaMetodom = new KlasaSaMetodom();
            // Ovako se delegat poziva
            KlasaSaDelegatom.Delegat delegat = klasaSaMetodom.IspisiKvadrat;
            delegat += klasaSaMetodom.IspisiZbir;
            KlasaSaDelegatom klasaSaDelegatom = new KlasaSaDelegatom();
            klasaSaDelegatom.PozoviDelegate(5, delegat);
        }
    }

```