## Parameters
The size is the size of the board squared and increasing the difficulty will increase the number of bombs on the board.
```
java -jar ScuffedMS.jar [size] [difficulty]
```
## Default options
By default in the game there are 3 different sizes
* Small: 9
* Medium: 16
* Large: 25

And 3 different difficulties
* Easy: 2
* Normal: 3
* Hard: 4

## Number of bombs
Algorithm for number of bombs (n)
```
n = (size*size) * difficulty / 20
```
