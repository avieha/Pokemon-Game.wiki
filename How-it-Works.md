## How the game works?

at the beginning the program takes player's ID & Level number, then send it to the server and gets back the 'game board'.
then the program initializes the Arena with the game graph and pokemons, after that it adds agents according to the locations of the pokemons on the graph, and locate each agent as close as can to the biggest value pokemon.
when the game starts, by using the method 'moveAgents' which calcultes the best itinerary for each agent according to the current status of the pokemons on the graph, the program gives a 'move' order and sends all the agents to their next position.
at the and of the game, all of the agent's values are being summed together and represents the player's grade, which then being calculates with the 'moves' number that the server had to do, usually more than 10 'moves' per second will cause a grade reduction.
each agent have his own 'speed' which increases if he eats more pokemons. 

![image](https://user-images.githubusercontent.com/73400995/102715887-dba40880-42e0-11eb-85c9-a8224d572145.png)

_level 23: Agents are marked as red Ovals, Pokemons from the bigger node to the smaller one(by id) are marked as yellow, and Pokemons from the smaller to the bigger node as green. each agent 'carries' his current score above his head._

<img width="157" alt="scores" src="https://user-images.githubusercontent.com/73400995/102710498-6ffb7480-42bb-11eb-849f-1efe8cb017b6.png">

_Score table by levels_