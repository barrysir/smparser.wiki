The SM file format (extension `.sm`) is one of Stepmania's own file formats for storing simfile data. Officially, SM files have been superceded by the SSC format, however they are still in widespread use (as of 7-27-2020).

Links:
 * [Stepmania documentation on the file format](https://github.com/stepmania/stepmania/wiki/sm)

## Basic format
SM files are a specialization of the [MSD file format](https://github.com/barrysir/smparser/wiki/MSD-file-format). The first parameter of each value is treated as the tag name, while the remaining parameters are used to hold data, which is interpreted based on the tag name. **Tag names are case-insensitive**. Most tags only use one parameter (and ignore the others), though some (like the `#NOTES` tag) will use several.

A SM file consists of many **header tags**, specifying song information such as title and artist, as well as several **#NOTES** tags, one for each chart in the file. The tags can appear in any order, however traditionally the header tags are written at the beginning of the file, followed by each `#NOTES` tag in turn.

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

Here is a listing of every tag currently supported by Stepmania's parser. A brief description of the tag's use case and data structure is given, as well as whether they are loaded by the parser / saved by the writer. Each tag will be described in more detail in a later section.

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
| LASTBEATHINT | float | ❌ | ✔️ |  |
| SELECTABLE | string (enum) | ✔️ | ✔️ | When the song is selectable on the music wheel |
| DISPLAYBPM | * or int:int | ✔️ | ✔️ | BPMs to display on song select |
| BPMS | ,=[row,float] | ✔️ | ✔️ | BPM changes in the chart |
| STOPS | ,=[row,float] | ✔️ | ✔️ | Stops in the chart |
| FREEZES | ,=[row,float] | ✔️ | ❌ | Freezes in the chart |
| DELAYS | ,=[row,float] | ✔️ | ❌ | Delays in the chart |
| TIMESIGNATURES | ,=[row,int,int] | ✔️ | ❌ | Time signatures in the chart |
| TICKCOUNTS | ,=[row,int] | ✔️ | ❌ | Tick counts in the chart |
| INSTRUMENTTRACK | ,=[track,filepath] | ✔️ | ❌ | Instruments for keysounds? |
| ANIMATIONS | bgchanges | ✔️ | ❌ | alias for BGCHANGES |
| BGCHANGES | bgchanges | ✔️<sup>1</sup> | ✔️<sup>1</sup> | (see tag details) |
| FGCHANGES | bgchanges? | ✔️ | ✔️ | (see tag details) |
| KEYSOUNDS | ,[filepath...] | ✔️ | ✔️ | Keysound files |
| ATTACKS | :[attacks...] | ✔️ | ✔️ | Attacks in the chart |
| NOTES | notes | ✔️<sup>2</sup> | ✔️ | Chart metadata and note data for one chart |

<sup>1</sup> - `BGCHANGES` can be suffixed with a number to identify the background layer of the changes (parsed as `sscanf("BGCHANGES%d")`). Currently there are only two background layers, and thus only two `BGCHANGES` tags, `BGCHANGES` and `BGCHANGES2`. \
<sup>2</sup> - Stepmania supports both `NOTES` and `NOTES2` as valid tag names for note data. The reason for this is currently not known. When saving SM files only `NOTES` is used.

## Common data types

#### string

#### filepath

#### int 
#### float

#### time

#### row

## Header tags

## \#NOTES tag

## Deprecated tags

## Tag ordering

Unordered list of readable tags: `TITLE`, `SUBTITLE`, `ARTIST`, `TITLETRANSLIT`, `SUBTITLETRANSLIT`, `ARTISTTRANSLIT`, `GENRE`, `CREDIT`, `BANNER`, `BACKGROUND`, `LYRICSPATH`, `CDTITLE`, `MUSIC`, `OFFSET`, `BPMS`, `STOPS`, `FREEZES`, `DELAYS`, `TIMESIGNATURES`, `TICKCOUNTS`, `INSTRUMENTTRACK`, `SAMPLESTART`, `SAMPLELENGTH`, `DISPLAYBPM`, `SELECTABLE`, `BGCHANGES`, `ANIMATIONS`, `FGCHANGES`, `KEYSOUNDS`, `ATTACKS`, `NOTES`

List of written tags in order: `TITLE`, `ARTIST`, `TITLETRANSLIT`, `SUBTITLETRANSLIT`, `ARTISTTRANSLIT`, `GENRE`, `CREDIT`, `BANNER`, `BACKGROUND`, `LYRICSPATH`, `CDTITLE`, `MUSIC`, `OFFSET`, `SAMPLESTART`, `SAMPLELENGTH`, `LASTBEATHINT`<sup>1</sup>, `SELECTABLE`, `DISPLAYBPM`, `BPMS`, `STOPS`, `BGCHANGES`<sup>2</sup>, `FGCHANGES`, `KEYSOUNDS`, `ATTACKS`, `NOTES`

<sup>1</sup> - Only saved if non-zero \
<sup>2</sup> - BGCHANGES is always saved, BGCHANGES2 or other numbers are not saved if they are empty