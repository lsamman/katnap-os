<div align="center">

<img src="images/icon.svg" width="112" alt="A Kat asleep on a crescent moon">

# KatNap

**A free Linux system about space and cats.**<br>
A desktop for your PC, a console for your TV, and a Kat that lives in both.

[**Download**](https://github.com/lsamman/katnap-os/releases/latest) · [Website](https://lsamman.github.io/katnap/) · [Make your Kat](https://lsamman.github.io/katnap/#your-kat) · [What’s new](https://lsamman.github.io/katnap/#notes)

<a href="https://lsamman.github.io/katnap/#trailer"><img src="images/trailer.webp" width="860" alt="Watch the trailer: Saturn and its moons, with the KatNap name below"></a>

*Watch the trailer. It takes a minute.*

</div>

> [!NOTE]
> This is an early version. Most testing happens in virtual machines, and it has run on very few real PCs so far.

## A desktop among the stars

<img src="images/desktop.webp" alt="The desktop with a file window, half in dark mode and half in light mode">

- **Liquid glass** on windows, menus, the dock and the top bar. It bends what's behind it, stretches when you pull it and lights up when you press it.
- **Light mode is cosmic latte**, the average colour of the universe. Dark mode comes in five coats, from Night Prowl to Supernova.
- **Two desktops**: KatNap, with a dock, a menu bar and your Kat, or Simple, with one slim bar and nothing that moves by itself. Pick one in setup and switch whenever you like.
- **Weather** for the place you choose, on the desktop or in the bar. Your Kat tells you when to take an umbrella.
- **Batteries** of headphones, controllers and mice, next to the clock
- **Quick look, window layouts, a nap timer and phone link**, and Windows programs with a double click
- **Larger text, high contrast, colour filters and a screen reader**, from the first screen on

| | |
|---|---|
| <img src="images/glass.webp" alt="A see-through file window in front of Earth"> | <img src="images/colours.webp" alt="Settings in two of the five dark coats, Andromeda and Supernova"> |
| Glass that bends the Earth behind it | Two of the five coats |
| <img src="images/weather.webp" alt="A weather card on the desktop"> | <img src="images/terminal.webp" alt="The terminal showing Saturn with cat ears"> |
| Weather, if you want it | Saturn has ears. Type `fastfetch` to meet it. |
| <img src="images/simple.webp" alt="The Simple desktop: one slim glass bar, with the app menu open over a file window"> | <img src="images/which.webp" alt="Setup asks which desktop you want, with a picture of each"> |
| Simple, for a PC that does more than games | Choose your desktop in setup |

## Pick up a controller, and it's a console

<img src="images/home.webp" alt="The console's Home screen: games circle the Earth, with Kats lying along its edge">

- **A screen of its own**, built on Valve's gamescope. Launchers, sign-ins and small windows open inside it, and your controller can click, scroll and type in all of them.
- **Your games circle a planet**, and your friends' Kats lie on it while they play
- **Your whole Steam and Epic library** shows up by itself, with a Download button on games you don't have yet
- **Every game has its own page**, with your hours, the friends who play it, and its own frame limit, power, brightness and controller layout
- **Make it yours**: borders, corners, sizes, highlight colours, and a job for every button and key
- **A menu over your running game** has volume, brightness, music, friends and a social page that can keep playing in the background
- **Your Spotify playlists**, liked songs and albums open right in the music panel. That needs Premium and a Client ID from Spotify's site.
- Works with Xbox, PlayStation, Nintendo and Steam controllers, touch, or a keyboard. Steam Controllers have only been tested in simulation.

| | |
|---|---|
| <img src="images/page.webp" alt="A game's own page, with hours played and friends"> | <img src="images/library.webp" alt="The Library, with covers in rows"> |
| A page for every game | The Library |
| <img src="images/menu.webp" alt="KatNap's glass menu over a game: resume, home, pause, close, and the controller as a mouse"> | <img src="images/batteries.webp" alt="The menu on Home, with sound, brightness, power and the batteries of headphones and a controller"> |
| The menu over your game | Batteries, sound and power, one button away |
| <img src="images/looks.webp" alt="Settings for how games look"> | <img src="images/setup.webp" alt="The first screen of setup: install KatNap, or try it first"> |
| How games look is up to you | Setup, all by controller if you like |

## Everyone gets a Kat

<img src="images/maker.webp" alt="The Kat maker, with a wizard hat chosen">

- **47 things to change**, plus expressions, poses and backgrounds for a profile picture
- **Share it** by QR code, photo, file or link. Friends on Steam can find it through your profile.
- **Your friends' Kats move in** and nap on your Home screen
- **Meet others with Flybys**: when two KatNap devices come near each other, their Kats swap over Bluetooth and move into each other's Litter. It's off until you turn it on, sends nothing about you, and is brand new: so far it has only been tested with simulated Bluetooth.
- No KatNap yet? [Make one in your browser](https://lsamman.github.io/katnap/#your-kat).

<img src="images/litter.webp" alt="Litter: Kats you have just met wave from the edge of a moon, next to your own">

## And the rest is space

<img src="images/saturn.webp" alt="Saturn and its moons, shown while you're away">

- **32 worlds** to put your Home screen on, wearing NASA's own maps
- **Planets and their moons** drift by when you leave the PC alone

<img src="images/worlds.webp" alt="The Home screen on Mars and on Neptune">

## Get it

1. Download the newest `.iso` from [Releases](https://github.com/lsamman/katnap-os/releases/latest).
2. Write it to a USB stick of 4 GB or more, with [Rufus](https://rufus.ie) (choose "DD image" if it asks) or [balenaEtcher](https://etcher.balena.io). That erases the stick.
3. Restart, and choose the stick in your PC's start-up menu.

You need a 64-bit PC with UEFI and Secure Boot turned off. Trying KatNap from the stick changes nothing on the PC. **Installing it erases the whole disk you choose**, so copy anything you want to keep somewhere else first.

Steam, Epic Games and NVIDIA's own driver aren't on the stick. KatNap downloads them when you first need them.

## Updates

Installed systems update themselves under Settings, Updates, and make a restore point first. KatNap's own parts come from the [packages](https://github.com/lsamman/katnap-os/releases/tag/packages) release here, and everything else comes from Arch Linux. KatNap's own packages aren't signed yet.

## Source

Each release has its source code next to the ISO, under the GPL (version 3 or later) unless a file says otherwise. The rest of the ISO is unchanged Arch Linux packages, with their sources at https://gitlab.archlinux.org/archlinux/packaging and older versions at https://archive.archlinux.org.

## Credits

KatNap is built on [Arch Linux](https://archlinux.org) and [KDE Plasma](https://kde.org/plasma-desktop/). The console's screen is a changed copy of Valve's [gamescope](https://github.com/ValveSoftware/gamescope), under the BSD 2-Clause licence. Its worlds are NASA's maps, [credited here](https://lsamman.github.io/katnap/worlds.txt). Weather data by [Open-Meteo.com](https://open-meteo.com), under CC BY 4.0. Text is set in Inter and Unbounded, both under the Open Font License.

The games in the trailer and the pictures are free to play, and their artwork is shared under open licences. It's cropped to fit. KatNap doesn't come with these games.

| Game | Artwork by | Licence |
|---|---|---|
| [The Battle for Wesnoth](https://www.wesnoth.org) | The Battle for Wesnoth Project | GPL 2 or later, CC BY-SA 4.0 |
| [0 A.D.](https://play0ad.com) | Wildfire Games | CC BY-SA 3.0 |
| [Thrive](https://revolutionarygamesstudio.com) | Revolutionary Games Studio | CC BY-SA 3.0 |
| [Veloren](https://veloren.net) | The Veloren contributors | GPL 3 |
| [Mindustry](https://mindustrygame.github.io) | Anuken | GPL 3 |
| [SuperTuxKart](https://supertuxkart.net) | LCP and QwertyChouskie, logo by rastapax | CC BY-SA 4.0, logo CC BY-SA 3.0 |
| [Space Station 14](https://spacestation14.com) | “terminalstation” by aserovich | CC BY-SA 3.0 |
| [SuperTux](https://www.supertux.org) | The SuperTux team | GPL, CC BY-SA |
| [Hedgewars](https://www.hedgewars.org) | The Hedgewars Project | GPL 2 |
| [Freedoom](https://freedoom.github.io) | The Freedoom contributors | BSD |

The trailer, its music and the pictures here are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), apart from the games' own artwork, which keeps the licences above. The friends in them are made up.

KatNap isn't connected with Arch Linux, KDE, NASA, Valve, Epic Games, NVIDIA or any of these games.
