1. Install latest *GoldenDict*;
2. Download *GT-bash-client* [`master`](https://github.com/OPHoperHPO/GT-bash-client) branch as ZIP and unzip `translate.sh` file into any regular folder (I would recommend to use default *GoldenDict* dictionaries folder); 
3. Launch *GoldenDict*;
4. Go to menu *"Edit > Dictionaries..."*;
5. On "Dictionaries" window go to tab *"Sources > Program"* and click <kbd>Add...</kbd> button;
6. In new program entry row set:

| Enabled | Type | Name | Command line | Icon |
| :----: | :---- | :---- | :---- | :---- |
| ☑ (check it for enable) | Plain Text | GT: source lng > target lng (or name it as you wish)  | `bash <path_to>/translate.sh <source_lng> <new_lng> %GDWORD%` | (add link to any icon, otherwise it would be shown as "gear" icon) |

7. Click <kbd>Apply</kbd> and then <kbd>OK</kbd> buttons;
8. Now input words or text string you wish to translate into word input field and hit <kbd>Enter</kbd> key on your keyboard (until <kbd>Enter</kbd> not pressed *GoldenDict* will not execute programs);
9. That is all!

![pic.1](https://i.imgur.com/HGOnFNo.png)

If you need few directions (`ja > en` and `en > fr`, etc.) just repeat steps above and add few program entries with custom `<source_lng> <new_lng>` arguments.

Also, now you could use *"Scan Popup"* function to translate in any external program (web browser, text editor, book reader, etc) — just select word/text string and hit <kbd>CTRL</kbd>+<kbd>C</kbd>+<kbd>C</kbd> shortcut (or set custom hotkey shortcut in *GoldenDict* preferences).

![pic.2](https://i.imgur.com/6Tl1odV.png)

> **NOTE:** Seems like GoldenDict **from-time-to-time** can't use `bash` command if Shell-file path directed to "hidden" folder (with "dot" character in folder name: `../.goldendict/)
>
> - Wrong: `/user/<username>/.goldendict/dicts/translate.sh`
>
> To avoid this always place `translate.sh` only in "visible" folders (without "dots" in folder names)
>
> - Good: `/user/<username>/dotfiles/translate.sh`