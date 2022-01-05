# This is an algorithm class suitable for any Pokemon agent

### pokemon_location(self, p: PokemonInterface) -> (int, int, float):

This method finds the position  .:

If there is a dot on a particular line

The vertices of the line are A and B and the vertex you are testing is C

Then calculate the distance between A and B.

Then distance from A to C and distance from C to B.

If the connection of the two distances is equal to the total distance of the point on the line, otherwise it is not on the line

Epsilon should be kept for the number range at the end

:param p:Pokemon

:return:(src,dest,w)

### agent_location(self, a: AgentInterface, p: PokemonInterface) -> (int, int, float):

This method finds the agent's position according to the Pokemon .:

If there is a dot on a particular line

The vertices of the line are A and B and the vertex you are testing is C

Then calculate the distance between A and B.

Then distance from A to C and distance from C to B.

If the connection of the two distances is equal to the total distance of the point on the line, otherwise it is not on the line

Epsilon should be kept for the number range at the end

:param a:Agent

:param p:Pokemon

:return:(src,dest,w)

### algo(self) -> None:

Algorithm: Given a list of Pokemon and agents the algorithm finds for each Pokemon the best agent for it by a number of actions:

 1. Check the location of the Pokemon

2. Check the location and agent according to the Pokemon.

3. Check if the agent is close to the Pokemon - if so then the agent will take the Pokemon.

4. Checks if one of the agents is available and does nothing.

5. Check the shortest distance between agents and Pokemon - The shortest distance between agent and Pokemon will be best.

6. Once an algorithm finds the best agent for Pokemon it adds it to the list of Pokemon that is in each agent.

7. Finally it is sent to the tsp method which finds the agent the best way to switch between all the Pokemon.

 :return: void

### Start_mode(self) -> list[int]:

Given a list of Pokemon, a method returns a list of points where agents need to start the game.
It does this by finding the center of the points
return: list[Keys of vertices]

### centerPoint(self, lis: list[int]) -> int:

This function finds the center of points according to the given list

:param lis: list[Keys of vertices]

:return: list[Keys of vertices]

### Pokemon_priority(self) -> None:

 This method changes the list according to the highest value of the Pokemon

:return: void

### sleep_time(self) -> float:
This function balances the readings according to the agent's speed

### tsp(self, age: AgentInterface) -> None:

This method accepts an agent and changes the route of travel to the shortest trip

:param age:Agent

:return:void

### __help_tsp(self, arr: list, src: int) -> (list, int):

This method gets a list and finds the shortest way from the source to the points that are on the list

:param arr:List of vertices

:param src:Starting points

:return:List,sum