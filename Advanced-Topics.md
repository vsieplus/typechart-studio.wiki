# Offset (MS)

The "Offset" item in the toolbar represents the number of milliseconds between the start of the audio file, and the first beat of the song. To calculate this value precisely, it is recommended to use specialized software like a DAW or something similar.

# Tempo Changes

Upon creating a chart, the "Chart Sections" area will be automatically populated with one section according to the BPM you entered. If the song has tempo changes, you may specify additional sections accordingly. Clicking the "+" button will bring up the following window:

![image](https://user-images.githubusercontent.com/35880073/233675988-5e1657f0-599e-472c-91be-f226bc90a8c2.png)

- Section Start refers to the `[Pos]` value at which the tempo change begins. Refer to the [editor overview](https://github.com/vsieplus/typechart-studio-wiki/wiki/Workflow#navigating-the-timeline) for how to interpret the `[Pos]` value.
- BPM and Beats per measure define the speed at which the new section plays
- Beat Interpolation Duration specifies how much of a 'transition' should occur between the previous section and the new one
  - If this value is 0, the transition will be instant; e.g. a change from 170 BPM -> 85 BPM would happen instantly
  - If this value is 1, a transition from 170 BPM -> 85 BPM would take place over '1 beat,' making it slow down more gradually instead
- You can edit a section's information at anytime using the "Edit" button
- Sections can be deleted with the "-" button, so long as you are currently somewhere in the timeline corresponding to the section to delete

# Stops

A 'Stop' is a gimmick that causes all notes to stop moving for the specified duration. For example, in the image below, when the song reaches the 12th beat, all notes will stop moving for 1 beat, and then start moving again. To compensate for this, the distances between notes are 'compressed' so that the timing remains the same. Due to the stop below, the second 'F' will appear closer to the first 'F', than if there was no stop at all.

![image](https://user-images.githubusercontent.com/35880073/233677342-b6acd068-7306-456c-b010-566609e08e70.png)


# Skips

A 'Skip' is a gimmick that causes all notes to 'skip' through a part of a song at a faster-than-normal speed. Whereas a stop only has a duration value, a skip has both a "duration" value and a "skip time" value.

- The "duration" specifies the length of the part of the song to skip through
- The "skip time" specifies how long it should take to traverse that part initially

Upon reaching the end of the skip, the notes will stop until the song has 'caught up' with the skip, at which point things will begin moving normally again. In the example below, the skip has a "duration" of 2 beats, and a "skip time" of 0.25 beats. This means that upon reaching the 16th beat, notes will travel 8 times as fast for 0.25 beats, stop for 1.75 beats, and then continue on as normal.

![image](https://user-images.githubusercontent.com/35880073/233677767-b3c2fa99-efeb-4bfe-90e9-70b4acd2170e.png)
