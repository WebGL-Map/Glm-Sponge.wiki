Raw unedited responses page.

Init Command.
```javascript
{
  "cmd": "init",
  "data": {
    "commandInterval": 1000, // <long> time in milliseconds before this command should be allowed to be run again.
    "serverName": "test server", // <string> the name of the server to send to the web map.
    "cacheLifetime": 6000, // <long> the amount of time in milliseconds which a chunk can live in the cache. (1 second = 1000 milliseconds)
    "states": ["minecraft:redstone_wire[east=up,north=up,power=13,south=up,west=side]"], // <string[]> the list of states for the game.
    "biomes": [
      {
        "id": "minecraft:swampland", // <string> the unique identifier of this biome.
        "name": "Swampland", // <string> the human-readable name of this biome.
        "humidity": 0.8999999761581421, // <double> the humidity of this biome.
        "temperature": 0.800000011920929, // <double> the temperature of this biome.
      }...
    ]
  }
}
```
```json
{
  "error": "Internal error"
}
```