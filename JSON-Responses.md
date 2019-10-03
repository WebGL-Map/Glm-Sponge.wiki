Raw unedited responses page.

Init Command.
```json
{
  "cmd": "init",
  "data": {
    "commandInterval": <long>,
    "serverName": <string>,
    "cacheLifetime": <long>,
    "states": [<blockstate_string>...],
    "biomes": [
      {
        "id": <string>,
        "name": <string>,
        "humidity": <double>,
        "temperature": <double>,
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