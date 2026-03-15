# Micelial Spread

A bio-inspired simulation algorithm that models the growth of fungal mycelium across a 2D substrate, taking into account surrounding environmental factors such as nutrient distribution and tree connections.

## Table of Contents

- [Description](#description)
- [How it Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Visualization](#visualization)

## Description

**Micelial Spread** simulates how fungal mycelium (the root-like network of a fungus) grows and spreads through a substrate in search of nutrients and trees. The algorithm is bio-inspired, meaning its behavior is based on real biological rules:

- The mycelium starts from a single point at the center of the grid.
- It grows outward, seeking nutrients and trees.
- Each cell consumes energy to grow; it gains energy by consuming nutrients or reaching a tree.
- The simulation ends when all trees in the environment have been connected by the mycelial network, or when the maximum number of cycles is reached.

This kind of simulation is useful to study network formation, resource optimization, and emergent behavior in biological systems.

## How it Works

The simulation is composed of four main classes:

### `Sustrato` (Substrate)
Represents the 2D environment as a grid. It holds three maps:
- **Nutrient map** – cells containing nutrients that the mycelium can consume.
- **Mycelium map** – tracks which cells are occupied by mycelium.
- **Tree map** – tracks the position of trees.

Nutrients can be distributed in three modes:
| Mode | Description |
|------|-------------|
| `uniforme` | Nutrients scattered randomly and uniformly across the grid |
| `grupos` | Nutrients clustered in random groups (default) |
| `bordes` | Nutrients concentrated along the edges of the grid |

### `Micelio` (Mycelium)
Each cell of the growing mycelium is represented as a `Micelio` instance. On each simulation cycle:
1. It checks all 8 neighboring directions (including diagonals).
2. It prefers the direction with the most distance from the center (outward growth).
3. It grows into an adjacent empty cell, prioritizing cells with nutrients or trees.
4. It gains energy when consuming nutrients (`+energia_nutrientes`) or reaching a tree (`+energia_arbol`).
5. Without nutrients nearby, it may still grow with a 50% probability, but loses 1 energy.
6. A mycelium cell stops growing when its energy reaches 0.

### `Arbol` (Tree)
Trees are static elements placed randomly on the grid. When mycelium reaches a tree, it gains a configurable amount of energy. The simulation ends successfully when all trees are connected.

### `ControlPrueba` (Simulation Controller)
Orchestrates the simulation: initializes the substrate and entities, runs the growth cycles, and manages the real-time visualization.

## Prerequisites

- Python 3.7 or higher
- [matplotlib](https://matplotlib.org/)

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/korpi-zip/Micelial_Spread.git
   cd Micelial_Spread
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the simulation with:

```bash
python app.py
```

A window will open showing the simulation in real time. The simulation will:
- Run for a maximum of **100 cycles**.
- Stop early and print a message if **all trees are connected** before the cycle limit.
- Close cleanly if you **close the visualization window**.

## Configuration

The simulation parameters are defined at the bottom of `app.py`. You can modify them to explore different scenarios:

```python
control = ControlPrueba(
    ancho=100,                    # Grid width (number of columns)
    alto=100,                     # Grid height (number of rows)
    num_arboles=10,               # Number of trees to place randomly
    prob_nutrientes=0.1,          # Nutrient density (0.0 to 1.0)
    energia_nutrientes=1,         # Energy gained per nutrient consumed
    energia_arbol=5,              # Energy gained per tree reached
    tipo_distribucion='bordes'    # Nutrient distribution: 'uniforme', 'grupos', or 'bordes'
)
for _ in range(100):              # Maximum number of simulation cycles
    control.simular_ciclo()
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `ancho` | `100` | Width of the simulation grid |
| `alto` | `100` | Height of the simulation grid |
| `num_arboles` | `10` | Number of trees placed on the grid |
| `prob_nutrientes` | `0.1` | Probability / density of nutrients |
| `energia_nutrientes` | `1` | Energy a mycelium cell gains per nutrient consumed |
| `energia_arbol` | `5` | Energy a mycelium cell gains upon reaching a tree |
| `tipo_distribucion` | `'bordes'` | How nutrients are distributed across the grid |

## Visualization

The simulation renders in a live matplotlib window with the following legend:

| Symbol | Color | Meaning |
|--------|-------|---------|
| ■ Square | Blue | Nutrient cell |
| ● Circle | White (black outline) | Mycelium cell |
| ▲ Triangle | Green | Tree |

The top-left corner of the visualization displays the current **cycle number** and the **total accumulated energy** of the mycelial network.
