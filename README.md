# Alice 2 Visual Programming Coursework

Seven exercises and one team project from *Algoritmos y Programas I* at ITAM. The Alice 2 worlds turn visual programs into animated scenes you can play, inspect and edit. Start with *Bajo del mar* to see how a swimmer’s routine leads to two different calculations.

## Getting started

1. Download the coursework using **Code → Download ZIP** and extract it, or clone it with `git clone https://github.com/DiegoHuesos/alice2-visual-programming-coursework.git`.
2. Download [Alice 2.6.1 (English Gallery Complete)](https://www.alice.org/get-alice/alice-2/) for your operating system. On Windows, extract the entire ZIP before launching `Alice.exe`. On macOS, open the `.dmg` and drag Alice to Applications. On Debian or Ubuntu, install the downloaded package with `sudo apt install ./Alice_2_6_1.deb`.
3. In Alice, select **File → Open World**, choose an `.a2w` file and click **Play**. To follow the visual program, open the method called by **When the world starts**. You can also open the HTML exports directly in a browser.

## Featured exercise · Bajo del mar

![Two fish facing each other near the sea floor in Bajo del mar](exercises/under-the-sea/under-the-sea.png)

A student fish performs a swimming routine for its teacher. The animation combines a loop with simultaneous movements. After the routine, enter `no` to skip the replay and choose a question. Both branches were tested on Windows with Alice 2.6.1.

| Enter | Question | Result shown |
| --- | --- | --- |
| `MAR` | How fast does the fish swim if it covers 1.5 km in 20 minutes? | `4.5` km/h |
| `EMBOTELLADORA` | If a machine fills 240 bottles in 20 minutes, how many can it fill in 90 minutes? | `1080.0` bottles |

[Open the world](exercises/under-the-sea/under-the-sea.a2w) · [Read the visual program (HTML)](exercises/under-the-sea/under-the-sea.html)

## Team project · Dr. Fluxograma

In *Salvando a la CDMX de los malvados planes del Dr. Fluxograma*, Agent Yamil solves a factorial puzzle to enter a desert hideout, meets Saltitos the rabbit and reaches the doctor’s laboratory before reporting back to Control.

Alberto André Alonso Escalante, Yamil Yael Sánchez Galván and Diego Hernández Delgado created the original project for Ana Eugenia Díaz Rosiñol’s class in 2017. Their 14-page report includes screenshots, pseudocode and flowcharts. The playable world is a later reconstruction of the four scenes, built from the characters and arithmetic methods in the surviving *Sumatorias* world.

| Scene | Inputs tested on Windows with Alice 2.6.1 | Result |
| --- | --- | --- |
| Desert entrance | `5` | 5! = 120. The entrance opens. |
| Saltitos’s hideout | `4` | 1 + 2 + 3 + 4 = 10. |
| Laboratory | `221` lb, `68` °F, Fibonacci position `8` | 100 kg, 20 °C and 13. The mission returns to Control. |

The lab uses the report’s conversion factor of 2.21 lb/kg and counts zero as the first Fibonacci term.

[Open the reconstructed world](projects/dr-fluxograma/dr-fluxograma.a2w) · [Read the original team report (PDF)](projects/dr-fluxograma/dr-fluxograma.pdf)

## Other exercises

Each folder in `exercises/` contains one world and its available materials. The team project and its report are together in `projects/dr-fluxograma/`.

| Alice world | What to look for | Supporting material |
| --- | --- | --- |
| [Castle](exercises/castle/castle.a2w) | Several characters coordinate their actions in one scene. | [Visual program (HTML)](exercises/castle/castle.html) |
| [Dragon and Frog](exercises/dragon-and-frog/dragon-and-frog.a2w) | Flying and jumping in the same scene. | — |
| [Gymnast](exercises/gymnast/gymnast.a2w) | A routine built from moves, turns and rolls. | [Report (PDF)](exercises/gymnast/gymnast.pdf) |
| [Heights](exercises/heights/heights.a2w) | Find the minimum, maximum and average of a set of heights. | [Visual program (HTML)](exercises/heights/heights.html) |
| [Jumping Frog](exercises/jumping-frog/jumping-frog.a2w) | A reusable method controls the frog’s jump. | [Visual program (HTML)](exercises/jumping-frog/jumping-frog.html) · [Report (PDF)](exercises/jumping-frog/jumping-frog.pdf) |
| [Travel Cost](exercises/travel-cost/travel-cost.a2w) | Calculate a trip’s cost from distance, duration and expenses. | — |

The course’s Java algorithms, object-oriented programming exercises and Swing projects are in the [companion Java repository](https://github.com/DiegoHuesos/java-fundamentals-oop-algorithms).
