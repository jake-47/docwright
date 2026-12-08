# Fix brightness

*For Debian and Devuan users on XFCE whose laptop still burns their eyes at its lowest setting.*

If your eyes hurt, your head aches, and your sleep is wrecked, do this right now.

## Why

Your laptop is an **alien sun** sitting two feet from your face.

Modern LED screens run on a brutal **450 nm blue light spike**, completely stripped of the red and infrared wavelengths that always accompany blue in real sunlight. Nature never built isolated blue light. Silicon Valley did.

Behind your eyes sit **melanopsin** photoreceptors wired directly into your brain's master clock. Every time that blue spike hits your retina, especially after sunset, your brain gets one loud, unambiguous order: *it is solar noon.*

Here is what that signal does:

* **Melatonin craters.** Harvard researchers had 12 people read before bed on an iPad versus a paper book. On the screen, melatonin dropped **55%**, their circadian clock shifted **90 minutes late**, they took longer to fall asleep, and they woke up foggy after the exact same eight hours in bed.
* **Cellular repair stalls.** Melatonin is not just a sleep trigger. It runs overnight mitochondrial repair. Trash melatonin night after night and you pay for it in headaches, eye strain, flat dopamine, and poor recovery.
* **Dim white light is still a trap.** A white LED is just a blue emitter coated in yellow phosphor. Turning white light down lowers the volume, not the spectrum. Blue photons still slam your melanopsin and tell your brain daytime never ended.

Biology runs on light physics, not willpower. You cannot out-supplement staring into a blue floodlight at 10 PM. Fix the light hitting your eyes first. It takes five minutes and costs nothing.

## How it works

You cut the light in two stages:

1. **The hardware backlight first.** Drop the lamp behind the screen to its absolute floor. This stops photons at the source and saves battery.
2. **`xsct` second.** Once the lamp will not go lower, `xsct` scales the display signal down, and after sunset, drops the blue channel to zero across every pixel on screen, pure white included. No background daemon, no config file, and no screen name to hunt down.

## Setup

### 1. Unlock 100 backlight steps

XFCE defaults to about 10 clunky brightness notches, so the lowest step is still far too bright. Unlock 100 steps in one line:

```bash
xfconf-query -c xfce4-power-manager -p /xfce4-power-manager/brightness-step-count -n -t int -s 100

```

No output expected.

<aside> Or do it in the menu: open Applications, Settings, Power Manager, General, and set Brightness step count to `100`. </aside>

Now hold brightness-down until the backlight bottoms out. If the screen goes pitch black, tap brightness-up once or twice.

### 2. Install `xsct`

```bash
sudo apt install xsct

```

If your Debian or Devuan install uses a root password instead of `sudo`, switch to root with `su -` and run `apt install xsct`.

### 3. Add two aliases

Open `~/.bashrc` with `mousepad ~/.bashrc` and paste this at the bottom:

```bash
# Screen brightness and night red
alias br='xsct 6500'
alias brr='xsct 1000'

```

Save the file and load it:

```bash
source ~/.bashrc

```

### 4. Kill white surfaces everywhere

A white web page at 60% brightness is still a headlamp in a dark room. Strip white out across the system:

* **XFCE:** Open Applications, Settings, Appearance, Style, and pick `Adwaita-dark` or any dark theme.
* **Firefox:** Open Settings, General, Website appearance, and pick **Dark**. Then install [Dark Reader](https://addons.mozilla.org/firefox/addon/darkreader/) so stray white sites stop blasting your retinas.

## Daily use

### Indoors: keep brightness really low

With the hardware backlight at its minimum, drop the display immediately:

```bash
br 0.7

```

Or darker:

```bash
br 0.6

```

Give your eyes 20 minutes to adjust. Your pupils have been fighting an artificial lamp all day, so normal dimness feels strange for the first quarter hour. Push lower to `0.5` or `0.4` in dim rooms. If you squint or lean in, step up by `0.1`.

**This will not work in sunlight.** No dim backlit screen can compete with the sun, and cranking an LED backlight outdoors just turns it into a blue torch. If you work outside, use a screen that reflects sunlight instead of fighting it: **e-ink** devices such as a Boox, Kindle, or e-ink monitor for reading and writing, or a **Daylight Computer** if you need smooth scrolling. Better yet, get real morning sun in your eyes before you open the laptop at all.

### After sunset: go deep red

The minute the sun drops, blue light has zero business hitting your retina. Skip half-red compromises. Kruse's rule here is blunt: melanopsin does not stop at 450 nm blue. It responds into blue-green past 500 nm, and even a trickle of short-wavelength light after dark blunts melatonin and tells your brain the sun is still up.

Switch straight to deep red:

```bash
brr 0.6

```

Or darker at `brr 0.5`. At `1000` K, `xsct` drives the blue channel to absolute zero across every pixel, including white text and PDFs, and crushes green down to under 20%, leaving deep campfire light that stays readable without leaking blue into your eyes.

### How to reset

- **From `br` dim mode:** run `br 1` to return to full normal brightness.
- **From `brr` deep red mode:** run `br 1` to return to full normal brightness and color. 
- In the morning, you can also go straight from deep red to indoor dim mode with `br 0.7` or `br 0.6`. Every `br` command resets color temperature back to normal automatically, so you do not need to run `br 1` first.