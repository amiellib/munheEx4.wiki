first we get a CSV file with the info of all packmans,fruits,boxes and ghosts.

then place the packman that we want to get the most points on that map, then the algorithm check how this packman need to move.

the algorithm that we use to solve the movment of the pack is the  Dijkstra algorithm

the algorithm check what is the shortest way from the packman to the fruit he wants to eat:

1)if there is no box on the way just move to eat the fruit

2)if we have a box on the way check 
if there a box on the way we dont "add" him.

if there no box in the way we add him to can be a way.

after that the algoritem look for the shortest path to a fruit and start moving to it, each update its check again if its still where the packman still need to move.
 