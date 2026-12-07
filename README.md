# comp120_project2
Comp 120 project 2

# Project Overview
This project is an interactive Simon Says memory game developed using an Arduino Uno. The goal of the game is to memorize and correctly repeat a randomly generated sequence of lights by pushing two buttons (one for right and one for left).

The game begins with a sequence of one light (either left or right) and progressively increases in difficulty by adding one more light to the sequence after every round passed. A piezo speaker provides audio feedback throughout the game indicating the beginning of the game, successful rounds and an incorrect response. 

# Group Members
- Lucas Lussier
- Loic Ramos
- Paul Jesic

# Hardware Components
The following components were used to construct the game:
- 1 x Arduino Uno
- 1 x Breadboard
- 3 x  LEDs
- 2 x Push buttons
- 1 x Piezo speaker
- 4 x Resistor
- Jumper wires
- 1 x USB cable

# Circuit

Here is a photo of the TinkerCad circuit:
![TinkerCad circuit](5da89274-9901-4b76-9605-42b8f0cabc84.png)

Here is a photo of the physical circuit:


![Physical circuit](f025ccb1-4cba-40c1-9c7e-f866a7cebb4f.jpg)

# Game Instructions
1. Plug in the USB and upload the Arduino IDE code to automatically start the game
2. The speaker will play an introductory tune.
3. The two lights will show a specific sequence that you will have to memorize. Each LED stays on for 250 milliseconds.
4. Repeat the displayed sequence of lights by pressing the left and right buttons.
5. Each button must be pressed within three seconds.
6. If the sequence is repeated correctly, a cheerful jingle plays and the next round starts right after.
7. Every successful round adds one light to the sequence.
8. If an incorrect button is pressed or the time limit is exceeded, the game ends and a sounds plays indicating that the game is over.
9. You can now keep playing or stop by unplugging the USB!

The goal is to pass as many levels as possible without making a mistake or exceeding the time limit. Good luck!!!

# How to Run the Project
1. Download or clone this GitHub repository.
2. Open the Arduino source code (.ino file) using the Arduino IDE.
3. Assemble the hardware circuit according to the circuit diagram provided above.
4. Connect the Arduino Uno to a computer using a USB cable.
5. Select Tools, then Board, then Arduino Uno and the correct Port
6. Compile and upload the program to the Arduino.
7. Open tools, Serial Monitor, then 9600 baud to see the Serial Monitor if desired.
9. Follow the game instructions to begin playing.

# Software Design
The game was coded using various functions to operate different parts of the game. Using functions in this manner improves readability and organization.

Here is a list of the functions used and what they do:
- setup() Initializes the Arduino pins and prepares the hardware
- playSound (int soundID) Plays a different sound through the Piezo speaker based on the supplied sound ID.
- getUserInput() Detects the player's button press within the time limit, provides visual and audio feedback, and returns the corresponding character (L, R, or X for a timeout)
- playerMove() Compares the player's inputs against the stored sequence and determines whether to advance to the next level or reset the game. Returns 1 for success and 0 for failure.
- desplayseq() Displays the current level and sequence in the Serial Monitor while physically displaying the sequence using the LEDs and speaker
- nextLevel() Randomly generates a left or right sequence element and stores it at the corresponding index in the sequence array.
- loop() Controls the main game cycle by displaying the sequence, processing play inputs, and generating the next sequence element.

# Serial Monitor
The serial monitor on the Arduino IDE can be used to provide addition information about the game's progression. This includes the current level, the generated sequence and the game results. Please note that the serial monitor is not required to play the game.

Sample serial monitor:


![Sample serial monitor](2608a9f1-4f2f-4446-b862-9220403dd9e0.png)



