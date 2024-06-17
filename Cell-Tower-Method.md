# Cell Tower Method
Each player is put into a VC based on current location (which is sourced via the DGS Live API). Once a player's location has been found the bot will check for the closest poi, if this poi is the same as the previous check nothing happens, if it is different then the bot will move the player into the new VC.

It may not necessarily be the POI you are in but it is the closest 'cell tower'. Generally if you within a POI you will be in that call. When outside of a POI this will still function the same, keeping you within the closest POI VC. 

Though you may find yourself jumping VCs alot when: flying, rotating around POIs or sitting on a border between two 'cell towers'.

## Maps
The images below show the location of each 'cell tower', based on in-game POIs

**Broken Moon**\
![Broken Moon Towers](https://github.com/CatotronExists/Apex-Prox-Chat/assets/101963814/1d34cfc8-4abe-4814-8b78-e98269327157)\
**Kings Canyon**\
![Kings Canyon Towers](https://github.com/CatotronExists/Apex-Prox-Chat/assets/101963814/c712de17-74cb-4b72-a964-aa3f11dac2ff)\
**Olympus** _NOTE: Olympus will not work with proximity chat yet [Read More]()_\
![Olympus Towers](https://github.com/CatotronExists/Apex-Prox-Chat/assets/101963814/65d74122-779a-484b-8783-6dd72d331eac)\
**Storm Point**\
![Storm Point Towers](https://github.com/CatotronExists/Apex-Prox-Chat/assets/101963814/7473f7c8-92c3-471a-ab7d-bd796cbb1f90)\
**Worlds Edge**\
![Worlds Edge Towers](https://github.com/CatotronExists/Apex-Prox-Chat/assets/101963814/f11e2cb5-0f7c-44c5-8e12-1e760ec0575f)\
