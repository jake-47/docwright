# Fix brightness

This is for Debian and Devuan users on XFCE.
It is for anyone whose laptop is still too bright at its lowest setting.

## Why

Why is the screen you stare at all day as bright as a lamp?

People whose work depends on their eyes turn the lights down.
In World War II, American submarines lit their control rooms red at night, so the crew could still see in the dark when they surfaced.
In 1984 the US Navy compared red with dim white, and recommended dim white for general night lighting.
They changed the colour.
They kept it dim.

Your screen also tells your body what time it is.
Blue light tells your brain it's day, and your brain holds back melatonin, the hormone that makes you sleepy.
A screen gives off a lot of blue.

Harvard researchers had 12 people read before bed for four hours a night, five nights in a row.
They did it once on an iPad at full brightness, and once with a paper book.
With the iPad:

- Their melatonin dropped by 55%.
- Their body clock ran an hour and a half late.
- They took 10 minutes longer to fall asleep.
- They were sleepier the next morning, after the same eight hours in bed.

You can fix this in about ten minutes, for free.

## How it works

You darken the screen in two stages:

1. **The backlight.** This is the lamp behind your screen. Your brightness keys control it. You turn it down to its lowest step.
2. **The picture.** When the lamp won't go lower, `xrandr` darkens the picture itself. At `0.5`, white is sent to the screen at half strength.

Do the backlight first.
It cuts the light at the source and saves battery.
`xrandr` does neither: the lamp stays as it was.

## First time setup

### 1. Set brightness to 100 steps

XFCE normally gives you about 10 brightness steps.
The lowest of those can still be far too bright.
With 100 steps, you can get much closer to the bottom.

1. Open the Applications menu, then Settings, then Power Manager.
2. On the General tab, find "Brightness step count".
3. Set it to `100`.
4. Close the window.

### 2. Bring it to the minimum

Hold down the brightness-down key until it stops getting darker.
On many laptops you hold Fn at the same time.

If the screen goes fully black, press brightness-up once or twice.

Still too bright?
Go on.

### 3. Install xrandr

Open a terminal: Applications menu, then Terminal Emulator.
Paste with Ctrl+Shift+V, then press Enter.

```bash
sudo apt install x11-xserver-utils
```

`xrandr` is inside this package.
It asks for your password.
Nothing shows while you type it; that's normal.
It either installs, or says `x11-xserver-utils is already the newest version`.
Both are fine.

### 4. Find your screen's name

```bash
xrandr | grep " connected"
```

It prints a line like this:

```
eDP-1 connected primary 1920x1080+0+0 (normal left inverted right x axis y axis) 309mm x 174mm
```

The first word is your screen's name.
Laptop screens are usually `eDP-1` or `LVDS-1`.
If you see two lines, the other one is an external monitor.

This guide uses `eDP-1`.
If yours is different, put your name in its place in every command.

### 5. Darken it

```bash
xrandr --output eDP-1 --brightness 0.5
```

The screen gets darker at once, and the command prints nothing.

To put it back:

```bash
xrandr --output eDP-1 --brightness 1
```

`1` is normal.
Never use `0`: it turns the whole picture black.
If you do, type the reset line blind and press Enter.

### 6. Set XFCE to dark

A white page at half strength is still the brightest thing in the room.
Get rid of the white.

1. Open the Applications menu, then Settings, then Appearance.
2. On the Style tab, pick `Adwaita-dark`, or any style with "dark" in its name.

Your menus and windows turn dark at once.

### 7. Set your browser to dark

In Firefox:

1. Open the menu, then Settings. On the General tab, find "Website appearance" and pick Dark. Sites that have a dark version now use it.
2. For every other site, install [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/). Click "Add to Firefox", then "Add".

Dark Reader is free and open source.
Firefox warns that it can access your data on all websites.
It needs that to recolour the pages.
If you don't want it on your bank, open the bank's site, click the Dark Reader icon, and turn it off for that site.

## Optional but recommended: shortcuts

Those commands are too long to type every night.
This makes them short:

| You type | What you get |
| --- | --- |
| `br 0.4` | 40% brightness, normal colours |
| `br 1` | Back to normal |
| `red` | Red screen |
| `deepred` | Deep red screen |

