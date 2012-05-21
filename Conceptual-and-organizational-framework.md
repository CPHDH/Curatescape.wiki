[&larr;Wiki Home](https://github.com/CPHDH/MobileHistorical/wiki/)

Curatescape organizes narratives into story objects, which can be referenced in multiple tours.

##Stories##

As of version 1.0, Curatescape uses Omeka in a somewhat unconventional manner, requiring users to add content according to specific organizational guidelines. While a standard Omeka repository may organize discrete items (often made up of one or more related media files) into a single collection and/or multiple exhibits, Curatescape exploits the item format to create place-based narratives, which may then be included in tours. Curatescape items are also known as "sites," "stories," or "locations." Here, we shall refer to them as "stories."

###Standard Omeka structure###

`file(s) --> item --> collection`

`file(s) --> item --> exhibit(s)`

###Curatescape Omeka structure###

`file(s) --> story --> tour`

Curatescape flattens items into a collection of related files tied together by a narrative. The whole is called a story. The files within that story are more akin to the traditional "items" found in most Omeka repositories. Each file is given, at minimum, a title and description, the latter of which includes basic metadata including a source and/or credit line. This file metadata is displayed as the caption for the image, audio, or video file.

##Tours##

A tour is a sort of meta-narrative, encompassing multiple stories. The basic components of a tour are:

- Title
- Description
- List of existing stories, ordered by creator of tour

Experienced Omeka users may wish to think of tours as flattened, simplified [exhibits](http://omeka.org/codex/Plugins/ExhibitBuilder). 