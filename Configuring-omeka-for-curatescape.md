[&larr;Wiki Home](https://github.com/CPHDH/Curatescape/wiki/)

The mobile client applications require Omeka to be installed and configured according to the following guide.

##Required Files##
- Omeka: [download from omeka.org](http://omeka.org )
- Curatescape files: see [Curatescape README file on Github](https://github.com/CPHDH/Curatescape) for list of themes and plugins

##Site Settings##
- Complete all site settings listed under <code>/admin/settings</code> that do not already have a default value.
- In most cases, you will want to leave the default settings unchanged where applicable.
- Ensure that your path to ImageMagick is correct by pressing the 'Test' button.
- In the field labeled 'Items Per Page (Public),' set the number so that all the items in your database can be retrieved in one call. Make sure to add some room for growth. Typically, setting this to 999 will be sufficient.

##Themes##
Install and activate the Curatescape 'theme'. See: [Getting Started with Themes (Omeka.org)](http://omeka.org/codex/Getting_Started_with_Themes Omeka.org).

Activate the theme in <code>/admin/themes/</code> and press the 'Configure' button to edit your theme settings. There are many settings to be configured in the Curatescape theme. Pay close attention to the description/instructions below each field. 

##Plugins##
Install and activate the required 'Curatescape' plugins. See: [Getting Started with Plugins (Omeka.org)] (http://omeka.org/codex/Getting_Started_with_Plugins ). 

##Server Optimizations##
Enable Caching and GZIP in your .htaccess file. See: (FAQ: How can I speed up my site?)[https://github.com/CPHDH/Curatescape/wiki#how-can-i-speed-up-my-site]

If compatible video files are not playing, try adding the mp4/m4v file type to your .htaccess file. See: (FAQ: Video is not working on my site! How do I fix it?)[https://github.com/CPHDH/Curatescape/wiki#video-is-not-working-on-my-site-how-do-i-fix-it]
