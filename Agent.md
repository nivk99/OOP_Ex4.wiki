### This class describes the agents

###  ged_id(self) -> int:

:return: The agent's number


### get_value(self) -> float:

:return: As much as he caught Pokemon


### get_src(self) -> int:

:return: The source of the agent


### get_dest(self) -> int:

:return: Where the agent wants to go


### get_speed(self) -> float:

:return: Agent speed per second


### get_pos(self) -> GraphAlgoInterface:
 
:return:The agent's local location
 

### get_end_time(self) -> float:

:return: Returns when the agent finishes


### set_end_time(self, time: float) -> None:
:param time:
:return:Changes the end time


### get_list_nodes(self) -> list[int]:

:return: a list of vertex keys


###  set_list_nodes(self, nodes: list[int]) -> None:

Changes the list of vertex keys
:param nodes: a list of vertex keys
:return: void


### get_list_pokemon(self) -> list[PokemonInterface]:

:return: a list of Pokemon


### set_list_pokemon(self, poke: list[PokemonInterface]) -> None:

Changes the list of Pokemon
:param poke:list of Pokemon
:return:void


### next_node(self) -> int:

:return: The next vertex in the list


### add_pokemon(self, poke) -> None:
:param poke:Pokemon
:return: Adds to the list of Pokemon


