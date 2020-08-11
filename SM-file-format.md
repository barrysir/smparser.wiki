The SM file format (extension `.sm`) is one of Stepmania's own file formats for storing simfile data. Officially, SM files have been superceded by the SSC format, however SM files are still commonly used (as of 7-27-2020).

Links:
 * [Stepmania documentation on the file format](https://github.com/stepmania/stepmania/wiki/sm)

## Basic format
SM files are a specialization of the [MSD file format](https://github.com/barrysir/smparser/wiki/MSD-file-format). The file format essentially looks like this, but with character backslashing and comments (see the wiki page for details).
```
#TAGNAME:DATA1;       // comments
#TAGNAME:DATA1:DATA2;
#TAGNAME:BACK\:SLASH;
```
The first parameter of each value is treated as the tag name, while the remaining parameters are used to hold tag data based on the tag name. **Tag names are case-insensitive**. Most tags will only use one data parameter (and ignore the others), while some (like the #NOTES tag) will use several. This means that unexpected colons can end a tag value prematurely: for example, `#TITLE:GLORY:ROAD;` -> title = GLORY.

A SM file consists of many header tags, specifying song information such as title and artist, as well as several #NOTES tags, one for each chart in the file. The tags can appear in any order, however traditionally the header tags are written at the beginning of the file, followed by each #NOTES tag in turn.

Each tag is parsed in sequence. If there are multiple tags with the same tag name, the last tag's value overwrites the previous values.

<!-- The various tags in a SM file can be grouped into **header tags** and **chart tags**. Header tags define general song information, such as title and artist. Chart tags define information specific to each chart, such as game mode, stepartist, and note data. The SM file format has only one chart tag, **the `#NOTES` tag**, which stores all the information for one chart. (This is in contrast to the SSC file format, which splits information across multiple chart tags.) The tags can appear in any order, however traditionally the header tags are written at the beginning of the file, with each `#NOTES` tag following afterwards. -->

```
#TITLE:VerTex²;
#SUBTITLE:;
#ARTIST:ZiGZaG;
#TITLETRANSLIT:;
#SUBTITLETRANSLIT:;
#ARTISTTRANSLIT:;
#CREDIT:;
// (... several other tags)
//---------------dance-single - K. Ward----------------
#NOTES:
     dance-single:
     K. Ward:
     Easy:
     5:
     0.375,0.608,0.278,0.122,0.009:
0000
0000
0000
0000
,
// (... more note data and #NOTES tags)
```

## Supported tags

Here is a listing of every tag known to be supported by Stepmania's parser. A brief description of the tag's use case and data structure is given, as well as whether they are currently loaded/saved by Stepmania. Each tag will be described in more detail in a later section.

(todo: find deprecated tags too)

| Tag name | Type | Load | Save | Description |
|-|-|-|-|-|
| TITLE | string | ✔️ | ✔️ | Song title |
| SUBTITLE | string | ✔️ | ✔️ | Song subtitle |
| ARTIST | string | ✔️ | ✔️ | Song artist |
| TITLETRANSLIT | string | ✔️ | ✔️ | Transliterated song title |
| SUBTITLETRANSLIT | string | ✔️ | ✔️ | Transliterated subtitle |
| ARTISTTRANSLIT | string | ✔️ | ✔️ | Transliterated song artist |
| GENRE | string | ✔️ | ✔️ | Song genre |
| CREDIT | string | ✔️ | ✔️ | Simfile's origin (author or pack/mix) |
| BANNER | filepath | ✔️ | ✔️ | Path to banner image |
| BACKGROUND | filepath | ✔️ | ✔️ | Path to background image |
| LYRICSPATH | filepath | ✔️ | ✔️ | Path to lyrics (`.lrc`) file |
| CDTITLE | filepath | ✔️ | ✔️ | Path to CD title image |
| MUSIC | filepath | ✔️ | ✔️ | Path to audio file |
| OFFSET | float | ✔️ | ✔️ | Time that note data starts at, in seconds |
| SAMPLESTART | time | ✔️ | ✔️ | Song sample start time |
| SAMPLELENGTH | time | ✔️ | ✔️ | Song sample length |
| LASTBEATHINT | float | ❌ | ✔️ | (see tag details) |
| SELECTABLE | string (enum) | ✔️ | ✔️ | Option for how the song is selectable on the music wheel |
| DISPLAYBPM | "*" or int:int | ✔️ | ✔️ | BPMs to display on song select |
| BPMS | ,=[row,float] | ✔️ | ✔️ | BPM changes in the chart |
| STOPS | ,=[row,float] | ✔️ | ✔️ | Stops in the chart |
| FREEZES | ,=[row,float] | ✔️ | ❌ | alias for STOPS |
| DELAYS | ,=[row,float] | ✔️ | ❌ | Delays in the chart |
| TIMESIGNATURES | ,=[row,int,int] | ✔️ | ❌ | Time signatures in the chart |
| TICKCOUNTS | ,=[row,int] | ✔️ | ❌ | Tick counts in the chart |
| INSTRUMENTTRACK | ,=[track,filepath] | ✔️ | ❌ | Instruments for keysounds? |
| ANIMATIONS | bgchanges | ✔️ | ❌ | alias for BGCHANGES |
| BGCHANGES%d<sup>1</sup> | bgchanges | ✔️ | ✔️ | (see tag details) |
| FGCHANGES | bgchanges? | ✔️ | ✔️ | (see tag details) |
| KEYSOUNDS | ,[filepath...] | ✔️ | ✔️ | Keysound files |
| ATTACKS | :[attacks...] | ✔️ | ✔️ | Attacks in the chart |
| NOTES<sup>2</sup> | notes | ✔️ | ✔️ | Chart metadata and note data for one chart |

<sup>1</sup> - `BGCHANGES` can be suffixed with a number to identify the background layer of the changes (parsed as `sscanf("BGCHANGES%d")`). Currently there are only two background layers, and thus only two `BGCHANGES` tags, `BGCHANGES` and `BGCHANGES2`. \
<sup>2</sup> - Stepmania supports both `NOTES` and `NOTES2` as valid tag names for note data (it's unknown why this is the case). When saving SM files only `NOTES` is used.

## Common data types
Some common parsing tasks shared between the tags are described here.

#### string
Strings are taken directly from the data parameter. No whitespace stripping or preprocessing is performed.

#### filepath
Filepaths are the same as strings.

#### float
Floats are parsed using the [StringToFloat](https://github.com/barrysir/smparser/blob/master/src/RageUtil.cpp#L1886) function in RageUtil. First the string is trimmed, removing all `\r\n\t ` characters surrounding the string, then the result is passed into `std::stof`. `std::stof` has a couple of notable behaviours:
 * `std::stof` will stop parsing at the first invalid character, e.g. `0.025.000` will parse as `0.025` (this actually occurs in some simfiles).
 * (esoteric) `std::stof` supports forms other than decimal, such as float hexadecimal form `0x1.3bp3`, "INF", "NAN", and maybe others.

#### int 
ints are parsed using `std::stoi`.
 * `std::stoi` will stop parsing at the first invalid character.
 * (esoteric) `std::stoi` supports parsing in octal or hexadecimal, and possibly other formats.

#### time
In almost every case, times are parsed as a float. Strictly speaking however, times are a string in `hours:minutes:seconds` format. They are parsed by the [HHMMSSToSeconds](https://github.com/barrysir/smparser/blob/master/src/RageUtil.cpp#L271) function in RageUtil, which takes a time string and parses it into an equivalent number of seconds.
 * hours - int (parsed with `std::stoi`)
 * minutes - int (parsed with `std::stoi`)
 * seconds - float (parsed with `StringToFloat`)
 * If less than three fields are present, 0 is used for the missing values.
 * If more than three fields are present, only the first three values are used.
 * The equivalent number of seconds is calculated with the formula `hours * 3600 + minutes * 60 + seconds`.
 * (Note that a single float (e.g. `13.8`) is a valid time and will be parsed as its value in seconds.)

The `:`-separated form of a time string is expected to be extremely esoteric if used at all, as the `:` characters in the time string would have to be backslashed to not be parsed as MSD parameters. (Writing `#SAMPLELENGTH:3:04;` versus `#SAMPLELENGTH:3\:04;`)

#### row
Rows are floats that can be prefixed/(suffixed?) with `r` or `R`. The extra `r` syntax is not used in the SM file format, so they are effectively floats. Rows are parsed by the [RowToBeat](https://github.com/barrysir/smparser/blob/master/src/NotesLoaderSM.cpp#L271) function in NotesLoaderSM.

The `r` or `R` feature seems to be a holdover from the SMA file format, which supports a `#ROWSPERBEAT` tag. If any `r` or `R` characters are detected, the parsed float is divided by a `rowsPerBeat` parameter, which is set to the value of the `#ROWSPERBEAT` tag. In the SM parsers, this value is never specified in the function arguments to RowToBeat and assumes the default value of -1.

## Header tags

#### \#TITLE
Sets the song title. The first parameter is directly used as the song title -- no whitespace stripping or preprocessing is done. (Note that this means parsing stops at the first unescaped colon, and colons have to be escaped to include them in the title.)

#### \#SUBTITLE
Sets the song subtitle. Parsed in the same manner as #TITLE.

#### \#ARTIST
Sets the song artist. Parsed in the same manner as #TITLE.

#### \#TITLETRANSLIT
Sets the transliterated form of the song title. Parsed in the same manner as #TITLE.

#### \#SUBTITLETRANSLIT
Sets the transliterated form of the song subtitle. Parsed in the same manner as #TITLE.

#### \#ARTISTTRANSLIT
Sets the transliterated form of the song artist. Parsed in the same manner as #TITLE.

#### \#GENRE
Sets the song's genre. Parsed in the same manner as #TITLE.

#### \#CREDIT
Sets the song's credit (don't know what this is). Parsed in the same manner as #TITLE.

#### \#BANNER
Set the filepath to the banner image. Parsed in the same manner as #TITLE.

#### \#BACKGROUND
Set the filepath to the background image. Parsed in the same manner as #TITLE.

#### \#LYRICSPATH
Set the filepath to the lyrics file. Parsed in the same manner as #TITLE.

#### \#CDTITLE
Set the filepath to the CD title image. Parsed in the same manner as #TITLE.

#### \#MUSIC
Set the filepath to the audio file. Parsed in the same manner as #TITLE.

#### \#OFFSET
Set the time at which the first beat of each chart starts, in seconds. Parsed as a float.

#### \#SAMPLESTART
Sets the starting time of the preview music in the song select screen, in seconds. Parsed as a time.

#### \#SAMPLELENGTH
Sets the length of the preview music in the song select screen, in seconds. Parsed as a time.

#### \#SELECTABLE
Specifies the rule to use for when this song is selectable on the music wheel. Only "YES" and "NO" are officially supported, however other values are supported for backwards compatibility.

 * `YES`: SHOW_ALWAYS
 * `NO`: SHOW_NEVER
 * `ROULETTE`: SHOW_ALWAYS
 * `ES` (Extra Stage): SHOW_ALWAYS
 * `OMES` (One More Extra Stage): SHOW_ALWAYS
 * `std::stoi([value]) > 0`: SHOW_ALWAYS
 * otherwise: no action is taken
 * default value is SHOW_ALWAYS

#### \#DISPLAYBPM

Explicitly specify BPMs to display on the song select screen, overriding the default behaviour. Can take 1 or 2 parameters.

 * `#DISPLAYBPM:*;`: displays a randomized BPM
 * `#DISPLAYBPM:[float];`: displays a single BPM
 * `#DISPLAYBPM:[float]:[float];`: displays a min and max bpm

#### \#BPMS

The BPM changes of the chart. Presented in the format `BEAT=BPM,BEAT=BPM,BEAT=BPM` (a list separated by `,` then `=`).
 * BEAT - row
 * BPM - float
 * Whitespace is allowed around the `=` and `,` (because the row/float parsers accept whitespace).
 * Any `=` list without exactly 2 items is ignored.
 * Pairs with BPM=0 are ignored.

#### \#STOPS

The stops in the chart. Parsed in the same manner as #BPMS, each pair being `BEAT=LENGTH` (including the ignore conditions).

#### \#FREEZES

Alias for #STOPS.

#### \#DELAYS

The delays in the chart (don't know what this is). Parsed in the same manner as #BPMS, however the second value must be >0 for it to count.

## \#NOTES tag

## Deprecated tags

#### \#LASTBEATHINT
Unknown. "The last beat of the song for playing purposes."



## Tag ordering

Unordered list of readable tags: `TITLE`, `SUBTITLE`, `ARTIST`, `TITLETRANSLIT`, `SUBTITLETRANSLIT`, `ARTISTTRANSLIT`, `GENRE`, `CREDIT`, `BANNER`, `BACKGROUND`, `LYRICSPATH`, `CDTITLE`, `MUSIC`, `OFFSET`, `BPMS`, `STOPS`, `FREEZES`, `DELAYS`, `TIMESIGNATURES`, `TICKCOUNTS`, `INSTRUMENTTRACK`, `SAMPLESTART`, `SAMPLELENGTH`, `DISPLAYBPM`, `SELECTABLE`, `BGCHANGES`, `ANIMATIONS`, `FGCHANGES`, `KEYSOUNDS`, `ATTACKS`, `NOTES`

List of written tags in order: `TITLE`, `ARTIST`, `TITLETRANSLIT`, `SUBTITLETRANSLIT`, `ARTISTTRANSLIT`, `GENRE`, `CREDIT`, `BANNER`, `BACKGROUND`, `LYRICSPATH`, `CDTITLE`, `MUSIC`, `OFFSET`, `SAMPLESTART`, `SAMPLELENGTH`, `LASTBEATHINT`<sup>1</sup>, `SELECTABLE`, `DISPLAYBPM`, `BPMS`, `STOPS`, `BGCHANGES`<sup>2</sup>, `FGCHANGES`, `KEYSOUNDS`, `ATTACKS`, `NOTES`

<sup>1</sup> - Only saved if non-zero \
<sup>2</sup> - BGCHANGES is always saved, BGCHANGES2 or other numbers are not saved if they are empty