`xr` does the same as `br`, so `xr 0.4` works too.
Use whichever you remember.

### 1. Open your bash settings

```bash
mousepad ~/.bashrc
```

A text file opens.
Bash reads it every time you open a terminal.

### 2. Paste this at the very end

```bash
# Screen brightness and colour
BR_SCREEN="eDP-1"   # your screen's name

br() {
	case "${1:-}" in
		1|1.0|0.[1-9]|0.[1-9][0-9]) xrandr --output "$BR_SCREEN" --gamma 1:1:1 --brightness "$1" ;;
		*) echo "Give a number from 0.1 to 1, such as: br 0.4" ;;
	esac
}
xr() { br "$@"; }
red() { xrandr --output "$BR_SCREEN" --gamma 1:0.4:0.4 --brightness 0.6; }
deepred() { xrandr --output "$BR_SCREEN" --gamma 1:0.05:0.05 --brightness 0.6; }
```

If your screen isn't `eDP-1`, change it on the `BR_SCREEN` line.
Save with Ctrl+S and close the window.

### 3. Load it

```bash
source ~/.bashrc
```

It prints nothing.
New terminals load it by themselves.

### 4. Test it

```bash
br 0.4
```

The screen darkens.

```bash
br 1
```

It's back to normal.

`br` refuses anything below `0.1`, so you can't black out your screen by accident.

## Everyday use

### Darken the screen

1. Hold brightness-down until it stops.
2. Open a terminal and type `br 0.6`.
3. Still too bright? `br 0.4`.

Your setting is lost when you restart, and sometimes after sleep.
Type it again.

Without the shortcuts:

```bash
xrandr --output eDP-1 --brightness 0.4
```

### Go red at night

Red takes out most of the blue.
Use it in the last hours before bed.

```bash
red
```

Or:

```bash
deepred
```

To get back to normal:

```bash
br 1
```

Without the shortcuts:

```bash
xrandr --output eDP-1 --gamma 1:0.4:0.4 --brightness 0.6     # red
xrandr --output eDP-1 --gamma 1:0.05:0.05 --brightness 0.6   # deep red
xrandr --output eDP-1 --gamma 1:1:1 --brightness 1           # reset
```

The three `--gamma` numbers are red, green and blue.
Lower green and blue, and the screen turns red.
Change `0.6` to make it brighter or darker.

<aside> Pure white stays white in red mode.
`--gamma` changes every shade except the very brightest one.
That's why you set up dark mode first: with few white pages left, there's little white to see.
If you want white to turn red too, run `sudo apt install redshift`, then `redshift -P -O 1000 -b 0.6`.
To undo it, run `br 1`. </aside>

### Give your eyes time

The first time, it will look too dark.
Your eyes need 20 to 30 minutes to get used to the dark.
Go down in steps: `br 0.8` tonight, `br 0.6` in a few days, then `br 0.4`.

If you squint or lean in, it's too dark for that room.
Go up a step.

### Outdoors, use a different screen

This is for indoors.
In sunlight, a dark screen is unreadable.
Even a bright one struggles, because it has to outshine the sun.

For outdoors, get a screen that uses the sunlight instead:

- **E-ink**, such as a Kindle, a Boox or an e-ink monitor. It looks like paper. It's slow, so it suits reading and writing, not video.
- **Daylight Computer.** A tablet with a paper-like screen that's fast enough to scroll and watch video. It's black and white.

## Fix a problem

| What you see | What to do |
| --- | --- |
| `xrandr: command not found` | Do setup step 3. |
| `warning: output eDP-1 not found; ignoring` | Your screen has another name. Do setup step 4, and fix the `BR_SCREEN` line. |
| `br: command not found` | Run `source ~/.bashrc`. If it still fails, do the shortcuts section again. |
| The screen is black | Type `br 1` and press Enter, even though you can't see it. If nothing happens, restart. |
| The command runs, but nothing changes | You may be on Wayland, where `xrandr` can't darken the screen. Run `echo $XDG_SESSION_TYPE`. If it prints `wayland`, log out and pick an Xfce or Xorg session on the login screen. |
| The colours snap back by themselves | Another program is setting them, such as Redshift. Close it. |
| Screenshots look normal | That's right. `xrandr` darkens what reaches your screen, not the picture itself. |