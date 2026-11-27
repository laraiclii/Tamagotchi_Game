# Tamagotchi Game

A console-based Tamagotchi game written in Java. Create a virtual pet, choose its type and name, then keep it healthy by managing hunger, sleepiness, playfulness, and cleanliness.

## Game preview

```text
Enter your tamagotchi name: Mochi
Enter your tamagotchi type (cat/human/bird/bunny/dog): cat
   /\_/\
  / o o \
 (   "   )
  \~(*)~/
   // \\
What do you want to do with Mochi?
Sleep: ##########
Hunger: ##########
Happiness: ##########
Cleanliness: ##########
--------------------------------
1. Feed
2. Play
3. Clean
4. Sleep
5. Skip
-----------------------------------
> 
```

## Features

- Create a Tamagotchi with a custom name
- Choose from several creature types
- Feed, play, clean, and help the pet sleep
- Track four needs with changing status points
- Skip turns or multiple turns to advance the game
- Uses the Singleton and Factory design patterns

## Requirements

- Java 11 or newer
- Gradle Wrapper (included in the repository)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/laraiclii/Tamagotchi_game.git
cd Tamagotchi_game
```

Run the game:

```bash
./gradlew run
```

On Windows, use:

```bat
gradlew.bat run
```

## How to Play

1. Enter a name for your Tamagotchi.
2. Choose a creature type, such as cat, human, bird, bunny, or dog.
3. Select an action in the menu:
   - **Feed** — choose a food item
   - **Play** — play a number or character guessing game
   - **Clean** — bathe or poop
   - **Sleep** — satisfy the pet's sleep need
   - **Skip** — advance a chosen number of turns
4. Keep an eye on the pet's needs and status until the game ends.

## Project Structure

```text
src/main/java/softwaredesign/
├── Activities/          # Feeding, playing, cleaning, and sleeping behaviors
├── Factory/             # Tamagotchi creation logic
├── LifeCycle.java       # Main game loop
├── Main.java            # Application entry point
├── Need.java            # Shared need behavior
├── Tamagotchi.java      # Pet state and status management
└── FoodItem.java        # Food definitions

docs/                    # Assignment reports and design documents
build.gradle             # Java and Gradle configuration
```

## Building and Testing

Build the project:

```bash
./gradlew build
```

Run the included tests:

```bash
./gradlew test
```

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
