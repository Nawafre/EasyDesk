# EasyDesk 5

A Windows desktop organizer with independent app bars and a gallery of 115 widget designs. Keep one display focused on shortcuts and system information, and leave the other nearly clear.

[**Browse releases for Windows x64**](https://github.com/Nawafre/EasyDesk/releases) · **English / العربية**

![Example layout with digital and analog clocks, prayer times, Arabic lettering, system performance and media widgets](widgets.png)

*Example widget layout. Fonts, sensor readings and wallpaper effects vary by system.*

## Set up your desktop

1. Extract the complete release into a folder you can write to. Run **easydesk 5.exe** on 64-bit Windows.
2. Open EasyDesk from the notification area. Use **App Bars** to organize shortcuts and **Widgets** to browse designs.
3. Pick a design, preview its settings, and place it on your desktop. Lock the position once the layout feels right.

## What you can do

| Area | Features |
| --- | --- |
| Launchers | Organize apps, games, files and folders into bars. Browse installed apps and use quick access for common folders. |
| Desktop | Move, resize, hide and lock widgets independently. Keep launcher groups separate from the widget gallery. |
| Glass | Adjust blur, tint, rim lighting, shine and refraction. Live wallpaper rendering depends on the graphics driver, Windows compositor and wallpaper type. |
| Time and date | Choose digital, analog, hybrid and world clocks. Add countdowns, dot calendars, Gregorian or Hijri dates and Arabic calligraphy. Settings vary by design. |
| Calendar | View a month, week, timeline or agenda. Add local events and import iCalendar files. |
| Weather | Search cities, compare two locations and display current conditions, wind or forecasts. Weather and city searches use Open-Meteo. |
| Prayer | Choose a city, calculation method, Asr convention and time offsets. Select a schedule, next-prayer countdown or tasbih counter. |
| System | Display CPU, GPU and memory readings, graphs and device batteries where the hardware provides them. App usage tracking is optional. |
| Personal | Add notes, tasks, quotes, photos with custom crops, or media controls. Available playback controls depend on the active player. |
| Languages | Switch between English and Arabic. The interface includes Tajawal, Inter and IBM Plex Sans Arabic. Specialized widget fonts fall back when unavailable. |

## Data and troubleshooting

EasyDesk stores settings under `%LOCALAPPDATA%\easydesk 5`. Exit the app before backing up or restoring this folder. Your configuration may include local paths, city preferences and personal text. Keep it out of the repository.

If a sensor is missing, check device support first. If live refraction is unavailable, test blur separately with a static wallpaper. Optional features depend on Windows and device support.


## Release channels

- **Stable** is the recommended channel for everyday use.
- **Beta** is for preview builds when available. Keep a backup of your settings before testing.

Download the portable ZIP from Releases for a first installation. The standalone EXE is also used by the updater. Update signatures authenticate the release manifest. They are separate from a Windows Authenticode signature.

## Distribution

This repository hosts downloads, public update metadata and documentation. GitHub-generated source archives contain only the contents of this distribution repository.

Weather data and geocoding by [Open-Meteo](https://open-meteo.com/). The portable package includes third-party notices and font licenses. [HeadsetControl 4.3.0 source](https://github.com/Sapd/HeadsetControl/releases/tag/4.3.0).
