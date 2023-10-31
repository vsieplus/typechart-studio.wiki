# Overview of Typing Tempo Game Files

Songs and charts in Typing Tempo are loaded from subfolders under `res/songs/...`. The folder structure generally looks like this:

```
res/
|  images/
|  fonts/
|  songs/
|  | Song Group 1/
|  |  | Song 1/
|  |  |  | songinfo.json
|  |  |  | song.{ogg,mp3,flac,wav}
|  |  |  | song.{png,jpg}
|  |  |  | 01.type
|  |  |  | 05.type
|  |  |  | ...
|  |  | Song 2/
|  |  |  | ...
|  | Song Group 2/
|  |  | ...
|  ...
...
```
Above, `Song Group 1` and `Song Group 2` are considered to be separate 'packs' of songs. Each song should have its own sub-folder in a pack folder to be loaded in correctly. This table describes the important file types that are required:

| File | Description |
| ---- | ----------- |
| `songinfo.json` | `JSON` file containing metadata about the song |
| `song.{ogg,mp3,flac,wav}` | The audio file for the song, `.ogg` preferred. Tracks in official releases are normalized to -10 LUFS-I |
| `song.{png,jpg}` | The cover art for the song, best if 128x128px or 256x256px |
| `*.type` | A chart file containing note timings and placements (`JSON`) |

These files are automatically created and / or copied by Typechart Studio upon saving your work.

# Typechart Studio Overview 

This is a current summary of some capabilities and limitations of Typechart Studio.

**Features**
 - A complete workflow: create, save, and open chart files
 - Support for tempo changes, arbitrary time signatures, etc.
 - Intuitive note placement, editing functions: copy/cut/paste, undo/redo
 - Extra gimmicks: stops, skips

**Limitations**
 - Cannot simulate actual gameplay of charts
 - Some gimmicks are currently not rendered

**Future Development**
 - More editing functions like search/replace
 - Lua scripting for more extensive charting effects