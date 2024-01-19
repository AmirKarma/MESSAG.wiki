# Sprint 1
>**Period:** 27.10.23 - 9.11.23
**Velocity:** 13
**Estimated time:** 8w 3d 2h
**Time spent:** 9w 3d 20m
**Underestimation of time:** 4d 6h 20m
**Time report:** [Sprint 1](https://youtrack.mni.thm.de/reports/time/136-130)

## User-Stories

### *Technische Spielbasis*
>**Estimated time:** 1w 2d 2h
**Time spent:** 1w 3d 7h 30m
**Story points:** 13
**Link:** [Technische Spielbasis](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-46/Technische-Spielbasis)

**Tasks:**

* Godot Tutorial 
	* We researched on the internet about Godot and watched tutorial videos on YouTube.
* In Godot eine Anwendung erstellen
	* The goal was to install Godot and run an application on a mobile phone.
	* The difficulty lay in connecting Godot with xCode to make it runnable on the iPhone.
* Github branches research
	* (TODO)
* GitHub/GitKraken anlegen
	* Initially, we had to decide whether to use GitHub or GitKraken.
	* The challenge at this point was that Godot could not connect directly to GitHub. Therefore, we decided to use GitKraken.
* Godot Anwendung auf einem Android Emulator
	* Here, we took care of getting the application to run on an Android emulator.
	* Now, an .apk file was automatically generated.
***
### *~~Anzeige von Ressourcen~~*

>**Estimated time:** 2d
**Time spent:** 1d 6h
**Story points:** 1
**Link:** [Anzeige von Ressourcen](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-19/Anzeige-von-Ressourcen)

**Tasks:**

* Darstellung von Ressourcen
	* In this task, we focused on designing a suitable display for the resources (Mooneten and Moonstones).
	* Due to discrepancies in the representation of resources, the display underwent multiple revisions and adjustments.
	* The total time required for this task was only 7 hours, despite an estimated duration of 10 hours.

**The user story was not completed in Sprint 1 because we did not have suitable textures for the resources.**
 ***

### *~~Spielfläche mit begehbaren und nicht begehbaren Feldern~~*

>**Estimated time:** 2d 2h
**Time spent:** 2d 6h 30m
**Story points:** 5
**Link:** [Spielfläche mit begehbaren und nicht begehbaren Feldern](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-37/Spielflache-mit-begehbaren-und-nicht-begehbaren-Feldern)

**Tasks:**

* Vordefinierter Bereich in dem der User sich bewegen kann
	* A fixed area was set up where the user can move freely.
	* The implementation of this task took 3 hours more than initially estimated due to discrepancies in the predefined area.
* Spielfeld Abgrenzung
	* The entire playing field was enclosed to prevent the player from moving outside of it.

**The user story was not completed in Sprint 1 because we did not find a suitable texture for the world.**
***
### *~~Erstes Erscheinen des Charakters~~*

>**Estimated time:** 2d 2h
**Time spent:** 2d 6h 30m
**Story points:** 13
**Link:** [Erstes Erscheinen des Charakters](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-17/Erstes-Erscheinen-des-Charakters)

**Tasks:**

* Textur Charakter
	* We searched for a suitable texture for the character and ultimately decided to commission one, as we couldn't find a texture that met our requirements.
	* The character was intended to be an astronaut in pixel art design.
* Einfügen des Charakters in Godot
	* The character was inserted into the game with all animations, including idle and run animations.
* Bewegen des Charakters in Godot
	* The character moves to the respective position by touching the screen.
	* We had to acquire new skills for the implementation of this task, which is why the actual time spent (23h) was significantly higher than the estimated time of 8h.
	* To allow the player to move not only in a straight line or directly to the position, we planned to implement a path-finding function for the next sprint.
***
# Sprint 2
>**Period:** 10.11.23 - 23.11.23
**Velocity:** 26
**Estimated time:** 9w 3d 4h
**Time spent:** 10w 1d 3h 50m
**Underestimation of time:** 2d 7h 50m
**Time report:** [Sprint 2](https://youtrack.mni.thm.de/reports/time/136-164)

## User Stories

### *Pipelines*

>**Estimated time:** 3d
**Time spent:** 1d 7h
**Story points:** 13
**Link:** [Pipelines](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-75/Pipelines)

**Tasks:**

* Adjust IOS Export
	* (TODO)
* Pipelines anlegen
	* (TODO)
***
### *~~Feldgrenze erweitern~~*

>**Estimated time:** 1d
**Time spent:** 7h
**Story points:** 5
**Link:** [Feldgrenze Erweiterung](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-76/Feldgrenze-Erweiterung)

**Tasks:**

* Kamera auf Player
	* Fixing the camera on the player allowed for an expansion of the playing area.
	* The player is now always positioned in the center of the screen.
	* Additionally, the resource bar has been fixed to the upper-left corner of the screen.
* ~~Karte vergrößern~~
	* The map had to be enlarged to allow the player to move in a larger area.
	* The issue here was that we lacked a suitable texture for the world, which is why the task couldn't be completed in this sprint.
* ~~Weltgrenze setzen~~
	* The world boundary could not be set yet because the map had not been enlarged.
	* Therefore, this task had to be postponed to the next sprint.
***
### *~~Hauptgebäude~~*

>**Estimated time:** 1d 1h
**Time spent:** 1d 2h 30m
**Story points:** 13
**Link:** [Hauptgebäude](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-72/Hauptgebaude)

**Tasks:**

* ~~Collision erstellen~~
	* It was planned to set up collision for the main building to prevent the player from walking into the main building.
	* Due to a missing texture, this task was not completed in Sprint 2.
* ~~Interaktion mit dem Hauptgebäude~~
	* Clicking on the main building opens a window.
	* This was implemented by placing an invisible button on the main building.
	* However, this task could not be completed due to the missing texture.
***
### *~~Raumschiff Minispiel Steuerung~~*

>**Estimated time:** 1d 6h
**Time spent:** 2d 4h
**Story points:** 13
**Link:** [Raumschiff Minispiel Steuerung](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-67/Raumschiff-Minispiel-Steuerung)

**Tasks:**

* Raumschiff-Steuerungssystem erstellen
	* Controls were implemented for the spaceship in the first mini-game, allowing it to rotate in all directions and accelerate or decelerate.
* ~~Weltall-Feeling vermitteln~~
	* The spaceship's movement was designed to simulate motion in a weightless space, allowing it to maneuver as if in a zero-gravity environment.
* ~~Warp Around World~~
	* (TODO)
* ~~Geschwindigkeitskontrolle~~
	* (TODO)
***
### *~~Raumschiff Minispiel Ablauf~~*

>**Estimated time:** 3d 7h
**Time spent:** 3d 4h
**Story points:** 13
**Link:** [Raumschiff Minispiel Ablauf](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-68/Raumschiff-Minispiel-Ablauf)

**Tasks:**

* Zerfall von getroffenen Kometen
	* (TODO)
* ~~Kometen-Generierung~~
	* (TODO)
* ~~Punkteberechnung~~
	* (TODO)
* ~~Lebensverlust bei Kometen-Kollision~~
	* (TODO)
* ~~Kollisionserkennung~~
	* (TODO)
***
### *~~Raumschiff Minispiel Setup~~*

>**Estimated time:** 1d 6h
**Time spent:** 2d 2h 30m
**Story points:** 8
**Link:** [Raumschiff Minispiel Setup](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-74/Raumschiff-Minispiel-Setup)

**Tasks:**

* ~~Lebensanzeige implementieren~~
	* (TODO)
* ~~Kollisionsabfrage mit Kometen~~
	* (TODO)
* ~~GameOver-Funktionalität~~
	* (TODO)
* ~~Zurück zum Gebäude Button~~
	* (TODO)
* ~~Erneut spielen Button~~
	* (TODO)
***
### *Erstes Erscheinen des Charakters*

>**Estimated time:** 4d 2h
**Time spent:** 1w 1d 1h
**Story points:** 13
**Link:** [Erstes Erscheinen des Charakters](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-17/Erstes-Erscheinen-des-Charakters)

**Tasks:**

* Path Finding für Charakter
	* By clicking on the screen, the player walks to the selected position, navigating around obstacles.
	* With a defined navigation region, the player can now find the shortest path to a selected position.
	* Due to the complexity of the task, implementation took 1 hour longer than estimated.
***
### *~~Anzeige von Ressourcen~~*

>**Estimated time:** 2d
**Time spent:** 1d 6h
**Story points:** 1
**Link:** [Anzeige von Ressourcen](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-19/Anzeige-von-Ressourcen)

**Tasks:**

* ~~Balken anpassen~~
	* The number of resources should be represented as a ProgressBar.
	* It was important to incorporate the ProgressBar into a fitting design.
	* Due to time constraints, the completion of the bars was postponed to the next sprint.
* ~~Geeignete Textur für Mooneten und Moonstones finden~~
	* The two currencies were intended to be represented in the resource bar using appropriate textures.
	* As we couldn't find suitable textures for the two resources in this sprint either, we decided to commission the textures in the next sprint to have them custom-made for us.
***
### *~~Spielfläche mit begehbaren und nicht-begehbaren Feldern~~*

>**Estimated time:** 2d 2h
**Time spent:** 2d 6h 30m
**Story points:** 5
**Link:** [Spielfläche mit begehbaren und nicht-begehbaren Feldern](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-37/Spielflache-mit-begehbaren-und-nicht-begehbaren-Feldern)

**Tasks:**

* ~~Textur für die Welt finden~~
	* We searched for a suitable texture for the world, but couldn't find one that met our requirements. For this reason, we decided to commission the world texture in the next sprint to have it custom-made for us.
***
# Sprint 3
>**Period:** 24.11.23 - 7.12.23
**Velocity:** 61
**Estimated time:** 8w 3d 7h
**Time spent:** 9w 6h 20m
**Underestimation of time:** 1d 7h 20m
**Time report:** [Sprint 3](https://youtrack.mni.thm.de/reports/time/136-170)

## User Stories

### *Feldgrenze Erweiterung*

>**Estimated time:** 1d
**Time spent:** 7h
**Story points:** 5
**Link:** [Feldgrenze Erweiterung](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-76/Feldgrenze-Erweiterung)

**Tasks:**

* Karte vergrößern
	* With a suitable texture now available for the world, the playing field could be expanded.
	* The map was designed large enough to accommodate all planned building areas on the playing field.
* Weltgrenze setzen
	* In line with the expanded map, the world boundary was redefined based on set collisions to demarcate the new playing field.
	* The boundary was set to be visually apparent for the player.
***
### *Hauptgebäude*

>**Estimated time:** 1d 1h
**Time spent:** 1d 2h 30m
**Story points:** 13
**Link:** [Hauptgebäude](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-72/Hauptgebaude)

**Tasks:**

* Collision erstellen
	* Collisions were created for the main building to prevent the player from walking into it.
* Interaktion mit dem Hauptgebäude
	* With the missing texture now available, the interaction with the main building could be completed.
***
### *Hauptgebäude Textur*

>**Estimated time:** 3h
**Time spent:** 1h 30m
**Story points:** 1
**Link:** [Hauptgebäude Textur](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-111/Hauptgebaude-Textur)

**Tasks:**

* Textur für Hauptgebäude
	* A suitable texture for the main building was selected. It is a 2D pixel art rocket.
***
### *Raumschiff Minispiel Steuerung*

>**Estimated time:** 1d 6h
**Time spent:** 2d 4h
**Story points:** 13
**Link:** [Raumschiff Minispiel Steuerung](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G3-67/Raumschiff-Minispiel-Steuerung)

**Tasks:**

* Weltall-Feeling vermitteln
	* The player gets the sensation of being in space due to an implemented weightlessness effect.
* Warp Around World
	* It was ensured that the mini-game has no field boundaries. 
	* Once the player's spaceship flies out of the playing field, it lands on the opposite side (Warp around world).
* Geschwindigkeitskontrolle
	* Speed control was implemented to ensure that the player can only accelerate up to a certain speed. 
	* The player cannot exceed this speed.
***