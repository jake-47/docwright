# Habit tracker, v18

This is for Debian and Devuan users with Firefox.
The menu entry and the start at login are tested on XFCE.
It also runs on macOS and Windows: see [On macOS or Windows](#on-macos-or-windows).

## Why

Why do the habits you start keep dying?
Usually not for lack of willpower.
You never saw them slip.
You skip the gym on Tuesday and call it one day.
By Friday it's three, and nobody counted.
A month later you can't remember when you stopped.

It's hard to keep what you don't measure.
This tracker counts every day you did the thing and every day you didn't.
One look at the grid tells you how disciplined you've been.
From across the room, green means you showed up and grey means you didn't.

![The habit tracker page: the week's score, today's habits and the 5-week grid](attachments/habit-tracker.png)

It's built like a game, because games work.
You get a score for the week and a best week to beat.
You get a streak that one slip doesn't break, and two in a row do.
You get milestones: 10, 25, 50, 66, 100 and on.
66 is about when an average habit starts to run on its own.

The game isn't the point.
The point is the habits that stay when the game is over.
So it asks one thing of you: honesty.
Tick what you did.
Leave grey what you didn't.

## What you get

Two files:

- [habit-tracker.py script](#the-habit-tracker-script) is the app. The page you see in Firefox is inside it.
- `habits.md` is your record. It's the only file that holds your data.

`habits.md` is plain text.
You can read it, edit it, back it up and keep it for decades.
Firefox can't write to a file on your disk, so `habit-tracker.py` runs in the background as a small helper.
It hands the page to Firefox and saves `habits.md` each time you tick a box.

### The page

Here is the page on a Friday, with seven weeks logged:

![The habit tracker page: the week's score, today's habits and the 5-week grid](attachments/habit-tracker.png)

It has five parts:

- **The week's score.** Done of what's due this week, against last week by this day and your best week.
- **Today.** What's left, what's next, and a button to save a streak you're about to lose.
- **The grid.** Five weeks of every habit, with its streak, best and total.
- **What to fix.** The habit slipping most, your weakest weekday, and the habit your day leans on.
- **Folds**, closed until you click: this week, month and year compared, the last 12 weeks, each habit, and retired habits.

Every number on it answers one of three questions: what's left today, am I doing better or worse than before, and what should I fix?

## Install

You do this once in a terminal.
To open one, open the Applications menu and pick Terminal Emulator.
Type or paste each command below, then press Enter.
To paste in the terminal, press Ctrl+Shift+V, not Ctrl+V.
A command that works prints nothing, unless the step says what it prints.

### 1. Install what it needs

```bash
sudo apt install python3 firefox-esr
```

It asks for your password.
Nothing shows while you type it; that's normal.
Type it and press Enter.
If it then asks `Do you want to continue? [Y/n]`, press Enter.
It ends either by installing them, or with a line like `python3 is already the newest version` for each one you already have.
Both are fine.

<aside> If it says `is not in the sudoers file`, you set a root password when you installed Debian, and your account can't use `sudo`.
Then type `su -`, give the root password, run the same line without `sudo` in front, and type `exit`. </aside>

### 2. Save the script

Save the [script](#the-habit-tracker-script) in your Documents folder as `habit-tracker.py`.

<aside> `~` means your home folder, so `~/Documents` is your Documents folder. </aside>

### 3. Install the helper

```bash
python3 ~/Documents/habit-tracker.py --install
```

It prints four lines, with your user name in place of `you`:

```
Added /home/you/.config/autostart/habit-tracker.desktop
Added /home/you/.local/share/applications/habit-tracker.desktop
Habits file: /home/you/Documents/habits.md
Bookmark this address: http://127.0.0.1:47815/#k=_7ca2gkV_eU9jJBjkwu-xwhBAkDUjmm9
```

The first line makes the helper start at every login.
The second adds Habit tracker to the Applications menu, under Accessories.
Then your browser opens the page.

The first run creates `~/Documents/habits.md` with three sample habits.
Change or delete them on the page.

The long string after `#k=` is a key.
Yours is different from the one above.
It stops other programs and websites from reading or changing your file.
It stays the same every time.

<aside> If another browser opens instead of Firefox, copy the address it printed into Firefox. </aside>

### 4. Bookmark the page

From now on, the bookmark is the app.
The helper starts at every login, so the bookmark always works.
The menu entry opens the page too.

If you lose the address, this prints it again:

```bash
python3 ~/Documents/habit-tracker.py --url
```

### On macOS or Windows

The script runs on both, with Python 3 from python.org.
Save it in your Documents folder, as in step 2.

On macOS, open Terminal and run:

```bash
python3 ~/Documents/habit-tracker.py --install
```

The first line it prints is `Added /Users/you/Library/LaunchAgents/com.habit-tracker.helper.plist`.
That file starts the helper at every login.

On Windows, open Command Prompt and run:

```
py %USERPROFILE%\Documents\habit-tracker.py --install
```

The first line it prints is `Added login entry HKCU\Software\Microsoft\Windows\CurrentVersion\Run\HabitTracker`.
That entry starts the helper at every login, with no console window.

On both, the next two lines are `Habits file:` and `Bookmark this address:`, as on Linux.
There's no menu entry: the bookmark is the app.
Everywhere this guide says `python3`, Windows uses `py`.

## Everyday workflow

### Open the page

Click the bookmark, or Habit tracker in the Applications menu.
The helper is already running, so the page opens at once.

### Tick a habit

Click a habit's cell for today.
It turns green with a tick.
Click it again to untick it.
The whole cell takes the click, not just the box.

Right-click a cell for more:

- **Done**, **Not done** and **Skip**. The one in green is what the day is now.
- A note line, for something like `deadlift 140 kg`. Press Enter to save the note. Press Esc to close the box without saving.

Click anywhere else and the note is kept, but nothing else changes.
On a rest day the box says Rest day instead of Not done, and has no Skip.

You can tick past days to fix mistakes.
You can't tick days ahead.

### Skip

Skip is for a day you were ill, travelling or hit by an emergency.
It needs a reason.
Click Skip, type the reason, such as `flu`, and press Enter.
The reason is saved as the day's note, so you can see why later.

A skip keeps your streak alive.
It doesn't help your score: the day still counts as due, so the week shows the miss.
That way a skip can never make a week look better than it was.

Only habits with set days have Skip.
A habit with a number of times, such as 5 a week, already has its spare days built in.

Skip lives in the right-click box, not on a plain click, so a stray click can never turn a miss into a skip.

### Undo

Every change shows a bar at the bottom, such as `Ticked Gym · Dec 4`, with an Undo button.
Ctrl+Z does the same.
It goes back up to 30 changes.
The undo history clears when `habits.md` changes outside the page, so an undo can never wipe an edit you made in a text editor.

### The week's score

The big number at the top is the week's score, such as `31 of 42 done this week`.
42 is everything due from Monday to Sunday.
31 is what you've done so far.
The pill beside it is the same as a share: `74%`.
The score starts fresh every Monday, so a bad week never follows you into the next.

The bar under it has two marks:

- **Best week: 92%**, above the bar, with a dot on top. It's your best full week, as a share of what was due.
- **Last week by Thu: 28**, below the bar. It's how far you'd got last week by this same weekday.

The badges beside the score say the same in words:

- `▲ 3 ahead of last week by Thu`, or `▼ 2 behind last week by Thu`.
- `8 more to beat your best week (92%)`. When you pass it, the badge says `Beating your best week (92%)`.

Underlined words have more to say.
Point at them to read it.

### Today

The strip under the bar is today:

```
Today 2/5  ■■□□□  Next up: Gym · Gym bag packed the night before. · 2 more left
```

The squares are today's habits: green for done, grey for not yet, pale for skipped.
**Next up** names the next habit in your order, with its cue.
The green button, such as `Mark Gym done`, ticks it.

If you missed a habit yesterday and its streak is still alive, an amber button appears, such as `Save 12d streak: Gym`.
Do the habit and click it.
That's the rule "never miss twice".

When everything's done, the strip says `All 5 done today.`
If every habit due today was done, it adds `Perfect day`.
If you skipped any, it says `4 of 5 done today. · 1 skipped` instead.

### The grid

Each habit is a row.
Each column is a day.
The grid shows five weeks, Monday to Sunday, ending this Sunday.
A line splits the weeks, and today's column is shaded.

- A green box with a tick is done.
- A grey box is not done.
- A pale box with a dash is a skip.
- A white box with a thick dark edge is today, not yet done.
- An amber box is today, for a habit whose streak you can still save.
- A small dot is a rest day: the habit isn't due that day.
- A thin empty outline is a day still ahead.
- An empty box with a grey edge, before today, is a day before the habit began. You can still tick it.

The legend under the grid repeats these.
A small amber dot in a cell's corner means it has a note.
Point at any cell to see its date, its state and its note.

Above each column are the weekday and the date.
Today's date is dark.
A bold date with a green dot under it is a perfect day.
An underlined date has a note for the whole day.
Click a date to write one.

On a screen 1366 pixels wide or more, all five weeks fit.
On a narrower one the grid scrolls sideways, and the habit names and section names stay put.
It opens scrolled to the right, so today is in view.

### Streak, Best and Total / Goal

Three columns sit at the right of each habit.
Point at a column's heading to see what it means.

- **Streak** is how many days in a row you did the habit. One missed day doesn't end it. Two in a row do.
- **Best** is your longest streak.
- **Total / Goal** is how many times you've ever done the habit, and your next milestone: `61 / 66`. The week you pass a milestone, it turns into a green badge: `66 ✓`.

A habit with a number of times counts weeks or months in its Streak and Best: `6 wk` for 5 a week, `3 mo` for 12 a month.
Its row also says how far you are this week or month: `2 of 5 this week`.

### What to fix

Under the grid, up to three lines say what to fix:

- The habit that's slipping most: `Gym is slipping: 64% done in the last 30 days, down from 85% in the 30 before.`
- Your weakest weekday: `Your weakest day is Saturday: 58% done, against 81% on other days.`
- The habit the rest of your day leans on: `When you do Up on time, you do 91% of your other habits. When you miss it, 52%.`

The last one shows what goes together.
It doesn't prove one causes the other.
The lines need about two weeks of ticks.

### The folds

Below that are folds.
Click one to open it.

- **Compared**: this week, month and year against last and your best, with your perfect days. Under it, one line says how you stand against last month at this point, such as `▲ 3 ahead of November at this point.`
- **Each week**: a bar for each of the last 12 weeks.
- **Each habit**: each habit's last 30 days against the 30 before, such as `▲ 12 pts`, its streak and its total.
- **Retired habits**: habits you've stopped, with a Restore button.

### Months and years

The dropdown at the top picks what you see:

- **Last 5 weeks** is the main view.
- **A month** shows that month's grid, each habit's done and share for the month, and the month's notes.
- **A year** shows each habit by month, as the share of what was due that you did. Click a month to open it.

In a month or a year, `[` and `]`, or the arrow keys, go back and forward.
`t` goes back to the main view.
**Dark** switches the colours, and Firefox remembers your choice.

### Watch the status

Beside the date at the top, a small label says `Saved` after every change.
If it turns red, read it:

- `Can't reach the helper. Last change unsaved.` The helper isn't running. Start it from the menu. The page saves your change when you come back to it.
- `File changed on disk. Unsaved changes discarded.` You edited `habits.md` elsewhere while a change waited to be saved. The file wins. Redo the change.
- `File changed on disk. Undo cancelled.` The same, for an undo.
- `Newer v19 running. Reload.` You updated the script. Reload the page.

If you try to close the tab with a change not yet saved, Firefox asks if you want to leave.

## Your habits

### Add, change and remove

- **New habit**: the `+ New habit` button under the grid, or `+ Habit` beside a section.
- **Edit**: click a habit's name. You can rename it, give it a cue, move it to another section, change its schedule, and move it up or down with `↑` and `↓`.
- **Retire**: in Edit. The habit stops from tomorrow. Its history stays. Restore brings it back, and the days it was away count as rest days.
- **Delete**: in Edit. It removes the habit and every tick it ever had. You'll almost always want Retire instead.

### Give each habit a cue

Edit has a box for when and where you do the habit, such as `After breakfast, at my desk`.
A fixed cue makes a habit stick.
The cue shows under the habit's name and beside Next up.
Put your habits in the order you do them.
The page names the next one, so one habit leads to the next.

### Schedules

Each habit has one of three:

- **Every day.**
- **On these days**, such as Monday to Saturday. On the other days it rests.
- **A number of times**, such as 5 a week or 12 a month, on any days.

You pick these in Edit.
In the file, you can write any of these:

| Write | Means |
| --- | --- |
| `every day` or `daily` | Every day. |
| `Mon–Sat` or `Mon-Fri` | A range of days. |
| `Mon Wed Fri`, `Tue Thu`, `Sat Sun` | Only those days. |
| `Fri-Mon` | A range across the weekend: Friday, Saturday, Sunday, Monday. |
| `5/week`, `5 a week`, `5 per week` | Any 5 days in each Monday-to-Sunday week. |
| `12/month`, `12 a month` | Any 12 days in each calendar month. |

Day names need at least three letters, and capitals don't matter.
Anything else shows a notice and counts as every day, and your text is kept.

### Sections

Sections are optional.
Without them, you get one plain list.
With them, you can group habits, such as Morning, Body and Work.
Each section shows how many of its habits are done today, such as `2/3 today`.
Click a section's name to rename it, give it a one-line note, move it, or delete it.
You can only delete an empty section.

## How it counts

**Due and done.**
A habit is due on its days.
A rest day isn't due.
A day before a habit began isn't due.
A skip is due: it counts as not done.
The week's score is everything due this week, and what you've done of it so far.

**Last week, by this day.**
The `Last week by Thu` mark counts last week from Monday up to the same weekday.
So on a Thursday you compare four days with four days.

**Your best week.**
Your best week is the full week with the highest share done.
Share, not count, so adding or retiring habits never puts it out of reach.
Your first week is left out if you started mid-week.
If two weeks tie, the one with more done wins.
Because a skip counts as due, skipping can't win you a best week.
Your best month in Compared works the same way.

**Never miss twice.**
A streak counts the days you did a habit.
One miss is stepped over.
Two misses in a row end the streak.
Rest days and skips are stepped over too: they neither add to a streak nor end it.
Today doesn't count against you until it's over.

**A number of times.**
A habit with 5 a week counts weeks.
A week either hits the number or it doesn't.
This week only counts once it hits the number, or once it's over.
The number shrinks to fit the days the habit could be done.
In a habit's first week, 4 a week started on a Wednesday needs 3.
It never asks for more ticks than the month has days.
Extra ticks over the number count in its Total, but not in the week's score.

**A perfect day.**
Every habit with set days that had begun by that day and was due that day was done.
A skip breaks a perfect day.
Habits with a number of times are left out, because resting one can be right.
A day when only one habit had begun can be perfect: if it was done, everything due was done.

**Retire and restore.**
A retired habit stops counting from the day after you retire it.
Restore it, and the days it was away become rest days, not misses.

**Days before a habit began.**
A new habit starts on its first day in the log.
To fill in days you did before you started tracking, tick them.
The earliest day you tick becomes the habit's first day.
The days between it and the old first day become normal days: not done, or a rest day if the habit rests that day.
Tick the ones you did.
Marking a day before the habit began as a rest day doesn't move its first day.
To go back further than five weeks, pick a month in the dropdown.

**Every past day is written out.**
When the page opens, and at midnight while it's open, it writes every past day you left blank into the file: not done, or a rest day.
So the log never depends on today's schedule.
Change Gym to Monday to Friday next year, and this year still reads as it happened.

## The file

### What it looks like

````markdown
# Habits

## Morning
The first two hours decide the day.

- wake: Up on time | every day
  Feet on the floor before the second alarm.
- pray: Prayer and Scripture | every day
  At the desk before checking messages.

## Body

- gym: Gym | Mon–Sat
  Gym bag packed the night before.
- read: Read 20 pages | 5/week

## Retired

- cold: Cold shower | every day | ended 2026-11-30

# Log

## 2026-12

```
      1     6     11    16    21    26    31
wake  xx.x- xx
pray  xxxxx xx
gym   xx.xx _x
read  .x.x. .x
```

- 02 gym: deadlift 140 kg
- 03: power cut, worked from 07:00
- 05 wake: flu
````

The top half lists your habits.
Each `##` heading is a section, and a line under it is the section's note.
Each habit line has up to four parts:

- `wake:` is the habit's code, with a colon after it. The code is the habit's name in the log. Rename the habit as often as you like: the code stays, so its history stays with it.
- `Up on time` is the name the page shows.
- `| every day` is its schedule. A `|` with a space each side separates the parts.
- `| ended 2026-11-30` appears only on a retired habit: the day it stopped.

An indented line under a habit is its cue.

The bottom half has one block per month.
Each habit has one row, with one character per day:

- `x` is done.
- `.` is not done.
- `-` is a skip.
- `_` is a rest day, or a day before the habit existed.

The days come in groups of five.
The numbers above the rows mark where each group starts.
To find the 23rd, go to the group that starts at 21 and count three in.

Notes sit under the month.
`- 02 gym: deadlift 140 kg` is a note on `gym` for the 2nd.
`- 03: power cut` is a note for the whole day.
`- 05 wake: flu` is the reason for the skip on the 5th.

Ten habits for ten years come to about 100 KB.

### Edit it by hand

You can open `habits.md` in any text editor at any time.
The page looks at the file when you switch back to it, and before every save.
If both change it at the same moment, the page reads your file first and redoes its own change on top.

To add a habit, type a line such as `- Gym | Mon–Sat`.
The page gives it a code the next time it reads the file, and writes `- gym: Gym | Mon–Sat`.
Start a hand-typed name with a capital.
A line that starts with a lowercase word and a colon, such as `- run: 5 km`, reads `run` as the code.

The page rewrites the file in a tidy layout, so extra blank lines go.
Your text stays.

If the page finds a line it can't read safely, such as two habits with one code, it shows a red notice naming the line.
It won't touch the file until you fix that line.
So a typo can never cost you your record.

## Settings and files

### Back up

Back up one file: `~/Documents/habits.md`.
It holds every habit and every tick you ever made.

Before the first save each day, the helper also copies `habits.md` to `~/.local/share/habit-tracker/backups/`.
It keeps the last 30 days.
That's a safety net, not your backup.

### Use another file or port

```bash
python3 ~/Documents/habit-tracker.py --file ~/Notes/habits.md
```

The helper switches to that file, and remembers it.
It prints `Restarting the helper to switch from /home/you/Documents/habits.md to /home/you/Notes/habits.md.`
If the file doesn't exist, it creates it with the three sample habits.
Its daily backups get their own names, so two files never overwrite each other's copies.

```bash
python3 ~/Documents/habit-tracker.py --port 47816
```

Use another port if 47815 is taken.
It's remembered.
Bookmark the new address it prints.

### Update it

Open `~/Documents/habit-tracker.py`, replace everything in it with the new version, and save.
Then click Habit tracker in the menu, or run:

```bash
python3 ~/Documents/habit-tracker.py
```

It prints `Replacing the running helper (v18) with v19.` and restarts the helper.
Reload the page.

### Coming from an older version

- **Versions 9 to 18**: just update. The file format is the same.
- **Version 8**: update, then delete `habit-tracker.html`. Later versions don't use it.
- **Versions 5 to 7**: update. Habit lines with backticks and `·` are read, and rewritten in the new form on the next save.
- **Version 4 or earlier**: these kept a folder, with one file per month. Copy the history over by hand, as below.

Coming from 16 or earlier, two numbers change on your page, though your file doesn't:

- Skips now count as due, so a week with skips scores lower than before.
- Your best week is now the best share, so the mark may point at a different week.

To bring over a version 4 folder:

1. Make your habits on the page with New habit. Each gets a code, such as `gym`, the word before the colon in `habits.md`.
2. Open `habits.md`. `python3 ~/Documents/habit-tracker.py --status` tells you where it is.
3. Under `# Log`, add a block for each old month, oldest first: a `## 2026-11` line, then the rows between two ` ``` ` lines, as in the example above.
4. Give each habit one row: its code, a space, then one character per day from the 1st. The old `- [x]` is `x`, `- [ ]` is `.`, `- [-]` is `-`. A day where the habit had no line is `_`.
5. Spaces inside a row don't matter, and you can leave out the number line. Only the order of the characters does.

Write every day up to today.
The page fills any past day you leave out as not done.

### The files it uses

- `~/Documents/habits.md`: your habits and your log.
- `~/.config/habit-tracker/key`: the key in your address. Readable by you only.
- `~/.config/habit-tracker/config.json`: the file and port you chose with `--file` or `--port`, if any.
- `~/.config/autostart/habit-tracker.desktop`: starts the helper at login.
- `~/.local/share/applications/habit-tracker.desktop`: the menu entry.
- `~/.local/share/habit-tracker/backups/`: the daily copies.
- `~/.local/state/habit-tracker/helper.log`: what the helper printed. Read it if the helper won't start.

On macOS the start at login is `~/Library/LaunchAgents/com.habit-tracker.helper.plist`, and there's no menu entry.
On Windows it's the `HabitTracker` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.
The other files sit at the same paths under your home folder.

### Remove it

```bash
python3 ~/Documents/habit-tracker.py --uninstall
```

It removes the menu entry and the start at login, and stops the helper:

```
Removed /home/you/.config/autostart/habit-tracker.desktop
Removed /home/you/.local/share/applications/habit-tracker.desktop
Stopped the helper.
Your habits file, the key and the backups are left alone. The key and settings are in /home/you/.config/habit-tracker.
```

On macOS and Windows it removes the login file or entry instead, and says so.

## Commands

| Command | What it does |
| --- | --- |
| `python3 habit-tracker.py` | Starts the helper if it isn't running, and opens the page. |
| `python3 habit-tracker.py --install` | Starts the helper at every login, adds the menu entry on Linux, and opens the page. |
| `python3 habit-tracker.py --url` | Prints the address to bookmark. |
| `python3 habit-tracker.py --status` | Says if the helper runs, on which file, and if it starts at login. |
| `python3 habit-tracker.py --stop` | Stops the helper. Prints `Stopped.` or `It wasn't running.` |
| `python3 habit-tracker.py --serve` | Runs the helper in this terminal until Ctrl+C. Login uses this. |
| `python3 habit-tracker.py --uninstall` | Undoes `--install` and stops the helper. Your file stays. |
| `python3 habit-tracker.py --version` | Prints the version, such as `habit-tracker v19`. |
| `--file PATH` | Uses another habits file. It's remembered. |
| `--port N` | Uses another port, from 1024 to 65535. It's remembered. |

On Windows, type `py` where the table says `python3`.

`--status` prints:

```
Running: v19, port 47815, file /home/you/Documents/habits.md
Address: http://127.0.0.1:47815/#k=_7ca2gkV_eU9jJBjkwu-xwhBAkDUjmm9
Starts at login: yes
```

## How light it is

The helper runs from login to logout.
It sleeps until the page asks it for something, so it uses no CPU while you aren't using the page.
It holds about 21 MB of memory.
The page asks for nothing while its tab sits in the background.
It uses only what comes with Python: no downloads, no internet.

## Safety

The helper only listens on 127.0.0.1, so other machines can't reach it.
Reading or writing the file needs the key, so other websites can't either.
It refuses requests that name another host, which blocks a trick called DNS rebinding.
The page runs only its own script.
Every save goes to a temporary file first and then replaces the old one in one step, so a crash can't leave half a file.
If another program holds the file for a moment, such as a sync tool, the save tries again before it gives up.

## Fix a problem

| What you see | Meaning and fix |
| --- | --- |
| `Can't reach the helper. Start it with python3 habit-tracker.py, then reload.` | The helper isn't running. Click Habit tracker in the menu, then reload the page. |
| `habit-tracker: the helper didn't start. See …/helper.log.` | Read the last line of `~/.local/state/habit-tracker/helper.log`. If it says `port 47815 is busy`, another program has the port: run with `--port 47816` and bookmark the new address. |
| `habit-tracker: something else is using port 47815.` | Run with `--port 47816` and bookmark the new address. |
| `Open the address that habit-tracker.py --url prints.` | The address has no key. Run `--url` and bookmark what it prints. |
| `The key in this address is wrong.` | Run `--url` and bookmark the address it prints. |
| The page shows no habits, or the wrong ones | The helper reads another file. Run `--status` to see which, then switch with `--file`. |
| A red notice naming a line in `habits.md` | Fix that line in a text editor and save. Switch back to the page. Until then, the page won't change the file. |
| An amber notice: `"…" isn't a schedule the page knows` | Fix the schedule on that line, or pick one in Edit. Until then, the habit counts as every day. |
| An amber notice: `The log has rows for …, which isn't in the habit list` | A habit line was deleted by hand but its log rows weren't. Add the habit back, or delete its rows. |
| `Newer v19 running. Reload.` | Reload the page. The tab is older than the helper. |
| The status label is red | Read it. "Watch the status" says what each one means. |
| Skip won't save | Skip needs a reason. Type one in the note line and press Enter. |
| The page didn't open in Firefox | Copy the address it printed into Firefox, or make Firefox your default browser. |
| Habit tracker isn't in the menu | Run `--install` again. On some desktops the menu updates only after you log out and back in. |

## The habit-tracker script

````python
#!/usr/bin/env python3
"""habit-tracker, v19

A habit tracker that keeps everything in one markdown file, habits.md.
Browsers can't write to a file on your disk, so this small program serves
the tracker page locally and saves habits.md when you tick a box.
The page is inside this file, at the end. All the tracker's logic lives
in the page. The program sleeps until the page asks for something, so it
uses no CPU while you aren't using the page.

    python3 habit-tracker.py              start it if needed, then open the page
    python3 habit-tracker.py --install    start it at every login (Linux, macOS, Windows)
    python3 habit-tracker.py --uninstall  undo --install and stop it
    python3 habit-tracker.py --url        print the address to bookmark
    python3 habit-tracker.py --status     say whether it runs, and on which file
    python3 habit-tracker.py --stop       stop it
    python3 habit-tracker.py --serve      run it in this terminal (login uses this)
    --file PATH   your habits file (default ~/Documents/habits.md; remembered)
    --port N      the port (default 47815; remembered)
    (On Windows, use `py habit-tracker.py` if `python3` isn't on PATH.)

Python's standard library only. It listens on 127.0.0.1 only, and reading or
writing the file needs the key in the address, so other machines and other
web pages can't touch it.
"""

import argparse
import base64
import datetime as dt
import hashlib
import hmac
import json
import os
import re
import sys
import time
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path

VERSION = __doc__.splitlines()[0].rsplit("v", 1)[1].strip()
IS_WIN = sys.platform == "win32"
IS_MAC = sys.platform == "darwin"
PY_CMD = "py" if IS_WIN else "python3"
CONFIG_HOME = Path(os.environ.get("XDG_CONFIG_HOME", Path.home() / ".config"))
CONF_DIR = CONFIG_HOME / "habit-tracker"
STATE_DIR = Path(os.environ.get("XDG_STATE_HOME", Path.home() / ".local" / "state")) / "habit-tracker"
DATA_DIR = Path(os.environ.get("XDG_DATA_HOME", Path.home() / ".local" / "share"))
AUTOSTART = CONFIG_HOME / "autostart" / "habit-tracker.desktop"
MENU = DATA_DIR / "applications" / "habit-tracker.desktop"
LAUNCH_AGENT = Path.home() / "Library" / "LaunchAgents" / "com.habit-tracker.helper.plist"
WIN_RUN_KEY = r"Software\Microsoft\Windows\CurrentVersion\Run"
WIN_RUN_NAME = "HabitTracker"
DEFAULT_FILE = Path.home() / "Documents" / "habits.md"
DEFAULT_PORT = 47815
MAX_BODY = 8 * 1024 * 1024
KEEP_BACKUPS = 30

STARTER = """# Habits

## Morning
The first two hours decide the day.

- wake: Up on time | every day
  Feet on the floor before the second alarm.
- pray: Prayer and Scripture | every day
  At the desk before checking messages.

## Body

- gym: Gym | Mon–Sat
  Gym bag packed the night before.

# Log
"""


def die(msg):
    print(f"habit-tracker: {msg}", file=sys.stderr)
    sys.exit(1)


def token():
    return base64.urlsafe_b64encode(os.urandom(24)).rstrip(b"=").decode()


def load_conf():
    try:
        return json.loads((CONF_DIR / "config.json").read_text(encoding="utf-8"))
    except (OSError, ValueError):
        return {}


def save_conf(conf):
    CONF_DIR.mkdir(parents=True, exist_ok=True, mode=0o700)
    (CONF_DIR / "config.json").write_text(json.dumps(conf, indent=2) + "\n", encoding="utf-8")


def get_key():
    path = CONF_DIR / "key"
    try:
        key = path.read_text(encoding="utf-8").strip()
        if len(key) >= 32:
            return key
    except OSError:
        pass
    CONF_DIR.mkdir(parents=True, exist_ok=True, mode=0o700)
    key = token()
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as f:
        f.write(key + "\n")
    return key


def etag_of(path):
    try:
        st = path.stat()
    except FileNotFoundError:
        return ""
    return f"{st.st_mtime_ns}-{st.st_size}"


def write_atomic(path, text):
    """Write to a temporary file beside the real target of PATH, then swap it in, preserving symlinks."""
    target = Path(os.path.realpath(path))
    target.parent.mkdir(parents=True, exist_ok=True)
    tmp = target.with_name(f".{target.name}.{os.getpid()}.tmp")
    mode = target.stat().st_mode & 0o777 if target.exists() else 0o644
    try:
        fd = os.open(tmp, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, mode)
        with os.fdopen(fd, "w", encoding="utf-8", newline="") as f:
            f.write(text)
            f.flush()
            os.fsync(f.fileno())
        for attempt in range(5):
            try:
                os.replace(tmp, target)
                break
            except PermissionError:
                if attempt == 4:
                    raise
                time.sleep(0.05)
    except BaseException:
        try:
            tmp.unlink()
        except OSError:
            pass
        raise


def backup_prefix(path):
    """Keep default habits.md backups named habits-YYYY-MM-DD.md; namespace other files to avoid collisions."""
    resolved = Path(os.path.realpath(path))
    if resolved == Path(os.path.realpath(DEFAULT_FILE)):
        return "habits"
    stem = re.sub(r"[^A-Za-z0-9._-]+", "_", resolved.stem).strip("._-") or "habits"
    digest = hashlib.sha256(str(resolved).encode("utf-8")).hexdigest()[:8]
    return f"{stem}-{digest}"


def daily_backup(path):
    """One copy of each habits file per day, the last 30 days, kept outside your folder."""
    if not path.exists():
        return
    bdir = DATA_DIR / "habit-tracker" / "backups"
    bdir.mkdir(parents=True, exist_ok=True)
    prefix = backup_prefix(path)
    target = bdir / f"{prefix}-{dt.date.today().isoformat()}.md"
    if not target.exists():
        target.write_bytes(path.read_bytes())
        for old in sorted(bdir.glob(f"{prefix}-????-??-??.md"))[:-KEEP_BACKUPS]:
            old.unlink()


class Handler(BaseHTTPRequestHandler):
    server_version = "habit-tracker"
    sys_version = ""
    timeout = 10  # a stuck connection can't hold the helper for longer than this

    def log_message(self, fmt, *args):
        pass

    def send(self, code, body, ctype="application/json", extra=None):
        data = body if isinstance(body, bytes) else json.dumps(body).encode()
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(data)))
        self.send_header("Cache-Control", "no-store")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.send_header("Referrer-Policy", "no-referrer")
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(data)

    def host_ok(self):
        port = self.server.server_address[1]
        return self.headers.get("Host", "") in (f"127.0.0.1:{port}", f"localhost:{port}")

    def key_ok(self):
        return hmac.compare_digest(self.headers.get("X-Key", ""), self.server.key)

    def file_reply(self):
        path = self.server.file
        text = path.read_text(encoding="utf-8") if path.exists() else ""
        return {"text": text, "etag": etag_of(path)}

    def do_GET(self):
        if not self.host_ok():
            return self.send(403, {"error": "Wrong host."})
        route = self.path.split("?", 1)[0]
        if route in ("/", "/index.html"):
            nonce = token()
            html = (PAGE.replace("<script>", f'<script nonce="{nonce}">', 1)
            .replace("__VERSION__", VERSION)
            .replace("__PY_CMD__", PY_CMD))
            csp = (f"default-src 'none'; script-src 'nonce-{nonce}'; style-src 'unsafe-inline'; "
                   "connect-src 'self'; img-src data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none'")
            return self.send(200, html.encode(), "text/html; charset=utf-8", {"Content-Security-Policy": csp})
        if route == "/api/version":
            return self.send(200, {"app": "habit-tracker", "version": VERSION, "file": str(self.server.file)})
        if not self.key_ok():
            return self.send(403, {"error": "Wrong key."})
        if route == "/api/stat":
            return self.send(200, {"etag": etag_of(self.server.file)})
        if route == "/api/file":
            return self.send(200, self.file_reply())
        self.send(404, {"error": "Not found."})

    def do_PUT(self):
        if not self.host_ok() or not self.key_ok():
            return self.send(403, {"error": "Not allowed."})
        if self.path != "/api/file":
            return self.send(404, {"error": "Not found."})
        try:
            n = int(self.headers.get("Content-Length") or 0)
            if n > MAX_BODY:
                raise ValueError("too large")
            body = json.loads(self.rfile.read(n).decode("utf-8"))
            text, base = body["text"], body.get("base", "")
            if not isinstance(text, str) or "\x00" in text or not text.startswith("# "):
                raise ValueError("that doesn't look like a habits file")
        except (ValueError, KeyError, TypeError) as e:
            return self.send(400, {"error": f"Save refused: {e}."})
        path = self.server.file
        if etag_of(path) != base:
            return self.send(409, self.file_reply())
        try:
            daily_backup(path)
            write_atomic(path, text)
        except OSError as e:
            return self.send(500, {"error": f"Couldn't write {path}: {e.strerror}."})
        self.send(200, {"etag": etag_of(path)})

    def do_POST(self):
        if not self.host_ok() or not self.key_ok():
            return self.send(403, {"error": "Not allowed."})
        if self.path != "/api/quit":
            return self.send(404, {"error": "Not found."})
        self.send(200, {"ok": True})
        self.server.quit = True


def serve(path, port):
    for stream in (sys.stdout, sys.stderr):
        if hasattr(stream, "reconfigure"):
            try:
                stream.reconfigure(encoding="utf-8", errors="replace")
            except OSError:
                pass
    if not path.exists():
        write_atomic(path, STARTER)
        print(f"Created {path} with three sample habits.")
    try:
        srv = HTTPServer(("127.0.0.1", port), Handler)
    except OSError as e:
        die(f"port {port} is busy ({e.strerror}). Pick another with --port.")
    # One request at a time, and no timeout: between requests the helper sleeps
    # in the kernel and never wakes on its own.
    srv.file, srv.key, srv.quit = path, get_key(), False
    print(f"habit-tracker v{VERSION} serving {path}")
    print(f"Open: {url(port)}")
    try:
        while not srv.quit:
            srv.handle_request()
    except KeyboardInterrupt:
        pass
    srv.server_close()


def url(port):
    return f"http://127.0.0.1:{port}/#k={get_key()}"


# The commands below run in the terminal only, so they load what they need when called.

def running_info(port):
    """What answers on PORT: None for nothing, {"version": "other"} for something that isn't the helper."""
    import http.client
    import urllib.request
    try:
        with urllib.request.urlopen(f"http://127.0.0.1:{port}/api/version", timeout=1) as r:
            j = json.loads(r.read())
            return j if j.get("app") == "habit-tracker" else {"version": "other"}
    except (OSError, ValueError, http.client.HTTPException):
        return None


def stop(port):
    import http.client
    import urllib.request
    req = urllib.request.Request(f"http://127.0.0.1:{port}/api/quit", method="POST", headers={"X-Key": get_key()})
    try:
        urllib.request.urlopen(req, timeout=2).read()
    except (OSError, http.client.HTTPException):
        return False
    for _ in range(30):
        if running_info(port) is None:
            return True
        time.sleep(0.1)
    return False


def helper_python():
    """Use pythonw.exe on Windows so the background helper never flashes a console window."""
    if IS_WIN:
        pyw = Path(sys.executable).with_name("pythonw.exe")
        if pyw.exists():
            return str(pyw)
    return sys.executable


def ensure_running(path, port):
    import subprocess
    info = running_info(port) or {}
    v = info.get("version")
    if v == VERSION and info.get("file") == str(path):
        return
    if v == "other":
        die(f"something else is using port {port}. Pick another with --port.")
    if v == VERSION:
        print(f"Restarting the helper to switch from {info.get('file')} to {path}.")
        stop(port)
    elif v is not None:
        print(f"Replacing the running helper (v{v}) with v{VERSION}.")
        stop(port)
    STATE_DIR.mkdir(parents=True, exist_ok=True)
    cmd = [helper_python(), "-X", "utf8", "-S", str(Path(__file__).resolve()),
           "--serve", "--file", str(path), "--port", str(port)]
    kw = {"stdin": subprocess.DEVNULL}
    if IS_WIN:
        kw["creationflags"] = subprocess.DETACHED_PROCESS | subprocess.CREATE_NEW_PROCESS_GROUP
    else:
        kw["start_new_session"] = True
    with open(STATE_DIR / "helper.log", "a", encoding="utf-8") as log:
        subprocess.Popen(cmd, stdout=log, stderr=log, **kw)
    for _ in range(50):
        if (running_info(port) or {}).get("version") == VERSION:
            return
        time.sleep(0.1)
    die(f"the helper didn't start. See {STATE_DIR / 'helper.log'}.")


def desktop_exec(*args):
    """A desktop entry's Exec line: each word in double quotes, with \\ " ` $ escaped."""
    def q(a):
        a = str(a)
        for c in '\\"`$':
            a = a.replace(c, "\\" + c)
        return f'"{a}"'
    return " ".join(q(a) for a in (sys.executable, "-X", "utf8", "-S", Path(__file__).resolve()) + args)


def is_installed():
    if IS_WIN:
        import winreg
        try:
            with winreg.OpenKey(winreg.HKEY_CURRENT_USER, WIN_RUN_KEY, 0, winreg.KEY_READ) as k:
                winreg.QueryValueEx(k, WIN_RUN_NAME)
                return True
        except OSError:
            return False
    if IS_MAC:
        return LAUNCH_AGENT.exists()
    return AUTOSTART.exists()


def install():
    if IS_WIN:
        import winreg
        cmd = f'"{helper_python()}" -X utf8 -S "{Path(__file__).resolve()}" --serve'
        with winreg.CreateKey(winreg.HKEY_CURRENT_USER, WIN_RUN_KEY) as k:
            winreg.SetValueEx(k, WIN_RUN_NAME, 0, winreg.REG_SZ, cmd)
        print(f"Added login entry HKCU\\{WIN_RUN_KEY}\\{WIN_RUN_NAME}")
        return
    if IS_MAC:
        import plistlib
        LAUNCH_AGENT.parent.mkdir(parents=True, exist_ok=True)
        STATE_DIR.mkdir(parents=True, exist_ok=True)
        plist = {
            "Label": "com.habit-tracker.helper",
            "ProgramArguments": [sys.executable, "-X", "utf8", "-S", str(Path(__file__).resolve()), "--serve"],
            "RunAtLoad": True,
            "StandardOutPath": str(STATE_DIR / "helper.log"),
            "StandardErrorPath": str(STATE_DIR / "helper.log"),
        }
        LAUNCH_AGENT.write_bytes(plistlib.dumps(plist))
        print(f"Added {LAUNCH_AGENT}")
        return
    AUTOSTART.parent.mkdir(parents=True, exist_ok=True)
    MENU.parent.mkdir(parents=True, exist_ok=True)
    AUTOSTART.write_text("[Desktop Entry]\nType=Application\nName=Habit tracker helper\n"
                         f"Exec={desktop_exec('--serve')}\nNoDisplay=true\nTerminal=false\n"
                         "X-GNOME-Autostart-enabled=true\n", encoding="utf-8")
    MENU.write_text("[Desktop Entry]\nType=Application\nName=Habit tracker\nComment=Tick your habits\n"
                    f"Exec={desktop_exec()}\nIcon=x-office-calendar\nTerminal=false\nCategories=Utility;\n",
                    encoding="utf-8")
    print(f"Added {AUTOSTART}")
    print(f"Added {MENU}")


def uninstall(port):
    if IS_WIN:
        import winreg
        try:
            with winreg.OpenKey(winreg.HKEY_CURRENT_USER, WIN_RUN_KEY, 0, winreg.KEY_SET_VALUE) as k:
                winreg.DeleteValue(k, WIN_RUN_NAME)
            print(f"Removed login entry HKCU\\{WIN_RUN_KEY}\\{WIN_RUN_NAME}")
        except OSError:
            pass
    elif IS_MAC:
        if LAUNCH_AGENT.exists():
            import subprocess
            subprocess.run(["launchctl", "unload", str(LAUNCH_AGENT)],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
            LAUNCH_AGENT.unlink()
            print(f"Removed {LAUNCH_AGENT}")
    else:
        for p in (AUTOSTART, MENU):
            if p.exists():
                p.unlink()
                print(f"Removed {p}")
    if running_info(port):
        stop(port)
        print("Stopped the helper.")
    print(f"Your habits file, the key and the backups are left alone. The key and settings are in {CONF_DIR}.")


def status(port):
    info = running_info(port)
    if not info:
        print(f"Not running on port {port}. Start it with: {PY_CMD} {Path(__file__).name}")
    elif info.get("version") == "other":
        print(f"Something else is using port {port}.")
    else:
        print(f"Running: v{info['version']}, port {port}, file {info.get('file')}")
        print(f"Address: {url(port)}")
    print(f"Starts at login: {'yes' if is_installed() else 'no'}")


def main():
    ap = argparse.ArgumentParser(description="A habit tracker in one markdown file. Run it to open the page.")
    g = ap.add_mutually_exclusive_group()
    for flag in ("--install", "--uninstall", "--url", "--status", "--stop", "--serve", "--version"):
        g.add_argument(flag, action="store_true")
    ap.add_argument("--file", type=Path)
    ap.add_argument("--port", type=int)
    ap.add_argument("--no-browser", action="store_true", help=argparse.SUPPRESS)
    a = ap.parse_args()
    if a.version:
        return print(f"habit-tracker v{VERSION}")
    conf = load_conf()
    if a.file:
        conf["file"] = str(a.file.expanduser().resolve())
    if a.port:
        if not 1024 <= a.port <= 65535:
            die("--port must be between 1024 and 65535.")
        conf["port"] = a.port
    if a.file or a.port:
        save_conf(conf)
    path = Path(conf.get("file", DEFAULT_FILE))
    port = int(conf.get("port", DEFAULT_PORT))

    if a.serve:
        return serve(path, port)
    if a.url:
        return print(url(port))
    if a.status:
        return status(port)
    if a.stop:
        return print("Stopped." if stop(port) else "It wasn't running.")
    if a.uninstall:
        return uninstall(port)
    if a.install:
        install()
    ensure_running(path, port)
    print(f"Habits file: {path}")
    print(f"Bookmark this address: {url(port)}")
    if not a.no_browser:
        import webbrowser
        webbrowser.open(url(port))


# The page lives in this file so the page and the program can never be different versions.
PAGE = r"""<!DOCTYPE html>
<!-- habit-tracker, v__VERSION__ -->
<html lang="en" data-theme="light">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Habits</title>
<style>
:root{
  --bg:#f5f4ef;
  --card:#ffffff;
  --surface:#faf9f5;
  --text:#1a1a18;
  --muted:#66655e;
  --line:#e6e4dc;
  --rule:#cbc8bc;
  --empty:#d9d7cd;
  --empty-edge:#928f82;
  --empty-hover:#cbc8bc;
  --track:#e6e4dc;
  --done:#237a4b;
  --done-hover:#1d6940;
  --done-soft:color-mix(in srgb,var(--done) 11%,transparent);
  --amber:#c47514;
  --amber-soft:color-mix(in srgb,var(--amber) 13%,transparent);
  --down:#b83d30;
  --down-soft:color-mix(in srgb,var(--down) 10%,transparent);
  --today-col:rgba(26,26,24,.035);
  --hover-row:rgba(26,26,24,.028);
  --btn:#f2f1eb;
  --btn-hover:#e8e6de;
  --pop-shadow:0 8px 24px rgba(26,26,24,.15);
  color-scheme:light;
}
[data-theme="dark"]{
  --bg:#121211;
  --card:#1a1a18;
  --surface:#20201d;
  --text:#eeeeea;
  --muted:#98978f;
  --line:#2b2b27;
  --rule:#44443e;
  --empty:#31342e;
  --empty-edge:#767970;
  --empty-hover:#3f433b;
  --track:#2b2b27;
  --done:#38a869;
  --done-hover:#44b977;
  --done-soft:color-mix(in srgb,var(--done) 16%,transparent);
  --amber:#e59a38;
  --amber-soft:color-mix(in srgb,var(--amber) 17%,transparent);
  --down:#e37464;
  --down-soft:color-mix(in srgb,var(--down) 15%,transparent);
  --today-col:rgba(255,255,255,.045);
  --hover-row:rgba(255,255,255,.032);
  --btn:#242421;
  --btn-hover:#2e2e2a;
  --pop-shadow:0 10px 28px rgba(0,0,0,.45);
  color-scheme:dark;
}
*{box-sizing:border-box}
html{background:var(--bg);color:var(--text);-webkit-font-smoothing:antialiased}
body{margin:0;font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,"Noto Sans",sans-serif;font-variant-numeric:tabular-nums}
button,input,select,textarea{font:inherit;color:var(--text)}
button{background:var(--btn);border:1px solid var(--line);border-radius:7px;padding:5px 12px;cursor:pointer;transition:background .12s,border-color .12s}
button:hover{background:var(--btn-hover);border-color:var(--rule)}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:2px solid var(--done);outline-offset:2px}
button.primary{background:var(--done);border-color:var(--done);color:#fff;font-weight:600}
button.primary:hover{background:var(--done-hover);border-color:var(--done-hover)}
button.amber-btn{background:var(--surface);border-color:color-mix(in srgb,var(--amber) 55%,transparent);color:var(--amber);font-weight:600}
button.amber-btn:hover{background:var(--amber-soft);border-color:var(--amber)}
button.danger{color:var(--down);background:var(--down-soft);border-color:color-mix(in srgb,var(--down) 30%,transparent)}
button.danger:hover{border-color:var(--down)}
button.link{background:none;border:none;padding:2px 4px;border-radius:5px;color:var(--muted);font-size:13px}
button.link:hover{color:var(--text);background:var(--btn)}
button.name{background:none;border:none;padding:0;font-weight:600;text-align:left;color:var(--text);max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:block}
button.name:hover{color:var(--done)}
input,select,textarea{background:var(--card);border:1px solid var(--line);border-radius:7px;padding:6px 10px}
select{padding:5px 10px;cursor:pointer;background:var(--card)}
.tip{text-decoration:underline dotted var(--muted);text-underline-offset:3px;cursor:help}
.wrap{max-width:1360px;margin:0 auto;padding:26px 24px 72px}

.topbar{display:flex;justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap;margin-bottom:18px}
.date-head{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.date-title{font-size:15px;font-weight:600;letter-spacing:-.01em}
.status-pill{display:inline-flex;align-items:center;gap:6px;font-size:13px;color:var(--muted);padding:2px 9px;border-radius:6px;background:var(--card);border:1px solid var(--line)}
.status-pill .dot{width:6px;height:6px;border-radius:50%;background:var(--done)}
.status-pill.warn{color:var(--down);border-color:color-mix(in srgb,var(--down) 40%,transparent)}
.status-pill.warn .dot{background:var(--down)}
.controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}

.card{background:var(--card);border:1px solid var(--line);border-radius:12px}
.hero{padding:20px 24px 18px;margin-bottom:16px}
.hero-top{display:flex;justify-content:space-between;align-items:flex-end;gap:16px;flex-wrap:wrap}
.score-group{display:flex;align-items:baseline;gap:10px;flex-wrap:wrap}
.score{font-size:34px;font-weight:700;letter-spacing:-.03em;line-height:1}
.score-sub{font-size:15px;color:var(--muted)}
.pct-pill{font-size:13px;font-weight:600;padding:2px 8px;border-radius:6px;background:var(--done-soft);color:var(--done)}
.deltas{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.badge{display:inline-flex;align-items:center;gap:4px;font-size:13px;font-weight:500;padding:3px 10px;border-radius:6px;background:var(--surface);border:1px solid var(--line);color:var(--muted)}
.badge.up{background:var(--done-soft);border-color:color-mix(in srgb,var(--done) 26%,transparent);color:var(--done)}
.badge.down{background:var(--down-soft);border-color:color-mix(in srgb,var(--down) 26%,transparent);color:var(--down)}

.track-wrap{padding:36px 0 34px}
.track{position:relative;height:10px;background:var(--track);border-radius:5px}
.track .fill{height:10px;background:var(--done);border-radius:5px;transition:width .22s ease-out}
.mark{position:absolute;width:2px;margin-left:-1px}
.mark.best{bottom:100%;height:11px;background:var(--text);border-radius:1px 1px 0 0}
.mark.best::after{content:"";position:absolute;top:-3px;left:-2px;width:6px;height:6px;border-radius:50%;background:var(--text)}
.mark.last{top:100%;height:11px;background:var(--muted);border-radius:0 0 1px 1px}
.mark span{position:absolute;font-size:13px;white-space:nowrap;color:var(--muted);line-height:1.2}
.mark.best span{bottom:17px;color:var(--text);font-weight:600}
.mark.last span{top:15px;color:var(--muted)}
.mark.anchor-mid span{left:50%;transform:translateX(-50%)}
.mark.anchor-left span{left:0;transform:none}
.mark.anchor-right span{right:0;left:auto;transform:none}

.today-strip{margin-top:8px;padding-top:14px;border-top:1px solid var(--line);display:flex;justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap}
.today-main{display:flex;align-items:center;gap:12px;flex-wrap:wrap;min-width:0}
.today-count{font-size:13px;font-weight:600;color:var(--text);white-space:nowrap}
.today-dots{display:inline-flex;gap:4px;align-items:center}
.today-dots i{width:8px;height:8px;border-radius:2px;background:var(--empty);border:1px solid var(--empty-edge);display:inline-block}
.today-dots i.on{background:var(--done);border-color:var(--done)}
.today-dots i.skip{background:var(--surface);border-color:var(--muted)}
.today-dots i.risk{background:var(--amber);border-color:var(--amber)}
.next-cue{font-size:14px;color:var(--muted);min-width:0}
.next-cue b{color:var(--text);font-weight:600}
.today-actions{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.today-actions button{font-size:13px;padding:5px 12px}

.grid-card{padding:16px 20px 16px;margin-bottom:16px}
.gridwrap{overflow-x:auto;padding-bottom:2px}
table.grid{border-collapse:collapse;table-layout:fixed}
table.grid col.d{width:24px}
table.grid col.d.wk{width:32px}
table.grid th{font-weight:500;font-size:12px;color:var(--muted);height:21px;padding:0;text-align:center;white-space:nowrap;user-select:none}
table.grid th.mo{text-align:left;overflow:visible;font-weight:600;color:var(--muted);letter-spacing:.02em;padding-left:2px}
table.grid td{height:46px;padding:0;text-align:center;border-bottom:1px solid var(--line);position:relative}
table.grid tbody tr:last-child td{border-bottom:none}
table.grid .wk{border-left:1px solid var(--line);padding-left:8px}
table.grid th.wk.mo{padding-left:10px}
table.grid .now{background:var(--today-col)}
table.grid th.now{color:var(--text);font-weight:700}
table.grid th.dn.now{color:var(--text)}
table.grid td.hab{text-align:left;padding:5px 14px 5px 0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
table.grid .num{text-align:right;padding-right:8px;font-size:13px;white-space:nowrap}
table.grid th.num{font-size:13px;font-weight:600;color:var(--muted);padding-bottom:4px}
table.grid tr.hrow:hover td{background:var(--hover-row)}
table.grid td.hab,table.grid th.first{position:sticky;left:0;z-index:2;background:var(--card)}
table.grid tr.hrow:hover td.hab{background:var(--card);box-shadow:inset 0 0 0 999px var(--hover-row)}
table.grid td.c{cursor:pointer}
table.grid td.note::after{content:"";position:absolute;right:2px;top:6px;width:5px;height:5px;border-radius:50%;background:var(--amber)}
table.grid tr.sec td{height:auto;padding:20px 0 8px;border-bottom:1px solid var(--rule);text-align:left;background:var(--card)}
table.grid tr.sec:first-of-type td{padding-top:10px}
.sec-bar{display:flex;align-items:baseline;gap:10px;position:sticky;left:0;width:max-content}
.sec-title{background:none;border:none;padding:0;font-size:13px;font-weight:700;letter-spacing:.05em;text-transform:uppercase;color:var(--muted);cursor:pointer}
.sec-title:hover{color:var(--text)}
.sec-meta{font-size:13px;color:var(--muted)}

/* Past unticked tiles use a filled box and 1.5px border so misses read at a glance in both themes. */
.tile{display:inline-flex;align-items:center;justify-content:center;width:19px;height:19px;border-radius:4px;background:var(--empty);border:1.5px solid var(--empty-edge);vertical-align:middle;position:relative;transition:background .1s,border-color .1s}
table.grid td.c:hover .tile:not(.x){background:var(--empty-hover);border-color:var(--text)}
.tile.x{background:var(--done);border-color:var(--done);color:#fff}
.tile.x svg{width:12px;height:12px;display:block}
.tile.k{background:var(--surface);border:1px solid var(--rule)}
.tile.k::after{content:"";width:9px;height:2px;border-radius:1px;background:var(--muted)}
.tile.f{background:transparent;border:1px solid var(--rule)}
.tile.pre{background:transparent;border:1.5px solid var(--empty-edge)}
.tile.today{background:var(--card);border:2px solid var(--text)}
.tile.risk{background:var(--amber-soft);border:2px solid var(--amber)}
.rest{display:inline-block;width:4px;height:4px;border-radius:50%;background:var(--rule);vertical-align:middle}
.rest.faint{background:var(--line)}
.sub{font-size:13px;color:var(--muted);overflow:hidden;text-overflow:ellipsis;margin-top:1px}
.sub.risk-txt{color:var(--amber);font-weight:500}
.num-pill{display:inline-block;font-size:13px;font-weight:600;padding:1px 6px;border-radius:5px}
.num-pill.hit{background:var(--done-soft);color:var(--done);cursor:help;text-decoration:underline dotted;text-underline-offset:2px}
.num-pill.risk{background:var(--amber-soft);color:var(--amber);cursor:help;text-decoration:underline dotted;text-underline-offset:2px}

.dn{font-size:12px;color:var(--muted);line-height:1.2}
th.dn.c{cursor:pointer}
th.dn.c:hover{color:var(--text)}
th.dn.p{color:var(--text);font-weight:700}
th.dn.p .dnum::after{content:"";display:block;width:4px;height:4px;border-radius:50%;background:var(--done);margin:1px auto 0}
th.dn.note .dnum{text-decoration:underline;text-decoration-color:var(--amber);text-underline-offset:2px}
.dnum{display:inline-block;min-width:18px;padding:1px 0;border-radius:4px}
th.dn.now .dnum{background:var(--text);color:var(--card);font-weight:700;padding:1px 3px}
th.dn.now.p .dnum::after{background:var(--card)}
.grid-foot{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-top:14px;padding-top:12px;border-top:1px solid var(--line)}
.legend{display:flex;gap:14px;flex-wrap:wrap;align-items:center;font-size:13px;color:var(--muted)}
.legend span{display:inline-flex;align-items:center;gap:5px}
.legend .tile{width:13px;height:13px;border-radius:3px}
.legend .tile.x svg{width:9px;height:9px}

.section-label{font-size:13px;font-weight:700;letter-spacing:.05em;text-transform:uppercase;color:var(--muted);margin:0 0 10px}
.fix-card{padding:16px 22px;margin-bottom:14px}
.fix-list{margin:0;padding:0;list-style:none;display:flex;flex-direction:column;gap:8px}
.fix-item{display:flex;align-items:baseline;gap:10px;font-size:14px;line-height:1.5}
.fix-dot{width:7px;height:7px;border-radius:50%;flex:none;transform:translateY(-1px);background:var(--muted)}
.fix-item.down .fix-dot{background:var(--down)}
.fix-item.down{color:var(--text)}
.fix-item.up .fix-dot{background:var(--done)}
.fix-item.muted{color:var(--muted)}
.folds{display:flex;flex-direction:column;gap:10px}
details.fold{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
details.fold summary{list-style:none;font-size:15px;font-weight:600;padding:12px 18px;cursor:pointer;display:flex;align-items:center;gap:10px;user-select:none}
details.fold summary::-webkit-details-marker{display:none}
details.fold summary::before{content:"";width:6px;height:6px;border-right:1.8px solid var(--muted);border-bottom:1.8px solid var(--muted);transform:rotate(-45deg);transition:transform .14s;flex:none;margin-right:2px}
details.fold[open] summary::before{transform:rotate(45deg)}
details.fold summary small{font-weight:400;color:var(--muted);margin-left:2px;font-size:13px}
details.fold>div{padding:4px 18px 16px;border-top:1px solid var(--line);overflow-x:auto}

table.data{border-collapse:collapse;font-size:14px;width:100%;max-width:820px}
table.data td,table.data th{padding:8px 12px;border-bottom:1px solid var(--line);text-align:right;white-space:nowrap}
table.data th{font-size:13px;color:var(--muted);font-weight:600}
table.data td:first-child,table.data th:first-child{text-align:left;padding-left:0}
table.data tr:last-child td{border-bottom:none}
.up{color:var(--done)}.down{color:var(--down)}.muted{color:var(--muted)}.small{font-size:13px}

.bars{display:flex;align-items:flex-end;gap:8px;height:114px;border-bottom:1px solid var(--line);max-width:720px;padding-top:20px}
.bar-col{flex:1;height:100%;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;gap:4px}
.bar-val{font-size:12px;color:var(--muted)}
.bar-fill{width:100%;background:var(--done);border-radius:3px 3px 0 0;min-height:2px}
.bar-col.cur .bar-fill{background:color-mix(in srgb,var(--done) 60%,var(--track));border:1px solid var(--done);border-bottom:none}
.names{display:flex;gap:8px;font-size:12px;color:var(--muted);max-width:720px;margin-top:6px}
.names span{flex:1;text-align:center;white-space:nowrap}

.year-card{padding:18px 22px}
.yrow{display:flex;align-items:center;gap:14px;padding:7px 0;border-bottom:1px solid var(--line)}
.yrow:last-child{border-bottom:none}
.yrow.head{border-bottom:1px solid var(--rule);padding:0 0 8px}
.ynm{width:200px;flex:none;min-width:0}
.ycells{display:flex;gap:6px;flex:none}
.yc{width:56px;height:30px;flex:none;border-radius:6px;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:500;background:var(--empty);border:1px solid var(--empty-edge);cursor:pointer}
.yc.none{background:transparent;border-color:transparent;cursor:default;color:var(--muted)}
.l1{background:color-mix(in srgb,var(--done) 22%,var(--empty));border-color:transparent}
.l2{background:color-mix(in srgb,var(--done) 48%,var(--empty));border-color:transparent}
.l3{background:color-mix(in srgb,var(--done) 75%,var(--empty));border-color:transparent;color:#fff}
.l4{background:var(--done);border-color:var(--done);color:#fff;font-weight:600}
.ysec{font-size:13px;font-weight:700;letter-spacing:.05em;text-transform:uppercase;color:var(--muted);margin:18px 0 4px}
.notes-card{padding:16px 20px;margin-top:16px}
.note-row{padding:5px 0;font-size:14px;border-bottom:1px solid var(--line)}
.note-row:last-child{border-bottom:none}

.notice{background:var(--down-soft);border:1px solid color-mix(in srgb,var(--down) 35%,transparent);color:var(--down);border-radius:10px;padding:12px 16px;margin-bottom:14px;font-size:14px}
.notice.warn{background:var(--amber-soft);border-color:color-mix(in srgb,var(--amber) 35%,transparent);color:var(--amber)}
dialog{background:var(--card);color:var(--text);border:1px solid var(--line);border-radius:12px;box-shadow:var(--pop-shadow);padding:22px 24px;width:min(460px,92vw)}
dialog::backdrop{background:rgba(0,0,0,.38)}
dialog h3{margin:0 0 14px;font-size:17px;letter-spacing:-.01em}
.fld{margin:12px 0}
.fld label{display:block;font-size:13px;font-weight:500;color:var(--muted);margin-bottom:4px}
.fld input[type=text],.fld textarea,.fld select{width:100%}
.days{display:flex;flex-wrap:wrap;gap:6px 12px;margin:4px 0 8px 22px}
.days label{display:inline-flex;align-items:center;gap:4px;font-size:14px;color:var(--text);margin:0}
.err{color:var(--down);font-size:13px;min-height:1.2em;margin-top:4px}
.btns{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-top:14px}
.btns .grow{flex:1}
footer{margin-top:26px;font-size:13px;color:var(--muted);display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}

.pop{position:absolute;z-index:30;width:348px;background:var(--card);color:var(--text);border:1px solid var(--rule);border-radius:10px;box-shadow:var(--pop-shadow);padding:15px}
.pop .t{font-weight:600;font-size:14px;margin-bottom:12px}
.pop .caret{position:absolute;top:-7px;width:12px;height:12px;background:var(--card);border:solid var(--rule);border-width:1px 0 0 1px;transform:rotate(45deg)}
.pop.up .caret{top:auto;bottom:-7px;transform:rotate(225deg)}
.pop .states{display:flex;gap:7px;margin-bottom:12px}
.pop .states button{flex:1;height:34px;white-space:nowrap;font-size:13px;padding:0 8px}
.pop .states button.on{border:2px solid var(--done);background:var(--done-soft);color:var(--done);font-weight:600}
.pop input{width:100%;height:36px}
.pop .pop-err{font-size:13px;color:var(--down);margin-top:7px;line-height:1.4}
.pop .pop-err:empty{display:none}
.pop .k{font-size:13px;color:var(--muted);margin-top:9px;line-height:1.4}

.toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);z-index:40;display:flex;align-items:center;gap:12px;background:var(--text);color:var(--card);padding:9px 14px;border-radius:9px;box-shadow:var(--pop-shadow);font-size:14px}
.toast button{background:rgba(255,255,255,.16);border:none;color:var(--card);font-weight:600;padding:3px 10px;border-radius:5px;font-size:13px}
[data-theme="dark"] .toast button{background:rgba(0,0,0,.18)}
.toast button:hover{opacity:.85}
.toast .hint{opacity:.75;font-size:12px}
</style>
</head>
<body>
<div class="wrap" id="app"><p class="muted">Loading…</p></div>
<dialog id="dlg"></dialog>
<script>
"use strict";
const VERSION = "__VERSION__";

/* ---------- dates: every date is local noon, so adding days never trips on a clock change ---------- */
const WD = ["Mon","Tue","Wed","Thu","Fri","Sat","Sun"];
const WEEKDAY = ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"];
const MONTHS = ["January","February","March","April","May","June","July","August","September","October","November","December"];
const pad = n => String(n).padStart(2, "0");
const ymd = d => `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
const mkey = d => `${d.getFullYear()}-${pad(d.getMonth()+1)}`;
const pdate = s => { const [y,m,d] = s.split("-").map(Number); return new Date(y, m-1, d || 1, 12); };
const addDays = (d, n) => { const x = new Date(d); x.setDate(x.getDate() + n); return x; };
const dim = (y, m) => new Date(y, m, 0).getDate();
const dow = d => (d.getDay() + 6) % 7;
const sameDay = (a, b) => ymd(a) === ymd(b);
const dayCount = (a, b) => Math.round((b - a) / 864e5) + 1;
const short = d => `${MONTHS[d.getMonth()].slice(0,3)} ${d.getDate()}`;
const dayLabel = d => `${WD[dow(d)]} ${d.getDate()} ${MONTHS[d.getMonth()].slice(0,3)}`;
const pct = (a, b) => b ? Math.round(100 * a / b) : 0;
function today() { const n = new Date(); return new Date(n.getFullYear(), n.getMonth(), n.getDate(), 12); }

/* ---------- schedules ---------- */
function parseSchedule(t) {
  const s = t.trim().toLowerCase();
  if (s === "" || s === "every day" || s === "daily") return { kind: "days", days: [0,1,2,3,4,5,6] };
  let m = s.match(/^(\d+)\s*(?:\/|a|per)\s*(week|month)$/);
  if (m) { const n = Number(m[1]); return n >= 1 ? { kind: "count", n, per: m[2] } : null; }
  const idx = x => x.length >= 3 ? WD.findIndex(w => w.toLowerCase() === x.slice(0, 3)) : -1;
  const days = new Set();
  for (const tok of s.split(/[\s,]+/).filter(Boolean)) {
    const r = tok.split(/[–—-]/);
    if (r.length === 1) { const i = idx(r[0]); if (i < 0) return null; days.add(i); }
    else if (r.length === 2) {
      const a = idx(r[0]), b = idx(r[1]); if (a < 0 || b < 0) return null;
      for (let i = a; ; i = (i + 1) % 7) { days.add(i); if (i === b) break; }
    } else return null;
  }
  return days.size ? { kind: "days", days: [...days].sort((a, b) => a - b) } : null;
}
function scheduleText(sc) {
  if (sc.kind === "count") return `${sc.n}/${sc.per}`;
  if (sc.days.length === 7) return "every day";
  const d = sc.days, parts = [];
  for (let i = 0; i < d.length; ) {
    let j = i; while (j + 1 < d.length && d[j+1] === d[j] + 1) j++;
    if (j - i >= 2) parts.push(`${WD[d[i]]}–${WD[d[j]]}`); else for (let k = i; k <= j; k++) parts.push(WD[d[k]]);
    i = j + 1;
  }
  return parts.join(" ");
}

/* ---------- the file ---------- */
const HABIT_RE = /^-\s+([a-z0-9][a-z0-9-]{0,23})\s*:\s+(.*)$/;
const OLD_HABIT_RE = /^-\s+`([a-z0-9][a-z0-9-]{0,23})`\s+(.*)$/;   // v5 to v7; rewritten in the new form on the next save
const BULLET_RE = /^-\s+(\S.*)$/;
const MONTH_RE = /^## (\d{4})-(\d{2})\s*$/;
const ROW_RE = /^([a-z0-9][a-z0-9-]*)(?:\s+([xX.\-_ ]*))?\s*$/;
const NOTE_RE = /^- (\d{1,2})(?: ([a-z0-9][a-z0-9-]*))?: (.*)$/;

function newMonth(key) { return { key, rows: new Map(), notes: [], extra: [] }; }

// "Name | schedule | ended DATE". A schedule the page can't read is kept as written and counts as every day.
function habitFromText(text, ln, doc) {
  const parts = text.split(/\s[|·]\s/);
  const h = { id: null, name: parts[0].trim(), desc: [], schedText: "every day", sched: parseSchedule("every day"), ended: null };
  for (const p of parts.slice(1).map(x => x.trim())) {
    let e;
    if ((e = p.match(/^ended (\d{4}-\d{2}-\d{2})$/))) h.ended = e[1];
    else { h.schedText = p; const sc = parseSchedule(p);
      if (sc) h.sched = sc; else doc.warn.push(`Line ${ln}: "${p}" isn't a schedule the page knows, so it counts as every day.`); }
  }
  return h;
}

function parseDoc(text) {
  const lines = text.replace(/\r\n?/g, "\n").split("\n");
  const doc = { title: "# Habits", intro: [], sections: [], habits: new Map(),
                months: new Map(), logIntro: [], fatal: [], warn: [] };
  let inLog = false, sec = null, hab = null, mon = null, fence = false, titled = false;
  const pending = [];
  lines.forEach((L, n) => {
    const ln = n + 1; let m;
    if (!inLog) {
      L = L.replace(/\u00a0/g, " ");   // pasted text often carries no-break spaces
      if (/^# Log\s*$/.test(L)) { inLog = true; return; }
      if (!titled && !sec && /^# /.test(L)) { doc.title = L; titled = true; return; }
      if ((m = L.match(/^## (.+?)\s*$/))) {
        sec = { name: m[1], desc: [], ids: [], tail: [] }; doc.sections.push(sec); hab = null; return;
      }
      const coded = L.match(HABIT_RE) || L.match(OLD_HABIT_RE), plain = !coded && L.match(BULLET_RE);
      if (coded || plain) {
        if (!sec) { sec = { name: "", desc: [], ids: [], tail: [] }; doc.sections.push(sec); }
        const h = habitFromText(coded ? coded[2] : plain[1], ln, doc);
        if (coded) {
          h.id = coded[1];
          const dup = new RegExp(`^(${h.id}\\s*:\\s+)+`); h.name = h.name.replace(dup, "") || h.name;
          if (doc.habits.has(h.id)) { doc.fatal.push(`Line ${ln}: the code \`${h.id}\` is used twice.`); return; }
          doc.habits.set(h.id, h); sec.ids.push(h.id);
        } else { pending.push({ h, sec, slot: sec.ids.length }); sec.ids.push(null); }
        hab = h; return;
      }
      if (!L.trim()) return;
      if (hab && /^(\s{2,}|\t)\S/.test(L)) { hab.desc.push(L.trim()); return; }
      if (!sec) { doc.intro.push(L); return; }
      if (!sec.ids.length) sec.desc.push(L.trim()); else sec.tail.push(L);
      return;
    }
    if ((m = L.match(MONTH_RE))) {
      const key = `${m[1]}-${m[2]}`;
      if (doc.months.has(key)) { doc.fatal.push(`Line ${ln}: month ${key} appears twice.`); mon = newMonth(key); return; }
      mon = newMonth(key); doc.months.set(key, mon); fence = false; return;
    }
    if (!mon) { if (L.trim()) doc.logIntro.push(L); return; }
    if (/^```/.test(L)) { fence = !fence; return; }
    if (fence) {
      if (!L.trim() || /^\s/.test(L)) return;          // a blank line or the day numbers
      const r = L.match(ROW_RE);
      if (!r) { doc.fatal.push(`Line ${ln}: this log row has a character the page can't read: "${L}"`); return; }
      const chars = [...(r[2] || "").replace(/ /g, "").replace(/X/g, "x")];
      const [y, mo] = mon.key.split("-").map(Number);
      if (chars.length > dim(y, mo)) { doc.fatal.push(`Line ${ln}: more days than ${mon.key} has.`); return; }
      if (mon.rows.has(r[1])) { doc.fatal.push(`Line ${ln}: \`${r[1]}\` has two rows in ${mon.key}.`); return; }
      mon.rows.set(r[1], chars); return;
    }
    if ((m = L.match(NOTE_RE))) { mon.notes.push({ day: Number(m[1]), id: m[2] || null, text: m[3] }); return; }
    if (L.trim()) mon.extra.push(L);
  });
  if (fence) doc.fatal.push("A ``` block in the log is never closed.");
  for (const p of pending) {                 // habits written without a code get one now
    const id = makeId(doc, p.h.name); p.h.id = id; doc.habits.set(id, p.h); p.sec.ids[p.slot] = id;
  }
  if (!doc.sections.some(s => s.name === "Retired")) doc.sections.push({ name: "Retired", desc: [], ids: [], tail: [] });
  for (const mo of doc.months.values()) for (const id of mo.rows.keys())
    if (!doc.habits.has(id)) { doc.warn.push(`The log has rows for \`${id}\`, which isn't in the habit list. They are kept.`); break; }
  return doc;
}

function ruler(width, days) {
  const a = Array(width + 40).fill(" ");
  for (const d of [1, 6, 11, 16, 21, 26, 31]) {
    if (d > days) break;
    const pos = width + (d - 1) + Math.floor((d - 1) / 5);
    [...String(d)].forEach((c, i) => a[pos + i] = c);
  }
  return a.join("").trimEnd();
}
function gridText(chars) {
  const g = []; for (let i = 0; i < chars.length; i += 5) g.push(chars.slice(i, i + 5).join(""));
  return g.join(" ");
}
// Habits with no section first, then named sections, then Retired.
function orderedSections(doc) {
  return [...doc.sections.filter(s => s.name === ""), ...doc.sections.filter(s => s.name !== "" && s.name !== "Retired"),
          ...doc.sections.filter(s => s.name === "Retired")];
}
function habitOrder(doc) { return orderedSections(doc).flatMap(s => s.ids); }
function serialize(doc) {
  const o = [doc.title, ""];
  if (doc.intro.length) o.push(...doc.intro, "");
  for (const s of orderedSections(doc)) {
    if ((s.name === "Retired" || s.name === "") && !s.ids.length && !s.desc.length && !s.tail.length) continue;
    if (s.name) {
      o.push(`## ${s.name}`);
      if (s.desc.length) o.push(...s.desc);
      o.push("");
    }
    for (const id of s.ids) {
      const h = doc.habits.get(id);
      o.push(`- ${id}: ${h.name} | ${h.schedText}` + (h.ended ? ` | ended ${h.ended}` : ""));
      for (const d of h.desc) o.push(`  ${d}`);
    }
    if (s.ids.length) o.push("");
    if (s.tail.length) o.push(...s.tail, "");
  }
  o.push("# Log", "");
  if (doc.logIntro.length) o.push(...doc.logIntro, "");
  const order = habitOrder(doc);
  for (const key of [...doc.months.keys()].sort()) {
    const mo = doc.months.get(key);
    const [y, m] = key.split("-").map(Number);
    const ids = [...order.filter(id => mo.rows.has(id)), ...[...mo.rows.keys()].filter(id => !doc.habits.has(id))];
    const w = Math.max(6, ...ids.map(id => id.length + 2));
    o.push(`## ${key}`, "", "```", ruler(w, dim(y, m)));
    for (const id of ids) o.push((id.padEnd(w) + gridText(mo.rows.get(id))).trimEnd());
    o.push("```", "");
    const notes = [...mo.notes].sort((a, b) => a.day - b.day || (a.id ? order.indexOf(a.id) + 1 : 0) - (b.id ? order.indexOf(b.id) + 1 : 0));
    for (const nt of notes) o.push(`- ${pad(nt.day)}${nt.id ? " " + nt.id : ""}: ${nt.text}`);
    if (mo.extra.length) o.push(...mo.extra);
    if (notes.length || mo.extra.length) o.push("");
  }
  while (o.length && o[o.length - 1] === "") o.pop();
  return o.join("\n") + "\n";
}

/* ---------- cells ---------- */
function getCell(doc, id, d) {
  const mo = doc.months.get(mkey(d)); if (!mo) return undefined;
  const r = mo.rows.get(id); return r ? r[d.getDate() - 1] : undefined;
}
function setCell(doc, id, d, ch) {
  if (d < addDays(today(), -dow(today()))) pastRev++;
  const k = mkey(d); let mo = doc.months.get(k);
  if (!mo) { mo = newMonth(k); doc.months.set(k, mo); }
  let r = mo.rows.get(id); if (!r) { r = []; mo.rows.set(id, r); }
  const i = d.getDate() - 1;
  const prev = r[i];
  while (r.length < i) r.push("_"); r[i] = ch;
  if ((prev === undefined || prev === "_") !== (ch === "_")) pastRev++;
}
function defaultCh(h, d) { return h.sched.kind === "count" || h.sched.days.includes(dow(d)) ? "." : "_"; }
function liveSections(doc) { return orderedSections(doc).filter(s => s.name !== "Retired"); }
function activeIds(doc) { return liveSections(doc).flatMap(s => s.ids); }
function isLive(doc, h) { return !h.ended && activeIds(doc).includes(h.id); }

// Writes every active habit's row up to today. An unticked day becomes "." (or "_" on a rest day).
function fill(doc, td) {
  const ids = activeIds(doc), tk = mkey(td);
  const keys = [...doc.months.keys()].sort();
  const first = keys.length && keys[0] < tk ? keys[0] : tk;
  let y = Number(first.slice(0, 4)), mo = Number(first.slice(5, 7));
  const seen = new Set();
  for (let guard = 0; guard < 2400; guard++) {
    const k = `${y}-${pad(mo)}`, last = k === tk ? td.getDate() : dim(y, mo);
    for (const id of ids) {
      const h = doc.habits.get(id); let m = doc.months.get(k); let r = m && m.rows.get(id);
      if (!r) {
        if (seen.has(id)) r = [];
        else if (k === tk) { r = []; for (let d = 1; d < td.getDate(); d++) r.push("_"); }
        else continue;
        if (!m) { m = newMonth(k); doc.months.set(k, m); }
        m.rows.set(id, r);
      }
      seen.add(id);
      for (let d = r.length + 1; d <= last; d++) r.push(defaultCh(h, new Date(y, mo - 1, d, 12)));
    }
    if (k === tk) break;
    if (++mo > 12) { mo = 1; y++; }
  }
}

/* ---------- numbers ---------- */
function firstDate(doc, id) {
  for (const k of [...doc.months.keys()].sort()) {
    const r = doc.months.get(k).rows.get(id); if (!r) continue;
    const i = r.findIndex(c => c !== "_"); if (i >= 0) return pdate(`${k}-${pad(i + 1)}`);
  }
  return null;
}
function firstDay(doc) {
  const ds = [...doc.habits.keys()].map(id => firstDate(doc, id)).filter(Boolean);
  return ds.length ? new Date(Math.min(...ds)) : null;
}
function totalDone(doc, id) {
  let n = 0; for (const mo of doc.months.values()) { const r = mo.rows.get(id); if (r) for (const c of r) if (c === "x") n++; }
  return n;
}
// A run counts done days (or met weeks/months). One miss is stepped over; two in a row end it.
// atRisk is true when the last due day was missed while a run is still active.
function runsOf(seq) {
  let best = 0, cur = 0, miss = 0;
  for (const ok of seq) {
    if (ok) { if (miss >= 2) cur = 0; cur++; miss = 0; best = Math.max(best, cur); } else miss++;
  }
  return { cur: miss >= 2 ? 0 : cur, best, atRisk: miss === 1 && cur > 0 };
}
function dueSeq(doc, id, td) {
  const seq = [], tk = mkey(td);
  for (const k of [...doc.months.keys()].sort()) {
    if (k > tk) break;
    const r = doc.months.get(k).rows.get(id); if (!r) continue;
    r.forEach((c, i) => {
      if (k === tk && (i > td.getDate() - 1 || (i === td.getDate() - 1 && c === "."))) return;   // today, not yet ticked
      if (c === "x") seq.push(true); else if (c === ".") seq.push(false);
    });
  }
  return seq;
}
function periodStart(d, per) { return per === "week" ? addDays(d, -dow(d)) : new Date(d.getFullYear(), d.getMonth(), 1, 12); }
function periodEnd(ps, per) { return per === "week" ? addDays(ps, 6) : new Date(ps.getFullYear(), ps.getMonth() + 1, 0, 12); }

// A count habit's week or month: done, and its target scaled down only for days it didn't exist,
// capped at available days so short months never exceed the days in the month.
function periodInfo(doc, h, ps, td) {
  const pe = periodEnd(ps, h.sched.per); let done = 0, avail = 0, len = 0;
  const end = h.ended ? pdate(h.ended) : null, live = isLive(doc, h);
  for (let d = new Date(ps); d <= pe; d = addDays(d, 1)) {
    len++;
    if (end && d > end) continue;
    if (d > td) { if (live) avail++; continue; }
    const c = getCell(doc, h.id, d);
    if (c === "x") { done++; avail++; } else if (c === "." || c === "-") avail++;
  }
  const target = avail ? Math.min(avail, h.sched.n, Math.ceil(h.sched.n * avail / len)) : 0;
  return { done, target, met: target > 0 && done >= target, current: ps <= td && td <= pe, pe };
}
function periodList(doc, h, td) {
  const f = firstDate(doc, h.id); if (!f) return [];
  const out = [], stop = h.ended ? pdate(h.ended) : td;
  for (let ps = periodStart(f, h.sched.per); ps <= stop; ps = addDays(periodEnd(ps, h.sched.per), 1))
    out.push({ ps, ...periodInfo(doc, h, ps, td) });
  return out;
}
function habitStats(doc, h, td) {
  const total = totalDone(doc, h.id);
  if (h.sched.kind === "count") {
    const ps = periodList(doc, h, td);
    const seq = ps.filter(p => !(p.current && !p.met) && p.target > 0).map(p => p.met);
    const now = ps.length ? ps[ps.length - 1] : { done: 0, target: h.sched.n };
    return { total, now, ...runsOf(seq), atRisk: false };
  }
  const r = runsOf(dueSeq(doc, h.id, td));
  const todayCh = getCell(doc, h.id, td);
  return { total, cur: r.cur, best: r.best, atRisk: r.atRisk && todayCh === "." };
}

// Due and done for habits HS over FROM..TO.
// Skips ("-") protect streaks in dueSeq(), but still count as due here so scores always match your commitment.
// For count habits, done is capped against the share of p.target overlapping FROM..TO (using TO, not TD),
// so full-period spans keep all ticks up to p.target while partial windows (such as a rolling 30-day span)
// prorate the cut edge.
function span(doc, hs, from, to, td, whole = false, cut = td) {
  let due = 0, done = 0;
  const end = whole || to < td ? to : td;
  for (const h of hs) {
    if (h.sched.kind === "count") {
      for (let ps = periodStart(from, h.sched.per); ps <= end; ps = addDays(periodEnd(ps, h.sched.per), 1)) {
        const p = periodInfo(doc, h, ps, td); if (!p.target) continue;
        const lo = ps < from ? from : ps;
        const fullHi = p.pe < to ? p.pe : to;
        const hi = p.pe < end ? p.pe : end;
        if (hi < lo || fullHi < lo) continue;
        const pDays = dayCount(ps, p.pe);
        const sliceCap = p.target * dayCount(lo, fullHi) / pDays;
        const part = p.target * dayCount(lo, hi) / pDays;
        let ticks = 0;
        for (let d = new Date(lo); d <= hi && d <= cut; d = addDays(d, 1)) if (getCell(doc, h.id, d) === "x") ticks++;
        const dDone = Math.min(ticks, sliceCap);
        const dDue = whole ? sliceCap : Math.max(part, dDone);
        due += dDue; done += dDone;
      }
      continue;
    }
    let live = null;
    for (let d = new Date(from); d <= end; d = addDays(d, 1)) {
      if (d > td) {
        if (live === null) live = isLive(doc, h);
        if (live && h.sched.days.includes(dow(d))) due++;
        continue;
      }
      const c = getCell(doc, h.id, d);
      if (c === "x") { due++; if (d <= cut) done++; }
      else if (c === "-") due++;
      else if (c === "." && (whole || !sameDay(d, td))) due++;
    }
  }
  return { due, done };
}

function todayState(doc, td) {
  const due = [], done = [], skipped = [], atRisk = [];
  for (const id of activeIds(doc)) {
    const h = doc.habits.get(id), c = getCell(doc, id, td);
    let isDue;
    if (h.sched.kind === "count") isDue = c === "x" || !periodInfo(doc, h, periodStart(td, h.sched.per), td).met;
    else isDue = c === "x" || c === "." || c === "-";
    if (isDue) {
      due.push(id);
      if (c === "x") done.push(id);
      else if (h.sched.kind === "days" && c === "-") skipped.push(id);
      else if (h.sched.kind === "days") {
        const st = habitStats(doc, h, td);
        if (st.atRisk) atRisk.push({ id, h, streak: st.cur });
      }
    }
  }
  return { due, done, skipped, left: due.filter(id => !done.includes(id) && !skipped.includes(id)), atRisk };
}

let pastRev = 0;
const MEMO = new WeakMap();
function memo(d, key, f) {
  let m = MEMO.get(d);
  if (!m || m.rev !== pastRev) { m = new Map(); m.rev = pastRev; MEMO.set(d, m); }
  if (!m.has(key)) m.set(key, f());
  return m.get(key);
}

// A perfect day: decided from schedules, not whichever cells exist. Every active set-day habit that had
// started on or before D, wasn't retired, and was scheduled for that weekday must be ticked ("x").
function isPerfect(doc, d) {
  let any = false;
  const wd = dow(d);
  const ret = retiredSec(doc);
  const retIds = ret ? new Set(ret.ids) : new Set();
  for (const h of doc.habits.values()) {
    if (h.sched.kind !== "days") continue;
    const st = memo(doc, "first:" + h.id, () => firstDate(doc, h.id));
    if (!st || d < st) continue;
    if (h.ended && d > pdate(h.ended)) continue;
    if (!h.ended && retIds.has(h.id) && getCell(doc, h.id, d) === undefined) continue;
    if (!h.sched.days.includes(wd)) continue;
    any = true;
    if (getCell(doc, h.id, d) !== "x") return false;
  }
  return any;
}

// The week's score: due for the whole week, done so far; last week up to the same weekday;
// best finished full week ranked by completion share (tie-broken by ticks done), skipping a partial first week.
function weekScore(doc, td) {
  const hs = [...doc.habits.values()], mon = addDays(td, -dow(td));
  const now = span(doc, hs, mon, addDays(mon, 6), td, true);
  const first = firstDay(doc), lm = addDays(mon, -7);
  const last = first && first <= addDays(lm, 6) ? span(doc, hs, lm, addDays(lm, 6), td, false, addDays(lm, dow(td))).done : null;
  const best = memo(doc, "week" + ymd(mon), () => {
    let b = null;
    if (first) {
      const firstFull = dow(first) === 0 ? first : addDays(first, 7 - dow(first));
      for (let ps = firstFull; ps < mon; ps = addDays(ps, 7)) {
        const s = span(doc, hs, ps, addDays(ps, 6), td);
        if (!s.due) continue;
        const sh = s.done / s.due;
        if (!b || sh > b.share || (sh === b.share && s.done > b.done))
          b = { ps, done: s.done, due: s.due, share: sh };
      }
    }
    return b;
  });
  return { now, last, best, mon };
}

const MILESTONES = [10, 25, 50, 66, 100, 250, 500, 1000, 2500, 5000, 10000];

function fixes(doc, td) {
  const live = activeIds(doc).map(id => doc.habits.get(id)), out = [];
  const set = live.filter(h => h.sched.kind === "days"), y = addDays(td, -1), from = addDays(td, -90);
  const first = firstDay(doc);
  if (!first || dayCount(first, td) < 14) return [{ cls: "muted", text: "Tips on what to fix appear after about two weeks of ticks." }];
  let slip = null;
  for (const h of live) {
    const a = span(doc, [h], addDays(td, -29), td, td), b = span(doc, [h], addDays(td, -59), addDays(td, -30), td);
    if (a.due < 8 || b.due < 8) continue;
    const drop = pct(b.done, b.due) - pct(a.done, a.due);
    if (drop >= 10 && (!slip || drop > slip.drop)) slip = { h, drop, now: pct(a.done, a.due), before: pct(b.done, b.due) };
  }
  if (slip) out.push({ cls: "down", text: `${slip.h.name} is slipping: ${slip.now}% done in the last 30 days, down from ${slip.before}% in the 30 before.` });
  const wd = Array.from({ length: 7 }, () => [0, 0]);
  for (let d = new Date(from); d <= y; d = addDays(d, 1)) for (const h of set) {
    const c = getCell(doc, h.id, d);
    if (c === "x") { wd[dow(d)][0]++; wd[dow(d)][1]++; } else if (c === ".") wd[dow(d)][1]++;
  }
  const days = [0,1,2,3,4,5,6].filter(k => wd[k][1] >= 12);
  if (days.length > 1) {
    const k = days.reduce((a, b) => pct(...wd[b]) < pct(...wd[a]) ? b : a);
    const rest = days.filter(x => x !== k).reduce((s, x) => [s[0] + wd[x][0], s[1] + wd[x][1]], [0, 0]);
    if (pct(...rest) - pct(...wd[k]) >= 10)
      out.push({ text: `Your weakest day is ${WEEKDAY[k]}: ${pct(...wd[k])}% done, against ${pct(...rest)}% on other days.` });
  }
  let key = null;
  for (const h of set) {
    const on = [0, 0], off = [0, 0]; let nOn = 0, nOff = 0;
    for (let d = new Date(from); d <= y; d = addDays(d, 1)) {
      const c = getCell(doc, h.id, d); if (c !== "x" && c !== ".") continue;
      let x = 0, n = 0;
      for (const g of set) { if (g === h) continue; const cg = getCell(doc, g.id, d); if (cg === "x") { x++; n++; } else if (cg === ".") n++; }
      if (!n) continue;
      if (c === "x") { on[0] += x; on[1] += n; nOn++; } else { off[0] += x; off[1] += n; nOff++; }
    }
    if (nOn < 5 || nOff < 5) continue;
    const gap = pct(...on) - pct(...off);
    if (gap >= 15 && (!key || gap > key.gap)) key = { h, gap, on: pct(...on), off: pct(...off) };
  }
  if (key) out.push({ text: `When you do ${key.h.name}, you do ${key.on}% of your other habits. When you miss it, ${key.off}%.` });
  return out.length ? out : [{ cls: "up", text: "Steady across the board: no habit is slipping and no weekday lags behind." }];
}

/* ---------- edits & undo ---------- */
function makeId(doc, name) {
  const base = ((name.toLowerCase().match(/[a-z0-9]+/g) || ["habit"])[0]).slice(0, 8);
  let id = base, n = 2; while (doc.habits.has(id)) id = `${base}${n++}`;
  return id;
}
function sectionOf(doc, id) { return doc.sections.find(s => s.ids.includes(id)); }
function retiredSec(doc) { return doc.sections.find(s => s.name === "Retired"); }
const clean = s => s.replace(/ [|·] /g, " - ").replace(/[\r\n]+/g, " ").trim();

const UNDO = [];
let toastTimer = null, toastMsg = "";

function pushUndo(label) {
  if (!doc || readOnly) return;
  UNDO.push({ text: serialize(doc), label: label || "" });
  if (UNDO.length > 30) UNDO.shift();
}
function clearToast() {
  clearTimeout(toastTimer);
  toastMsg = "";
  drawToast();
}
function clearUndo() {
  UNDO.length = 0;
  clearToast();
}
function showToast(label) {
  toastMsg = label;
  clearTimeout(toastTimer);
  drawToast();
  toastTimer = setTimeout(() => { toastMsg = ""; drawToast(); }, 5000);
}
function drawToast() {
  let t = document.getElementById("undo-toast");
  if (!toastMsg || !UNDO.length) { if (t) t.remove(); return; }
  if (!t) { t = el("div", { id: "undo-toast", class: "toast", role: "status" }); document.body.append(t); }
  t.replaceChildren(el("span", { text: toastMsg }),
    el("button", { type: "button", text: "Undo", onclick: doUndo }),
    el("span", { class: "hint", text: "Ctrl+Z" }));
}
function doUndo() {
  if (!UNDO.length || readOnly) return;
  const snap = UNDO.pop();
  clearToast();
  doc = parseDoc(snap.text);
  pastRev++;
  fill(doc, today());
  render();
  queueSave(null, true);
}

/* ---------- talking to the helper ---------- */
const KEY = (location.hash.match(/k=([A-Za-z0-9_-]+)/) || [])[1] || "";
let doc = null, etag = null, readOnly = false, status = "", busy = false, dirty = false, lastDay = ymd(today());
let sel = "last5", prevSel = null, savedScroll = null;
const OPEN = new Set();
const isWarn = s => Boolean(s && s !== "Saved" && s !== "Saving…");

async function api(method, path, body) {
  const r = await fetch(path, { method, cache: "no-store",
    headers: { "X-Key": KEY, "Content-Type": "application/json" },
    body: body ? JSON.stringify(body) : undefined });
  let j = {}; try { j = await r.json(); } catch (e) {}
  return { status: r.status, j };
}
function setStatus(s) {
  status = s;
  const e = document.getElementById("status");
  if (e) e.textContent = s;
  const pill = document.getElementById("status-pill");
  if (pill) pill.classList.toggle("warn", isWarn(s));
}
function adopt(text, tag) {
  clearUndo();
  dirty = false;
  etag = tag; doc = parseDoc(text); readOnly = doc.fatal.length > 0; pastRev++;
  if (!readOnly) { fill(doc, today()); if (serialize(doc) !== text) queueSave(() => {}); }
  render();
}
async function load() {
  if (!KEY) { showMessage("Open the address that habit-tracker.py --url prints. It ends in #k= and a key."); return; }
  try {
    const v = await api("GET", "/api/file");
    if (v.status === 403) { showMessage("The key in this address is wrong. Run habit-tracker.py --url and use that address."); return; }
    adopt(v.j.text, v.j.etag);
    const ver = await api("GET", "/api/version");
    setStatus(ver.j.version && ver.j.version !== VERSION ? `Newer v${ver.j.version} running. Reload.` : "Saved");
  } catch (e) { showMessage("Can't reach the helper. Start it with __PY_CMD__ habit-tracker.py, then reload."); }
}
let saving = Promise.resolve();
function queueSave(redo, isUndo = false) { dirty = true; saving = saving.then(() => persist(redo, isUndo)); }
async function persist(redo, isUndo = false) {
  if (readOnly) { dirty = false; return; }
  busy = true; setStatus("Saving…");
  try {
    for (let attempt = 0; attempt < 3; attempt++) {
      const r = await api("PUT", "/api/file", { text: serialize(doc), base: etag });
      if (r.status === 200) { etag = r.j.etag; dirty = false; setStatus("Saved"); return; }
      if (r.status === 409) {           // the file changed on disk: reload it and clear stale undo snapshots
        etag = r.j.etag; doc = parseDoc(r.j.text); readOnly = doc.fatal.length > 0; pastRev++;
        clearUndo();
        if (readOnly) { dirty = false; render(); return; }
        fill(doc, today());
        if (isUndo || !redo) {
          dirty = false;
          render();
          setStatus(isUndo ? "File changed on disk. Undo cancelled." : "File changed on disk. Unsaved changes discarded.");
          return;
        }
        redo(doc);
        render();
        continue;
      }
      setStatus(r.j.error || `Save failed (${r.status}).`); return;
    }
    setStatus("Save failed: the file kept changing.");
  } catch (e) { setStatus("Can't reach the helper. Last change unsaved."); }
  finally { busy = false; }
}
function edit(fn, undoLabel) {
  if (readOnly || !doc) return;
  pushUndo(undoLabel);
  fn(doc); fill(doc, today()); render(); queueSave(fn);
  if (undoLabel) showToast(undoLabel); else clearToast();
}
function rollover() {
  if (ymd(today()) === lastDay || !doc) return;
  lastDay = ymd(today()); pastRev++;
  if (!readOnly) { fill(doc, today()); queueSave(() => {}); }
  render();
}
// No polling: the page looks at the file when you come back to it, and before every save.
async function check() {
  if (busy || !KEY || !doc) return;
  rollover();
  try {
    const r = await api("GET", "/api/stat");
    if (r.status === 200 && r.j.etag !== etag && !busy) {
      const hadUnsaved = dirty;
      const f = await api("GET", "/api/file");
      if (f.status === 200) {
        adopt(f.j.text, f.j.etag);
        if (hadUnsaved) setStatus("File changed on disk. Unsaved changes discarded.");
      }
    } else if (dirty) {
      queueSave();
    } else if (/reach/i.test(status)) {
      setStatus("Saved");
    }
  } catch (e) { setStatus("Can't reach the helper."); }
}
function armMidnight() {
  const n = new Date(), next = new Date(n.getFullYear(), n.getMonth(), n.getDate() + 1, 0, 0, 5);
  setTimeout(() => { rollover(); armMidnight(); }, next - n);
}

/* ---------- drawing ---------- */
function el(tag, attrs, ...kids) {
  const e = document.createElement(tag);
  for (const [k, v] of Object.entries(attrs || {})) {
    if (v === undefined || v === null || v === false) continue;
    if (k === "class") e.className = v;
    else if (k === "text") e.textContent = v;
    else if (k.startsWith("on")) e.addEventListener(k.slice(2), v);
    else e.setAttribute(k, v);
  }
  for (const k of kids.flat()) if (k !== null && k !== undefined && k !== false) e.append(k instanceof Node ? k : document.createTextNode(String(k)));
  return e;
}
function checkSvg() {
  const ns = "http://www.w3.org/2000/svg";
  const s = document.createElementNS(ns, "svg");
  s.setAttribute("viewBox", "0 0 12 12"); s.setAttribute("fill", "none"); s.setAttribute("aria-hidden", "true");
  const p = document.createElementNS(ns, "path");
  p.setAttribute("d", "M2.2 6.3L4.9 9L9.8 3.2");
  p.setAttribute("stroke", "currentColor"); p.setAttribute("stroke-width", "2");
  p.setAttribute("stroke-linecap", "round"); p.setAttribute("stroke-linejoin", "round");
  s.append(p); return s;
}
function showMessage(msg) { document.getElementById("app").replaceChildren(el("p", { class: "notice", text: msg })); }
function noteFor(mo, day, id) { return mo ? mo.notes.find(n => n.day === day && n.id === id) : null; }
const WORD = { x: "done", ".": "not done", "-": "skipped", "_": "rest day" };

let starts = new Map();
const startOf = id => { if (!starts.has(id)) starts.set(id, firstDate(doc, id)); return starts.get(id); };

// Setting a pre-start day to done/miss/skip starts the habit there and fills intervening days.
// Choosing rest day ("_") on a pre-start cell never backfills misses.
function setDay(dd, h, d, want) {
  if (want !== "_") {
    const st = firstDate(dd, h.id), end = st || addDays(today(), 1);
    if (d < end) for (let x = addDays(d, 1); x < end; x = addDays(x, 1)) {
      const c = getCell(dd, h.id, x); if (c === undefined || c === "_") setCell(dd, h.id, x, defaultCh(h, x));
    }
  }
  setCell(dd, h.id, d, want);
}
const isPre = (h, d, td) => { const st = startOf(h.id); return d < td && (st ? d < st : true); };

function cellTd(h, d, td, cls, riskToday) {
  const ahead = d > td, pre = !ahead && !h.ended && isPre(h, d, td);
  const c = pre ? undefined : getCell(doc, h.id, d), nt = noteFor(doc.months.get(mkey(d)), d.getDate(), h.id);
  const rest = h.sched.kind === "days" && !h.sched.days.includes(dow(d));
  let inner = null;
  if (ahead) inner = el("span", { class: rest ? "rest faint" : "tile f" });
  else if (pre) inner = el("span", { class: "tile pre" });
  else if (c === "_") inner = el("span", { class: "rest" });
  else if (c !== undefined) {
    const isT = sameDay(d, td) && c === ".";
    const tcls = ["tile", c === "x" ? "x" : c === "-" ? "k" : "", isT ? (riskToday ? "risk" : "today") : ""].filter(Boolean).join(" ");
    inner = el("span", { class: tcls }, c === "x" ? checkSvg() : null);
  }
  const can = !ahead && !readOnly && (pre || c !== undefined);
  const stateTxt = pre ? "before this habit began · click to tick" : (WORD[c] || "") + (sameDay(d, td) && riskToday ? " · missed yesterday (never miss twice)" : "");
  const title = `${dayLabel(d)} · ${stateTxt}${nt ? " · " + nt.text : ""}`;
  return el("td", { class: [cls, can ? "c" : "", nt ? "note" : ""].filter(Boolean).join(" "), title,
    onclick: can ? () => {
      const next = c === "x" ? defaultCh(h, d) : "x";
      const lbl = `${next === "x" ? "Ticked" : "Unticked"} ${h.name} · ${short(d)}`;
      edit(dd => setDay(dd, h, d, next), lbl);
    } : null,
    oncontextmenu: can ? ev => { ev.preventDefault(); dayPop(ev.currentTarget, d, h, pre); } : null }, inner);
}

function setNote(dd, d, id, text) {
  const k = mkey(d); let m = dd.months.get(k); if (!m) { m = newMonth(k); dd.months.set(k, m); }
  m.notes = m.notes.filter(n => !(n.day === d.getDate() && n.id === id));
  if (text) m.notes.push({ day: d.getDate(), id, text });
}

let pop = null;
function closePop(save) {
  if (!pop) return;
  const p = pop; pop = null;
  p.box.remove();
  document.removeEventListener("click", p.outside, true);
  document.removeEventListener("contextmenu", p.other, true);
  document.removeEventListener("scroll", p.scrolled, true);
  window.removeEventListener("resize", p.other);
  if (save) p.apply(null);
}
function dayPop(anchor, d, h, pre) {
  closePop(true);
  const id = h ? h.id : null, nt = noteFor(doc.months.get(mkey(d)), d.getDate(), id), was = nt ? nt.text : "";
  const off = h ? defaultCh(h, d) : null;
  const canSkip = Boolean(h && h.sched.kind === "days" && off !== "_");
  const curC = h ? getCell(doc, id, d) : undefined;
  let pendingSkip = false;
  const input = el("input", { type: "text", value: was,
    placeholder: curC === "-" ? "Reason for skipping (required)" : "Note (optional)", "aria-label": "Note" });
  const errEl = el("div", { class: "pop-err" });
  const apply = want => {
    const text = clean(input.value), c = h ? getCell(doc, id, d) : undefined;
    if (want === null && pendingSkip) {
      if (!text) return;
      want = "-";
    }
    if (want === "-" && !text) return;
    if (want === null && h && c === "-" && !text) return;
    if ((want === null || want === c) && text === was) return;
    const lbl = want !== null && h ? `Set ${h.name} (${short(d)}) to ${WORD[want]}` : `Updated note · ${short(d)}`;
    edit(dd => { if (want !== null) setDay(dd, h, d, want); if (text !== was) setNote(dd, d, id, text); }, lbl);
  };
  let states = null;
  const stateBtns = [];
  if (h) {
    const opts = [["Done", "x"], [off === "_" ? "Rest day" : "Not done", off]];
    if (canSkip) opts.push(["Skip", "-"]);
    states = el("div", { class: "states" }, ...opts.map(([label, ch]) => {
      const b = el("button", { type: "button", class: curC === ch ? "on" : null, text: label, onclick: () => {
        if (ch === "-") {
          if (!clean(input.value)) {
            pendingSkip = true;
            stateBtns.forEach(([btn, k]) => btn.classList.toggle("on", k === "-"));
            input.placeholder = "Reason for skipping (required)";
            errEl.textContent = "Add a reason to skip (e.g. flu, travel), then press Enter.";
            input.focus();
            return;
          }
          closePop(false); apply("-"); return;
        }
        pendingSkip = false;
        closePop(false); apply(ch);
      } });
      stateBtns.push([b, ch]);
      return b;
    }));
  }
  const preMsg = canSkip
    ? "Before this habit began. Choosing Done, Not done, or Skip makes this its first day."
    : off === "_"
      ? "Before this habit began. Choosing Done makes this its first day."
      : "Before this habit began. Choosing Done or Not done makes this its first day.";
  const caret = el("i", { class: "caret" });
  const box = el("div", { class: "pop", role: "dialog", "aria-label": h ? h.name : "Note for the day" }, caret,
    el("div", { class: "t", text: `${h ? h.name : "Whole day"} · ${dayLabel(d)}` }), states, input, errEl,
    pre ? el("div", { class: "k", text: preMsg }) : null,
    el("div", { class: "k", text: canSkip
      ? "Skip protects your streak, counts as due, and needs a note · Enter saves · Esc closes"
      : "Enter saves note · Esc closes without saving" }));
  input.addEventListener("input", () => { if (errEl.textContent && clean(input.value)) errEl.textContent = ""; });
  input.addEventListener("keydown", e => {
    if (e.key !== "Enter") return;
    const text = clean(input.value);
    if (pendingSkip) {
      if (!text) { errEl.textContent = "Add a reason to skip, or press Esc to cancel."; return; }
      closePop(false); apply("-"); return;
    }
    if (h && curC === "-" && !text) {
      errEl.textContent = "Skipped days need a reason. Change the status or enter a reason.";
      return;
    }
    closePop(false); apply(null);
  });
  box.addEventListener("keydown", e => { if (e.key === "Escape") closePop(false); });
  const p = { box, apply,
    outside: e => { if (!box.contains(e.target)) { e.stopPropagation(); e.preventDefault(); closePop(true); } },
    other: e => { if (!e || !box.contains(e.target)) closePop(true); },
    scrolled: e => { if (e.target !== document && !box.contains(e.target)) closePop(true); } };
  document.body.append(box);
  const r = anchor.getBoundingClientRect(), w = box.offsetWidth, ht = box.offsetHeight;
  const x = Math.max(8, Math.min(r.left + r.width / 2 - w / 2, innerWidth - w - 8));
  const up = r.bottom + 10 + ht > innerHeight - 8 && r.top - ht - 10 > 8;
  box.classList.toggle("up", up);
  box.style.left = `${x + scrollX}px`; box.style.top = `${(up ? r.top - ht - 10 : r.bottom + 10) + scrollY}px`;
  caret.style.left = `${Math.max(10, Math.min(r.left + r.width / 2 - x - 6, w - 22))}px`;
  pop = p;
  document.addEventListener("click", p.outside, true);
  document.addEventListener("contextmenu", p.other, true);
  document.addEventListener("scroll", p.scrolled, true);
  window.addEventListener("resize", p.other);
  input.focus({ preventScroll: true });
}

function periodOptions(td) {
  const months = new Set([...doc.months.keys(), mkey(td)]);
  const first = [...months].sort()[0]; let [y, m] = first.split("-").map(Number);
  for (let i = 0; i < 12; i++) { if (--m < 1) { m = 12; y--; } months.add(`${y}-${pad(m)}`); }
  const ms = [...months].sort().reverse(), ys = [...new Set(ms.map(m => m.slice(0, 4)))];
  return el("select", { "aria-label": "View period", onchange: e => { sel = e.target.value; render(); } },
    el("option", { value: "last5", text: "Last 5 weeks", selected: sel === "last5" ? "selected" : null }),
    el("optgroup", { label: "Months" }, ...ms.map(m => el("option", { value: "m:" + m, selected: sel === "m:" + m ? "selected" : null,
      text: `${MONTHS[Number(m.slice(5)) - 1]} ${m.slice(0, 4)}` }))),
    el("optgroup", { label: "Years" }, ...ys.map(y => el("option", { value: "y:" + y, text: y, selected: sel === "y:" + y ? "selected" : null }))));
}
function topBar(td) {
  const dark = document.documentElement.dataset.theme === "dark";
  return el("header", { class: "topbar" },
    el("div", { class: "date-head" },
      el("span", { class: "date-title", text: `${WEEKDAY[dow(td)]}, ${td.getDate()} ${MONTHS[td.getMonth()]} ${td.getFullYear()}` }),
      el("span", { id: "status-pill", class: "status-pill" + (isWarn(status) ? " warn" : "") },
        el("i", { class: "dot" }), el("span", { id: "status", text: status || "Saved" }))),
    el("div", { class: "controls" }, periodOptions(td),
      el("button", { type: "button", text: dark ? "Light" : "Dark", onclick: toggleTheme })));
}
function notices() {
  const out = [];
  if (doc.fatal.length) out.push(el("div", { class: "notice" },
    el("div", { style: "font-weight:600;margin-bottom:4px", text: "habits.md has a problem, so the page won't change it until you fix it in a text editor:" }),
    ...doc.fatal.map(f => el("div", { text: f }))));
  if (doc.warn.length) out.push(el("div", { class: "notice warn" }, ...doc.warn.map(w => el("div", { text: w }))));
  return out;
}

function anchorClass(p) { return p < 16 ? " anchor-left" : p > 84 ? " anchor-right" : " anchor-mid"; }

function scoreBlock(td) {
  const w = weekScore(doc, td), due = Math.round(w.now.due), done = Math.round(w.now.done);
  if (!due) return [el("div", { class: "card hero" }, el("p", { class: "muted", style: "margin:0", text: "Nothing is due this week. Add a habit with New habit below." }))];
  const pctVal = pct(done, due);
  const pos = x => Math.max(0, Math.min(100, 100 * x / due));
  const track = el("div", { class: "track" }, el("div", { class: "fill", style: `width:${pos(done).toFixed(1)}%` }));
  const last = w.last === null ? null : Math.round(w.last);

  if (last !== null) {
    const lp = pos(last);
    track.append(el("div", { class: "mark last" + anchorClass(lp), style: `left:${lp.toFixed(1)}%`,
      title: `Last week, Monday to ${WEEKDAY[dow(td)]}: ${last} done` },
      el("span", { class: "tip", text: `Last week by ${WD[dow(td)]}: ${last}` })));
  }
  const deltas = [];
  if (last !== null) {
    const g = done - last;
    deltas.push(el("span", { class: "badge" + (g > 0 ? " up" : g < 0 ? " down" : ""),
      text: g > 0 ? `▲ ${g} ahead of last week by ${WD[dow(td)]}`
          : g < 0 ? `▼ ${Math.abs(g)} behind last week by ${WD[dow(td)]}`
          : `Same as last week by ${WD[dow(td)]}` }));
  }
  if (w.best) {
    const bp = Math.max(0, Math.min(100, w.best.share * 100));
    const bPct = Math.round(w.best.share * 100);
    track.append(el("div", { class: "mark best" + anchorClass(bp), style: `left:${bp.toFixed(1)}%`,
      title: `Best full week (week of ${short(w.best.ps)}): ${bPct}% (${Math.round(w.best.done)} of ${Math.round(w.best.due)} done)` },
      el("span", { class: "tip", text: `Best week: ${bPct}%` })));
    const curShare = done / due;
    const beatNeed = Math.floor(w.best.share * due) + 1 - done;
    let bestTxt, bestUp = false;
    if (curShare > w.best.share) { bestTxt = `Beating your best week (${bPct}%)`; bestUp = true; }
    else if (w.best.share >= 1) {
      if (done >= due) { bestTxt = "Matched your best week (100%)"; bestUp = true; }
      else bestTxt = `${due - done} more to match your best week (100%)`;
    } else if (curShare === w.best.share) {
      bestTxt = `Tied your best week (${bPct}%) · 1 more to beat`;
    } else {
      bestTxt = `${beatNeed} more to beat your best week (${bPct}%)`;
    }
    deltas.push(el("span", { class: "badge" + (bestUp ? " up" : ""), text: bestTxt }));
  }

  const st = todayState(doc, td);
  const riskSet = new Set(st.atRisk.map(x => x.id));
  const skipSet = new Set(st.skipped);
  const dots = el("span", { class: "today-dots", "aria-hidden": "true" },
    ...st.due.map(id => el("i", { class: st.done.includes(id) ? "on" : skipSet.has(id) ? "skip" : riskSet.has(id) ? "risk" : "" })));
  const actions = [];
  let cueNode;
  if (!st.due.length) {
    cueNode = el("span", { class: "next-cue", text: "Nothing scheduled today." });
  } else if (!st.left.length) {
    if (st.skipped.length) {
      cueNode = el("span", { class: "next-cue" },
        el("b", { text: `${st.done.length} of ${st.due.length} done today.` }),
        el("span", { class: "muted", text: ` · ${st.skipped.length} skipped` }));
    } else {
      cueNode = el("span", { class: "next-cue" },
        el("b", { text: `All ${st.due.length} done today.` }),
        isPerfect(doc, td) ? el("span", { class: "badge up", style: "margin-left:8px", text: "Perfect day" }) : null);
    }
  } else {
    const nextId = st.left[0], nextH = doc.habits.get(nextId);
    const cue = nextH.desc.join(" ");
    cueNode = el("span", { class: "next-cue" },
      "Next up: ", el("b", { text: nextH.name }),
      cue ? ` · ${cue}` : "",
      st.left.length > 1 ? el("span", { class: "muted", text: ` · ${st.left.length - 1} more left` }) : null);
    if (!readOnly) {
      if (st.atRisk.length) {
        const r = st.atRisk[0];
        actions.push(el("button", { type: "button", class: "amber-btn",
          title: `${r.h.name} missed yesterday. Do it today to save your ${r.streak}-day streak.`,
          text: `Save ${r.streak}d streak: ${r.h.name}`,
          onclick: () => edit(dd => setDay(dd, r.h, td, "x"), `Saved ${r.streak}d streak · ${r.h.name}`) }));
      }
      if (!st.atRisk.length || st.atRisk[0].id !== nextId) {
        actions.push(el("button", { type: "button", class: "primary", text: `Mark ${nextH.name} done`,
          onclick: () => edit(dd => setDay(dd, nextH, td, "x"), `Ticked ${nextH.name} · ${short(td)}`) }));
      }
    }
  }

  return [el("section", { class: "card hero" },
    el("div", { class: "hero-top" },
      el("div", { class: "score-group" },
        el("span", { class: "score", text: `${done} of ${due}` }),
        el("span", { class: "score-sub", text: "done this week" }),
        el("span", { class: "pct-pill", text: `${pctVal}%` })),
      el("div", { class: "deltas" }, ...deltas)),
    el("div", { class: "track-wrap" }, track),
    el("div", { class: "today-strip" },
      el("div", { class: "today-main" },
        st.due.length ? el("span", { class: "today-count", text: `Today ${st.done.length}/${st.due.length}` }) : null,
        st.due.length ? dots : null,
        cueNode),
      actions.length ? el("div", { class: "today-actions" }, ...actions) : null))];
}

function gridDays(td) {
  if (sel === "last5") { const mon = addDays(td, -dow(td) - 28); return [...Array(35)].map((_, i) => addDays(mon, i)); }
  const [y, m] = sel.slice(2).split("-").map(Number);
  return [...Array(dim(y, m))].map((_, i) => new Date(y, m - 1, i + 1, 12));
}
function nameCell(h) {
  return el("div", { class: "ynm" }, el("button", { type: "button", class: "name", text: h.name, title: "Edit", onclick: () => habitDialog(h) }),
    h.desc.length ? el("div", { class: "sub", text: h.desc.join(" "), title: h.desc.join("\n") }) : null);
}
function nameTd(h, td, home, stats) {
  let sub = h.desc.join(" "), subCls = "sub";
  if (home && stats && stats.atRisk) {
    sub = `Missed yesterday · save ${stats.cur}d streak`;
    subCls = "sub risk-txt";
  } else if (home && h.sched.kind === "count") {
    const p = periodInfo(doc, h, periodStart(td, h.sched.per), td);
    sub = `${p.done} of ${p.target} this ${h.sched.per}` + (sub ? ` · ${sub}` : "");
  }
  return el("td", { class: "hab" }, el("button", { type: "button", class: "name", text: h.name, title: "Edit habit", onclick: () => habitDialog(h) }),
    sub ? el("div", { class: subCls, text: sub, title: h.desc.join("\n") || sub }) : null);
}

function gameTds(h, td, mon, s) {
  const unit = h.sched.kind === "count" ? (h.sched.per === "month" ? " mo" : " wk") : "";
  let week = 0; for (let d = new Date(mon); d <= td; d = addDays(d, 1)) if (getCell(doc, h.id, d) === "x") week++;
  const hit = MILESTONES.filter(m => m <= s.total && m > s.total - week).pop(), next = MILESTONES.find(m => m > s.total);
  const tip = `${s.total} done in all` + (hit ? ` (passed ${hit} this week)` : "")
    + (hit === 66 || next === 66 ? ". 66 is about when an average habit starts to run on its own." : ".");
  const streakCell = s.atRisk
    ? el("td", { class: "num", title: `Missed yesterday. Tick today to keep your ${s.cur}-day streak.` }, el("span", { class: "num-pill risk", text: `${s.cur}` }))
    : el("td", { class: "num", text: `${s.cur}${unit}` });
  let totalCell;
  if (hit) {
    totalCell = el("td", { class: "num", title: tip }, el("span", { class: "num-pill hit", text: `${hit} ✓` }));
  } else {
    totalCell = el("td", { class: "num", title: tip },
      el("span", { class: "tip" }, String(s.total), next ? el("span", { class: "muted", text: ` / ${next}` }) : null));
  }
  return [streakCell, el("td", { class: "num muted", text: `${s.best}${unit}` }), totalCell];
}
function monthTds(h, days, td) {
  const s = span(doc, [h], days[0], days[days.length - 1], td), due = Math.round(s.due), done = Math.round(s.done);
  return [el("td", { class: "num muted", text: due ? `${done} of ${due}` : "" }), el("td", { class: "num", text: due ? `${pct(done, due)}%` : "" })];
}

function viewDays(td) {
  const days = gridDays(td), home = sel === "last5", mon = addDays(td, -dow(td));
  const k = home ? null : sel.slice(2), mo = k ? doc.months.get(k) : null;
  const heads = home ? [["Streak", 60], ["Best", 50], ["Total / Goal", 96]] : [["Done", 78], ["Share", 62]];
  const n = 1 + days.length + heads.length;
  const isWk = (d, i) => i > 0 && dow(d) === 0;
  const dc = (d, i) => [isWk(d, i) ? "wk" : "", sameDay(d, td) ? "now" : ""].filter(Boolean).join(" ");
  const wkCount = days.filter((d, i) => isWk(d, i)).length;
  const tableW = 186 + 24 * days.length + 8 * wkCount + heads.reduce((a, [, w]) => a + w, 0);

  const table = el("table", { class: "grid", style: `width:${tableW}px` },
    el("colgroup", {}, el("col", { style: "width:186px" }),
      ...days.map((d, i) => el("col", { class: isWk(d, i) ? "d wk" : "d" })),
      ...heads.map(([, w]) => el("col", { style: `width:${w}px` }))));
  const thead = el("thead"), tbody = el("tbody");
  const blank = () => heads.map(() => el("th"));
  if (home) thead.append(el("tr", {}, el("th", { class: "first" }), ...days.map((d, i) => el("th", { class: "mo " + dc(d, i),
    text: i === 0 || d.getDate() === 1 ? MONTHS[d.getMonth()].slice(0, 3) : "" })), ...blank()));
  thead.append(el("tr", {}, el("th", { class: "first" }), ...days.map((d, i) => el("th", { class: dc(d, i), text: WD[dow(d)][0] })), ...blank()));
  thead.append(el("tr", {}, el("th", { class: "first" }), ...days.map((d, i) => {
    const p = d <= td && isPerfect(doc, d), dn = noteFor(doc.months.get(mkey(d)), d.getDate(), null);
    const canNote = d <= td && !readOnly;
    return el("th", { class: ["dn", dc(d, i), p ? "p" : "", dn ? "note" : "", canNote ? "c" : ""].filter(Boolean).join(" "),
      title: `${dayLabel(d)}${p ? " · perfect day" : ""}${dn ? " · " + dn.text : ""}${d <= td ? " · click to note the day" : ""}`,
      onclick: canNote ? ev => dayPop(ev.currentTarget, d, null) : null },
      el("span", { class: "dnum", text: String(d.getDate()) }));
  }), ...heads.map(([t]) => el("th", { class: "num", title: {
    Streak: "Consecutive days done (or weeks/months met). One miss doesn't break it; two in a row do.",
    Best: "Your longest streak.",
    "Total / Goal": "All-time ticks and your next milestone: 10, 25, 50, 66, 100, 250, 500, 1000 and up.",
    Done: "Done of what was due this month.",
    Share: "The share of what was due that you did." }[t] }, el("span", { class: "tip", text: t })))));

  const st = todayState(doc, td);
  let shown = 0;
  for (const s of orderedSections(doc)) {
    if (home && s.name === "Retired") continue;
    const ids = home ? s.ids : s.ids.filter(id => s.name !== "Retired" || (mo && mo.rows.has(id)));
    if (!ids.length && !(home && s.name)) continue;
    if (s.name) {
      const due = ids.filter(id => st.due.includes(id));
      const meta = [home && due.length ? `${due.filter(id => st.done.includes(id)).length}/${due.length} today` : "", s.desc.join(" ")].filter(Boolean).join(" · ");
      tbody.append(el("tr", { class: "sec" }, el("td", { colspan: String(n) }, el("div", { class: "sec-bar" },
        home ? el("button", { type: "button", class: "sec-title", text: s.name, title: "Edit section", onclick: () => sectionDialog(s) })
             : el("span", { class: "sec-title", style: "cursor:default", text: s.name }),
        meta ? el("span", { class: "sec-meta", text: meta }) : null,
        home && !readOnly ? el("button", { type: "button", class: "link", text: "+ Habit", onclick: () => habitDialog(null, s) }) : null))));
    }
    for (const id of ids) {
      const h = doc.habits.get(id);
      const stats = home ? habitStats(doc, h, td) : null;
      tbody.append(el("tr", { class: "hrow" },
        nameTd(h, td, home, stats),
        ...days.map((d, i) => cellTd(h, d, td, dc(d, i), stats && stats.atRisk)),
        ...(home ? gameTds(h, td, mon, stats) : monthTds(h, days, td))));
      shown++;
    }
  }
  table.append(thead, tbody);

  const cardKids = [el("div", { class: "gridwrap" }, table)];
  if (!shown) cardKids.push(el("p", { class: "muted", style: "margin:14px 0 0", text: home ? "No habits yet. Add one with New habit." : "Nothing recorded this month." }));
  const legend = el("div", { class: "legend" },
    el("span", {}, el("i", { class: "tile x" }, checkSvg()), "Done"),
    el("span", {}, el("i", { class: "tile" }), "Not done"),
    el("span", {}, el("i", { class: "tile k" }), "Skip"),
    el("span", {}, el("i", { class: "tile risk" }), "Save streak"),
    el("span", {}, el("i", { class: "rest" }), "Rest"));
  if (home) {
    cardKids.push(el("div", { class: "grid-foot" },
      el("div", { style: "display:flex;gap:8px;flex-wrap:wrap" },
        !readOnly ? el("button", { type: "button", text: "+ New habit", onclick: () => habitDialog(null, null) }) : null,
        !readOnly ? el("button", { type: "button", text: "+ New section", onclick: () => sectionDialog(null) }) : null),
      legend));
  } else {
    cardKids.push(el("div", { class: "grid-foot" },
      el("button", { type: "button", text: "← Last 5 weeks", onclick: () => { sel = "last5"; render(); } }),
      legend));
  }
  const out = [el("section", { class: "card grid-card" }, ...cardKids)];
  if (mo && mo.notes.length) {
    out.push(el("section", { class: "card notes-card" },
      el("div", { class: "section-label", text: "Month notes" }),
      ...[...mo.notes].sort((a, b) => a.day - b.day).map(nt => {
        const d = pdate(`${k}-${pad(nt.day)}`);
        return el("div", { class: "note-row" },
          el("span", { class: "muted", text: `${dayLabel(d)} · ${nt.id ? (doc.habits.get(nt.id) || { name: nt.id }).name : "Day"}: ` }), nt.text);
      })));
  }
  return out;
}

function viewYear(td) {
  const y = Number(sel.slice(2)), inner = [];
  const head = el("div", { class: "ycells" }, ...MONTHS.map(m => el("span", { class: "dn", style: "width:56px;text-align:center", text: m.slice(0, 3) })),
    el("span", { class: "dn", style: "width:56px;text-align:center;font-weight:600;color:var(--text)", text: "Year" }));
  inner.push(el("div", { class: "yrow head" }, el("div", { class: "ynm" }, el("b", { text: String(y) })), head));
  const cell = (hs, m) => {
    const from = m === null ? new Date(y, 0, 1, 12) : new Date(y, m, 1, 12), to = m === null ? new Date(y, 11, 31, 12) : new Date(y, m + 1, 0, 12);
    if (from > td) return el("span", { class: "yc none" });
    const s = span(doc, hs, from, to, td), due = Math.round(s.due), done = Math.round(s.done);
    if (!due) return el("span", { class: "yc none" });
    const p = pct(done, due), lv = p >= 90 ? " l4" : p >= 70 ? " l3" : p >= 40 ? " l2" : p > 0 ? " l1" : "";
    return el("span", { class: "yc" + lv, text: `${p}%`, title: `${done} of ${due} done`,
      onclick: m === null ? null : () => { sel = `m:${y}-${pad(m + 1)}`; render(); } });
  };
  const row = (label, hs) => el("div", { class: "yrow" }, label, el("div", { class: "ycells" },
    ...[0,1,2,3,4,5,6,7,8,9,10,11].map(m => cell(hs, m)), cell(hs, null)));
  const all = [...doc.habits.values()].filter(h => { const f = firstDate(doc, h.id); return f && f.getFullYear() <= y; });
  inner.push(row(el("div", { class: "ynm" }, el("b", { text: "All habits" })), all));
  for (const s of orderedSections(doc)) {
    const hs = s.ids.map(id => doc.habits.get(id)).filter(h => all.includes(h)); if (!hs.length) continue;
    if (s.name) inner.push(el("div", { class: "ysec", text: s.name }));
    for (const h of hs) inner.push(row(nameCell(h), [h]));
  }
  return [el("section", { class: "card year-card" },
    el("div", { style: "overflow-x:auto" }, ...inner),
    el("div", { class: "grid-foot" },
      el("button", { type: "button", text: "← Last 5 weeks", onclick: () => { sel = "last5"; render(); } }),
      el("span", { class: "muted small", text: "Each tile is share of scheduled habits completed. Click a month to inspect." })))];
}

function fold(name, sub, build) {
  const d = el("details", { class: "fold", open: OPEN.has(name) ? "open" : null,
    ontoggle: e => { if (e.target.open !== OPEN.has(name)) { e.target.open ? OPEN.add(name) : OPEN.delete(name); render(); } } },
    el("summary", {}, name, sub ? el("small", { text: sub }) : null));
  if (OPEN.has(name)) d.append(el("div", {}, ...build()));
  return d;
}

function insights(td) {
  const fixItems = fixes(doc, td).map(f => el("li", { class: "fix-item " + (f.cls || "") },
    el("i", { class: "fix-dot" }), el("span", { text: f.text })));
  const out = [el("section", { class: "card fix-card" },
    el("div", { class: "section-label", text: "What to fix" }),
    el("ul", { class: "fix-list" }, ...fixItems))];

  const hs = [...doc.habits.values()], mon = addDays(td, -dow(td)), first = firstDay(doc);
  out.push(el("div", { class: "folds" },
    fold("Compared", "this week, month and year against last and best", () => {
      const rows = [], row = (label, when, from, to) => {
        const s = span(doc, hs, from, to, td), due = Math.round(s.due), done = Math.round(s.done);
        let perfect = 0; for (let d = new Date(from); d <= to && d <= td; d = addDays(d, 1)) if (isPerfect(doc, d)) perfect++;
        rows.push(el("tr", {}, el("td", {}, el("b", { text: label }), " ", el("span", { class: "muted small", text: when })),
          el("td", { text: `${done} of ${due}` }), el("td", { text: due ? `${pct(done, due)}%` : "" }), el("td", { text: String(perfect) })));
      };
      const w = weekScore(doc, td);
      row("This week", "so far", mon, addDays(mon, 6));
      if (w.last !== null) row("Last week", short(addDays(mon, -7)), addDays(mon, -7), addDays(mon, -1));
      if (w.best) row("Best week", short(w.best.ps), w.best.ps, addDays(w.best.ps, 6));
      const ms = new Date(td.getFullYear(), td.getMonth(), 1, 12), lm = new Date(td.getFullYear(), td.getMonth() - 1, 1, 12);
      row("This month", "so far", ms, periodEnd(ms, "month"));
      if (first && first <= periodEnd(lm, "month")) row(MONTHS[lm.getMonth()], String(lm.getFullYear()), lm, periodEnd(lm, "month"));
      const bm = memo(doc, "month" + ymd(ms), () => {
        let b = null;
        if (first) {
          const startMo = first.getDate() === 1
            ? new Date(first.getFullYear(), first.getMonth(), 1, 12)
            : new Date(first.getFullYear(), first.getMonth() + 1, 1, 12);
          for (let m = startMo; m < ms; m = new Date(m.getFullYear(), m.getMonth() + 1, 1, 12)) {
            const s = span(doc, hs, m, periodEnd(m, "month"), td);
            if (!s.due) continue;
            const sh = s.done / s.due;
            if (!b || sh > b.share || (sh === b.share && s.done > b.done))
              b = { m, done: s.done, due: s.due, share: sh };
          }
        }
        return b;
      });
      if (bm) row("Best month", `${MONTHS[bm.m.getMonth()]} ${bm.m.getFullYear()}`, bm.m, periodEnd(bm.m, "month"));
      const yr = td.getFullYear();
      row("This year", "so far", new Date(yr, 0, 1, 12), new Date(yr, 11, 31, 12));
      if (first && first.getFullYear() < yr) row("Last year", String(yr - 1), new Date(yr - 1, 0, 1, 12), new Date(yr - 1, 11, 31, 12));
      const out2 = [el("table", { class: "data" }, el("tr", {}, el("th"), el("th", { text: "Done" }), el("th", { text: "Share" }), el("th", { text: "Perfect days (all set-day habits)" })), ...rows)];
      if (first && first <= periodEnd(lm, "month")) {
        // Both months pass full-month [from, to] with matching day-of-month cutoff so count habits compare fairly.
        const now = Math.round(span(doc, hs, ms, periodEnd(ms, "month"), td, false, td).done);
        const thenCut = new Date(lm.getFullYear(), lm.getMonth(), Math.min(td.getDate(), dim(lm.getFullYear(), lm.getMonth() + 1)), 12);
        const then = Math.round(span(doc, hs, lm, periodEnd(lm, "month"), td, false, thenCut).done);
        const g = now - then;
        out2.push(el("p", { style: "margin:12px 0 0;font-size:14px", class: g > 0 ? "up" : g < 0 ? "down" : "muted",
          text: g > 0 ? `▲ ${g} ahead of ${MONTHS[lm.getMonth()]} at this point.`
              : g < 0 ? `▼ ${Math.abs(g)} behind ${MONTHS[lm.getMonth()]} at this point.`
              : `Same as ${MONTHS[lm.getMonth()]} at this point.` }));
      }
      return out2;
    }),
    fold("Each week", "last 12 weeks", () => {
      const ws = [11,10,9,8,7,6,5,4,3,2,1,0].map(k => addDays(mon, -7 * k)).filter(ps => first && addDays(ps, 6) >= first);
      const vals = ws.map((ps, idx) => { const s = span(doc, hs, ps, addDays(ps, 6), td); return { ps, p: pct(s.done, s.due), cur: idx === ws.length - 1 }; });
      return [el("p", { class: "muted small", style: "margin:8px 0 4px", text: "Each bar is one week's share done. The rightmost bar is this week so far." }),
        el("div", { class: "bars" }, ...vals.map(v => el("div", { class: "bar-col" + (v.cur ? " cur" : ""), title: `Week of ${short(v.ps)}: ${v.p}%` },
          el("span", { class: "bar-val", text: `${v.p}%` }),
          el("div", { class: "bar-fill", style: `height:${Math.max(v.p, 2)}%` })))),
        el("div", { class: "names" }, ...vals.map((v, i) => el("span", { text: i % 2 === 0 || i === vals.length - 1 ? short(v.ps) : "" })))];
    }),
    fold("Each habit", "last 30 days vs the 30 before", () => {
      const rows = activeIds(doc).map(id => {
        const h = doc.habits.get(id), a = span(doc, [h], addDays(td, -29), td, td), b = span(doc, [h], addDays(td, -59), addDays(td, -30), td);
        const s = habitStats(doc, h, td), g = a.due && b.due ? pct(a.done, a.due) - pct(b.done, b.due) : null;
        const next = MILESTONES.find(m => m > s.total);
        const unit = h.sched.kind === "count" ? " " + h.sched.per + "s" : "";
        return el("tr", {}, el("td", { text: h.name }), el("td", { text: a.due ? `${pct(a.done, a.due)}%` : "" }),
          el("td", { class: g === null ? "muted" : g >= 5 ? "up" : g <= -5 ? "down" : "muted", text: g === null ? "—" : g >= 5 ? `▲ ${g} pts` : g <= -5 ? `▼ ${-g} pts` : "level" }),
          el("td", { text: `${s.cur}, best ${s.best}${unit}` }),
          el("td", {}, String(s.total), next ? el("span", { class: "muted", text: ` / ${next}` }) : null));
      });
      return [el("table", { class: "data" }, el("tr", {}, el("th", { text: "Habit" }), el("th", { text: "Last 30d" }), el("th", { text: "Change" }),
        el("th", { text: "Streak, best" }), el("th", { text: "Total / Goal" })), ...rows)];
    }),
    retiredSec(doc).ids.length ? fold("Retired habits", `${retiredSec(doc).ids.length}`, () => retiredSec(doc).ids.map(id => {
      const h = doc.habits.get(id);
      return el("div", { style: "display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid var(--line);font-size:14px" },
        el("span", {}, el("b", { text: h.name }), el("span", { class: "muted", text: `${h.ended ? " · ended " + h.ended : ""} · ${totalDone(doc, id)} done` })),
        !readOnly ? el("button", { type: "button", class: "link", text: "Restore", onclick: () => habitDialog(h, null, true) }) : null);
    })) : null));
  return out;
}

function render() {
  const app = document.getElementById("app"); if (!doc) return;
  const oldGw = app.querySelector(".gridwrap");
  if (oldGw && prevSel === sel) savedScroll = oldGw.scrollLeft; else savedScroll = null;
  starts = new Map();
  const td = today();
  const body = sel.startsWith("y:") ? viewYear(td) : sel === "last5" ? [...scoreBlock(td), ...viewDays(td), ...insights(td)] : viewDays(td);
  app.replaceChildren(topBar(td), ...notices(), ...body,
    el("footer", {},
      el("span", { text: "Click to tick · Right-click to skip or note · Click a date to note the day · Click a habit name to edit · Ctrl+Z undoes" }),
      el("span", { text: `habit-tracker v${VERSION}` })));
  const gw = app.querySelector(".gridwrap");
  if (gw) {
    if (savedScroll !== null) gw.scrollLeft = savedScroll;
    else if (sel === "last5") gw.scrollLeft = gw.scrollWidth;
  }
  prevSel = sel;
  drawToast();
}

/* ---------- dialogs ---------- */
function openDialog(title, fields, buttons) {
  closePop(true);
  const dlg = document.getElementById("dlg"), err = el("div", { class: "err" });
  dlg.replaceChildren(el("h3", { text: title }), ...fields.filter(Boolean), err, el("div", { class: "btns" }, ...buttons(err)));
  if (!dlg.open) dlg.showModal();
  const first = dlg.querySelector("input[type=text]"); if (first) first.focus();
}
function closeDialog() { document.getElementById("dlg").close(); }

function habitDialog(h, sec, restoring) {
  const named = liveSections(doc).filter(s => s.name !== "");
  const cur = h ? h.sched : { kind: "days", days: [0,1,2,3,4,5,6] };
  const name = el("input", { type: "text", value: h ? h.name : "", maxlength: "80", placeholder: "e.g. Read 20 pages" });
  const desc = el("textarea", { rows: "2", maxlength: "400", placeholder: "After breakfast, at my desk" }); desc.value = h ? h.desc.join("\n") : "";
  const homeSec = h && !restoring ? sectionOf(doc, h.id) : (sec || liveSections(doc)[0] || { name: "" });
  const secSel = el("select", {}, el("option", { value: "", text: "No section", selected: homeSec.name === "" ? "selected" : null }),
    ...named.map(s => el("option", { value: s.name, text: s.name, selected: s === homeSec ? "selected" : null })));
  const kind = cur.kind === "count" ? "count" : cur.days.length === 7 ? "all" : "days";
  const radio = (v, label) => el("label", { style: "display:flex;align-items:center;gap:6px;font-size:14px;color:var(--text);margin:4px 0" },
    el("input", { type: "radio", name: "kind", value: v, checked: kind === v ? "checked" : null }), label);
  const dayBoxes = el("div", { class: "days" },
    ...WD.map((w, i) => el("label", {}, el("input", { type: "checkbox", value: String(i), checked: kind === "days" && cur.days.includes(i) ? "checked" : null }), w)));
  const num = el("input", { type: "number", min: "1", max: "31", value: cur.kind === "count" ? String(cur.n) : "5", style: "width:74px" });
  const per = el("select", {}, el("option", { value: "week", text: "a week", selected: cur.per !== "month" ? "selected" : null }),
    el("option", { value: "month", text: "a month", selected: cur.per === "month" ? "selected" : null }));
  const fields = [
    el("div", { class: "fld" }, el("label", { text: "Name" }), name),
    el("div", { class: "fld" }, el("label", { text: "When and where (optional cue, shown next to Today's Next up)" }), desc),
    named.length ? el("div", { class: "fld" }, el("label", { text: "Section" }), secSel) : null,
    el("div", { class: "fld" }, el("label", { text: "Schedule" }),
      radio("all", "Every day"), radio("days", "On these days"), dayBoxes,
      radio("count", "A number of times"), el("div", { style: "margin:4px 0 0 22px;display:flex;gap:8px;align-items:center" }, num, per))];
  openDialog(restoring ? "Restore habit" : h ? "Edit habit" : "New habit", fields, err => {
    const save = () => {
      const nm = clean(name.value);
      if (!nm) { err.textContent = "Enter a name."; return; }
      const k = document.querySelector("#dlg input[name=kind]:checked").value;
      let sc;
      if (k === "all") sc = { kind: "days", days: [0,1,2,3,4,5,6] };
      else if (k === "days") {
        const ds = [...dayBoxes.querySelectorAll("input:checked")].map(i => Number(i.value));
        if (!ds.length) { err.textContent = "Tick at least one day."; return; }
        sc = { kind: "days", days: ds };
      } else {
        const n = Number(num.value), max = per.value === "week" ? 7 : 31;
        if (!Number.isInteger(n) || n < 1 || n > max) { err.textContent = `Enter a whole number from 1 to ${max}.`; return; }
        sc = { kind: "count", n, per: per.value };
      }
      const lines = desc.value.split("\n").map(clean).filter(Boolean);
      const target = named.length ? secSel.value : "", td = today();
      const oldText = h ? h.schedText : null, newText = scheduleText(sc);
      const keepText = h && parseSchedule(oldText) && scheduleText(parseSchedule(oldText)) === newText;
      const finalSchedText = keepText ? oldText : newText;
      if (h && !restoring && nm === h.name && lines.join("\n") === h.desc.join("\n") &&
          finalSchedText === h.schedText && target === (sectionOf(doc, h.id) || { name: "" }).name) {
        closeDialog(); return;
      }
      edit(dd => {
        pastRev++;
        let x = h ? dd.habits.get(h.id) : null;
        if (!x) { x = { id: makeId(dd, nm), ended: null }; dd.habits.set(x.id, x); }
        x.name = nm; x.desc = lines; x.sched = sc; x.schedText = keepText ? oldText : newText;
        const was = sectionOf(dd, x.id);
        let to = dd.sections.find(s => s.name === target);
        if (!to) { to = { name: "", desc: [], ids: [], tail: [] }; dd.sections.unshift(to); }
        if (restoring && x.ended) {        // the time it was retired counts as rest days, not misses
          for (let d = addDays(pdate(x.ended), 1); d < td; d = addDays(d, 1)) setCell(dd, x.id, d, "_");
          x.ended = null;
        }
        if (was !== to) { if (was) was.ids.splice(was.ids.indexOf(x.id), 1); to.ids.push(x.id); }
      }, restoring ? `Restored ${nm}` : h ? `Updated ${nm}` : `Added ${nm}`);
      closeDialog();
    };
    const btns = [el("button", { type: "button", class: "primary", text: restoring ? "Restore" : "Save", onclick: save }),
      el("button", { type: "button", text: "Cancel", onclick: closeDialog }), el("span", { class: "grow" })];
    if (h && !restoring) {
      const move = dir => () => {
        const curSec = sectionOf(doc, h.id), ci = curSec ? curSec.ids.indexOf(h.id) : -1, cj = ci + dir;
        if (!curSec || cj < 0 || cj >= curSec.ids.length) return;
        edit(dd => { const s = sectionOf(dd, h.id), i = s.ids.indexOf(h.id), j = i + dir;
          if (j >= 0 && j < s.ids.length) [s.ids[i], s.ids[j]] = [s.ids[j], s.ids[i]]; });
      };
      btns.push(el("button", { type: "button", text: "↑", title: "Move up", onclick: move(-1) }),
        el("button", { type: "button", text: "↓", title: "Move down", onclick: move(1) }),
        el("button", { type: "button", text: "Retire", title: "Stop tracking from tomorrow. History stays.", onclick: () => {
          edit(dd => { pastRev++; const x = dd.habits.get(h.id), s = sectionOf(dd, h.id); s.ids.splice(s.ids.indexOf(h.id), 1);
            retiredSec(dd).ids.push(h.id); x.ended = ymd(today()); }, `Retired ${h.name}`);
          closeDialog(); } }));
    }
    if (h) btns.push(el("button", { type: "button", class: "danger", text: "Delete", title: "Delete habit and all history", onclick: () => {
      if (!confirm(`Delete "${h.name}" and every tick it ever had?`)) return;
      edit(dd => { pastRev++; const s = sectionOf(dd, h.id); if (s) s.ids.splice(s.ids.indexOf(h.id), 1); dd.habits.delete(h.id);
        for (const mo of dd.months.values()) { mo.rows.delete(h.id); mo.notes = mo.notes.filter(n => n.id !== h.id); } }, `Deleted ${h.name}`);
      closeDialog(); } }));
    return btns;
  });
  name.addEventListener("keydown", e => { if (e.key === "Enter") document.querySelector("#dlg .btns button").click(); });
}

function sectionDialog(s) {
  const name = el("input", { type: "text", value: s ? s.name : "", maxlength: "60", placeholder: "e.g. Morning" });
  const desc = el("input", { type: "text", value: s ? s.desc.join(" ") : "", maxlength: "200", placeholder: "Optional one-line note" });
  openDialog(s ? "Edit section" : "New section", [
    el("div", { class: "fld" }, el("label", { text: "Name" }), name),
    el("div", { class: "fld" }, el("label", { text: "Description (optional, one line)" }), desc)], err => {
    const save = () => {
      const nm = clean(name.value);
      if (!nm) { err.textContent = "Enter a name."; return; }
      if (/^retired$/i.test(nm) || /^\d{4}-\d{2}$/.test(nm)) { err.textContent = "That name is reserved. Pick another."; return; }
      if (doc.sections.some(x => x !== s && x.name.toLowerCase() === nm.toLowerCase())) { err.textContent = "A section with that name already exists."; return; }
      const d = clean(desc.value), old = s ? s.name : null;
      if (s && nm === s.name && d === s.desc.join(" ")) { closeDialog(); return; }
      edit(dd => {
        let x = old ? dd.sections.find(y => y.name === old) : null;
        if (!x) { x = { name: nm, desc: [], ids: [], tail: [] }; dd.sections.splice(dd.sections.findIndex(y => y.name === "Retired"), 0, x); }
        x.name = nm; x.desc = d ? [d] : [];
      }, s ? `Updated section ${nm}` : `Added section ${nm}`);
      closeDialog();
    };
    const btns = [el("button", { type: "button", class: "primary", text: "Save", onclick: save }),
      el("button", { type: "button", text: "Cancel", onclick: closeDialog }), el("span", { class: "grow" })];
    if (s) {
      const move = dir => () => {
        const curLive = doc.sections.filter(y => y.name !== "Retired" && y.name !== "");
        const ci = curLive.findIndex(y => y.name === s.name), cj = ci + dir;
        if (ci < 0 || cj < 0 || cj >= curLive.length) return;
        edit(dd => { const live = dd.sections.filter(y => y.name !== "Retired" && y.name !== "");
          const i = live.findIndex(y => y.name === s.name), j = i + dir; if (j < 0 || j >= live.length) return;
          const a = dd.sections.indexOf(live[i]), b = dd.sections.indexOf(live[j]); [dd.sections[a], dd.sections[b]] = [dd.sections[b], dd.sections[a]]; });
      };
      btns.push(el("button", { type: "button", text: "↑", title: "Move up", onclick: move(-1) }),
        el("button", { type: "button", text: "↓", title: "Move down", onclick: move(1) }),
        el("button", { type: "button", class: "danger", text: "Delete", onclick: () => {
          if (s.ids.length) { err.textContent = "Move or retire its habits first."; return; }
          edit(dd => dd.sections.splice(dd.sections.findIndex(y => y.name === s.name), 1), `Deleted section ${s.name}`); closeDialog(); } }));
    }
    return btns;
  });
}

/* ---------- start & theme ---------- */
function toggleTheme() {
  const t = document.documentElement.dataset.theme === "dark" ? "light" : "dark";
  document.documentElement.dataset.theme = t;
  try { localStorage.setItem("habit-theme", t); } catch (e) {}
  render();
}
try { const t = localStorage.getItem("habit-theme"); if (t === "dark" || t === "light") document.documentElement.dataset.theme = t; } catch (e) {}

document.addEventListener("keydown", e => {
  if (!doc || pop || document.getElementById("dlg").open || /INPUT|TEXTAREA|SELECT/.test(e.target.tagName)) return;
  if ((e.ctrlKey || e.metaKey) && !e.shiftKey && !e.altKey && e.key.toLowerCase() === "z") {
    if (UNDO.length) { e.preventDefault(); doUndo(); }
    return;
  }
  if (e.ctrlKey || e.metaKey || e.altKey) return;
  if (e.key === "t") { sel = "last5"; render(); }
  else if ((e.key === "[" || e.key === "]" || e.key === "ArrowLeft" || e.key === "ArrowRight") && sel !== "last5") {
    const s = e.key === "]" || e.key === "ArrowRight" ? 1 : -1;
    if (sel.startsWith("y:")) sel = `y:${Number(sel.slice(2)) + s}`;
    else { const d = new Date(Number(sel.slice(2, 6)), Number(sel.slice(7, 9)) - 1 + s, 1, 12); sel = `m:${mkey(d)}`; }
    render();
  }
});
window.addEventListener("beforeunload", e => { if (dirty) e.preventDefault(); });
window.addEventListener("focus", check);
document.addEventListener("visibilitychange", () => { if (!document.hidden) check(); });
if (!window.HABIT_TEST) { load(); armMidnight(); }
</script>
</body>
</html>
"""

if __name__ == "__main__":
    main()

````