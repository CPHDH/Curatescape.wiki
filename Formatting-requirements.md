[&larr;Wiki Home](https://github.com/CPHDH/Curatescape/wiki/)

Due to the cross-platform nature of Curatescape, the content must be carefully composed to work properly in each context (multiple desktop and mobile browsers, different iOS and Android hardware and software versions, large variations in available bandwidth, etc). Please carefully review the Technical Requirements page to make sure your content meets basic compatibility standards. 

##Text##

####Text Formatting####

- Plain Text (as opposed to HTML) is required.
- MOBILE HISTORICAL THEME ONLY: The following text and "smart" punctuation characters cause errors, particularly in the file captions, and should be avoided:

 - curly (or "smart") quotes
 - curly (or "smart") apostrophes
 - em dashes
 - en dashes
 - square brackets

__Warning:__ Copy-pasting text from rich text editors or word processors like Microsoft Office or OpenOffice/LibreOffice _will_ cause problems, not just with Omeka, but with most web-based content management systems. Word processors were designed and evolved over time to meet print publishing needs, but include hidden code that is generally not compatible with web standards.

####Suggested Style Guidelines####

- Double space between paragraphs
- Do not indent paragraphs (or enforce an alternate policy across all content)

####Suggested Text Length####

- Main text: approximately 500 words
- Media captions (images, audio, video): approximately 100 words, followed by uniform citation)

####Suggested Text Editing tools####
For the time being, it is recommended that users compose content directly into the Omeka interface or use a plain text/code editor to write offline drafts. Here are some good options.
- [TextWrangler](http://www.barebones.com/products/textwrangler/ ) for Mac
- [NotePad++](http://notepad-plus-plus.org/ ) for Windows/Linux. 

_As of MobileHistorical v. 1.0, media file citations are embedded within media captions (as opposed to being in a structured field)_

##Images##

####Suggested Image Editing Tools####

- Paint (Windows, pre-installed)<nowiki>*</nowiki>
- Preview (Mac, pre-installed)
- [The GIMP](http://www.gimp.org ) (open source; Windows, Linux, Mac)
- [Seashore](http://seashore.sourceforge.net/The_Seashore_Project/About.html ) (open source; Mac)
- Adobe Photoshop or other premium/professional-grade image editing tools

_<nowiki>*</nowiki>Paint does not have an option for downsampling images but is fine for cropping, rotating, and resizing._

####Suggested File Format####

- JPG

####Suggested Settings for Mobile Viewing####

- Filesize: 40Kb to 200Kb
- Dimensions: 1,000px on longest side
- Resolution: will vary between images (see [[Image Downsampling]])

_It is recommended to name files prior to upload according to the example: sitename-source-imagetitle.jpg_

##Audio##

####Suggested Audio Editing Tools####

- [Audacity](http://audacity.sourceforge.net/ ), including the [LAME MP3 Encoder](http://lame.sourceforge.net/ )

####Required File Format####

- MP3

####Suggested Settings for Mobile Streaming####

- Filesize: 1-2Mb maximum (see [[Adjusting Filesize in Audacity]])

##Video##

####Suggested Video Encoding Tools####

- [Handbrake](http://handbrake.fr/ ) ([[creating Handbrake presets]])

####Required File Format####

- H.264 video encoding
- Dual track audio encoding:
 - AAC (Core Audio)
 - AC3 (ffmpeg)
- MP4 file format
- M4V file extension

####Suggested Settings for Mobile Streaming####

- Target size: 5Mb maximum
- Target bitrate: 500Kbps maximum
- Dimensions: 480px wide (height will depend on original aspect ratio)

See also: [[creating Handbrake presets]]
