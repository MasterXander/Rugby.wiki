### Program
using ArraysAndLists;

Rugby.AddRugby();
Rugby.PrintArray();

### Rugby
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ArraysAndLists
{
    internal class Rugby
    {
        List<object> list = new List<object>() { "one", "two", 3 };

        object[] objArr = new object[3];

        void addtoobjectArray()
        {
            objArr[0] = 3;
            objArr[1] = "Fourth";
        }
        void AddTolist()
        {
            list.Add("Three");
        }

        private static string[] RugbyThing = new string[5];
        public static int counter = 0;
        public static string[] AddRugby()
        {
            string[] RugArr = new string[5];
            RugbyThing[0] = "Xander";
            RugbyThing[1] = "Lars";
            RugbyThing[2] = "Casper";
            RugbyThing[3] = "Lolobob";
            RugbyThing[4] = "Somebody i use to know";
            //RugbyThing[5] = "NoNoNoNo";
            return RugArr;
        }

        internal static void PrintArray()
        {
            foreach (var item in RugbyThing)
            {
                Console.WriteLine(item);
            }

            for (int i = 0; i < RugbyThing.Length; i++)
            {
                Console.WriteLine(RugbyThing[i] + " " + 1);
            }

            while (counter < RugbyThing.Length)
            {
                Console.WriteLine(RugbyThing[counter]);
                counter++;
            }
        }
    }    
}

![image](https://user-images.githubusercontent.com/98873446/164212884-950e6a87-63ef-4a51-85cb-c38945adb795.png)

![image](https://user-images.githubusercontent.com/98873446/164212943-6b247a44-89db-420b-bb59-b24677a76d0f.png)
