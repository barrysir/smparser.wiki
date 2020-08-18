As of August 17, 2020 there are 14 different radar values. Not all of them may be present in a given radar list.

Radar values use the song length (in seconds) in their calculation, which is computed by reading the audio file.

The code for radar value calculation is found in [NoteDataUtil::CalculateRadarValues()](https://github.com/barrysir/smparser/blob/master/src/NoteDataUtil.cpp#L1007).

| i | Name | Description |
|-|-|-|
| 1 | Stream | A rough indicator of notes/second.  Calculated as `([notes]/[song length])/7`, where <ul> <li> [notes] is the total number of notes in the chart, as counted by the Notes radar field <li> [song length] is the length of the song in seconds </ul> |
| 2 | Voltage | A rough indicator of maximum notes/second. A window size of 8 beats is used to calculate the maximum note density. Calculated as `([max notes in window]/[window size in beats] * [avg bps])/10`, where <ul> <li> [window size in beats] is 8 <li> [max notes in window] is the maximum number of notes (counted like the Notes radar field) found within the window size <li> [avg bps] is total number of beats in the song divided by the song length. The total number of beats is calculated as the beat of the last note in the chart. This parameter accounts for varying BPMs throughout the song. </ul> |
| 3 | Air | A rough indicator of jumps/second. Calculated as `[Jumps radar value]/[song length]`. |
| 4 | Freeze | A rough indicator of holds/second. Calculated as `[Holds radar value]/[song length]`. |
| 5 | Chaos | A rough indicator of unusual colour snaps/second. Calculated as `[number of chaos notes]/[song length] * 0.5`,  where `[number of chaos notes]` is the number of notes and holds (single-counting jumps/chords) with colours snapped to 12ths or smaller. |
| 6 | Notes | Number of notes and holds in the chart, multi-counting for jumps/hands. |
| 7 | TapsAndHolds | Number of notes and holds in the chart, single-counting for jumps/hands. |
| 8 | Jumps | Number of jumps (2 note chords) in the chart. |
| 9 | Holds | Number of holds in the chart. |
| 10 | Mines | Number of mines in the chart. |
| 11 | Hands | Number of hands (3-or-more note chords) in the chart. |
| 12 | Rolls | Number of rolls in the chart. |
| 13 | Lifts | Number of lifts in the chart. |
| 14 | Fakes | Number of fakes in the chart. |