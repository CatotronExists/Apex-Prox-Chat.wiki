# How Proximity Chat works
Proximity chat is quite simple, it is made of 3 parts that all work together to imitate proximity chat.
- A Discord Bot
- API Caller
- & API Decoder
The program uses a 'cell tower' method to put players into the closest POI. [Read more about it here](https://github.com/CatotronExists/Apex-Prox-Chat/wiki/Cell-Tower-Method)

## Discord Bot
The Discord bot takes the output from the API Decoder and moves players accordingly.
For example if a player moves POI from 'Mounment' to 'Fragment' this player will be moved to the new VC.
This bot also gets players to link their discord account to their in-game name, so it knows who to move to new VCs.
`/start_session` Makes the bot create Voice Channels that players are moved between and deletes them after `/end_session` is run, each VC is named after a POI plus two additional VCs for 'Lobby' & 'Dead'

## API Caller
Every 7 or so seconds the DGS Live API is called, the resulting output is passed onto the API Decoder.
If no session is running the API won't be called and any errors are also printed into the terminal.

## API Decoder
The API data is passed into the decoder to locate players, check if they are still alive and identify the closest POI.
If the closest POI is the same as the one they are already in, then nothing happens (unless they were killed). Otherwise they are moved to the new VC.
If a player is dead they are moved to the corresponding 'dead' VC, if the game is detected as finished all players are moved into the 'lobby' VC
