# Gorax's Character Generator

A character builder and a game table for **Vaelendra: The Unwritten Chronicles**, Joshua Beegle's homebrew fantasy world. It runs on Windows, and it works without the internet.

- **Players** can build a character, play from the sheet, level up, and print it.
- **Game Masters** can build encounters, run initiative, look up monsters, and roll for treasure.

![The front page](pictures/front-page.png)

## Download

**[Download Gorax Character Generator Setup.exe](https://github.com/Lordjosh286/goraxs-character-generator/raw/main/Gorax%20Character%20Generator%20Setup.exe)** (version 1.2.0, 94 MB, for 64-bit Windows 10 or 11)

1. Download the file, and double-click it.
2. Windows may say that it protected your PC. That's because the program isn't signed, which costs money every year. If you downloaded it from this page, choose **More info**, and then **Run anyway**.
3. Follow the steps. It puts a shortcut on your desktop and in your Start menu.

If you have the older version, which was called Vaelendra, close it first. This one installs over it, and your characters stay where they are.

## Make your first character

The quickest way is **Quick character**. It asks five questions, suggests three classes, and fills in everything else. You can change anything afterward.

| Button | What it does |
|---|---|
| **New character** | Goes through it one step at a time. A ★ marks what suits your character, and **Fill in the rest for me** finishes whatever you haven't done. |
| **Quick character** | Asks five questions, and makes one that's ready to play. |
| **Ready-made character** | Lets you choose from the 24 in the Player's Guide. |
| **Run a game** | Opens the Game Master's tools. |

![Choosing a class](pictures/choosing-a-class.png)

## Play from the sheet

![A character sheet](pictures/sheet.png)

- **Roll:** click any number with a border. Hold **Shift** for advantage, or **Ctrl** for disadvantage.
- **Take damage:** type how much, and press **Damage**. **Heal** and **Temp HP** work the same way.
- **Use something up:** click a dot. **Short rest** and **Long rest** give things back.
- **Cast a spell:** open the **Spells** tab, and press **Cast**. It uses the slot, and keeps track of concentration.
- **Level up:** press **Level up**. It shows you what's new, and asks about anything that you need to choose.
- **See where a number came from:** point at it.
- **Find out what a word means:** point at any word with dots under it.
- **Undo a mistake:** press **Undo**, or **Ctrl+Z**.
- **Find anything:** press **Ctrl+K**, and type a spell, a rule, a creature, or a character.

## Print your character

On the sheet, press **Print**, and choose either one:

- **The plain one** is short, and easy on the ink. It can have all of the words with it.
- **The one with the lanterns** is three pages. You can go on typing in it after you've saved it.

It remembers which one you chose.

![The sheet with the lanterns](pictures/printed-sheet.png)

## Run a game

![Initiative](pictures/initiative.png)

1. Add your players' characters to the **Party**.
2. Put creatures together in **Encounters**, or use one of the 139 ready-made ones. It tells you how hard the fight will be for your party.
3. Press **Roll for initiative**. It keeps track of turns, hit points, and conditions, and shares out the experience at the end.

The **Bestiary** has 804 creatures, and there are 431 tables to roll on.

If you're a player, go to **Settings** and turn off **Show the Game Master's tools**. The secrets are in there.

## Share characters

On the sheet, choose **More**, and then **Export to a file**. Anyone who has the program can double-click that file to open the character.

## Use your own books

The program comes with the rules of Vaelendra, and with the System Reference Document 5.1. It doesn't come with anything else from the official books, because that belongs to somebody else.

If you own other fifth edition books, go to **My books** and choose **Paste from a book**. It reads spells, stat blocks, magic items, feats, races, backgrounds, and subclasses. You can also write your own.

## Updates

The program checks this page when it opens. If there's a new version, it shows you what's changed and asks before it does anything. Your characters are backed up first.

- To check yourself, go to **Settings** and press **Check for updates**.
- To stop it from checking, turn off **Check when the program opens** in the same place.
- To update a computer that isn't online, download the newest `.goraxupdate` file from [the updates page](https://github.com/Lordjosh286/goraxs-character-generator/tree/updates), and choose **Update from a file** in Settings.

That check is the only time the program goes online by itself. It doesn't send anything about you or your characters.

## Where your characters are kept

They're on your own computer, and nowhere else. To see the files, go to **Settings** and choose **Open my files folder**. **Back up now** makes a copy of everything.

If you delete a character by accident, press **Undo** on the message that pops up. After that, the file is still in a folder called "thrown away." Uninstalling the program doesn't delete your characters.

## What's new in 1.2.0

- When you print a character, you can choose either of two sheets: the plain one, or the one with the lanterns.
- You can still type on the one with the lanterns after you save it.

## What was new in 1.1.0

- It has a new name and a new icon.
- There's a proper front page, and the buttons say what they do.
- There's a quick builder, with suggestions at every step.
- Races and classes show the short version first.
- Words explain themselves, and one search box finds everything.
- You can undo mistakes, and make the text bigger.
- It can update itself.
- Languages from a race, a class, or a feat now show up on the sheet.
- Hide armor in a starting kit is armor again, and not a piece of hide.

## Credits and license

**Gorax's Character Generator** goes with **Vaelendra: The Unwritten Chronicles**, by Joshua Beegle. Artificial intelligence tools were used to help make this program out of it.

This work includes material taken from the System Reference Document 5.1 ("SRD 5.1") by Wizards of the Coast LLC and available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License available at https://creativecommons.org/licenses/by/4.0/legalcode.

That material has been modified and added to. Many of its creatures, magic items, spells, peoples, and planes have new names, and new descriptions and rules to go with them. Much of the rest has been reworded. Whatever came from the System Reference Document is still there for anyone to use, on the same terms.

This isn't an official product of Wizards of the Coast, and they haven't approved it or had anything to do with it.

The letters are Alegreya, Alegreya Sans, and Alegreya SC, by Juan Pablo del Peral and Huerta Tipográfica, under the SIL Open Font License. The program runs on Electron, and the licenses for that are in its own folder. It fills in the printed sheet with pdf-lib, by Andrew Dillon, under the MIT license.
