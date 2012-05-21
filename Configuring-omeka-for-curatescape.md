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
- **Stealth Mode**: creates a static informational page to use as the homepage while content is being developed. Logged in users may bypass this homepage. NOTE: internal item pages are still visible via direct access for testing purposes.
- **Email**: displayed under contact info on stealth mode homepage
- **Phone**: displayed under contact info on stealth mode homepage
- **Address**: displayed under contact info on stealth mode homepage
- **Donate Button**: displayed under on stealth mode homepage
- **Enable App Links**: set to yes when both of the following links have been added
- **iOS App Store Links**
- **Android Marketplace Links**
- **Meta Keywords**: SEO keywords
- **About Text**: displayed on stealth mode homepage and serves as fallback if Twitter information is not available.
- **Google Analytics**: for visitor tracking (free account required)
- **Typekit**: for adding custom fonts to the website (free or premium account required)
- **Add This** (free account required)
- **Twitter username**: social networking (free account required)
- **Twitter hashtag**: used to retrieve homepage Twitter "conversation" stream. NOTE: should match with the hashtag used for in-app sharing.
- **Link color**: an HTML hexadecimal color code used to decorate links; supplied by Curatescape team
- **Large Logo file**: file upload; supplied by Curatescape team
- **Medium Logo file**: file upload; supplied by Curatescape team
- **Tiny Logo file**: file upload; supplied by Curatescape team
- **Video Poster file**: file upload; supplied by Curatescape team
- **Take a Tour image**: file upload; supplied by Curatescape team
- **Follow the Conversation image**: file upload; supplied by Curatescape team
- **Background Image -- home**: file upload; supplied by Curatescape team
- **Background Image -- inner**: file upload; supplied by Curatescape team
- **Stealth Mode logo**: file upload; supplied by Curatescape team
- **Map pin**: file upload; supplied by Curatescape team
- **Apple Icon 114px**: a specially-formatted icon to display when iOS users choose to install the mobile website to their homescreen from mobile Safari.(optional)
- **Custom CSS**: custom styles to use on website

##Plugins##
Install the 'MobileHistorical' plugins via FTP into the themes directory. See: [Getting Started with Plugins (Omeka.org)] (http://omeka.org/codex/Getting_Started_with_Plugins ).

###Required Plugins and Settings###
- **Tour Builder**: Adds the ability to collect item-based POIs and organize into sequential "tours."
- **Mobile JSON**: Slight modification of Omeka's default JSON output functionality.
- **Image Tree**: Breaks images into faster loading tiles for download to client apps.
- **SendToAdminHeader**: Modifies the content entry process to help clarify the data model used in Curatescape v 1.0, which differs significantly from how typical Omeka archives are arranged. 

- **Geolocation**: This is a slightly modified version of the standard Omeka Geolocation plugin. It is used to collect and display geodata for each POI.

 -  set your desired zoom level and coordinates
 -  set both width and height to 200px
 - _do not_ check 'Add Link to Map on Items/Browse Navigation'

- **Simple Pages**

 -  create a page called 'About' with the slug set to 'about'

###Optional Supported Plugins###
- **Simple Vocab**
- **Subject Browse**

###Unsupported Plugins with Known Conflicts###
- Exhibit Builder
