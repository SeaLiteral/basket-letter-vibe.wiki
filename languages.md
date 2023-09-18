The example VN is in Danish, Spanish and English. This page mentions roughly how translation support works right now, as well as how to add and remove words.

## How BLV currently handles languages

The default languages, English Danish and Spanish, are referred to by the language codes `["en", "da", "es"]`, but they can also be written `['en', 'da', 'es']`. Now, if I'd not been writing that code during an O2A2 jam, I probably would have created a variable called something like `vn_language_options` to contain that array, but I didn't, so it's hardcoded in two places, once with double quotes and once with single quotes. [Now that I've noticed that, I'll probably fix it, but I'm also implementing a namebox and I want to do one thing at a time, so this guide will have to do until I finish that feature. And to make the feature seem complete, I kinda need to have one more sprite so that I can actually show two characters talking to each other.]

When the game runs, it loads a savefile which also acts as a configuration file. This file may or may not contain a language setting, but if it doesn't, a system default is looked for, and if the system default isn't in the list of selectable languages, the language is set to English. Eventually, a function called `set_language` is called, which does three things:

- tell the engine (Godot) to use the newly selected language,
- reload the script in that language
- store the language code in the configuration dictionary,
- ask the OS for a set of TTS voices for that language, and keep that list for later use,
- remember that the language was changed (to know to restart language-specific animations)

Now, this page is written in English, and the word "line" in English can mean several things. So for the sake of keeping things reasonably unambiguous, I'll use the word "line" about a string of characters not including newline characters, and the word "message" for a string to be displayed in response to a single click or keypress, which may or may not contain newlines.

Here's what an message might look like in the script:

```
en=This is a line.
   This shows below it.
da=Dette er en linje.
   Denne her står nedenunder.
es=Esto es una línea.
   Ésta aparece debajo.
```
The message is in three languages, each starting with its language code and an equal sign. If a message contains a newline character, that character is followed by three spaces to align the first character of subsequent lines to be below the first character of the first line.

In principle, the text in different languages could be in different files, but for now it's read from the same file no matter which language is selected. The loader knows which language it's looking for and then it simply ignores lines belonging to other languages. This means it's possible for a long message in one language to be split into two or more messages in another.

The language selection menu can be accesed by clicking the "Change language". It's basically just a menu where each option calls `set_language` on the language selected by the player. At this point it doesn't even return to the main/pause menu when an option is selected.

Godot also internally has a translation system, which uses gettext .po files, loaded from the `ui_translations` directory/folder.

## Adding languages
To add a language, you first want to find its language code. I think this would usually mean an ISO 639-1 code.

### Translating UI text (mostly button and tooltip text)
To add a language, first go into the `ui_translations` directory/folder in the Godot project directory/folder, and translate the text from one of the existing .po files into a new .po file for the new target language. If you can, you might want to read the text in several languages, but translating from one source language should be enough.

### Translating the script
For the script itself, add messages in the language. You don't need to put them in a new file unless you changed the game to load different languages from different files.

### Making the language loadable
In `vn_ui.gd`, find the function `get_initial_language`, then add the new language code to the two arrays (if you're using a newer version of BLV and it uses `vn_language_options`, find out where that variable gets its value from, and add the language code there). 

### Adding the language to the language menu:
In `vn_ui.gd`, find the function `create_language_menu` and add an option for the language.

## Removing languages
You can usually remove languages by removing them from the list used by `get_initial_language` and from the language menu (read above, then do the opposite of what it says to add languages), but there are two things to be aware of:

- If you're only leaving one language, you probably want to go into the `create_main_menu` function and comment out the option that adds the language menu.
- The default credits screen suggests that some bits of text might be translations, and that to see the original one should read the English version. That obviously won't work if you've removed English. For now, I'd suggest adding your own notice saying to find the English original at the end of the credits screen, then copy-pasting the English default credits screen to the end of the other credits screens, then either replacing the English translation notice to match whatever you wrote in other languages, or remove that paragraph from the copy.