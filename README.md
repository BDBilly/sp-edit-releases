# SP STUDIO

**Change the weapon, headshot, ragdoll and body-hit sounds for FiveM with your own audio. Free. Windows.**

![How it works](images/how-it-works.svg)

SP STUDIO lets you swap the sound of a gun with any sound you like, trim it, change its volume and pitch, hear it straight away, and install it into your game. You do not need to know anything about game files.

---

## ⚠️ EARLY TEST VERSION. IT IS NOT PERFECT.

**This is a beta. Treat it as an experiment, not a finished product.**

- **Expect bugs.** Things can break, look wrong, or sound wrong. Some sounds may not play the way they do in the game.
- **Only four weapons and a few body sounds work right now.** More will come later.
- **It changes your game files.** The program backs up the originals, but you should also keep your own backup of GTA V's audio folder before you install anything.
- **Some servers may not allow modified game files.** Check the rules of the server you play on before you use it there.
- **Updates may change how things work**, and your game updates can undo your sounds.
- You use it **at your own risk**. If something goes wrong, open an Issue on this page and tell us exactly what happened.

---

> This is the download page. The program is free. It is not made by or connected to Rockstar Games, Take-Two or FiveM (Cfx.re).

## Guide: from download to hearing it in the game

*The pictures below are simple illustrations, not real screenshots. The real program looks similar but not identical.*

### 1. Download the installer

Open the **[Releases](../../releases/latest)** page (right side of this page, under "Releases"). Under **Assets**, download **`SP-STUDIO-…-win-x64.exe`**. This is the installer.

![Download the installer](images/g1-download.svg)

> Use the **installer**, not the "portable" file. Only the installer updates itself.

**You need:** Windows 10 or 11, your own copy of GTA V (Steam, Epic or Rockstar launcher) and FiveM.

### 2. Install it

Double-click the file you downloaded. Windows may say **"Windows protected your PC"**. That is normal for a new free program from an independent maker. Click **More info**, then **Run anyway**.

![Windows warning](images/g2-windows.svg)

### 3. First start: connect your GTA V (one time, about a minute)

SP STUDIO needs to read the sounds from *your* GTA V, because it does not come with any game files.

1. Click **Sources** at the bottom.
2. Let it find your GTA V folder, or choose it yourself (for example `D:\SteamLibrary\steamapps\common\Grand Theft Auto V`).
3. Click **Generate keys**. The program makes them from your own game. Nothing is downloaded.

When the top bar shows **Game sounds ready**, you are set.

![First start](images/g3-sources.svg)

### 4. Pick a weapon

| Tab | Cards |
|---|---|
| **Weapons** | **Carbine Rifle Mk2** (called "762" in the app), Pistol, Combat Pistol, Heavy Pistol |
| **Body** | Headshot, Ragdoll, Plate Hit (a shot on armor) |
| **Settings** | Choose which cards are shown |

Press **Play** to hear the sound the game uses now. Press **Burst ×10** to hear ten shots in a row at the weapon's real fire rate, each one a different take, like in the game.

![The weapon cards](images/g4-cards.svg)

### 5. Use your own sound

Open the drop-down on a card and pick **Choose a file…**, or drag a sound file onto the card. WAV, MP3, OGG, FLAC and M4A work. Press **Edit sound** to trim it and change volume and pitch. **Advanced** mode adds fades, filters, a compressor and an equalizer. **Reset** puts the card back to the original.

![Use your own sound](images/g5-replace.svg)

### 6. Put it in the game

1. Click **Build**.
2. Choose **Install into the game** (recommended). It replaces `RESIDENT.rpf` and `WEAPONS_PLAYER.rpf` in `GTA V\x64\audio\sfx`.
3. Click **Build and install**. The program reads the finished files back to check them.
4. Start FiveM, join a server and fire the weapon.

**Your originals are backed up first.** To go back, open **Build** and click **Uninstall and restore the originals**.

![Build and install](images/g6-build.svg)

---

## How a gun shot is built

![Layers of one shot](images/layers.svg)

A gun shot in GTA V is a few sounds played together. Each card lists them with their real game names. Tick the ones you want in the shot. Layers marked **shared** are also used by other weapons, so changing them changes those weapons as well. SP STUDIO warns you when that happens.

## Saving your work

- **Save** keeps your whole pack, with your sounds inside, as one file. **Open** brings it back. You do not have to build to save.
- Your work is also backed up automatically, so a crash does not lose it.
- **Save set** and **Load set** (on each card) move one weapon's sounds to another pack in one click.

## Updates

When a new version is released, the installed program downloads it by itself and shows **Restart to update**.

---

## Questions

**Does it include game files?** No. It reads the sounds from your own game and never copies them to anyone.

**Can I share my sounds?** Yes. Send someone your **pack** (`.wspack`) or a **set** (`.spset`). They open it in their own SP STUDIO.

**The game updated and my sounds are gone.** GTA updates replace the sound files. Open SP STUDIO and build again.

**Does it work on FiveM?** Yes, it is made for FiveM. It replaces the sound files on your computer, so only you hear the new sounds. Other players hear their own. Some servers may block modified game files, so check the server rules.

**Why does a sound show only a number?** The game does not store names for every sound. The names you see are checked against the game. You can click a name to give a sound your own.

### Something is wrong

| Problem | Try this |
|---|---|
| It closes right after opening | Update to the newest version from Releases. If it still closes, send the file `sp-studio-error.log` from `%APPDATA%\sp-studio` |
| Windows or my antivirus blocks it | Choose More info, Run anyway. If your antivirus deletes it, add an exception for the SP STUDIO folder |
| It cannot find my game | Open **Sources** and choose the GTA V folder yourself |
| Keys will not generate | Make sure GTA V is fully installed and not being updated, then try again |
| My sound is too long or too quiet | Open **Edit sound**, trim it, or use **Fit to space** |
| A weapon sounds wrong in FiveM | Remember this is an early test. Use **Uninstall and restore the originals**, then tell us which weapon |

Still stuck? Open an **Issue** on this page and describe what happened. Add a screenshot if you can.

---

*SP STUDIO is free. It is not affiliated with Rockstar Games, Take-Two Interactive or FiveM (Cfx.re). Grand Theft Auto is a trademark of Take-Two Interactive.*
