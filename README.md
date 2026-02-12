
---

# 🚗 CarGame (Java)

A simple 2D car game developed in **Java** using AWT/Swing.
The player controls a car and avoids collisions with enemy cars.

This project was built using **NetBeans IDE** with **Apache Ant** build system.

---

## 📌 Project Type

* Language: **Java**
* GUI: **AWT / Swing**
* Build Tool: **Apache Ant**
* IDE: **NetBeans**

---

## 📂 Project Structure

```
CarGame/
│
├── src/
│   └── cargame/
│       └── CarGame.java        # Main game source file
│
├── build/                      # Compiled files
│   ├── classes/
│   │   └── cargame/
│   │       └── CarGame.class
│   ├── carred.png              # Player car image
│   ├── caryellow.png           # Enemy car image
│   └── CarGame.html
│
├── nbproject/                  # NetBeans configuration files
│
├── build.xml                   # Ant build configuration
├── manifest.mf                 # Manifest file
└── applet.policy               # Security policy file
```

---

## 🎮 Game Features

* Player-controlled car
* Enemy car movement
* Collision detection
* Basic 2D graphics rendering
* Keyboard controls

---

## ▶️ How to Run the Game

### ✅ Option 1: Run Using NetBeans (Recommended)

1. Open **NetBeans IDE**
2. Click **File → Open Project**
3. Select the `CarGame` folder
4. Click **Run Project**

---

### ✅ Option 2: Run Using Command Line (Ant)

Make sure Java JDK is installed.

Check:

```
java -version
javac -version
```

Then inside the project folder:

```
ant run
```

---

### ✅ Option 3: Run Compiled Class Directly

Navigate to:

```
build/classes/
```

Run:

```
java cargame.CarGame
```

---

## 🎮 Controls

* Arrow keys to move the car
* Avoid collision with the enemy car
* Game ends on collision

---

## 🧠 Game Logic Overview

* The main class: `CarGame.java`
* Uses Java graphics rendering (paint method)
* Game loop updates car positions
* Collision detection checks overlapping bounds
* Images:

  * `carred.png` → Player
  * `caryellow.png` → Enemy

---

## 🛠 Requirements

* Java JDK 8 or higher
* NetBeans IDE (recommended)
* Apache Ant (if running from CLI)

---



---

## 📦 Build JAR File

To generate a runnable JAR:

```
ant jar
```

The JAR file will be created inside the `dist/` folder (if configured in build.xml).

---

