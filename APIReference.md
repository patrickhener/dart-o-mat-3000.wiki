# API Reference
This will describe how the scoreboard will actually score points.

## /throw
After setting up a game you can score via a GET request like so:

`http://127.0.0.1:5000/throw?num=18&mod=2&throw=0`

### Parameters
- num: This is the number on the dart board which was hit (1-20,25=bulls,50=double bulls)
- mod: This is the modifier which was hit (1=none,2=double,3=triple)
- throw: This is the throw count per player (0-2)

## /nextPlayer
After the player has thrown 3 darts there has to be one request like so:

`http://127.0.0.1:5000/nextPlayer`

This will trigger the scoreboard to switch to the next player in the game.
