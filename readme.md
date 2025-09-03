# 🎮 One Level Game

A Java-based puzzle platformer inspired by "This is the Only Level" concept - one map that evolves with different mechanics at each stage.

## 🎯 Overview

This game challenges players to navigate through multiple stages using the same map layout, but with changing game mechanics, controls, and physics. Each stage introduces unique twists that transform the familiar environment into a new puzzle.

---

## ✨ Features

- **Single Map, Multiple Mechanics**: Same level layout with evolving gameplay rules
- **Java & StdDraw**: Built with Java using StdDraw for graphics
- **Object-Oriented Design**: Clean architecture following SOLID principles
- **Interactive UI**: Help system, timer, death counter, and restart controls
- **Physics System**: Gravity, collision detection, and smooth animations
- **Stage Variations**: Each stage introduces new movement mechanics and challenges

---

## 🕹️ How to Play

1. **Objective**: Guide the elephant from the start pipe to the exit pipe
2. **Controls**: Use arrow keys to move (controls may change per stage)
3. **Button Mechanism**: Press the button to open the door blocking your path
4. **Obstacles**: Avoid spikes and navigate around platforms
5. **Stage Progression**: Complete all 5 stages with different mechanics
6. **UI Controls**: 
   - Click "Help" for stage-specific hints
   - Click "Restart" to retry current stage
   - Click "Reset Game" to start over

---

## 🏗️ Architecture

The game follows object-oriented design principles with clear separation of concerns:

### Core Classes
- **`Main`**: Entry point and stage configuration
- **`Game`**: Main game loop, UI rendering, and state management
- **`Map`**: Physics engine, collision detection, and rendering
- **`Player`**: Player state (position, velocity, direction)
- **`Stage`**: Stage configurations (physics, controls, hints)

### Key Features
- Comprehensive collision detection system
- FPS-independent physics calculations
- Modular stage system for easy expansion
- Clean separation between game logic and rendering

---

## 📁 Project Structure

```
src/
├── Main.java        # Application entry point and stage setup
├── Game.java        # Main game loop and UI management
├── Map.java         # Physics, collisions, and rendering
├── Player.java      # Player state and properties
├── Stage.java       # Stage configurations and mechanics
└── StdDraw.java     # Graphics library
misc/
├── elephant-left.png    # Player sprite (facing left)
├── elephant-right.png   # Player sprite (facing right)
└── spikes.png          # Spike obstacle sprite
lib/
└── stdlib.jar          # Standard library
report/
└── project-report.pdf  # Technical documentation
```

---

## 🎮 Stage Mechanics

### Stage 1: Tutorial
- **Controls**: Standard arrow keys
- **Objective**: Learn basic movement and button mechanics

### Stage 2: Reversed Controls  
- **Controls**: Left/Right keys are swapped
- **Challenge**: Adapt to inverted movement

### Stage 3: Bouncy Physics
- **Mechanics**: Constant jumping (no jump control)
- **Challenge**: Time your movements with automatic bouncing

### Stage 4: Button Mastery
- **Mechanics**: Must press button 5 times to open door
- **Challenge**: Multiple button presses required

### Stage 5: Limited Movement
- **Mechanics**: Left movement disabled
- **Challenge**: Navigate using only right movement and jumping

---

## 🚀 Getting Started

### Prerequisites
- Java 8 or higher
- Terminal/Command prompt

### Installation & Running

```bash
# Clone the repository
git clone <repository-url>
cd one-level-game

# Compile the source files
javac -cp "lib/stdlib.jar" src/*.java

# Run the game
java -cp "lib/stdlib.jar:src" Main
```

### Alternative (if using an IDE)
1. Open project in your Java IDE
2. Add `lib/stdlib.jar` to classpath
3. Run `Main.java`

---

## 🎯 Game Tips

- Pay attention to the clue text for each stage
- Use the "Help" button when stuck
- Death counter tracks your attempts - try to minimize deaths!
- Some stages require patience and timing
- Each stage builds on previous mechanics

## 🛠️ Technical Details

- **Language**: Java
- **Graphics**: StdDraw library
- **FPS**: 60 FPS with frame-independent physics
- **Input**: Keyboard and mouse support
- **Resolution**: 800x600 pixels

---

## 📝 Author

**Ahmet Sait Denizli**  
📧 adenizlii@hotmail.com

## 📄 License

Educational project - not for commercial use.
