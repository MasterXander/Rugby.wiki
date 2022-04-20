### Program
using ArraysAndLists;

Rugby.AddRugbyShit();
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
        private static string[] RugbyShit = new string[5];
        public static int counter = 0;
        public static void AddRugbyShit()
        {
            RugbyShit[0] = "Xander";
            RugbyShit[1] = "Lars";
            RugbyShit[2] = "Casper";
            RugbyShit[3] = "Lolobob";
            RugbyShit[4] = "Somebody i use to know";
            //RugbyShit[5] = "NoNoNoNo";
        }

        internal static void PrintArray()
        {
            foreach (var item in RugbyShit)
            {
                Console.WriteLine(item);
            }

            for (int i = 0; i < RugbyShit.Length; i++)
            {
                Console.WriteLine(RugbyShit[i] + " " + 1);
            }

            while (counter < RugbyShit.Length)
            {
                Console.WriteLine(RugbyShit[counter]);
                counter++;
            }
        }
    }
}


![image](https://user-images.githubusercontent.com/98873446/164192547-375af073-e82e-4fa4-99af-742c922bd494.png)

![image](https://user-images.githubusercontent.com/98873446/164192599-5b9536e2-639d-41f8-8f62-9e1dc5c6d15f.png)


