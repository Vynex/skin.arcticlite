# Arctic Lite – Kodi skin

**Arctic Lite** is a lightweight fork of [Arctic Fuse 3](https://github.com/jurialmunkey/skin.arctic.fuse.3) by jurialmunkey. It keeps the look of Arctic Fuse 3 (large backdrops, rounded cards, the left sidebar, the Home wall) and drops everything that needs an add-on or a heavy background process. It is made for low-powered devices such as the **Fire TV Stick** and for people whose media is **a movie and TV library on a local disk or network share**, scraped with Kodi's own scrapers.

![Home](screenshots/home.jpg)

> The images in this README are rendered from a **fictional demo library**: made-up titles, generated placeholder artwork and a short test clip. On your own device you will see your real backdrops, posters and logos.

**Works with:** Kodi 21 (Omega), 1080p. It needs **no add-ons**. Kodi 22 is untested.

---

## Why a fork

Arctic Fuse 3 is a beautiful skin, but it leans on two add-ons (Skin Variables and TMDb Helper) to build its menus, widgets, views and extra info, and it carries a lot of screens that a movie-and-TV library never uses. On a Fire TV Stick with 1.8 GB of RAM that made it feel sluggish.

Arctic Lite replaces what the add-ons generated with fixed, hand-written pieces, removes the screens and settings that need them, and strips unused definitions and fonts. The result is the same look with a much smaller footprint and nothing to install besides the skin.

On a Fire TV Stick (Android 11, 1.8 GB RAM) running Kodi 21.3 the skin sat at roughly 14–21 % of one CPU core on Home, with about 360 MB total memory use for Kodi. Those were single readings on one device, not a benchmark.

---

## Screens

### Home

A random-movie spotlight on top and a wall of cards underneath, with tabs for each row. The sidebar opens when you press Left.

![Sidebar](screenshots/sidebar.jpg)

The five rows are Kodi smart playlists (see [Home rows](#home-rows)). Empty rows hide themselves.

![Wall](screenshots/wall.jpg)

### Search

Search runs over your Kodi library. An empty search shows the whole library, typing narrows it down, and a search with no matches says so.

![Search](screenshots/search.jpg)

### Library

Movies and TV shows use the same wall, info panel and seasons / episodes layouts as Arctic Fuse 3.

| | |
|---|---|
| ![Movies](screenshots/movies.jpg) | ![Movie info](screenshots/info.jpg) |
| ![TV shows](screenshots/shows.jpg) | ![Seasons](screenshots/seasons.jpg) |

![Episodes](screenshots/episodes.jpg)

### Power

The third sidebar entry is a screen of its own, in the same style as Home and Search: **Settings**, **Favourites**, **File manager** and **Quit**.

![Power](screenshots/power.jpg)

### Options and Settings

| | |
|---|---|
| ![Options](screenshots/options.jpg) | ![Settings](screenshots/settings.jpg) |

### Playback

The player menu is the Arctic Fuse one. The audio and subtitle buttons open Kodi's own audio and subtitle settings (track, offset, and so on) in the skin's style.

| | |
|---|---|
| ![Player](screenshots/player.jpg) | ![Audio panel](screenshots/player-audio.jpg) |

---

## Install

1. Download `skin.arcticlite-<version>.zip` from the [Releases](../../releases) page.
2. In Kodi go to **Settings → Add-ons → Install from zip file**. If Kodi asks, allow installs from unknown sources.
3. Pick the zip. On a Fire TV you can copy it to the `Download` folder (for example with `adb push`, or the Downloader app) and browse to *External storage → Download*.
4. Go to **Settings → Interface → Skin** and choose **Arctic Lite**.

The first time the skin runs it applies a one-time set of defaults (Home layout, vertical sidebar, background and so on) and reloads itself.

### Updating

Install a newer zip over the old one. Kodi only accepts a zip whose version is higher than the installed one.

---

## Home rows

Every row on Home is a Kodi smart playlist in `extras/playlists/`, showing the first 50 matches.

| Row | Shows | Rule | Order |
|---|---|---|---|
| **On Deck** | Movies | Started, not finished | Last played first |
| **In-Progress** | TV episodes | Started, not finished | Last played first |
| **New Movies** | Movies | Not watched yet | Most recently added first |
| **New Shows** | TV shows | Not watched yet | Most recently added first |
| **Recent Shows** | TV shows | Any | Last played first |

"New" means unwatched, not recently added: an old movie you have not watched yet still appears, ordered by when it was added to the library. A TV show counts as watched only when all its episodes are watched.

To change a row, edit the matching `.xsp` file in `extras/playlists/`. They are ordinary Kodi smart playlists.

---

## What is different from Arctic Fuse 3

**Removed:**

- The Skin Variables and TMDb Helper dependencies, and everything that needs them: online ratings and extra info rows, trailers, Trakt, cast and similar-title lookups.
- The widget and menu editor, the setup wizard, the skin-settings screens for customising Home, hubs and shortcuts.
- Windows for weather, Live TV / PVR, games, music, pictures, seasonal themes and profile switching.
- Studio logos.
- The Customisation, Statistics and Watched tabs in Settings.
- The playback track lists (audio and subtitle). They are replaced by Kodi's native dialogs.
- Unused fonts and hundreds of unused definitions.

**Changed or added:**

- Home, the library views and the sidebar are built from fixed definitions instead of generated ones.
- Search is built into the skin and runs over the Kodi library.
- **Power** is a screen like Home and Search instead of a side panel.
- The context menu is titled **Options**.
- The clock hides the temperature when there is no weather data.

**Skin settings are minimal.** Most customisation in Arctic Fuse 3 went through the add-ons that were removed.

---

## Known limitations

- It is a **movie and TV library skin**. Music, pictures, games, Live TV and weather screens are not included.
- **Fire TV remotes:** Fire OS swallows the remote's *Info* button, so Kodi never receives it. Use the Menu button (context menu → Information) or the *More Information* button instead.
- The coloured remote buttons keep Kodi's default actions, and some of those open windows this skin does not have. Remap them with a keymap if you use them.
- Tested with Kodi 21.3 on Fire OS (Fire TV Stick) and macOS. Other versions and devices are untested.

---

## Credits and licence

Arctic Lite is a fork of **[Arctic Fuse 3](https://github.com/jurialmunkey/skin.arctic.fuse.3)** by **jurialmunkey**, which is itself built on a long line of Kodi skins. All of the design, layouts and artwork are theirs. This fork is not affiliated with or endorsed by the original author. If you like the look, please support the original.

Fonts: [Inter](https://rsms.me/inter/) and [League Spartan](https://github.com/theleagueof/league-spartan) (SIL Open Font License, licences in `fonts/`) and Font Awesome Free icons.

Licensed under the **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0](http://creativecommons.org/licenses/by-nc-sa/4.0/)** licence, the same as Arctic Fuse 3. You may share and adapt it with credit, **not for commercial use**, and under the same licence. See `LICENSE.txt`. Changes from the original are listed above.
