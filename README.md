# campaign-builder-releases

Release builds of **vcsg3-director.exe**, the server-side program for the vCSG-3 squadron's DCS World dynamic
campaign. It runs on the squadron's DCS dedicated server next to the game.

## What it does

During a mission built by the vCSG-3 campaign builder, it runs two AI commanders (Anthropic Claude agents):

- **Red Director**: the opposing commander. It reinforces threatened zones, moves and withdraws red ground forces,
  and launches replacement fighter patrols.
- **Blue Director ("Overlord")**: the friendly commander the players talk to. It sends convoys and reinforcements
  between zones, sets units to hold or attack, marks targets with smoke, orders Tomahawk strikes ("Greyhounds"),
  and sends fighter cover where the helicopters are working.

Every few minutes each commander reads its own side's picture of the battle from the mission. It answers with
orders, and the mission checks each one before carrying it out. Players reach Overlord with in-game chat
("Overlord, ...") or by voice on SRS. On SRS the program also answers as the AWACS controller ("Closeout") with
picture and bogey-dope calls. After the mission, each commander writes a short after-action report for planning the
next op.

The app also:
- shows a light for each commander, mission status and logs in a small window;
- installs the DCS server hook that connects the mission to the commanders;
- updates itself from this page between missions (never during one), after checking the download's sha256.

## Download

[Latest release](../../releases/latest): `vcsg3-director.exe` plus `vcsg3-director.exe.sha256`. A new release
is needed whenever the commands between the mission and the commanders change: a mission built for a newer version
is refused by an older program, with a message saying so.

## What is not here

This repository holds release files only. There is **no source code and no API key** here: the key lives only in
the `.env` file on the server that runs the program. Setup instructions come with the program from the squadron's
mission maker.
