# 🐍 Classic Snake Game (C Implementation)

A robust, high-performance console implementation of the legendary Snake game. Built entirely in **C** with a focus on memory efficiency, real-time input handling, and persistent game state management.

---

## 📸 Gameplay Demo

| **1. Dynamic Menu** | **2. Live Gameplay** | **3. High Score System** |
|:---:|:---:|:---:|
| <img src="screenshots/menu.png" width="280"> | <img src="screenshots/gameplay.png" width="280"> | <img src="screenshots/gameover.png" width="280"> |
| *Select difficulty (Easy/Medium/Hard)* | *Smooth rendering & collision logic* | *Persistent tracking of best runs* |

---

## ✨ Key Features

### 🎮 Core Gameplay
* **Dynamic Difficulty:** Adjustable speed settings allow players to choose their challenge level (Easy, Medium, Hard).
* **Real-Time Rendering:** Uses custom cursor positioning for flicker-free frame updates in the console.
* **Responsive Controls:** Implements `conio.h` for non-blocking keyboard input, ensuring smooth snake movement.

### 💾 Data Persistence
* **High Score Tracking:** Automatically creates and updates a `highscore.txt` file to save the player's best record permanently.
* **Session Management:** Tracks current score vs. high score in real-time during gameplay.

### 🛠️ Technical Highlights
* **Direct Memory Manipulation:** Efficient handling of game state arrays for snake body coordinates.
* **Windows API Integration:** Utilizes `windows.h` for precise `Sleep()` timing and console cursor management.
* **Modular Codebase:** Separates game logic (`game.c`) from the entry point (`main.c`) for cleaner architecture.

---
## ⚙️ Game Loop (The Engine)

The core engine runs on a continuous `while` loop that performs three critical steps every frame:

1.  **Input:** Checks for non-blocking keystrokes using `_kbhit()` and `_getch()`.
2.  **Logic:** Updates coordinates, calculates physics (collisions with walls/self), and handles eating mechanics.
3.  **Render:** Draws the grid, snake body, and fruit to the console buffer using direct cursor manipulation.

```c
// Pseudo-code of the Engine
while (!gameOver) {
    Input();  // Read controls
    Logic();  // Move snake & check collisions
    Render(); // Draw frame
    Sleep(speed); // Control game speed
}
```

## 🏗️ Architecture & Project Structure

This project follows a modular procedural design to ensure code readability and maintainability.

```bash
snake_game_c/
├── 📄 main.c           # Entry Point: Handles Menu & Game Loop initialization
├── 📄 game.c           # Core Logic: Rendering, Input Handling, & Physics
├── 📄 game.h           # Header: Function Prototypes & Global Constants
└── 📂 screenshots/     # Project demo images
```
## 👨‍💻 Tech Stack

* **Language:** C (C99 Standard)
* **Libraries:**
    * `<stdio.h>` & `<stdlib.h>` (Standard I/O & Memory)
    * `<conio.h>` (Input handling)
    * `<windows.h>` (System calls & Timing)
* **Tools:** VS Code, MinGW GCC Compiler
---

## 🚀 How to Run

### Prerequisites
* **Compiler:** GCC (MinGW recommended for Windows)
* **OS:** Windows (Required due to `<windows.h>` and `<conio.h>` dependencies)

### Installation & Execution
1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Hassan-khan-5535/Snake-Game.git
    ```
2.  **Navigate to the Folder**
    ```bash
    cd Snake-Game/snake_game_c
    ```
3.  **Compile the Code**
    ```bash
    gcc main.c game.c -o snake
    ```
4.  **Run the Game**
    ```bash
    .\snake
    ```
## 👥 Authors / Team Members

| Name | Role |
| :--- | :--- |
| **Hassan Khan** | Core Game Logic, Physics Engine & UI |
| **Abdur Rehman** | System Architecture & Testing |        

* **Course:** Programming Fundamentals (PF)
* **University:** COMSATS University Islamabad, Abbottabad Campus
---
*This project was developed for academic purposes to demonstrate proficiency in C, algorithm design, and system-level programming.*
