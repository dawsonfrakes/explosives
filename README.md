# Explosives

A barrel for Graybox that blows up, with its pieces, its fire and its sounds. Any gamemode and any map can use it, such as
[Playground](https://github.com/dawsonfrakes/playground) and [Garden](https://github.com/dawsonfrakes/garden).

| | |
|---|---|
| models | `barrel_explosive` and its pieces `barrel_gib_1` to `barrel_gib_6` |
| picture | `explosion_roll`, what the explosion is painted with |
| sounds | `explosion`, `clank` |

How it blows up is up to the gamemode. [Playground](https://github.com/dawsonfrakes/playground) has all of that in its files with `explosion` in their names.

## Using it

Ask for it in the `shared.jai` of a gamemode, or in the `server_map.jai` of a map:

    MOUNTS     :: string.["dawsonfrakes/explosives"];    // shared.jai
    MAP_MOUNTS :: string.["dawsonfrakes/explosives"];    // server_map.jai

Then `find_model("barrel_explosive")` finds it. So that whoever installs yours gets this as well, its `gbox.txt` gets the line

    needs dawsonfrakes/explosives 1

## Getting it

Whatever needs it brings it along. Alone, it comes with `install dawsonfrakes/explosives` in the console of the game. With git, in `%LOCALAPPDATA%\Gbox`, or in `~/.local/share/Gbox` on Linux:

    git clone https://github.com/dawsonfrakes/explosives mounts/dawsonfrakes/explosives

Only whoever starts a game needs these files. Those who join get everything from there. License: [MIT](LICENSE).
