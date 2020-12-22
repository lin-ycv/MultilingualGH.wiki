Welcome to the MultilingualGH wiki!

## Installation
Simply drag and drop the gha file into grasshopper to install the plugin.<br>
To use translation files, add them to `Documents/GHLanguage`

## Known issues
- [ ] Components with the same full name cannot be annotated differently
> Possible solution: check for the category of the component do differentiate<br>
> Priority: Low
- [ ] Annotating may take a while if annotating a pre-existing file with many componenets
> Possible solution: pluging has to loop thru all the components to figure out what to annotate, have ideas on optimizations, but needs more testing<br>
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
- [ ] Some random crashs or weird behaviours
> Possible solution: plugin currently being re-written to prevent infinite loops and contradicting statements<br>
> Priority: WIP

## To-Do List
- [ ] Automatic translation with API (ie: google translate) [unlikely to be implemented soon]
- [ ] Execution optimizations
- [x] Easier translation selection (value list/right click menu) - Version 0.3
- [x] MacOS compatibility - Version 0.3
- [x] Optimize indexing of translations - Version 0.2