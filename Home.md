## Installation
### Plugin
Installation through the `PackageManager` is the recommended method.<br>
In Rhino, use the command `_PackageManager` (RH6: `_TestPackageManager`) to open PackageManager; and search for `MultilingualGH`<br>
![](https://raw.githubusercontent.com/lin-ycv/MultilingualGH/main/Docs/YAK.jpg)<br>

Alternatively, download from [GitHub](https://github.com/lin-ycv/MultilingualGH/releases/latest) or [Food4Rhino](https://www.food4rhino.com/en/app/multilingualgh).<br>
In grasshopper click `File`->`Special Folders`->`Components Folder` and extract/move the .gha (and .dll files) to that folder, restart Rhino afterwards.
![](https://raw.githubusercontent.com/lin-ycv/MultilingualGH/main/Docs/ComponentsFolder.jpg)

### Translation Files
By default, the plugin does not come with any translations, so it'll only annotate in English.<br>
There are 3 types of translation files:
- [General Translation](https://github.com/lin-ycv/MultilingualGH/tree/main/Languages)
    - These are for the native vanilla grasshopper components
    - Their file names are usually the language they're translating to
    - Save them to `Documents\GHLanguage` (Mac users: `~/GHLanguage`), create this folder if it does not exist<br>
- [Plugin Specific Translation](https://github.com/lin-ycv/MultilingualGH/tree/main/Languages/Extras)
    - These are for components of plugins that you've downloaded
    - Their file names follow the format _`pluginName_language`_ (ie: wb_繁體中文)
    - Save them to `Documents\GHLanguage\Extras` (Mac users: `~/GHLanguage/Extras`), create this folder if it does not exist<br>
- [MGH UI Translation](https://github.com/lin-ycv/MultilingualGH/tree/main/Languages)
    - These are for translating the menu and tooltips of MultilingualGH
    - Their file names follow the format _`UILang_language`_ (ie: UILang_繁體中文)
    - Save them to `Documents\GHLanguage` (Mac users: `~/GHLanguage`), create this folder if it does not exist<br>

**STARTING FROM VERSION 2, ALL TRANSLATION FILES MUST BE IN JSON FORMAT**

### 翻譯檔下載
1. Find the file you want
![](https://raw.githubusercontent.com/lin-ycv/MultilingualGH/main/Docs/langs.png)
2. Click "Raw"
![](https://raw.githubusercontent.com/lin-ycv/MultilingualGH/main/Docs/raw.png)
3. A) Right click "Save As"
![](https://raw.githubusercontent.com/lin-ycv/MultilingualGH/main/Docs/WinJSON.jpg)
B) When downloading JSON files, Mac users have to set format as `Page Source` and ensure extension ends in `.json`
![](https://raw.githubusercontent.com/lin-ycv/MultilingualGH/main/Docs/MacJSON.jpg)