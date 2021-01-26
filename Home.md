Welcome to the MultilingualGH wiki!

## Installation
Simply drag and drop the gha file into grasshopper to install the plugin.<br>
To use translation files, add them to `Documents\GHLanguage` (Mac users: `~/GHLanguage`), create this folder if it does not exist<br>
Save the translations files as pure text .txt file format, you can name the file name whatever you want.

**Do NOT** store non-translation files in the `Documents\GHLanguage` folder, as there is no sanity check when reading files from this folder, it'll most likely cause problems

## Usage
Simply drop the component into the canvas, by default it is enabled, so it'll annotate everything in English<br>
Version 0.5.0: toggle annotations by connecting a toggle to E, annotations enabled by default<br>
Version 0.5.1: toggle annotations by double clicking Multilingual GH, annotations disabled by default 

If translations files exists in `Documents\GHLanguage` folder, you should have additional language options in the right click menu<br>
Additionally, there are 3 options in the right click menu:
- [x] Use default exclusions - enabled by default, excludes a predetermined selection of components from annotation, see below for the full list
- [x] Renew on new language - enable by default (since 0.7.0), when a new language is selected, the new language will also affect previous annotations instead of only future annotations.
- [ ] Keep annotations - disabled by default, when enabled, annotations will not be cleared when you toggle or delete Multilingual GH

By default, the following list of components are excluded from annotations:
- Multilingual GH
- Scribble
- Panel
- Value List
- Button
- Boolean Toggle
- Number Slider
- Sketch (always excluded regardless of option setting)

If you wish to include additional exclusions, input the exact English full name of those components as a list into `X` input