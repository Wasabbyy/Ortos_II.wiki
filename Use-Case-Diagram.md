<img width="1500" height="500" alt="image" src="https://github.com/user-attachments/assets/0f27b976-5794-497b-ae74-408c50712193" />


# Ortos II - Player Interaction Use Cases

This use case diagram illustrates the core interactions between the **Player** and the **Ortos II game system**.  
The diagram shows the main functionalities available to players and their relationships.

---

## Primary Use Cases
- **Start Game** – Player initiates a new game session  
- **Move Character** – Player controls character movement using input controls  
- **Shoot Projectiles** – Player attacks enemies by firing projectiles  
- **Collect Items** – Player gathers items and power-ups throughout the game  
- **Fight Enemies** – Player engages in combat with various enemy types  
- **Pause / Exit** – Player can pause the game or exit the application  

---

## Conditional Use Cases
- **Open Gate** – Gate becomes accessible only after all enemies in the room are defeated  
- **Use Gate (Teleport to Center)** – Player passes through the gate to teleport to the center of the room  
- **Respawn** – Enemies are respawned when the player uses the gate  

---

## Use Case Relationships
- **Fight Enemies** → *extends* → **Open Gate**  
  *The gate only opens when all enemies are defeated*  

- **Open Gate** → *includes* → **Use Gate**  
  *Using the gate requires it to be open*  

- **Use Gate** → *includes* → **Respawn**  
  *Passing through the gate triggers enemy respawning and player healing*  

---

## Game Flow
1. Start the game  
2. Move around the map while fighting enemies  
3. Once all enemies are defeated, the gate opens  
4. Player can then use the gate to teleport to the center  
5. This triggers enemy respawning and full health restoration  
6. The cycle continues for continuous gameplay  

---

## Design Summary
This design creates a **loop-based gameplay mechanic** where players must clear rooms of enemies to progress.  
The gate serves as both a **reward mechanism** and a way to **reset the challenge**.
