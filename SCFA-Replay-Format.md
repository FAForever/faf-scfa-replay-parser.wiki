## Basics:

- Replay is stored in little endian.

### Replay can contain values of the following types:
- strings (c-style null terminated)
- integers (32-bit signed/unsigned)
- short (16-bit signed/unsigned)
- float (32-bit)
- bool (8-bit)
- Lua object

### How to parse Lua objects:
Each Lua object is marked with a 1 byte identifier indicating which type it is. The type can be one of the following:
```
number = 0 
string = 1
nil = 2
bool = 3
table = 4
end = 5
```
Here's how to parse each type:
```
number => read 4 bytes as a float
string => read c-style null terminated string
nil => read 1 byte
bool => read 1 byte. 1 is true everything else is false
table =>
        read a lua object as a key. 
            If the type is `end` then stop
            If type is `table` raise an error
        read a lua object (a value)
    repeat
end => Should only appear to signal the end of a table
```

## Replay Format

Replay is divided into two parts header and body.

### Header

Header has information about:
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

### Body 
Body has information about what's going on in game. It contains stream of small commands. Each command has structure:
- type
- length
- data


Known problems:
  1. Strings are stored as c-style strings in the OS's native encoding. This means that string encoding cannot be known and will change depending on what the user's OS is set to use. The current solution to this is for the parser not to decode strings, meaning that user's of the parser will have to decode them on their own or use the raw bytes.