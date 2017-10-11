## Implement a new game
Currently, only normal form games are supported. Therefore, the game distinction is done by different game parameters, while the game logic remains the same. To create a new one you have to create a new entry in the _GameType_ enum.

## Implement a new dynamic
A new dynamic can be implemented in two steps.
* Create a new class that extends the abstract class _Dynamic_
* Create a new entry in the _DynamicType_ enum

### Subclass
Every dynamic subclass has to implement the function 
`public boolean getNewStrategy(Agent agent, Simulation simulation)`. This function is called once for all agents in every round. The function should return the new strategy of the agent for the next round (true-cooperate false-defect)

### Enum

In the constructor, the associated class have to be specified. Further, every dynamic need a unique id. The shortcut and the description are displayed to the user.
