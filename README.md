<h1>
  PEGASUS BOX
  <img
    src="https://github.com/ZagonAb/pegasusbox/blob/8a8903abc14ca0b32c40309b0220b445f502c722/assets/images/icons/pegasusbox.svg"
    width="28"
    style="vertical-align: middle; margin-left: 8px;"
  />
</h1>



- A theme for pegasus-frontend

![screen](https://github.com/ZagonAb/pegasus-box/blob/2499f52614e1dacf8bf574c923d77deab7c6b1d6/.meta/screenshots/screen0.png)
![screen](https://github.com/ZagonAb/pegasus-box/blob/2499f52614e1dacf8bf574c923d77deab7c6b1d6/.meta/screenshots/screen1.png)

## Optional multilingual interface (proposed contribution)

This theme can now be used in **English, Spanish, Portuguese, French, German, and Italian** through a compact language selector. The selected language is saved across sessions. The interface localization covers navigation, game details, notifications, and filters; game descriptions remain controlled by external metadata.

- **Human-tested languages:** English, Spanish and Portuguese.
- **AI-assisted drafts awaiting human review:** French, German and Italian.
- Missing translations fall back to English.

Translation contributions and review instructions are in [docs/TRANSLATING.md](docs/TRANSLATING.md).

**Original theme author and design:** Gonzalo Abbate (ZagonAb).  
**Multilingual implementation and maintenance contribution:** Sergio Silvestri (neocronos666) — [community fork](https://github.com/neocronos666/pegasus-box).

# Music Player - How to Add New Songs

## Step-by-Step Guide
1. **Copy your MP3 file** to the music folder: `assets/music`
2. **Edit the MusicPlayer.qml file**
3. **Locate the tracks list**: `function loadMusicList()`
4. **Add your new track**: `"assets/music/your music.mp3"`
5. **Restart pegasus frontend:**

## Installation

[Download](https://github.com/ZagonAb/pegasusbox/archive/refs/heads/main.zip) and extract the theme to your [theme directory](http://pegasus-frontend.org/docs/user-guide/installing-themes). You can then select it from the Pegasus settings menu.

## 🎨 Icons

- **Icons and UI Assets:**  
  Certain icons and interface elements are sourced from the  
  [RetroArch Assets repository](https://github.com/libretro/retroarch-assets) by the **Libretro Team**,  
  licensed under the [CC-BY-4.0 license](https://creativecommons.org/licenses/by/4.0/).  
  These assets may be used, modified, and redistributed with proper attribution.

- **Additional Icons:**  
  Some icons used in this project are provided by  
  [Iconify](https://icon-sets.iconify.design/).

  **License:**  
  Iconify is an open source project.  
  Almost all parts of the project use the MIT license. Some older packages use Apache 2.0 and/or GPL 2.0 licenses.

  This license does not apply to icons.  
  Icon sets use various open source licenses — see each icon set for details.

## Theme License

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">
  <img alt="Licencia Creative Commons" style="border-width:0"
  src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" />
</a><br />
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"></a>

### 💖 DONATE

I'm a programming enthusiast and passionate about free software, with a special love for classic games and the retro community.  
All my themes and projects are open-source and available for anyone to use.

If you'd like to show your support or help me continue creating and improving these projects, you can make a voluntary donation.  
Every contribution, no matter how small, allows me to continue improving and maintaining these projects. 👾

[![Support on PayPal](https://img.shields.io/badge/PayPal-0070ba?style=for-the-badge)](https://paypal.me/ZagonAb)
[![Donate using Liberapay](https://liberapay.com/assets/widgets/donate.svg)](https://liberapay.com/Gonzalo/donate)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-29abe0?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/zagonab)
