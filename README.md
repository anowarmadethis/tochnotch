<p align="center">
  <img src="images/icon.png" width="128" alt="Tochnotch icon">
</p>

<h1 align="center">Tochnotch</h1>

<p align="center">Your music in the MacBook's notch, or in a pill on any display.</p>

<p align="center"><a href="../../releases/latest"><b>Download for Mac</b></a><br>macOS 14 or later, Apple silicon and Intel</p>

> [!NOTE]
> **Tochnotch is still in its early stages.** You may run into inconsistencies, such as a missing cover or an animation that isn't quite right. They'll be ironed out in updates soon. If something looks off, [let me know](../../issues).

![The open player in the Glass look](images/player-glass.png)

Play something and its cover and a waveform appear beside the notch. Hover for a peek, then click to open the player.

![Music showing beside the notch](images/notch.png)

## What it does

- **Works with what you play:** Spotify, Apple Music, YouTube Music, and music or video in your browser.
- **Full player:** play, pause, skip, drag to seek, choose where the sound comes out, or cast with AirPlay.
- **External displays:** a pill sits at the top of the screen, and the music shows on whichever screen you're using.
- **Stays out of the way:** it hides while something is fullscreen.
- **Music first:** if a song and a video play at once, it shows the song.

![The pill on a display without a notch](images/pill.png)

## Make it yours

Click **TN** in the menu bar to change these:

- **Look:** Default is plain black. Glass and Clear stay black until you hover, then turn to glass.
- **Glass Opacity:** choose how see-through the lower half of the open player is.
- **Layout:** pick the notch or the pill for each display.
- **Always Show Pill:** keep the pill on screen, or only see it when there's music.
- **Keep Player Open:** close the player by clicking somewhere else, or as soon as your mouse leaves.

![The open player in the Clear look](images/player-clear.png)

## Still being worked on

- **Covers:** some songs and videos show a music note instead of their cover.
- **Two things playing in one browser:** the pill can show one while its buttons control the other.
- **Other Macs:** it's been tested most on a MacBook with a notch and one external display. Intel Macs, Macs without a notch and older versions of macOS have had little or no testing.

## Install

1. [Download the latest version](../../releases/latest), open the ZIP, then open the disk image inside.
2. Drag **Tochnotch** to **Applications** and open it.
3. macOS will say it can't check the app, because it isn't registered with Apple. Click **Done**.
4. Go to **System Settings › Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.

**TN** appears in the menu bar. There's no Dock icon.

## Updates

From version 1.1, Tochnotch updates itself. It checks for a new version once a day and installs it while your Mac isn't being used. You can turn this off with **Automatic Updates** in the **TN** menu.

If you have version 1.0, download the latest version once to get this.

## Questions

### Does it need any permissions?

No. It doesn't ask for Accessibility, Screen Recording or anything else.

### Does it collect anything?

There's no account, tracking or analytics. Tochnotch checks this GitHub page for a new version, unless you turn off **Automatic Updates**. When a player doesn't provide a cover, Tochnotch looks for one by sending the title, artist and album to YouTube and Apple's iTunes search. It also keeps a log on your Mac, which includes song titles and is never sent anywhere.

### Why is there a music note instead of a cover?

The player didn't provide a cover and no confident match was found. Tochnotch would rather show nothing than the wrong picture.

### Does it work on a Mac without a notch?

Yes, you get the pill instead.

### Why isn't it on the Mac App Store?

Apple has no public way for apps to see what other apps are playing, so it can't be listed there. It also means a macOS update could break it until Tochnotch is updated.

## Remove

Click **TN › Quit Tochnotch**, then drag it from Applications to the Trash.

---

Tochnotch isn't affiliated with Apple, Google or Spotify.
