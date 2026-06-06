# Actividad — OOP + Estructuras de Datos · C#

| Campo | Dato |
|---|---|
| Nombre | Kevin Eduardo Meneses Cruz |
| Grupo | 1A sistemas |
| Materia | Estructura de datos |
| Fecha | 2026-06-06 |

## Puntaje opción múltiple
**7 / 12** (58%)

## Etapa 01 — Calentamiento

**1. Después de ejecutar las líneas A, B, C y D ¿cuántos elementos tiene la pila?**
Respuesta: 4 — ✔ Correcto

**2. ¿Qué imprime la línea E? (historial.Peek())**
Respuesta: Tacos x2 — ✖ Incorrecto

**3. ¿Cuántos elementos quedan en la pila después de la línea F? (historial.Pop())**
Respuesta: 2 — ✖ Incorrecto

**4. ¿Qué imprime la línea G? (historial.Count)**
Respuesta: 3 — ✔ Correcto

**5. ¿Qué imprime la línea H? (historial.Peek() después del Pop)**
Respuesta: Jugo naranja — ✖ Incorrecto

**6. Si declaras Stack<string> y llamas Push(42), ¿qué ocurre?**
Respuesta: Error de compilación — Stack<string> solo acepta textos — ✔ Correcto

## Etapa 02 — Stack en vivo

**1. Tienes una pila con: Torta (tope) → Agua → Tacos (fondo). Llamas Pop() dos veces. ¿Qué queda en la pila?**
Respuesta: Solo Tacos — ✔ Correcto

**2. ¿En qué orden imprime el foreach una pila con: A (tope) → B → C (fondo)?**
Respuesta: En orden aleatorio — ✖ Incorrecto

**3. ¿Cuál es la DIFERENCIA real entre Peek() y Pop()?**
Respuesta: Peek() mira el tope sin quitarlo; Pop() lo quita y lo devuelve — ✔ Correcto

**4. ¿Qué error lanza C# si llamas Pop() en una pila vacía?**
Respuesta: InvalidOperationException — ✔ Correcto

**5. ¿Por qué Stack<T> es la estructura ideal para implementar Ctrl+Z?**
Respuesta: Porque siempre expone el último elemento agregado — LIFO coincide con 'deshacer lo más reciente' — ✔ Correcto

**6. ¿Cuál de estas declaraciones es correcta para una pila de números enteros?**
Respuesta: int[] pila = new Stack<int>(); — ✖ Incorrecto

## Etapa 03 — Bugs

**Bug #1:**
pues esta mal por que no indica como y el codio es este
Console.WriteLine(historial.Peek());


**Bug #2:**
puso string y ocupo numeros enteros asi que le produjo el error por el string
codogo correcto 
stack<in>precios = new Stack<in>();
precio.Push(22);
codigo correcto

**Bug #3:**
le falya un codigo que es 
Console.WriteLine(historial.push());
y por que no indica que va aser

## Etapa 04 — Diseño

**Reto elegido:** 🎵 App de música — Lista de reproducción LIFO

**Solución:**
using System;
using System.Miusic

class Program
{
    static void Main()
    {
        Stack<string> historial = new Stack<string>();

        historial.Push("the way you make me");           // línea A
        historial.Push("un mundo atus pies");          // línea B
        historial.Push("te engañe");       // línea C
      

         string reproducir=historial.topr   // línea E
        Console.WriteLine(historial.po);    // línea F
        Console.WriteLine(historial.Count);    // línea G
       
    }
}

**Reflexión:**
pues la pop que nos prmite quitar
pues esta me define en quitar una musica y poner otra 
no lo se pero utilizari el mismo metodo
