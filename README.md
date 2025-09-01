# 🎯 Real-Time Rope Pulling Game Simulation

<div align="center">

![Rope Pulling Game](https://img.shields.io/badge/Game-Rope%20Pulling-blue?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C-orange?style=for-the-badge)
![Graphics](https://img.shields.io/badge/Graphics-OpenGL-green?style=for-the-badge)
![IPC](https://img.shields.io/badge/IPC-Pipes%20%26%20Signals-red?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey?style=for-the-badge)

*A sophisticated multi-process simulation of the classic rope pulling game with real-time graphics and advanced inter-process communication*

</div>

## 🌟 Project Overview

This project implements a **real-time rope pulling game simulation** featuring two teams of 4 players each competing in a virtual tug-of-war. The application demonstrates advanced **Linux systems programming concepts** including process management, inter-process communication, signal handling, and real-time graphics visualization.

<div align="center">
<img width="683" height="199" alt="image" src="https://github.com/user-attachments/assets/fcfefc89-d462-41de-9b1c-dae57edef75e" />
</div>

### 🎮 Game Mechanics

- **8 Players**: 4 vs 4 team competition (Team 1 vs Team 2)
- **Dynamic Energy System**: Players have energy that affects their pulling power
- **Strategic Positioning**: Player location on rope affects effort multiplier
- **Real-time Visualization**: OpenGL graphics showing animated players and rope movement
- **Configurable Parameters**: Customizable game settings via configuration files

## 🏗️ Architecture & Design

### Multi-Process Architecture
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Parent    │◄──►│   Graphics   │    │   Players   │
│   Process   │    │   Process    │    │ (8 children) │
│   (main.c)  │    │ (graphics.c) │    │ (player.c)  │
└─────────────┘    └──────────────┘    └─────────────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                    Signal & Pipe IPC
```

### Communication Mechanisms
- **Signals**: Process synchronization and game state changes
- **Pipes**: Data exchange between processes
- **Real-time Updates**: Continuous state synchronization

## 🚀 Features

### ⚡ Real-Time Gameplay
- **Dynamic Energy Management**: Players consume energy while pulling
- **Falling Mechanism**: Players can fall and recover with random timing
- **Position-Based Scoring**: Location on rope affects pulling effectiveness
- **Live Score Tracking**: Real-time effort calculation and display

### 🎨 Visual Graphics
- **Animated Characters**: Player sprites with energy bars and animations
- **Dynamic Rope Movement**: Visual representation of team efforts
- **Environmental Effects**: Sky, clouds, sun, and grass background
- **Game Statistics**: Round numbers, scores, and winner announcements

### ⚙️ Advanced Configuration
- **Energy Ranges**: Customizable min/max energy values
- **Decay Rates**: Configurable energy loss per second
- **Recovery Times**: Adjustable fall recovery periods
- **Win Conditions**: Multiple game-ending criteria
- **Time Limits**: Maximum game duration settings

## 📋 Requirements

### System Dependencies
```bash
# Ubuntu/Debian
sudo apt-get install build-essential libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev

# CentOS/RHEL
sudo yum install gcc mesa-libGL-devel mesa-libGLU-devel freeglut-devel

# Arch Linux
sudo pacman -S gcc mesa glu freeglut
```

### Minimum Requirements
- **OS**: Linux (Ubuntu 18.04+, CentOS 7+, or equivalent)
- **Compiler**: GCC 7.0+
- **Graphics**: OpenGL 3.0+ compatible
- **Memory**: 512MB RAM
- **Display**: 800x600 minimum resolution

## 🔧 Installation & Setup

### 1. Clone Repository
```bash
git clone https://github.com/HasanQarmash/realtime-rope-pulling-simulation.git
cd realtime-rope-pulling-simulation
```

### 2. Build Project
```bash
make clean
make all
```

This creates three executables:
- `rope_game` - Main game controller
- `player` - Player process (spawned automatically)
- `graphics` - Graphics visualization process

### 3. Configure Game Settings
Edit `config.txt` to customize game parameters:
```ini
energy_range 80 100          # Player energy min/max
decay_range 5 10             # Energy decay per second
fall_recover_range 5 10      # Recovery time after falling
win_threshold 5000           # Points needed to win round
max_game_time 50             # Maximum game duration (seconds)
max_score 4                  # Rounds needed to win game
consecutive_wins 3           # Consecutive wins to end game
```

## 🎮 How to Play

### Starting the Game
```bash
./rope_game config.txt
```

### Game Controls
- **ESC/Q**: Quit graphics window
- **Automatic**: Game runs automatically with AI players

### Game Flow
1. **Initialization**: 8 player processes spawn with random energy
2. **Location Assignment**: Players positioned based on energy levels
3. **Round Play**: Teams pull rope until win threshold reached
4. **Scoring**: Winner determined, scores updated
5. **Next Round**: Process repeats until end condition met

### Win Conditions
The game ends when:
- A team reaches the maximum score (`max_score`)
- A team achieves consecutive wins (`consecutive_wins`)
- Time limit exceeded (`max_game_time`)

## 📊 Technical Implementation

### Signal Handling
| Signal | Purpose | Usage |
|--------|---------|-------|
| `SIGUSR1` | Energy Request | Parent requests player energy |
| `SIGUSR2` | Location Assignment | Parent assigns rope position |
| `SIGRTMIN` | Ready State | Synchronize game start |
| `SIGRTMIN+1` | Start Pulling | Begin round |
| `SIGRTMIN+2` | Stop Pulling | End round |
| `SIGRTMIN+3` | Reset Energy | New round preparation |
| `SIGTERM` | Termination | Clean process shutdown |

### Data Structures
```c
// Player state information
typedef struct {
    int id, team, energy, location;
    int is_fallen, fall_time_left;
} PlayerData;

// Inter-process messages
typedef struct {
    int player_id, team, weighted_effort, location;
} EffortMessage;

// Graphics updates
typedef struct {
    int roundNumber, team1EffortSum, team2EffortSum;
    int team1Energies[4], team2Energies[4];
    int roundWinner;
} GraphicsMessage;
```

### Process Communication Flow
```
Parent Process:
1. Spawn 8 player children + 1 graphics child
2. Send location assignments via pipes
3. Signal game start/stop states
4. Collect effort data via pipes
5. Calculate scores and determine winners
6. Send real-time updates to graphics

Player Processes:
1. Respond to parent signals
2. Manage energy and falling states
3. Calculate weighted effort based on position
4. Send effort data via pipes

Graphics Process:
1. Receive game state via pipes
2. Render animated visualization
3. Display scores and statistics
4. Handle user input (quit)
```

## 🛠️ Development

### Project Structure
```
├── main.c          # Main game controller and orchestration
├── player.c        # Individual player process logic
├── graphics.c      # OpenGL visualization and rendering
├── config.c        # Configuration file parsing
├── pipe.c          # Inter-process communication utilities
├── constant.h      # Game constants and data structures
├── config.h        # Configuration structure definitions
├── pipe.h          # Pipe communication function declarations
├── Makefile        # Build system configuration
├── config.txt      # Game parameter configuration
└── README.md       # This documentation
```

### Building Individual Components
```bash
# Build only main game
make rope_game

# Build only graphics
make graphics

# Build only player process
make player

# Clean build artifacts
make clean
```

### Debugging
```bash
# Compile with debug symbols
gcc -g -Wall main.c config.c pipe.c -o rope_game

# Run with GDB
gdb ./rope_game
(gdb) run config.txt
```

## 🎯 Educational Value

This project demonstrates mastery of:

### Systems Programming Concepts
- **Process Management**: Fork, exec, wait system calls
- **Inter-Process Communication**: Pipes, signals, message passing
- **Signal Handling**: Real-time signals, signal masking
- **Resource Management**: File descriptors, memory management

### Real-Time Systems
- **Synchronization**: Process coordination and timing
- **Event-Driven Programming**: Signal-based state machines
- **Performance Optimization**: Efficient data structures and algorithms

### Graphics Programming
- **OpenGL**: 2D graphics rendering and animation
- **Event Handling**: User input and window management
- **Real-Time Visualization**: Dynamic data display

## 🔮 Future Enhancements

### Potential Improvements
- **Network Multiplayer**: TCP/UDP communication for distributed play
- **AI Strategies**: Smart player behavior algorithms
- **Advanced Graphics**: 3D rendering, particle effects, sound
- **Performance Metrics**: Detailed statistics and analytics
- **Game Recording**: Replay system and match analysis
- **Dynamic Difficulty**: Adaptive game balancing

### Extension Ideas
- **Tournament Mode**: Multi-team competitions
- **Custom Player Types**: Different character classes
- **Map Variations**: Different rope/terrain configurations
- **Spectator Mode**: Observer processes for tournaments

## 🐛 Troubleshooting

### Common Issues

**Graphics not displaying:**
```bash
# Check OpenGL support
glxinfo | grep OpenGL

# Install missing libraries
sudo apt-get install mesa-utils
```

**Compilation errors:**
```bash
# Ensure all dependencies installed
sudo apt-get install build-essential libgl1-mesa-dev freeglut3-dev
```

**Permission issues:**
```bash
# Make executables runnable
chmod +x rope_game player graphics
```

**Process communication failures:**
```bash
# Check system limits
ulimit -n  # File descriptor limit
ulimit -u  # Process limit
```

## 📄 License

This project is developed for educational purposes as part of the Real-Time Applications & Embedded Systems course at Birzeit University. 

**Repository**: https://github.com/HasanQarmash/realtime-rope-pulling-simulation

The implementation demonstrates advanced Linux systems programming concepts and serves as a comprehensive example of multi-process real-time applications. Feel free to use this code for learning purposes and academic projects.

## 🤝 Contributing

This project is open for educational contributions and improvements. To contribute:

1. Fork the repository from [GitHub](https://github.com/HasanQarmash/realtime-rope-pulling-simulation)
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request with detailed description

Feel free to open issues for bugs, feature requests, or questions about the implementation.

## 📬 Contact

**Developer**: Hasan Qarmash  
**Repository**: [realtime-rope-pulling-simulation](https://github.com/HasanQarmash/realtime-rope-pulling-simulation)  
**Course**: Real-Time Applications & Embedded Systems  
**Institution**: Birzeit University - Faculty of Engineering and Technology  
**Department**: Electrical & Computer Engineering  
**Semester**: 2nd Semester - 2024/2025

---

<div align="center">

**🎮 Ready to Pull the Rope? Let the Games Begin! 🎮**

![Game Demo](https://img.shields.io/badge/Status-Ready%20to%20Play-success?style=for-the-badge)

</div>
