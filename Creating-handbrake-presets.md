[&larr;Wiki Home](https://github.com/CPHDH/Curatescape/wiki/) [&larr;Formatting Requirements](https://github.com/CPHDH/Curatescape/wiki/Formatting-requirements)

If you use Handbrake to re-encode your source video for web streaming, you may find it useful to create a project-specific preset. 

You may choose to skip the process below and instead download and import the 'Curatescape' preset at [curatescape.org/assets/HB_Export-curatescape.plist](http://curatescape.org/assets/HB_Export-curatescape.plist)

These are the current recommended settings:

- Check the “Web Optimized” checkbox
- Format: MP4
- Codec (video): H.264 (x264)
- Target Size (Mb): 5
- Bitrate (audio): 80 kbps
- Codec (audio): AAC (Core Audio), mono
Set all advanced options to 'Default'
- Click on “picture settings” and change the width to 480, preserving the aspect ratio and setting “anamorphic” to “none”
- Save these settings as a new preset, e.g. “Curatescape,” by clicking the + button and choosing the custom size setting before pressing OK (set the width but not the height)

_Note that in some cases (such as with legacy videos created with a non-widescreen aspect ratio), the picture settings will need to be manually tweaked. Always play the video to test before posting._
