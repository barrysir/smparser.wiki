The lyrics file format (.lrc) is what Stepmania uses to handle song lyrics. Better descriptions of the lyrics file format can be found elsewhere (wikipedia: [https://en.wikipedia.org/wiki/LRC_(file_format)](https://en.wikipedia.org/wiki/LRC_(file_format))). Here is the example .lrc file from the wikipedia page:

```
[00:12.00]Line 1 lyrics
[00:17.20]Line 2 lyrics
[00:21.10]Line 3 lyrics
...
[mm:ss.xx]last lyrics line
```

Links:
 * [parsing code, LyricLoader (this repository)](https://github.com/barrysir/smparser/blob/master/src/LyricsLoader.cpp)
 * [LyricDisplay (stepmania repository)](https://github.com/stepmania/stepmania/blob/master/src/LyricDisplay.cpp)

## Parsing features
Each lyric must go on a separate line. There is some extra code to strip the [BOM](https://en.wikipedia.org/wiki/Byte_order_mark) `\xef\xbb\xbf` from the beginning of a line. Whitespace is ignored before and after the `[]` part of the lyric. There must be at least one character within the `[]` or the line is ignored. Lines that don't fit the lyric format are currently ignored.
```
[00:06.00]lyrics
     [00:12.00]      lyrics
[] invalid lyric
ignored line because it doesn't fit the lyric format (though this may change in the future)
```

Comments are allowed, if the first two characters of the line are `//`. No whitespace or other characters can occur before the `//`.
```
// is a comment
   // does not work as a comment
```

Timestamps are parsed by the `HHMMSSToSeconds` function, more documentation on this can be found on the [.sm file format page](https://github.com/barrysir/smparser/wiki/.sm-file-format). Timestamps can be in any order (the list of lyrics is sorted).
```
[00:00:06.00]lyrics
[12:34.5678]lyrics
[5.42]lyrics
```

Stepmania supports color tags in 0xff7f3f form, using a `[COLOUR]` or `[COLOR]` tag. Colours persist across lyric lines. The default lyric colour is set by the theme.
```
[00:06.00]Default colour lyrics
[COLOUR] 0xff0000
[00:12.00]Red lyrics
[00:18.00]Also red lyrics
```

To have a lyric span multiple lines, use pipes `|`:
```
[00:12.00]First line|Second line
```

## Display features
Lyrics are displayed until the next lyric timestamp or the end of the song. To cancel a lyric at a certain timestamp, add a blank entry:
```
[00:12.00]Lyrics here
[00:18.00]
```