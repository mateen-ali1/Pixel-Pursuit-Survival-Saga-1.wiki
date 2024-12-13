Level Design
The game consists of a single level where:
The player starts at the bottom of the screen.
Enemies are distributed randomly across the level, moving unpredictably.
Collectible items are placed near enemies to add difficulty.


Class Diagram
Here is the UML Class Diagram used in the design phase:
+----------------+
|     Player     |
+----------------+
| health         |
| energy         |
| strength       |
| move()         |
| draw()         |
| use_item()     |
+----------------+
          |
          v
+----------------+
|     Enemy      |
+----------------+
| move()         |
| draw()         |
+----------------+
         |
         v
+----------------+
|     Item       |
+----------------+
| draw()         |
+----------------+
Use Case Diagram
+-------------------------------+
|         Use Case              |
+-------------------------------+
| Player collects items         |
| Player uses inventory items    |
| Player moves to avoid enemies |
| Enemies reduce player's health|
+-------------------------------+

