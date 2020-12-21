Welcome to the MultilingualGH wiki!

## Installation
Simply drag and drop the gha file into grasshopper to install the plugin.<br>
To use translation files, add them to `Documents/GHLanguage`

## Known issues
- [ ] Components with the same full name cannot be annotated differently
> Possible solution: check for the category of the component do differentiate<br>
> Priority: Low
- [ ] Translation file may or may not work with MacOS
> Possible solution: need access to a Mac to check<br>
> Priority: Medium
- [ ] Annotating may take a while if annotating a pre-existing file with many componenets
> Possible solution: needs more testing<br>
> Priority: Medium
- [ ] Cannot turn off plugin while keeping annotations
> Possible solution: need to implement option<br>
> Priority: Medium
- [ ] Translation file format is terrible
> Possible solution: sorry, nothing I can do there<br>
> Priority: -
- [ ] Annotations cannot be automatically removed if already there before first load of plugin
> Possible solution: none/too complicated<br>
> Priority: -

## To-Do List
- [ ] Automatic translation with API (ie: google translate) [unlikely to be implemented soon]
- [ ] Execution optimizations
- [ ] Easier translation selection (value list/right click menu)
- [ ] MacOS compatibility
- [x] Optimize indexing of translations - Version 0.2