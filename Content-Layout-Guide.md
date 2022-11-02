[&larr;Wiki Home](https://github.com/CPHDH/Curatescape/wiki/)

# Anatomy of a Curatescape Story
Curatescape projects differ from typical Omeka projects in that the **Item** record – Omeka’s central unit of content – is used to catalog a specialized **Story**, rather than, say, an archival photograph or document. Curatescape stories may, of course, include archival photographs and other documents (including audio, video, etc.), but – unlike in a typical Omeka project, such as a digital archive – these files are not the primary content, but rather a component of the textual story. Most often, files are used to _complement_ the story, serving as photographic evidence, illustrating an interpretive perspective, and/or simply adding visual interest. Metadata for each file is stored in a separate **File** record, which exists within the larger Item record but has its own metadata record. The Story itself is stored at the Item level, with content divided into structured fields and sections within the entry form, including _Dublin Core_ fields, custom _Curatescape Story_ (Item Type Metadata) fields, _Tags_, and plugin-generated fields, such as the _Map_ section. Below is an illustration of how each structured field is translated for display on the public webpage.

The screenshots below are using the _Curatescape Echo_ theme, but most of the same principles apply to the _Curatescape Classic_ theme.

## Content Layout | Parts 1-7
See annotated screenshot below.

1. **Subject**: This component is created using (in order of priority) the name of the Collection for the item, the first _Dublin Core: Subject_ term or the first _Tag_. If no collection, subject, or tag is present, the item label will be used (e.g. Story). The text will link to the relevant list of items. You can configure which fields are used here in theme settings under _Item Headers_.
2. **Title**: This component is created using the _Dublin Core: Title_. Avoid putting line breaks in the _Dublin Core: Title_ field.
3. **Subtitle**: This component is created using the _Curatescape Story: Subtitle_ field. Avoid putting line breaks in the _Curatescape Story: Subtitle_ field.
4. **Creator**: This component is created using the _Dublin Core: Creator_. For items with multiple authors, use the _Add Input_ button to add additional authors in their own separate field. The byline for items with multiple authors will be formatted with an ampersand separating names and/or with (Oxford) comma separating names when there are more than two (e.g. "by Jane Doe & John Doe" or "by Jane Doe, John Doe, & James Doe"). The text for each author name will be linked to a list of items containing the identical author name. If no text is present, the byline will read "by [site title]". Do not use HTML in the _Dublin Core: Creator_ field.
5. **Hero Image**: This component uses the first image file for the item record. To change the image in use, drag and drop to change the order of files when editing the item record. Metadata for the _file_ (including _Dublin Core: Title_, _Dublin Core: Creator_, _Dublin Core: Source_, and _Dublin Core: Date_) will be included to create a truncated caption. File metadata is explained in more detail below (#8). The hero image will be used to represent the item on the homepage, on maps, when browsing items, and as a preview image when sharing on social media sites such as Twitter and Facebook. 
6. **Lede**: This component is created using the _Curatescape Story: Lede_ field. This should consist of a _single paragraph_ of text that is designed to draw in the reader by providing an overview, summary, introduction, or teaser for the story to come. Note that the Lede, when present, is also used as the preview text when the item appears in a tour.
7. **Story**: This component is created using the _Curatescape Story: Story_ field. This is the main text and should contain at least 2-3 paragraphs. You may use HTML to create links and to format bold, italic, and underlined text, as well as links, lists, and blockquotes. Other HTML may be removed before saving and/or before being displayed to users. 

![Content Layout 1](https://user-images.githubusercontent.com/441279/183951424-a59a000f-8f8a-401f-b5e0-ebebf502dc62.png)

## Content Layout | Part 8
See annotated screenshot below.

8. **File Metadata**: The caption for each file is created by editing the file after upload. The key metadata fields for the caption include _Dublin Core: Title_, _Dublin Core: Description_, _Dublin Core: Creator_, _Dublin Core: Source_, and _Dublin Core: Date_. If no text is present for the _Dublin Core: Title_ field, it will be displayed as "Untitled." If you wish to create a link for the _Dublin Core: Source_ field, you may use HTML. Bare/unlinked URLs are not recommended here or anywhere else. File captions are critical for conveying additional information about a file, and also for providing text-equivalent information for users who may not be able to access images, video, and audio files (see [Accessibility](https://curatescape.org/accessibility/)). Note that additional metadata for each file is available on the file page by clicking the title link.

![Content Layout 2](https://user-images.githubusercontent.com/441279/183951566-634e3b01-7be5-4dc4-817f-fd1d97714cf0.png)

## Content Layout | Parts 9-14
See annotated screenshot below.

9. **Map**: Use the _Map_ tab on the editor form to set the coordinates and zoom level for the map location. The hero image will appear in the map info window.
10. **Street Address**: The street address is the first part of the map caption, which is important for providing text-equivalent information to users who may not be able to access the interactive map (see [Accessibility](https://curatescape.org/accessibility/)). Use the _Curatescape Story: Street Address_ field to enter an address, formatted as a single line (e.g. "401 Euclid Avenue, Cleveland, Ohio"). Line breaks will be removed.
11. **Access Info**: This is the second part of the map caption, which is important for providing text-equivalent information to users who may not be able to access the interactive map (see [Accessibility](https://curatescape.org/accessibility/)). Use the _Curatescape Story: Access Information_ field to communicate additional information to users, such as whether the location is accessible to the public, how to find the location, if it has been demolished, how the location relates to the story, etc.
12. **Resources**: Use the _Curatescape Story: Related Resources_ field to add additional information related to the item, such as citations and recommended reading. For items with multiple related resources, use the _Add Input_ button to add each resource in its own separate field. HTML may be used to format citations, links, etc.
13. **Subjects**: This component is created using the _Dublin Core: Subject_ field. It is recommended to use a controlled vocabulary. If the Simple Vocab plugin is active, choices will be available as a dropdown menu. To add multiple subjects, use the _Add Input_ button. The text will link to a list of items using the same subject.
14. **Tags**: This component is created using the Tags tab on the editor form. It is recommended to only add tags that are likely to appear more than once. Existing tags may be recommended as you type. When adding multiple tags, separate each with a comma. Click the Add Tags button to save your tag selection. The text will link to a list of items using the same tag.

![Content Layout 3](https://user-images.githubusercontent.com/441279/183951612-85642e56-58b6-4f76-a54b-3f3ad571ce89.png)

## Content Layout | Additional fields
The following components are not included in the screenshots above, but are available to use as needed.
- **Sponsor**: Use the _Curatescape Story: Sponsor_ field to add the name of a person or organization that has sponsored the research for this specific entry. The name will be added to the end of the byline as "with research support from [name]" (e.g. by John Doe with research support from Jane Doe). This field should only be used to indicate a contributor that is _not_ part of your content team but that has provided material support for a specific item and _not_ to document the owner or funder of the project as a whole.
- **Factoid**: Use the _Curatescape Story: Factoid_ field to add a box to the end of the story text containing facts or pieces of information related to the entry. Examples include architectural metadata, preservation status, FAQs, pieces of trivia, etc.
- **Official Website**: Use the _Curatescape Story: Official Website_ field to add a link to an official website related to the item. Bare/unlinked URLs are not recommended here or anywhere else. Use HTML to create a link. 
