[&larr;Wiki Home](https://github.com/CPHDH/Curatescape/wiki/)

The mobile client applications require Omeka to be installed and configured according to the following guide.

##Required Files##
- Omeka: [download from omeka.org](http://omeka.org )
- Curatescape files: see [Curatescape README file on Github](https://github.com/CPHDH/Curatescape) for list of themes and plugins

##Site Settings##
- Complete all site settings listed under <code>/admin/settings</code> that do not already have a default value.
- In most cases, you will want to leave the default settings unchanged where applicable.
- Ensure that your path to ImageMagick is correct by pressing the 'Test' button.
- In the field labeled 'Items Per Page (Public),' set the number so that all the items in your database are retrieved in one call. Make sure to add some room for growth. For example, if you expect to have 500 entries, set the number to 750. If you notice that your app or parts of the site (such as the map) are not retrieving all of your entries, check that this number is greater than the total of all your entries.

##Themes##
Install the 'MobileHistorical' or 'Curatescape' theme via FTP into the themes directory. See: [Getting Started with Themes (Omeka.org)](http://omeka.org/codex/Getting_Started_with_Themes Omeka.org). Activate the theme in <code>/admin/themes/</code> and press the 'Configure' button to edit your theme settings. Follow the instructions under each field.  

There are many settings to be configured in the MobileHistorical and Curatescape themes. Pay close attention to the description/instructions below each field. 

##Plugins##
Install the required 'Curatescape' plugins via FTP into the themes directory. See: [Getting Started with Plugins (Omeka.org)] (http://omeka.org/codex/Getting_Started_with_Plugins ). The following plugins have settings that must be configured.

- **Geolocation**
 -  set your desired zoom level and coordinates
 -  set both width and height to 200px
 - _do not_ check 'Add Link to Map on Items/Browse Navigation'
