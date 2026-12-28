# Alice 2 Visual Programming Coursework

Eight worlds I built in Alice 2 for *Algoritmos y Programas I* at ITAM. The exercises range from choreographing a single character to using input, loops and arithmetic to change what happens in a scene. Four worlds include an HTML export of their visual program.

## Featured world · Bajo del mar

![Saved Alice 2 preview of two fish near the sea floor](images/under-the-sea.png)

In *Bajo del mar* (Under the Sea), a teacher asks a student to perform a swimming routine. The viewer can replay it and then choose one of two questions. Choosing `MAR` calculates the swimmer’s speed over 1.5 km in 20 minutes. The other branch uses a bottling machine’s output of 240 bottles in 20 minutes to predict its output in 90 minutes.

The three scenes run in sequence. Inside the routine, a loop repeats movements and some actions run together. Two separate methods, `calculaVelocidad` and `calculaBotellas`, handle the arithmetic. The dialogue and prompts are in Spanish.

[Open the world file](worlds/under-the-sea.a2w) · [Read the exported program](listings/under-the-sea.html)

## Other worlds

| World | What to look for | HTML listing |
| --- | --- | --- |
| [Gymnast](worlds/gymnast.a2w) | A sequence of moves, turns and rolls. | — |
| [Jumping frog](worlds/jumping-frog.a2w) | A reusable method for the frog’s jump. | [View code](listings/jumping-frog.html) |
| [Dragon and frog](worlds/dragon-and-frog.a2w) | Flying and jumping behaviors in the same scene. | — |
| [Castle](worlds/castle.a2w) | Several characters coordinated across scenes. | [View code](listings/castle.html) |
| [Travel cost](worlds/travel-cost.a2w) | Arithmetic with trip distance, duration and cost. | — |
| [Heights](worlds/heights.a2w) | The minimum, maximum and average of a set of heights. | [View code](listings/heights.html) |
| [Summations](worlds/summations.a2w) | A sum calculated from user input. | — |

## Run a world or read its code

1. Download the repository as a ZIP and extract it, or clone it with `git clone https://github.com/DiegoHuesos/alice2-visual-programming-coursework.git`.
2. In **Alice 2**, open a `.a2w` file from `worlds/`. Click **Play** to run the scene. To see what starts it, inspect the world’s events and follow the method called at startup.
3. To read an exported program without installing Alice, open one of the four files in `listings/` in a browser. Each HTML file is a static listing of events and methods.

The [companion Java repository](https://github.com/DiegoHuesos/java-fundamentals-oop-algorithms) contains the course’s object-oriented programming, algorithms and Swing exercises, including Conecta4.
