[![English](https://img.shields.io/badge/Language-English-blue)](CHANGELOG.md)
[![Deutsch](https://img.shields.io/badge/Sprache-Deutsch-blue)](CHANGELOG.de.md)

# What's new in Caveland Revive

## 1.5.2 (9 December 2026)

### Stores
- **See whether a new store is connected:** while you place a store, its outline turns gray
  when no other store is close enough to pass material on to it. Stores 1 to 3 and the start
  house form one network, the supermarket and the drugstore another one for food.
- **Stores pass requests on:** when a site needs material that is too far away, the stores
  near it sometimes ask the stores near them, and so on. A dwarf then brings the material
  straight to the site. The easier the level, the more often this helps.
- **Building sites of houses reach further:** they now fetch material from stores as far away
  as stores themselves do.
- **Odd boards in the start house:** when a store can't be built because the whole colony has
  no boards, the start house finds a few, if the dwarfs search hard enough.

On the "Very Hard" level only the longer reach applies.

### Keyboard
- **Ctrl+S saves the game** straight into its file. Only a game that has no name yet asks for
  one. F2 still opens the save dialog.
- **Alt+S** no longer changes the game speed.

## 1.5.1 (9 December 2026)

- **The wizard can be closed again:** with a larger interface (F6, or a Windows display scale
  above 100%) his window opened too small and without its buttons, and the game stayed paused.
  His video now also grows with the interface. The overview map and the blueprints open at
  their full size again too.
- **Crash fixed:** the game could crash when the last unbuilt part of a ladder, tunnel or bridge
  lay just outside the view.

## 1.5 (9 December 2026)

### Keyboard
- **Scroll with the arrow keys or W, A, S, D:** the view now glides smoothly while the key is
  held, instead of jumping by half a screen. Hold Shift to scroll twice as fast. W, A, S and D
  can no longer be given to a note (post-it).
- **In the temples** W, A, S, D steer the dwarf like the arrow keys, and Tab / Shift+Tab
  switch to the next / previous dwarf.

### Window
- **Games saved on a bigger screen fit again:** the window stays on the screen, and the game
  view gets smaller until the camera windows fit next to it, with the same margin as before.

## 1.4 (5 December 2026)

### Plan ahead
- **Plan the next site before the last one is done:** a tunnel, ladder or bridge can now start
  or end on a tile of one that is still being built. It waits ("Waits for the site before it")
  and starts by itself as soon as that tile is finished. If it can never be built any more, it
  removes itself.
- **Planned and unbuilt parts stay visible:** planned tunnels, ladders and bridges show their
  whole length in gray, even behind rock that is not dug yet. 

### Playing
- **Space bar** picks the tool you used last again.

### Stores
- **Gathering slots share:** building sites can now take material from a store slot that
  gathers it from everywhere, but only when no other slot has it. Before, the material stayed
  locked there until the slot was full.

## 1.3 (3 December 2026)

### Why is nothing happening?
- **A blinking "i" over stuck building sites:** when a ladder, bridge, tunnel or house has been
  waiting for a while, an "i" appears over it. On easy levels after 30 seconds, on hard ones
  after a few minutes. Click the "i" to select the site.
- **The reason on the info sheet:** next to the "i" it says what the site is waiting for, e.g.
  "Missing material: Wood", "No Bamboo in range", "All dwarfs are busy" or "No way to get here"
  when no dwarf can reach the site at all.
- **Building sites no longer give up:** a ladder or bridge that waited for a long time used to
  vanish by itself. Now it keeps waiting until you remove it.

### Sharper on big screens
- **Follows your Windows display scaling:** the game starts with the UI size that matches your
  screen and is no longer blurred by Windows.
- **F6 (UI scaling)** now has more steps: 1x, 1.25x, 1.5x, 1.75x, 2x, 2.5x and 3x.
- **Crisp text** on the info sheet and in the lists at every UI size.

### Dwarfs
- **Temple:** the dwarfs inside wait until the group is complete instead of leaving after a
  while. If not enough dwarfs can come, they leave; a free dwarf who is closer takes the place
  of one who is still far away.

### Playing
- **F7** now steps through normal, fast and very fast.

### Save games
- New save games also remember the UI size and whether the music is on or off, and what the
  building sites are waiting for.

### Fixed
- The music button showed "on" in a new game even when the music was off.

## 1.2 (30 November 2026)

### Stay up to date
- **Update button in the main menu:** at the bottom right. "Check for updates" asks GitHub once
  whether there is a new version; "New version!" flashes when there is one.
- **Update page:** shows the version you are playing, what's new since then, and takes you to the
  download with one click.
- **Your choice:** Caveland only goes online when you ask it to. If you like, tick "Look for new
  versions automatically at startup" on the update page. Nothing about you or your saved games is
  sent. Only GitHub sees your IP address.

### Also new
- **F6 (UI scaling)** now always switches between 1x, 2x and 3x; the window keeps its size.

## 1.1.1 (29 November 2026)

- **Crash fixed:** the game could crash when a puzzle piece came into view.

## 1.1 (27 November 2026)

### Bigger screens, bigger caves
- **Resizable game view:** drag the bottom-right corner of the frame around the cave to make
  the view as big as you like. The buttons, the wizard and the info bar move along, and the
  info bar stays centred below the view.
- **Window and full screen:** resize or maximize the game window and the cave view grows with
  it.
- **Zoom with the mouse wheel:** from 50 % (see much more of your cave) up to 400 %, always
  around the mouse pointer.
- **UI scaling with F6:** 1x, 2x or 3x for high-resolution screens.
  Only the sizes that fit on your screen are offered.

### Nicer picture
- **Smoother light:** the light and the darkness of the caves now have soft, even gradients
  instead of visible steps.
- **Smoother scrolling:** while you scroll or drag the view, the picture is redrawn in between
  the game's own steps; the game itself does not run any faster.

### Camera windows
- Camera windows outside the info bar can now be **resized** at their borders. Back in the info
  bar they snap to their normal size again.
- Camera windows from a save game always land in a free place of the info bar, even if the
  layout has changed since.

### Playing
- **Fast mode with F7:** the game runs twice as fast; F7 again switches back to normal speed.
  The title bar shows when fast mode is on.
- **Loading from the main menu:** the music now starts once the loaded game is there, no longer
  while the load dialog is still open.

### Save games
- Save games from version 1.0 and from the 1996 game load as before.
- New save games also remember the size of the view and the zoom.

## 1.0 (24 November 2026)

The first release of Caveland Revive, 30 years after the original.

- **Runs on today's Windows:** the 1996 game, rebuilt for Windows 10 and 11, 64-bit.
- **One single file:** all game data is inside `Caveland-Revive.exe`. Download, start, play:
  no installation, no CD.
- **German and English** in the same file. The game picks the language of your Windows;
  `/english` or `/deutsch` forces one.
- **Music:** the original Caveland songs, now with smooth crossfades from one song to the next.
- **Scrolling** with the left mouse button too (drag), not only with the right one.
- **Credits** in the main menu: the team of 1996 and a few words to the fans.
- Several small bugs from 1996 fixed.
