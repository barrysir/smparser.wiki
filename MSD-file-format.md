The MSD file format is the base format of the .sm, .ssc, .sma, .dwi, and .ksf file types. It consists of multiple colon `:`-separated tags, prefixed with `#` and suffixed with `;`. Stepmania's particular flavour of MSD also supports backslashed characters and comments.

## Basic format

The basic MSD format is simply:
```
#PARAM0:PARAM1:PARAM2:PARAM3;
#NEXTPARAM0:PARAM1:PARAM2:PARAM3;
```
Within the code, each tag is called a **value**, and the data inside are called **parameters**. 
 * Parameters can contain any non-`:` or `;` character, including newlines and `#`
 * No whitespace stripping is done within the parameter values
 * Any characters outside of a tag are ignored
 * Tags can be on the same line

Typically the first parameter holds a tag identifier (e.g. .sm tags), however the MSD format does not make this distinction.

Stepmania additionally attempts to parse malformed MSD tags. Tags missing an ending `;` will still parse correctly if the first non-whitespace character of the next line starts with `#`. For example:
```
// This will parse as [["BROKEN", "TAG"], ["next", "value"]]
#BROKEN:TAG
#next:value;
// This will parse as [["BROKEN", "TAG"], ["next", "value"]]
#BROKEN:TAG
   #next:value;
// This will parse as [["BROKEN", "TAG\nasdfasdf  #next", "value"]]
#BROKEN:TAG
asdfasdf  #next:value;
```

## Backslash escaping
Any character preceded by a backslash will be evaluated as its raw character value (`"\x" -> "x"` for any character `x`). (Backslashes themselves can be escaped with a double backslash, `\\`). Control characters such as `:`, `;`, `//` can be included in tags this way.

```
// Will parse as [["TEXT"]]
#\T\E\X\T;
// Will parse as [["has:colon", "has;semicolon"]]
#has\:colon:has\;semicolon;
// Will parse as [["back\slash"]]
#back\\slash;
// Will parse as [["TITLE", "PLANET // SHAPER"]]
#TITLE:PLANET \// SHAPER;
```

As of 7-27-2020, the only text sequences that need escaping are `\`, `:`, `;`, `//`. ([SmEscape source](https://github.com/barrysir/smparser/blob/master/src/RageUtil.cpp#L778))

## Comments
Comments are notated with two slashes `//`. When the parser detects a (non-backslashed) `//`, it will skip characters until the next newline character `\n`, and it will start parsing again at the newline. An esoteric side-effect of this is that if a comment is placed in a parameter, the newline character will be included in the parameter.

```
// Will parse as [["TAG", "VALUE"]]
#TAG:VALUE;   //#OTHERTAG:OTHERVALUE;
// Will parse as [["TAG", "VALUE   \nnext line"]]
#TAG:VALUE   //comment
next line;
// Will parse as [["TAG", "VALUE"], ["next line"]]
#TAG:VALUE   //comment
#next line;
```