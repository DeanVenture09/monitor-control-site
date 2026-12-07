# Monitor Control

A Windows app that puts every monitor's settings in one window. It sets each monitor's brightness, contrast,
picture mode and input without the monitor's buttons. It adds the gamma and vibrance controls NVIDIA cards have on
an AMD graphics card, to see into the shadows in games. And it keeps saved setups for gaming, night and movies
that put every screen back with one click.

Most of it also works from the [command line](#command-line), for a shortcut or a script.

It has only been tested with Dell and Alienware monitors and an AMD Radeon graphics card. For other brands, see
[Use it with your monitor](#use-it-with-your-monitor).

It is an unofficial project, not affiliated with Dell, Alienware, AMD or NVIDIA.

![Monitor Control in dark mode: a Saved setups bar on top, a card for each of three screens with brightness, contrast, gamma, vibrance, mode and input, and an All screens panel with presets](screenshot.png)

## Pictures

All pictures are the app with three screens connected. They leave out the monitor's model name, which the app
shows under each screen's title.

| Light mode | A screen's mode list | The saved setups list |
|---|---|---|
| ![Monitor Control in light mode](light.png) | ![The mode list open on the left screen, in dark mode](modes.png) | ![The saved setups list open, in light mode](setups.png) |

## Getting it

There is no download: the app's source code is private. This repo holds the
[project page](https://deanventure09.github.io/monitor-control-site/) and the pictures.

## Using it

| Part | What it does |
|---|---|
| **Saved setups** | Across the top: the list of setups, **Load**, **Save as…**, **Delete** and **Use at sign-in**. See [Saved setups](#saved-setups) |
| **Dark mode** | Top right: a dark or a light window. See [Dark and light](#dark-and-light) |
| **Screen cards** | One card per screen, named by where it sits: Left, Middle and Right with three screens, Left and Right with two, Monitor 1, Monitor 2 and so on with any other number. The monitor's model name is under the title, and the Windows main display says "main screen" |
| **Monitor** | The monitor's own brightness and contrast. See [Brightness and contrast](#brightness-and-contrast) |
| **Graphics card color** | Brightness, contrast, gamma and vibrance on the graphics card's side, with a **Reset** for that screen. See [Gamma, vibrance and card color](#gamma-vibrance-and-card-color) |
| **Mode** | The monitor's picture mode. See [Modes](#modes) |
| **Input** | A button for each of the monitor's inputs. The one it's on is blue. See [Inputs](#inputs) |
| **All screens** | A brightness, a gamma and a vibrance slider that move every screen together, each with preset buttons, plus **Reset color** and **Refresh**. See [All screens](#all-screens) |
| **Status line** | At the bottom: what the last click did, or what went wrong |

### Brightness and contrast

The **Monitor** sliders are the monitor's own brightness and contrast, from 0 to 100: the same settings as its
menu buttons. The app talks to each monitor over DDC/CI, so DDC/CI has to be on in the monitor's menu. A value is
sent when the slider stops moving.

A screen that doesn't answer shows **n/a**, and the status line asks whether DDC/CI is on.

### Modes

The mode list is mapped for Dell and Alienware monitors: Standard, FPS, MOBA/RTS, RPG, SPORTS, Game 1, Game 2,
Game 3 and ComfortView. Each screen lists Standard plus the modes its own capability list offers, so two monitors
can show different lists.

Warm, Cool and Custom Color can only be picked on the monitor itself. While one of them is on, the list shows it
as "(set on monitor)".

After a mode change the app reads the screen's mode, brightness and contrast again, and the status line says
which mode the monitor reports. The FPS, MOBA/RTS and RPG names come from the order in Dell's manual, so check the
monitor's menu if one looks wrong.

### Inputs

Each screen gets a button for every input its capability list names, such as DP, HDMI 1 and HDMI 2. The one it's
on is blue.

A click on another input asks first, because the PC picture leaves that screen. If nothing is plugged into that
port, the screen shows "No signal". To come back, click the input the PC is plugged into on that screen's card, or
use the input button on the monitor.

Switching away and back from the app hasn't been tested yet, so keep the monitor's button in mind.

### Gamma, vibrance and card color

The **Graphics card color** rows change the picture on the graphics card's side, screen by screen. The monitor's
own settings stay as they are.

- **Gamma**, from 0.50 to 3.00, is the Windows gamma ramp. Above 1.00 it lifts dark areas and leaves bright parts
  alone. It is a Windows display setting and doesn't touch the game. It stays on after the window closes.
- **Vibrance** is the AMD driver's saturation, the same value as Adrenalin > Display > Custom Color. It is AMD's
  version of NVIDIA's digital vibrance.
- **Brightness** and **Contrast** are the AMD driver's color values too.
- Vibrance, brightness and contrast show as 0 to 100%, and 50% is normal. They need an AMD card: on NVIDIA or
  Intel they show n/a. Gamma is a plain Windows call, so it should work on most graphics cards.
- **Reset** puts that screen's gamma back to 1.00 and the other three back to 50%.

Windows resets gamma after a restart, sleep or a resolution change, and some games reset it in exclusive
fullscreen, so play in borderless windowed. When it resets, load your setup again or click a gamma button.

Each time the window comes to the front, it reads the gamma and the card's values back, so the sliders show what
is really set.

### All screens

The three sliders move every screen together: brightness (the monitors' own), gamma and vibrance. Each one starts
at the screens' average. The buttons beside them are presets:

| Row | Buttons |
|---|---|
| Brightness | **Day 75**, **Evening 45**, **Night 20** |
| Gamma | **Normal 1.0**, **Games 1.5**, **Strong 2.0** |
| Vibrance | **Normal 50%**, **Vivid 65%**, **Strong 80%** |

A button always sends its value, even when the slider already shows it. **Reset color** puts the graphics card
color of every screen back to normal. **Refresh** reads every monitor again.

### Saved setups

A setup stores, for every screen, the monitor's brightness, contrast and mode, and the graphics card's brightness,
contrast, gamma and vibrance. It never stores or changes the input.

- **Load** applies the setup picked in the list.
- **Save as…** asks for a name and stores what the screens show now. A name that is already there is replaced,
  after a confirm.
- **Delete** removes the picked setup, after a confirm.
- **Use at sign-in** applies the picked setup each time you sign in to Windows. Only one setup can have it.

The app comes with three, with the same values on every screen:

| Setup | Mode | Brightness | Contrast | Gamma | Vibrance |
|---|---|---|---|---|---|
| Gaming | FPS | 75 | 75 | 1.5 | 65% |
| Night | ComfortView | 20 | 75 | 1.0 | 50% |
| Movies / TV | Standard | 55 | 75 | 1.0 | 55% |

The graphics card's brightness and contrast are 50% (normal) in all three. Save your own to match your screens.

- **Matching screens:** a saved screen is matched by its position (Left, Middle, Right) and its model. If the
  number of screens changed since the setup was saved, only a model that shows up once on both sides is matched,
  and the app says how many saved screens it couldn't find.
- **At sign-in:** Monitor Control waits 15 seconds for the screens, applies the setup, then puts the gamma and
  colors back once more 45 seconds later. It only runs at sign-in, so it doesn't help after sleep or a resolution
  change.
- **The file:** saving writes `setups.json` next to the exe and keeps the last 10 versions in a `setup backups`
  folder. If `setups.json` can't be read, the app won't save over it.
- **Names** can't contain `"` or `\`, can't be `list`, and can be up to 60 characters. The name goes on the
  sign-in command line.

### Dark and light

**Dark mode** (top right): the window is dark gray by default, with a dark title bar. Untick it for a light
window: light gray behind white cards, with dark text. It switches at once, and the window opens the same way next
time.

### When the screens change

After a resolution or refresh-rate change, or when a monitor goes off or on, the app connects to the monitors
again and reads them. If a screen was switched on or off since the window opened, the status line says to close
and reopen Monitor Control to see every screen.

## Command line

The same exe works from a terminal, a shortcut or a script.

```
MonitorControl.exe                          open the window
MonitorControl.exe list                     every screen and its values
MonitorControl.exe brightness 40 left       the left monitor's brightness
MonitorControl.exe contrast 75              every monitor's contrast
MonitorControl.exe mode fps right           a picture mode
MonitorControl.exe input hdmi1 middle       switch one screen's input
MonitorControl.exe preset night             a brightness preset on every screen
MonitorControl.exe gamma 1.5                gamma on every screen
MonitorControl.exe vibrance 70              vibrance on every screen
MonitorControl.exe color reset              graphics card color back to normal
MonitorControl.exe setup "Gaming"           apply a saved setup
```

| Command | What it does |
|---|---|
| `list` | Prints every screen: its position, model, connection, brightness, contrast, input, mode and the inputs it has, then the graphics card's brightness, contrast, gamma and vibrance |
| `brightness N [screen]` | The monitor's brightness, 0 to 100 |
| `contrast N [screen]` | The monitor's contrast, 0 to 100 |
| `mode NAME [screen]` | A picture mode: `standard`, `fps`, `rts` (or `moba`), `rpg`, `sports`, `game1`, `game2`, `game3` or `comfortview` (or `comfort`). A screen that doesn't offer the mode is named, and the run counts as failed |
| `input NAME screen` | Switch one screen's input: `dp`, `dp2`, `hdmi1`, `hdmi2`, `usbc`, or a code like `0x11`. It needs exactly one screen, and it doesn't ask first |
| `preset day\|evening\|night` | Brightness 75, 45 or 20 on every screen |
| `gamma N [screen]` | Gamma from 0.5 to 3.0, or `normal` |
| `vibrance N [screen]` | Vibrance from 0 to 100, or `normal`. It needs an AMD card |
| `color reset [screen]` | Gamma back to 1.0, and the graphics card's brightness, contrast and vibrance back to normal |
| `setup list` | The saved setups, and when each was saved |
| `setup "NAME"` | Apply a saved setup. With `/startup` after the name it waits 15 seconds first and puts the color back once more 45 seconds later: that is what **Use at sign-in** runs |

- A screen is `all` (the default), `left`, `middle` or `right`, or a monitor's model name. With two screens they
  are `left` and `right`. With any other number they are `"Monitor 1"`, `"Monitor 2"` and so on. A model name that
  two screens share picks both.
- Exit codes: 0 means everything worked, 1 that something failed (a screen didn't take a setting, or a saved
  screen wasn't found), 2 a bad command, value or name.
- Not on the command line: the graphics card's brightness and contrast, and **Save as…**, **Delete** and **Use at
  sign-in**. Those are only in the window.
- It is built as a window program, so PowerShell doesn't wait for it. When a script needs the exit code, use
  `(Start-Process .\MonitorControl.exe -ArgumentList 'preset night' -Wait -PassThru).ExitCode`.

## Use it with your monitor

Only Dell and Alienware monitors and an AMD card have been tested. The rest of this comes from vendor docs,
Microsoft's docs and other people's reports.

- **Brightness and contrast** use standard codes, so they work on most monitors once DDC/CI is turned on in the
  monitor's menu. Docks, converters, KVM switches and daisy chains can block it, and laptop screens and most TVs
  don't have it at all.
- **Inputs** use the standard values (DisplayPort, HDMI 1, HDMI 2), but brands bend them. Many recent LG monitors
  switch inputs through a separate channel that Windows' DDC/CI calls can't reach, Samsung often uses its own
  values, and USB-C has no standard value at all.
- **The mode list is mapped for Dell and Alienware only.** Other brands use those codes for other things. On a
  monitor from another brand, don't use the mode list until it's mapped.
- **Some monitors only listen on the input they're showing.** Once you switch one away from the PC, the PC can't
  switch it back. The monitor's own button always can.
- **Gamma** is a plain Windows call, so it should work on most graphics cards. **The card's brightness, contrast
  and vibrance sliders need an AMD card.** On NVIDIA or Intel they show n/a.

## How it works

- **Monitors:** DDC/CI through Windows' own monitor calls (`dxva2.dll`). Brightness is VCP code 0x10, contrast is
  0x12 and the input is 0x60. For the input only the low byte of the monitor's answer counts: the tested monitors
  put a second code in the high byte.
- **Modes (Dell and Alienware):** VCP E2 reports the active mode but ignores writes. Modes are picked with F0
  (most of them) or DC (00 for Standard, 05 for Game 1).
- **Gamma:** the Windows gamma ramp of each display (`SetDeviceGammaRamp`). The value a slider shows is worked out
  from the ramp that is set.
- **Vibrance and card color:** the AMD driver (`atiadlxx.dll`, `ADL2_Display_Color_Get` and
  `ADL2_Display_Color_Set`). The app reads each value's range from the driver and shows it as 0 to 100%. 50% sets
  the driver's default.

## Settings and files

| What | Where |
|---|---|
| Saved setups | `setups.json` next to `MonitorControl.exe`, with the last 10 versions in the `setup backups` folder beside it |
| Dark or light | `HKCU\Software\MonitorControl` in the registry, value `Theme` |
| Use at sign-in | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` in the registry, value `MonitorControl` |

## Notes

- Unofficial. Not affiliated with Dell, Alienware, AMD or NVIDIA.
- Only Dell and Alienware monitors and an AMD Radeon graphics card have been tested.
- Built with help from Claude Code.
