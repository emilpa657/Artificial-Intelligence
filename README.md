Project Overview
This project demonstrates the fundamental building blocks of Artificial Intelligence through a simple Reflex Agent and a simulated Environment. The goal is to showcase how an agent perceives its surroundings and makes decisions based on defined rules to achieve a balance (returning to the origin).
🧠 Core Concepts
* Agent Perception: The agent receives a "percept" from the environment (its current position).
* Action Selection: Based on the percept, the agent decides whether to move left or right.
* Environment Interaction: The environment updates the agent's state based on the chosen action.
🛠️ Implementation Details
The project is implemented in Python using object-oriented programming:
* Environment Class: Manages the agent's position and provides feedback.
* Agent Class: Contains the logic for decision-making.
* If position < 0: Move Right.
* If position > 0: Move Left.
* If at 0: Move Randomly.
* Simulation Loop: A 10-step iteration demonstrating the agent's movement and behavior in real-time.
🚀 How to Run
1.	Open the My_first_AIAgent.ipynb notebook in Jupyter Notebook or Google Colab.
2.	Run the cells sequentially to see the class definitions and the simulation output.
3.	Observe the printed output to track how the agent reacts to its position in the environment.
📈 Future Improvements
* Expand the environment to a 2D grid.
* Implement a "Goal-Based" agent that seeks a specific target coordinate.
* Add obstacles to the environment to test more complex pathfinding.
