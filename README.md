# Snail Jumper: Neuroevolution

Course project for **Computational Intelligence** at Amirkabir University of Technology.

The game is a small Pygame side-scroller ("Snail Jumper"): the player runs between two walls and has to switch sides to avoid snails and flies. The starter game came with the course; my part was the learning side. Instead of playing by hand, a population of agents controls the player, and each agent is driven by its own small neural network. The networks are not trained with backpropagation. They improve over generations through an evolutionary algorithm.

## What I implemented

- **Neural network (`nn.py`)**: a fully connected network written from scratch in NumPy, with layer sizes `[3, 30, 50, 40, 8]` and sigmoid activations.
- **Agent input (`player.py`)**: the position of the nearest obstacle relative to the player is turned into a short feature vector, and the network's output decides whether to change side.
- **Evolution (`evolution.py`)**:
  - Q-tournament selection (Q = 4) for choosing parents and survivors (μ + λ).
  - Crossover that mixes whole weight layers from two parents.
  - Mutation that re-samples one randomly chosen layer of each child.
- **Learning curve**: the best, worst and average fitness of every generation are saved to `plot.txt` and plotted with Matplotlib.

## Running it

```bash
pip install pygame numpy matplotlib
python game.py
```

From the start menu you can pick **Manual** mode to play yourself, or **Neuroevolution** mode to watch the population learn generation by generation.

## Files

| File | Purpose |
|------|---------|
| `game.py` | Game loop, menu, obstacles, generation handling |
| `player.py` | Player sprite and the agent's decision logic |
| `nn.py` | Feed-forward neural network |
| `evolution.py` | Selection, crossover and mutation |
| `variables.py` | Shared game settings |
