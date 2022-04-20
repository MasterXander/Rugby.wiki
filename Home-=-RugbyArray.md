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
        private static string[] RugbyThing = new string[5];
        public static int counter = 0;
        public static void AddRugby()
        {
            RugbyThing[0] = "Xander";
            RugbyThing[1] = "Lars";
            RugbyThing[2] = "Casper";
            RugbyThing[3] = "Lolobob";
            RugbyThing[4] = "Somebody i use to know";
            //RugbyThing[5] = "NoNoNoNo";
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

![image](https://user-images.githubusercontent.com/98873446/164205896-1a55b87b-c086-4e85-aade-cca83da53d5f.png)

![image](https://user-images.githubusercontent.com/98873446/164205956-4dda49cc-96ab-487c-989b-a74e0dfbaf09.png)



