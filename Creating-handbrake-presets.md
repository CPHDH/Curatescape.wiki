[&larr;Wiki Home](https://github.com/CPHDH/Curatescape/wiki/) [&larr;Formatting Requirements](https://github.com/CPHDH/Curatescape/wiki/Formatting-requirements)

If you use Handbrake to re-encode your source video for web streaming, you may find it useful to create a project-specific preset. 

####Import presets####
You may choose to skip the manual process below and instead download and import the 'Curatescape' preset file: [HB_Export_Curatescape.plist](http://cl.ly/2Y3c2F1H3Y2K). 
![example screenshot](http://f.cl.ly/items/402K2I383T0k3y0C221z/Screen%20Shot%202014-01-29%20at%2012.44.55%20PM.png)
- Use the preset import feature in Handbrake to import the file: [HB_Export_Curatescape.plist](http://cl.ly/2Y3c2F1H3Y2K)
- The new preset will be called '(import)Curatescape'.
- If you are using Handbrake version 0.9.6 for Mac, you may need to do the following additional steps to set the correct dimensions: 
 - Open a video file and apply the '(import)Curatescape' preset by clicking on it in the preset sidebar.
 - Click the 'New Preset' button to create a new preset based on the current settings (the preset you just imported). Call this one 'Curatescape' and set the custom picture settings to 480 wide, leaving the height blank. (See [example screenshot](http://f.cl.ly/items/402K2I383T0k3y0C221z/Screen%20Shot%202014-01-29%20at%2012.44.55%20PM.png) above)
 - Save the new 'Curatescape' preset
 - Delete the old '(import)Curatescape' preset.


####Manually create presets####
These are the current recommended settings:

- Check the “Web Optimized” checkbox
- File Format: MP4
- File Extension: M4V
- Codec (video): H.264 (x264)
- Target Bitrate (Mb): 500
- Check the box to "Use x264 Advanced Options Panel"
- Bitrate (audio, all tracks): 80 kbps or higher
- Codec (audio, first track): AC3 (ffmpeg), mono
- Codec (audio, second track): AAC (faac), mono
- Set all Advanced options to 'Default' except for "Reference Frames," which can be set to 4. (In order to edit the Advanced settings, you will need to check the "Use x264 Advanced Options Panel" checkbox in the main Video tab)
- Click on “picture settings” and change the width to 480 or higher, preserving the aspect ratio and setting “anamorphic” to “none”
- Save these settings as a new preset, e.g. “Curatescape,” by clicking the + button and choosing the custom size setting before pressing OK (again set your desired width and leave the height blank)

_Note that in some cases (such as with legacy videos created with a non-widescreen aspect ratio), the picture settings will need to be manually tweaked. Always play the video to test before posting._

####Video Walkthrough####
Here's a nice video walkthrough containing most of what you need to know: ["YouTube: Handbrake » Web Optimize Video » Settings"](http://youtu.be/KNW3CScsTxQ).
