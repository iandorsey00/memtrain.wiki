## GUI

### The main window

![The main window](https://raw.githubusercontent.com/iandorsey00/memtrain/master/docs/img/memtrain-main-window.png "The main window")

Press Select CSV to choose a memtrain CSV file, which must adhere to [certain criteria](Understanding-memtrain#column-definitions-in-csv-files-for-the-column-header-row).

Then, buttons for levels available will become enabled. Choose a level and begin. If there is only one level available, it will start right after you load the CSV file.

The first button will show [the settings window](#the-settings-window). If there is only one level available, you will need to configure settings before choosing your CSV file.

#### Using the mouse

Click on any of the buttons.

#### Using the keyboard

Focus items from left to right and up to down with the Tab key. Alt+Tab goes from right to left and down to up. Press Spacebar to make a selection.

### The settings window

![The settings window](https://raw.githubusercontent.com/iandorsey00/memtrain/master/docs/img/memtrain-settings-window.png "The settings window")

In this window, you can adjust:

* **The number of questions.** This must be an integer greater than zero. The widget will not allow you to enter anything else. If you enter a number less than the number of questions available, and random subset of those questions will be tested. If you enter a number equal to the number of questions, nothing will happen. If you enter a number greater than the number of questions available, some of the questions will be duplicated.

* **Tags to be included.** You can enter one or more tags to restrict testing to questions with those tags. Zero or more tags can be entered. If you want to enter more than one tag, separate them using only a single comma (do not use a space). For example:

    * Felidae
    * Felidae,Amphibians

The Clear settings button automatically removes all settings. The OK button commits the changes and closes the window.

#### Using the mouse

Click on any of the buttons or widgets.

#### Using the keyboard

Focus items from left to right and up to down with the Tab key. Alt+Tab goes from right to left and down to up. Press Spacebar to make a selection.

### Level 1

![Level 1](https://raw.githubusercontent.com/iandorsey00/memtrain/master/docs/img/memtrain-level-1.png "Level 1")

This is the multiple choice testing interface.

#### Using the mouse

Simply click on any of the buttons to select them.

#### Using the keyboard

* Press a key corresponding to any of the letters to select it.
* Use Tab and Alt-Tab to cycle through the buttons, then press Spacebar to select one.

### Levels 2 and 3

![Level 2](https://raw.githubusercontent.com/iandorsey00/memtrain/master/docs/img/memtrain-level-2.png "Level 2")
![Level 3](https://raw.githubusercontent.com/iandorsey00/memtrain/master/docs/img/memtrain-level-3.png "Level 3")

In these interfaces, you enter responses. The only difference between Levels 2 and 3 is that in Level 2, there is a hint displayed. There is no such hint in Level 3.

#### Using the mouse

There is no need to click inside the response widget; it gets focus automatically. Type your response and click Go.

#### Using the keyboard

Enter your response, then press Return.

### After testing

After you finish testing, statistics regarding your performance are shown, and the testing window is closed. At that point, you'll return to [the main window](#the-main-window), where you can select a new or the same level to test, change settings, or choose a new CSV. Most users who switch to a new CSV will want to change or clear settings in [the settings window](#the-settings-window).