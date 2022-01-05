# This class converts json file to objects

### get_graph(self) -> GraphInterface:

This method reads the graph from a json file and builds objects from it

### get_pokemon(self) -> List[PokemonInterface]:

This method reads the Pokemon from the json file and builds objects from it


### add_agent(self, id: int) -> bool:

This method tells the server where to place the agents at first


### get_agents(self) -> List[AgentInterface]:
This method reads the agents from a json file and builds objects from it


### choose_next_edge(self, id: int, next_node: int) -> bool:
This method accepts the agent's id and tells the server where to change the agent's location




### move(self) -> None:
This method tells the server to move the agents




### is_running(self) -> bool:

This method tests whether it is possible to continue the game (i.e .: time is not over)



### stop_connection(self) -> None:
This method tells the server to stop the game




### log_in(self, id_str):

This method accepts your ID as a str to connect and upload your score to the web server



### stop(self) -> None:
This method tells the server to stop the game




### start(self) -> None:
This method starts the game


### time_to_end(self) -> float:
This method brings you the end time of the game




### gui_game_pokemon(self) -> None:
This method depicts the Pokemon game with the agents


### get_info(self) -> str:
This method returns the details of the game to you as a string


### sum_agents(self) -> int:

This method returns you the number of agents



### sum_pokemons(self) -> int:

This method returns the number of Pokemon to you



### sum_grade(self) -> int:
This method returns you the final score




### sum_moves(self) -> int:
This method returns the move number to you




### algo(self, graph, pokemon, agents):

This method changes the travel path of each agent according to the algorithm


### Start_mode(self, ) -> list[int]:
This method returns a list of vertex keys where the agents should be placed first



### sleep_time(self, agents) -> float:
This return method balances the move number

