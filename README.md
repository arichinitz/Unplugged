# Unplugged

A phone-free smart alarm clock that wakes you up to your own music. Songs live on an SD card, so there's no need for a phone in the bedroom. Made for kids who aren't allowed phones overnight and for adults who want less screen time.

## Why
I don't keep my phone in my room at night, and standard alarm tones jolt me awake. I wanted to wake up to music, but every clock I found that plays music needs a phone to stream it.

## Features
- Custom menu UI on a 20×4 LCD with large-digit clock display
- Two built-in playlists: "Camp Wake Up" (19 tracks, fixed first song then shuffled) and "Lock In" (8 tracks, fully shuffled)
- Any playlist can be set as the alarm or played immediately
- Alarm fades in: volume starts at 1 and rises one step every 3 s up to 15
- Adjustable volume (0-30) and backlight toggle
- Runs on batteries or wall power

## Hardware
| Part | Role |
|---|---|
| Arduino Uno | Controller |
| DFPlayer Mini + microSD card + speaker | MP3 playback (SoftwareSerial, pins 10/11) |
| PCF8523 RTC | Timekeeping (I2C) |
| 20×4 I2C LCD (address 0x27) | Display |
| 4 buttons: Select (2), Down (3), Up (4), Back (5) | Controls (`INPUT_PULLUP`) |
| 3D-printed front, back, and bottom shell | Fusion 360 (`.f3d` files in this repo) |

## Software
- Arduino IDE, C++ (`DFRobotDFPlayerMini`, `RTClib`, `LiquidCrystal_I2C`, `SoftwareSerial`, `Wire`)
- Code: [`AriChinitzUnpluggedClock.ino`](AriChinitzUnpluggedClock.ino)

## How it works
- The RTC is read once per second and the clock face redraws only when the time changes.
- Menus run as a state machine: Clock → Main menu → Alarm, Sound, or Songs → Playlist action (Play now / Set as alarm) → Playlist picker.
- Playlists are shuffled with Fisher-Yates at the moment they start. The random seed comes from a floating analog pin.
- When the alarm time matches, the clock plays the chosen playlist and ramps up the volume.

## How to use
1. Format a microSD card as FAT32, create a folder named `mp3`, and copy songs in as `0001.mp3`, `0002.mp3`, and so on, one at a time in order.
2. Edit the playlist arrays at the top of the sketch to match your track numbers. The header comment explains how to add a new playlist.
3. Upload the sketch to the Uno.
4. Use Up/Down to move, Select to choose, and Back to go back. Set the alarm time and pick a playlist.

## Results
I use it every morning and wake up to music instead of an alarm tone.

## Status
In daily use. Known issues and next steps:
- The RTC drifts about one minute fast per month. A more accurate RTC would fix it.
- Move from point-to-point wiring to a PCB.
