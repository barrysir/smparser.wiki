This is the note data format used in .sm and .ssc files.

Links:
 * [`LoadFromSMNoteDataStringWithPlayer` in `NoteDataUtil.cpp`](https://github.com/barrysir/smparser/blob/master/src/NoteDataUtil.cpp#L58)
 * [`LoadFromSMNoteDataString` in `NoteDataUtil.cpp`](https://github.com/barrysir/smparser/blob/master/src/NoteDataUtil.cpp#L271)

## Basic format

```
1001
0000
M00M
0000
,
4000
0200
0302
3003
;
```

Note data is organized into "measures", a measure being several lines of text, separated by commas. Each line contains note data for every column of the chart, with each note represented by 1 character (and possibly tag information).

Each measure covers 4 beats*, with every line representing an equal portion of that. For example, if a measure has 32 lines, then each line is 1/32nd of a measure, or 1/8th of a beat (32nd notes). The only valid subdivisions for a line are 4th, 8th, 12th, 16th, 24th, 32nd, 48th, 64th, and 192nd, however Stepmania will handle measures of any number of lines by rounding to the nearest 192nd. The first line of the measure is the beginning of the first beat.

 * Measures are separated by a line containing `,`. Lines are separated by `\n`.
 * Lines are stripped of whitespace `\r\n\t(space)`.
 * Empty lines are ignored.
 * Empty measures (`,\n,`) are still counted as measures. However `,,` is ignored.
 * If there are more notes than columns, the extra notes are ignored.
 * If there are less notes than columns, the columns without a corresponding note will be left empty.

\* - This could change with the introduction of time signatures, however as of August 19, 2020 Stepmania hasn't finished implementing these.

## Note types

The character representing the note determines its type. 

 * `0` - no note
 * `1` - tap note
 * `2` - hold start
 * `3` - hold/roll end
 * `4` - roll start
 * `M` - mine
 * `L` - lift
 * `F` - fake
 * `K` - auto-keysound note (unknown function)
 * invalid - no note

### Hold note edge cases

 * hold start with no end: ignored
 * hold end with no start: ignored
 * note between hold start and hold end: note is placed, hold is not
 * hold start between hold start and hold end: the intersecting hold start takes precedence

## Keysound tags

An integer in square brackets may come after the note, defining the keysound file to play when the note is hit. The integer is used to index into the `#KEYSOUNDS:` tag, which contains a list of audio filepaths.

The exact tag syntax is `[%d]`, where `%d` is interpreted by `sscanf`. After parsing the integer, the parser skips to the next `]` character. The tag has no effect if an integer could not be parsed. Only one tag can occur for each note.

```
01[0]00
0001[1]
1000
0010
```

## Multiple players

For routine/co-op charts, multiple sets of note data are stored, separated by a line containing `&`.
* Note data is given in the order (player 1), (player 2). Currently Stepmania only supports a maximum of 2 players. 
* If there are more sets of note data than expected, only the first `NUM_PlayerNumber` sets are parsed.
* If there are less sets of note data than expected, then some players will have no note data.

```
0204  // player 1 data
0010
M000
0303
,
0100
0000
1000
0001
// ... more note data
&     
1000  // player 2 data
0000
0000
0000
,
0010
1000
0100
0001
// ... more note data
;
```

## Commented feature code

Some features are present in the parsing code but commented out. Possibly will be added in the future?

### Attack note type / tag

Note type: `A` \
Note tag: `{(modifiers):(duration)}`. duration is a float, modifiers is a string (max 255 chars). 

### Item note type / tag(?)

Note type: `I` \
Note tag: `<(function)>`. Points to a LUA function?, e.g. "potion".

### Minefield note type

Note type: `N` \
Specifies a new hold type related to mines, I think.
