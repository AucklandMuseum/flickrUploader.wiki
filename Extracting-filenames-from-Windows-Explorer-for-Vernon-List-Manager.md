In order to turn a folder of JPEGs into a Vernon list, you first need to open a Command Prompt at the folder.

Shift-Right-click, and choose "Open command window here":

![Windows 7 explorer Shift-click context menu](https://user-images.githubusercontent.com/12046008/129110631-0e76274c-15ab-4711-8259-498a55a73224.png)

Run this command:
```
dir .\*.jpg /b > jpegs.txt
```

This lists all the files with a .jpg extension in the current folder (using [bare list format](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/dir)) and redirects the output to `jpegs.txt`.

Open the file in in Notepad to make sure it contains what you need:
```
notepad jpegs.txt
```

Open the text file in Excel and use Text to Columns to split off everything after the `_` so that you have just the Vernon IDs:

![Excel Text to Columns delimiter](https://user-images.githubusercontent.com/12046008/129110887-5c4f0b33-d806-4990-8b5a-485bc0072e4b.png)

Delete column B, and Remove Duplicates (`Alt-Q`, search "remove", or choose it from the Data Tools segment of the Data tab of the ribbon).

Put this formula in B2:
```
=CONCAT("ID\",A1)
```

Fill down, copy, and paste as Values (`Ctrl-V`, `V`) so you end up with plain text on the clipboard. `ID\` is the [Search Key](https://vcms-help.vernonsystems.com/12.3/13153.html) for the System ID field; this will make the next step much quicker.

In Vernon, open the List Manager for the Object module, and Paste List quietly (`Ctrl-Shift-V`):

![Vernon List Manager](https://user-images.githubusercontent.com/12046008/129112685-c736abab-9057-40f2-b0ef-58272caf960f.png)

You've now got a list that you can save and use to refine what to upload to Flickr (by making sure that the records are online, not on loan, and openly licensed).

