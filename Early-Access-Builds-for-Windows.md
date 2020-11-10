### **<font color=#FF0000>DISCLAIMER</font>**: The builds listed on this page are EARLY ACCESS or RELEASE CANDIDATE builds, not the final releases.

Please file all the found issues in the official [GoldenDict issue tracking page](https://github.com/goldendict/goldendict/issues), or submit a [pull request](https://github.com/goldendict/goldendict/pulls) if you have a fix available.

General questions should be asked on the [official GoldenDict forum](http://goldendict.org/forum/).

## **++OCR personal build**

Date: ***10 November 2020*** 

[Qt 5.9.9-msvc2019-based 64-bit build (bz2)](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-Qt-5.9.9-msvc-16.7.6-x64.tar.bz2)  
[Qt 5.9.9-mingw32-based 32-bit build (bz2)](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-Qt-5.9.9-mingw-gcc10-x86.tar.bz2)  
[Qt 4.8.7-msvc2019-based 32-bit build (bz2)](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/GoldenDict-Qt-4.8.7-msvc-16.7.6-x86.tar.bz2)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT libs, except that VC redist [x64](https://aka.ms/vs/16/release/vc_redist.x64.exe) or [x86](https://aka.ms/vs/16/release/vc_redist.x86.exe) is required by [msvc2019](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) version and should be installed first.  
Optional: If you need to support all/other ocr languages, extra/full language-pack of the ocr-engine is needed and the data-path which ocr-engine used to load language data should be reset to your language-pack dir --- download and Install/unpack OCR libraries, open GoldenDIct's **Preference** dialog and swich to the page of **OCR Popup**, select an OCR-Engine  and set the data path by clicking the button next to the Engines' List, then select module language(s) for the engine: 
>**Nicomsoft** OCR Full (84 MB)  [x64](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/ns_ocr_x64.7z) or [x86](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/ns_ocr_x86.7z) \ [**tessdata fast**](https://github.com/nonwill/nwDeployed/releases/download/GoldenDict%2B%2BOCR_2A16_20201111/tessdata_fast.7z) (273 MB)  

Most interesting changes (different from official), please refer to: [Early-Repo](https://github.com/nonwill/goldendict/commits/master) and [Readme](https://nonwill.github.io/post/goldendict/)
 
## **1.5.0-RC2-372-gc3ff15f**

Date: ***27 April 2019*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-372-gc3ff15f_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-372-gc3ff15f_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-372-gc3ff15f-Install.exe/download)  

[Qt 5.12.3-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-372-gc3ff15f_%28QT_5123%29.7z/download)  
[Qt 5.12.3-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-372-gc3ff15f_%28QT_5123%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.12.3</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix one more crash under Qt 5.12
* XDXF: A little more handling for <ex> tag (issue #1135)
* Support "[!a-x]" like construction while handling wildcards via QRegularExpression
* Use QRegularExpression instead of QRegExp in dictionary headwords dialog under Qt 5.12 and later
* Fix some more possibly crashes with Qt 5.12
* Win-specific: Fix possibly crashes after dictionaries initialization
* Fix save/restore geometry for some dialogs under Qt 5.12
* Safety menu sequence in dictionaries order window (by fixes)

## **1.5.0-RC2-359-g9bae6d2**

Date: ***16 March 2019*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-359-g9bae6d2_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-359-g9bae6d2_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-359-g9bae6d2-Install.exe/download)  

[Qt 5.12.1-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-359-g9bae6d2_%28QT_5121%29.7z/download)  
[Qt 5.12.1-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-359-g9bae6d2_%28QT_5121%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.12.1</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Wiki: Fix urls in "srcset" attribute (issue #1096)
* Don't expand symlinks while load dictionaries
* Win-specific: Add global hotkeys handling via low-level keyboard hook
* Fix behavior while words list font resizing (issue #1109)
* Fix some crashes (issue #1076)
* Zim, Aard: Fix language recognition from three-letter codes
* DictD: Fix dictionary name recognition for dictionaries from freedict.org (issue #1075)
* DICT servers: Fix authentication (by Nikolay Korotkiy)
* Request MIME type from DICT server (by Nikolay Korotkiy)
* Favorites: Fix blocking of illegal move operations for Qt4 (issue #1059)
* Full-text search: handle <q> tag as words break
* Full-text search: handle more block tags
* Full-text search: <hN> tag as line break
* Handle %GDWORD% template while calling external editor
* Mdx: Fix some extra anchors for Qt5-based build
* Add option to ignore diacritics while articles search
* Show #link as a tooltip instead of empty "Definition: " (by Igor Kushnir)
* Update help system
* Lupdate all translations, update Russian translation
* Updated Finnish translations (by Nikolay Korotkiy)
* Update Italian translation by Daniele Di Pisa
* Update Simplified Chinese translation (by Boyuan Yang)
* Update zh_TW.ts (by kyleskimo)

## **1.5.0-RC2-311-g15062f7**

Date: ***02 June 2018*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-311-g15062f7_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-311-g15062f7_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-311-g15062f7-Install.exe/download)  

[Qt 5.9.5-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-311-g15062f7_%28QT_595%29.7z/download)  
[Qt 5.9.5-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-311-g15062f7_%28QT_595%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.9.5</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Hunspell: Fix handling of some dictionaries format (issue #1021)
* DICT servers: Fix handling of multi-line phonetics (issue #1016)
* Add a shortcut to focus scan popup's article view (by Igor Kushnir)
* Programs: Handle BOM's for UTF-8 and UTF-16 encoding in programs output (issue #1003)
* Improve X11 autostart behavior (by Igor Kushnir)
* Fix autostart bug (by fixes)
* Linux-specific: Add an option to disable scan popup inside Goldendict (by Igor Kushnir)
* add possibility to use icon from system theme for tray icon (by Mohammadreza Abdollahzadeh)
* Allow customizing unpinned scan popup window flags on X11 with Qt5 (by Igor Kushnir)
* Full-text search: Allow ignore diacritics while search
* Mdx: Fix resource files indexing (issue #971)
* Add ".webm" extension to known video types
* Add QMediaPlayer internal player back end (Qt5 only) (by Igor Kushnir)
* Implement "inactive dictionaries" feature for all groups (issue #984)
* Save popup window configuration without it destroying
* Refactor quit/end-of-session handling
* Save Favorites inside commitData()
* Run a single external audio player process at a time (by Igor Kushnir)
* Update help system
* Lupdate all translations, update Russian translation
* Update zh_CN translation. (by Boyuan Yang)

## **1.5.0-RC2-254-gbd95948**

Date: ***24 March 2018*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-254-gbd95948_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-254-gbd95948_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-254-gbd95948-Install.exe/download)  

[Qt 5.6.3-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-254-gbd95948_%28QT_563%29.7z/download)  
[Qt 5.6.3-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-254-gbd95948_%28QT_563%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.3</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Hunspell: Strip comments while search base form of word
* DSL: Warnings about unknown and unfinished tags
* Increase limit of node elements while build index
* A little optimization of read data from network
* Wiki: Fix handling of url's without urls scheme
* Wiki: Fix parsing of "audio" tags (issue #967)
* DSL: Expand tildes while full-text search
* Full-test search: Use dictionary-specific articles sorting while search
* Zim: Sort articles by cluster number while full-text indexing
* Zim: Add some caching for multi-elements clusters
* Update lzma library to version 5.2.3
* Full-text search: A little code optimization
* Full-text search: A little optimization for memory allocation
* Full-text search: More fast interrupt of search
* Slob: Fix threads synchronization while full-text indexing
* DSL: Fix full-text indexing for case of unsorted parts in headword
* Fix comments stripping while CSS isolation
* Qt5: Use QRegularExpression instead of QRegExp in many cases
* Use Alt+LClick in the "Found in Dictionaries" pane as LClick in the Dictionaries bar
* Wiki: Fix work with headwords containing the '+' sign
* Fix subpage links in MediaWiki (by Igor Kushnir)
* Fix one warning in log
* Win-specific: Update libz library to version 1.2.11
* Update help system
* Update zh_TW.ts (by kyleskimo)

## **1.5.0-RC2-209-gfe9312e**

Date: ***10 December 2017*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-209-gfe9312e_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-209-gfe9312e_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-209-gfe9312e-Install.exe/download)  

[Qt 5.6.3-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-209-gfe9312e_%28QT_563%29.7z/download)  
[Qt 5.6.3-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-209-gfe9312e_%28QT_563%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.3</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Update libao library to version 1.2.2
* Remove item from Favorites if one already exist while click on star button in main window
* Fix "Add to Favorites" icon changing
* Append "Add to favorites" action to tabs context menu
* DSL: Write information about orphan strings to log file while indexing
* Add config file parameter to limit headwords number to expand multi-word headwords while indexing (issie #914)
* Change "Add to Favorites" icon if headword is already presented in Favorites
* Stardict(html): Add partial support for "audio" tag
* GLS: Add partial support for "audio" tag
* Speeding-up CSS parsing for big one-line ones
* Update .css parsing for rules isolation
* Update help system
* Lupdate all translations, update Russian translation
* Update Italian translation by Daniele Di Pisa

## **1.5.0-RC2-188-g801ab72**

Date: ***06 October 2017*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-188-g801ab72_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-188-g801ab72_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-188-g801ab72-Install.exe/download)  

[Qt 5.6.3-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-188-g801ab72_%28QT_563%29.7z/download)  
[Qt 5.6.3-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-188-g801ab72_%28QT_563%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.3</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* DSL: Trim whitespaces while replace tilde
* Update data for OpenCC library
* A little refactor for show/hide completion list in the translate box
* Forvo: order pronunciations by rate, high rated first (by Nikolay Korotkiy)
* Fix headwords search for case of wildcard in the first position
* Stardict: format output of Powerword dicts (by zarelaky)
* Fix full-text search for case of partially matched sequence
* Update zh_TW.ts (by kyleskimo)
* Complete zh_CN translation (by Boyuan Yang)

## **1.5.0-RC2-170-g4c1dd16**

Date: ***29 Jule 2017*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-170-g4c1dd16_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-170-g4c1dd16_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-170-g4c1dd16-Install.exe/download)  

[Qt 5.6.2-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-170-g4c1dd16_%28QT_562%29.7z/download)  
[Qt 5.6.2-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-170-g4c1dd16_%28QT_562%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.2</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix possible overlap in built-in article-style.css (issue #832)
* DSL: Handle round brackets while full-text search
* Add option to ignore words order while full-text search
* Increase number of visible items in groups combobox (issue #758)
* ScanPopup: Change font size for translate line and word list synchronously with main window
* ScanPopup: Add button to stay over all other windows (issue #659)
* Slob: Increase scale for MathJax SVG and HTML-CSS output
* Slob: Fix handling of some TeX equations via mimetex.cgi (issue #657)
* Dsl: Add support for "#SOUND_DICTIONARY" directive
* Update iconv library to version 1.15
* Lupdate all translations, update Russian translation
* Update help system

## **1.5.0-RC2-152-gecdec2b**

Date: ***08 Jule 2017*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-152-gecdec2b_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-152-gecdec2b_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-152-gecdec2b-Install.exe/download)  

[Qt 5.6.2-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-152-gecdec2b_%28QT_562%29.7z/download)  
[Qt 5.6.2-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-152-gecdec2b_%28QT_562%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.2</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Bgl: Fix conversion for Eastern European encoding
* Update hunspell library to version 1.6.1
* Update libtiff to version 4.0.8
* Dsl: Allow dsl tags before subcard '@' sign
* Dsl: Handle unescaped '@' symbols
* Fix some log messages
* Fix wildcards search for very short dictionaries
* Fix displaying of some interface styles

## **1.5.0-RC2-135-g58e41fe**

Date: ***17 June 2017*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-135-g58e41fe-Install.exe/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-135-g58e41fe_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-135-g58e41fe-Install.exe/download)  

[Qt 5.6.2-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-135-g58e41fe_%28QT_562%29.7z/download)  
[Qt 5.6.2-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-135-g58e41fe_%28QT_562%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.2</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix stray main menu activation when Alt+D is pressed while translate line already have focus
* Full-text search: Fix search of headwords with quotes
* Stardict: Fix handling of some HTML attributes in the upper case (issue #846)
* Add tooltips to word list in search pane
* Fix some "incorrect sRGB profile" warnings in log
* Preserve dictionaries order while add several dictionaries to group
* Add option for turn on/off confirmation for favorites items deletion
* Add "Add to Favorites" button to scan popup window
* Add "Favorites" feature
* Xdxf: Fix empty tags conversion
* A little optimization for resources search
* Refactor resource downloading
* Add "gdvideo://" scheme to saved resources
* Don't show "failed to download" error message while saving resources like "gdau://search/..."
* Fix handling of .zips files
* For full-text search in article disable "Next" button if only one match found
* Add support for split zip files
* Don't show some context menu items for selection with spaces only
* Update help system 
* Lupdate all translations, update Russian translation
* Update lt_LT.ts (by embar-)
* locale: complete zh_CN translation. (by Boyuan Yang)

## **1.5.0-RC2-85-g473cb2b**

Date: ***31 March 2017*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-85-g473cb2b_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-85-g473cb2b_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-85-g473cb2b-Install.exe/download)  

[Qt 5.6.2-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-85-g473cb2b_%28QT_562%29.7z/download)  
[Qt 5.6.2-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-85-g473cb2b_%28QT_562%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.2</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Add support for GLS (Babylon source) format
* Websites: Fix custom icons
* Websites(Qt 5.2+): Ignore X-Frame-Options header like in Qt 4.x
* Slob: Fix handling of links to external resources
* Send image to external viewer by double click
* Add command line parameters "--group-name" and "--popup-group-name"
* Add option to enable/disable search via synonyms
* Qt5: Fix retrieving words with '%' char
* DSL: Handle "id" and "name" attributes in "lang" tag
* MDict: Fix handling of links with '/' symbol (issue #771)
* Lupdate all translations, update Russian translation
* Updated Tajik Translation (by Victor Ibragimov)
* Update lt_LT.ts (by embar-)
* Add Esperanto translation (by Nikolay Korotkiy)
* Add Finnish translation (by Nikolay Korotkiy)
* Update Italian translation (by Daniele Di Pisa)

## **1.5.0-RC2-36-gc689487**

Date: ***27 October 2016*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-36-gc689487_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-36-gc689487_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-36-gc689487-Install.exe/download)  

[Qt 5.6.2-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-36-gc689487_%28QT_562%29.7z/download)  
[Qt 5.6.2-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-36-gc689487_%28QT_562%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.2</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Win-specific: Update OpenCC library
* MDict: Fix handling of external links to images (issue #761)
* Slob: Handle some more TeX commands which don't supported by mimetex.cgi
* Slob: Fix TeX equations handling via mimetex.cgi for latest Wiki's
* Fix display of abbreviations contained '-' character
* Win-specific: Fix reading of uncompressed text format files larger then 2 Gb
* Websites: Fix some encoding recognition errors when compiled with Qt 4.x
* DSL: Handle relative links to local file in [url] tag
* Epwing: Handle one more exception while open dictionary
* Ignore SSL error while loading resources
* Update zh_TW.ts (by kyleskimo)
* Update lt_LT.ts (by embar-)

## **1.5.0-RC2-21-gdb6f369**

Date: ***24 June 2016*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-21-gdb6f369_%28QT_486%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-21-gdb6f369_%28QT_486%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-21-gdb6f369-Install.exe/download)  

[Qt 5.6.1-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2-21-gdb6f369_%28QT_561%29.7z/download)  
[Qt 5.6.1-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2-21-gdb6f369_%28QT_561%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.1</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Slob: Fix decompressing of data in bzip2 format
* Websites: Add alternative loading method
* Wiki: Fix some image urls
* XDXF: Fix reading for non-Latin charactera while compiled with Qt 5.x
* Fix crash while wildcard search in empty dictionaries
* Epwing: Fix some images handling while compiled with Qt 4.x (issue #707)
* Stardict: Fix dictionary description handling
* Fix case of unclosed <span> tags in articles
* Fix links with anchor while save article to file
* MDict: Fix handling of anchors like "<a id="xxx">
* Update help files
* Lupdate all translations, update Russian translation

## **1.5.0-RC2**

Date: ***01 May 2016*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC2-Install.exe/download)  

[Qt 5.6.0-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC2_%28QT_560%29.7z/download)  
[Qt 5.6.0-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC2_%28QT_560%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.0</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Bump version to 1.5.0-RC2
* Initialize string for full-text search by value from main window translate line
* Change MDict icon from MDict 2.0 (by Purling Nayuki)
* Fix crash at quit while some network queries still active
* Update OpenCC library to last git version
* Use own isspace() implementation in all places
* Stardict: Handle urls in .css like in .mdx
* MDict: Fix handling of urls with "data" URI scheme in .css (issue #687)
* DictD: Fix handling of some links

## **1.5.0-RC-533-g5ff9838**

Date: ***09 April 2016*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-533-g5ff9838_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-533-g5ff9838_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-533-g5ff9838-Install.exe/download)  

[Qt 5.6.0-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC-616-g5731349_%28QT_560%29.7z/download)  
[Qt 5.6.0-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC-616-g5731349_%28QT_560%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.0</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Dict servers: Fix handling of some links
* Win-specific: Update FFMpeg libraries
* MDict: Handle local url's in loaded .css
* Stardict: Tune links handling in CSS
* Fix anchor handling in Qt 5 builds
* Fix LangCoder for three characters language codes
* MDict: One more fix for script handling

## **1.5.0-RC-524-g5ac2871**

Date: ***26 March 2016*** 

[Download (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-524-g5ac2871_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-524-g5ac2871_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-524-g5ac2871-Install.exe/download)  

[Qt 5.6.0-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC-604-gb99a02f_%28QT_560%29.7z/download)  
[Qt 5.6.0-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC-604-gb99a02f_%28QT_560%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.6.0</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Stardict: Handle links with anchors for "sametypesequence=h" format
* MDict: Fix some scripts handling
* Stardict: Handle local url's in loaded .css
* Use locale- and platform-dependent comparison when sorting dictionaries (issue #676)
* Fix compilation with last FFMpeg versions (issue #673)
* Increase upper limit of the history size (issue #667)
* Fix bug in full-text search in "RegExp" mode
* Win-specific: Update OpenCC library

## **1.5.0-RC-517-g38adb08**

Date: ***19 December 2015*** 

[Download (7z)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-517-g38adb08_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-517-g38adb08_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-517-g38adb08-Install.exe/download)  

[Qt 5.5.1-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC-594-gb1f4795_%28QT_551%29.7z/download)  
[Qt 5.5.1-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC-594-gb1f4795_%28QT_551%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.5.1</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Slob: Fix some parsing errors (issue #648)
* Slob: Handle some TeX commands which don't supported by mimetex.cgi (issue #649)
* A little update of help files
* Prevent lost focus on main tab widget when close tab
* Aard: Handle inter-article anchors
* Show now indexing for full-text search dictionary name in status line (issue #640)
* Wiki: Handle inter-article anchors
* MDict: Fix links handling
* Slob: Handle inter-article anchors
* MDict: Handle inter-article anchors
* Lupdate all translations, update Russian translation

## **1.5.0-RC-496-g8ac7edd**

Date: ***16 October 2015*** 

[Download (7z)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-496-g8ac7edd_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-496-g8ac7edd_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-496-g8ac7edd-Install.exe/download)  

[Qt 5.5.1-based build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/GoldenDict-1.5.0-RC-565-ge24de4d_%28QT_551%29.7z/download)  
[Qt 5.5.1-based 64-bit build (7z)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/Qt5-based/64bit/GoldenDict-1.5.0-RC-565-ge24de4d_%28QT_551%29%2864bit%29.7z/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** (or QT **<font color=#FF0000>5.5.1</font>**) libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Limit headword length in article context menu
* Win-specific: Modify global hotkeys handling.
* MDict: Support encrypted keyword index (by Zhe Wang)
* Allow search of audio files in sound dictionaries for Xdxf and Stardict-xdxf dictionaries
* Wiki: Fix some links handling (issue #615)
* XDXF: Fix handling of "revision" attribute and "iref" tag
* Fix internal links conversion for saving mode "html only"
* Convert internal links while saving article to html
* more accurate hebrew character translation (by gnudles)

## **1.5.0-RC-482-g8717a56**

Date: ***25 June 2015*** 

[Download (7z)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-482-g8717a56_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-482-g8717a56_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-482-g8717a56-Install.exe/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* MediaWiki engine: Fix resource urls for SSL connection (issue #609)
* Zim: Fix links with char '/'
* Block "Preferences" dialog shortcuts inside hotkey input lines (fix issue #589)
* DSL: Fix escaped symbols handling in <<...>> tag
* Fix crash if configuration saving failed
* Show headwords from dictionaries setup dialog in modal mode
* Zim: Ignore "background-color" style attribute in "body" tag
* Replace reserved characters when make filename to save article
* Update Vietnamese translation for GoldenDict 1.5 (by Tran Dinh Anh Tuan)
* Update French translation (by VirtualTam)

## **1.5.0-RC-468-gb19df25**

Date: ***13 March 2015*** 

[Download (7z)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-468-gb19df25_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-468-gb19df25_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-468-gb19df25-Install.exe/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* DictServers: Show server database list in the dictionary info window
* Refactor of expressions search via morphology suggestion
* DictD: Fix some dictionary descriptions
* Wiki's: Ignore SSL connection errors
* Wiki's: Change default russian Wiki's url
* Stardict: Add support for Pango Markup Language (sametypesequence=g)
* Slob: A little more informative log message
* Lupdate all translations, update Russian translation

## **1.5.0-RC-459-g91bddcc**

Date: ***9 February 2015*** 

[Download (7z)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-459-g91bddcc_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-459-g91bddcc_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-459-g91bddcc-Install.exe/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Slob: Fix indexing for full-text search
* Slob: Support handling of TeX format formulas via mimetex.cgi
* Slob: Add some log message
* Add SLOB dictionaries support
* Zim: update ZimDictionary::convert(), proper display (by jjzz)
* Zim: Fix some links handling (issue #555)
* update note on required Qt version, is now 4.6 on Windows because of use of QWebElement class (by Steve J)
* Change sizing of dictionary description window in dictionaries dialog
* Stardict: Handle <br> tags in dictionary decription
* Fix unwanted re-enabling of indexing for full-text search after dictionaries rescanning via dictionaries dialog
* Update Polish translation (by Grzegorz Karpowicz)

## **1.5.0-RC-442-g83397ce**

Date: ***27 November 2014*** 

[Download (7z)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-442-g83397ce_%28QT_486%29%28Abs62%29.7z/download)  
[Download (zip)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-442-g83397ce_%28QT_486%29%28Abs62%29.zip/download)  
[Download (installer)](http://sourceforge.net/projects/goldendict/files/early%20access%20builds/GoldenDict-1.5.0-RC-442-g83397ce-Install.exe/download)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* DSL: Exclude tags [s], [url], [video], [preview] from indexing for full-text search
* Fix wiki relative image url (issue #544)
* Log warning for too long headwords while indexing
* Jump to dictionary when show word from dictionary headwords dialog
* Show dictionary icon in the dictionary information and dictionary headwords dialogs
* AARD: Fix handling of links with apostrophe inside
* DSL: Handle [video] and [br] tags
* Fix javascripts paths in mdict format aren't replaced, which leads to .js files won't be loaded (by Purling Nayuki)
* ZIPS: Fix count of file names with non-ASCII characters
* ZIP, ZIPS: Use also system locale codec to decode file names
* ZIPS: Change handling of UTF-8 encoded file names
* DSL: Fix accent tags in "<<...>>" references
* Handle "audio" tag in Wiki-dictionaries to play sounds via GD player
* Update Korean translation (by Panho Ku)

## **1.5.0-RC-424-g2f8b497**

Date: ***19 Jule 2014*** 

[Download (7z)](http://d-h.st/3iG)  
[Download (zip)](http://www.mediafire.com/download/6oau99uka5pc731/GoldenDict-1.5.0-RC-424-g2f8b497_(QT_486)(Abs62).zip)  
[Download (installer)](http://www.mediafire.com/download/1l7ievagsejcc8w/GoldenDict-1.5.0-RC-424-g2f8b497-Install.exe)  
or download from [sourceforge.net](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix play ADPCM wav files via internal player
* **Add help system**
* Allow to choose help language
* Epwing: Use libeb search engine in addition to GD index search (issue #504)
* Epwing: Create additional headwords separated by charset (issue #504)
* Fix word search in case of escaped wildcard at first position
* Dictionaries dialog: Show dictionaries number
* Dictionaries dialog: Make dictionary name field in dictionary information selectable
* Description for SDictionary dictionaries
* Fix article header in "Modern" and "Lingoes-Blue" styles for very long dictionary names
* Mac-specific: Fix for retina display
* Update Russian translation
* Update Korean translation (by Panho Ku)
* Updated French translation (by VirtualTam)
* Update lt_LT.ts (by embar)
* Update zh_TW.ts (by wlhunag)

## **1.5.0-RC-394-g141703a**

Date: ***12 June 2014*** 

[Download (7z)](http://d-h.st/GvN)  
[Download (zip)](http://www.mediafire.com/download/wbgugq84b3a4k42/GoldenDict-1.5.0-RC-394-g141703a_(QT_486)(Abs62).zip)  
[Download (installer)](http://www.mediafire.com/download/dwh80kplcl8uxbq/GoldenDict-1.5.0-RC-394-g141703a-Install.exe)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* **Add support for Epwing dictionaries**
* Fix handling of wildcard symbol at first position in search line (issue #492)
* A little change of default font size for Zim dictionaries
* Zim: Fix new format links handling
* Epwing: Map some more extra symbols
* Epwing: Fix monochrome images, use unicode symbols instead of some extra symbol images
* Epwing: Fix audio links, handling some non-standard decoration, refactor headwords retrieving
* Epwing: Fix external fonts and some headwords
* Full-text search: Fix storing enabled/disabled state (issue #489)
* Fix typo in Russian translation
* better icon path (by Virgil)
* fix icon path (by Virgil)
* Mac-specific: Fix popup window calling without modifiers pressed
* Show clang compiler version in "About" window
* Fixed activating link with <Enter>; fixed FullTextSearchDialog tab order; fixed switching between UI elements via shortcuts. (by Igor Kushnir)
* Fix typo in Rissian translation
* Add Macedonian Translation by Vladimir Gerovski
* Updated French translation: Full Text Search (by VirtualTam)
* Update zh_CN.ts (by Virgil)

## **1.5.0-RC-358-g6cb186a**

Date: ***10 May 2014*** 

[Download (7z)](http://d-h.st/DoU)  
[Download (zip)](http://www.mediafire.com/download/do1w4tbcs303tji/GoldenDict-1.5.0-RC-358-g6cb186a_(QT_486)(Abs62).zip)  
[Download (installer)](http://www.mediafire.com/download/hh2yg2119gep8ah/GoldenDict-1.5.0-RC-358-g6cb186a-Install.exe)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.6</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* **Implement full-text search**
* **DICT protocol support**
* Scan popup: Fix filling of suggestion list when muted dictionaries are presented
* Decrease minimal size of the popup window
* Full-text search: Fix retrieving of some headwords for BGL dictionaries
* Full-text search: Special handling for CJK chars
* Win-specific: Rebuild third-party libraries with [Qt 4.8.6 toolchain](http://download.qt-project.org/development_releases/prebuilt/mingw_32/i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z)
* Linux-specific: Update readme.md
* DICT servers: Add search strategy choose
* Add icon for text-to-speech sources tab
* Full-text search: A little faster search in DSL dictionaries
* A little refactoring of wildcards in the input line handling
* Fix rare and strange crash in modern UI
* A little tuning of interface
* Some more errors handling
* DSL: Fix headwords normalizing
* DSL: Fix case of several headwords per one insided card
* A little refactoring of keys handling (old solution don't work correctly in Qt5)
* Don't create new empty tab on double click outside the tab bar
* Full-text search: Highlight of the search results
* Fix some crashes
* A little improvement of regexp for html tags stripping
* Dsl: A little improve of unmatched tags diagnostic
* Add full-text search tuning tab to preferences dialog
* Lupdate all translations, update Russian translation (by Abs62)
* Updated French translation: Dialog, Proxy (by VirtualTam)
* Update lt_LT.ts (by embar-)
* Update romaji.cc (by bkt92)
* Tajik Translation updated (by Victor Ibragimov)

## **1.5.0-RC-293-g75ed194**

Date: ***12 April 2014*** 

[Download (7z)](http://d-h.st/7VG)  
[Download (zip)](http://www.mediafire.com/download/6xe1alzb118mxai/GoldenDict-1.5.0-RC-293-g75ed194_(QT_485)(gcc_481)(Abs62).zip)  
[Download (installer)](http://www.mediafire.com/download/vmorneshnh4jqhr/GoldenDict-1.5.0-RC-293-g75ed194-Install.exe)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* BGL: Fix "width" attribute handling (issue #462)
* Fix history saving while system shutdown
* Fix dictionary headwords dialog calling from dictionaries list if filter string is not empty
* Add proxy authentication dialog
* Add system proxy choose in preferences
* Win-specific: Fix initialization
* Win-specific: ScanPopup: Don't use unsupported word retrieving methods for GD own windows
* Adjust back/forward buttons icon for right-to-left window layout
* Show description for DictD dictionaries
* Fix case of non-ASCII symbols in path for sound directories
* Turn off dynamic sorting in headwords dialog (it is a little faster in some cases)
* Fix search for escaped wildcard symbols in the input line
* Escape wildcard symbols when headword is transferred to the input line from dictionary headwords dialog
* Win-specific: ScanPopup: Fix GD main window scanning under Win7+
* Win-specific: ScanPopup: Fix RTL strings scanning
* Update Russian translation (by Abs62)
* Add Persian translation by Noori
* Updated French translation: headwords section (by VirtualTam)
* Update lt_LT.ts (by embar-)

## **1.5.0-RC-264-g53d1bdd**

Date: ***14 March 2014*** 

[Download (7z)](http://d-h.st/lfK)  
[Download (zip)](http://www.mediafire.com/download/xw480f5j9h5h1j4/GoldenDict-1.5.0-RC-264-g53d1bdd_(QT_485)(gcc_481)(Abs62).zip)  
[Download (installer)](http://www.mediafire.com/download/lsaanu3s33r3z51/GoldenDict-1.5.0-RC-264-g53d1bdd-Install.exe)  

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* **Allow wildcards in the input line (issue #24)**
* Fix set of symbols [...] handling in the input line
* **Show all headwords for selected dictionary**
* Add Ctrl+D shortcut to switch to dictionary headwords dialog
* Add show all groups button to groups dialog
* Sort headwords list in dictionary headwords dialog by current locale rules
* Call dictionary headwords dialog via context menu of dictionaries bar and dictionaries list
* DSL: Strip unsorted parts in links to insided cards
* Limit maximum small icon size to 21 pixel (standard icon size for Lingvo dictionaries) (issue #441)
* Mac-specific: Change window flags for scan popup window (issue #434)
* Show native identifiers for key modifiers
* Update Russian translation

## **1.5.0-RC-241-gac84a73**

Date: ***12 February 2014*** 

[Download (7z)](http://d-h.st/M3B)  
[Download (zip)](http://www.mediafire.com/download/9gttb42obubli4e/GoldenDict-1.5.0-RC-241-gac84a73_(QT_485)(gcc_481)(Abs62).zip)  
[Download (installer)](http://www.mediafire.com/download/ofq10tftbk1ysln/GoldenDict-1.5.0-RC-241-gac84a73-Install.exe)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Handle 1-bit black/white TIFF images without photometric interpretation tag
* Don't jump to dictionary when new page opens in background
* Sound directories: Show file names with extension if short name corresponds more than one file
* Zips: Search sounds both by short and full name (filename with/without extention)
* Zips: Strip spaces at the end of sound name
* Win-specific: ScanPopup: Fix console windows scanning under Windows 8.1
* Handle some touch screen gestures in scan popup window
* Handle some touch screen gestures in article view window
* Win-specific: ScanPopup: Fix some invalid results while scanning in 64-bit applications
* Win-specific: Fix crash if TTS interface is not presented in system
* Add config file option for track clipboard changes
* Don't check key modifiers for new tab when word received from scan popup window

## **1.5.0-RC-224-g8644ef0**

Date: ***25 December 2013*** 

[Download (7z)](http://d-h.st/GO6)

[Download (zip)](http://www.mediafire.com/?oob4zroo814mqvq)

[Download (installer)](http://www.mediafire.com/?1givx4lii45x4l8)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Win-specific: Refactor of main window geometry saving
* DSL: Change default for "Expand optional parts" option
* DSL: Small fix for accent color in "Lingoes-Blue" style
* XDXF: Fix show of dictionary description
* Some cosmetic in log
* Warning in log for duplicated dictionaries ID
* Log some debug messages only in debug build
* Fix logging to file UTF-8 encoded messages
* DSL: Add default color (black) for [com] tag in Lingvo style, fix colors for [*][ex] combination
* DSL: Adjust colors for [p], [ex], [*] tags
* DSL: Avoid breaking of [m] tag by closing some other tag
* Win-specific: Pass file names to hunspell library in local 8-bit encoding
* Update sk_SK.ts (by zdenop)

## **1.5.0-RC-210-gdd84c10**

Date: ***03 November 2013*** 

[Download (7z)](http://d-h.st/PvD)

[Download (zip)](http://www.mediafire.com/?8ye8vu7rm7p8g5r)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* DSL: Fix formatting in multiline tags
* DSL: Some more formatting fixes
* Win-specific: Avoid wrong mouse wheel handling in QWebView if system preferences is set to "scroll by page" (issue #385)
* Fix exception handling at article save
* Fix unhandled exceptions at resources loading
* Some more unhandled exceptions
* Update suggestion list after group content editing (issue #406)
* Update Greek translation by jennie
* Update traditional Chinese translation. Mark strings as finished (by Julian Depetris Chauvin)
* Update zh_TW.ts (by 黃文龍)
* Arabic translation of GoldenDict (by Mosaab Alzoubi)
* Add Turkmen translation by Berdy

## **GoldenDict 1.5.0-RC-177-geb6ddfe**

Date: ***23 September 2013*** 

[Download (7z)](http://d-h.st/mqk)

[Download (zip)](http://www.mediafire.com/?v04zibz2fy23yuz)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Compiler changed from gcc 4.4.0 to gcc 4.8.1. All libraries include Qt libraries now too compiled by it.
* Don't treat folders with recognized dictionary extensions as dictionaries
* Possibility to log GD console messages into file "gd_log.txt" in GD config directory. Activated by "--log-to-file" key in command line.
* Handle some unhandled exceptions, fix some crashes
* Add ZIM format support (issue #267)
* Add Swedish translation by Lakrits
* Update simplified chinese translation (by Timon Wong)
* Update Spanish from Spain translation by Carlos A. Cortijo Bon
* Update German translation by Daniel Kaneider.
* Updated Polish translation (by Grzegorz Karpowicz)

## **GoldenDict 1.5.0-RC-156-g8a20ec7**

Date: ***03 September 2013*** 

[Download (7z)](http://d-h.st/oRE)

[Download (zip)](http://www.mediafire.com/download.php?46f7tezj3uq9lko)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Some more RTL support for wordlist and history list (issue #384)
* Fixed #387: Paste word into new tab looks up ALL dics instead of currently selected group
* DSL: Tweaked the Sound icon's alignment
* Fixed #182: Provide a better Sound icon
* Added Greek Wiki and Wiktionary online dictionaries
* DSL: Add "http://" to link in [url] tag if it scheme not found
* Adjust fonts for some styles: Modern, Lingoes, Lingoes-Blue
* MDict: Fixed truncation for ASCII characters(0x20~0x30) in image urls.
* Update simplified chinese translation (by Timon Wong)
* Update Argentinian Spanish translation (by Julian Depetris Chauvin)
* Serbian translation by ozzii
* update Albanian translation by Besmir Godole
* Update Lithuanian translation (by embar-)
* Add Qt Lithuanian translation
* Update Czech translation by Vit Pelcak.
* Updated Korean localization by panho10
* Update Italian translation by Daniele Di Pisa.
* update of Slovak translation (by Zdenko Podobny)
* Update Ukrainian translation by Korostil Daniel.
* Update belarusian translation (by Maksim Tomkowicz)

## **GoldenDict 1.5.0-RC-98-g46bbe67**

Date: ***24 Jule 2013*** 

[Download (7z)](http://d-h.st/Ls3)

[Download (zip)](http://www.mediafire.com/download.php?32y560o8f289sd8)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.5</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Build with Qt 4.8.5
* Fixed #183: Provide a higher resolution main GoldenDict icon
* State the minimal required Qt version: 4.5
* Enhanced support for RTL languages in articles
* DSL: Strip comments "{{...}}" when reading file
* Refactor show dictionary info in "Groups" tab
* Properly handle non-normalized unicode headwords
* Aard: Better isolate the cards from each other; protect against broken HTML
* DSL: properly handle [m] tag
* Jump to article when double-clicking on dictinary in "Found in Dictionaries"
* Consider .ogm files as video
* Consider *.mp4 files to be video not audio
* Stop the internal audio player when the page is closed or changed
* DSL: Support video resources
* Dictd: Properly style the phonetic data and references/links
* Dictd: Support extended Dictd format (--index-keep-orig) with 4 entries in the index
* Linux: Better detection of installation prefix
* Linux: Use $PREFIX/share/goldendict for locale files per Linux conventions
* Linux: Fixed #359: Crash on Xubuntu 13.04 x64 due to XGrabKey
* Linux: Automatically add installed opendict dictionaries (/usr/share/opendict)
* Linux: Preconfigure goldendict-wordnet path (patch by Dmitry E. Oboukhov)
* Linux: Do not install anything in $PREFIX/share/app-install (patch by Dmitry E. Oboukhov)
* Linux: Remove 'Applications' category from desktop file (patch by Dmitry E. Oboukhov)
* Enhanced XDXF support (by soshial)
* Programs: Don't write word to standard input if %GDWORD% is presented in arguments (issue #351)
* Fixed a long-broken "Edit dictionary" action in the dictionary bar's context menu
* New interface preference: Context menu dictionaries limit
* Add "Edit dictionary" and "Open folder" buttons to the Dictionary Info dialog
* Win-specific: Select in Explorer the main dictionary file when opening the dictionary folder
* Reload the open tabs when groups and dictionary order is changed
* XDXF: Fix some tags handling (issue #349)
* Win-specific: Pass-through first part of compound hotkey
* Fixed #347: Provide Dictionary Info for the online dictionaries
* "Open dictionary folder" action in context menu (issue #344)
* Update Russian translation (by Abs62)
* Updated French translation (by VirtualTam)
* Update belarusian translation (by Maksim Tomkowicz)
* Update Simplified Chinese translation (by Timon Wong)
* Updated Dutch localization (by Cris)
* Tajik Translation Updated (by Victor Ibragimov)
* Update pt_BR.ts (by Alexandro Casanova)

## **GoldenDict 1.5.0-RC-11-g6a39192**

Date: ***08 June 2013*** 

[Download (7z)](http://d-h.st/chC)

[Download (zip)](http://www.mediafire.com/download.php?vtbkyc819gj8pzn)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Eliminate the tab scroll buttons in Preferences and Dictionaries dialogs
* Properly update the results pane when closing tabs
* Initialize ssl libraries at program start (may affect on issue #303)
* DSL: Expand headwords in subcards
* Switching to 1.5.0 version
* Win-Specific: Embed appropriate manifest.
* MDict: Fix compatibility between 32/64 bit indices (Fix #340).
* Adjusted Babylon style's Expand/Collapse buttons
* Adjust Modern and Lingoes-Blue styles to handle expand/collapse buttons better
* Allow to collapse/expand articles; auto collapse for big articles (issue #331)
* Fixed #333: Do not allow the floating elements to overflow to the other cards
* Fix pronunciation for active article (if not avaialbe, fallback to the first one)
* Show Qt version, GCC version and 32/64 bits in About dialog
* Fix crash when right clicking dicts list if scan pop is disabled
* Reload tabs content and suggestion list after dictionaries rescan (issue #330)
* Add "Inspect" action to context menu
* Fix potential crash on exit with multiple tabs opened
* Fixed #328: Eliminate partially-checked checkboxes in Pereferences
* Add an option to enable saving resource files with articles (#321)
* Fix unexpected result using QString::toStdWString() (fix #107 again, QTBUG-25536)
* Add "Copy Image" option into images context menu
* Dsl: Handle SVG images
* FFmpeg: Fix potential crash on some codecs (speex for example)
* Stardict: Isolate resources stylesheets
* Mdx: Isolate resources stylesheets (issie #290)
* Ui-Tweak: auto-fitting dict name for initializing window
* MDict: User friendly error reporting for article request
* Mac-specific: Fix hotkeys when non-english keyboard layout selected
* XDXF: Fix infinite loop for malformed files. (Issue #319)
* Fixed #314: Mac-specific: Do not enforce the default icon, allow icon customization.
* Disable the Scan Pop-up when a Preferences dialog is open
* Added an option to hide GoldenDict identification in the HTTP User-Agent headers (Issue #259).
* Add "Copy as text" feature (issue #311)
* audio: localizable error string
* Add jpg image format as an option for dictionary icons.
* MDict: Add volumes support for mdd files
* Update Russian translation (by Abs62)
* Updated Tajik Translation (by Victor Ibragimov)
* Update lt_LT.ts (by embar-)
* Update belarusian translation (by Maksim Tomkowicz)
* Updated French translation (by VirtualTam)
* Updated the Dutch localization (by Cris).
* Update Simplified Chinese translation (by Timon Wong)
* Updated Brazilian Portuguese translation by Alexandro Casanova

## **GoldenDict 1.0.1-763-g8b23f07**

Date: ***11 May 2013*** 

[Download (7z)](http://d-h.st/pGJ)

[Download (zip)](http://www.mediafire.com/download.php?hf34wo6ta6rqx54)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fixed #305: Stardict: Serious incompatibility with indentation
* Win-specific: Update zLib to last official version 1.2.8 (issue #299)
* Handle errors during configuration file loading
* Fix crashes due to deletion resources owned by QNetworkAccessManager
* Aard: a little optimization during indexing
* Mac-specific: Add headers and libraries for build under Mac OS X
* Mac-specific: Implement text-to-speech feature under Mac OS X
* Fixed #297: Regression in Lingvo style
* Mac OS: adjust the pro file to be able to build with brew
* MDict: Use reluctant matching for anchor processing
* Add internal audio player(ffmpeg/libav + libao).
* Add win libs and build scripts for libao and ffmpeg
* Better protect the visual style against broken dictionaries
* Add extension for speex encoded sounds
* MDict: Support audio links in <area> tag
* Win-specific: Fix Ctrl+C emulation pass-through in hotkey wrapper
* Win-specific: Fix Ctrl+Ins pass-through in hotkey wrapper
* MDict: handle malformed resource link without quotes
* Support large dictionary files; indexing speed improvement
* Clean-up stray <a> tags in some broken MDX dictionaries.
* Win-specific: Add volume and rate tuning for TTS, fix some errors
* MDict: ltrim unprintable characters from filename
* MDict: append orphan style in the end, related to goldendict/goldendict#271
* Fixed #271: MDict: A mechanism to clean-up invalid HTML cards
* Fix some tags handling in Aard dictionaries
* Win-specific: Add TTS support for Windows
* MDict: add unique id prefix for anchors
* Proper text color inside MDict's <a> tag
* MDict: support file URI scheme in image/css links.
* MDict: fix malformed <a> tag with name break "Modern", "Lingoes" ... style
* AARD: Don't try to read and decode too big articles, it is most likely error in dictionary
* MDict (.mdx/.mdd) format support (by Timon Wong)
* Try to load QT translation files from GD "locale" folder at first
* DSL compatibility: Enforce the example color even if the childen tags say otherwise
* DSL compatibility: a label is always of green color
* DSL compatibility: a label (text enclosed in [p] tags) is always of normal weight
* Fixed #265: Wrong dictionary info when filter is active in the Groups tab
* Update Polish translation (by Grzegorz Karpowicz)
* Update Dutch translation (by Cris)
* Update Tajik Translation (by Victor Ibragimov)
* Update belarusian translation (by Maksim Tamkovic)
* Updated French translation (by VirtualTam)
* Update simplified chinese translation (by Timon Wong)
* Update Russian translation (by Abs62)
* Update Argentinian Spanish translation (by Julian Depetris Chauvin)

## **GoldenDict 1.0.1-662-gace29d3**

Date: ***14 April 2013*** 

[Download (7z)](http://d-h.st/GkS)

[Download (zip)](http://www.mediafire.com/download.php?omwom5pspjxrk7l)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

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

[Download (7z)](http://d-h.st/ro4)

[Download (zip)](http://www.mediafire.com/download.php?090cidz97j25d77)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.4</font>** libs.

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

[Download](http://d-h.st/t4y)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.4</font>** libs.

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

## **GoldenDict 1.0.1-409-g96dfa23**

Date: ***14 December 2012*** 

[Download](http://d-h.st/zWu)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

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
* update Russian translation
* Update Argentinian Spanish translation

## **GoldenDict 1.0.1-367-ga33f037**

Date: ***24 November 2012*** 

[Download](http://www.mediafire.com/download.php?8dwgyavguzumvln)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.1</font>** libs.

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

## **GoldenDict 1.0.1-353-g521b887**

Date: ***15 November 2012*** 

[Download](http://www.mediafire.com/download.php?3pob7vg4fo6dk8j)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.1</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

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

Date: ***01 October 2012*** 

[Download](http://www.mediafire.com/download.php?v62v08dss7ga5qd)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.1</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Show information about a dictionary on rigth mouse click in "Found in" pane
* Win-specific: Show translation in popup window istead of sending word to GD main window while scanning GD main window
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

Date: ***19 September 2012*** 

[Download](http://www.mediafire.com/download.php?6q4a56yp7ifljpu)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.1</font>** libs.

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

## **GoldenDict 1.0.1-289-g0da4b83**

Date: ***09 September 2012*** 

[Download](http://www.mediafire.com/download.php?r9i4brt3wes31f9)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.1</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Fix "œ" character for French BGL dictionaries
* Support Stardict IFO file encoded with UTF-8
* Babylon .bgl: don't encode to utf-8 already encoded articles
* Fix show of abbreviations in XDXF dictionaries
* Show new translation after group changing
* Show decription for XDXF, DSL, Stardict, AARD dictionaries
* Fix keywords per one article limitation for DSL dictionaries
* Update Italian translation
* Update Tajik translation
* Update locale/zh_CN.ts
* Update Russian translation

## **GoldenDict 1.0.1-271-geaa62e6**

Date: ***19 July 2012*** 

[Download](http://www.mediafire.com/download.php?2bv288g16ty56tg)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.1</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Compiled with QT 4.8.1
* Update Turkish translation
* Update Argentinian Spanish translation
* Update Russian translation
* Update Simplified Chinese translation
* Tajik Language Support
* MRU tab switching
* Scan Popup now worked with ConEmu console emulator
* Workaround for CJK Extension B characters handling in QString::toUcs4(). Fix issue #107.

## **GoldenDict 1.0.1-239-gc81e6ca**

Date: ***3 March 2012*** 

[Download](http://www.mediafire.com/download.php?f3dk1dgx1csqqvd)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.0</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Avoid bug with tabs in Qt 4.8.0
* Large search history
* Export history to file
* Update Russian translation
* Update Lithuanian translation
* New Spanish from Spain translation
* Update Brazilian Portuguese translation
* Update Italian translation
* Support for images in Stardict dictionaries
* Support user icons for Stardict dictionaries

## **GoldenDict 1.0.1-223-g81ee55a**

Date: ***10 February 2012*** 

[Download](http://www.mediafire.com/download.php?uu4s6c6b1ml97rk)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.8.0</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Compiled with QT 4.8.0                                                       
* Support for Aard dictionaries (aar-html)                                     
* Support for Sdict dictionaries                                               
* Update Polish translation                                                    
* Support images and sounds in xdxf dictionaries                               
* Fix article count and dictionary languages presentation for xdxf dictionaries

## **GoldenDict 1.0.1-210-gfb179ac**

Date: ***26 January 2012*** 

[Download](http://www.mediafire.com/download.php?e1191fbeqf6rl9u)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.7.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* XDXF dictionaries format support
* ScanPopup in 64-bit applications
* Ignore empty lines between the list of headwords in Dsl files, as that's what Lingvo does as well.
* Fix a problem with zip archive indexing where files with similar names could clash.
* Fix wiki's audio playing
* Correct some check condition in scan libraries. Fix issue #66.
* Add Bolivian Spanish translation by Amos Batto
* Add Quechua translation by Amos Batto. Add Wiphala flag for Aymara and Quechua.

## **GoldenDict 1.0.1-198-ge0d21d6**

Date: ***23 December 2011*** 

[Download](http://www.mediafire.com/download.php?yabo5at7pv682q4)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.7.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Add Turkish translation
* Add button to scan popup window to send translated word into main window
* Add option to use main window instead of scan popup window
* Add translation of the word from command line
* Update Russian translation
* Fix hotkeys registration under Windows
* Update Lithuanian translation
* Fix some crashes in scan libraries
* Update Brazilian Portuguese translation by MCHAL
* Fix multithread exception handling

**Note:**
If you need a portable version, just create a subdir `portable` in the GoldenDict installation directory.

Please test and report any found errors/problems in our [issue tracker](https://github.com/goldendict/goldendict/issues).

## **GoldenDict 1.0.1-182-g1d399aa**

Date: ***30 October 2011*** 

[Download](http://www.mediafire.com/download.php?a10z4984rmt5e59)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.7.4</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Compiled with QT 4.7.4
* Update Argentinian Spanish translation
* Fix English lines and translations that depend on them
* Fix sync between currently active article and the "found in dictionaries" pane for web dictionaries
* Clicking on "...." in the article view's context menu opens the Results Navigation Pane (if closed and is not popup window), focuses on the next dictionary entry on it and scrolls to the next dictionary in the article view. If user is using the popup window it just scrolls to the next dictionary
* Fix problem with the initial empty untitled page having garbled encoding (affecting the translated page title)
* Regression: Fix "can't go up/down the list of suggestions" bug introduced while fixing "sync between currently active article and the 'found in dictionaries' pane for web dictionaries" bug. See other focusReasons at http://doc.qt.nokia.com/4.7-snapshot/qt.html#FocusReason-enum
* Use file names in UTF-8
* Scan libraries: fix long strings handling
* Slovak translation by zdenop
* Fix Wikipedia images loading
* Use "%APPDATA%" instead of "Application Data" for home folder
* Add check for existence of "Application Data/GoldenDict" folder in user home folder

**Note:**
If you need a portable version, just create a subdir `portable` in the GoldenDict installation directory.

Please test and report any found errors/problems in our [issue tracker](https://github.com/goldendict/goldendict/issues).

## **GoldenDict 1.0.1-145-gc5693df**

Date: ***1 September 2011*** (***<font color=#FF0000>updated</font>*** version that fixes crashes on Windows when online dictionaries are used)

[Download](http://www.multiupload.com/KFQHG2J3FF) (Tested on both Windows XP and Windows 7)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.7.3</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Scan Popup now works on IE9! (Enable ScanPopup extra technologies in Advanced options tab!).
* New menu item: Help -> Configuration Folder.
* Menubar can be hidden with Ctrl+M shortuct now.
* Hide single tab option is implemented.
* Window title now shows the current headword (the current tab name).
* New chrome-like status bar, in the main window and scan popup.
* Hovered link notifications in the status bar, just like in browsers.
* Ctrl/Shift-Click on links opens them in a new tab.
* Fix for #23: Failure to index a dictionary in UTF-8 format on Windows.
* Fixed #28: Allow adding a new tab by double-clicking the large empty space right to it.
* Add shortcuts for Previous/Next actions on Article search (Ctrl + F)
* Add "Highlight all" to Article search (Ctrl + F)
* Sync between the currently active article and the "found in dictionaries" pane.
* When the tray icon is disabled, the global hide/show shortcut should just minimize the main window.
* Make dictionary icons to have the same sizes, to avoid visual alignment problems.
* provide %GDBIG5% for websites
* StarDict parser now ignores the absence of .syn files.
* Added Apply button to the Dictionaries configuration dialog.
* Russian, Italian and Bulgarian translations updated.
* Updated iconv and hunspell libraries to the latest official versions.

**Note:**
If you need a portable version, just create a subdir `portable` in the GoldenDict installation directory.

Please test and report any found errors/problems in our [issue tracker](https://github.com/goldendict/goldendict/issues).

## **GoldenDict 1.0.1-68-g7525e45**

Date: 9 June 2011

[Download](http://www.multiupload.com/XXJOHUM0IX)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.7.3</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since the previous EA build):

* Implemented **Dictionaries Pane**, to show dicts in which results were found.
* Handling of backward and forward mouse buttons.
* Enable/disable Back and Forward toolbar buttons depending on the history.
* Translate line should select all on mouse click that brings focus.
* Don't allow navigating back to the empty initial pages.
* Add new program type - 'Prefix Match', which allows listing word matches as you type.
* Ads block feature was also blocking data URIs. For example on Google Images search.
* Additional way of showing the stress in DSL dicts: via font styles instead of accents.
* When scan pop-up button is hidden on the toolbar, hide the extra separator as well.
* Config option to make ESC minimize the main window when tray icon is totally disabled.
* Additional Hebrew support Conversions to Unicode.
* Improved Scan Popup hook libraries on Win32.

**Note:**
If you need a portable version, just create a subdir `portable` in the GoldenDict installation directory.

Please test and report any found errors/problems in our [issue tracker](https://github.com/goldendict/goldendict/issues).

## **GoldenDict 1.0.1-34-g92e2317**

Date: 29 May 2011

[Download](http://rghost.ru/8503471)

This is a **FULL** distribution of Goldendict, with all required files, libraries and localizations. Includes QT **<font color=#FF0000>4.7.3</font>** libs.

Detailed lists of changes is [here](https://github.com/goldendict/goldendict/commits/master).

Most interesting changes (since 1.0.1):

* "Enable web plugins" option under `Edit > Preferences > Network`. It allows to listen all those sound pronunciations from online dictionaries that rely on flash plugin.
* Add support for launching arbitrary executables (tts, manpages etc).
* Lots of localization changes and new localizations.
* There is now a "ESC key hides main window" option under `Edit > Preferences > Interface`.
* Pin in popup setting is now remembered on restart.
* Option to use small icons in toolbars of main window.
* Don't show duplicate articles in Bgl dictionaries.

**Note:**
If you need a portable version, just create a subdir `portable` in the GoldenDict installation directory.

Please test and report any found errors/problems in our [issue tracker](https://github.com/goldendict/goldendict/issues).