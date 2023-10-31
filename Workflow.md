# Editor Overview

Upon launching Typechart Studio, you will be greeted with a simple blank window, and a simple menu bar across the top.

![image](https://user-images.githubusercontent.com/35880073/233666731-7aac94d1-76e1-4454-86c5-0df3f188ed59.png)

The "File" tab contains some typical options for navigating your workflow. The "Edit" tab contains some operations that are useful while charting, but many of them have keyboard shortcuts which will likely be more convenient to use. Lastly, the "Options" tab just contains some preferences that can be adjusted. 

# Creating a chart

To create a chart, select "New" from the "File" menu. This will bring up a new dialog box to configure the song and chart information:

![image](https://user-images.githubusercontent.com/35880073/233666218-5aa080a6-28c1-4ec7-9a85-78acdb7d4ef3.png)

The top section corresponds to song-specific information, while the bottom section is specific to the chart you wish to create. Most of the fields are self-explanatory, but there are tooltips explaining them more in detail if needed. Once you've filled everything out and click 'Create,' a new **Edit Window** will spawn:

![image](https://user-images.githubusercontent.com/35880073/233667290-4a4525c3-4275-454a-96ad-5de94598de64.png)

The triangle in the top-left can be toggled to collapse the window, while the white dot a little to the right indicates that the chart has unsaved changes. If you wish to resize the window, you may drag the blue triangle in the bottom right. The top portion of the edit window contains some information about the chart, while the bottom section with the timeline is where you'll be doing most of the actual charting itself. The two sliders in the middle are where you can set the preview that is played in the song select screen.

## Navigating the Timeline

The toolbars in the middle contain some information about your current position in the song. To play/pause, you may tap the spacebar, or use the provided buttons. The scroll wheel can be used to advance (down) or go back (up) in the song, as well as the scroll bar along the bottom. If Ctrl is held while scrolling, the timeline will zoom in or out instead.

The "[Pos]" indicator contains three numbers that represent your position in the song. For example, consider the value above, `[0, 16, 9]`. We read this as:
- 0:   The first measure [0-indexed]
- 16:  The current number of divisions in this measure
- 9:   Which division are we currently in [0-indexed]

Note that the "beatsplit" value to the left is 4. Since we have assumed this song has 4 beats per measure, we get 4 \* 4 = 16 as our "measure split," aka the number of divisions in the measure. Modifying the "beatsplit" will allow you to place items at different timings in the song -- for example, changing it to 3 would allow you to place 12th notes, while changing it to 8 would allow you to add 32nd notes.

# Saving your work

To save your work, you can use Ctrl + S or go to File > Save (As)... This will ask you where to save the chart files. Note that the name you enter will be the name given to the chart file (`*.type`). The accompanying `songinfo.json` file will automatically be saved in the same directory. In addition, if "Copy Art and Music when Saving" is checked in the preferences, those files will be copied as well. Due to the nature of the file structure discussed earlier, it is recommended to create a new folder for each new song you work on.

To resume your work, it's as easy as using Ctrl + O or going to File > Open, and selecting a chart file to work on. Note that multiple **Edit Windows** can be open at the same time, which could be useful for comparing charts, or copying from one to another.

# Playtesting

To test out and play the chart(s) you've made, locate the folder(s) where you've saved your song(s). To load them into Typing Tempo, first find where Typing Tempo has been installed locally. From Steam, right-click Typing Tempo in your library and go to Properties > Local Files > Browse...

![Screenshot from 2023-04-22 05-28-57](https://user-images.githubusercontent.com/35880073/233784803-31c0bfef-d125-4361-bf2b-cf81fd8feeb9.png)

Once you are in this folder, navigate to `res/songs/`. In this folder, you can create a new folder group, e.g. titled 'My Custom Songs':

![Screenshot from 2023-04-22 05-16-34](https://user-images.githubusercontent.com/35880073/233784184-290e6e38-d482-4d01-8bab-b56156934411.png)

For each song you wish to add, copy all the chart files (songinfo.json, audio, art, level files) to a song folder within the newly created `My Custom Songs` folder. Alternatively, while initially saving your work in the editor, you may directly save files here to avoid having to copy things over. Each song should have its own separate subfolder. You can refer to the `res/songs/Typing Tempo` folder to see how things should look.

If you are already running Typing Tempo you can load in the song by going to Settings > Miscellaneous Settings > Reload Songs. Otherwise, it will load automatically the next time you launch the game. Your song should now be available to play!

![screenshot-reload](https://user-images.githubusercontent.com/35880073/233784673-166d379b-a281-4c7c-b145-8b17f6839b76.png)


If you make any changes to a chart itself, restarting the chart should reflect the updates you've made. If you change any metadata (e.g. song title, artist, cover art, or the level of a chart), you'll want to 'Reload Songs' again to get the latest updates.