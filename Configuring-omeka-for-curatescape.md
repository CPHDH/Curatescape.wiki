[&larr;Wiki Home](https://github.com/CPHDH/MobileHistorical/wiki/)

The mobile client applications require Omeka to be installed and configured according to the following guide.

##Required Files##
- Omeka: [download from omeka.org](http://omeka.org )
- MobileHistorical files: [download from Github](https://github.com/CPHDH/MobileHistorical)

##Site Settings##
- Complete all site settings listed under <code>/admin/settings</code> that do not already have a default value.
- In most cases, you will want to leave the default settings unchanged where applicable.
- Ensure that your path to ImageMagick is correct by pressing the 'Test' button.
- In the field labeled 'Items Per Page (Public),' set the number so that all the items in your database are retrieved in one call. Make sure to add some room for growth. For example, if you expect to have 500 entries, set the number to 750. If you notice that your app or parts of the site (such as the map) are not retrieving all of your entries, check that this number is greater than the total of all your entries.

##Themes##
Install the 'MobileHistorical' theme via FTP into the themes directory. See: [Getting Started with Themes (Omeka.org)](http://omeka.org/codex/Getting_Started_with_Themes Omeka.org). Activate the theme in <code>/admin/themes/</code> and press the 'Configure' button to edit your theme settings. Follow the instructions under each field. See example screenshot: [mobileHistorical-theme-settings.png](http://mobilehistorical.org/files/2012/04/mobileHistorical-theme-settings.png). 

There are many settings to be configured in the MobileHistorical theme. Pay close attention to the description/instructions below each field. 

###Theme Settings###
- Stealth Mode
- Email
- Phone
- Address
- Donate Button
- Enable App Links
- iOS App Store Links
- Android Marketplace Links
- Meta Keywords
- About Text
- Google Analytics (free account required)
- Typekit (free or premium account required)
- Add This (free account required)
- Twitter username (free account required)
- Twitter hashtag
- Link color
- Large Logo file
- Medium Logo file
- Tiny Logo file
- Video Poster file
- Take a Tour image
- Follow the Conversation image
- Background Image -- home
- Background Image -- inner
- Stealth Mode logo
- Map pin
- Apple Icon 114px
- Custom CSS

##Plugins##
Install the 'MobileHistorical' plugins via FTP into the themes directory. See: [Getting Started with Plugins (Omeka.org)] (http://omeka.org/codex/Getting_Started_with_Plugins ).

###Required Plugins and Settings###
- Tour Builder
- Mobile JSON
- Image Tree
- SendToAdminHeader

- Geolocation

 -  set your desired zoom level and coordinates
 -  set both width and height to 200px
 - _do not_ check 'Add Link to Map on Items/Browse Navigation'

- Simple Pages

 -  create a page called 'About' with the slug set to 'about'

###Optional Supported Plugins###
- Simple Vocab
- Subject Browse

###Unsupported Plugins with Known Conflicts###
- Exhibit Builder
