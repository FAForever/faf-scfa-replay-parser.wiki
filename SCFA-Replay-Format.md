## Basics:

- Replay is stored in little endian.

### Replay can contain values:
- strings (mostly in UTF8)
- integers
- unsigned integers
- short
- float
- bool
- null values
- Dictionaries
  - LUA - way to determine how data should we parse

### Constants for LUA:
- float - 0 
- string = 1
- null = 2
- bool = 3
- dictionary = 4
- end = 5


### How to parse LUA:
- read 1 byte and determine which type will be next
- parse value


### Dictionary is key value storage:
- key - type LUA
- value - type LUA

### Dictionary Parsing:
- read one byte to determine if we're at the end
- if type is not end, parse it as LUA and store it like key
- parse value as LUA and store it as key

Note: never seen dictionary to be as key.

## Replay Format

Replay is divided into two parts header and body.

### Header has information about:
- game version
- replay version
- map name
- mods
- scenario
- players
- was cheats enabled
- number of armies
- armies
- random game seed

### Body has information about what's going on in game. It contains stream of small commands. Each command has structure:
- type
- length
- data


Known problems:
  1. strings are usually in UTF-8, but it's not true, old replays might have different encodings.