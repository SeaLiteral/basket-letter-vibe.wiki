Welcome to the Basket Letter Vibe's wiki!

Basket Letter Vibe (or BLV for short, which I might pronounce as if it were spelled "blee'w" if I'm in a hurry, is a Ren'Py-inspired VN system for Godot. I'm calling it a VN system rather than a VN engine, because the engine is Godot (unless I add support for using other engines in the future, but I'm not sure if I want to do that and when).

Features:

- A quick menu with back, skip, auto and history buttons, as well as a menu button that shows the main/pause menu.
- A main/pause menu with options for starting the VN (if it's not started already, otherwise there'll be a continue option and a restart one), as well as a settings button. There's also a "change language" button that should probably be inside the settings menu (and I should make it not show if there's less than two languages to choose between).
- Keyboard shortcuts for forwards, back (rollback), skip, toggling autoplay, toggling the menu and toggling TTS-based self-voicing.
- Chapters, with autosave at the start of each chapter (currently not showing the names of chapters when they start).
- It's available in Danish, Spanish and English. **The example VN uses all three, so you'll have to disable languages you don't want.**  See [[languages]] for a more detailed explanation of this.

Stuff planned but not quite implemented yet:

- Namebox: A workaround could be to duplicate the textbox and add animations to the copy. But I plan on adding a proper namebox. I might make it easy to add animations to it for things like moving it to the left or right depending on where the character speaking is.
- Choices: It's not hard to trigger a menu when showing a line of dialogue, or to make the menu options jump to specific chapters in the script. But with the currently implemented functionality, this would have several rather obvious drawbacks (rollback not being able to go back from or into the menu unless additional code is added, and history showing the wrong text after a choice). Issue #1 is about this.
- Audio: There's no audio right now. I will add this properly later, probably in a similar way to how I play animations, but with the ability to specify things like volume and speed when playing them.
-- Music and sounds: should probably play the same in all languages.
-- Voice acting: should be able to differ between languages. There should probably also be a distinction between "barks" and "full lines", so that the former doesn't replace self-voicing in the same language but the latter does.
- A proper save system. Right now there's autosaves at the start of each chapter, but it might make sense to decouple chapter boundaries from autosave checkpoints, and also to add an option for the player to save in other places.
