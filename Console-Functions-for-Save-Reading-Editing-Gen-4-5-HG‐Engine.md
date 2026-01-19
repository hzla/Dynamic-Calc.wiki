## Example Console Usage

### Getting indexes for pokemon/moves

This is just for if you don't already know the move and pokemon indexes to use in the console functions

```js
// For pokemon remove all punctuation and spaces to use lower case

sav_pok_names.indexOf("luxray")
// returns 405
sav_pok_names.indexOf("tapukoko")
// returns 835

// for moves, use the in game name with all punctuation and spaces

sav_move_names.indexOf("X-Scissor")
// returns 404
```


### 1) Set species and first move of a Party Pokémon
```js
editPokemon("party:0", ({ setSpecies, setMove }) => {
  setSpecies(25);   // Pikachu (example)
  setMove(0, 85);   // Thunderbolt (example move ID)
});
```

### 2) Arbitrary Species Info Modifications

```js
// Directly set the species word for box slot 12
// (word index 0 corresponds to species in mon data block)
const meta = editPokemonWord("box:12", 0, 150); // Mewtwo (example)
console.log(meta.indices); // Inspect computed block offsets
```

### 3) Editing Pokemon Moves
```js
editPokemon("box:7", ({ setMove }) => {
  setMove(0, 15);   // Cut
  setMove(1, 53);   // Flamethrower
  setMove(2, 92);   // Surf
  setMove(3, 247);  // Shadow Claw
});
```

### 3) Duplicate Party Slot to another party slot

```js
// Clone party slot 1 into party slot 5
duplicatePokemonSlot("party:1", "party:5");

// Clone box slot 10 into box slot 200
duplicatePokemonSlot("box:10", "box:200");
```

### 4) inspect and script using computed indices

```js
editPokemon("party:2", ({ pkm, indices, setWord }) => {
  console.log(indices);        // { species, moves, nickname, met, ... }
  console.log(pkm.decryptedData);

  // Example: manually overwrite species + held item
  setWord(indices.species, 6); // Charizard (example)
  setWord(indices.item, 250);  // Choice Scarf (example)
});
```


