# AI-DSA — Drone Search & Rescue Simulation

<p align="center">
  <strong>A C++ based graphical simulation of an intelligent drone search and rescue system.</strong>
  <br />
  Explore data structures, graph algorithms, priority-based mission planning, and real-time simulation using SFML.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus" alt="C++" />
  <img src="https://img.shields.io/badge/Library-SFML-green?style=for-the-badge" alt="SFML" />
  <img src="https://img.shields.io/badge/Algorithm-Dijkstra-orange?style=for-the-badge" alt="Dijkstra" />
  <img src="https://img.shields.io/badge/Platform-Windows-lightgrey?style=for-the-badge&logo=windows" alt="Windows" />
</p>

---

## Overview

**AI-DSA** is a C++ graphical simulation project that demonstrates how data structures and algorithms can be applied to a drone-based search and rescue scenario.

The system simulates drone missions across different cities, allowing users to select locations, prioritize targets, calculate routes, monitor fuel consumption, and track mission progress through a graphical interface.

The project combines algorithmic problem-solving with object-oriented programming, SFML graphics, and weather simulation to create an interactive environment.

## Project Objectives

- Apply data structures and algorithms to a practical simulation.
- Implement graph-based route finding using Dijkstra's algorithm.
- Manage rescue missions according to target priorities.
- Track drone fuel consumption and operational status.
- Simulate drone movement and mission execution.
- Integrate weather conditions into the simulation.
- Generate mission analysis reports and execution history.
- Visualize the complete system using SFML.

## Key Features

| Feature | Description |
|---|---|
| Graph-Based Navigation | Find routes between locations using Dijkstra's algorithm. |
| Multiple Cities | Simulate missions across Karachi, Lahore, Islamabad, Peshawar, and Quetta. |
| Priority-Based Missions | Organize targets according to their assigned priority. |
| Drone Simulation | Visualize drone movement and mission execution. |
| Fuel Management | Track fuel consumption and operational status. |
| Weather Simulation | Display simulated temperature and wind conditions. |
| Mission History | Maintain records of completed missions. |
| Analysis Reports | Generate reports containing mission statistics and fuel information. |
| Graphical Interface | Display maps, targets, routes, and mission information through SFML. |

## Technology Stack

| Technology | Purpose |
|---|---|
| C++ | Core application logic and object-oriented programming |
| SFML | Graphics, window management, and visualization |
| Dijkstra's Algorithm | Shortest-path calculation |
| Priority Queue | Priority-based mission management |
| Linked List | Drone mission history |
| Vector | Storage and management of cities, bases, and mission records |
| Weather Simulation | Simulated environmental conditions |
| Git & GitHub | Version control and project hosting |

## Data Structures and Algorithms

The project demonstrates several important DSA concepts:

| Concept | Application |
|---|---|
| Graphs | Represent cities, bases, and connections between locations. |
| Dijkstra's Algorithm | Calculate routes based on connection costs. |
| Priority Queue | Select higher-priority targets for mission execution. |
| Linked List | Store drone mission history. |
| Vectors | Manage collections of cities, bases, and mission records. |
| Structures and Classes | Organize drone, target, weather, and report data. |

## System Workflow

The simulation follows this general workflow:

```text
       Start Application
              |
              v
        Select City
              |
              v
      Select Target Bases
              |
              v
     Confirm Target Priorities
              |
              v
       Plan Drone Route
              |
              v
       Execute Missions
              |
       /      |       \
      v       v        v
   Monitor   Track    Update
    Fuel     Status   Position
       \      |       /
              |
              v
       Complete Mission
              |
              v
      Generate Analysis
              |
              v
        View Mission Log
```

## Project Structure

```text
AI-DSA/
│
├── main.cpp
│
├── header files/
│   ├── analysisReport.h
│   ├── drone s & r.h
│   ├── targetLocations.h
│   └── weatherAPI.h
│
├── implementation file/
│   ├── TargetLocations.cpp
│   ├── analysisReport.cpp
│   ├── drone S & R.cpp
│   └── weatherAPI.cpp
│
├── Documentation/
│   ├── Flow of Program.docx
│   └── implementation-steps.txt
│
├── SFML Compilation Command.txt
└── README.md
```

## Core Modules

### 1. Target Locations and Navigation

- Maintains predefined cities and their target locations.
- Stores location coordinates and target priorities.
- Represents connections between bases using graph structures.
- Implements Dijkstra's algorithm for route calculation.

### 2. Drone State and Fuel Management

- Tracks the drone's current position and fuel level.
- Calculates fuel requirements for missions.
- Considers wind conditions and mission alerts in fuel calculations.
- Maintains mission history using a linked list.
- Monitors whether the drone is operational, low on fuel, or out of fuel.

### 3. Weather Simulation

- Generates simulated temperature and wind-speed values.
- Updates weather information periodically.
- Displays environmental conditions in the graphical interface.
- Provides weather alerts based on simulated conditions.

### 4. Mission Analysis and Reporting

- Records assigned, completed, and failed missions.
- Tracks mission execution order.
- Maintains fuel consumption statistics.
- Generates mission reports containing execution details.

### 5. Graphical Simulation

- Displays a grid-based environment.
- Visualizes the drone, home base, and target locations.
- Shows planned routes and mission progress.
- Provides graphical screens for city selection, mission execution, completion, and mission logs.

## Requirements

To compile and run the project, the following are required:

- C++ compiler with C++17 support
- SFML graphics library
- SFML window library
- SFML system library
- Git
- Windows development environment

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Moosa0320/AI-DSA.git
```

### 2. Navigate to the Project

```bash
cd AI-DSA
```

### 3. Install SFML

Install SFML and configure its include and library paths for your C++ compiler.

The project uses SFML Graphics, Window, and System modules.

### 4. Compile the Project

The repository includes a compilation command in `SFML Compilation Command.txt`.

Example:

```bash
g++ main.cpp "implementation file/TargetLocations.cpp" "implementation file/analysisReport.cpp" "implementation file/drone S & R.cpp" "implementation file/weatherAPI.cpp" -I "header files" -o app -lsfml-graphics -lsfml-window -lsfml-system
```

Make sure SFML is correctly installed and accessible to your compiler.

### 5. Run the Application

```bash
./app
```

On Windows:

```bash
app.exe
```

## Cities Available

The simulation includes predefined locations in the following cities:

- Karachi
- Lahore
- Islamabad
- Peshawar
- Quetta

Each city contains multiple target locations with assigned priorities and connections to a home base.

## Project Documentation

Additional project documentation is available in the `Documentation` directory:

- **Flow of Program:** Describes the overall program workflow.
- **Implementation Steps:** Reserved for implementation-related notes.

## Project Purpose

This project demonstrates the practical application of Data Structures and Algorithms through an interactive C++ simulation.

It focuses on combining graph algorithms, priority queues, linked lists, object-oriented programming, and graphical visualization into a single system.

---

<p align="center">
  <strong>AI-DSA — Intelligent Navigation Through Data Structures and Algorithms.</strong>
  <br />
  <sub>Built with C++ and SFML.</sub>
</p>
