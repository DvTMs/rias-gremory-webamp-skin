# Rias Gremory — Webamp / Winamp Classic Skin

![Rias Gremory Webamp Skin Preview](./preview.png)

A custom **Classic Winamp 2.x / Webamp skin** (`.wsz`) themed around **Rias Gremory** (*High School DxD*), featuring character illustrations integrated directly into the Main, Equalizer, and Playlist windows rather than just a recolor.

## Features

- **Character Artwork Across Windows:**
  - **Main Window:** Rias Gremory in her Kuoh Academy uniform positioned in an unobstructed face zone alongside a glowing crimson Gremory magic circle behind the LCD/visualizer panel.
  - **Equalizer Window:** Rias in gothic crimson-and-black attire framed between the Preamp and 60 Hz sliders, with dark devil wings and scarlet Power of Destruction aura behind the 10-band EQ.
  - **Playlist Visualizer Emblem:** Custom Rias Gremory chibi emblem framed in ruby and gold.
- **Art-Sliced Translucent Glass Controls:** Playback transport buttons, volume/balance/position sliders, and `SHUFFLE` / `REP` / `EQ` / `PL` toggles are sliced directly from the underlying artwork with translucent obsidian-crimson glass tints and rose-gold bevels so the character illustration continues smoothly behind controls while keeping labels legible.
- **Custom Fonts & LEDs:** Glowing crimson-rose 7-segment timer digits (`numbers.bmp`, `nums_ex.bmp`), custom `5×6` marquee pixel font (`text.bmp`), and a gold-to-crimson spectrum analyzer / oscilloscope palette (`viscolor.txt`).
- **Full Normal & Shade Mode Support:** Complete collapsed shade bars and window controls for the Main, Equalizer, and Playlist windows.

## How to Use

### Webamp (Browser)
1. Download [`rias-gremory.wsz`](./rias-gremory.wsz) from this repository.
2. Open [skins.webamp.org](https://skins.webamp.org) or [webamp.org](https://webamp.org).
3. Drag and drop `rias-gremory.wsz` directly onto the player window.

### Desktop Players (Winamp / WACUP / Audacious / QMMP)
1. Copy `rias-gremory.wsz` into your media player's `Skins` directory (or double-click `rias-gremory.wsz` if `.wsz` is associated with Winamp/WACUP).
2. Select **Rias Gremory** from your player's Skins menu.

## What Is a `.wsz` File?

A `.wsz` (**W**inamp **S**kin **Z**IP) file is a standard ZIP archive containing uncompressed 24-bit `.bmp` sprite sheets and `.txt` configuration files at the archive root:

- **Bitmaps:** `main.bmp`, `titlebar.bmp`, `cbuttons.bmp`, `shufrep.bmp`, `posbar.bmp`, `volume.bmp`, `balance.bmp`, `monoster.bmp`, `playpaus.bmp`, `numbers.bmp`, `nums_ex.bmp`, `text.bmp`, `eqmain.bmp`, `eq_ex.bmp`, `pledit.bmp`, `gen.bmp`
- **Configs & Info:** `pledit.txt`, `viscolor.txt`, `readme.txt`
