# Alice 2 Visual Programming Coursework

Alice 2 coursework from *Algoritmos y Programas I* at ITAM. The repository contains seven standalone exercises and a playable reconstruction of our team project. Four exercises include an HTML export of their visual program.

## Featured world · Bajo del mar

![Saved Alice 2 preview of two fish near the sea floor](images/under-the-sea.png)

In *Bajo del mar* (Under the Sea), a teacher asks a student to perform a swimming routine. The viewer can replay it and then choose one of two questions. Choosing `MAR` calculates the swimmer’s speed over 1.5 km in 20 minutes. The other branch uses a bottling machine’s output of 240 bottles in 20 minutes to predict its output in 90 minutes.

The three scenes run in sequence. Inside the routine, a loop repeats movements and some actions run together. Two separate methods, `calculaVelocidad` and `calculaBotellas`, handle the arithmetic. The dialogue and prompts are in Spanish.

[Open the world file](worlds/under-the-sea.a2w) · [Read the exported program](listings/under-the-sea.html)

### Windows test results

I ran *Bajo del mar* twice on Windows with Alice 2.6.1, choosing a different answer each time. The student fish displayed both results in a speech bubble.

| Answer entered | Value displayed | Meaning |
| --- | --- | --- |
| `MAR` | `4.5` | The swimmer’s speed in km/h. |
| `EMBOTELLADORA` | `1080.0` | The number of bottles filled in 90 minutes. |

## Team project · Dr. Fluxograma

In *Salvando a la CDMX de los malvados planes del Dr. Fluxograma*, Agent Yamil follows Control’s radio instructions into the desert. A factorial unlocks the entrance to the hideout. Inside, Saltitos the rabbit challenges Yamil to sum a series. The doctor then converts pounds to kilograms and Fahrenheit to Celsius and calculates a Fibonacci number before Control signs off.

Alberto André Alonso Escalante, Yamil Yael Sánchez Galván and Diego Hernández Delgado created the original project for Ana Eugenia Díaz Rosiñol’s class in 2017. The 14-page report preserves their screenshots, walkthrough, pseudocode and flowcharts. The playable reconstruction uses characters and arithmetic methods from the surviving *Sumatorias* world to recreate the four scenes described in the report.

To replay the Windows test in Alice 2.6.1, enter `5` at the rock (5! = 120) and `4` for Saltitos (1 + 2 + 3 + 4 = 10). In the lab, enter `221` pounds, `68` °F and Fibonacci position `8`. The doctor displays 100 kg, 20 °C and 13 before the scene returns to Control. The game uses the report’s conversion factor of 2.21 lb/kg and counts zero as the first Fibonacci term.

[Play the reconstruction in Alice 2](projects/dr-fluxograma/dr-fluxograma.a2w) · [Read the original team report (PDF)](projects/dr-fluxograma/dr-fluxograma.pdf)

## Other worlds

| World | What to look for | Code and reports |
| --- | --- | --- |
| [Gymnast](exercises/gymnast/gymnast.a2w) | A sequence of moves, turns and rolls. | [Assignment report (PDF)](exercises/gymnast/gymnast.pdf) |
| [Jumping Frog](exercises/jumping-frog/jumping-frog.a2w) | A reusable method for the frog’s jump. | [View code](exercises/jumping-frog/jumping-frog.html) · [Assignment report (PDF)](exercises/jumping-frog/jumping-frog.pdf) |
| [Dragon and frog](worlds/dragon-and-frog.a2w) | Flying and jumping behaviors in the same scene. | — |
| [Castle](worlds/castle.a2w) | Several characters coordinated across scenes. | [View code](listings/castle.html) |
| [Travel cost](worlds/travel-cost.a2w) | Arithmetic with trip distance, duration and cost. | — |
| [Heights](worlds/heights.a2w) | The minimum, maximum and average of a set of heights. | [View code](listings/heights.html) |

## Install Alice 2

These worlds use the Alice 2 `.a2w` format. On a desktop or laptop, download **Alice 2.6.1** for your operating system under **English Gallery Complete** on the [official Alice 2 download page](https://www.alice.org/get-alice/alice-2/).

| System | Install and launch |
| --- | --- |
| Windows | Right-click the downloaded ZIP, choose **Extract All**, then open the extracted folder and double-click `Alice.exe`. Keep it with the other extracted files. |
| macOS | Open the downloaded `.dmg`, drag Alice into **Applications**, then launch it from there. |
| Debian or Ubuntu | From the folder containing the download, run `sudo apt install ./Alice_2_6_1.deb`, then launch Alice from the applications menu. |

## Run your first world

1. On this repository’s GitHub page, choose **Code → Download ZIP** and extract the coursework. If you use Git, you can get the same files with `git clone https://github.com/DiegoHuesos/alice2-visual-programming-coursework.git`.
2. Launch Alice 2 and choose **File → Open World**. Select `worlds/under-the-sea.a2w` for the example below, or `projects/dr-fluxograma/dr-fluxograma.a2w` for the team project.
3. Click **Play** in the editor. In *Bajo del mar*, watch the swimming routine, enter `no` when asked whether to repeat it, then enter `MAR` to see the swimmer’s speed. Play again and enter `EMBOTELLADORA` at the last prompt to try the bottle calculation.

To follow the logic in Alice, find **When the world starts** in the events panel and open the method it calls. You can also open any of the four HTML exports in a browser without installing Alice, including [the listing for *Bajo del mar*](listings/under-the-sea.html).

The [companion Java repository](https://github.com/DiegoHuesos/java-fundamentals-oop-algorithms) contains the course’s object-oriented programming, algorithms and Swing exercises, including Conecta4.
