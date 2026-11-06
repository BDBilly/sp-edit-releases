# SP STUDIO

**Change the weapon, headshot, ragdoll and body-hit sounds in GTA V with your own audio. Free. Windows.**

![How it works](images/how-it-works.svg)

SP STUDIO lets you swap the sound of a gun with any sound you like, trim it, change its volume and pitch, hear it straight away, and install it into your game with one click. You do not need to know anything about game files.

> This is the download page. The program is free. It is not made by or connected to Rockstar Games or Take-Two.

---

## Download

1. Open the **[Releases](../../releases/latest)** page (right side of this page, under "Releases").
2. Under **Assets**, download **`SP-STUDIO-…-win-x64.exe`**. This is the installer.
3. Double-click it. SP STUDIO installs and opens.

**Windows says "Windows protected your PC"?** That is normal for a new free program from an independent maker. Click **More info**, then **Run anyway**.

**You need:** Windows 10 or 11 and your own copy of GTA V (Steam, Epic or Rockstar launcher).

> Use the **installer**, not the "portable" file. Only the installer updates itself.

![Five steps](images/steps.svg)

---

## First start (one time, about a minute)

SP STUDIO needs to read the sounds from *your* GTA V, because it does not come with any game files.

1. Click **Sources** at the bottom.
2. Let it find your GTA V folder (or choose it yourself, for example `D:\SteamLibrary\steamapps\common\Grand Theft Auto V`).
3. Click to **generate the keys**. The program makes them from your own game. This takes a short while. Nothing is downloaded.

When the top bar shows **Game sounds ready**, you are set.

---

## What you can change

| Tab | Cards |
|---|---|
| **Weapons** | 762 (Carbine Rifle Mk2), Pistol, Combat Pistol, Heavy Pistol |
| **Body** | Headshot, Ragdoll, Plate Hit (a shot on armor) |
| **Settings** | Choose which cards are shown |

Every card has the same buttons:

- **Play**: hear the sound the game uses right now, or your replacement.
- **Burst ×10**: hear ten shots in a row at the weapon's real fire rate, each one a different take, like in the game.
- **The drop-down**: pick your own sound (or **Choose a file…**). WAV, MP3, OGG, FLAC and M4A work. You can also drag a file onto the card.
- **Edit sound**: opens the editor. In **Easy** you trim, change volume and pitch, and pick a tone. In **Advanced** you also get fades, filters, a compressor and an equalizer.
- **Reset**: puts the card back to the original sound.
- **Save set / Load set**: saves this card's sounds and settings in one small file and puts them back on any card in one click.

### How a gun shot is built

![Layers of one shot](images/layers.svg)

A gun shot in GTA V is a few sounds played together. Each card lists them with their real game names. Tick the ones you want in the shot. Layers marked **shared** are also used by other weapons, so changing them changes those weapons as well. SP STUDIO warns you when that happens.

---

## Saving your work

- **Save** keeps your whole pack, with your sounds inside, as one file. **Open** brings it back. You do not have to build to save.
- Your work is also backed up automatically, so a crash does not lose it.
- **Save set** and **Load set** (on each card) move one weapon's sounds to another pack.

---

## Putting it in the game

1. Click **Build**.
2. Choose where it goes:
   - **Install into the game** (recommended): puts `RESIDENT.rpf` and `WEAPONS_PLAYER.rpf` into `GTA V\x64\audio\sfx`, replacing the originals.
   - **Save to a folder**: makes the files so you can copy them yourself.
   - **Install into the mods folder**: for OpenIV and story mode.
3. Click **Build and install**. The program checks the finished files by reading them back before it finishes.
4. Start the game.

**Your originals are backed up first.** To go back, open **Build** and click **Uninstall and restore the originals**.

---

## Updates

When a new version is released, the installed program downloads it by itself and shows **Restart to update**. You do nothing else.

---

## Questions

**Does it include game files?** No. It reads the sounds from your own game and never copies them to anyone.

**Is it safe for GTA Online?** Changing game files can be flagged by anti-cheat. Use it in story mode or on servers that allow custom sounds. You use it at your own risk.

**Can I share my sounds?** Yes. Send someone your **pack** (`.wspack`) or a **set** (`.spset`). They open it in their own SP STUDIO.

**The game updated and my sounds are gone.** GTA updates replace the sound files. Open SP STUDIO and build again.

**Does it work on FiveM?** It replaces the files on your computer, so it works for you. It does not change what other players hear.

**Why does a sound show only a number?** The game does not store names for every sound. Names you see are checked against the game. You can click a name to give a sound your own.

### Something is wrong

| Problem | Try this |
|---|---|
| It closes right after opening | Update to the newest version from Releases. If it still closes, send the file `sp-studio-error.log` in `%APPDATA%\sp-studio` |
| Windows or my antivirus blocks it | Choose More info, Run anyway. If your antivirus deletes it, add an exception for the SP STUDIO folder |
| It cannot find my game | Open **Sources** and choose the GTA V folder yourself |
| Keys will not generate | Make sure GTA V is fully installed and not being updated, then try again |
| My sound is too long or too quiet | Open **Edit sound**, trim it, or use **Fit to space** |

Still stuck? Open an **Issue** on this page and describe what happened. Add a screenshot if you can.

---

## Screenshots

*(Add your own here. Put the pictures in the `images` folder and link them like this: `![Cards](images/cards.png)`.)*

<!--
![The weapon cards](images/cards.png)
![The editor](images/editor.png)
![The build window](images/build.png)
-->

---

*SP STUDIO is free. It is not affiliated with Rockstar Games or Take-Two Interactive. Grand Theft Auto is a trademark of Take-Two Interactive.*
