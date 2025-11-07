# Keep Breathing Game

A JavaFX-based survival game where you must survive seven days on an abandoned ship at sea.

## Description

**Keep Breathing** is an interactive survival game built with JavaFX. You find yourself trapped on an abandoned ship in the middle of the ocean and must survive for seven days until help arrives. The goal is to solve puzzles and manage your resources wisely to maintain your health points above 75 each day.

### Game Mechanics

- The game starts each day with 25% health points
- You need at least 76 health points to survive each day
- You lose 75 points when you wake up each morning
- There are four machines in four separate rooms:

#### Machines:
1. **Food Machine** - Allows one free use and gives 55 points
   - After the free use, you must solve a puzzle from the Luck Machine to use it again

2. **Vegetable Machine** - Can only be used once per day, gives 15 points

3. **Water Machine** - Can only be used once per day, gives 10 points

4. **Luck Machine** - After solving the puzzle, you can use the key in the Food Room
   - ⚠️ Warning: Wrong answers decrease your balance by 20%

### Strategy

You must collect enough food balance before sleeping. Be careful with the Luck Machine - incorrect answers can significantly reduce your balance. Use resources intelligently to survive seven consecutive days!

## Technologies

- **Java 17**
- **JavaFX 17.0.2**
- **Gradle** (Build Tool)
- **JUnit 5** (Testing)

## Requirements

- JDK 17 or higher
- Gradle (or use the included Gradle Wrapper)

## How to Run

1. Clone the repository:
```bash
git clone <repository-url>
cd Keep_BreathingGame
```

2. Navigate to the project directory:
```bash
cd de.fh_zwickau.oose.zuul05
```

3. Run the application:
```bash
# On Windows
gradlew.bat run

# On Linux/Mac
./gradlew run
```

## Project Structure

```
de.fh_zwickau.oose.zuul05/
├── src/
│   ├── main/
│   │   ├── java/          # Java source files
│   │   └── resources/     # FXML files, images, CSS
│   └── test/              # Test files
├── build.gradle           # Gradle build configuration
└── settings.gradle        # Gradle settings
```

## License

This project is part of a university course (OOSE - Object-Oriented Software Engineering).

---

**Good luck surviving the seven days! 🌊⛵**
