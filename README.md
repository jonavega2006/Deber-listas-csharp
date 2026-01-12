# Deber-listas-csharp
Repositorio con la solución de 5 ejercicios sobre listas en C#, desarrollados como parte de un deber académico de Programación Orientada a Objetos.
using System;
using System.Collections.Generic;

namespace DeberListas
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("===== EJERCICIO 1 =====");
            Ejercicio1();

            Console.WriteLine("\n===== EJERCICIO 2 =====");
            Ejercicio2();

            Console.WriteLine("\n===== EJERCICIO 3 =====");
            Ejercicio3();

            Console.WriteLine("\n===== EJERCICIO 4 =====");
            Ejercicio4();

            Console.WriteLine("\n===== EJERCICIO 5 =====");
            Ejercicio5();

            Console.WriteLine("\nFin del programa.");
            Console.ReadKey();
        }

        // EJERCICIO 1
        static void Ejercicio1()
        {
            List<string> asignaturas = new List<string>
            {
                "Matemáticas", "Física", "Química", "Historia", "Lengua"
            };

            Console.WriteLine("Asignaturas del curso:");
            foreach (string a in asignaturas)
            {
                Console.WriteLine(a);
            }
        }

        // EJERCICIO 2
        static void Ejercicio2()
        {
            List<string> asignaturas = new List<string>
            {
                "Matemáticas", "Física", "Química", "Historia", "Lengua"
            };

            foreach (string a in asignaturas)
            {
                Console.WriteLine("Yo estudio " + a);
            }
        }

        // EJERCICIO 3
        static void Ejercicio3()
        {
            List<string> asignaturas = new List<string>
            {
                "Matemáticas", "Física", "Química", "Historia", "Lengua"
            };

            List<double> notas = new List<double>();

            foreach (string a in asignaturas)
            {
                Console.Write("Ingrese la nota de " + a + ": ");
                double nota = Convert.ToDouble(Console.ReadLine());
                notas.Add(nota);
            }

            Console.WriteLine("\nNotas obtenidas:");
            for (int i = 0; i < asignaturas.Count; i++)
            {
                Console.WriteLine("En " + asignaturas[i] + " has sacado " + notas[i]);
            }
        }

        // EJERCICIO 4
        static void Ejercicio4()
        {
            List<int> numeros = new List<int>();

            Console.WriteLine("Ingrese 6 números ganadores de la lotería:");

            for (int i = 0; i < 6; i++)
            {
                Console.Write("Número " + (i + 1) + ": ");
                int num = Convert.ToInt32(Console.ReadLine());
                numeros.Add(num);
            }

            numeros.Sort();

            Console.WriteLine("Números ordenados de menor a mayor:");
            foreach (int n in numeros)
            {
                Console.WriteLine(n);
            }
        }

        // EJERCICIO 5
        static void Ejercicio5()
        {
            List<int> numeros = new List<int>();

            for (int i = 1; i <= 10; i++)
            {
                numeros.Add(i);
            }

            numeros.Reverse();

            Console.WriteLine("Números del 1 al 10 en orden inverso:");
            for (int i = 0; i < numeros.Count; i++)
            {
                Console.Write(numeros[i]);
                if (i < numeros.Count - 1)
                {
                    Console.Write(", ");
                }
            }
        }
    }
}
