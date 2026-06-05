# Manual para usar mi Aplicacion de Tareas

Hola, este es un documento sencillo para aprender a usar nuestra nueva aplicacion para anotar pendientes. La armamos de forma muy simple para no complicarnos la vida.

---

## Indice

1. De que trata esta aplicacion
2. Que necesitas en tu computadora para que funcione
3. Pasos para entrar al programa
4. Botones principales y para que sirven
5. Dibujo de como se ve la pantalla
6. Que hacer si algo falla (Seccion de ayuda)
7. Paginas web de ayuda

---

## 1. De que trata esta aplicacion

Esta aplicacion es como una hoja de papel digital. Sirve para que no se te olviden las cosas que tienes que hacer en el dia. Puedes anotar una tarea, marcarla cuando ya la terminaste o borrarla si te equivocaste. Es ideal para organizar tus tareas de la escuela.

---

## 2. Que necesitas en tu computadora para que funcione

Para que el programa se abra bien, tu computadora necesita tener esto:
* Sistema operativo Windows 10 o Windows 11.
* El programa de Microsoft llamado .NET Framework instalado.
* Una pantalla normal para que los botones no se vean amontonados.

---

## 3. Pasos para entrar al programa

Cuando abras el programa, te va a pedir tu acceso. Solo haz esto:
1. Pon tu nombre en el primer cuadrito blanco.
2. Pon tu clave secreta en el segundo cuadrito.
3. Haz clic en el boton grande que dice "Ingresar".

---

## 4. Botones principales y para que sirven

Esta es la lista de los tres botones que mas vas a usar en la pantalla:

| Boton | ¿Que hace? | ¿Cual es el resultado? |
| :--- | :--- | :--- |
| Agregar Tarea | Guarda lo que escribiste | Aparece una nueva tarea en tu lista |
| Completar | Raya la tarea que elegiste | Te avisa que esa tarea ya esta lista |
| Eliminar | Desaparece la tarea | Borra el pendiente por completo |

---

## 5. Dibujo de como se ve la pantalla



El dibujo de arriba es una guia que muestra donde pusimos los botones y el cuadro blanco grande donde se van a ir amontonando tus tareas del dia.

---

## 6. Que hacer si algo falla (Seccion de ayuda)

A veces los programas fallan si dejas un cuadro vacio. Los programadores usamos un codigo para que el programa no se cierre de golpe si cometes un error. Se ve mas o menos asi:

```csharp
// Este codigo evita que el programa se rompa si dejas la tarea en blanco
if (textoDeLaTarea == "")
{
    Console.WriteLine("Por favor, escribe algo antes de presionar el boton.");
}