### **<font color=#FF0000>DISCLAIMER</font>**: The builds listed on this page are EARLY ACCESS builds, not the final releases.


## **GoldenDict 1.0.1-709-g3df609d**

Date: ***28 April 2013*** 

[Download Universal version (32-bit and 64-bit Intel, no PPC support, no fullscreen support)](http://www.mediafire.com/?ryxaodcp0arxolg)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>Qt 4.7.3</font>** libs.
[Read the forum for more info about these builds and known issues particular to the Mac OS X version](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix typos in translation (by chulai)
* Update Argentinian Spanish translation (by chulai)
* Updated French translation - TextToSpeech section (by VirtualTam)
* MDict: localizable article loading error string. (by Timon Wong)
* MDict: handle malformed resource link without quotes (by Timon Wong)
* Support large dictionary files; indexing speed improvement (by Timon Wong)
* Updates for Tajik language (by Victor Ibragimov)
* Clean-up stray "a" tags in some broken MDX dictionaries. (by Tvangeste)
* A little more informative messages about Bass library errors (and couple of other changes) (by Abs62)
* Win-specific: Add volume and rate tuning for TTS, fix some errors (by Abs62)
* MDict: ltrim unprintable characters from filename (by Timon Wong)
* MDict: append orphan style in the end, related to goldendict/goldendict#271 (by Timon Wong)
* Fixed #271: MDict: A mechanism to clean-up invalid HTML cards (by Tvangeste)
* Fix some tags handling in Aard dictionaries (by Abs62)
* Win-specific: Add TTS support for Windows (by Timon Wong) (by Abs62)
* MDict: add unique id prefix for anchors (by Timon Wong)
* Proper text color inside MDict's "a" tag (by Tvangeste)
* MDict: support file URI scheme in image/css links. (by Timon Wong)
* MDict: fix malformed "a" tag with name break "Modern", "Lingoes" ... style (by Timon Wong)
* AARD: Don't try to read and decode too big articles, it is most likely error in dictionary (by Abs62)
* MDict (.mdx/.mdd) format support! (by Timon Wong)
* Try to load QT translation files from GD "locale" folder at first (by Abs62)
* DSL compatibility: Enforce the example color even if the childen tags say otherwise (by Tvangeste)
* DSL compatibility: a label is always of green color (by Tvangeste)
* DSL compatibility: a label (text enclosed in [p] tags) is always of normal weight (by Tvangeste)
* Fixed #265: Wrong dictionary info when filter is active in the Groups tab (by Tvangeste)
* Update Polish translation (by Grzegorz Karpowicz)
* Update Dutch translation (by Cris)
* Translation updates for Tajik Language (by Victor Ibragimov)
* Update belarusian translation (by Maksim Tamkovic)
* Use the native OS dialog to save articles, store the save location in a config
* Mac-specific: Implement scanning under Mac OS X (issue #129)
* Mac-specific: Implement hotkeys under Mac OS X (issue #129)
* Disable clipboard change tracking for Windows and MacOS
* Add language name to "Wiktionary" name for AARD dictionaries (issue #244)
* Add language name to "Wikipedia" name for AARD dictionaries (issue #244)
* Mac-specific: Interaction with Mac OS application menu (issue #255)
* Fixed #254: Mac OS X: TranslateBox alignment issues
* Add some more encodings for online dictionaries (issue #252)
* Fix link handling in Aard dictionaries (issue #243)
* Handle Stardict resources in zip archive (issue #99)
* Lingoes theme/style (by anion23)
* Another lingoes style. The previous one is renamed to Lingoes-Blue
* Added a new built-in style 'Modern' (Prefs->Interface->Display Style->Modern)
* Increase the main icon from 24x24 to 32x32 size (issue #183)
* Fixed #239: Couldn't play sounds via some external programs on Windows
* Handle dictzip errors without program termination (Fix issue #207)
* Set the minimum zoom level from 0.7 to 0.1
* Fixed #237: Proper dictionary title (DICT format)
* Add Lojban language code (issue #233)
* Fixed #232: history pane doesn't retain cleared state after restarting goldendict
* Handle article decoding errors for Aard dictionaries
* Fixed #225: Tiny print preview window in Windows 7
* Synchronize dicionary icons size in popup and main windows (issue #168)
* Save images and sounds via context menu (issue #223)
* Clear dictionaries lists before dictionaries rescan
* Support for external css in Stardict dictionaries with html output format
* Do not resize vertically the scan pop-up's translate box
* Fixed #221: The words list is not the top panel (on Linux)
* Update Russian translation
* Update Argentinian Spanish translation
* Updated French translation
* Update Brazilian Portuguese translation by MCHAL, closes #234
* Updated Greek translation by jennie
* Update belarusian translation
* Korean localization by panho10
* Updated Korean translation by Panho Ku
* Tajik Language Updates
* Update Slovak translation
* Dutch localization (by Cris)


## **GoldenDict 1.0.1-581-g757ad64**

Date: ***14 February 2013*** 

[Download Universal version (32-bit and 64-bit Intel, no PPC support)](http://www.mediafire.com/?81kg5fzima0m3kb)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>Qt 4.8.1</font>** libs.
[Read the forum for more info about these builds and known issues particular to the Mac OS X version](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Make the popup window more compact by reducing margins and spacing to 3px
* Fixed #169: Cannot deselect the article when 'select word' by single click is enabled
* Fixed #176: Menu button is not centered when toolbar is vertically positioned
* Fixed #188: Switching the UI mode should focus the translate line and update it
* Properly restore main window maximized state when it activated through tray icon
* Fixed #191: New UI in the scan popup, replace 3 separate widgets with the translate box
* Win-specific: Properly scan right-to-left words in GD window
* Fixed #192: Dynamically adjust the suggestion list in the new UI
* Win-specific: Properly save/restore main window configuration when it maximized
* Don't show welcome page header in window title (issue #195)
* Custom icon support for babylon and dictd dictionaries
* Custom icon support for Sound dir dictionaries
* Periodical save of history (issue #209)
* Windows switching under Ubuntu Unity (issue #204)
* Mac-specific: BGL dictionaries under Mac OS X (issue #128)
* Update Russian translation
* Added French Translation
* Update Argentinian Spanish translation
* Update Lithuanian translation
* Update Belarusian translation
* Update Ukrainian locale


## **GoldenDict 1.0.1-501-g0040469**

Date: ***19 January 2013*** 

[Download Universal version (32-bit and 64-bit Intel, no PPC support)](http://www.mediafire.com/?e9yv77fcb5l5hw4)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>Qt 4.8.1</font>** libs.
[Read the forum for more info about these builds and known issues particular to the Mac OS X version](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Sorting in dictionaries list
* Refactor auto groups creation
* Handle decoding errors in some bgl dictionaries
* Tooltips for groups tabs
* Updated UI: Browser-like interface vs search in the sidebar
* "Back" and "Forward" buttons in scan popup window
* Tweaked content margins for dictsPane
* Focus GoldenDict window after restoring it from tray by hotkey under Ubuntu (issue #95)
* Implemented "Always on Top" functionality
* Added a new "Menu Button" when the main menubar is hidden
* Added shortcuts for the both sidepanels (Ctrl+S for search, Ctrl+R for results navigation)
* Quick search/filter for dictionary names in settings (Dictionaries and Groups tabs)
* Middle-click over tab must close tab
* Better keyboard support in Dictionaries tab
* History Pane rewrite
* Handle big entries in bgl
* Update Russian translation
* Add Aymara translation by Amos Batto
* Update Argentinian Spanish translation
* Update Lithuanian translation
* Update Italian translation
* Update Brazilian Portuguese translation by MCHAL
* Add belarusian translation
* Handle "dict" attribute in "ref" tag for dsl dictionaries
* Show target dictionary name in status line if link points to other dictionary
* Handle "^~" combination in dsl dictionaries
* Custom icons for .zips and .lsa
* Custom icons for websites
* Avoid duplicates in dictionaries list
* Images size limit for dsl dictionaries
* Custom icons for external programs
* Custom icons for morphology dictionaries
* Switch user styles on-the-fly


## **GoldenDict 1.0.1-367-ga33f037**

Date: ***24 November 2012*** 

[Download Universal version (32-bit and 64-bit Intel, no PPC support)](http://www.mediafire.com/?u8h51l69vt7xbn0)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>Qt 4.8.1</font>** libs.
[Read the forum for more info about these builds and known issues particular to the Mac OS X version](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix crash in some cases after new group adding
* Wiki images fix
* Some more encoding in bgl (issue #53 again)
* Show description for bgl dictionaries
* Fix some bgl indexing error
* Show more info for babylon, stardict, aard dictionaries (issue #91)
* Replace html tags in "copyright" field for bgl dictionaries (issue #137)
* Try to fix rare errors with articles corruption
* Handle insided cards in dsl dictionaries
* Win-specific: Play sounds via Bass library
* update Russian translation
* Fix sound files search in .zips
* Whitespaces between xdxf tags
* Avoid Qt 4.8 tabs bug in "Groups" dialog
* Win-specific: Update third-party libraries to last official version
* Tajik Language Updates
* Dictionary bar icons size when small icons selected
* Transcriptions in BGL dictionaries (Issue #121)
* Update history when clicking links on page (issue #120)
* Lost some settings when "Options" dialog called (issue #135)
* Some encoding in BGL (goldendict.org/forum/viewtopic.php?f=6&t=1222)
* Some more encoding in BGL (issue #53, goldendict.org/forum/viewtopic.php?f=5&t=1535)
* Prevent some potential crashes on broken bgl


## **GoldenDict 1.0.1-333-g8e4b384**

Date: ***07 October 2012*** 

[Download Universal version (32-bit and 64-bit Intel, no PPC support)](http://www.mediafire.com/?c85ye5gnx6pd355)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>Qt 4.8.1</font>** libs.
[Read the forum for more info about these builds and known issues particular to the Mac OS X version](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Show information about a dictionary on right mouse click in "Found in" pane
* Win-specific: Show translation in popup window instead of sending word to GD main window while scanning GD main window
* Add "Dictionary info" item to dictionary bar context menu
* Own muted dictionaries list for each group
* Add option for word selection by single mouse click
* Dictionary bar solo mode: Ctrl+click turn on all dictionaries, Shift+click restore previous state
* Fix autoplay of some audiolinks
* "Sound" button on toolbar always play first obtained sound
* Support sound packs in zip archive (.zips)
* Add Alt+PgDown/PgUp shortcuts to select next/previous group
* Remove redundant spaces while translating clipboard
* Update Russian translation


## **GoldenDict 1.0.1-313-g83bdb1d**

Date: ***24 September 2012*** 

* [Download Universal version (32-bit and 64-bit Intel, no PPC support)](http://www.mediafire.com/?zc7wll2pldmlqlf)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>Qt 4.8.1</font>** libs.
[Read the forum for more info about these builds and known issues particular to the Mac OS X version](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Add shortcut for show/hide history
* Import history from file
* Allow to turn on/off history in preferences
* Add word to history through context menu
* Close popup menus when ScanPopup window closes
* Adjust dictionary indexing
* Show/hide optional parts of articles (DSL dictionaries only)
* Support 64-bit index in AARD dictionaries
* Win-specific: Scan popup now work in GoldenDict article tabs
* Ctrl(Shift)+Click on "Found in dictionaries" pane do same action as on dictionary toolbar
* Update Russian translation

**Note:**
Please test and report any found errors/problems in our [issue tracker](https://github.com/goldendict/goldendict/issues).
Before reporting bugs, please [check the forum for well-known issues that are particular to this Mac OS X build](http://goldendict.org/forum/viewtopic.php?f=4&t=1933).

