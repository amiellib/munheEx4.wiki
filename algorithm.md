First we get a CSV file with the info of all packmans ,fruits ,boxes and ghosts.

Then place the packman that we want to get the most points on that map, then the algorithm checks how this packman need to move.

The algorithm that we use to solve the movement of the packman is the Dijkstra algorithm

The algorithm checks what is the shortest way from the packman to the fruit he wants to eat:

1)if there is no box on the way just move to eat the fruit

2)if we have a box on the way we check for a path with corners of the boxes that are on the way(or other if they are Also blocked) to the fruit.

3)move  the packman on the angle he need to move
