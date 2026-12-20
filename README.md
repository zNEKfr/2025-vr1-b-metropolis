# Metropolis — a city-building simulation game in Java

Team project (5 students), Bachelor's in Computer Science, Université Paris Cité, 2024–2025.

**Metropolis** is a city-building and management game inspired by SimCity. You lay out zones, roads and buildings, house and employ citizens, balance the economy, and face random events, all on a tile-based map with a moving camera.

## Features

- **Building**: zones and buildings, roads, power lines, demolition, and building upgrades.
- **Citizens**: housing and jobs, population growth (driven by the prefecture), and satisfaction.
- **Economy**: budget, taxes, resources and economic tracking.
- **Networks**:
  - an electricity grid modelled as a graph;
  - a road network modelled as a graph;
  - public transport with linked bus stops.
- **City indicators**: pollution, crime, health, education, homelessness and popularity, shown in a statistics screen.
- **Events and disasters**: natural disasters, storms, heat waves, economic and energy crises, political events, and seasons.
- **Difficulty levels**: peaceful, normal and hard.
- **Save and load**.

## Technical highlights

- **Java with Swing/AWT** for rendering and the user interface.
- **MVC architecture**:
  - `model/` contains the simulation logic;
  - `view/` contains the panels, dialogs and rendering;
  - `controller/` handles the mouse, the keyboard and zone selection.
- **Design**: factory and manager classes (construction, demolition, events, population, resources), graph structures for the electricity and road networks, and a separate calculator class for each city indicator.
- **Workflow**: the project was built with an issue-driven workflow, with one feature branch per issue.

## Run

From the repository root:

```bash
cd src
javac -d bin $(find . -name "*.java")
cd bin
java main.java.view.Metropolis
```

## How to play

- Press **Play** and choose a difficulty.
- Use the left toolbar to place buildings, roads and zones.
- Right-click a building to upgrade it or view its information.
- Build a prefecture to bring new citizens.
- Keys: `d` saves the game, `l` loads it, and `u` shows the city statistics.

## Team

Kenz Bounzou, Zahra Ghanem, Thanus Nanthagopalan, Jonathan Pan, Anis Talbi. Original repository hosted on the university's GitLab.
