I'm hoping the community can help do translations of different languages while I focus on the coding.<br>
As this is a side project I'm doing on my own, any contribution is and will be highly appreciated.<br>
If you're interesting in doing translations, please keep reading.

## Translation Guidelines:
- Check [here](https://docs.google.com/spreadsheets/d/1wGDUrHomyrXHswrU2jI4gCYW5AOpYbKNwGzKEkkaHOQ/edit?usp=sharing) for status of translations to different languages, and record yourself on the list once you've started translating
- If someone is already working on a language, it is advised that you work on another language or collaborate with that translator;<br>however, if you wish to do your own translations, it is still welcomed
- If the translation and english is the same, atthe translator's discretion, that component may be removed from the translation file, since the plugin defaults to english when there's no translation
- If you're revising a translation, add your name behind the previous translator, separated with comma `,`
- Do not discredit other by removing their names
- Save the translation as a .txt/.json file
- Do a pull request if you've done some translations; alternatively, send the translations to [me](https://github.com/v-xup6) thru email
#### JSON translation files (for versions 0.6.0 and after):
> <img src="https://github.com/v-xup6/MultilingualGH/blob/main/Docs/jsonFormat.png" width="60%" height="60%"><br>
- Take a look at my [Traditional Chinese translation](../blob/main/Languages/ChineseTraditional.json)
- File starts and ends with square brackets `[ ]`
- Each component info is stored in curly brackets `{ }`
- Each component have 2 necessary and 1 optional info, each starts with a label(as below) followed by a colon `:` and its value stored in double quotes `" "`:
   - name: **EXACT** English full name of the component
   - translation: translation/description of component, *followed by an optional english full name in brackets `( )`*
   - category: the category of the component, ie: Params/Maths..etc, this is needed to differentiate between component of same name [Optional]
- Each info for a component is seperated by a comma `,`
- Each component is also seperated by a comma `,`
- Translator credits info is treated as a component without category:
    - name: "\*Translator\*",
    - translation: "Translator's Name"
#### Pure text translation files (for versions prior to 0.6.0):
> For Component translations:<br>
> <img src="https://github.com/v-xup6/MultilingualGH/blob/main/Docs/translateFormat.png" width="30%" height="30%"><br>
> Last line in translation file:<br>
> <img src="https://github.com/v-xup6/MultilingualGH/blob/main/Docs/creditFormat.png?raw=true" width="55%" height="55%">
- Take a look at my [Traditional Chinese translation](../blob/main/Languages/ChineseTraditional)
- Each line is one component translation
- Each line starts with the **EXACT** English full name of the component
- An equal sign `=` directly follows the English full name, without any spaces in between
- The translation directly follows the equal sign `=`, without any spaces in between
- The English full name is placed in brackets `( )` after the translation [Optional]
- The last line in the file follows the format `*Translator*="Translator's Name"`

## Plugin Specific Translations
Plugin translations follows the same guidelines as above with a few extras:
- Each translation file is one plugin
- File name is recommended format: (plugin name)_(translation language)
- Do **NOT** include category in translation data, as it's already in the filename
- An example [here](https://github.com/v-xup6/MultilingualGH/blob/main/Languages/Extras/Robots_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87.json) (translation for Robots plugin)

## Extra Tips/Recommendations
- As there are hundreds of components in grasshopper, it'll take a while to translate them all, do not feel obligated to translate every single one
- My Traditional Chinese translation file does not cover all the vanilla components, if you wish to add additional components, feel free to do so
    - But do not mix vanilla components and downloaded plugin components in the same file
- You can start from the [Pure Text Blank Template](../blob/main/Languages/0TextTemplate) OR [JSON Blank Template](../blob/main/Languages/0JsonTemplate)
    - Alternatively you can create a JSON template using the [Translators Tools](https://github.com/v-xup6/MultilingualGH/releases/tag/debug1), as seen in [this demo here](https://youtu.be/ULKAzlYUYsk)
- A pure text translation file can be converted to JSON by using the [Translators Tools](https://github.com/v-xup6/MultilingualGH/releases/tag/debug1), as seen in [this demo here](https://youtu.be/kVIZdUmtzgA)
- With JSON format files, your translation can be multiline, as seen in my [Robots plugin translation](https://github.com/v-xup6/MultilingualGH/blob/main/Languages/Extras/Robots_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87.json)
- Depending on your speed of translation, it's recommended that you upload you progress every 100 components or so, this will give the community a chance to review your translations in case of typos and such. This also creates visible activity and keeps the momentum going