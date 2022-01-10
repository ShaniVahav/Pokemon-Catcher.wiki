# Let's see some more info about the game!

## Main Functions.
### shortestPath(A,B):
Returns the shortest path from node A to node B using Dijkstra's Algorithm.  
(Dijkstra's Algorithm info: https://en.wikipedia.org/wiki/Dijkstra's_algorithm)

### initializeView() & display_update():
The first builds the graph, the agents and the Pokemons,
The second updates the view at any moment,  
such as the 'end of game timer', the location of the pokemons and agents, and changing the resolution if required.
  
## Class Diagram.
The code is formatted according to the VCM rules: the GUI is the **view**, the main is the **controller** and Algo is the **model**.  
  
![image](https://user-images.githubusercontent.com/92265738/148814408-c96a93c2-a38e-4ee8-a0b2-187514018fa3.png)

## The game has 16 cases [0-15], which differ in the graph, the number of agents and the number of pokemons.
**Here's a gif for the 11th case in the game, a pretty complex case.**
![20220110_222525](https://user-images.githubusercontent.com/92265738/148834509-00336591-d6bb-4a29-85e4-41bcbfe687cf.gif)

**But there are also a number of easy games such as case 0:**
![image](https://user-images.githubusercontent.com/92265738/148838096-7a7ed020-c89d-431c-a081-80b2b0eb7800.png)


