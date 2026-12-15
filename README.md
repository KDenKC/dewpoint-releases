# Dewpoint

![Dewpoint](docs/banner.png)

**One Steam client, every drive you own.** Steam already downloads and updates games on any library: your main SSD, a second NVMe, a big USB hard drive, a NAS share. What it can't do is play well from all of them. A light game runs fine straight off a NAS; a heavy one needs to be local; and nothing plays well from a USB hard drive, though copying a game back from one still beats downloading it again.

Dewpoint makes moving games between those drives painless. Press **Play** on a game that isn't on a fast drive and it asks whether to move it there first. Steam itself does the move (its own *Move install folder*), so there's nothing to re-add or re-download, and the game starts by itself when the move finishes.

## Download

**[Download the latest version](https://github.com/KDenKC/dewpoint-releases/releases/latest)**: run `Dewpoint-Setup-<version>.exe`. Windows 10 or 11 with Steam. It installs for your account only, no admin needed.

Formerly **Steam Parking**: installed copies moved over by themselves, settings and all.

![One Steam, every drive: how Dewpoint moves games between your drives](docs/one-steam.jpg)

## Pressing Play

Press **Play** on a parked game (one on a NAS, USB or other storage drive) and you're asked:

- **Move to local drive & play:** pick the drive (the one it was parked from is preselected). A strip above the taskbar shows the move's progress, and the game starts the moment it lands.
- **Play from network:** start it now, straight from where it's stored. Fine for light games on a NAS.
- **Cancel:** don't play.

![The Play prompt](docs/prompt.png) ![The move strip](docs/move-strip.jpg)

## The panel

Click the droplet in the taskbar's hidden icons to open the panel:

![The panel](docs/panel.png)

- **Libraries:** network and external drives (USB, SD cards, Thunderbolt/USB4 enclosures) count as parked automatically. Mark any other drive as parked with *Park here*.
- **Parked games:** *Move to C:* brings a game back without launching it; **▾** picks another drive.
- **Not played in 30+ days:** *Park on G:* sends a game to storage; *Keep* never suggests it again.
- **Settings:** what counts as unplayed, the Play prompt on or off, and automatic updates.

## Setting up a NAS or external drive

1. In **Steam > Settings > Storage > Add Drive**, add the drive (a NAS needs a mapped drive letter, e.g. `net use G: \\nas\games /persistent:yes`).
2. Move or install games onto it. Dewpoint adds the Play prompt to them by itself.

On a Samba share, games need permission to run: use `create mask = 0775` (with `0664` Steam can copy games but Windows refuses to start them).

## Updates

**On by default.** Dewpoint checks this page at log-on and every 6 hours and installs new versions by itself, with a short progress strip above the taskbar. It never updates during a game or a move. Turn it off in the panel (Settings > **Update automatically**) to get a small pop-up for each new version instead. Each [release](https://github.com/KDenKC/dewpoint-releases/releases) lists what changed.

## What it touches

- Steam does every file move. Dewpoint never copies game files and never edits Steam's game manifests.
- The only thing it changes is the **Launch Options** of parked games (your own options are kept, and it removes its part cleanly on uninstall).
- Its only network traffic is the update check to this page.

## Good to know

- **Games with a launch-option chooser** (DX11/DX12/Vulkan) show Steam's chooser again when they start after a move.
- **Launcher games** (EA, Ubisoft, Battle.net) may only show the prompt for the launcher.
- **Anti-cheat** may refuse to run from a network drive: use *Move to local drive & play* for those.
- Windows only for now.

## Uninstall

**Settings > Apps > Dewpoint > Uninstall.** It removes the Play prompt from every game first.
