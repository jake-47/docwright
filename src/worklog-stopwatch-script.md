# Work log: stopwatch script

This is for Debian users only.
The panel buttons need the XFCE desktop.

## Why

Why are you not as good as you'd want to be at something?
Perhaps you think it's a lack of talent or luck.
It's not.
You simply didn't put in the time.
You think you worked eight hours, but you didn't.
There's a part of you that knows that, but you refuse to track time perhaps because it makes it easier for you to lie to yourself or others.
But if you really cared about excellence, you'd face the truth.
You haven't shown up and done the work.

It's really hard to improve what you don't measure.
The `sw` script helps you measure the hours you actually work.
It also measures the hours you lost between them.
But do you really want to know how many hours you wasted?

![The top of the sw report: today's score, what's left, and the last 30 days](attachments/sw-report.png)

Now the script counts time, not attention.
However, no amount of attention makes up for time you never put in.
So, all it asks of you is honesty.
Click start when you start.
When your mind wanders, bring it back or stop the timer.
That's all.
Once it's set up, it's just two clicks: one to start a task, one to stop or switch task.
In pomodoro mode, a chime ends each 25-minute block, a 5-minute break starts on its own, and the task starts again when the break ends.
Everything else is done for you.

![alt text](attachments/sw-panel.png)

If you're an employer and drooling over how you could track your employees' work logs, don't.
The script is mostly useless for you unless you have an honest and transparent employee who cares about excellence.
Per Goodhart's law, when a measure becomes a target, it stops being a good measure.
The moment you or a client reads someone else's log, it tends to become a target.
Employees might start padding it, and the numbers stop meaning anything.

![alt text](attachments/goodharts-law.png)

The work log is sacred and best kept private, between you and God.

## What you get

One file holds everything: `~/Documents/stopwatch.log`.
Your settings sit at the top, and every session and break you log goes below them.
You see it three ways.

- **The panel.** A button for each task, a button for each break, a counter of the time you've lost today, and a `📊` button that opens the report.
- **`sw report`.** The full report, in your browser. The `📊` button opens it too.
- **`sw` in a terminal.** The short version: today, this week, this month and this year, each against the one before and your best.

The panel looks like this:

![alt text](attachments/sw-panel.png)

### The report

`sw report` builds a page and opens it in your browser.
Here is the top of it at 11:00 on a Thursday, with 14 months logged:

![The top of the sw report: today's score, what's left, and the last 30 days](attachments/sw-report.png)

It has six parts:

- **Today.** The hours worked against the target, and a strip of today: work in blue, lost time in red. Beside it: what's left before midnight, how you stand against yesterday and your average day at this hour, when you started, and your streak. ▲ in green means you're ahead; ▼ in red means you're behind.
- **Recent.** Days, weeks, months and years, each against the one before and your recent average, with a bar chart of the last 30 days, 12 weeks and 12 months.
- **Bests.** Your best day, week, month and year, and your longest streak.
- **Where lost time goes.** Late starts, gaps between sessions, stopping early, and days with nothing logged, this week and over the last 30 working days. It names the one that costs you most.
- **Start times.** How often you start on time, how early or how late, and your usual start this week, last week and over the last 30 working days.
- **Details**, folded until you click: each of the last 30 days, each month with its weeks, the hours and weekdays you work best, and each year's calendar and tags. Click a row marked `▸` to open its sessions or weeks.

The columns:

- **Target** is your daily target times the working days in the period.
- **Worked** is the time you logged.
- **Lost** is the time after your day starts that you didn't work, up to the target. "How sw counts" has the rules.
- **% done** and **% lost** are shares of the target. On a finished day they add up to 100%. On today, the rest is time still ahead of you.
- **Focus** is the share of your work done in runs of 25 minutes or more on one task.
- **Best** rows are your records, so you know what to beat.

Point at a column heading or a bar to see what it means.

If a timer runs while the page is built, the top of the page says so, such as `▶ deep running since 09:15; counted up to 10:40`.
Its time so far is in every figure.

The page is light or dark as your system is.
The button at the top switches it, and the page remembers your choice.
The page doesn't update by itself: run `sw report` again for newer figures.

### The terminal report

If you'd rather stay in the terminal, type `sw`.
You get the same figures in one table, without the charts.
Here is `sw` at 11:00 on a Thursday, with 14 months logged:

```
nothing running; streak 26 working days, best 75

                            Target    Worked  % done       Lost  % lost  Focus
──────────────────────────────────────────────────────────────────────────────
Today       Thu Dec 3           8h    0h 23m      5%     1h 37m     20%     0%
Yesterday   Wed Dec 2           8h    3h 05m     39%     4h 55m     61%    81%
Best day    Sat Jul 25          8h    7h 35m     95%     0h 25m      5%    93%

This week   Nov 30 – Dec 6     48h   14h 18m     30%    11h 42m     24%    92%
Last week   Nov 23 – 29        48h   16h 45m     35%    31h 15m     65%    93%
Best week   Apr 6 – 12         48h   25h 30m     53%    22h 30m     47%    92%

December                      216h   10h 13m      5%     7h 47m      4%    91%
November                      200h   71h 45m     36%   128h 15m     64%    90%
Best month  April             208h   95h 50m     46%   112h 10m     54%    92%

2026        best year        2504h  882h 58m     35%  1429h 02m     57%    91%
2025                          648h  237h 40m     37%   410h 20m     63%    92%
──────────────────────────────────────────────────────────────────────────────

Today     7h 37m to go: start now and you're done at 18:37
          1h 21m behind yesterday at this hour
          started 09:39, 39m late; on time 8 of the last 30 working days

Week      33h 42m to go: 11h 14m a working day for 3 days
          6h 38m ahead of last week, 3h 05m behind your best week

December  7h 13m ahead of November, 5h 54m ahead of your best month
```

The columns mean what they mean in the report.
Under the table is what to do next: what's left today and this week, how you stand against yesterday, last week and last month at this same point, and when you started today.

## Install

You do this once in a terminal.
To open one, open the Applications menu and pick Terminal Emulator.
Type or paste each command below, then press Enter.
To paste in the terminal, press Ctrl+Shift+V, not Ctrl+V.
A command that works prints nothing, unless the step says what it prints.

### 1. Install what sw needs

```bash
sudo apt install python3 xfce4-genmon-plugin pulseaudio-utils libnotify-bin sound-theme-freedesktop
```

It asks for your password.
Nothing shows while you type it; that's normal.
Type it and press Enter.
If it then asks `Do you want to continue? [Y/n]`, press Enter.
It ends either by installing them, or with a line like `xfce4-genmon-plugin is already the newest version` for each one you already have.
Both are fine.

<aside> If it says `is not in the sudoers file`, you set a root password when you installed Debian, and your account can't use `sudo`.
Then type `su -`, give the root password, run the same line without `sudo` in front, and type `exit`. </aside>

### 2. Save the script

Save the [script](#the-sw-script) in your Documents folder or wherever you wish, as `sw.py`.
Then make it runnable:

```bash
chmod +x ~/Documents/sw.py
```

<aside> `~` means your home folder, so `~/Documents` is your Documents folder. </aside>

### 3. Give it a name

```bash
mkdir -p ~/.local/bin
ln -s ~/Documents/sw.py ~/.local/bin/sw
```

`~/.local/bin` is the folder for your own commands.
The first line makes it, if it isn't there yet.
The second puts a link named `sw` in it, pointing at the script.
Typing `sw` now runs the script, and saving a new version over the script updates the command.

<aside> If `ln` says `File exists`, an old `sw` is in the way: remove it with `rm ~/.local/bin/sw` and run the `ln` line again. </aside>

### 4. Log out and back in

Then open a new terminal and check:

```bash
sw version
```

It prints `sw, v` and the version number, such as `sw, v73`.

If it prints `bash: sw: command not found` instead, your session doesn't look in `~/.local/bin` yet.
Run this once, then log out and back in:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.xsessionrc
```

### 5. Check the chimes

```bash
sw sound
```

It plays the two chimes, one after the other, and prints:

```
pomodoro end: playing /usr/share/sounds/freedesktop/stereo/message.oga with paplay
break end: playing /usr/share/sounds/freedesktop/stereo/complete.oga with paplay
Heard nothing? Check the volume and mute.
```

The last line always prints; if you heard both chimes, ignore it.
On a PipeWire system it may say `with pw-play` instead; that's fine.
If something is missing, it says what, and prints the `apt` line that installs it.

### 6. Start the log

```bash
sw
```

The first run creates `~/Documents/stopwatch.log` with the default settings, and prints `nothing running` and a table of zeros.
If you're coming from v61 or earlier, it stops instead and tells you to move your old log; see "Coming from an older version".

## Everyday workflow

### Set your tasks

One word per task, in the order you want them on the panel:

```bash
sw today deep email admin
```

It prints the list, numbered by button:

```
1  deep
2  email
3  admin
```

The first time, it also prints a line like:

```
added task buttons 1-3 to the panel; added the short break, counter and report buttons (panel settings backed up to ~/.cache/sw-panel-backup-20261203-091500.xml)
```

The panel disappears for a moment and comes back with the new buttons.
That's normal: `sw` has to stop the panel to add buttons.

The tasks are saved in the `Tasks` line at the top of your log, so they stay until you change them.
For a two-word task, join the words with `-`, such as `deep-work`.
A name with a space stops the command: `task names are one word: use deep-work, not 'deep work'`.

### Start and stop

Click a task's button to start it.
The running task is bold, with `▶`, and counts up today's time for it: `▶ deep 0:50`.
Click it again to stop and log the session.
Clicking another task's button stops and logs the running one.
Only one task runs at a time.

Hover over a button to see when it started and what a click will do.
A click redraws every button at once.

`sw 1` to `sw 9` do what the buttons do, so you can put them on keyboard shortcuts.
`sw stop` stops whatever is running, and prints what it logged and where your day stands:

```
logged deep: 13:25–14:15, 0h 50m
today: 0h 50m of 8h, 7h 10m to go
```

### Pomodoro mode

```bash
sw mode pomo
```

It prints:

```
a task's click now starts a pomodoro loop: 25m of work, a 5m break, and round again until you click
```

Now a task's click starts a loop.
The counter shows `🍅` while pomodoro mode is on, so you know what a click will start.
The button counts down to the break: `▶ deep 18m left`.
At 25 minutes you hear a chime, the 25 minutes are logged, and a 5-minute break starts on its own, on the `☕` button.
When the break ends, you hear the other chime, you get a notification, and the task starts again by itself:

```
⏰ break over
back to deep at 10:30
today 1h 15m of 8h, 6h 45m to go
```

The button now shows `▶ deep 2× 24m left`: your second pomodoro in a row on that task.
Click the task to stop the loop and log the time, or click a break button for a longer rest.

The loop also stops on its own when the machine sleeps, and after 3 hours with no click, so it can't log work you aren't doing.
Then you get a notification such as `deep: no click since 09:00, so the loop stopped here. Click to start again.`

`sw mode watch` goes back to the plain stopwatch.
`sw mode` alone says which is on.
The mode is the `Panel timer` line in your settings.
A task that's running when you switch keeps running the way it started.

### Take a break

Click `☕ 5m` for a short break.
The click stops and logs the running task, then starts the break.
The button turns bold and counts down, such as `☕ 4m left`.
When the break ends, you hear a chime and get a notification:

```
⏰ break over
back to work
today 3h 10m of 8h, 4h 50m to go
```

Your task doesn't start again by itself; click its button when you're back.

- Click the running break to end it early.
- Click another break button to switch to it.
- Click a task's button to end the break and start the task.

A long break and a lunch break are there if you want them.
Turn them on with `Long break: 15m` and `Lunch break: 30m` in your settings, then run `sw refresh` to add their buttons.

A break is logged when it ends.
It never counts as work, and it counts as lost time.
You chose to rest, but you didn't work.

### Watch the counter

The counter sits after the break buttons: `lost 1:37`.
It shows today's lost time.
It's red while lost time grows, which is when nothing runs or you're on a break.
It's grey while you work.
Hover over it to see why:

```
worked today 0h 50m of 8h, 7h 10m to go
lost today 4h 25m
you're working: lost time is held
click to show worked
```

Click the counter to see what you worked today instead: `worked 0:50`.
Click it again to go back to lost time.
It stays as you left it until your next click.
A click changes only what the counter shows, never your log.

To hide the counter, set `Counter: off` in your settings, then run `sw refresh`.

### Check your day

Click `📊` on the panel, or run:

```bash
sw report
```

It prints `report opened: ~/.cache/sw/report.html` and opens it in your browser.
Run it again to see newer figures; the page doesn't update by itself.

For the terminal report:

```bash
sw
```

It prints the table from "The terminal report".

### Fix a timer you forgot

If you stopped working at 14:30 but forgot to stop the timer:

```bash
sw stop 14:30
```

It logs the session as ending at 14:30.
`1430` and `2:30pm` work too.
A time without am or pm is 24-hour, so `2:30` means 02:30.

A timer that runs for 3 hours gets one notification:

```
deep has run 3h 00m, since 09:00. Still working? If not: sw stop HH:MM, with the time you stopped
```

Its button shows `⚠` instead of `▶`.
Change the 3 hours with the `Remind after` setting.

## How sw counts

**One timer.**
Panel, keyboard shortcut or terminal, it's the same timer.
Starting a task stops and logs the one before, so no minute counts twice.
There's no pause: stopping logs the session, and starting again begins a new one.

**Lost time starts when your day starts.**
Your day starts at `Day starts`, 09:00 by default.
After that, every minute you aren't working is lost: a late start, every gap between sessions, and the time after your last session.
Breaks count as lost.
Before your day starts the time is yours, and on a day off all of it is.

**Lost time stops at the target.**
Your day holds 8 hours, your target.
Every minute after 09:00 is either worked or lost.
When the two add up to 8 hours, the day is full and lost time stops growing.
Work after that wins lost time back, a minute for a minute, at any hour until midnight.

```
07:00–09:00  work 2h    worked 2h   lost 0h   before Day starts: nothing lost
09:00–15:00  away       worked 2h   lost 6h   the day is full: 2 + 6 = 8
15:00–18:00  away       worked 2h   lost 6h   lost time has stopped
18:00–21:00  work 3h    worked 5h   lost 3h   each minute worked takes one off lost
```

So a finished working day loses exactly what it fell short of the target.
A working day with nothing logged loses its full target.

**Long days make up for short ones.**
In a week, a month or a year, lost time is capped at the target so far minus what you worked.
A 12-hour Monday makes up for a 4-hour Tuesday.

**Midnight splits a session.**
A session from 23:00 to 01:00 gives an hour to each day.

**Flows and focus.**
Sessions on one task with no more than a short break between them are one flow.
Focus is the share of your work done in flows of 25 minutes or more.
A day of ten-minute crumbs can add up to six hours and still be 0% focused.

**On time and late.**
Your first session after `Day starts` is a late start, by that much.
A first session at or before it is on time.

**The streak.**
The streak counts working days in a row with any work.
Today joins it once it has some.
A working day with nothing logged breaks it.

**Under a minute isn't logged.**
That's a mis-click.
`sw stop` says `deep ran under a minute; not logged`.

**Sleep ends the session there.**
Close the lid and the machine sleeps.
`sw` logs the session up to the moment it fell asleep.
A stopwatch starts again when the machine wakes, and you get a notification:

```
deep: logged 12:00–12:30 (0h 30m) before the sleep; timing again from 14:00
```

A pomodoro loop stops at a sleep instead.
The time asleep is lost time.
If you were working away from the screen meanwhile, run `sw add 90m deep`: it fills that gap.
A break ends when the machine sleeps, with no chime.

**Time away with the machine awake counts.**
`sw` can't see the lunch you walked off to.
Stop the timer when you stop, or click a break.

**A crash or a restart.**
Everything logged is safe on disk.
Closing the terminal or logging out leaves the timer running; `sw` and `sw stop` reach it from any terminal.
While a timer runs, `sw` notes once a minute that the machine is up.
If the machine shuts down while a timer runs, the next `sw` logs it up to that last note, and tells you:

```
deep was running at shutdown; logged up to 11:42, when the machine was last seen up: 2026-12-03 09:00–11:42 2h 42m deep. Stopped earlier? Fix it with sw edit
```

## More commands

### Change your tasks

```bash
sw today add theology
sw today remove admin
sw today rename theolgy theology
```

`add` puts the task on the next button.
`remove` takes it off; the tasks after it move up one button.
`rename` renames the button, today's sessions under the old name, and the running timer if it's that task, so a typo fix keeps today's time.
Earlier days keep the old name.
Each prints the new list; `rename` first prints what it renamed, such as `renamed theolgy to theology: 1 session today and the running timer`.

A typo stops the command and changes nothing, such as `admn isn't a task`.
Up to 9 tasks.
A spare button goes blank; `sw` never removes a button.
`sw today` alone prints the list; `sw today -c` empties it.

### Fix the buttons

```bash
sw refresh
```

It makes the panel match your tasks, the breaks, the counter and the `📊` button: it adds a missing button, and renumbers any that show the wrong task.
The panel disappears for a moment while it does, as with `sw today`.
It prints what it did, such as `added the report button`.
When nothing needs fixing, it prints `the panel buttons already match` and leaves the panel alone.

### Time in a terminal

```bash
sw deep work
```

It starts a stopwatch tagged `deep-work` and prints `⏱  started 10:02. Enter stops and logs; Ctrl+C cancels.`
Then it shows the clock and all your work today, this session included: `⏱  elapsed: 12:04, today 3h 15m`.
Enter stops and logs it; Ctrl+C throws it away.
If the task was already running, from the panel say, Ctrl+C only closes the view.
Closing the window leaves it running.

```bash
sw pomo deep work
```

It starts a pomodoro loop tagged `deep-work`, as a click does in pomodoro mode, and shows `🍅  deep-work, pomodoro 1: break in 18:20, flow 06:40, today 3h 15m`.
It follows the loop through each break.
Enter stops and logs it; Ctrl+C throws the current pomodoro away.

```bash
sw break 10
```

It stops and logs the running task, then prints `☕ 10m break until 10:12. Enter ends it.` and counts down.
`sw break` alone uses the `Pomodoro break` length.
The break shows on the break button of the same length, or on the short one if none matches.

### Keyboard shortcuts

Add these in Settings > Keyboard > Application Shortcuts, with the full path, such as `/home/you/.local/bin/sw 1`:

| Command | Does |
| --- | --- |
| `sw 1` to `sw 9` | Start or stop task 1 to 9, as its button does |
| `sw stop` | Stop whatever is running |
| `sw breakbutton short` | Start or end the short break; also `long` and `lunch` |
| `sw mode pomo` | Switch to pomodoro mode; `sw mode watch` switches back |
| `sw report` | Open the report, as the `📊` button does |
| `sw flip` | Switch the counter between lost and worked, as a click on it does |

### Log time you didn't time

```bash
sw add 30m email
```

`sw` fits the time into today's lost time, latest first, so it never overlaps a session or a break.
It prints where each piece went, and your day:

```
added email: 12:55–13:25, 0h 30m
today: 1h 20m of 8h, 6h 40m to go
```

Write lengths as `90m`, `1h`, `1h30m`, `5400s`, or plain minutes such as `45`, up to 24 hours.

For an earlier day, put the day first:

```bash
sw add yesterday 1h30m email
```

It fills that day's lost time the same way, latest first, back from midnight:

```
added email: 2026-12-02 22:30–00:00, 1h 30m
2026-12-02: 4h 30m of 8h, 3h 30m short
```

Give the day as `yesterday` or a date such as `2026-12-01`.
A day still to come is refused.
To put the time at a set hour instead, add the line yourself with `sw edit`.

### Edit the log

```bash
sw edit
```

It opens your log in your editor: the one in `$VISUAL` or `$EDITOR`, else your system's default, such as `nano`.
Save and close, and it prints `saved`, or `no changes`.
A session logged while you edit, by a pomodoro say, is kept.

`sw` checks every line before it saves.
If a line isn't a session or a setting it can read, it saves nothing and keeps your edit in a copy:

```
not saved: line 22: '2026-12-02 09:00 1h 30m deep' isn't a log row (date, end time, length, tag) or a setting. Your edit is kept in ~/Documents/.stopwatch.edit.x1y2z3
```

Here the length has a space in it.
Run `sw edit` again and fix the line it names.

### A status bar

```bash
sw line
```

It prints one line for Waybar, Polybar, i3blocks or tmux, such as `deep 0:50 · lost 4:25`.
It shows lost or worked time as the counter does, so a click on the counter changes it too.
`sw line --json` prints the same for Waybar, with a class: `running`, `break` or `idle`.

### Short flags

| Flag | Same as |
| --- | --- |
| `-s` | `status`, the same as plain `sw` |
| `-p` | `pomo` |
| `-b` | `break` |
| `-a` | `add` |
| `-e` | `edit` |
| `-r` | `report` |
| `-m` | `mode` |
| `-t` | `today` |
| `-ta` | `today add` |
| `-tr` | `today remove` |
| `-trn` | `today rename` |
| `-tc` | `today -c` |

So `sw -p deep work` runs a pomodoro loop, and `sw -r` opens the report.

## Settings and files

### Change the settings

The settings sit at the top of `~/Documents/stopwatch.log`.
Open it with `sw edit`.
A new log starts with these:

```
Tasks:
Panel timer:           stopwatch
Day starts:            09:00
Daily target:          8h
Days off:              Sat Sun
Remind after:          3h
Pomodoro work:         25m
Pomodoro break:        5m
Long break:            off
Lunch break:           off
Counter:               on
Pomodoro sound:        /usr/share/sounds/freedesktop/stereo/message.oga
Break sound:           /usr/share/sounds/freedesktop/stereo/complete.oga
```

- `Tasks`: your task buttons, in order. `sw today` writes this line.
- `Panel timer`: `stopwatch` or `pomodoro`, what a task's click starts. `sw mode` writes this line.
- `Day starts`: when lost time starts counting. Write `09:00`, `0900`, `9am` or `2:30pm`. `off` counts only the gaps between sessions.
- `Daily target`: whole hours, 1 to 24.
- `Days off`: day names, such as `Sun` or `Sat Sun`, or `none`. A day off has no target and no lost time, and work on it still counts.
- `Remind after`: the reminder for a long timer, and the limit for a pomodoro loop with no click. `0h` turns it off.
- `Pomodoro work`: the length of a pomodoro, and the line between focused work and short runs.
- `Pomodoro break`: the `☕` button, `sw break` with no length, the loop's break, and the longest gap inside a flow.
- `Long break` and `Lunch break`: minutes, such as `15m`, or `off`. On adds the button.
- `Counter`: `on` or `off`, for the panel counter and `sw line`. It starts on lost time; a click on the counter switches it to worked and back.
- `Pomodoro sound` and `Break sound`: the chimes.

Delete a line to use its default.
A `#` starts a note; `sw` ignores the rest of that line.
A line `sw` can't read stops every command with a message naming it, such as `~/Documents/stopwatch.log line 9: Daily target needs whole hours, 1 to 24, such as 8h`.
After you turn a break or the counter on or off, run `sw refresh`.

### Fix, rename or remove sessions

Every session and break is a line below the settings, newest at the top:

```
2026-12-03	11:00	2700	theology
2026-12-03	10:10	600	break
2026-12-03	10:00	3600	deep
```

The date, the time it ended, its length in seconds, and its tag.
3600 seconds is one hour, so the `deep` session ran 09:00–10:00.
The `break` line is a 10-minute break that ended at 10:10.

- To shorten a session to 45 minutes, change `3600` to `45m`. `sw` saves it as `2700`.
- To remove it, delete the line.
- To rename it, change the tag.
- To mark lost time as a break you forgot to click, add a line with the tag `break`.

A length can be `45m`, `1h30m` or `90s`, with no space.
A plain number is seconds, as the log keeps it.

Open the log with `sw edit`, make the change, save and close.
A line you add anywhere moves to its place.

The tag `break` is kept for breaks.
A command given it as a task, such as `sw toggle break`, stops with `break is kept for breaks; pick another tag`.

To rename a tag on every day at once:

```bash
sed -i 's/\ttheolgy$/\ttheology/' ~/Documents/stopwatch.log
```

It changes only tags that are exactly `theolgy`.
Also run `sw today rename theolgy theology` if it's one of your tasks.

### Back up

Back up one file: `~/Documents/stopwatch.log`.
It holds your settings and every session and break you ever logged.
Everything else `sw` makes again, or doesn't need.

### Update sw

Open the script, `~/Documents/sw.py`, replace everything in it with the new version, and save.
You can do this with a timer running.
`sw version` then prints the new version number.
Then run `sw refresh`: a new version can bring a new button.

Coming from v72 or earlier, change one line first.
The `Counter` line used to say `lost`, `worked` or `both`.
Now it says `on` or `off`.
Until you change it, every command stops with `~/Documents/stopwatch.log line 15: Counter needs on or off`, and `sw edit` can't open the log.
So open `~/Documents/stopwatch.log` in any text editor, change the line to `Counter: on`, and save.

### Coming from an older version

Before v62, your log had another name, and older versions kept your settings in a separate work log, `wlog.md`.
Now one file holds both.
Do this once:

1. Stop any timer with `sw stop`.
2. Save the new script, as in "Update sw".
3. Run `sw`. It stops and prints the line that moves your log, such as `rename your log first: mv ~/Documents/.stopwatch_log ~/Documents/stopwatch.log`. Run that `mv` line. It prints nothing.
4. Run `sw edit`. If your log has no settings at the top, paste the ones from "Change the settings" above the first log line. Then set your own values: the old `Working days per week: 5` is now `Days off: Sat Sun`.
5. Set your tasks again with `sw today`, such as `sw today deep email admin`. The old `~/.stopwatch_tasks` isn't read any more.
6. Run `sw refresh`. It sets up your buttons for the new version and adds the counter and the `📊` button.
7. Copy any notes you kept in `wlog.md` to the top of your log, each line starting with `#`. Then delete `~/Documents/wlog.md` and `~/.stopwatch_tasks`.

Your old log lines don't change: the format is the same.

### The files sw uses

- `~/Documents/stopwatch.log`: your settings and your log.
- `~/.stopwatch_running`: the running timer, if any.
- `~/.stopwatch_break`: the running break, if any.
- `~/.stopwatch_reminded`: the last timer you were reminded about.
- `~/.cache/sw/report.html`: the last report `sw report` built.
- `~/.cache/sw/counter-view`: `lost` or `worked`, whichever your last click on the counter chose.
- `~/.cache/sw/py`: a compiled copy of the script, so the panel buttons start fast.
- `~/.cache/sw-panel-backup-*.xml`: the panel settings from before each change `sw today` or `sw refresh` made; the newest 5 are kept.

The log and timer files are readable by you only.

## Fix a problem

| What you see | Meaning and fix |
| --- | --- |
| `bash: sw: command not found` | See step 4 of "Install". |
| `rename your log first: mv …` | Your log is from v61 or earlier. See "Coming from an older version". |
| `… line 9: Daily target needs …` | That settings line can't be read. Fix it with any text editor; every command stops until you do. |
| `… line 7: Day starts is set twice …` | Delete one of the two lines it names. |
| `… line 15: Counter needs on or off` | Your log is from v72 or earlier. Change that line to `Counter: on` in any text editor. |
| `not saved: line 22: '…' isn't a log row …` | A line you typed in `sw edit` isn't a session or a setting. Nothing was saved. Run `sw edit` again and fix that line. |
| A button shows `(genmon)` | A Generic Monitor with no command. Run `sw refresh`; it takes it over. |
| A running button shows `⚠` | It has run longer than `Remind after`. If you stopped earlier, run `sw stop 14:30` with the time you stopped. |
| A stopped button shows `⚠` | Hover over it for the reason, usually a settings line `sw` can't read. |
| A button is blank | Its slot has no task. Add one with `sw today add`. |
| A break button, the counter or the `📊` button is missing | Run `sw refresh`; it adds it. |
| The counter shows worked, not lost | You clicked it. Click it again. |
| A button shows another task's name or time | Run `sw refresh`; it renumbers the buttons. |
| The panel is gone after `sw today` or `sw refresh` | Start it with `xfce4-panel &`, then run `sw refresh`. |
| `panel buttons unchanged: the panel buttons need the Generic Monitor plugin …` | Do step 1 of "Install", then run `sw refresh`. |
| No chime, or no notification | Do step 1 of "Install", then run `sw sound`. |
| `the long break is off; turn it on with sw edit` | Set `Long break: 15m` in your settings, then run `sw refresh`. |
| The pomodoro loop stopped | A sleep, a click, or 3 hours with no click stops it. Click the task to start again. |
| `… asleep left out; sw add … puts it back` after `sw stop` | Nothing watched the session while the machine slept, so the sleep is left out instead of ending it. The time is right; run the `sw add` if you worked meanwhile. |
| `report written to ~/.cache/sw/report.html; open it in a browser` | `sw` found no browser to open it with. Open that file yourself. |
| `3x isn't a length; use 90m, 1h30m or 5400s` | Write the length as it says. To add a task to the panel, use `sw today add`. |
| `2026-12-09 hasn't come yet` | `sw add` takes today or an earlier day. |
| `no task 7; sw today lists them` | You have fewer than 7 tasks. |
| `break is kept for breaks; pick another tag` | `break` is the breaks' tag. Name the task something else. |
| Two timers seem to run at once | An old copy of `sw` is running in a terminal. Close it, and use the link. |

## The 'sw' script

````python3
#!/usr/bin/python3 -S
# sw, v73
#
# Stopwatch, pomodoro, and work log, with optional XFCE panel buttons.
# Python 3, standard library only. `sw help` lists the commands.
#
# Invariants worth knowing before changing anything:
#   - Only change_timer, discard, resolve_stale, the break changes, the sleep
#     cut, the pomodoro loop's turns, cmd_add, cmd_edit, cmd_mode and the
#     task rename change the work log, the timer or the break, and only inside
#     run_change, under one lock, with signals held.
#   - The work log is written newest first, whole, every time (write_raw).
#   - Every figure sums each row's minutes rounded once (round_mins), so the
#     terminal, the buttons and the report always agree.
#   - Rows tagged `break` are breaks: they never count as work. Lost time is
#     idle time after `Day starts`, breaks included (lost_gaps), up to what's
#     left of the day's target (lost_stretches). Every figure counts a session
#     that ran past midnight on each side of it (split_at_midnight).
#   - A running session's time is its awake time (Running.awake): every view of
#     it, and the row it is logged as, leave out the time the machine slept.
#     With its tender running, a sleep ends the session's row instead, and a
#     stopwatch goes on as a new session from the wake; a pomodoro stops.
#   - A pomodoro is a session that ends itself after `Pomodoro work` minutes
#     of awake time: its tender logs it and starts a short break that
#     remembers the task, and the break's tender starts the task again when
#     the break ends. That is the loop. Any click, a sleep, a shutdown, or a
#     pomodoro ending after the loop ran `Remind after` with no click ends it.
#   - Sessions on one task with gaps no longer than `Pomodoro break` between
#     them are one flow (flows). The work log keeps a row per session and per
#     break; only the reports join them, for the longest, best and focused
#     figures. Breaks still never count as work.
#   - One file holds everything: the settings at the top of the work log
#     (CONFIG_KEYS), then its rows; sw writes only the Tasks and Panel timer
#     settings. Reports are built when asked for, never on
#     a change: sw status in the terminal, sw report as an HTML page.

# Everything is in one file: the settings at its top, then the log, a row a
# session or break, newest first. `sw edit` opens it. Nothing here needs changing.
WORKLOG = "~/Documents/mv/stopwatch.log"

SOUND_INSTALL = "sudo apt install pulseaudio-utils sound-theme-freedesktop"
PANEL_TICK_SECS = 600  # task and break buttons redraw on their own this often; any change redraws them at once
LOST_TICK_SECS = 60    # the lost counter redraws this often

import datetime
import fcntl
import importlib
import io
import os
import re
import select
import signal
import sys
import termios
import time


class _Lazy:
    """A module imported on first use. Each panel button runs sw every tick,
    and most runs never need these, so they don't pay for them."""

    def __init__(self, name):
        self._name, self._mod = name, None

    def __getattr__(self, attr):
        if self._mod is None:
            self._mod = importlib.import_module(self._name)
        return getattr(self._mod, attr)


locale, shlex, shutil, subprocess, tempfile = (_Lazy(m) for m in
                                               ("locale", "shlex", "shutil", "subprocess", "tempfile"))


def _esc(text):
    """Text made safe for Pango markup and notifications."""
    return text.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")


def _quote(word):
    """WORD quoted for a shell command line, as shlex.quote does."""
    if word and re.fullmatch(r"[A-Za-z0-9_@%+=:,./-]+", word):
        return word
    return "'" + word.replace("'", "'\\''") + "'"

# Marks the running task's button. A stopped task's button has no mark.
PANEL_RUNNING_MARK = "▶"

# Gaps between sessions this short are rounding (each session's start is worked
# back from its rounded length), not time away, so the work log leaves them out.
MIN_GAP_MINS = 2

# Panel slots: `sw panel 1` to `sw panel 9`.
MAX_SLOTS = 9

# The tag of a logged break. It never counts as work, so no session can take it.
BREAK_TAG = "break"

# The report lists each of the last this many days, and the day's average and
# the start times cover this many working days before today.
RECENT_DAYS = 30

# Below this many days worked, an hour's average swings on one odd day.
STEADY_DAYS = 10

# The report's hours of the day and days of the week look back this many days.
WINDOW_DAYS = 90

# The tender looks this often, so a sleep is placed to within these seconds.
TEND_STEP_SECS = 5
# A jump in the sleep clock this big between two looks is a sleep.
SLEEP_SECS = 10
# How often the tender marks its timer's file, the last time the machine was
# seen up, for a timer found after a shutdown.
SEEN_SECS = 60


class Config:
    """The settings, as read from the top of the work log; these are the defaults."""
    tasks = ()                 # the task buttons, in order
    panel_timer = "stopwatch"  # what a task's click starts: stopwatch or pomodoro
    day_start = 9 * 60         # minutes from midnight lost time counts from on a working day; None is off
    daily_target = 8           # hours a working day aims for
    days_off = frozenset((5, 6))  # weekdays with no target and no lost time, Monday as 0
    remind_hours = 3           # a timer, or a pomodoro loop with no click, running this long; 0 is off
    work_mins = 25
    break_mins = 5             # the short break: its button, sw break, the loop's break, a flow's longest gap
    long_break_mins = None     # the long break button; None is off
    lunch_mins = None          # the lunch break button; None is off
    counter = "on"             # the panel counter and sw line: on or off; a click picks lost or worked
    sound_pomodoro = "/usr/share/sounds/freedesktop/stereo/message.oga"
    sound_break = "/usr/share/sounds/freedesktop/stereo/complete.oga"


CFG = Config()

# Set by _init_paths().
RAW_LOG = STATE_FILE = REMIND_FILE = BREAK_FILE = VIEW_FILE = LOCK_DIR = LOCK_FILE = CACHE_DIR = ""
LOCK_DIR_IS_FALLBACK = False

# Short flags: each stands for the words after it.
FLAGS = {
    "-e": ["edit"], "-r": ["report"],
    "-p": ["pomo"], "-b": ["break"], "-s": ["status"], "-a": ["add"], "-m": ["mode"],
    "-t": ["today"], "-ta": ["today", "add"], "-tr": ["today", "remove"],
    "-trn": ["today", "rename"], "-tc": ["today", "-c"],
}

HELP_TEXT = r"""sw: stopwatch, pomodoro and work log, with XFCE panel buttons

Every day
  sw                    what's running; today, this week, month and year
                        against the last and your best; what's left to do
  sw deep               start a stopwatch on the task deep; Enter stops and
                        logs it, Ctrl+C cancels it. Closing the window keeps
                        it running. Tags join words with -: sw deep work
  sw pomo deep          pomodoro loop: 25m of work, a chime, a 5m break, then
                        deep again on its own, until you stop it
  sw 1 ... sw 9         start or stop task 1 to 9, as its button does
  sw stop [TIME]        stop and log what's running; with a time, as ending
                        then, for a timer you forgot: sw stop 14:30, 1430
                        or 2:30pm (a time without am or pm is 24-hour)
  sw break [MIN]        stop and log what's running, then a break (5m)
  sw report             build a full report and open it in the browser
  sw line [--json]      one line for a status bar such as Waybar or tmux

Tasks and settings
  sw today deep email   set the tasks: one panel button each, in order
  sw today add|remove|rename ...
                        change the list; rename also renames today's sessions
  sw mode pomo|watch    a task's click starts a pomodoro loop, or a stopwatch
  sw refresh            make the panel's buttons match the tasks again

Fixing the log
  sw add 1h30m deep     log time you didn't time; it fills today's lost time,
                        the latest first
  sw add yesterday 1h30m deep
                        the same for an earlier day, up to its midnight;
                        the day is yesterday or a date such as 2026-12-03
  sw edit               open the work log, settings and rows, in your editor;
                        a row logged while you edit is kept. Type a row's
                        length as 1h30m, 90m or 90s if you like: sw saves
                        it in seconds
  sw sound              play both chimes, to check you can hear them

How sw counts
  One timer runs at a time: starting a task stops and logs the one before.
  Lost time is idle time after Day starts, breaks included: a late start,
  every gap, and the time after your last session, up to now today and to
  midnight on a past day. It counts only up to what's left of the day's
  target, so worked plus lost never passes the target; once they reach it
  the rest of the day is yours, and work after that wins lost time back.
  Before Day starts the time is yours, and on a day off all of it is. A
  working day with nothing logged loses its full target, or less when Day
  starts too late to fit it before midnight. % done and % lost are shares
  of the target. A first session after Day starts is a late start. The
  streak counts working days in a row with any work; today joins it once it
  has some. A session that runs past midnight counts on each side of it.
  Sessions on one task with no more than a short break between them are one
  flow; the best flow and focus (time in flows of 25m or more) come from
  flows. Sleep isn't counted: a sleep ends the session there, a stopwatch
  starts again at the wake, and a pomodoro loop stops. A loop also stops on
  its own after 3h with no click, and a stopwatch running 3h gets a
  reminder.

Panel (XFCE)
  After the task buttons come the break buttons (short; long and lunch when
  on in the settings), the counter and the report button (📊, which opens
  sw report). The counter shows today's lost time, red while it grows and
  grey while you work. A click shows today's worked time instead, until the
  next click; sw line shows the same. Counter: off hides it. 🍅 on the
  counter means a task's click starts a pomodoro loop. sw and sw report
  always show both. After an upgrade that adds a button, run sw refresh
  once.
  Needs: sudo apt install xfce4-genmon-plugin

Short flags
  -s status  -p pomo  -b break  -a add  -e edit  -r report
  -m mode  -t today  -ta today add  -tr today remove  -trn today rename

Files
  ~/Documents/stopwatch.log
                        the one file to back up. Settings at the top (tasks,
                        day start, target, days off, breaks, sounds),
                        then the log: date, end time, seconds, tag; one
                        session or break a line, newest first
  The chimes need paplay or PipeWire's pw-play:
  """ + SOUND_INSTALL + "\n"

# ---- output ----


def _write(stream, text):
    """Write TEXT to STREAM and flush, ignoring a terminal that has gone away."""
    # Best effort: after a logout the terminal is gone, and a session being
    # committed meanwhile must still reach the log. RuntimeError is Ctrl+C
    # landing mid-write: its handler's own write then can't get the stream,
    # and the handler must still go on to cancel the session.
    if stream is None:
        return
    try:
        stream.write(text)
        stream.flush()
    except (OSError, ValueError, RuntimeError):
        pass


def say(msg=""):
    _write(sys.stdout, msg + "\n")


# A list while sw runs from a panel click, a keyboard shortcut or the tender,
# which have no terminal to print to: warnings collect here and show as one
# desktop notification on exit.
NOTICES = None


def warn(msg):
    _write(sys.stderr, msg + "\n")
    if NOTICES is not None:
        NOTICES.append(msg)


def notify(body):
    if shutil.which("notify-send"):
        _run_quietly(["notify-send", "sw", _esc(body)])


def die(msg):
    warn(msg)
    sys.exit(1)


# ---- formatting ----


# Whole minutes, half a minute rounding up. Applied once to each row when the
# log is read, and every figure sums the results, so a day's sessions add up
# to its total and every view agrees.
def round_mins(secs):
    return (secs + 30) // 60


# The reports' one duration format. Zero-padded minutes keep columns aligned,
# and the h/m units keep a duration from reading as a clock time.
def fmt_mins(m):
    return "%dh %02dm" % (m // 60, m % 60)


# Clock for the live timer line: MM:SS under an hour, H:MM:SS at or above one.
def fmt_clock(s):
    m, sec = divmod(s, 60)
    if m >= 60:
        return "%d:%02d:%02d" % (m // 60, m % 60, sec)
    return "%02d:%02d" % (m, sec)


def _share(part, total):
    """PART as a whole-number percent of TOTAL, 0 when TOTAL is."""
    return (200 * part + total) // (2 * total) if total else 0


def _at(epoch):
    return time.strftime("%H:%M", time.localtime(epoch))


# ---- argument parsing ----

_DUR_HM = re.compile(r"([0-9]+)h([0-9]+)m?")
_DUR_ONE = re.compile(r"([0-9]+)([hms])")
_DIGITS = re.compile(r"[0-9]+")


def parse_duration(d):
    """Seconds for 90m, 1h, 1h30m, 5400s or plain minutes; None if D is none of those or is zero."""
    m = _DUR_HM.fullmatch(d)
    if m:
        total = int(m.group(1)) * 3600 + int(m.group(2)) * 60
    else:
        m = _DUR_ONE.fullmatch(d)
        if m:
            total = int(m.group(1)) * {"h": 3600, "m": 60, "s": 1}[m.group(2)]
        elif _DIGITS.fullmatch(d):
            total = int(d) * 60
        else:
            return None
    return total if total > 0 else None


# Joins the words with `-` (runs of whitespace and dashes collapse to one) and
# returns `-`, the in-band "no tag" marker, when nothing is left. A leading `--`
# is consumed; any other word starting with `-` is fatal, so a mistyped flag
# dies loudly instead of being committed to the log as tag text.
def args_to_tag(args):
    """The tag for words ARGS: joined with -, `-` when empty; dies on a word
    that looks like a flag, and on the break tag, which only breaks carry."""
    if args and args[0] == "--":
        args = args[1:]
    for a in args:
        if a.startswith("-"):
            die("unknown flag: %s; tags can't start with -. See sw help" % a)
        if "<" in a or ">" in a:
            # The panel finds a button's click command by plain text search,
            # so a tag holding </txtclick> would cut it short.
            die("tags can't contain < or >: %s" % a)
    tag = "-"
    if args:
        t = re.sub(r"[ \t\n\v\f\r]", "-", " ".join(args))
        t = re.sub(r"-{2,}", "-", t)
        if t.startswith("-"):
            t = t[1:]
        if t.endswith("-"):
            t = t[:-1]
        tag = t or "-"
    if tag == BREAK_TAG:
        die("%s is kept for breaks; pick another tag" % BREAK_TAG)
    return tag


# ---- config ----
#
# One file of `Key: value` lines; `#` starts a comment. sw today and sw mode
# rewrite their own lines and leave the rest as it is. A line sw can't read
# stops sw and names the line, rather than quietly using a default.


def _read_bytes(path):
    with open(path, "rb") as f:
        return f.read()


def _lines(text):
    if not text:
        return []
    lines = text.split("\n")
    if text.endswith("\n"):
        lines.pop()
    return lines


OFF = "off"
_CLOCK_RE = re.compile(r"([0-9]{1,2})(?::?([0-9]{2}))?[ \t]*([ap]m)?", re.I)


def parse_clock(text):
    """Minutes from midnight for a time written 14:30, 1430, 9:30, 930, 9,
    9am or 2:30pm; None for anything else. Without am or pm it's the 24-hour
    clock, so 2:30 is 02:30."""
    m = _CLOCK_RE.fullmatch(text.strip())
    if not m:
        return None
    h, mins, half = int(m.group(1)), int(m.group(2) or 0), (m.group(3) or "").lower()
    if half:
        if not 1 <= h <= 12:
            return None
        h = h % 12 + (12 if half == "pm" else 0)
    if h > 23 or mins > 59:
        return None
    return h * 60 + mins

DAY_NAMES = ("mon", "tue", "wed", "thu", "fri", "sat", "sun")


def working(day):
    """Whether DAY is a working day: not one of the `Days off`."""
    return day.weekday() not in CFG.days_off

# Each setting: its key, its attribute on CFG, how to read it, and what it
# needs, for the message when it can't be read. A number setting's reading is
# (unit, lowest, highest or None, whether `off` is allowed).
CONFIG_KEYS = (
    ("Tasks", "tasks", "words", "task names, one word each, such as: deep email"),
    ("Panel timer", "panel_timer", "timer", "stopwatch or pomodoro"),
    ("Day starts", "day_start", "clock", "a time such as 09:00, 0900 or 9am, or off"),
    ("Daily target", "daily_target", ("h", 1, 24, False), "whole hours, 1 to 24, such as 8h"),
    ("Days off", "days_off", "days", "day names, such as Sat Sun, or none"),
    ("Remind after", "remind_hours", ("h", 0, 24, False), "whole hours, 0 to 24, such as 3h; 0h is off"),
    ("Pomodoro work", "work_mins", ("m", 1, None, False), "whole minutes, such as 25m"),
    ("Pomodoro break", "break_mins", ("m", 1, None, False), "whole minutes, such as 5m"),
    ("Long break", "long_break_mins", ("m", 1, None, True), "whole minutes, such as 15m, or off"),
    ("Lunch break", "lunch_mins", ("m", 1, None, True), "whole minutes, such as 30m, or off"),
    ("Counter", "counter", "counter", "on or off"),
    ("Pomodoro sound", "sound_pomodoro", "path", "a sound file's path"),
    ("Break sound", "sound_break", "path", "a sound file's path"),
)


def _read_value(how, v):
    """V read as HOW says, as (value,); None when it can't be."""
    if how == "words":
        return (tuple(v.split()),)
    if how == "timer":
        return (v,) if v in ("stopwatch", "pomodoro") else None
    if how == "days":
        if v.lower() == "none":
            return (frozenset(),)
        names = [w[:3].lower() for w in v.replace(",", " ").split()]
        if not names or any(n not in DAY_NAMES for n in names):
            return None
        return (frozenset(DAY_NAMES.index(n) for n in names),)
    if how == "path":
        return (v,) if v else None
    if how == "clock":
        if v == OFF:
            return (None,)
        m = parse_clock(v)
        return None if m is None else (m,)
    if how == "counter":
        return (v,) if v in ("on", "off") else None
    unit, low, high, can_off = how
    if v == OFF and can_off:
        return (None,)
    m = re.fullmatch(r"([0-9]+)" + (unit + "?" if unit else ""), v)
    if not m or int(m.group(1)) < low or (high is not None and int(m.group(1)) > high):
        return None
    return (int(m.group(1)),)


def _show_value(attr):
    """CFG's ATTR as the work log's settings write it."""
    v = getattr(CFG, attr)
    how = next(k[2] for k in CONFIG_KEYS if k[1] == attr)
    if how == "words":
        return " ".join(v)
    if how == "days":
        return " ".join(DAY_NAMES[d].title() for d in sorted(v)) or "none"
    if v is None:
        return OFF
    if how == "clock":
        return "%02d:%02d" % divmod(v, 60)
    if isinstance(how, tuple):
        return "%d%s" % (v, how[0])
    return v


def parse_settings(lines):
    """Read the settings in LINES, the top of the work log, into CFG, all or
    nothing: a setting with no line takes its default, and a line that can't
    be read leaves CFG as it was, so a tender rereading a half-typed edit
    keeps the settings it had. Stops at the first log row. Returns None, or
    what's wrong with the first line that can't be read, naming it."""
    keys = {k[0].lower(): k for k in CONFIG_KEYS}
    seen, got_all = {}, {}
    for n, raw in enumerate(lines, 1):
        if parse_entry(raw) is not None:
            break
        line = raw.split("#", 1)[0].strip()
        if not line:
            continue
        key, sep, value = line.partition(":")
        k = keys.get(key.strip().lower())
        if not sep or k is None:
            return "line %d: '%s' isn't a setting or a log row; see sw help" % (n, line)
        if k[0] in seen:
            return "line %d: %s is set twice; delete line %d or %d" % (n, k[0], seen[k[0]], n)
        seen[k[0]] = n
        got = _read_value(k[2], value.strip())
        if got is None:
            return "line %d: %s needs %s" % (n, k[0], k[3])
        got_all[k[1]] = got[0]
    for t in got_all.get("tasks", ()):
        if "<" in t or ">" in t or t.startswith("-") or t == BREAK_TAG:
            return "'%s' can't be a task name" % t
    CFG.__dict__.clear()  # the defaults are Config's own, so this restores them
    CFG.__dict__.update(got_all)
    return None


def _head_lines():
    """The work log's lines down to its first row: the settings. Reads no
    further, as every panel item reads them on every tick."""
    out = []
    with open(RAW_LOG, "rb") as f:
        for raw in f:
            line = raw.decode("utf-8", "surrogateescape").rstrip("\n")
            if parse_entry(line) is not None:
                break
            out.append(line)
    return out


def read_config():
    """Load the work log's settings into CFG; dies naming a line it can't read."""
    try:
        lines = _head_lines()
    except FileNotFoundError:
        return
    except OSError as e:
        die("can't read %s: %s" % (_tilde(RAW_LOG), e.strerror))
    err = parse_settings(lines)
    if err:
        die("%s %s" % (_tilde(RAW_LOG), err))


def _config_text():
    """The settings block of a new work log, holding CFG's values."""
    out = ["# sw work log. Settings first: change a value, or delete a line to use its",
           "# default. sw today and sw mode rewrite their own lines. Below the settings",
           "# is the log, one session or break a line, newest first.", ""]
    out += [("%-22s %s" % (k[0] + ":", _show_value(k[1]))).rstrip() for k in CONFIG_KEYS]
    return "".join(line + "\n" for line in out)


def with_setting(lines, attr, value):
    """The work log's LINES with setting ATTR set to VALUE, on CFG too: its
    line rewritten, or added after the other settings."""
    setattr(CFG, attr, value)
    key = next(k[0] for k in CONFIG_KEYS if k[1] == attr)
    new = ("%-22s %s" % (key + ":", _show_value(attr))).rstrip()
    head = next((i for i, line in enumerate(lines) if parse_entry(line) is not None), len(lines))
    at = next((i for i in range(head) if lines[i].partition(":")[0].strip().lower() == key.lower()), None)
    lines = list(lines)
    if at is None:
        lines.insert(head, new)
    else:
        lines[at] = new
    return lines


def set_config(attr, value):
    """Set ATTR to VALUE and write its line in the work log, under the lock,
    keeping every other line as it is. Dies if it can't."""
    key = next(k[0] for k in CONFIG_KEYS if k[1] == attr)
    run_change(lambda: write_raw(with_setting(raw_lines(), attr, value)), "%s not changed" % key)


def ensure_worklog():
    """Start a work log with the default settings when there is none. A log
    from before v61 has to be moved in by hand first, or sw would start an
    empty one beside it."""
    if os.path.exists(RAW_LOG):
        return
    home = os.environ["HOME"]
    for old in ("/Documents/.stopwatch_log", "/Documents/worklog.txt"):  # the names before v62
        if os.path.exists(home + old):
            die("rename your log first: mv ~%s %s" % (old, _tilde(RAW_LOG)))
    try:
        os.makedirs(os.path.dirname(RAW_LOG) or ".", exist_ok=True)
        fd = os.open(RAW_LOG, os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_CLOEXEC, 0o600)
        with os.fdopen(fd, "wb") as f:
            f.write(_config_text().encode("utf-8", "surrogateescape"))
    except FileExistsError:
        pass  # another sw made it a moment ago
    except OSError as e:
        die("can't create %s: %s" % (_tilde(RAW_LOG), _describe(e)))


# ---- the work log ----
#
# One session or break per line: date, HH:MM (when it ended, which is when it
# was logged), seconds, tag, split on tabs or spaces. The reports read every
# line through parse_entry. A row with no tag field counts as untagged.

_DATE_RE = re.compile(r"[0-9]{4}-[0-9]{2}-[0-9]{2}")
_TIME_RE = re.compile(r"(?:[01][0-9]|2[0-3]):[0-5][0-9]")
_FIELD_SEP = re.compile(r"[ \t]+")

# Shorter rows are accidental start/stops: no command writes one, and the
# reports leave out any found in an older or hand-edited work log.
MIN_SESSION_SECS = 60


class Entry:
    __slots__ = ("date", "day", "hm", "secs", "mins", "tag")

    def __init__(self, date, day, hm, secs, tag):
        self.date = date
        self.day = day
        self.hm = hm
        self.secs = secs
        self.mins = round_mins(secs)
        self.tag = tag


def split_fields(line):
    return [f for f in _FIELD_SEP.split(line) if f]


def row_fields(line):
    """A raw-log row's fields, with a missing tag read as untagged: a row of
    date, HH:MM, seconds counts the same as one ending in `-`."""
    f = split_fields(line)
    return f + ["-"] if len(f) == 3 else f


def is_blank(line):
    return line.strip(" \t\r") == ""


def parse_entry(line):
    """An Entry for one raw-log LINE, or None if it isn't date, HH:MM, seconds, tag."""
    f = row_fields(line)
    if len(f) != 4:
        return None
    d, hm, s, tag = f
    if not (_DATE_RE.fullmatch(d) and _TIME_RE.fullmatch(hm) and _DIGITS.fullmatch(s)):
        return None
    try:
        day = datetime.date(int(d[0:4]), int(d[5:7]), int(d[8:10]))
    except ValueError:
        return None
    return Entry(d, day, hm, int(s), tag)


def read_raw_text():
    """The work log as text, or None when it doesn't exist."""
    try:
        return _read_bytes(RAW_LOG).decode("utf-8", "surrogateescape")
    except FileNotFoundError:
        return None


def load_entries(text):
    """The log rows in TEXT, in file order; the settings above them are skipped."""
    return [e for e in map(parse_entry, _lines(text or "")) if e is not None]


def _counted(entries, breaks):
    """ENTRIES long enough to count, the breaks if BREAKS, else the work,
    oldest first: the work log is newest first, and the reports read in time
    order."""
    return sorted((e for e in reversed(entries)
                   if e.secs >= MIN_SESSION_SECS and (e.tag == BREAK_TAG) == breaks),
                  key=lambda e: (e.date, e.hm))


def report_entries(entries):
    """The work sessions in ENTRIES that count, oldest first. Every total reads these."""
    return _counted(entries, False)


def break_entries(entries):
    """The logged breaks in ENTRIES that count, oldest first."""
    return _counted(entries, True)


def row(epoch, secs, tag):
    """The raw-log line for a session or break of SECS that ended at EPOCH."""
    stamp = time.localtime(epoch)
    return "%s\t%s\t%d\t%s" % (time.strftime("%Y-%m-%d", stamp), time.strftime("%H:%M", stamp), secs, tag)


# ---- how a session reads ----


def _clock_mins(hm):
    return int(hm[0:2]) * 60 + int(hm[3:5])


def session_range(hm, mins):
    """`start–end` for a session logged at HH:MM, which is when it ended, that
    ran MINS minutes. One that began the evening before shows that evening's
    clock: 23:40–00:25."""
    start = (_clock_mins(hm) - mins) % 1440
    return "%02d:%02d–%s" % (start // 60, start % 60, hm)


# A tag literally named "untagged" reads the same as no tag, so it shares the
# untagged row instead of appearing twice under one name.
def _is_untagged(tag):
    return tag in ("-", "", "untagged")


def tag_label(tag):
    return "untagged" if _is_untagged(tag) else tag


def same_tag(a, b):
    return tag_label(a) == tag_label(b)


def describe_session(date, hm, secs, tag):
    """A work-log row as the terminal echoes it; a
    malformed time field is shown as it stands."""
    when = session_range(hm, round_mins(secs)) if _TIME_RE.fullmatch(hm) else hm
    return "%s %s %s %s" % (date, when, fmt_mins(round_mins(secs)), tag_label(tag))


def describe_row(line):
    f = row_fields(line)
    return describe_session(f[0], f[1], int(f[2]), f[3])


def _short_row(line):
    """A logged row's times and length, for a notification: `09:39–10:02 (0h 23m)`."""
    f = row_fields(line)
    m = round_mins(int(f[2]))
    return "%s (%s)" % (session_range(f[1], m), fmt_mins(m))


def day_entries(date):
    """DATE's work sessions and breaks, as the work log counts them: from its
    midnight to the next, so a session that ran past either midnight counts
    only its part on DATE (split_at_midnight)."""
    entries = load_entries("\n".join(_day_rows(date)))
    return tuple([e for e in split_at_midnight(f(entries)) if e.date == date]
                 for f in (report_entries, break_entries))


def split_at_midnight(entries):
    """ENTRIES with each one that began before its day's midnight cut in two:
    the part before midnight dated the day before and ending at 24:00, so
    every figure counts work on the day it was done. The log keeps its one
    row; only the counting splits it. The two parts' minutes add up to the
    row's."""
    out = []
    for e in entries:
        after = _clock_mins(e.hm)
        if e.mins <= after:
            out.append(e)
            continue
        day = e.day - datetime.timedelta(days=1)
        part = Entry(day.isoformat(), day, "24:00", e.secs - after * 60, e.tag)
        part.mins = e.mins - after
        out.append(part)
        if after:
            part = Entry(e.date, e.day, e.hm, after * 60, e.tag)
            part.mins = after
            out.append(part)
    return out


def day_total(date):
    """DATE's work in minutes, read from the top of the log down to the
    first older row, so it costs the same however long the log grows. A
    session that ran past midnight counts only its part on DATE."""
    if not isinstance(date, str):
        date = date.isoformat()
    return sum(e.mins for e in day_entries(date)[0])


def _day_progress(date, worked=None):
    """DATE's work against its target: `1h 03m of 8h, 6h 57m to go`, `8h 20m
    of 8h, target met`, or `2h 10m, a day off`; `short` for a past day."""
    worked = day_total(date) if worked is None else worked
    day = datetime.date(int(date[0:4]), int(date[5:7]), int(date[8:10])) if isinstance(date, str) else date
    if not working(day):
        return "%s, a day off" % fmt_mins(worked)
    target = CFG.daily_target * 60
    if worked >= target:
        return "%s of %s, target met" % (fmt_mins(worked), _hours(target))
    return "%s of %s, %s %s" % (fmt_mins(worked), _hours(target), fmt_mins(target - worked),
                                "to go" if day >= datetime.date.today() else "short")


def say_day_total(date):
    """DATE's work against the target, after a session is logged or added."""
    label = "today" if date == datetime.date.today().isoformat() else date
    say("%s: %s" % (label, _day_progress(date)))


def said_session(date, hm, secs, tag):
    """A logged row as the terminal says it: `deep: 11:12–11:52, 0h 40m`,
    with the date when it isn't today."""
    when = session_range(hm, round_mins(secs))
    if date != datetime.date.today().isoformat():
        when = "%s %s" % (date, when)
    return "%s: %s, %s" % (tag_label(tag), when, fmt_mins(round_mins(secs)))


def _start_order(e):
    end = _clock_mins(e.hm)
    return (end - e.mins, end, e.secs, e.tag)


def _hm(mins):
    m = mins % 1440
    return "%02d:%02d" % (m // 60, m % 60)


def day_timeline(sessions):
    """A day's sessions in the order they started, with the gaps between them:
    a list of (start, end, entry) in minutes from that midnight, entry None for
    a gap. A session that began the evening before starts below zero. Gaps
    under MIN_GAP_MINS, and sessions overlapping one before them (an `sw add`
    over timed work, say), add no gap."""
    out, reach = [], None
    for e in sorted(sessions, key=_start_order):
        end = _clock_mins(e.hm)
        start = end - e.mins
        if reach is not None and start - reach >= MIN_GAP_MINS:
            out.append((reach, start, None))
        out.append((start, end, e))
        reach = end if reach is None else max(reach, end)
    return out


def break_spans(breaks):
    """The (start, end) minutes from midnight of each break in BREAKS."""
    return [(_clock_mins(e.hm) - e.mins, _clock_mins(e.hm)) for e in breaks]


def split_gap(a, b, spans):
    """How the gap from A to B divides: (minutes on break, minutes lost).
    SPANS are the day's breaks, which never overlap one another."""
    rest = min(b - a, sum(max(0, min(b, y) - max(a, x)) for x, y in spans))
    return rest, b - a - rest


def _by_day(sessions, breaks):
    """{day: (sessions, breaks)} for the days with any session."""
    days = {}
    for e in sessions:
        days.setdefault(e.day, ([], []))[0].append(e)
    for e in breaks:
        if e.day in days:
            days[e.day][1].append(e)
    return days


# ---- flows ----


class Flow:
    """A run of work on one task: its first day, its start and end in minutes
    counted from day one of the calendar, the work in it, and how many
    sessions it joins."""
    __slots__ = ("tag", "day", "start", "end", "mins", "count", "members")

    def __init__(self, tag, day, start, end, mins, first):
        self.tag, self.day, self.start, self.end, self.mins = tag, day, start, end, mins
        self.count, self.members = 1, [first]


def flows(entries):
    """The work sessions ENTRIES joined into flows, in the order they started.
    A session joins the flow before it when it's the same task and starts no
    more than a short break (`Pomodoro break`) after that flow ends, however
    the gap was spent; MIN_GAP_MINS - 1 more covers the rounding of each
    session's start. A flow's minutes are its sessions' minutes: the gaps,
    breaks included, never count as work."""
    out = []
    reach = CFG.break_mins + MIN_GAP_MINS - 1
    keyed = []
    for e in entries:
        end = e.day.toordinal() * 1440 + _clock_mins(e.hm)
        keyed.append((end - e.mins, end, e))
    keyed.sort(key=lambda k: (k[0], k[1]))
    for start, end, e in keyed:
        f = out[-1] if out else None
        if f is not None and same_tag(f.tag, e.tag) and start - f.end <= reach:
            f.mins += e.mins
            f.end = max(f.end, end)
            f.count += 1
            f.members.append(e)
        else:
            out.append(Flow(e.tag, e.day, start, end, e.mins, e))
    return out


# ---- writes ----


class LogUnchanged(Exception):
    """The work log was left as it was. args[0] is the reason to print, or None
    when it has already been printed."""


class NoChange(Exception):
    """Nothing to change, so nothing to rebuild. args[0] is the caller's value."""


def _describe(e, path=""):
    if isinstance(e, OSError):
        where = e.filename or path
        return "%s: %s" % (where, e.strerror) if where else str(e.strerror)
    return "%s: %s" % (type(e).__name__, e)


def _write_all(fd, data):
    view = memoryview(data)
    while view:
        n = os.write(fd, view)
        view = view[n:]


# Temp file beside the target so the replace is a same-filesystem rename: a
# reader or a crash sees the old file or the new one, never a partial one.
def write_atomic(path, data):
    """Replace PATH's contents with DATA, all at once. A link is followed, so
    the file it points to is replaced and the link stays. The new file is
    readable by this user only."""
    path = os.path.realpath(path)
    fd, tmp = tempfile.mkstemp(prefix=os.path.basename(path) + ".", dir=os.path.dirname(path) or ".")
    try:
        try:
            _write_all(fd, data)
            os.fsync(fd)
        finally:
            os.close(fd)
        os.replace(tmp, path)
    except BaseException:
        try:
            os.unlink(tmp)
        except OSError:
            pass
        raise


def ordered_raw(lines):
    """LINES as the work log keeps them: every line that isn't a log row (the
    settings, comments, blank lines) at the top, in its order; one blank line;
    then the rows by date and end time, the latest first, ties keeping their
    order. A row typed among the settings, or a setting typed among the rows,
    goes where it belongs."""
    head, rows = [], []
    for line in lines:
        e = parse_entry(line)
        if e is None:
            head.append(line.rstrip(" \t\r") if is_blank(line) else line)
        else:
            rows.append(((e.date, e.hm), line))
    while head and not head[-1]:
        head.pop()
    rows.sort(key=lambda g: g[0], reverse=True)  # a reversed sort is still stable
    return head + ([""] if head and rows else []) + [line for _, line in rows]


def write_raw(lines):
    """Write the work log whole, settings first, rows newest first, all at
    once: a crash or a failed write leaves the old file as it was. Readable
    by this user only."""
    data = "".join(line + "\n" for line in ordered_raw(lines))
    try:
        d = os.path.dirname(RAW_LOG)
        if d:
            os.makedirs(d, exist_ok=True)
        write_atomic(RAW_LOG, data.encode("utf-8", "surrogateescape"))
    except OSError as e:
        raise LogUnchanged("can't write %s" % _describe(e, RAW_LOG))


def raw_lines():
    """The work log's lines; raises LogUnchanged when it can't be read."""
    try:
        return _lines(read_raw_text() or "")
    except OSError as e:
        raise LogUnchanged("can't read %s" % _describe(e, RAW_LOG))


def add_rows(rows):
    """Add ROWS to the work log, which is rewritten newest first."""
    write_raw(list(rows) + raw_lines())


def _first_session(lines):
    for raw in lines:
        e = parse_entry(raw.decode("utf-8", "surrogateescape"))
        if e is not None:
            return e.date, e.hm
    return None


def raw_in_order():
    """Whether the work log's first session is no older than its last. Two small
    reads, cheap enough for every panel tick, and they catch a log written
    oldest first, as before v50, and a row added at the bottom by hand."""
    try:
        f = open(RAW_LOG, "rb")
    except OSError:
        return True
    with f:
        head = f.read(8192)
        size = f.seek(0, os.SEEK_END)
        f.seek(max(0, size - 8192))
        tail = f.read()
    whole = size <= 8192
    top = _first_session(head.split(b"\n") if whole else head.split(b"\n")[:-1])
    bottom = _first_session(reversed(tail.split(b"\n") if whole else tail.split(b"\n")[1:]))
    return top is None or bottom is None or top >= bottom


# ---- lock ----


def acquire_lock(wait=True):
    """Exclusive flock on LOCK_FILE, waiting up to 5 seconds. Returns the fd, or
    None after printing why. With WAIT false: one silent try, None if busy."""
    try:
        if LOCK_DIR_IS_FALLBACK:
            os.makedirs(LOCK_DIR, mode=0o700, exist_ok=True)
        fd = os.open(LOCK_FILE, os.O_WRONLY | os.O_CREAT | os.O_CLOEXEC | os.O_NOFOLLOW, 0o600)
    except OSError as e:
        if wait:
            warn("can't open the lock %s" % _describe(e, LOCK_FILE))
        return None
    deadline = time.monotonic() + (5 if wait else 0)
    while True:
        try:
            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
            return fd
        except BlockingIOError:
            pass
        except OSError as e:
            os.close(fd)
            if wait:
                warn("can't lock %s" % _describe(e, LOCK_FILE))
            return None
        if time.monotonic() >= deadline:
            os.close(fd)
            if wait:
                warn("another sw is busy; try again in a moment")
            return None
        time.sleep(0.1)


_HELD_SIGNALS = {signal.SIGINT, signal.SIGHUP, signal.SIGTERM}


class held_signals:
    """Defers Ctrl+C, logout, and kill until the block ends, so no write is cut
    off halfway; a signal that arrived meanwhile takes effect right after."""

    def __enter__(self):
        self.old = signal.pthread_sigmask(signal.SIG_BLOCK, _HELD_SIGNALS)

    def __exit__(self, *exc):
        signal.pthread_sigmask(signal.SIG_SETMASK, self.old)
        return False


def run_change(change, fail_msg):
    """Under the lock, with signals held, apply change() to the work log, the
    timer or the break, then redraw the buttons. change() returns a value
    for the caller, raises NoChange with one, or raises LogUnchanged with
    the reason nothing was written; then sw says why and dies with FAIL_MSG."""
    fd = acquire_lock()
    try:
        if fd is None:
            raise LogUnchanged(None)
        try:
            with held_signals():
                try:
                    value = change()
                except NoChange as e:
                    value = e.args[0]
        finally:
            os.close(fd)
    except LogUnchanged as e:
        if e.args and e.args[0]:
            warn(e.args[0])
        die(fail_msg)
    refresh_buttons()
    return value


# ---- the running timer ----
#
# The session being timed is a one-line file, not a process, so the panel
# buttons, keyboard shortcuts and every terminal see one timer and any of them
# can stop it. Fields, tab-separated: tag, start, the boot it started in, the
# machine's sleep count when it started (see sleep_clock), and, for a
# pomodoro, its block in seconds, then when its loop was last started by a
# click (- for this session's own start).

KEEP = object()  # a decide() answer: leave the running session as it is


def sleep_clock():
    """Seconds this machine has spent asleep since it booted, or None where the
    kernel can't say. The boot clock keeps counting through a suspend and the
    monotonic clock doesn't, so the gap between them grows only during sleep."""
    try:
        return int(round(time.clock_gettime(time.CLOCK_BOOTTIME)
                         - time.clock_gettime(time.CLOCK_MONOTONIC)))
    except (AttributeError, OSError):
        return None


class Running:
    __slots__ = ("tag", "start", "boot", "slept", "block", "since")

    def __init__(self, tag, start, boot, slept=None, block=None, since=None):
        self.tag, self.start, self.boot, self.slept, self.block = tag, start, boot, slept, block
        self.since = since

    def same(self, other):
        """Whether OTHER is this session, renamed or not: its start, to the
        second, is the session, as only one timer runs."""
        return other is not None and other.start == self.start

    def asleep(self, now_sleep=None):
        """Seconds the machine has slept since this session started; 0 when unknown."""
        now = sleep_clock() if now_sleep is None else now_sleep
        if self.slept is None or now is None:
            return 0
        return max(0, now - self.slept)

    def awake(self, now):
        """Seconds this session has run up to NOW with the machine awake."""
        return max(0, now - self.start - self.asleep())

    def left(self, now):
        """A pomodoro's seconds left until its break."""
        return max(0, self.block - self.awake(now))

    def clicked(self):
        """When a click last started this session's pomodoro loop."""
        return self.start if self.since is None else self.since


class StateError(Exception):
    """The state file exists but can't be read as a session. args[0] says why."""


class Gone(Exception):
    """The session a caller expected was stopped or replaced meanwhile (from the
    panel, say), so nothing was changed."""


def boot_id():
    """This boot's ID, or "" where the kernel doesn't say."""
    try:
        with open("/proc/sys/kernel/random/boot_id") as f:
            return f.read().strip()
    except OSError:
        return ""


def read_state():
    """The running session, or None when nothing runs."""
    try:
        line = _read_bytes(STATE_FILE).decode("utf-8", "surrogateescape").strip()
    except FileNotFoundError:
        return None
    except OSError as e:
        raise StateError("cannot read %s" % _describe(e, STATE_FILE))
    if not line:
        return None
    f = split_fields(line)
    if (len(f) in (5, 6) and _DIGITS.fullmatch(f[1])
            and all(x == "-" or _DIGITS.fullmatch(x) for x in f[3:])):
        start = int(f[1])
        block = None if f[4] == "-" else int(f[4])
        since = int(f[5]) if len(f) == 6 and f[5] != "-" else None
        return Running(f[0], start, "" if f[2] == "-" else f[2],
                       None if f[3] == "-" else int(f[3]), block or None, since)
    raise StateError("%s isn't a running session ('%s'); fix it, or delete it to drop that "
                     "session unlogged" % (STATE_FILE, line))


def read_state_or_die():
    try:
        return read_state()
    except StateError as e:
        die(e.args[0])


def _state_or_none():
    try:
        return read_state()
    except StateError:
        return None


def write_state(r):
    d = os.path.dirname(STATE_FILE)
    if d:
        os.makedirs(d, exist_ok=True)
    line = "%s\t%d\t%s\t%s\t%s\t%s\n" % (r.tag, r.start, r.boot or "-", "-" if r.slept is None else r.slept,
                                         "-" if r.block is None else r.block,
                                         "-" if r.since is None else r.since)
    write_atomic(STATE_FILE, line.encode("utf-8", "surrogateescape"))


def clear_state():
    try:
        os.unlink(STATE_FILE)
    except FileNotFoundError:
        pass


class Outcome:
    """What a change to the running timer did."""

    def __init__(self):
        self.ended = None    # the session stopped, if one was
        self.secs = 0        # its length as logged
        self.asleep = 0      # the sleep left out of it
        self.logged = None   # its row's (date, HH:MM); None when under a minute
        self.started = None  # the session started, if one was
        self.kept = None     # the session left running, when decide() kept it


def _lost_row(msg, secs, tag, running=None):
    """MSG, a failed add's reason, with the `sw add` that restores the row of
    SECS under TAG, and RUNNING's name when a session goes on."""
    msg = "%s\n%s wasn't logged; recover it with: sw add %ds%s" % (
        msg, tag_label(tag), secs, "" if tag == "-" else " " + tag)
    if running is not None:
        msg += "\n%s is running" % tag_label(running.tag)
    return msg


def change_timer(decide, expect=None, at=None, fail="timer unchanged", block=None):
    """Under the lock, apply decide(running session): KEEP leaves it, None stops
    it, a tag stops it and starts that tag, as a pomodoro of BLOCK seconds when
    BLOCK is given. A stopped session is logged as the time it ran awake, up
    to now, or with AT, up to that earlier time (sw stop HH:MM), which must
    come after it started. Starting a session ends a running break, which is
    logged too, and starts the session's tender. If EXPECT isn't what's
    running, raises Gone. The state file changes before the rows are added, so
    a failed add loses the row (the error gives the `sw add` to restore it)
    instead of leaving the session running to be logged twice."""

    def change():
        try:
            cur = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        if expect is not None and not expect.same(cur):
            raise Gone()
        out = Outcome()
        nxt = decide(cur)
        if nxt is KEEP:
            out.kept = cur
            raise NoChange(out)
        now = int(time.time())
        rows = []
        try:
            if nxt is not None:
                out.started = Running(nxt, now, boot_id(), sleep_clock(), block)
                write_state(out.started)
                rows = end_break(now)  # back to work: a break is over
            elif cur is not None:
                clear_state()
        except OSError as e:
            raise LogUnchanged("can't write %s" % _describe(e, STATE_FILE))
        if cur is not None:
            out.ended = cur
            end = now if at is None else at
            if at is None:
                out.asleep = cur.asleep()
                out.secs = max(0, now - cur.start - out.asleep)
            else:
                # Any sleep is taken to fall after AT, the time cut off; the
                # row never runs longer than the session was awake.
                out.secs = min(max(0, at - cur.start), cur.awake(now))
            if out.secs >= MIN_SESSION_SECS:
                stamp = time.localtime(end)
                out.logged = (time.strftime("%Y-%m-%d", stamp), time.strftime("%H:%M", stamp))
                rows.append(row(end, out.secs, cur.tag))
        if not rows:
            raise NoChange(out)
        try:
            add_rows(rows)
        except LogUnchanged as e:
            if out.logged is None:
                raise
            raise LogUnchanged(_lost_row(e.args[0], out.secs, cur.tag, out.started))
        return out

    out = run_change(change, fail)
    if out.started is not None:
        _spawn("tend", str(out.started.start))
    return out


def discard(expect):
    """Drop EXPECT unlogged, unless it was stopped or replaced meanwhile.
    True if it was dropped."""

    def change():
        try:
            cur = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        if not expect.same(cur):
            raise NoChange(False)
        try:
            clear_state()
        except OSError as e:
            raise LogUnchanged("can't write %s" % _describe(e, STATE_FILE))
        raise NoChange(True)

    return run_change(change, "session not cancelled")


def _seen(path):
    """When the tender last marked PATH: the last time the machine was seen
    up with that timer running. None if PATH is gone."""
    try:
        return int(os.stat(path).st_mtime)
    except OSError:
        return None


def resolve_stale():
    """Close a timer left running across a shutdown or restart: a session is
    logged up to the last time its tender saw the machine up, or dropped
    unlogged when there's no such time; a break is logged up to then (see
    end_break). Returns what to tell the user, or None."""
    boot = boot_id()
    b = read_break()
    if b is not None and b.boot and boot and b.boot != boot:
        stop_break(b)
    try:
        cur = read_state()
    except StateError:
        return None  # the caller's own read reports it
    if cur is None or not boot or not cur.boot or cur.boot == boot:
        return None
    seen = max(_seen(STATE_FILE) or cur.start, cur.start)
    secs = seen - cur.start
    line = row(seen, secs, cur.tag)

    def change():
        try:
            if not cur.same(read_state()):
                raise NoChange(False)
            clear_state()
        except (StateError, OSError) as e:
            raise LogUnchanged(e.args[0] if isinstance(e, StateError) else _describe(e, STATE_FILE))
        if secs < MIN_SESSION_SECS:
            raise NoChange(True)
        add_rows([line])
        return True

    if not run_change(change, "the session from before the restart wasn't closed"):
        return None
    if secs < MIN_SESSION_SECS:
        return ("%s was running at shutdown (since %s); not logged. Log what you worked with: "
                "sw add 1h %s" % (tag_label(cur.tag), _since(cur.start), "" if cur.tag == "-" else cur.tag))
    return ("%s was running at shutdown; logged up to %s, when the machine was last seen up: %s. "
            "Stopped earlier? Fix it with sw edit" % (tag_label(cur.tag), _since(seen), describe_row(line)))


def overdue(cur, now=None):
    """Whether running session CUR has been awake past the `Remind after` length."""
    now = int(time.time()) if now is None else now
    return bool(CFG.remind_hours) and cur is not None and cur.awake(now) >= CFG.remind_hours * 3600


def remind_once(cur):
    """One desktop notification per session that runs past `Remind after`: a
    forgotten timer otherwise inflates the log without a sign. REMIND_FILE
    records the session last reminded about, so every button and terminal
    showing it can call this and only the first notifies: the check and the
    mark happen under the lock, and a caller that can't get it at once
    leaves it to the next tick. A pomodoro never runs that long: its loop
    has its own limit (see _end_block)."""
    if not overdue(cur):
        return
    fd = acquire_lock(wait=False)
    if fd is None:
        return
    try:
        mark = "%s\t%d" % (cur.tag, cur.start)
        try:
            if _read_bytes(REMIND_FILE).decode("utf-8", "surrogateescape").strip() == mark:
                return
        except OSError:
            pass
        try:
            write_atomic(REMIND_FILE, (mark + "\n").encode("utf-8", "surrogateescape"))
        except OSError:
            return  # without the mark every tick would notify again
    finally:
        os.close(fd)
    notify("%s has run %s, since %s. Still working? If not: sw stop HH:MM, with the time you stopped"
           % (tag_label(cur.tag), fmt_mins(round_mins(cur.awake(int(time.time())))), _since(cur.start)))


def _since(epoch):
    """When a session started: HH:MM today, with the weekday before today."""
    t = time.localtime(epoch)
    if time.strftime("%Y-%m-%d", t) == datetime.date.today().isoformat():
        return time.strftime("%H:%M", t)
    return time.strftime("%a %H:%M", t)


def _day_rows(date):
    """The rows dated DATE, and the day after, which can hold the end of a
    session that began on DATE, read from the top of the work log, which is
    newest first, down to the first row dated earlier: a button's work stays
    the same however long the log grows. A row hand-edited out of order
    counts once sw has put it back in order (see sync_logs)."""
    d = datetime.date(int(date[0:4]), int(date[5:7]), int(date[8:10]))
    after = (d + datetime.timedelta(days=1)).isoformat()
    try:
        f = open(RAW_LOG, "rb")
    except FileNotFoundError:
        return []
    rows = []
    with f:
        for raw in f:
            line = raw.decode("utf-8", "surrogateescape").rstrip("\n")
            e = parse_entry(line)
            if e is None:
                continue
            if e.date < date:
                break
            if e.date in (date, after):
                rows.append(line)
    return rows


def tag_today(tag):
    """Minutes logged today under TAG."""
    today = datetime.date.today().isoformat()
    return sum(e.mins for e in day_entries(today)[0] if same_tag(e.tag, tag))


def flow_so_far(cur, now):
    """The flow running session CUR is part of, up to NOW, counting it and
    today's sessions before it: (minutes of work, sessions). For a pomodoro,
    the sessions are its pomodoros, this one included."""
    entry = _running_entry(cur, now)
    try:
        work = day_entries(datetime.date.today().isoformat())[0]
    except OSError:
        return entry.mins, 1
    last = flows(work + [entry])[-1]  # CUR started last, so its flow is last
    return (last.mins, last.count) if same_tag(last.tag, cur.tag) else (entry.mins, 1)


# ---- lost time, and the views: sw status, sw line, the lost counter, sw report ----


def lost_gaps(day, sessions, now_min=None):
    """DAY's idle stretches, as (start, end) minutes from its midnight, earliest
    first. A day off has none: work on it counts, and nothing is lost. With
    `Day starts` set, nothing before it is lost either: that time is yours,
    so a session at 03:00 doesn't make the night lost. After it: the time to
    the first session, if that was later; every gap between sessions; and the
    time after the last session, up to now on today (NOW_MIN, while nothing
    runs) and to midnight on a past day, so stopping early counts like any
    other time away. With `Day starts` off, idle time is the gaps between
    sessions. Stretches under MIN_GAP_MINS are rounding and count as nothing."""
    if not working(day):
        return []
    start = CFG.day_start
    timeline = day_timeline(sessions)
    gaps = [(a, z, "gap") for a, z, e in timeline if e is None]
    if timeline:
        last = max(z for _, z, _ in timeline)
        begun = min(a for a, _, _ in timeline)
        if start is not None and begun > start:
            gaps.append((start, begun, "late"))
    elif start is None:
        return []
    else:
        last = start
    kind = "after" if timeline else "late" if now_min is not None else "none"
    if now_min is not None:
        gaps.append((last, now_min, kind))
    elif start is not None and day < datetime.date.today():
        gaps.append((last, 24 * 60, kind))
    if start is not None:
        gaps = [(max(a, start), z, k) for a, z, k in gaps]
    return sorted(g for g in gaps if g[1] - g[0] >= MIN_GAP_MINS)


def lost_stretches(day, sessions, now_min=None):
    """DAY's lost time, as (start, end) stretches: its idle time, earliest
    first, up to what's left of the daily target. Lost time stops growing once
    it and the work make the target, and work after that wins it back. So lost
    never runs past the target, a past working day loses what it fell short by,
    and a daytime sleep between a night's work and an evening's isn't a
    10-hour loss on a 10-hour target."""
    left = max(0, CFG.daily_target * 60 - sum(e.mins for e in sessions))
    out = []
    for a, z, kind in lost_gaps(day, sessions, now_min):
        if left <= 0:
            break
        out.append((a, min(z, a + left), kind))
        left -= out[-1][1] - a
    return out


class Day:
    """One day's figures: its sessions and breaks, its work, its lost time and
    the stretches it fell in, its first start and last end, and how many
    minutes after `Day starts` it began (0 on time; None on a day off, a day
    with nothing logged, or with `Day starts` off)."""
    __slots__ = ("day", "sessions", "breaks", "work", "lost", "stretches", "span", "late")

    def __init__(self, day, sessions, breaks, now_min=None):
        self.day, self.sessions, self.breaks = day, sessions, breaks
        self.work = sum(e.mins for e in sessions)
        self.stretches = lost_stretches(day, sessions, now_min)
        self.lost = sum(z - a for a, z, _ in self.stretches)
        timeline = day_timeline(sessions)
        self.span = (min(a for a, _, _ in timeline), max(z for _, z, _ in timeline)) if timeline else None
        self.late = None
        if self.span and CFG.day_start is not None and working(day):
            self.late = max(0, self.span[0] - CFG.day_start)


def build_days(entries, breaks, first, last, live=None):
    """{date: Day} for every day from FIRST to LAST that had work or was a
    working day. LIVE is today's (minutes now, running session) while the
    day goes on, so today's lost time runs to now when nothing does."""
    by = _by_day(entries, breaks)
    out = {}
    today = datetime.date.today()
    for d in _dates(first, last):
        s, b = by.get(d, ([], []))
        now_min = None
        if d == today and live is not None:
            now_min = None if live[1] is not None else live[0]
        if s or (CFG.day_start is not None and working(d)):
            if s or d < today or now_min is not None:
                out[d] = Day(d, s, b, now_min)
    return out


def load_all(now=None):
    """Every counted session and break, with a running session counted up to
    NOW, the running session and break, and the days from the first logged
    to today: (sessions, breaks, days, running, running break)."""
    now = int(time.time()) if now is None else now
    try:
        rows = load_entries(read_raw_text())
    except OSError:
        rows = []
    sessions, breaks = report_entries(rows), break_entries(rows)
    cur = _state_or_none()
    brk = running_break(now)
    if cur is not None:
        sessions.append(_running_entry(cur, now))
    if brk is not None:
        breaks.append(_break_entry(brk, now))
    order = lambda e: (e.date, e.hm)
    sessions, breaks = sorted(split_at_midnight(sessions), key=order), sorted(split_at_midnight(breaks), key=order)
    today = datetime.date.today()
    first = min([e.day for e in sessions] + [today])
    stamp = time.localtime(now)
    live = (stamp.tm_hour * 60 + stamp.tm_min, cur)
    return sessions, breaks, build_days(sessions, breaks, first, today, live), cur, brk


def _break_entry(b, now):
    """Running break B as if it were logged at NOW."""
    stamp = time.localtime(now)
    return Entry(time.strftime("%Y-%m-%d", stamp), datetime.date(*stamp[:3]), time.strftime("%H:%M", stamp),
                 max(0, now - (b.end - b.mins * 60)), BREAK_TAG)


def _dates(a, b):
    """Every date from A to B, both included."""
    one = datetime.timedelta(days=1)
    while a <= b:
        yield a
        a += one


def tag_rows(entries):
    """Every tag as (name, minutes, percent), most time first and the name
    breaking ties. Each percent is rounded on its own; the minutes are exact."""
    mins = {}
    for e in entries:
        name = tag_label(e.tag)
        mins[name] = mins.get(name, 0) + e.mins
    total = sum(mins.values())
    if total <= 0:
        return []
    names = sorted(mins, key=lambda t: (-mins[t], t))
    return [(n, mins[n], _share(mins[n], total)) for n in names]


def _day_label(d):
    """`Thu Dec 3`, with the year when it isn't this one."""
    return _span_label(d, d) + (" %d" % d.year if d.year != datetime.date.today().year else "")


def count_working_days(start, end):
    """Days from START to END, both included, that aren't days off."""
    return sum(1 for d in _dates(start, end) if working(d))


def _per_day(total, days):
    """Minutes per day, rounded to the nearest minute."""
    return (2 * total + days) // (2 * days) if days else 0


def _of(part, whole):
    """PART as a whole-number percent of WHOLE: `39%`; blank without a WHOLE."""
    return "%d%%" % _share(part, whole) if whole else ""


def _hours(mins):
    """A target: `8h`, or `7h 30m` when it isn't whole hours."""
    return "%dh" % (mins // 60) if mins % 60 == 0 else fmt_mins(mins)


def _short(mins):
    """A short stretch: `39m`, or `1h 50m` from an hour up."""
    return "%dm" % mins if mins < 60 else fmt_mins(mins)


def _median(values, at=0.5):
    """The value AT that share of the way up VALUES, sorted: the median by default."""
    values = sorted(values)
    return values[min(len(values) - 1, int(at * len(values)))]


class Period:
    """Days START to END, counted from FIRST, the first day logged, up to
    TODAY. Lost time is capped at the target due so far less the work, so a
    long day makes up for a short one, and worked and lost never pass the
    target between them. Today counts as a start once it has work."""

    def __init__(self, start, end, days, first, today, label="", when=""):
        self.label, self.when, self.start, self.end, self.running = label, when, start, end, False
        lo, hi = max(start, first), min(end, today)
        ds = [days[d] for d in _dates(lo, hi) if d in days]
        self.sessions = [e for x in ds for e in x.sessions]
        self.work = sum(x.work for x in ds)
        self.target = CFG.daily_target * 60 * count_working_days(lo, end)
        self.working_days = count_working_days(lo, hi)
        due = CFG.daily_target * 60 * self.working_days
        self.lost = min(sum(x.lost for x in ds), max(0, due - self.work))
        self.days_worked = sum(1 for x in ds if x.sessions and working(x.day))
        self.days_any = sum(1 for x in ds if x.sessions)
        fl = flows(self.sessions)
        self.longest = max((f.mins for f in fl), default=0)
        self.focus = sum(f.mins for f in fl if f.mins >= CFG.work_mins)
        self.on_time = sum(1 for x in ds if x.late == 0)
        today_open = lo <= today <= hi and working(today) and not (today in days and days[today].sessions)
        self.starts = self.working_days - today_open
        self.span = self.late = None
        if start == end and ds:
            self.span, self.late = ds[0].span, ds[0].late


class Average:
    """The mean of PERIODS, shown as one: each figure per period, focus as a
    share of the work, the usual start and end, and the late start per day
    worked."""
    running, sessions, longest = False, None, 0

    def __init__(self, periods, label, when):
        self.label, self.when, n = label, when, len(periods)
        mean = lambda k: sum(getattr(p, k) for p in periods) / float(n)
        self.work, self.lost, self.focus = (int(round(mean(k))) for k in ("work", "lost", "focus"))
        self.target = int(round(mean("target") / 60)) * 60  # an average target reads as whole hours
        self.days_worked, self.days_any, self.working_days, self.on_time, self.starts = (
            mean(k) for k in ("days_worked", "days_any", "working_days", "on_time", "starts"))
        lates = [p.late for p in periods if p.late is not None]
        self.late = _per_day(sum(lates), len(lates)) if lates else None
        spans = [p.span for p in periods if p.span]
        self.span = (_median(a for a, _ in spans), _median(z for _, z in spans)) if spans else None


def _done(p):
    return _of(p.work, p.target)


def _lost_pct(p):
    return _of(p.lost, p.target) if p.lost else ""


def _focus_pct(p):
    return _of(p.focus, p.work) if p.work else ""


def _month_bounds(y, m):
    first = datetime.date(y, m, 1)
    return first, datetime.date(y + m // 12, m % 12 + 1, 1) - datetime.timedelta(days=1)


def _month_before(a):
    """The first of the month before date A's."""
    return (a.replace(day=1) - datetime.timedelta(days=1)).replace(day=1)


def _span_label(start, end):
    """`Nov 23 – 29`, `Nov 30 – Dec 6` or `Thu Dec 3`."""
    if start == end:
        return "%s %s %d" % (start.strftime("%a"), start.strftime("%b"), start.day)
    if start.month == end.month:
        return "%s %d – %d" % (start.strftime("%b"), start.day, end.day)
    return "%s %d – %s %d" % (start.strftime("%b"), start.day, end.strftime("%b"), end.day)


def _work_until(days, start, day, minute):
    """Minutes worked from START through DAY, DAY's counted up to MINUTE."""
    total = 0
    for d in _dates(start, day):
        x = days.get(d)
        if x is None:
            continue
        if d < day:
            total += x.work
        else:
            for e in x.sessions:
                end = _clock_mins(e.hm)
                total += max(0, min(end, minute) - (end - e.mins))
    return total


def _versus(mine, theirs, name):
    """`1h 21m behind yesterday`, `6h 38m ahead of last week`, or level."""
    gap = mine - theirs
    if not gap:
        return "level with %s" % name
    return "%s %s %s" % (fmt_mins(abs(gap)), "ahead of" if gap > 0 else "behind", name)


class Summary:
    """Every figure sw status and the report compare, worked out once: for the
    day, week and month the current one, the one before, the recent average
    and the best finished one; every year; the streak; and the races."""

    def __init__(self, sessions, days, now, cur):
        stamp = time.localtime(now)
        self.days, self.now, self.cur = days, now, cur
        self.today = today = datetime.date.today()
        self.minute = stamp.tm_hour * 60 + stamp.tm_min
        self.first = first = min([e.day for e in sessions] + [today])
        one, week = datetime.timedelta(days=1), datetime.timedelta(days=7)
        P = self.period
        totals = ({}, {}, {}, {})
        for d, x in days.items():
            if x.work:
                for t, k in zip(totals, (d, d - datetime.timedelta(days=d.weekday()), (d.year, d.month), d.year)):
                    t[k] = t.get(k, 0) + x.work
        best = lambda t, before: max(((v, k) for k, v in t.items() if k < before), default=(0, None))[1]
        dated = lambda label, d: label + (" %d" % d.year if d.year != today.year else "")

        # Days: today, the working day before it, the last 30 working days, the best.
        prev = today - one
        while prev >= first and not working(prev):
            prev -= one
        t = P(today, today, "Today", _span_label(today, today))
        t.running = cur is not None
        last = None
        if prev >= first:
            last = P(prev, prev, "Yesterday" if prev == today - one else prev.strftime("%A"), _span_label(prev, prev))
        self.recent = [d for d in _dates(max(first, today - RECENT_DAYS * week), today - one) if working(d)]
        self.recent = self.recent[-RECENT_DAYS:]  # the last 30 working days before today
        avg = self.average([P(d, d) for d in self.recent], "working day")
        b = best(totals[0], today)
        self.day = (t, last, avg, self.best(b, b, "Best day", _day_label(b) if b else "", last))

        # Weeks: this one, last one, the last 12 finished, the best finished.
        monday = today - datetime.timedelta(days=today.weekday())
        self.monday = monday
        weeks = []
        a = monday - week
        while a + week - one >= first and len(weeks) < 12:
            weeks.append(P(a, a + week - one))
            a -= week
        b = best(totals[1], monday)
        last = P(monday - week, monday - one, "Last week", _span_label(monday - week, monday - one)) if weeks else None
        self.week = (P(monday, monday + week - one, "This week", _span_label(monday, monday + week - one)), last,
                     self.average(weeks, "week"),
                     self.best(b, b + week - one if b else None, "Best week",
                               dated(_span_label(b, b + week - one), b) if b else "", last))

        # Months, the same way.
        this_m = _month_bounds(today.year, today.month)
        months = []
        a = _month_before(today)
        while _month_bounds(a.year, a.month)[1] >= first and len(months) < 12:
            months.append(P(*_month_bounds(a.year, a.month)))
            a = _month_before(a)
        b = best(totals[2], (today.year, today.month))
        last = None
        if months:
            pm = _month_before(today)
            last = P(*_month_bounds(pm.year, pm.month), label=pm.strftime("%B"))
        bm = _month_bounds(*b) if b else None
        self.month = (P(*this_m, label=today.strftime("%B")), last, self.average(months, "month"),
                      self.best(bm and bm[0], bm and bm[1], "Best month",
                                dated(bm[0].strftime("%B"), bm[0]) if bm else "", last))

        # Years, newest first, the one with the most work marked once there are two.
        self.years = [P(datetime.date(y, 1, 1), datetime.date(y, 12, 31), "%04d" % y)
                      for y in range(today.year, first.year - 1, -1)]
        if len(self.years) > 1:
            top = max(self.years, key=lambda p: (p.work, p.start))
            top.when = "best year"

        # The streak: working days in a row with work, today joining once it
        # has some; and the longest run, with its first and last day.
        self.streak = self.best_streak = 0
        self.best_span, begun = None, None
        for d in _dates(first, today):
            if not working(d):
                continue
            if d in days and days[d].work:
                self.streak, begun = self.streak + 1, begun or d
                if self.streak > self.best_streak:
                    self.best_streak, self.best_span = self.streak, (begun, d)
            elif d < today:
                self.streak, begun = 0, None

    def period(self, a, b, label="", when=""):
        return Period(a, b, self.days, self.first, self.today, label, when)

    def average(self, periods, unit):
        if not periods:
            return None
        return Average(periods, "Average", "%d %s%s" % (len(periods), unit, "" if len(periods) == 1 else "s"))

    def best(self, a, b, label, when, last):
        """The best finished period, A to B, or None; said as the one before when it's that."""
        if a is None:
            return None
        p = self.period(a, b, label, when)
        if last is not None and last.start == a:
            p.when = last.label[0].lower() + last.label[1:] if last.label in ("Yesterday", "Last week") else last.label
        return p

    def terminal_groups(self):
        """The rows of sw status: current, last and best for days, weeks and
        months; this year and last, and the best year when it's neither."""
        groups = [[p for p in (g[0], g[1], g[3]) if p is not None] for g in (self.day, self.week, self.month)]
        years = self.years[:2]
        top = next((p for p in self.years[2:] if p.when == "best year"), None)
        if top is not None:
            top = self.period(top.start, top.end, "Best year", top.label)
        groups.append(years + ([top] if top else []))
        return groups

    def to_go_today(self):
        t = self.day[0]
        if not working(self.today):
            return "a day off"
        left = t.target - t.work
        if left <= 0:
            return "target met" + (", %s over" % fmt_mins(-left) if left else "")
        # The day ends at midnight, and how you spend the spare, on breaks or
        # not, is yours: so no finishing time that assumes either.
        night = 24 * 60 - self.minute
        return "%s to go and %s until midnight: %s %s" % (
            fmt_mins(left), fmt_mins(night), fmt_mins(abs(night - left)), "to spare" if night >= left else "short")

    def to_go_week(self):
        w = self.week[0]
        left, n = w.target - w.work, count_working_days(self.today, w.end)
        if not w.target:
            return ""
        if left <= 0:
            return "week target met" + (", %s over" % fmt_mins(-left) if left else "")
        if not n:
            return "%s short, with no working days left" % fmt_mins(left)
        if n == 1:
            return "%s to go, all of it %s" % (fmt_mins(left), "today" if working(self.today) else
                                              "on " + next(d for d in _dates(self.today, w.end) if working(d)).strftime("%A"))
        return "%s to go: %s a working day for %d days" % (fmt_mins(left), fmt_mins(-(-left // n)), n)

    def races(self, kind):
        """How the current day, week, month or year (KIND) stands against the
        one before and the best finished one, each counted to the same point
        today has reached: a list of (minutes ahead, below zero when behind,
        and the rival's name). A year races last year only when the log holds
        all of it."""
        t = self.today
        if kind == "year":
            y = t.year - 1
            if self.first > datetime.date(y, 1, 1):
                return []
            group = (self.years[0], self.years[1], None, None)
            cut = lambda a: a.replace(month=t.month, day=min(t.day, 28 if t.month == 2 else 31))
            names = ("last year", "")
        else:
            group = getattr(self, kind)
            last = group[1]
            if kind == "day":
                if not working(t):
                    return []
                cut = lambda a: a
                names = (last and (last.label.lower() if last.label == "Yesterday" else last.label), "your best day")
            elif kind == "week":
                cut = lambda a: a + (t - self.monday)
                names = ("last week", "your best week")
            else:
                cut = lambda a: min(a + datetime.timedelta(days=t.day - 1), _month_bounds(a.year, a.month)[1])
                names = (last and last.start.strftime("%B"), "your best month")
        cur, last, _, top = group
        gap = lambda p: cur.work - _work_until(self.days, p.start, cut(p.start), self.minute)
        out = [(gap(last), names[0])] if last is not None else []
        if top is not None and kind != "day":
            if last is not None and top.start == last.start:
                out[-1] = (out[-1][0], names[0] + ", your best")
            else:
                out.append((gap(top), names[1]))
        return out

    def average_now(self):
        """Today's work against the last 30 working days, each counted up to
        this minute: minutes ahead, below zero when behind."""
        if not working(self.today) or not self.recent:
            return None
        mean = sum(_work_until(self.days, d, d, self.minute) for d in self.recent) / float(len(self.recent))
        return self.day[0].work - int(round(mean))

    def race_text(self, kind, after=""):
        races = self.races(kind)
        return ", ".join(_versus(g, 0, name) for g, name in races) + after if races else ""

    def spans(self, ds):
        """The first start and last end of each day in DS that had work."""
        return [self.days[d].span for d in ds if d in self.days and self.days[d].span]

    def on_time(self, ds):
        """How many days in DS began by `Day starts`."""
        return sum(1 for d in ds if d in self.days and self.days[d].late == 0)

    def start_line(self, joiner="; "):
        """Today's start against `Day starts`, then starts on time over the recent working days."""
        if CFG.day_start is None or not working(self.today):
            return ""
        x = self.days.get(self.today)
        if x is not None and x.span:
            line = "started %s, %s" % (_hm(x.span[0]), "on time" if not x.late else "%s late" % _short(x.late))
        elif self.minute < CFG.day_start:
            line = "day starts at %s" % _hm(CFG.day_start)
        else:
            line = "not started, %s late" % _short(self.minute - CFG.day_start)
        n = len(self.recent)
        if n and joiner:
            line += "%son time %d of %s" % (joiner, self.on_time(self.recent),
                                            "the last %d working days" % n if n > 1 else "1 working day")
        return line

    def streak_text(self):
        if not self.best_streak:
            return ""
        return "streak %d working %s, %s" % (self.streak, "day" if self.streak == 1 else "days",
                                             "your best" if self.streak == self.best_streak and self.streak
                                             else "best %d" % self.best_streak)

    def footer(self):
        """The lines under sw status's table, by period: (label, lines)."""
        blocks = [("Today", [self.to_go_today(), self.race_text("day", " at this hour"), self.start_line()]),
                  ("Week", [self.to_go_week(), self.race_text("week")]),
                  (self.month[0].label, [self.race_text("month")])]
        return [(label, [x for x in lines if x]) for label, lines in blocks if any(lines)]


def _table(rows, right=()):
    """ROWS of text cells, aligned two spaces apart, those indexed in RIGHT right-aligned."""
    widths = [max(len(r[i]) for r in rows) for i in range(len(rows[0]))]
    return ["  ".join(c.rjust(w) if i in right else c.ljust(w)
                      for i, (c, w) in enumerate(zip(r, widths))).rstrip() for r in rows]


def _now_line(cur, brk, now):
    """What's running, in one line, for sw status."""
    if cur is not None:
        line = "▶ %s since %s, %s" % (tag_label(cur.tag), _since(cur.start), fmt_mins(round_mins(cur.awake(now))))
        if cur.block:
            mins, n = flow_so_far(cur, now)
            line += "; pomodoro %d, break at %s, flow %s" % (n, _at(now + cur.left(now)), fmt_mins(mins))
        asleep = round_mins(cur.asleep())
        if asleep:
            line += "; %s asleep not counted" % fmt_mins(asleep)
        if overdue(cur, now):
            line += "; still working?"
        return line
    if brk is not None:
        line = "%s break, %dm left" % (brk.kind, (brk.end - now + 59) // 60)
        if brk.resume is not None:
            line += ", then %s" % tag_label(brk.resume)
        return line
    return "nothing running"


def cmd_status(args):
    """`sw status`, and plain `sw`: what's running, the streak, the periods
    table, and what's left to do with how it stands against the ones before."""
    if args:
        die("status takes no arguments")
    _say_stale()
    read_state_or_die()
    now = int(time.time())
    sessions, breaks, days, cur, brk = load_all(now)
    S = Summary(sessions, days, now, cur)
    head = ["", "", "Target", "Worked", "% done", "Lost", "% lost", "Focus"]
    groups = S.terminal_groups()
    rows = [[p.label, p.when, _hours(p.target) if p.target else "", fmt_mins(p.work), _done(p),
             fmt_mins(p.lost) if p.lost else "", _lost_pct(p), _focus_pct(p)] for g in groups for p in g]
    lines = _table([head] + rows, {2, 3, 4, 5, 6, 7})
    rule = "─" * max(len(line) for line in lines)
    top, streak = _now_line(cur, brk, now), S.streak_text()
    if streak and len(top) + len(streak) + 2 <= len(rule):
        say("%s; %s" % (top, streak))
    else:
        say(top)
        if streak:
            say(streak)
    say("")
    say(lines[0])
    say(rule)
    k = 1
    for i, g in enumerate(groups):
        if i:
            say("")
        for _ in g:
            say(lines[k])
            k += 1
    say(rule)
    blocks = S.footer()
    width = max(len(label) for label, _ in blocks) + 2 if blocks else 0
    for label, texts in blocks:
        say("")
        for j, text in enumerate(texts):
            say("%-*s%s" % (width, label if not j else "", text))


def today_counts(now=None):
    """Today so far, for the counter and sw line: worked minutes, lost
    minutes, whether lost time is growing (nothing running, or a break), the
    running session and the running break."""
    now = int(time.time()) if now is None else now
    today = datetime.date.today()
    work = day_entries(today.isoformat())[0]
    cur, brk = _state_or_none(), running_break(now)
    if cur is not None:
        work = work + _today_part(_running_entry(cur, now))
    stamp = time.localtime(now)
    now_min = None if cur is not None else stamp.tm_hour * 60 + stamp.tm_min
    lost = sum(z - a for a, z, _ in lost_stretches(today, work, now_min))
    worked = sum(e.mins for e in work)
    # On a working day, lost time grows while nothing runs, until it and the
    # work fill the target; before Day starts nothing is lost yet, work or not.
    started = CFG.day_start is None or now_min is None or now_min >= CFG.day_start
    growing = (cur is None and working(today) and started and worked + lost < CFG.daily_target * 60)
    return worked, lost, growing, cur, brk


def _today_part(entry):
    """The part of ENTRY, a running session, since midnight, as a list."""
    return [e for e in split_at_midnight([entry]) if e.date == entry.date]


def cmd_line(args):
    """`sw line [--json]`: one line for a status bar (Waybar, Polybar,
    i3blocks, tmux): the running task or break, then what the counter shows."""
    if args not in ([], ["--json"]):
        die("line: sw line, or sw line --json")
    now = int(time.time())
    worked, lost, _, cur, brk = today_counts(now)
    parts, cls = [], "idle"
    if cur is not None:
        cls = "running"
        if cur.block:
            n = flow_so_far(cur, now)[1]
            parts.append("%s %s%dm left" % (tag_label(cur.tag), "%d× " % n if n > 1 else "",
                                           (cur.left(now) + 59) // 60))
        else:
            parts.append("%s %s" % (tag_label(cur.tag), _clock_hm(round_mins(cur.awake(now)))))
    elif brk is not None:
        cls = "break"
        parts.append("break %dm left" % ((brk.end - now + 59) // 60))
    view = counter_view()
    if view != "off":
        parts.append("%s %s" % (view, _clock_hm(worked if view == "worked" else lost)))
    text = " · ".join(parts)
    if args:
        import json
        say(json.dumps({"text": text, "class": cls, "tooltip": text}))
    else:
        say(text)


# ---- sw report: an HTML page, built when asked for ----


def _h(text):
    return _esc(str(text)).replace('"', "&quot;").replace("'", "&#39;")


# Light or dark as the system is, switched with the button at the top right;
# the page remembers a switch where the browser lets a local file keep it. Colour
# carries meaning only: blue is worked, red is lost (as on the panel counter),
# green is ahead. A table too wide for the window scrolls in its own box, so
# the page never scrolls sideways; its row names stay pinned, and a shadow
# marks the edge that has more.
REPORT_CSS = """
:root{--paper:#fbfbfa;--ink:#1f2328;--muted:#687078;--rule:#e2e4e7;--soft:#f1f2f4;--w:#2f5d7c;--x:#c0392b;
--t:#e6e8eb;--shade:rgba(0,0,0,.18);--up:#2e7d4f;--off:#eceef0;--miss:#f2c6bf;--l1:#cfdce7;--l2:#9db8cd;--l3:#5f88a8;--l4:#2f5d7c}
:root[data-theme=dark]{--paper:#17181a;--ink:#e7e8ea;--muted:#9aa1a8;--rule:#2d2f33;--soft:#1f2124;--w:#7fa9c9;
--x:#e0675a;--t:#2a2c30;--shade:rgba(0,0,0,.6);--up:#6cc08b;--off:#25272a;--miss:#5c2f2a;--l1:#26394a;--l2:#365a76;--l3:#5683a6;
--l4:#8db7d8}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font:15px/1.55 "Noto Sans","Cantarell","Ubuntu",
"DejaVu Sans",system-ui,sans-serif;font-variant-numeric:tabular-nums}
main{max-width:1240px;margin:0 auto;padding:36px 32px 96px}
header{display:flex;justify-content:space-between;align-items:flex-start}
h1{font-size:22px;font-weight:600;margin:0}
.built{color:var(--muted);margin-top:2px}
h2{font-size:24px;font-weight:600;margin:72px 0 4px;letter-spacing:-.01em}
.lede{color:var(--muted);margin:0 0 8px}
h3{font-size:17px;font-weight:600;margin:36px 0 8px}
button{font:inherit;font-size:14px;color:var(--ink);background:transparent;border:1px solid var(--rule);
border-radius:6px;padding:4px 12px;cursor:pointer}
button:focus-visible,summary:focus-visible,tr.day:focus-visible{outline:2px solid var(--w);outline-offset:2px}
.hero{display:grid;grid-template-columns:minmax(0,5fr) minmax(0,6fr);gap:56px;margin-top:32px;padding:32px 0 36px;
border-top:3px solid var(--ink);border-bottom:1px solid var(--rule)}
.score{font-size:52px;font-weight:600;line-height:1;letter-spacing:-.02em}
.score span{font-size:20px;font-weight:400;color:var(--muted);letter-spacing:0;margin-left:6px}
.hero .bar{height:20px;margin:22px 0 14px}
.split{display:flex;flex-wrap:wrap;gap:6px 24px;color:var(--muted)}.split div{white-space:nowrap}
.split b{color:var(--ink);font-weight:600}
.key{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:6px;vertical-align:0}
.facts{font-size:18px;line-height:1.45;margin:0;padding:0;list-style:none}
.facts li{padding:9px 0;border-bottom:1px solid var(--rule)}.facts li:first-child{padding-top:0}
.facts li:last-child{border-bottom:none}
.up{color:var(--up)}.down{color:var(--x)}
table{border-collapse:collapse;width:100%;font-size:14px}
td,th{padding:7px 6px;text-align:left;border-bottom:1px solid var(--rule);white-space:nowrap;vertical-align:top}
th{font-weight:600;color:var(--muted);font-size:13px;border-bottom-color:var(--ink)}th[title]{cursor:help}
td.n,th.n{text-align:right}
td.lost{color:var(--x)}
td.name b{font-weight:600}td.name small{display:block;color:var(--muted);font-size:13px}
td.b{width:96px;padding-top:11px}td.b .bar{width:96px}
td.tags{white-space:normal}
table.grid{table-layout:fixed}
.grid th:nth-child(1){width:150px}.grid th:nth-child(2){width:112px}.grid th:nth-child(3){width:58px}
.grid th:nth-child(4){width:84px}.grid th:nth-child(5){width:64px}.grid th:nth-child(6){width:88px}
.grid th:nth-child(7){width:60px}.grid th:nth-child(8){width:58px}.grid th:nth-child(9){width:100px}
.grid.day th:nth-child(10){width:150px}.grid.day th:nth-child(11){width:72px}
.grid.range th:nth-child(10){width:100px}.grid.range th:nth-child(11){width:72px}.grid.range th:nth-child(12){width:74px}
.bar{display:flex;height:12px;background:var(--t);border-radius:2px;overflow:hidden}
.w{background:var(--w)}.x{background:var(--x)}.t{background:var(--t)}
.notes{margin:12px 0 0;padding:0;list-style:none;font-size:15px}.notes li{margin:4px 0}
tr.empty td{color:var(--muted)}
.legend{color:var(--muted);font-size:13px;margin:0 0 4px}.legend .key{margin-left:14px}.legend .key:first-child{margin-left:0}
.cols{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:56px;align-items:start}
.hist{width:auto}.hist td{border:none;padding:4px 8px}.hist td.b{width:300px}.hist td.b .bar{width:300px;height:14px;background:none}
details{border-top:1px solid var(--rule)}details:last-of-type{border-bottom:1px solid var(--rule)}
summary{font-size:17px;font-weight:600;padding:14px 0;cursor:pointer;list-style:none}
summary::-webkit-details-marker{display:none}
summary::before{content:"+";display:inline-block;width:20px;color:var(--muted);font-weight:400}
details[open]>summary::before{content:"−"}
summary small{font-weight:400;color:var(--muted);font-size:14px;margin-left:8px}
details>div{padding:0 0 28px}
tr.day{cursor:pointer}tr.day:hover td{background:var(--soft)}
tr.day td.name::before{content:"▸";display:inline-block;width:14px;color:var(--muted);transition:transform .15s}
tr.day[aria-expanded=true] td.name::before{transform:rotate(90deg)}
details .grid.day tr:not(.day)>td.name::before{content:"";display:inline-block;width:14px}
.live{color:var(--w);font-weight:600;margin-top:2px}
.calwrap{display:flex;gap:6px}
.wd{display:grid;grid-template-rows:repeat(7,13px);gap:2px;margin:10px 0 6px;font-size:10px;line-height:13px;color:var(--muted)}
tr.more>td{padding:4px 0 14px 24px;background:var(--soft)}tr.more table{width:auto}tr.more table.grid{width:100%}
tr.more table td{border:none;padding:2px 10px}
table.tags{width:auto;min-width:40%}
.cal{display:grid;grid-template-rows:repeat(7,13px);grid-auto-flow:column;grid-auto-columns:13px;gap:2px;margin:10px 0 6px}
.cal span{border-radius:2px}.no{background:transparent}.off{background:var(--off)}.miss{background:var(--miss)}
.dim,.muted{color:var(--muted)}.l1{background:var(--l1)}.l2{background:var(--l2)}.l3{background:var(--l3)}.l4{background:var(--l4)}
footer{margin-top:56px;color:var(--muted);font-size:13px}
.strip{position:relative;height:26px;margin:30px 0 4px}
.strip i{position:absolute;top:0;bottom:0}
.ticks{position:relative;height:16px;font-size:12px;color:var(--muted)}.ticks span{position:absolute;transform:translateX(-50%)}
.trend{margin:22px 0 6px}.tlabel{font-size:14px;font-weight:600;margin-bottom:8px}
.tlabel small{display:block;font-weight:400;color:var(--muted);font-size:13px}
.chart{display:flex;gap:8px;height:72px}.axis{display:flex;flex-direction:column;justify-content:space-between;
width:36px;text-align:right;font-size:11px;color:var(--muted);line-height:1}
.bars{flex:1;display:flex;align-items:flex-end;gap:3px;border-bottom:1px solid var(--rule)}
.bars .col{flex:1;display:flex;flex-direction:column;justify-content:flex-end;height:100%}
.bars .track{display:flex;flex-direction:column-reverse;background:var(--t);border-radius:2px 2px 0 0;min-height:1px}
.names{display:flex;gap:3px;margin:4px 0 0 44px;font-size:11px;color:var(--muted)}
.names span{flex:1;text-align:center;overflow:hidden;white-space:nowrap}
.causes td.b,.causes td.b .bar{width:220px}
.c1{background:#922b21}.c2{background:var(--x)}.c3{background:#e6877c}.c4{background:#f2c6bf}
:root[data-theme=dark] .c1{background:#f08a7e}:root[data-theme=dark] .c3{background:#9c4a40}
:root[data-theme=dark] .c4{background:#5c2f2a}
.scroll{overflow-x:auto;background:linear-gradient(to left,var(--paper) 40%,transparent) right/48px 100% no-repeat local,
radial-gradient(farthest-side at 100% 50%,var(--shade),transparent) right/14px 100% no-repeat scroll}
.scroll td.name,.scroll th:first-child{position:sticky;left:0;background:var(--paper);z-index:1}
tr.day:hover td.name{background:var(--soft)}
code{font:13px/1 "DejaVu Sans Mono",monospace;background:var(--soft);border-radius:3px;padding:2px 5px}
.strip .track{background:var(--t);border-radius:3px}.strip i.start{width:2px;background:var(--ink);top:-6px;bottom:-6px}
.strip i.start b{position:absolute;bottom:100%;left:-4px;white-space:nowrap;font-size:12px;font-style:normal;color:var(--ink)}
.ticks span:first-child{transform:none}.ticks .nowl{transform:translateX(-100%);color:var(--ink);font-weight:600}
.cap{color:var(--muted);font-size:13px;margin:6px 0 0}
.hist th{text-align:left;padding:10px 8px 2px;font-size:14px;color:var(--ink);border:none}
.hist th span{color:var(--muted);font-weight:400;margin-left:8px}.hist td.sub{padding-left:24px}
@media (max-width:1000px){.hero,.cols{grid-template-columns:minmax(0,1fr);gap:28px}}
@media (max-width:700px){main{padding:24px 16px 64px}.names span:nth-child(even){visibility:hidden}
.hist td.b,.hist td.b .bar{width:160px}}
"""

REPORT_JS = """
var K='sw-theme',root=document.documentElement,btn=document.getElementById('theme');
function show(t){root.dataset.theme=t;btn.textContent=t=='dark'?'Light':'Dark'}
var saved=null;try{saved=localStorage.getItem(K)}catch(e){}
show(saved||(window.matchMedia&&matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light'));
btn.onclick=function(){var t=root.dataset.theme=='dark'?'light':'dark';show(t);try{localStorage.setItem(K,t)}catch(e){}};
document.querySelectorAll('tr.day').forEach(function(r){r.tabIndex=0;r.setAttribute('aria-expanded','false');
function t(){var n=r.nextElementSibling;n.hidden=!n.hidden;r.setAttribute('aria-expanded',String(!n.hidden))}
r.onclick=t;r.onkeydown=function(e){if(e.key=='Enter'||e.key==' '){e.preventDefault();t()}}});
"""


def _bar(work, lost, scale):
    """Work, then lost, as widths of SCALE minutes; the rest of the bar, its
    pale track, is the rest of the target."""
    if not scale:
        return ""
    w = lambda m: "%.2f%%" % (100.0 * m / scale)
    return '<div class=bar><div class=w style="width:%s"></div><div class=x style="width:%s"></div></div>' % (
        w(work), w(lost))


def _legend():
    return ('<p class=legend><span class="key w"></span>worked<span class="key x"></span>lost'
            '<span class="key t"></span>rest of the target</p>')


_DAY_HEAD = ("Target", "Worked", "% done", "Lost", "% lost", "Focus", "Best flow", "Start–end", "Late")
_RANGE_HEAD = ("Target", "Worked", "% done", "Lost", "% lost", "Focus", "Best flow", "Days worked", "Per day",
               "On time")
_BEST_HEAD = _DAY_HEAD[:7]
_HEADS = {"day": _DAY_HEAD, "range": _RANGE_HEAD, "best": _BEST_HEAD}


def _meaning(col):
    """What column COL means, shown when the pointer rests on its heading."""
    return {
        "Target": "the daily target times the working days; none on an average row",
        "% done": "worked, as a share of the target",
        "Lost": "idle time after Day starts, up to what the target leaves",
        "% lost": "lost, as a share of the target",
        "Focus": "the share of the work in flows of %dm or more" % CFG.work_mins,
        "Best flow": "the longest run on one task, with no more than a short break between sessions",
        "Start–end": "when the first session began and the last one ended; on an average row, the middle "
                     "start and the middle end: half the days started earlier, half later",
        "Late": "how long after Day starts the first session began",
        "Usual start": "the middle start: half the days started earlier, half later",
        "Half start between": "the middle half of the starts; the narrower it is, the steadier you start",
        "Lost to late starts": "lost time from Day starts to the first session",
        "Days worked": "working days with work, of the working days so far",
        "Per day": "worked, divided by the days with work",
        "On time": "working days begun by Day starts, of those begun",
        "Flows under %dm" % CFG.work_mins: "flows that began in this hour and stopped short of %dm, "
                                            "counted over the %d days" % (CFG.work_mins, WINDOW_DAYS),
    }.get(col, "")


def _td(value, cls="n"):
    return "<td class='%s'>%s</td>" % (cls, _h(value))


def _th(col, cls="n"):
    tip = _meaning(col)
    return "<th%s%s>%s</th>" % (" class=" + cls if cls else "", ' title="%s"' % _h(tip) if tip else "", _h(col))


def _head(first, kind):
    cols = _HEADS[kind]
    return "<tr><th>%s</th><th></th>%s<th>Top tags</th></tr>" % (first, "".join(_th(c) for c in cols))


def _span(kind):
    """How many columns a row of KIND has: label, bar, figures and tags."""
    return len(_HEADS[kind]) + 3


def _cells(p, kind):
    """P's figures as table cells, a Period or an Average; KIND `day` for one
    day's columns, else a range's."""
    avg = isinstance(p, Average)
    c = ["–" if avg else _hours(p.target) if p.target else "", fmt_mins(p.work), _done(p),
         fmt_mins(p.lost) if p.lost else "", _lost_pct(p), _focus_pct(p),
         "–" if avg else fmt_mins(p.longest) if p.longest else ""]
    if kind == "day":
        span = ""
        if p.span:
            span = "%s%s–%s" % ("usually " if avg else "", _hm(p.span[0]),
                                "now" if p.running else _hm(p.span[1]))
        c += [span, "" if p.late is None else "on time" if not p.late else _short(p.late)]
    elif kind == "range":
        c += ["%s of %s" % (_num(p.days_worked), _num(p.working_days)) if p.working_days else "",
              fmt_mins(int(round(p.work / p.days_any))) if p.days_any else "",
              "%s of %s" % (_num(p.on_time), _num(p.starts)) if CFG.day_start is not None and p.starts else ""]
    tds = "".join(_td(v, "n lost" if i in (3, 4) and v else "n") for i, v in enumerate(c))
    return tds + "<td class=tags>%s</td>" % (_top_tags(p.sessions) if p.sessions else "")


def _num(x):
    """A count, or an average of counts to one decimal: `6`, `5.8`."""
    return "%d" % round(x) if abs(x - round(x)) < 0.05 else "%.1f" % x


def _tag(tag):
    return "<code>%s</code>" % _h(tag_label(tag))


def _top_tags(entries):
    """The two tags with the most time: `deep 47%, theology 30%`."""
    return ", ".join("%s %d%%" % (_tag(n), p) for n, _, p in tag_rows(entries)[:2])  # a tag never splits


def _row(p, kind, first, cls=""):
    """One table row for P: FIRST as its label cell, the bar, its figures."""
    return ("<tr%s><td class=name>%s</td><td class=b>%s</td>%s</tr>"
            % (" class=%s" % cls if cls else "", first,
               _bar(p.work, p.lost, max(p.target, p.work + p.lost)), _cells(p, kind)))


def _sessions_table(x):
    """Day X session by session, with the gaps between."""
    out = ["<table>"]
    spans = break_spans(x.breaks)
    for a, b, e in day_timeline(x.sessions):
        if e is None:
            r, _ = split_gap(a, b, spans)
            out.append("<tr class=dim><td>%s–%s</td><td class=n>%s</td><td>gap%s</td></tr>"
                       % (_hm(a), _hm(b), fmt_mins(b - a), ", %s of it on a break" % fmt_mins(r) if r else ""))
        else:
            out.append("<tr><td>%s–%s</td><td class=n>%s</td><td>%s</td></tr>"
                       % (_hm(a), _hm(b), fmt_mins(e.mins), _tag(e.tag)))
    out.append("</table>")
    return "".join(out)


def _calendar(year, days, first, today):
    """A year as a grid of days, a column a week, Monday on top: blue by work
    against the daily target, red for a working day with nothing logged,
    grey for a day off; blank before the log began and after today; each with
    its figures on hover."""
    d = datetime.date(year, 1, 1)
    cells = ['<span class=no></span>'] * d.weekday()
    for d in _dates(d, datetime.date(year, 12, 31)):
        x = days.get(d)
        if d > today or d < first or (x is None and working(d)):
            cls, tip = "no", ""
        elif x is None:
            cls, tip = "off", "%s: day off" % _day_label(d)
        else:
            if not x.work:
                cls = "miss" if working(d) else "off"
            else:
                cls = "l%d" % (1 + min(3, int(x.work / (CFG.daily_target * 60.0) * 4)))
            tip = "%s: %s worked%s" % (_day_label(d), fmt_mins(x.work), ", %s lost" % fmt_mins(x.lost) if x.lost else "")
        cells.append('<span class=%s title="%s"></span>' % (cls, _h(tip)))
    names = "".join("<span>%s</span>" % (_h(datetime.date(2024, 1, 1 + k).strftime("%a")) if k in (0, 2, 4) else "")
                    for k in range(7))  # 2024-01-01 was a Monday
    return ('<div class=calwrap><div class=wd>%s</div><div class=cal>%s</div></div><p class="legend dim">less<span class="l1" style="margin-left:6px"></span>'
            '<span class="l2" style="margin-left:2px"></span><span class="l3" style="margin-left:2px"></span>'
            '<span class="l4" style="margin-left:2px"></span>more (by the daily target)'
            '<span class="miss"></span>working day, nothing logged<span class="off"></span>day off</p>'
            % (names, "".join(cells)))


def render_report(now=None):
    """The whole report, as an HTML page: today first; then the day, week,
    month and year against the ones before and the recent average; your
    bests; where lost time goes; when you start; and the details, folded."""
    now = int(time.time()) if now is None else now
    sessions, breaks, days, cur, brk = load_all(now)
    stamp = time.localtime(now)
    out = ["<!DOCTYPE html><html lang=en data-theme=light><head><meta charset=utf-8>"
           "<meta name=viewport content='width=device-width,initial-scale=1'><title>sw report</title>"
           "<style>%s</style></head><body><main>" % REPORT_CSS,
           "<header><div><h1>Work report</h1><div class=built>%s %d %s, built at %s</div>%s</div>"
           "<button id=theme>Dark</button></header>"
           % (time.strftime("%A", stamp), stamp.tm_mday, time.strftime("%B %Y", stamp), time.strftime("%H:%M", stamp),
              _live_line(cur, brk, now))]
    end = ["<footer>%s. Run <code>sw report</code> again to update this page.</footer></main>"
           "<script>%s</script></body></html>" % (_h(version_line()), REPORT_JS)]
    if not sessions:
        out.append("<p>Nothing logged yet. Start a task, then run <code>sw report</code> again.</p>")
        return "\n".join(out + end)
    S = Summary(sessions, days, now, cur)
    out += [_hero(S), _recent(S), _bests(S), _lost_causes(S), _starts(S), _details(S)]
    return "\n".join(out + end)


def _live_line(cur, brk, now):
    """What was running when the report was built, as its figures count it."""
    if cur is not None:
        text = "▶ %s running since %s; counted up to %s" % (tag_label(cur.tag), _since(cur.start), _at(now))
    elif brk is not None:
        text = "%s %s break until %s; counted up to %s" % (_BREAK_ICON[brk.kind], brk.kind, _at(brk.end), _at(now))
    else:
        return ""
    return "<div class=live>%s</div>" % _h(text)


def _sentence(text):
    """TEXT as a sentence: a capital first, a full stop last."""
    return text[:1].upper() + text[1:] + ("" if text.endswith(".") else ".") if text else ""


def _li(text, cls=""):
    return "<li%s>%s</li>" % (" class=%s" % cls if cls else "", _h(_sentence(text))) if text else ""


def _vs(gap, name, after):
    """A race as a list item: ▲ green when ahead, ▼ red when behind."""
    mark, cls = ("▲", "up") if gap > 0 else ("▼", "down") if gap < 0 else ("=", "")
    return "<li class='%s'>%s %s</li>" % (cls, mark, _h(_sentence(_versus(gap, 0, name) + after)))


def _notes(items):
    items = [i for i in items if i]
    return "<ul class=notes>%s</ul>" % "".join(items) if items else ""


def _timeline(S):
    """Today as a strip from Day starts, or the first hour with work if
    earlier, to now: work in blue, lost time in red. The grey track starts at
    Day starts: before it the time is yours, so a gap there isn't lost. A
    day off has no track, since nothing on it is lost."""
    x = S.days.get(S.today)
    span = x.span if x is not None and x.span else None
    start = CFG.day_start if working(S.today) else None
    lo = min(v for v in (start, span and span[0], S.minute) if v is not None) // 60 * 60
    hi = max(S.minute, span[1] if span else 0, lo + 30)
    pos = lambda m: 100.0 * (m - lo) / (hi - lo)
    at = lambda a, z, cls, tip: "<i class=%s style='left:%.2f%%;width:%.2f%%' title='%s'></i>" % (
        cls, pos(a), pos(z) - pos(a), _h(tip))
    out = ["<div class=strip>"]
    if working(S.today) and (start is None or start < hi):
        out.append("<i class=track style='left:%.2f%%;right:0'></i>" % pos(start or lo))
    if start is not None and lo < start < hi:
        out.append("<i class=start style='left:%.2f%%'><b>day starts %s</b></i>" % (pos(start), _hm(start)))
    if x is not None:
        out += [at(a, z, "w", "%s–%s %s" % (_hm(a), _hm(z), tag_label(e.tag)))
                for a, z, e in day_timeline(x.sessions) if e is not None]
        out += [at(a, z, "x", "%s–%s lost" % (_hm(a), _hm(z))) for a, z, _ in x.stretches]
    out.append("</div><div class=ticks>")
    step = 60 if hi - lo <= 8 * 60 else 120
    out += ["<span style='left:%.2f%%'>%s</span>" % (pos(m), _hm(m)[:2]) for m in range(lo, hi - 19, step)]
    out.append("<span class=nowl style='left:100%'>now</span></div>")
    if start is not None and start > lo:
        out.append("<p class=cap>Before %s the time is yours, so gaps there aren't lost.</p>" % _hm(start))
    return "".join(out)


def _hero(S):
    """Today: worked and lost against the target, today's timeline, and what
    to do about it: what's left before midnight, and how today stands against
    yesterday and your average day at this hour."""
    t = S.day[0]
    scale = max(t.target, t.work + t.lost, 1)
    split = [(t.work, "w", "worked"), (t.lost, "x", "lost")]
    out = ["<section class=hero><div><div class=score>%s<span>%s</span></div>"
           % (fmt_mins(t.work), "of %s worked today" % _hours(t.target) if t.target else "worked today, a day off"),
           "%s<div class=split>" % _bar(t.work, t.lost, scale)]
    out += ["<div><span class='key %s'></span><b>%s</b> %s</div>" % (c, fmt_mins(m), w) for m, c, w in split if m]
    out.append("</div>%s</div><ul class=facts>" % _timeline(S))
    out.append(_li(S.to_go_today()))
    out += [_vs(g, name, " at this hour") for g, name in S.races("day")]
    gap = S.average_now()
    if gap is not None:
        out.append(_vs(gap, "your average day", " at this hour"))
    x = S.days.get(S.today)
    out.append(_li(S.start_line(joiner=""), "down" if x and x.late else "up" if x and x.late == 0 else ""))
    if S.best_streak:
        out.append(_li("%d working %s in a row with work. Your best is %d" % (
            S.streak, "day" if S.streak == 1 else "days", S.best_streak)))
    return "".join(out) + "</ul></section>"


def _named(p, label, when):
    p.label, p.when = label, when
    return p


def _group(title, rows, kind):
    """A table of ROWS: periods, or (label, text) for a row with nothing to show."""
    out = ["<h3>%s</h3>" % title if title else "", "<div class=scroll><table class='grid %s'>" % kind,
           _head("", kind)]
    for p in rows:
        if isinstance(p, tuple):
            out.append("<tr class=empty><td class=name><b>%s</b></td><td colspan=%d>%s</td></tr>"
                       % (_h(p[0]), _span(kind) - 1, _h(p[1])))
        elif p is not None:
            out.append(_row(p, kind, "<b>%s</b><small>%s</small>" % (_h(p.label), _h(p.when))))
    return "".join(out) + "</table></div>"


def _trend(title, periods, labels, unit):
    """PERIODS, oldest first, as bars: work in blue on a pale track as tall as
    each one's target, each labelled underneath, with TITLE above and the
    tallest target marked on the left. UNIT names one bar in the caption."""
    scale = max([1] + [max(p.target, p.work) for p in periods])
    cols = "".join(
        "<div class=col title='%s: %s worked%s'><div class=track style='height:%.1f%%'>"
        "<div class=w style='height:%.1f%%'></div></div></div>"
        % (_h(p.when), fmt_mins(p.work), " of %s" % _hours(p.target) if p.target else ", a day off",
           100.0 * max(p.target, p.work) / scale, 100.0 * p.work / max(p.target, p.work, 1)) for p in periods)
    names = "".join("<span>%s</span>" % _h(n) for n in labels)
    return ("<div class=trend><div class=tlabel>%s<small>Each bar is one %s: blue is worked, grey is the rest of "
            "its target. Point at a bar for its figures.</small></div><div class=chart><div class=axis><span>%s</span>"
            "<span>0</span></div><div class=bars>%s</div></div><div class=names>%s</div></div>"
            % (_h(title), unit, _hours(scale), cols, names))


def _recent(S):
    """Today, this week, this month and this year, each against the one before
    and the recent average, with a trend and how each stands at this point."""
    week, one = datetime.timedelta(days=7), datetime.timedelta(days=1)
    out = ["<h2>Recent</h2><p class=lede>Each one against the one before and your recent average.</p>", _legend()]
    out.append(_group("Days", [_named(S.day[0], "Today", S.day[0].when), S.day[1], S.day[2]], "day"))
    ds = list(_dates(max(S.first, S.today - datetime.timedelta(days=29)), S.today))
    out.append(_trend("Worked each day, last %d days" % len(ds), [_named(S.period(d, d), "", _day_label(d)) for d in ds],
                      [d.strftime("%b ") + str(d.day) if d.day == 1 or d == ds[0] else str(d.day) for d in ds],
                      "day; a gap is a day off"))
    tw, lw, aw, _ = S.week
    out.append(_group("Weeks", [tw, lw, aw], "range"))
    ws = [S.monday - week * k for k in range(11, -1, -1) if S.monday - week * k + 6 * one >= S.first]
    out.append(_trend("Worked each week, last %d weeks" % len(ws),
                      [_named(S.period(a, a + 6 * one), "", "week of " + _span_label(a, a)[4:]) for a in ws],
                      [_span_label(a, a)[4:] for a in ws], "week"))
    out.append(_notes([_li(S.to_go_week())] + [_vs(g, n, " at this point") for g, n in S.races("week")]))
    tm, lm, am, _ = S.month
    out.append(_group("Months", [_named(tm, "This month", tm.label), lm and _named(lm, "Last month", lm.label), am],
                      "range"))
    ms, a = [], S.today.replace(day=1)
    while len(ms) < 12 and _month_bounds(a.year, a.month)[1] >= S.first:
        ms.insert(0, a)
        a = _month_before(a)
    out.append(_trend("Worked each month, last %d months" % len(ms),
                      [_named(S.period(*_month_bounds(m.year, m.month)), "", m.strftime("%B %Y")) for m in ms],
                      [m.strftime("%b") for m in ms], "month"))
    out.append(_notes([_vs(g, n, " at this point") for g, n in S.races("month")]))
    out.append(_group("Years", _year_rows(S), "range"))
    out.append(_notes([_vs(g, n, " at this point") for g, n in S.races("year")]))
    return "".join(out)


def _year_rows(S):
    """This year, last year, and the average of the whole years logged before
    this one; a row saying why when last year or the average has nothing."""
    y = S.today.year
    rows = [_named(S.years[0], "This year", "%d" % y)]
    if len(S.years) > 1:
        when = "%d" % (y - 1)
        if S.first > datetime.date(y - 1, 1, 1):
            when += ", logged from %s" % _span_label(S.first, S.first)[4:]
        rows.append(_named(S.years[1], "Last year", when))
    else:
        rows.append(("Last year", "nothing logged in %d" % (y - 1)))
    whole = [p for p in S.years[1:] if p.start >= S.first]
    rows.append(S.average(whole, "year") if whole else ("Average", "needs a whole year in the log"))
    return rows


def _bests(S):
    """The most work in a day, a week, a month and a year; the current one
    takes the place once it's ahead. Then the best flow and the best streak."""
    rows = []
    for label, (cur, _, _, best), now in (("Best day", S.day, "today"), ("Best week", S.week, "this week"),
                                          ("Best month", S.month, "this month")):
        if best is None or cur.work > best.work:
            best = S.period(cur.start, cur.end, label, "%s, a new best" % now)
        rows.append(_named(best, label, best.when))
    top = max(S.years, key=lambda p: (p.work, p.start))
    rows.append(_named(S.period(top.start, top.end), "Best year", "%d%s" % (
        top.start.year, ", this year" if top.start.year == S.today.year else "")))
    out = ["<h2>Bests</h2><p class=lede>The most you have worked in a day, a week, a month and a year.</p>",
           _group("", rows, "best")]
    notes = []
    fl = flows([e for x in S.days.values() for e in x.sessions])
    if fl:
        best = max(fl, key=lambda f: (f.mins, f.day))
        notes.append("<li>Best flow: %s on %s, %s.</li>" % (fmt_mins(best.mins), _tag(best.tag),
                                                           _day_label(best.day)))
    if S.best_span:
        a, z = S.best_span
        notes.append(_li("Best streak: %d working %s in a row with work, %s to %s" % (
            S.best_streak, "day" if S.best_streak == 1 else "days", _day_label(a), _day_label(z))))
    return "".join(out) + _notes(notes)


# The kinds of lost time (lost_gaps), as the report names and colours them.
_CAUSES = (("late", "Late start", "c1", "late starts"), ("gap", "Between sessions", "c2", "gaps between sessions"),
           ("after", "Stopped early", "c3", "stopping early"), ("none", "Nothing logged", "c4", "days with nothing logged"))


def _lost_causes(S):
    """Where lost time went, this week and over the last 30 working days: a
    late start, the gaps between sessions, stopping early, or a working day
    with nothing logged; and which of them cost the most."""
    windows = (("This week", [d for d in _dates(S.monday, S.today) if working(d)]),
               ("Last %d working days" % len(S.recent), S.recent))
    rows, big = [], None
    for label, ds in windows:
        sums = dict((c[0], 0) for c in _CAUSES)
        for d in ds:
            for a, z, k in (S.days[d].stretches if d in S.days else ()):
                sums[k] += z - a
        total = sum(sums.values())
        if not total:
            continue
        bar = "".join("<div class=%s style='width:%.2f%%'></div>" % (c, 100.0 * sums[k] / total)
                      for k, _, c, _ in _CAUSES)
        rows.append("<tr><td class=name><b>%s</b></td><td class=b><div class=bar>%s</div></td>%s"
                    "<td class=n><b>%s</b></td></tr>"
                    % (label, bar, "".join(_td(fmt_mins(sums[k]) if sums[k] else "") for k, _, _, _ in _CAUSES),
                       fmt_mins(total)))
        big = (label, max(_CAUSES, key=lambda c: sums[c[0]]), sums[max(sums, key=sums.get)], total)
    if not rows:
        return ""
    label, cause, mins, total = big
    head = "".join("<th class=n title='%s'><span class='key %s'></span>%s</th>" % (_h(_meaning(n)), c, n)
                   for _, n, c, _ in _CAUSES)
    return ("<h2>Where lost time goes</h2><p class=lede>Lost time, by when in the day it happened.</p>"
            "<div class=scroll><table class=causes><tr><th></th><th></th>%s<th class=n>Lost</th></tr>%s</table></div>%s"
            % (head, "".join(rows), _notes([_li("Over the %s, most lost time came from %s: %s, %d%% of it" % (
                label.lower(), cause[3], fmt_mins(mins), _share(mins, total)))])))


def _starts(S):
    """When you start against `Day starts`: on time (at or before it, so an
    early start is on time) or late, by how much, and what late starts cost;
    then your usual start and how steady it is, this week, last week and over
    the last 30 working days."""
    if not S.recent:
        return ""
    n, on = len(S.recent), CFG.day_start is not None
    out = ["<h2>Start times</h2><p class=lede>The last %d working days.%s</p><div class=cols><div>" % (
        n, " Your day starts at %s." % _hm(CFG.day_start) if on else "")]
    cost = lambda ds: sum(z - a for d in ds if d in S.days for a, z, k in S.days[d].stretches if k == "late")
    count = lambda k: "%d %s" % (k, "day" if k == 1 else "days")
    notes = []
    if on:
        rel = [a - CFG.day_start for a, _ in S.spans(S.recent)]
        groups = (("On time", "w", (("2h or more early", -1440, -120), ("1h to 2h early", -120, -60),
                                     ("up to 1h early", -60, 0))),
                  ("Late", "x", (("up to 30m", 0, 30), ("30m to 1h", 30, 60), ("1h to 2h", 60, 120),
                                 ("2h or more", 120, 1440))))
        groups = [(name, cls, [(sub, sum(1 for v in rel if lo < v <= hi)) for sub, lo, hi in subs])
                  for name, cls, subs in groups]
        top = max([1] + [k for _, _, subs in groups for _, k in subs])
        rows = []
        for name, cls, subs in groups:
            rows.append("<tr><th colspan=3>%s<span>%s</span></th></tr>" % (name, count(sum(k for _, k in subs))))
            rows += ["<tr><td class=sub>%s</td><td class=b><div class=bar><div class=%s style='width:%.1f%%'></div>"
                     "</div></td>%s</tr>" % (sub, cls, 100.0 * k / top, _td(k)) for sub, k in subs]
        if n > len(rel):
            rows.append("<tr><th colspan=3>Nothing logged<span>%s</span></th></tr>" % count(n - len(rel)))
        out.append("<table class=hist>%s</table>" % "".join(rows))
        late = sum(1 for v in rel if v > 0)
        if late:
            notes.append(_li("Each late start cost you %s on average" % fmt_mins(cost(S.recent) // late)))
    windows = (("This week", [d for d in _dates(S.monday, S.today) if working(d)]),
               ("Last week", [d for d in _dates(S.monday - datetime.timedelta(days=7),
                                                S.monday - datetime.timedelta(days=1)) if working(d) and d >= S.first]),
               ("Last %d working days" % n, S.recent))
    rows, usual = [], {}
    for label, ds in windows:
        starts = [a for a, _ in S.spans(ds)]
        if not starts:
            continue
        usual[label] = _median(starts)
        cells = [_hm(usual[label]), "%s and %s" % (_hm(_median(starts, 0.25)), _hm(_median(starts, 0.75)))]
        if on:
            cells += ["%d of %d" % (S.on_time(ds), len(ds)), fmt_mins(cost(ds)) if cost(ds) else ""]
        rows.append("<tr><td class=name><b>%s</b></td>%s</tr>" % (_h(label), "".join(_td(v) for v in cells)))
    out.append("</div><div>")
    if rows:
        heads = ("Usual start", "Half start between") + (("On time", "Lost to late starts") if on else ())
        out.append("<div class=scroll><table><tr><th></th>%s</tr>%s</table></div>" % (
            "".join(_th(c) for c in heads), "".join(rows)))
    if "This week" in usual and "Last week" in usual:
        gap = usual["Last week"] - usual["This week"]
        notes.append(_li("This week you usually start at %s, %s" % (
            _hm(usual["This week"]), "the same as last week" if not gap else "%s %s than last week" % (
                fmt_mins(abs(gap)), "earlier" if gap > 0 else "later"))))
    out.append(_notes(notes) + "</div></div>")
    return "".join(out)


def _details(S):
    """The detail, folded: day by day, month by month with its weeks, when
    you work, and each year's calendar and tags."""
    days, today, first = S.days, S.today, S.first
    folds = []
    rows = []
    for d in list(_dates(max(first, today - datetime.timedelta(days=RECENT_DAYS - 1)), today))[::-1]:
        x = days.get(d)
        if x is None:
            rows.append("<tr><td class=name>%s</td><td colspan=%d class=muted>%s</td></tr>"
                        % (_h(_day_label(d)), _span("day") - 1, "day off" if not working(d) else ""))
            continue
        p = S.period(d, d)
        p.running = d == today and S.cur is not None
        rows.append(_row(p, "day", _h(_day_label(d)), "day" if x.sessions else ""))
        if x.sessions:
            rows.append("<tr class=more hidden><td colspan=%d>%s</td></tr>" % (_span("day"), _sessions_table(x)))
    folds.append(("Day by day", "last %d days; click a day for its sessions and gaps" % RECENT_DAYS,
                  "<div class=scroll><table class='grid day'>%s%s</table></div>" % (_head("Day", "day"), "".join(rows))))
    rows, a = [], today.replace(day=1)
    while _month_bounds(a.year, a.month)[1] >= first:
        lo, hi = _month_bounds(a.year, a.month)
        rows.append(_row(S.period(lo, hi), "range", "<b>%s</b>" % a.strftime("%B %Y"), "day"))
        # A week is listed under the month its Monday is in; the first month
        # logged also gets the week it opened in, which no month before it holds.
        monday = lo + datetime.timedelta(days=(7 - lo.weekday()) % 7)
        if (a.year, a.month) == (first.year, first.month):
            monday = lo - datetime.timedelta(days=lo.weekday())
        weeks = []
        while monday <= hi and monday <= today:
            q = S.period(monday, monday + datetime.timedelta(days=6))
            if q.sessions or q.lost:
                weeks.append(_row(q, "range", _h(_span_label(q.start, q.end))))
            monday += datetime.timedelta(days=7)
        rows.append("<tr class=more hidden><td colspan=%d><table class='grid range'>%s</table></td></tr>"
                    % (_span("range"), _head("Week", "range") + "".join(reversed(weeks))))
        a = _month_before(a)
    folds.append(("Month by month", "click a month for its weeks",
                  "<div class=scroll><table class='grid range'>%s%s</table></div>" % (_head("Month", "range"), "".join(rows))))
    folds.append(("When you work", "hours of the day and days of the week, last %d days" % WINDOW_DAYS,
                  "<div class=scroll>%s</div>" % _patterns(S)))
    for p in S.years:
        y = p.start.year
        folds.append(("%d" % y, "calendar and tags", "<div class=scroll>%s</div>" % _calendar(y, days, first, today) +
                      "<table class=tags><tr><th>Tag</th><th class=n>Hours</th><th class=n>%%</th></tr>%s</table>"
                      % "".join("<tr><td>%s</td>%s%s</tr>" % (_tag(n), _td(fmt_mins(m)), _td("%d%%" % pc))
                                for n, m, pc in tag_rows(p.sessions))))
    return "<h2>Details</h2><p class=lede>Click a heading to open it.</p>" + "".join(
        "<details><summary>%s<small>%s</small></summary><div>%s</div></details>" % (_h(t), _h(sub), body)
        for t, sub, body in folds)


# Weekday names for the report: 2024-01-01 was a Monday.
_WEEKDAYS = [datetime.date(2024, 1, 1 + k).strftime("%A") for k in range(7)]


def _by_hour(a, z, into):
    """Add the minutes from A to Z, minutes from a midnight, to INTO by the hour of the clock they fall in."""
    while a < z:
        b = min(z, (a // 60 + 1) * 60)
        into[a % 1440 // 60] += b - a
        a = b


def _patterns(S):
    """Hours of the day and days of the week over the 90 days before today.
    Averages are per day worked; days with nothing logged are counted apart,
    so a run of untracked days can't make every average look empty."""
    days, today = S.days, S.today
    window = list(_dates(max(S.first, today - datetime.timedelta(days=WINDOW_DAYS)), today - datetime.timedelta(days=1)))
    worked_days = [d for d in window if d in days and days[d].sessions]
    missed = [d for d in window if d in days and not days[d].sessions]
    n = len(worked_days)
    if not n:
        return "<p class=muted>Nothing logged before today in the last %d days.</p>" % WINDOW_DAYS
    worked, lost, focus, short = [0] * 24, [0] * 24, [0] * 24, [0] * 24
    wd = {k: [0, 0, 0, 0, 0] for k in range(7)}  # days worked, worked, lost, focus, days with nothing
    sessions, lengths = 0, []
    for d in missed:
        wd[d.weekday()][4] += 1
    for d in worked_days:
        x = days[d]
        sessions += len(x.sessions)
        for f in flows(x.sessions):
            lengths.append(f.mins)
            if f.mins < CFG.work_mins:
                short[f.start % 1440 // 60] += 1
            for e in f.members:
                end = _clock_mins(e.hm)
                _by_hour(end - e.mins, end, worked)
                if f.mins >= CFG.work_mins:
                    _by_hour(end - e.mins, end, focus)
                    wd[d.weekday()][3] += e.mins
        for a, z, _ in x.stretches:
            _by_hour(max(a, 0), min(z, 1440), lost)
        w = wd[d.weekday()]
        w[0], w[1], w[2] = w[0] + 1, w[1] + x.work, w[2] + x.lost
    lengths.sort()
    per = lambda total: _per_day(total, n)
    top = lambda vals, k: ", ".join("%02d:00" % h for h in sorted(range(24), key=lambda h: (-vals[h], h))[:k]
                                    if vals[h] >= 1)
    note = "Per day worked, over %d %s." % (n, "day" if n == 1 else "days")
    if missed:
        note += " %d working %s with nothing logged %s left out here; they still count in full as lost." % (
            len(missed), "day" if len(missed) == 1 else "days", "is" if len(missed) == 1 else "are")
    if n < STEADY_DAYS:
        note += " Under %d days, so one odd day still moves these." % STEADY_DAYS
    out = ["<p class=muted>%s</p>" % note, _notes([
        _li("%.1f sessions a day, and the median flow is %dm" % (sessions / float(n), lengths[len(lengths) // 2])),
        _li("A day worked: %s worked and %s lost, focus %d%%" % (fmt_mins(per(sum(worked))), fmt_mins(per(sum(lost))),
                                                                 _share(sum(focus), sum(worked)))),
        _li("Most work at %s" % top(worked, 3)) if top(worked, 3) else "",
        _li("Most lost at %s" % top(lost, 2)) if top(lost, 2) else "",
        _li("Most flows under %dm at %s" % (CFG.work_mins, top(short, 2))) if top(short, 2) else ""])]
    used = [h for h in range(24) if per(worked[h]) or per(lost[h])]
    if used:
        scale = max(per(worked[h]) + per(lost[h]) for h in used) or 1
        out.append("<h3>Hours of the day</h3><table class=hours><tr><th>Hour</th><th></th>%s</tr>"
                   % "".join(_th(c) for c in ("Worked", "Lost", "Focus", "Flows under %dm" % CFG.work_mins)))
        for h in range(used[0], used[-1] + 1):
            w, l = per(worked[h]), per(lost[h])
            out.append("<tr><td>%02d:00</td><td class=b>%s</td>%s%s%s%s</tr>" % (
                h, _bar(w, l, scale), _td("%dm" % w if w else ""), _td("%dm" % l if l else "", "n lost"),
                _td("%d%%" % _share(focus[h], worked[h]) if worked[h] else ""), _td(short[h] or "")))
        out.append("</table>")
    seen = [k for k in range(7) if wd[k][0]]
    out.append("<h3>Days of the week</h3>")
    if len(seen) > 1:
        avg = lambda k: _per_day(wd[k][1], wd[k][0])
        best, worst = max(seen, key=avg), min(seen, key=avg)
        out.append(_notes([
            _li("Best weekday: %s, %s worked, focus %d%%" % (_WEEKDAYS[best], fmt_mins(avg(best)),
                                                             _share(wd[best][3], wd[best][1]))),
            _li("Weakest weekday: %s, %s worked, %s lost" % (_WEEKDAYS[worst], fmt_mins(avg(worst)),
                                                             fmt_mins(_per_day(wd[worst][2], wd[worst][0]))))
            if avg(worst) < avg(best) else ""]))
    out.append("<table class=hours><tr><th>Day</th><th></th>%s</tr>"
               % "".join(_th(c) for c in ("Worked", "Lost", "Focus", "Days worked", "Nothing logged")))
    scale = max([1] + [(wd[k][1] + wd[k][2]) / float(wd[k][0]) for k in seen])
    for k in range(7):
        c, w, l, f, m = wd[k]
        if not c:
            out.append("<tr><td class=muted>%s</td><td colspan=5 class=muted>%s</td>%s</tr>"
                       % (DAY_NAMES[k].title(), "day off" if k in CFG.days_off else "", _td(m or "")))
            continue
        out.append("<tr><td>%s</td><td class=b>%s</td>%s%s%s%s%s</tr>" % (
            DAY_NAMES[k].title(), _bar(w / float(c), l / float(c), scale), _td(fmt_mins(_per_day(w, c))),
            _td(fmt_mins(_per_day(l, c)), "n lost"), _td("%d%%" % _share(f, w) if w else ""), _td(c), _td(m or "")))
    return "".join(out) + "</table>"


def cmd_report(args):
    """`sw report`: build the HTML report and open it in the browser."""
    if args:
        die("report takes no arguments")
    _say_stale()
    path = os.path.join(CACHE_DIR, "report.html")
    try:
        os.makedirs(CACHE_DIR, exist_ok=True)
        write_atomic(path, render_report().encode("utf-8", "surrogateescape"))
    except OSError as e:
        die("can't write the report: %s" % _describe(e))
    opener = next((o for o in ("xdg-open", "sensible-browser", "firefox") if shutil.which(o)), None)
    if opener and (os.environ.get("DISPLAY") or os.environ.get("WAYLAND_DISPLAY")):
        subprocess.Popen([opener, path], stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
                         stderr=subprocess.DEVNULL, start_new_session=True)
        say("report opened: %s" % _tilde(path))
    else:
        say("report written to %s; open it in a browser" % _tilde(path))


# ---- live timer ----


class Timer:
    session = None            # the session this terminal shows; None for a break
    brk = None                # the break this terminal counts down, if one
    started_here = False      # Ctrl+C drops a session only if this terminal started it
    completed = False         # the break's countdown reached zero
    gone = False              # the session or break was stopped or replaced elsewhere
    exiting = False           # a signal is already ending this process
    flow_base = 0             # a pomodoro's flow minutes before its own
    flow_count = 1            # which pomodoro of its flow it is


TIMER = Timer()


def open_tty():
    """/dev/tty, which the timer reads for Enter. Checked before anything is
    printed: without a controlling terminal the timer can't run."""
    try:
        return os.open("/dev/tty", os.O_RDONLY | os.O_CLOEXEC)
    except OSError:
        die("this needs a terminal")


def _exit_now(code):
    _write(sys.stdout, "")
    _write(sys.stderr, "")
    os._exit(code)


# Ctrl+C drops a session this terminal started, on purpose, and says so. On a
# session it found already running it only closes the view: an hour started
# from the panel shouldn't vanish because a terminal was attached to it. During
# a break it ends the break, which is logged up to now: the rest was real.
def _on_interrupt(signum, frame):
    """Ctrl+C in a live view: end a break, drop a session this terminal started, else just close the view."""
    if TIMER.exiting:
        return
    TIMER.exiting = True
    signal.pthread_sigmask(signal.SIG_BLOCK, _HELD_SIGNALS)
    s = TIMER.session
    try:
        if s is None:
            loop = TIMER.brk is not None and TIMER.brk.resume is not None
            if TIMER.brk is not None:
                stop_break(TIMER.brk)
            _write(sys.stdout, "\n\n⏹ break ended%s\n" % ("; the loop stopped" if loop else ""))
        elif not TIMER.started_here:
            _write(sys.stdout, "\n\n⏹ left the live view; %s keeps running (sw stop stops it)\n"
                   % tag_label(s.tag))
        else:
            dropped = discard(s)
            _write(sys.stdout, "\n\n⏹ cancelled, nothing logged\n" if dropped
                   else "\n\n⏹ already stopped elsewhere\n")
    except SystemExit as e:
        _exit_now(e.code if isinstance(e.code, int) else 1)
    _exit_now(130)


def _enter_pressed(tty, timeout):
    """True once a line has been typed. Ctrl+D on a live terminal is ignored; a
    terminal that has gone away (read at EOF and no longer a working tty)
    ends the view, as the timer lives on without it."""
    ready, _, _ = select.select([tty], [], [], timeout)
    if not ready:
        return False
    try:
        data = os.read(tty, 4096)
    except OSError:
        data = b""
    if data:
        return True
    try:
        termios.tcgetattr(tty)
        return False
    except termios.error:
        pass
    _exit_now(129)


# One live view for the stopwatch, the pomodoro and the break, so they look
# alike. A session shows its awake time; the break counts down by the wall clock.
# The trailing \033[K clears what a shorter clock leaves behind.
def run_timer(tty, mode, icon, label, total=0):
    """Draw the live clock once a second until Enter, the countdown ends, or the timer is stopped elsewhere."""
    s = TIMER.session
    origin = int(time.time())
    day, logged = None, 0  # today's logged work, read again when the date turns
    TIMER.completed = TIMER.gone = TIMER.exiting = False
    signal.signal(signal.SIGINT, _on_interrupt)
    try:
        while True:
            now = int(time.time())
            if s is not None:
                if not s.same(_state_or_none()):
                    TIMER.gone = True
                    break
            elif TIMER.brk is not None and not TIMER.brk.same(read_break()):
                TIMER.gone = True
                break
            if s is not None and now % 60 == 0:
                remind_once(s)
            if mode == "down":
                remaining = max(0, total - (now - origin))
                _write(sys.stdout, "\r   %s  %s: %s \033[K" % (icon, label, fmt_clock(remaining)))
                if remaining == 0:
                    TIMER.completed = True
                    break
            else:
                if day != datetime.date.today():
                    day = datetime.date.today()
                    try:
                        logged = sum(e.mins for e in day_entries(day.isoformat())[0])
                    except OSError:
                        logged = 0
                today_total = fmt_mins(logged + sum(e.mins for e in _today_part(_running_entry(s, now))))
                if s.block:
                    _write(sys.stdout, "\r   %s  %s, pomodoro %d: break in %s, flow %s, today %s \033[K"
                           % (icon, tag_label(s.tag), TIMER.flow_count, fmt_clock(s.left(now)),
                              fmt_clock(TIMER.flow_base * 60 + s.awake(now)), today_total))
                else:
                    _write(sys.stdout, "\r   %s  %s: %s, today %s \033[K"
                           % (icon, label, fmt_clock(s.awake(now)), today_total))
            if _enter_pressed(tty, 1.0):
                break
    finally:
        signal.signal(signal.SIGINT, signal.SIG_DFL)


def _run_quietly(cmd, **kw):
    try:
        subprocess.run(cmd, check=False, **kw)
    except OSError:
        pass


def _player():
    """What plays the chimes: paplay, or PipeWire's own pw-play; None if neither is installed."""
    return next((p for p in ("paplay", "pw-play") if shutil.which(p)), None)


def play_sound(path):
    player = _player()
    if player:
        _run_quietly([player, _expand(path)], stderr=subprocess.DEVNULL)


def _break_over(back="back to work"):
    """Chime and say a break is over, with how far today is from the target."""
    play_sound(CFG.sound_break)
    if shutil.which("notify-send"):
        _run_quietly(["notify-send", "⏰ break over",
                      _esc("%s\ntoday %s" % (back, _day_progress(datetime.date.today())))])


def cmd_sound(args):
    """`sw sound`: play both chimes the way sw plays them, saying what's missing."""
    if args:
        die("sound takes no arguments")
    player = _player()
    if not player:
        die("no sound player, so no chimes; install one with: %s"
            % SOUND_INSTALL)
    for label, path in (("pomodoro end", _expand(CFG.sound_pomodoro)), ("break end", _expand(CFG.sound_break))):
        if not os.path.isfile(path):
            say("%s: %s is missing; install it with: %s" % (label, path, SOUND_INSTALL))
            continue
        say("%s: playing %s with %s" % (label, path, player))
        try:
            r = subprocess.run([player, path], stderr=subprocess.PIPE, text=True, timeout=30)
        except (OSError, subprocess.TimeoutExpired) as e:
            say("   %s couldn't play it: %s" % (player, _describe(e)))
            continue
        if r.returncode:
            say("   %s couldn't play it: %s" % (player, r.stderr.strip() or "exit %d" % r.returncode))
        time.sleep(0.5)
    say("Heard nothing? Check the volume and mute.")


# ---- modes ----


def _say_asleep(out):
    """How much sleep a stopped session left out, and the `sw add` that puts it
    back; nothing when it slept under half a minute. With its tender running
    a session never gets here with sleep in it: the sleep already ended it."""
    m = round_mins(out.asleep)
    if out.ended is None or not m:
        return
    say("%s asleep left out; sw add %dm%s puts it back"
        % (fmt_mins(m), m, "" if out.ended.tag == "-" else " " + out.ended.tag))


def _say_stopped(out):
    """The session a timer change stopped, if any, as it was logged."""
    if out.ended is None:
        return
    if out.logged:
        say("logged %s" % said_session(out.logged[0], out.logged[1], out.secs, out.ended.tag))
    else:
        say("%s ran under a minute%s; not logged" % (tag_label(out.ended.tag),
                                                     " awake" if round_mins(out.asleep) else ""))
    _say_asleep(out)


def _say_stale():
    """Close a timer left from before a restart, and say what was done."""
    msg = resolve_stale()
    if msg:
        warn(msg)


def _finish(s):
    """Stop S from its live view and log it."""
    try:
        out = change_timer(lambda c: None, expect=s, fail="session not logged")
    except Gone:
        say("already stopped")
        return
    _say_stopped(out)
    if out.logged is not None:
        say_day_total(out.logged[0])


def _follow_loop(tty, s):
    """After pomodoro S ended elsewhere: when its loop went on to a break,
    count the break down here and return (True, the session the loop starts
    after it, or None when the loop stopped). (False, None) when S didn't go
    on to a loop break, so it was stopped some other way."""
    b = read_break()
    if b is None or b.resume is None or not same_tag(b.resume, s.tag):
        return False, None
    label = tag_label(s.tag)
    say("")
    say("")
    say("🍅 pomodoro logged. %dm break, back to %s at %s. Enter ends the loop."
        % (b.mins, label, _at(b.end)))
    say("")
    TIMER.session, TIMER.brk = None, b
    run_timer(tty, "down", "☕", "back to %s in" % label, max(0, b.end - int(time.time())))
    TIMER.brk = None
    say("")
    say("")
    if not TIMER.completed and not TIMER.gone:
        stop_break(b)
        say("⏹ break ended; the loop stopped")
        return True, None
    # The break's tender starts the task when the break ends; a click during
    # the break may have started it already. Either writes the timer before
    # the break file goes, so once the break is gone the timer reads true.
    deadline = time.monotonic() + (3 * TEND_STEP_SECS if TIMER.completed else 0)
    while True:
        over = not b.same(read_break())
        cur = _state_or_none()
        if cur is not None and same_tag(cur.tag, s.tag) and not s.same(cur):
            say("🍅 back to %s at %s" % (label, _at(cur.start)))
            say("")
            return True, cur
        if over or time.monotonic() >= deadline:
            say("⏹ the loop stopped outside this window")
            return True, None
        time.sleep(0.2)


def run_stopwatch(tag, block=None):
    """`sw [tag]`, or with BLOCK `sw pomo [tag]`: start TAG, or join it if it's
    running (as a pomodoro, for a pomodoro), and show it live until Enter or
    Ctrl+C. A pomodoro's view follows its loop through each break."""
    tty = open_tty()
    _say_stale()
    out = change_timer(lambda cur: KEEP if cur is not None and same_tag(cur.tag, tag)
                       and (block is None or cur.block == block) else tag, block=block)
    _say_stopped(out)
    if out.kept is not None:
        TIMER.session, TIMER.started_here = out.kept, False
        say("⏱  %s running since %s. Enter stops and logs; Ctrl+C leaves it running."
            % (tag_label(tag), _since(out.kept.start)))
    else:
        TIMER.session, TIMER.started_here = out.started, True
        if block:
            say("🍅 pomodoro loop started %s: %dm of work, a %dm break, and round again until "
                "you stop it. Enter stops and logs; Ctrl+C cancels."
                % (_at(out.started.start), block // 60, CFG.break_mins))
        else:
            say("⏱  started %s. Enter stops and logs; Ctrl+C cancels." % _at(out.started.start))
    say("   Closing this window keeps it running.")
    say("")
    while True:
        s = TIMER.session
        if s.block:
            now = int(time.time())
            mins, TIMER.flow_count = flow_so_far(s, now)
            TIMER.flow_base = mins - round_mins(s.awake(now))
        run_timer(tty, "up", "🍅" if s.block else "⏱", "elapsed")
        if not TIMER.gone:
            say("")
            say("")
            say("⏹ stopped")
            _finish(s)
            return
        if s.block:
            followed, nxt = _follow_loop(tty, s)
            if followed:
                if nxt is None:
                    return
                TIMER.session, TIMER.started_here = nxt, False
                continue
        say("")
        say("")
        say("⏹ stopped outside this window")
        return


def run_pomodoro(tag):
    run_stopwatch(tag, CFG.work_mins * 60)


def _break_kind(mins):
    """The button a break of MINS minutes shows on: the one of that length,
    the short one when none is."""
    for kind in BREAK_KINDS:
        if break_length(kind) == mins and mins is not None:
            return kind
    return "short"


# Rest timer for `sw break`. The break shows on its panel button and is logged
# like a break button's; its tender ends it on time, or at a sleep.
def run_break(tty, mins):
    """Count a MINS-minute break down, logging it when it ends, is skipped, or is ended elsewhere."""
    b = start_break(_break_kind(mins), mins)
    TIMER.brk = b
    say("☕ %dm break until %s. Enter ends it." % (mins, _at(b.end)))
    say("")
    # Down to the break's own end, which its tender keeps: counting from now
    # instead would run a second or so late once the log takes time to rebuild.
    run_timer(tty, "down", "☕", "break remaining", max(0, b.end - int(time.time())))
    TIMER.brk = None
    say("")
    say("")
    if TIMER.completed:
        if stop_break(b, b.end):
            _break_over()
        say("⏰ break over")
    elif TIMER.gone and int(time.time()) >= b.end - 1:
        say("⏰ break over")  # its tender ended it on time, a moment before this view
    elif TIMER.gone:
        say("⏹ break ended outside this window")
    else:
        stop_break(b)
        say("⏹ break ended")


def cmd_break(args):
    """`sw break [MINUTES]`: stop and log the running task, then a break timer."""
    mins, got = CFG.break_mins, False
    for a in args:
        if a.startswith("-"):
            die("unknown flag: %s" % a)
        if got:
            die("one length only: sw break 10, not %s" % a)
        m = re.fullmatch(r"([0-9]+)m?", a)
        if not m:
            die("give the break in whole minutes: sw break 10, not %s" % a)
        if int(m.group(1)) < 1:
            die("a break is at least 1 minute")
        mins, got = int(m.group(1)), True
    tty = open_tty()
    stop_for_break()
    run_break(tty, mins)


def stop_for_break():
    """Every break starts by stopping and logging the running task, if any."""
    _say_stale()
    out = change_timer(lambda cur: None, fail="running task not stopped")
    _say_stopped(out)
    if out.logged:
        say_day_total(out.logged[0])
    return out


# ---- the timer without a live view: commands, shortcuts, panel buttons ----


def _timer_command(decide, block=None, at=None, expect=None):
    """Apply DECIDE to the timer without a live view, and say what happened."""
    _say_stale()
    out = change_timer(decide, expect=expect, block=block, at=at)
    _say_stopped(out)
    if out.started is not None:
        if out.started.block:
            say("started a pomodoro loop on %s at %s: %dm of work, a %dm break, and round again "
                "until you stop it" % (tag_label(out.started.tag), _at(out.started.start),
                                       out.started.block // 60, CFG.break_mins))
        else:
            say("started %s at %s" % (tag_label(out.started.tag), _since(out.started.start)))
    elif out.ended is None:
        say("nothing running")
    if out.logged:
        say_day_total(out.logged[0])
    return out


def _stop_time(hm, cur):
    """The epoch for HM (see parse_clock), the time running session CUR
    should be logged as ending: today's, or yesterday's when today's is
    still to come. Dies when it isn't after CUR started."""
    mins = parse_clock(hm)
    if mins is None:
        die("give a time such as 14:30, 1430 or 2:30pm, not %s" % hm)
    now = int(time.time())
    t = time.localtime(now)
    at = int(time.mktime((t.tm_year, t.tm_mon, t.tm_mday, mins // 60, mins % 60, 0, 0, 0, -1)))
    if at > now:
        if cur.start > at - 86400:
            die("%s hasn't come yet today" % hm)
        at = int(time.mktime((t.tm_year, t.tm_mon, t.tm_mday - 1, mins // 60, mins % 60, 0, 0, 0, -1)))
    hm = _hm(mins)
    if at <= cur.start:
        die("%s is before %s started (%s)" % (hm, tag_label(cur.tag), _since(cur.start)))
    return at


def cmd_stop(args):
    """`sw stop [HH:MM]`: stop and log whatever is running, as ending now or
    at HH:MM, for a timer you forgot to stop."""
    if len(args) > 1:
        die("one time only: sw stop 14:30")
    if args:
        cur = read_state_or_die()
        if cur is None:
            die("nothing is running to stop at %s; fix a logged session with "
                "sw edit" % args[0])
        try:
            _timer_command(lambda c: None, at=_stop_time(args[0], cur), expect=cur)
        except Gone:
            die("%s stopped meanwhile; nothing changed" % tag_label(cur.tag))
        return
    b = running_break()
    if b is not None and b.resume is not None and read_state_or_die() is None:
        _say_stale()
        if stop_break(b):
            say("break ended; the %s loop stopped" % tag_label(b.resume))
            return
    _timer_command(lambda cur: None)


def cmd_slot(n):
    """`sw 1` to `sw 9`: what task button N's click does, for keyboard shortcuts."""
    if n > len(CFG.tasks):
        die("no task %d; sw today lists them" % n)
    cmd_toggle([CFG.tasks[n - 1]])


def cmd_toggle(args):
    """`sw toggle [tag]`, a task button's click: stop TAG if it's running, else
    start it, as a pomodoro loop in pomodoro mode."""
    tag = args_to_tag(args)
    _timer_command(lambda cur: None if cur is not None and same_tag(cur.tag, tag) else tag,
                   block=CFG.work_mins * 60 if CFG.panel_timer == "pomodoro" else None)


MODES = {"pomo": "pomodoro", "pomodoro": "pomodoro", "watch": "stopwatch", "stopwatch": "stopwatch"}


def _mode_words(mode):
    if mode == "pomodoro":
        return "a pomodoro loop: %dm of work, a %dm break, and round again until you click" % (
            CFG.work_mins, CFG.break_mins)
    return "the stopwatch"


def cmd_mode(args):
    """`sw mode [pomo|watch]`: what a task's click starts, kept as the
    config's `Panel timer` line; with no word, say which is on."""
    if not args:
        say("a task's click starts %s" % _mode_words(CFG.panel_timer))
        return
    if len(args) != 1 or args[0] not in MODES:
        die("say which: sw mode pomo, or sw mode watch")
    want = MODES[args[0]]
    set_config("panel_timer", want)
    say("a task's click now starts %s" % _mode_words(want))
    cur = _state_or_none()
    if cur is not None:
        say("%s keeps running as it started" % tag_label(cur.tag))


def _tilde(path):
    home = os.environ.get("HOME", "")
    return "~" + path[len(home):] if home and path.startswith(home + "/") else path


def _running_entry(cur, now):
    """Running session CUR as if it were logged at NOW, for figures that count it."""
    stamp = time.localtime(now)
    return Entry(time.strftime("%Y-%m-%d", stamp), datetime.date(*stamp[:3]), time.strftime("%H:%M", stamp),
                 cur.awake(now), cur.tag)


def _clock_hm(mins):
    return "%d:%02d" % divmod(mins, 60)


# Padding either side of a button's text (an en space), so neighbouring
# buttons don't run together.
_PAD = " "


def _panel_face(tag, cur):
    """The button's text and tooltip, as Pango markup: the running task in bold
    with ▶ and today's time for it so far, or a pomodoro's minutes to its
    break, ⚠ instead once it has run past `Remind after`; a stopped one with
    today's time, or just its name before any."""
    label = tag_label(tag)
    logged = tag_today(tag)
    if cur is not None and same_tag(cur.tag, tag):
        now = int(time.time())
        awake = cur.awake(now)
        total = logged + sum(e.mins for e in _today_part(_running_entry(cur, now)))
        late = overdue(cur, now)
        mark = "⚠" if late else PANEL_RUNNING_MARK
        if cur.block:
            left = cur.left(now)
            mins, n = flow_so_far(cur, now)
            txt = "<b>%s %s %s%dm left</b>" % (mark, _esc(label), "%d× " % n if n > 1 else "", (left + 59) // 60)
            tool = "%s: pomodoro %d of this flow, since %s\nbreak at %s\nflow %s\ntoday %s\nclick to stop and log it" % (
                label, n, _since(cur.start), _at(now + left), fmt_mins(mins), fmt_mins(total))
        else:
            txt = "<b>%s %s %s</b>" % (mark, _esc(label), _clock_hm(total))
            tool = "%s: running since %s\ntoday %s\nclick to stop and log it" % (
                label, _since(cur.start), fmt_mins(total))
        if late:
            tool = "running for %s: still working?\n%s" % (fmt_mins(round_mins(awake)), tool)
    else:
        txt = _esc(label) + (" " + _clock_hm(logged) if logged else "")
        b = running_break() if cur is None else None
        if b is not None and b.resume is not None and same_tag(b.resume, tag):
            tool = "%s: on a break, back on its own at %s\ntoday %s\nclick to start it now" % (
                label, _at(b.end), fmt_mins(logged))
        else:
            start = (_mode_words("pomodoro") if CFG.panel_timer == "pomodoro"
                     else "a new session" if logged else "it")
            tool = "%s: stopped\ntoday %s\nclick to start %s" % (label, fmt_mins(logged), start)
    return _PAD + txt + _PAD, _esc(tool)


# ---- break buttons ----
#
# Three panel buttons after the task buttons: short, long and lunch. A click
# stops and logs the running task and starts the break; a click on the break
# that's running ends it early. The break is a one-line file (kind, end,
# minutes, boot, and for a pomodoro loop's break the task to go back to, its
# block and when its loop was last clicked), so every button and terminal
# sees it; its tender ends it on time and chimes, whatever the panel's
# refresh period, and starts a loop's task again. Starting any task ends a
# break. Every break is logged when it ends, as a row tagged break, up to
# when it ended.

BREAK_KINDS = ("short", "long", "lunch")

# The items after the task buttons, in order: the three break buttons, the
# lost counter, then the report button.
FIXED_KINDS = BREAK_KINDS + ("lost", "report")


class Break:
    __slots__ = ("kind", "end", "mins", "boot", "resume", "block", "since")

    def __init__(self, kind, end, mins, boot="", resume=None, block=None, since=None):
        self.kind, self.end, self.mins, self.boot = kind, end, mins, boot
        self.resume, self.block, self.since = resume, block, since

    def same(self, other):
        return other is not None and (other.kind, other.end) == (self.kind, self.end)


def break_length(kind):
    """KIND's length in minutes, or None when it's off in the config."""
    return {"short": CFG.break_mins, "long": CFG.long_break_mins, "lunch": CFG.lunch_mins}[kind]


def read_break():
    """The break a break button, a terminal or a pomodoro loop started, or
    None; a file that doesn't read as one counts as none. Only a loop's
    break has seven fields."""
    try:
        f = split_fields(_read_bytes(BREAK_FILE).decode("utf-8", "replace").strip())
    except OSError:
        return None
    if not (len(f) in (4, 7) and f[0] in BREAK_KINDS and _DIGITS.fullmatch(f[1])
            and _DIGITS.fullmatch(f[2])):
        return None
    boot = "" if f[3] == "-" else f[3]
    if len(f) == 7:
        if not (_DIGITS.fullmatch(f[5]) and _DIGITS.fullmatch(f[6])):
            return None
        return Break(f[0], int(f[1]), int(f[2]), boot, f[4], int(f[5]), int(f[6]))
    return Break(f[0], int(f[1]), int(f[2]), boot)


def write_break(b):
    """Write break B to the break file; raises OSError."""
    line = "%s\t%d\t%d\t%s" % (b.kind, b.end, b.mins, b.boot or "-")
    if b.resume is not None:
        line += "\t%s\t%d\t%d" % (b.resume, b.block, b.since)
    write_atomic(BREAK_FILE, (line + "\n").encode("utf-8", "surrogateescape"))


def running_break(now=None):
    """The break still running at NOW, or None."""
    now = int(time.time()) if now is None else now
    b = read_break()
    return b if b is not None and b.end > now else None


def clear_break():
    """Remove the break file. Best effort: it's only a timer."""
    try:
        os.unlink(BREAK_FILE)
    except OSError:
        pass


def end_break(now):
    """End the break on file, if any, under the lock the caller holds: its row,
    lasting from its start to NOW or its end, whichever came first, as a list
    of none or one for the caller to add. A break left from before a restart
    ends no later than its tender last saw the machine up."""
    b = read_break()
    seen = _seen(BREAK_FILE)
    clear_break()
    if b is None:
        return []
    start, stop = b.end - b.mins * 60, min(now, b.end)
    if b.boot and b.boot != boot_id() and seen is not None:
        stop = min(stop, seen)
    if stop - start < MIN_SESSION_SECS:
        return []
    return [row(stop, stop - start, BREAK_TAG)]


def start_break(kind, mins=None):
    """Start a KIND break of MINS minutes, its button's length by default, in
    place of any break running, which is logged; then its tender. Returns
    the Break."""
    mins = break_length(kind) if mins is None else mins
    now = int(time.time())
    b = Break(kind, now + mins * 60, mins, boot_id())

    def change():
        rows = end_break(now)
        try:
            write_break(b)
        except OSError as e:
            raise LogUnchanged("can't write %s" % _describe(e, BREAK_FILE))
        if not rows:
            raise NoChange(None)
        add_rows(rows)

    run_change(change, "break not started")
    _spawn("tend", "break", kind, str(b.end))
    return b


def stop_break(b, at=None):
    """End break B, if it's still the one running, and log it up to AT, now
    by default. True if it was still running. A loop's break ended this way
    ends the loop: nothing starts after it."""

    def change():
        if not b.same(read_break()):
            raise NoChange(False)
        rows = end_break(int(time.time()) if at is None else at)
        if not rows:
            raise NoChange(True)
        add_rows(rows)
        return True

    return run_change(change, "break not ended")


def cmd_breakbutton(args):
    """`sw breakbutton short|long|lunch`: what a break button's click runs.
    Ends that break if it's running; otherwise stops and logs the running task
    and starts the break, in place of any other break."""
    if len(args) != 1 or args[0] not in BREAK_KINDS:
        die("say which break: sw breakbutton short, long or lunch")
    kind = args[0]
    if break_length(kind) is None:
        die("the %s break is off; turn it on with sw edit" % kind)
    b = running_break()
    if b is not None and b.kind == kind:
        stop_break(b)
        say("break ended%s" % ("; the loop stopped" if b.resume is not None else ""))
        return
    stop_for_break()
    b = start_break(kind)
    say("%dm %s break, ends %s" % (b.mins, kind, _at(b.end)))


_BREAK_ICON = {"short": "☕", "long": "☕", "lunch": "🍽"}


def _break_face(kind):
    """A break button's text and tooltip, as Pango markup: italic, to set it
    apart from the task buttons; bold, with the minutes left, while it runs."""
    now = int(time.time())
    b = running_break(now)
    icon = _BREAK_ICON[kind]
    if b is not None and b.kind == kind:
        txt = "<b><i>%s %dm left</i></b>" % (icon, (b.end - now + 59) // 60)
        if b.resume is not None:
            tool = "%s break until %s, then %s\nclick to end it and stop the loop" % (
                kind, _at(b.end), tag_label(b.resume))
        else:
            tool = "%s break until %s\nclick to end it" % (kind, _at(b.end))
    elif break_length(kind) is None:
        return "", _esc("the %s break is off; turn it on with sw edit" % kind)
    else:
        mins = break_length(kind)
        txt = "<i>%s %dm</i>" % (icon, mins)
        tool = "%dm %s break\nclick to stop the running task and start it" % (mins, kind)
    return _PAD + txt + _PAD, _esc(tool)


def counter_view():
    """What the counter and sw line show: off when `Counter` is, else lost,
    or worked after a click on the counter (VIEW_FILE)."""
    if CFG.counter == "off":
        return "off"
    try:
        shown = _read_bytes(VIEW_FILE).decode("utf-8", "replace").strip()
    except OSError:
        return "lost"
    return "worked" if shown == "worked" else "lost"


def cmd_flip(args):
    """`sw flip`, the counter's click: show worked in place of lost, or lost
    in place of worked, until the next click. Only a file in the cache
    changes; the work log is left alone."""
    if args:
        die("flip takes no arguments")
    if CFG.counter == "off":
        die("the counter is off; turn it on with sw edit (Counter: on)")
    shown = "worked" if counter_view() == "lost" else "lost"
    try:
        os.makedirs(CACHE_DIR, exist_ok=True)
        write_atomic(VIEW_FILE, (shown + "\n").encode("utf-8"))
    except OSError as e:
        die("can't write %s" % _describe(e, VIEW_FILE))
    refresh_buttons({"lost"})
    say("the counter shows %s" % shown)


def _lost_face():
    """The counter's text and tooltip, as Pango markup: today's lost time, in
    red while it grows (nothing running, or a break) and grey otherwise; or
    today's worked time after a click; nothing when it's off. The tooltip
    says how far today is from the target, and why lost time is or isn't
    growing."""
    worked, lost, growing, cur, brk = today_counts()
    if CFG.counter == "off":
        return "", _esc("the counter is off; turn it on with sw edit (Counter: on)")
    view = counter_view()
    mark = "🍅 " if CFG.panel_timer == "pomodoro" else ""  # a task's click starts a loop
    if view == "worked":
        face = "worked %s" % _clock_hm(worked)
    elif growing:  # a red that reads on light and dark panels alike
        face = '<span foreground="#e74c3c"><b>lost %s</b></span>' % _clock_hm(lost)
    else:
        face = '<span foreground="#888888">lost %s</span>' % _clock_hm(lost)
    stamp = time.localtime()
    target = CFG.daily_target * 60
    if brk is not None:
        why = "on a break: it counts as lost"
    elif cur is not None:
        why = "you're working: lost time is held"
    elif growing:
        why = "nothing running: lost time is growing"
    elif not working(datetime.date.today()):
        why = "a day off: nothing is lost"
    elif worked >= target:
        why = "target met: the rest of the day is yours"
    elif CFG.day_start is not None and stamp.tm_hour * 60 + stamp.tm_min < CFG.day_start:
        why = "before Day starts (%s): nothing is lost yet" % _hm(CFG.day_start)
    else:
        why = "worked and lost fill the target: the rest of the day is yours"
    tool = "worked today %s\nlost today %s\n%s" % (_day_progress(datetime.date.today(), worked), fmt_mins(lost), why)
    if CFG.panel_timer == "pomodoro":
        tool += "\n🍅 a task's click starts a pomodoro loop"
    tool += "\nclick to show %s" % ("worked" if view == "lost" else "lost")
    return _PAD + mark + face + _PAD, _esc(tool)


# ---- the tender ----
#
# Each session and break starts a small sw of its own in the background that
# looks at it every TEND_STEP_SECS until it ends: it turns a pomodoro loop
# (block end, break, task again), ends a break on time, and places a sleep,
# which shows as a jump of the boot clock past the monotonic clock between two
# looks. It also touches the timer's file once a minute, so after a shutdown
# the file's time is when the machine was last up. Without a tender a timer
# still runs and logs, its sleep left out, but a pomodoro loop doesn't turn.


def _cut_for_sleep(cur, cut, before, wake):
    """Log session CUR up to CUT, when the machine fell asleep, the sleep
    clock then being BEFORE. A stopwatch starts again as a new session at
    WAKE, (time, sleep clock), and is returned; a pomodoro stops, ending its
    loop, and None is returned, as it is when CUR is no longer running."""

    def change():
        try:
            latest = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        if not cur.same(latest):
            raise NoChange((None, None))
        earlier = 0 if latest.slept is None or before is None else max(0, before - latest.slept)
        secs = max(0, int(cut) - latest.start - earlier)
        nxt = None if latest.block else Running(latest.tag, int(wake[0]), latest.boot, wake[1])
        try:
            if nxt is None:
                clear_state()
            else:
                write_state(nxt)
        except OSError as e:
            raise LogUnchanged("can't write %s" % _describe(e, STATE_FILE))
        if secs < MIN_SESSION_SECS:
            raise NoChange((nxt, None))
        line = row(int(cut), secs, latest.tag)
        try:
            add_rows([line])
        except LogUnchanged as e:
            raise LogUnchanged(_lost_row(e.args[0] + " (before the sleep)", secs, latest.tag))
        return nxt, line

    nxt, line = run_change(change, "the session before the sleep wasn't logged")
    if line is not None:
        if nxt is not None:
            notify("%s: logged %s before the sleep; timing again from %s"
                   % (tag_label(nxt.tag), _short_row(line), _at(nxt.start)))
        else:
            notify("%s: logged %s before the sleep; the loop stopped"
                   % (tag_label(cur.tag), _short_row(line)))
    return nxt


def _end_block(cur):
    """Pomodoro CUR's block is done: log it and start a short break that goes
    back to it. Once the loop has run `Remind after` since its last click,
    stop there instead, with a notification: a loop nobody is at would
    otherwise log work for hours. Does nothing when CUR is no longer running."""
    now = int(time.time())
    stop = bool(CFG.remind_hours) and now - cur.clicked() >= CFG.remind_hours * 3600
    b = Break("short", now + CFG.break_mins * 60, CFG.break_mins, boot_id(),
              cur.tag, cur.block, cur.clicked())

    def change():
        try:
            latest = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        if not cur.same(latest):
            raise NoChange(False)
        secs = latest.awake(now)
        rows = end_break(now)  # none should be running; log it if one is
        try:
            # The break first, so a live view that sees the timer stop finds it.
            if not stop:
                write_break(b)
            clear_state()
        except OSError as e:
            raise LogUnchanged("can't write %s" % _describe(e, STATE_FILE))
        if secs >= MIN_SESSION_SECS:
            rows.append(row(now, secs, latest.tag))
        if rows:
            try:
                add_rows(rows)
            except LogUnchanged as e:
                raise LogUnchanged(_lost_row(e.args[0], secs, latest.tag))
        return True

    if not run_change(change, "pomodoro not logged"):
        return
    play_sound(CFG.sound_pomodoro)
    if stop:
        notify("%s: no click since %s, so the loop stopped here. Click to start again."
               % (tag_label(cur.tag), _since(cur.clicked())))
    else:
        _spawn("tend", "break", b.kind, str(b.end))


def _resume_loop(mine):
    """Loop break MINE is over: log it and start its task again, unless the
    break was ended or replaced meanwhile, or a session is running."""
    now = int(time.time())

    def change():
        if not mine.same(read_break()):
            raise NoChange(None)
        try:
            cur = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        nxt = None
        if cur is None:
            nxt = Running(mine.resume, now, boot_id(), sleep_clock(), mine.block, mine.since)
            try:
                write_state(nxt)  # before the break goes; see _follow_loop
            except OSError as e:
                raise LogUnchanged("can't write %s" % _describe(e, STATE_FILE))
        rows = end_break(now)
        if not rows:
            raise NoChange(nxt)
        add_rows(rows)
        return nxt

    nxt = run_change(change, "break not ended")
    if nxt is not None:
        _spawn("tend", str(nxt.start))
        _break_over("back to %s at %s" % (tag_label(nxt.tag), _at(nxt.start)))
    else:
        play_sound(CFG.sound_break)


def _redraw_task(tag):
    """Redraw TAG's button, if it has one."""
    try:
        n = next(i for i, t in enumerate(read_tasks(), 1) if same_tag(t, tag))
    except (StopIteration, SystemExit):
        return
    refresh_buttons({str(n)})


def _tend_session(start):
    """Tend the session that started at START, and the ones a sleep starts
    after it, until it's stopped or, for a pomodoro, its block is done."""
    last = sleep_clock()
    touched = 0.0
    while True:
        try:
            cur = read_state()
        except StateError:
            return
        if cur is None or cur.start != start:
            return
        now, sl = time.time(), sleep_clock()
        if sl is not None and last is not None and sl - last >= SLEEP_SECS:
            nxt = _cut_for_sleep(cur, now - (sl - last), last, (now, sl))
            if nxt is None:
                return
            start, last, touched = nxt.start, sl, 0.0
            continue
        last = sl
        if cur.block and cur.left(int(now)) == 0:
            _end_block(cur)
            return
        if now - touched >= SEEN_SECS:
            try:
                os.utime(STATE_FILE)
            except OSError:
                pass
            touched = now
            _redraw_task(cur.tag)  # its minutes, as the panel no longer redraws it every minute
        step = TEND_STEP_SECS
        if cur.block:
            step = max(0.1, min(step, cur.left(int(now))))
        time.sleep(step)


def _tend_break(mine):
    """Tend break MINE until it ends: on time, with its chime, going back to
    its task for a loop's break; at a sleep, without one, and with no task
    after it; or when it's ended or replaced elsewhere."""
    last = sleep_clock()
    touched = 0.0
    while True:
        latest = read_break()
        if not mine.same(latest):
            return
        mine = latest  # the file has the loop's task; the command line doesn't
        now, sl = time.time(), sleep_clock()
        if sl is not None and last is not None and sl - last >= SLEEP_SECS:
            stop_break(mine, int(now - (sl - last)))
            return
        last = sl
        if now >= mine.end:
            if mine.resume is not None:
                _resume_loop(mine)
            elif stop_break(mine, mine.end):
                _break_over()
            return
        if now - touched >= SEEN_SECS:
            try:
                os.utime(BREAK_FILE)
            except OSError:
                pass
            touched = now
            refresh_buttons({mine.kind})  # its minutes left
        time.sleep(max(0.1, min(TEND_STEP_SECS, mine.end - now)))


def cmd_tend(args):
    """`sw tend START` or `sw tend break KIND END`: run as a timer's tender."""
    if len(args) == 1 and _DIGITS.fullmatch(args[0]):
        _tend_session(int(args[0]))
    elif len(args) == 3 and args[0] == "break" and args[1] in BREAK_KINDS and _DIGITS.fullmatch(args[2]):
        _tend_break(Break(args[1], int(args[2]), 0))


def _spawn(*args):
    """Run this script with ARGS in the background, outliving this run."""
    try:
        subprocess.Popen([sys.executable, "-S", os.path.realpath(__file__)] + list(args),
                         stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                         start_new_session=True,
                         preexec_fn=lambda: signal.pthread_sigmask(signal.SIG_SETMASK, set()))
    except OSError as e:
        warn("no helper for this timer, so no chimes, loop or sleep check: %s" % _describe(e))


# ---- the panel itself (XFCE): finding, adding and refreshing sw's buttons ----
#
# sw's buttons are the Generic Monitor items whose command runs this script
# with `panel`. Generic Monitor keeps each item's settings in xfconf
# (/plugins/plugin-N/command, ...) from version 4.2, and in
# ~/.config/xfce4/panel/genmon-N.rc before that. sw reads both, and a button
# counts as set up only when every one of them that exists says the same:
# a stale rc file is what the panel actually runs before 4.2.
#
# The panel writes each plugin's settings back from memory when it exits, so
# sw changes them only while the panel is stopped, or the panel would undo them.

PANEL_CHANNEL = "xfce4-panel"
PANEL_BACKUPS_KEPT = 5  # copies of the panel settings kept in ~/.cache, newest first
IN_PANEL = False  # set while printing a button: refreshing from there would loop

# A panel item runs Python with this, not the script itself: Python then keeps
# sw compiled under CACHE_DIR, so each tick skips compiling 3,000-odd lines,
# which is most of its cost. Its arguments: the cache folder, this script,
# then sw's own.
LOADER = ('import sys,importlib.util as u,importlib.machinery as m;sys.pycache_prefix=sys.argv[1];'
          'sys.argv=sys.argv[2:];s=u.spec_from_loader("sw",m.SourceFileLoader("sw",sys.argv[0]));'
          'w=u.module_from_spec(s);s.loader.exec_module(w);sys.exit(w.main(sys.argv[1:]))')


def sw_command(*args):
    """The command line that runs sw with ARGS through LOADER, for the panel."""
    return " ".join([_quote(sys.executable or "python3"), "-S", "-c", _quote(LOADER),
                     _quote(os.path.join(CACHE_DIR, "py")), _quote(os.path.realpath(__file__))]
                    + [_quote(a) for a in args])


def _period_ms(arg):
    """How often the panel runs the item showing ARG on its own. The report
    button's face never changes, so once a day is enough."""
    return {"lost": LOST_TICK_SECS, "report": 86400}.get(arg, PANEL_TICK_SECS) * 1000


class PanelError(Exception):
    """The panel couldn't be read or changed. args[0] says why."""


class Button:
    """One of sw's Generic Monitor items. SOURCES holds its settings as
    (command, period in ms, label shown), one for each place that has them:
    xfconf, and its genmon-N.rc file."""
    __slots__ = ("pid", "panel", "sources")

    def __init__(self, pid, panel, sources):
        self.pid, self.panel, self.sources = pid, panel, sources

    def matches(self, command, period):
        want = (command, period, False)
        return bool(self.sources) and all(s == want for s in self.sources)


def _xfq(*args):
    try:
        r = subprocess.run(["xfconf-query", "-c", PANEL_CHANNEL] + list(args), capture_output=True,
                           text=True, env=dict(os.environ, LC_ALL="C"), timeout=10)
    except (OSError, subprocess.TimeoutExpired) as e:
        raise PanelError("xfconf-query failed: %s" % _describe(e))
    if r.returncode != 0:
        raise PanelError("xfconf-query %s: %s" % (" ".join(args), r.stderr.strip() or "failed"))
    return r.stdout


def _xfq_get(prop):
    """A property's value: a string, a list for an array, or None if unset."""
    try:
        out = _xfq("-p", prop)
    except PanelError:
        return None
    lines = out.split("\n")
    if lines[0].startswith("Value is an array"):  # then a blank line, then one item a line
        return [line for line in lines[2:] if line]
    return lines[0]


def _xfq_set(prop, kind, value):
    _xfq("-p", prop, "-n", "-t", kind, "-s", value)


def _rc_file(pid):
    base = os.environ.get("XDG_CONFIG_HOME") or os.environ["HOME"] + "/.config"
    return "%s/xfce4/panel/genmon-%d.rc" % (base, pid)


def _rc_read(pid):
    """Generic Monitor item PID's genmon-N.rc file as a dict; empty when it has none."""
    try:
        text = _read_bytes(_rc_file(pid)).decode("utf-8", "replace")
    except OSError:
        return {}
    out = {}
    for line in _lines(text):
        key, sep, val = line.partition("=")
        if sep:
            out[key.strip()] = val
    return out


def _int(v, default):
    try:
        return int(v)
    except (TypeError, ValueError):
        return default


def _settings(pid):
    """Generic Monitor item PID's settings, from each place that has them."""
    out = []
    base = "/plugins/plugin-%d/" % pid
    command = _xfq_get(base + "command")
    if command is not None:
        out.append((command, _int(_xfq_get(base + "update-period"), None),
                    {"true": True, "false": False}.get(_xfq_get(base + "use-label"))))
    rc = _rc_read(pid)
    if rc:
        out.append((rc.get("Command", ""), _int(rc.get("UpdatePeriod"), None),
                    {"1": True, "0": False}.get(rc.get("UseLabel", "").strip())))
    return out


GENMON_INSTALL = "sudo apt install xfce4-genmon-plugin"


def genmon_installed():
    """Whether the Generic Monitor plugin is installed, by the file each XFCE
    panel plugin installs to describe itself."""
    dirs = (os.environ.get("XDG_DATA_DIRS") or "/usr/local/share:/usr/share").split(":")
    return any(os.path.isfile(d + "/xfce4/panel/plugins/genmon.desktop") for d in dirs if d)


def _panel_arg(command):
    """What follows `panel` in COMMAND when it runs this script, under any
    name or link, directly or through LOADER: a slot number, a break kind,
    lost (the counter) or report. None when COMMAND isn't one of sw's buttons."""
    try:
        words = shlex.split(command or "")
    except ValueError:
        return None
    me = os.path.realpath(__file__)
    for i in range(1, len(words) - 1):
        if words[i] == "panel" and os.path.realpath(words[i - 1]) == me:
            return "lost" if words[i + 1] == "idle" else words[i + 1]  # idle: v59's name for it
    return None


def _is_mine(command):
    return _panel_arg(command) is not None


def _owned(commands):
    """Whether a Generic Monitor with these commands is sw's: every one it has
    runs this script with `panel`, or it has none. One with no command shows
    only "(genmon)": left over from setting one up by hand, so sw takes it."""
    return all(_is_mine(c) for c in commands if c.strip())


def panel_layout():
    """The panels in order, each as (panel id, [plugin ids]), sw's buttons in
    the order they sit on them, and the highest plugin id in use."""
    if not shutil.which("xfconf-query"):
        raise PanelError("no XFCE panel here")
    names = _xfq("-l").split()
    found = sorted(int(m.group(1)) for m in (re.fullmatch(r"/panels/panel-(\d+)/plugin-ids", n)
                                             for n in names) if m)
    listed = _xfq_get("/panels")  # an array of panel ids; older panels kept a count here
    order = [_int(v, -1) for v in listed] if isinstance(listed, list) else []
    panels = [(p, [_int(v, -1) for v in (_xfq_get("/panels/panel-%d/plugin-ids" % p) or [])])
              for p in [p for p in order if p in found] + [p for p in found if p not in order]]
    buttons = []
    for panel, pids in panels:
        for pid in pids:
            if _xfq_get("/plugins/plugin-%d" % pid) != "genmon":
                continue
            sources = _settings(pid)
            if _owned(s[0] for s in sources):
                buttons.append(Button(pid, panel, sources))
    all_pids = [_int(m.group(1), 0) for m in (re.fullmatch(r"/plugins/plugin-(\d+)", n) for n in names) if m]
    return panels, buttons, max(all_pids + [0])


def _configure(pid, command, period):
    """Point Generic Monitor item PID at COMMAND, run every PERIOD ms, in both of its formats."""
    base = "/plugins/plugin-%d/" % pid
    _xfq_set(base + "command", "string", command)
    _xfq_set(base + "use-label", "bool", "false")
    _xfq_set(base + "update-period", "int", str(period))
    path = _rc_file(pid)
    os.makedirs(os.path.dirname(path), exist_ok=True)
    write_atomic(path, ("Command=%s\nUseLabel=0\nText=\nUpdatePeriod=%d\n"
                        % (command, period)).encode("utf-8"))


def _backup_panel():
    """A copy of the panel's settings file, before sw changes it, keeping the
    newest PANEL_BACKUPS_KEPT; its path, or None."""
    base = os.environ.get("XDG_CONFIG_HOME") or os.environ["HOME"] + "/.config"
    src = base + "/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml"
    if not os.path.isfile(src):
        return None
    dst = "%s/.cache/sw-panel-backup-%s.xml" % (os.environ["HOME"], time.strftime("%Y%m%d-%H%M%S"))
    os.makedirs(os.path.dirname(dst), exist_ok=True)
    shutil.copyfile(src, dst)
    old = sorted(f for f in os.listdir(os.path.dirname(dst))
                 if f.startswith("sw-panel-backup-") and f.endswith(".xml"))
    for f in old[:-PANEL_BACKUPS_KEPT]:
        try:
            os.unlink(os.path.join(os.path.dirname(dst), f))
        except OSError:
            pass
    return dst


def _panel_procs():
    """This user's running panel processes: xfce4-panel, and the wrappers that
    run its plugins, any of which can write plugin settings as it exits."""
    uid, found = os.getuid(), []
    for d in os.listdir("/proc"):
        if not d.isdigit():
            continue
        p = "/proc/" + d
        try:
            if os.stat(p).st_uid != uid:
                continue
            stat = _read_bytes(p + "/stat")
            if stat[stat.rindex(b")") + 2:][:1] == b"Z":  # exited, not yet reaped
                continue
            comm = _read_bytes(p + "/comm").strip()
            if comm == b"xfce4-panel" or (comm.startswith(b"wrapper-")
                                         and b"xfce4/panel" in _read_bytes(p + "/cmdline")):
                found.append(int(d))
        except (OSError, ValueError):
            continue
    return found


def _stop_panel():
    """Quit the panel and wait until it and its plugins have exited. Returns
    whether one was running."""
    if not _panel_procs():
        return False
    if not os.environ.get("DISPLAY"):
        raise PanelError("no DISPLAY here, so sw couldn't start the panel again; run sw today in "
                         "a terminal in your XFCE session")
    try:
        subprocess.run(["xfce4-panel", "-q"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                       timeout=15)
    except (OSError, subprocess.TimeoutExpired):
        pass
    deadline = time.monotonic() + 10
    while _panel_procs():
        if time.monotonic() >= deadline:
            raise PanelError("the panel didn't quit within 10 seconds, so the buttons weren't "
                             "changed; if the panel is gone, start it with: xfce4-panel &")
        time.sleep(0.1)
    return True


def _start_panel():
    """Start the panel in its own session, so closing this terminal leaves it
    running. Returns whether it could be started."""
    try:
        subprocess.Popen(["xfce4-panel"], stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
                         stderr=subprocess.DEVNULL, start_new_session=True,
                         # sw holds Ctrl+C and kill here; the panel mustn't inherit that.
                         preexec_fn=lambda: signal.pthread_sigmask(signal.SIG_SETMASK, set()))
        return True
    except OSError:
        return False


def _button_arg(b):
    """What follows `panel` in button B's command: a slot number, a break kind, lost or report."""
    return next((a for a in (_panel_arg(c) for c, _, _ in b.sources) if a), None)


def _break_place(kind, breaks, layout, last, panels):
    """Where a missing KIND button (a break, the counter or the report) goes, as (panel,
    index): after the button before it in FIXED_KINDS, else before the one
    after it, else after LAST, the last task button, else at the end of the
    first panel."""
    i = FIXED_KINDS.index(kind)
    for k in reversed(FIXED_KINDS[:i]):
        if k in breaks:
            return breaks[k].panel, layout[breaks[k].panel].index(breaks[k].pid) + 1
    for k in FIXED_KINDS[i + 1:]:
        if k in breaks:
            return breaks[k].panel, layout[breaks[k].panel].index(breaks[k].pid)
    if last is not None:
        return last.panel, layout[last.panel].index(last.pid) + 1
    return panels[0][0], len(layout[panels[0][0]])


def panel_sync(slots):
    """Make sure the panel has at least SLOTS task buttons for this sw, numbered
    1, 2, ... in the order they sit, then the short, long and lunch break
    buttons, the counter and the report button. sw's existing buttons are renumbered;
    missing task buttons are added after the last task button, and the
    others beside each other or after the task buttons. Buttons are never removed;
    spare slots show nothing. The panel is stopped while its settings change,
    and only when something needs changing. Returns what was done."""
    if shutil.which("xfconf-query") and not genmon_installed():
        raise PanelError("the panel buttons need the Generic Monitor plugin; install it with: %s, "
                         "then run sw today again" % GENMON_INSTALL)
    panels, buttons, top = panel_layout()
    breaks, tasks = {}, []
    for b in buttons:
        kind = _button_arg(b)
        if kind in FIXED_KINDS and kind not in breaks:
            breaks[kind] = b
        else:
            tasks.append(b)
    todo = [(b.pid, str(n)) for n, b in enumerate(tasks, 1)] + [(b.pid, k) for k, b in breaks.items()]
    todo = [(pid, arg) for pid, arg in todo
            if not next(b for b in buttons if b.pid == pid).matches(sw_command("panel", arg), _period_ms(arg))]
    need = max(0, slots - len(tasks))
    missing = [k for k in FIXED_KINDS if k not in breaks
               and (break_length(k) if k in BREAK_KINDS else CFG.counter != "off" if k == "lost" else True)]
    if not todo and not need and not missing:
        return None
    if (need or missing) and not panels:
        raise PanelError("no XFCE panel to add buttons to")
    layout = {p: list(pids) for p, pids in panels}
    changed = set()
    pids = iter(range(top + 1, top + 1 + need + len(missing)))

    def add(panel, at, arg):
        pid = next(pids)
        _xfq_set("/plugins/plugin-%d" % pid, "string", "genmon")
        _configure(pid, sw_command("panel", arg), _period_ms(arg))
        layout[panel].insert(at, pid)
        changed.add(panel)
        return Button(pid, panel, [])

    # Ctrl+C, logout or kill waits until the panel is running again: ending
    # sw between stopping the panel and starting it would leave no panel.
    with held_signals():
        was_running = _stop_panel()
        added, came_back, started = [], False, False
        try:
            backup = _backup_panel()
            for pid, arg in todo:
                _configure(pid, sw_command("panel", arg), _period_ms(arg))
            if need:
                if tasks:
                    panel, at = tasks[-1].panel, layout[tasks[-1].panel].index(tasks[-1].pid) + 1
                elif breaks:
                    first = next(b for b in buttons if b in breaks.values())
                    panel, at = first.panel, layout[first.panel].index(first.pid)
                else:
                    panel, at = panels[0][0], len(layout[panels[0][0]])
                for k in range(need):
                    added.append(add(panel, at + k, str(len(tasks) + k + 1)))
            last = added[-1] if added else tasks[-1] if tasks else None
            for kind in missing:
                panel, at = _break_place(kind, breaks, layout, last, panels)
                breaks[kind] = add(panel, at, kind)
            for panel in changed:
                args = ["-p", "/panels/panel-%d/plugin-ids" % panel, "-n", "--force-array"]
                for pid in layout[panel]:
                    args += ["-t", "int", "-s", str(pid)]
                _xfq(*args)
        finally:
            # Whatever happened above, a panel sw stopped is started again.
            if was_running:
                came_back = bool(_panel_procs())
                if not came_back:
                    started = _start_panel()
    msg = []
    if todo:
        msg.append("renumbered %d %s" % (len(todo), "button" if len(todo) == 1 else "buttons"))
    if added:
        first = len(tasks) + 1
        msg.append("added %s to the panel" % (
            "task button %d" % first if len(added) == 1 else "task buttons %d-%d" % (first, first + len(added) - 1)))
    if missing:
        words = [k + " break" if k in BREAK_KINDS else "counter" if k == "lost" else "report" for k in missing]
        names = words[0] if len(words) == 1 else ", ".join(words[:-1]) + " and " + words[-1]
        msg.append("added the %s %s" % (names, "button" if len(words) == 1 else "buttons"))
    note = "; ".join(msg)
    if backup:
        note += " (panel settings backed up to %s)" % _tilde(backup)
    if came_back:
        note += ("; the panel started again on its own before sw had finished, so it may show "
                 "the old buttons: run sw today again")
    elif was_running and not started:
        note += "; sw couldn't start the panel again: start it with: xfce4-panel &"
    elif not was_running:
        note += "; the panel isn't running, so the buttons show when it next starts"
    return note


def refresh_buttons(only=None):
    """Redraw sw's buttons now instead of at their next tick, or with ONLY,
    a set of what follows `panel` in their commands, just those. One
    xfconf-query call finds them, then one redraw each, not waited for. Best
    effort: does nothing outside XFCE, and never fails the command that
    called it."""
    if IN_PANEL or not shutil.which("xfce4-panel"):
        return
    try:
        values = {}
        for line in _xfq("-l", "-v").split("\n"):
            parts = line.split(None, 1)
            if parts:
                values[parts[0]] = parts[1] if len(parts) > 1 else ""
        for name, kind in values.items():
            m = re.fullmatch(r"/plugins/plugin-(\d+)", name)
            if not m or kind != "genmon":
                continue
            pid = int(m.group(1))
            commands = [c for c in (values.get(name + "/command"), _rc_read(pid).get("Command"))
                        if c is not None]
            arg = next((a for a in map(_panel_arg, commands) if a), None)
            if arg is not None and arg != "report" and (only is None or arg in only):  # report: never changes
                subprocess.Popen(["xfce4-panel", "--plugin-event=genmon-%d:refresh:bool:true" % pid],
                                 stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
                                 stderr=subprocess.DEVNULL)
    except Exception:  # a redraw is a nicety; the change is already made
        pass


def read_tasks():
    """The task list, read from the work log now, in slot order."""
    read_config()
    return list(CFG.tasks)


def _slot(args):
    """The slot number when ARGS is just 1 to MAX_SLOTS, else None."""
    if len(args) == 1 and re.fullmatch(r"[1-9]", args[0]) and int(args[0]) <= MAX_SLOTS:
        return int(args[0])
    return None


def _task_names(args):
    """ARGS as task names, one per word; dies on a word that isn't one, has a
    space in it, or is given twice."""
    tags = []
    for a in args:
        if re.search(r"[ \t\n\v\f\r]", a.strip()):
            die("task names are one word: use %s, not '%s'" % (args_to_tag([a]), a))
        t = args_to_tag([a])
        if t == "-":
            die("'%s' isn't a task name" % a)
        if any(same_tag(t, x) for x in tags):
            die("%s is listed twice" % t)
        tags.append(t)
    return tags


def _new_task_list(args):
    """The list `sw today ARGS` asks for: ARGS itself, or with `add` or `remove`
    first, the current list changed by the rest. A name already there for add,
    or missing for remove, stops sw with the list unchanged: it is almost
    always a typo, and a quiet skip would hide it."""
    mode = args[0] if args[0] in ("add", "remove") else None
    names = _task_names(args[1:] if mode else args)
    if mode and not names:
        die("name a task: sw today %s email" % mode)
    if mode is None:
        tags = names
    else:
        current = read_tasks()
        for t in names:
            listed = any(same_tag(t, x) for x in current)
            if mode == "add" and listed:
                die("%s is already a task" % t)
            if mode == "remove" and not listed:
                die("%s isn't a task" % t)
        if mode == "add":
            tags = current + names
        else:
            tags = [x for x in current if not any(same_tag(x, t) for t in names)]
    if len(tags) > MAX_SLOTS:
        die("%d tasks at most; that would make %d" % (MAX_SLOTS, len(tags)))
    return tags


def _write_tasks(tags):
    set_config("tasks", tuple(tags))


def _rename_task(args):
    """`sw today rename OLD NEW`: rename a task on the list, today's sessions
    under it, and the running timer if it's that task. Earlier days keep the
    old name: a rename is a fix to today, and history is edited by hand."""
    if len(args) != 2:
        die("give the old name and the new one: sw today rename theolgy theology")
    if same_tag(args_to_tag([args[0]]), args_to_tag([args[1]])):
        die("that's the same name")
    old, new = _task_names(args)
    current = read_tasks()
    if not any(same_tag(old, x) for x in current):
        die("%s isn't a task" % old)
    if any(same_tag(new, x) for x in current):
        die("%s is already a task" % new)
    today = datetime.date.today().isoformat()

    def change():
        try:
            cur = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        lines = raw_lines()
        tasks = read_tasks()  # again, under the lock: another sw may have changed it
        if not any(same_tag(old, x) for x in tasks) or any(same_tag(new, x) for x in tasks):
            raise LogUnchanged("the task list changed meanwhile; see sw today")
        running = cur is not None and same_tag(cur.tag, old)
        if running:
            try:
                write_state(Running(new, cur.start, cur.boot, cur.slept, cur.block, cur.since))
            except OSError as e:
                raise LogUnchanged("can't write %s" % _describe(e, STATE_FILE))
            mark = "%s\t%d" % (old, cur.start)
            try:
                if _read_bytes(REMIND_FILE).decode("utf-8", "surrogateescape").strip() == mark:
                    write_atomic(REMIND_FILE, ("%s\t%d\n" % (new, cur.start)).encode("utf-8", "surrogateescape"))
            except OSError:
                pass  # at worst, one more reminder for this session
        b = read_break()
        if b is not None and b.resume is not None and same_tag(b.resume, old):
            b.resume = new
            try:
                write_break(b)  # the loop's break goes back to the new name
            except OSError:
                pass
        n, out = 0, []
        for line in lines:
            e = parse_entry(line)
            # A row at 00:00 holds only the evening before (split_at_midnight),
            # so it isn't today's to rename.
            if e is not None and e.date == today and e.hm != "00:00" and same_tag(e.tag, old):
                out.append("%s\t%s\t%d\t%s" % (e.date, e.hm, e.secs, new))
                n += 1
            else:
                out.append(line)
        # Today's rows and the task list are in one file: one write renames both.
        write_raw(with_setting(out, "tasks", tuple(new if same_tag(x, old) else x for x in tasks)))
        return n, running

    n, running = run_change(change, "%s not renamed" % old)
    done = ["%d %s today" % (n, "session" if n == 1 else "sessions")] if n else []
    if running:
        done.append("the running timer")
    say("renamed %s to %s%s" % (old, new, ": " + " and ".join(done) if done else ""))


def cmd_today(args):
    """`sw today [add|remove|rename] [TASK...]`: set, change or list the day's tasks, and make the panel match them."""
    if args and args[0] == "rename":
        _rename_task(args[1:])
    elif args:
        _write_tasks([] if args in (["-c"], ["--clear"]) else _new_task_list(args))
    tasks = read_tasks()
    if not tasks:
        say("no tasks; set them with: sw today deep email")
    for i, t in enumerate(tasks, 1):
        say("%d  %s" % (i, t))
    if args and shutil.which("xfconf-query"):  # no XFCE panel: nothing to match
        done = _sync_panel(len(tasks))
        if done:
            say(done)
    cur, b = _state_or_none(), running_break()
    if cur is not None and not any(same_tag(cur.tag, t) for t in tasks):
        warn("%s is still running, with no button now; sw stop stops it" % tag_label(cur.tag))
    elif cur is None and b is not None and b.resume is not None and not any(same_tag(b.resume, t) for t in tasks):
        warn("%s's loop starts it again at %s, with no button now; sw stop ends the loop"
             % (tag_label(b.resume), _at(b.end)))


def _sync_panel(slots, note=""):
    """panel_sync(SLOTS), then a redraw. What it did, None when nothing
    needed doing, or False when it failed, which is warned about, with NOTE
    after the reason, and notified."""
    done = False
    try:
        done = panel_sync(slots)
    except PanelError as e:
        warn("panel buttons unchanged: %s%s" % (e.args[0], note))
        notify("panel buttons unchanged: %s" % e.args[0])
    except OSError as e:
        warn("panel buttons unchanged: %s%s" % (_describe(e), note))
    refresh_buttons()
    return done


def cmd_refresh(args):
    """`sw refresh`: make the panel's buttons match the day's tasks, the three
    breaks, the counter and the report button, adding or renumbering any
    that don't, then redraw them."""
    if args:
        die("refresh takes no arguments")
    done = _sync_panel(len(read_tasks()))
    if done is False:
        sys.exit(1)
    say(done or "the panel buttons already match")


def _empty_slot(n):
    tool = "slot %d is empty\nset tasks with: sw today deep email" % n
    _write(sys.stdout, "<txt></txt><tool>%s</tool>\n" % _esc(tool))


def cmd_panel(args):
    """Print one panel item for XFCE's Generic Monitor, which runs this on
    its own every so often and shows what it prints: a task button (sw panel
    1 to 9), a break button (short, long, lunch), the counter (lost) or the
    report button (report).
    Always prints something: on any failure, ⚠ with the reason in its
    tooltip, as the panel shows nothing else and a missing item would hide
    the problem."""
    global IN_PANEL
    if args == ["report"]:
        # Its face never changes, so it reads nothing, and draws even when
        # the work log can't be read; a click then says why.
        _write(sys.stdout, "<txt>%s📊%s</txt><txtclick>%s</txtclick><tool>%s</tool>\n" % (
            _PAD, _PAD, sw_command("report"), _esc("build the report and open it in the browser")))
        return
    IN_PANEL = True
    sys.stderr = io.StringIO()  # for the tooltip: the panel never shows stderr
    tag = "-"
    arg = args[0] if len(args) == 1 else ""
    kind = "lost" if arg == "idle" else arg if arg in FIXED_KINDS else None
    slot = _slot(args)
    try:
        ensure_worklog()
        read_config()
        sync_logs()
        if kind is None and slot is None:
            raise ValueError("unknown item 'sw panel %s'; run sw refresh" % " ".join(args))
        if kind is None:
            if slot > len(CFG.tasks):
                _empty_slot(slot)
                return
            tag = CFG.tasks[slot - 1]
        msg = resolve_stale()
        if msg:
            notify(msg)
        cur = read_state()
        remind_once(cur)
        if kind == "lost":
            txt, tool = _lost_face()
        else:
            txt, tool = _break_face(kind) if kind else _panel_face(tag, cur)
    except (Exception, SystemExit) as e:
        reason = sys.stderr.getvalue().strip()
        if not reason:
            reason = e.args[0] if isinstance(e, (StateError, ValueError)) else _describe(e)
        name = kind if kind in (None, "lost") else kind + " break"
        txt = "%s⚠ %s%s" % (_PAD, _esc(name or tag_label(tag)), _PAD)
        tool = _esc("%s\nsw status in a terminal says more" % reason)
    if kind == "lost":
        click = sw_command("flip") if CFG.counter == "on" else None
    elif kind in BREAK_KINDS:
        click = sw_command("breakbutton", kind) if break_length(kind) is not None else None
    else:
        click = sw_command("toggle", "--", tag)
    _write(sys.stdout, "<txt>%s</txt>%s<tool>%s</tool>\n" % (
        txt, "<txtclick>%s</txtclick>" % click if click else "", tool))


# ---- mutating commands ----


def fill_gaps(mins, busy, now):
    """Where an added session of MINS minutes goes: into the gaps before NOW,
    the latest first, then each earlier one, and whatever is left just before
    the earliest busy time, if it fits after midnight; otherwise ValueError,
    with the minutes that would fit. BUSY is (start, end) pairs, the logged breaks
    among them; all times are minutes from the day's midnight, and NOW is
    at most 1440, that midnight's end. Gaps under
    MIN_GAP_MINS are rounding, so they're skipped. Returns (end, minutes)
    pieces, earliest first."""
    merged = []
    for a, b in sorted((a, min(b, now)) for a, b in busy if a < now):
        if merged and a <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], b)
        else:
            merged.append([a, b])
    pieces, end, left = [], now, mins
    for a, b in reversed(merged):
        if end - b >= MIN_GAP_MINS:
            take = min(left, end - b)
            pieces.append((end, take))
            left -= take
            if not left:
                return pieces[::-1]
        end = min(end, a)
    # What's left goes just before the earliest busy time, and must fit after
    # midnight: before it lies yesterday, whose sessions BUSY doesn't hold,
    # and a session that began yesterday evening already covers 00:00.
    if left > max(end, 0):
        raise ValueError(mins - left + max(end, 0))
    pieces.append((end, left))
    return pieces[::-1]


def _add_day(word):
    """The day WORD names for sw add: today, yesterday or a date written
    2026-12-03; None when it names none. Dies on a day still to come."""
    today = datetime.date.today()
    if word == "today":
        return today
    if word == "yesterday":
        return today - datetime.timedelta(days=1)
    if not _DATE_RE.fullmatch(word):
        return None
    try:
        day = datetime.date(int(word[0:4]), int(word[5:7]), int(word[8:10]))
    except ValueError:
        die("%s isn't a date" % word)
    if day > today:
        die("%s hasn't come yet" % word)
    return day


def cmd_add(args):
    """`sw add [DAY] DURATION [tag]`: log time that wasn't timed, into the lost
    time of today, or of an earlier DAY (see fill_gaps). DAY comes first, as
    no length looks like a day, so no tag is ever taken for one."""
    day = _add_day(args[0]) if args else None
    if day is not None:
        args = args[1:]
    day = day or datetime.date.today()
    if not args:
        die("say how long: sw add 1h30m deep, or sw add yesterday 1h30m deep")
    secs = parse_duration(args[0])
    if secs is None:
        die("%s isn't a length; use 90m, 1h30m or 5400s" % args[0])
    if secs < MIN_SESSION_SECS:
        die("%s is under a minute, which sw doesn't log" % args[0])
    if secs > 86400:
        die("%s is longer than a day" % args[0])
    tag = args_to_tag(args[1:])
    date = day.isoformat()
    rows = []

    def change():
        # Read under the lock, so a session logged meanwhile counts as busy.
        now = int(time.time())
        stamp = time.localtime(now)
        # Today fills up to now, a past day up to its midnight, both by the
        # clock, as rows are written.
        end_of = stamp.tm_hour * 60 + stamp.tm_min if day == datetime.date(*stamp[:3]) else 1440
        work, brks = day_entries(date)
        try:
            cur = read_state()
        except StateError as e:
            raise LogUnchanged(e.args[0])
        # A running session or break counts as the row it would be if it
        # ended now, its part on DATE only.
        live = [] if cur is None else [_running_entry(cur, now)]
        b = running_break(now)
        if b is not None:
            live.append(_break_entry(b, now))
        live = [e for e in split_at_midnight(live) if e.date == date]
        busy = [(_clock_mins(e.hm) - e.mins, _clock_mins(e.hm)) for e in work + brks + live]
        try:
            pieces = fill_gaps(round_mins(secs), busy, end_of)
        except ValueError as e:
            raise LogUnchanged("%s has only %s free that no session or break covers; add at most "
                               "that, or put the rest in by hand with sw edit"
                               % ("today, up to now," if end_of < 1440 else date, fmt_mins(e.args[0])))
        for end, m in pieces:
            # A row's time runs 00:00 to 23:59: one ending at midnight is
            # dated the next day at 00:00, which every figure counts on DATE.
            if end == 1440:
                rows.append(((day + datetime.timedelta(days=1)).isoformat(), "00:00", m * 60))
            else:
                rows.append((date, "%02d:%02d" % divmod(end, 60), m * 60))
        add_rows("%s\t%s\t%d\t%s" % (d, hm, s, tag) for d, hm, s in rows)

    run_change(change, "nothing added")
    for _, hm, s in rows:
        say("added %s" % said_session(date, hm, s, tag))
    say_day_total(date)


def _with_seconds(line):
    """LINE, a row typed in sw edit with its length as 1h30m, 90m or 90s, with
    that length in seconds, as the log keeps it; any other line as it is. A
    length needs its unit: a bare number is already seconds."""
    f = row_fields(line)
    if len(f) == 4 and not _DIGITS.fullmatch(f[2]) and (_DUR_HM.fullmatch(f[2]) or _DUR_ONE.fullmatch(f[2])):
        secs = parse_duration(f[2])
        out = "%s\t%s\t%d\t%s" % (f[0], f[1], secs or 0, f[3])
        if secs and parse_entry(out) is not None:
            return out
    return line


def _stray_line(lines):
    """What's wrong with the first line below the first row of LINES that's
    neither a row, a blank or comment line, nor a setting; None when there's
    none. A setting there is fine: the log moves it to the top."""
    head = next((i for i, line in enumerate(lines) if parse_entry(line) is not None), len(lines))
    keys = {k[0].lower(): k for k in CONFIG_KEYS}
    seen = {}
    for n, line in enumerate(lines, 1):
        text = line.split("#", 1)[0].strip()
        if not text or parse_entry(line) is not None:
            continue
        key, sep, value = text.partition(":")
        k = keys.get(key.strip().lower())
        if n <= head:  # the settings above the rows, which parse_settings has read
            seen.setdefault(k[0], n)
            continue
        if not (sep and k and _read_value(k[2], value.strip())):
            return ("line %d: '%s' isn't a log row (date, end time, length, tag) or a setting"
                    % (n, line.strip()))
        if k[0] in seen:
            return "line %d: %s is set twice; delete line %d or %d" % (n, k[0], seen[k[0]], n)
        seen[k[0]] = n
    return None


def _editor():
    """The editor command to run, as a list: $VISUAL, then $EDITOR, then the
    system's `editor`, nano or vi; None when there's none."""
    for cmd in (os.environ.get("VISUAL"), os.environ.get("EDITOR")):
        if cmd and cmd.strip():
            try:
                words = shlex.split(cmd)
            except ValueError:
                continue
            if words and shutil.which(words[0]):
                return words
    return next(([e] for e in ("editor", "nano", "vi") if shutil.which(e)), None)


def cmd_edit(args):
    """`sw edit`: open the work log, settings and rows, in an editor, and
    save it back. The edit is made on a copy, so a row a timer logs meanwhile
    (a pomodoro ending, say) is kept, not overwritten. A row's length can be
    typed as 1h30m, 90m or 90s; it's saved in seconds. Nothing is saved, and
    the copy is kept, when a setting can't be read or sw changed a line,
    removed one, or added anything but a row meanwhile."""
    if args:
        die("edit takes no arguments")
    import collections
    open_tty()
    editor = _editor()
    if editor is None:
        die("no editor found; set one with: export EDITOR=nano")
    try:
        before = raw_lines()
    except LogUnchanged as e:
        die(e.args[0])
    d = os.path.dirname(RAW_LOG) or "."
    fd, tmp = tempfile.mkstemp(prefix=".stopwatch.edit.", dir=d)
    with os.fdopen(fd, "wb") as f:
        f.write("".join(line + "\n" for line in before).encode("utf-8", "surrogateescape"))
    # Ctrl+C meant for a GUI editor mustn't end sw under it and lose the
    # edit. A handler, unlike SIG_IGN, is reset in the editor, so Ctrl+C
    # still works there.
    old = signal.signal(signal.SIGINT, lambda *_: None)
    try:
        subprocess.run(editor + [tmp], check=False)
    except OSError as e:
        os.unlink(tmp)
        die("can't run %s: %s" % (editor[0], _describe(e)))
    finally:
        signal.signal(signal.SIGINT, old)
    after = [_with_seconds(line) for line in _lines(_read_bytes(tmp).decode("utf-8", "surrogateescape"))]
    if after == before:
        os.unlink(tmp)
        say("no changes")
        return
    # Every line has to read as the log will hold it: a line below the rows
    # that isn't a row or a setting would end up among the settings, and
    # every command after the save would stop on it.
    err = parse_settings(after) or _stray_line(after) or parse_settings(ordered_raw(after))
    if err:
        die("not saved: %s. Your edit is kept in %s" % (err, _tilde(tmp)))

    # Blank lines aren't compared: sw rewrites them on every write, and they
    # hold nothing to lose.
    lines = lambda ls: collections.Counter(line for line in ls if not is_blank(line))

    def change():
        now = raw_lines()
        added = list((lines(now) - lines(before)).elements())
        # Only new rows can be merged in: a setting sw wrote meanwhile (sw
        # today, sw mode) would clash with yours, or appear twice.
        if lines(before) - lines(now) or any(parse_entry(line) is None for line in added):
            raise LogUnchanged("sw changed the log while you edited it, so your edit wasn't "
                               "saved; it's kept in %s" % tmp)
        write_raw(after + added)
        return len(added)

    added = run_change(change, "log unchanged")
    os.unlink(tmp)
    say("saved%s" % (
        "" if not added else ", with %d %s logged while you edited" % (added, "row" if added == 1 else "rows")))
    if shutil.which("xfconf-query"):  # the task list may have changed
        done = _sync_panel(len(CFG.tasks))
        if done:
            say(done)


# ---- help and version ----


def show_help():
    _write(sys.stdout, HELP_TEXT)


def version_line():
    """Line 2 of this file (`# sw, vN`) without the `# `: the single source for
    the version, so the header and `sw version` can't drift."""
    try:
        with open(os.path.realpath(__file__), "rb") as f:
            f.readline()
            line = f.readline().decode("utf-8", "replace").rstrip("\n")
    except OSError:
        return ""
    return line[2:] if line.startswith("# ") else ""


# ---- dispatch ----


def _expand(path):
    """PATH with a leading ~ as the home folder."""
    return os.path.expanduser(path)


def _init_paths():
    """Set the file paths from HOME and the XDG cache folder."""
    global RAW_LOG, CACHE_DIR, STATE_FILE, REMIND_FILE, BREAK_FILE, VIEW_FILE, LOCK_DIR, LOCK_FILE
    global LOCK_DIR_IS_FALLBACK
    home = os.environ.get("HOME")
    if not home:
        die("HOME is not set")
    RAW_LOG = _expand(WORKLOG)
    CACHE_DIR = os.path.join(os.environ.get("XDG_CACHE_HOME") or home + "/.cache", "sw")
    STATE_FILE = home + "/.stopwatch_running"
    REMIND_FILE = home + "/.stopwatch_reminded"
    BREAK_FILE = home + "/.stopwatch_break"
    VIEW_FILE = os.path.join(CACHE_DIR, "counter-view")
    # Never /tmp: a lock file another account can create first would block
    # every change. Only this user can write under ~/.cache.
    runtime = os.environ.get("XDG_RUNTIME_DIR")
    LOCK_DIR_IS_FALLBACK = not runtime
    LOCK_DIR = runtime or home + "/.cache"
    LOCK_FILE = "%s/sw-%d.lock" % (LOCK_DIR, os.getuid())


def sync_logs():
    """Put the work log back in order after a hand edit that left a row out
    of place (see raw_in_order). Best effort: a problem shows up on the next
    change that logs something."""
    if raw_in_order():
        return
    fd = acquire_lock(wait=False)
    if fd is None:
        return
    try:
        with held_signals():
            lines = raw_lines()
            if ordered_raw(lines) != lines:
                write_raw(lines)
    except LogUnchanged as e:
        warn("%s; sw tries again next time" % e.args[0])
    finally:
        os.close(fd)


def _stderr_is_tty():
    try:
        return os.isatty(2)
    except OSError:
        return False


def main(argv):
    """Run one sw command; returns the exit status."""
    global NOTICES
    # Ctrl+C outside a timer, and a closed pipe, end the program quietly as they
    # would a shell tool, instead of raising a Python traceback.
    signal.signal(signal.SIGINT, signal.SIG_DFL)
    signal.signal(signal.SIGPIPE, signal.SIG_DFL)
    for stream in (sys.stdout, sys.stderr):
        if stream is not None:
            stream.reconfigure(encoding="utf-8", errors="surrogateescape")
    try:
        locale.setlocale(locale.LC_TIME, "")  # month names follow LC_TIME, as date(1) does
    except locale.Error:
        pass
    _init_paths()

    if argv and argv[0] in FLAGS:
        argv = FLAGS[argv[0]] + argv[1:]
    first = argv[0] if argv else "status"
    # help and version work even when the config is broken, so you can read how to fix it.
    if first in ("help", "-h", "--help"):
        show_help()
        return 0
    if first in ("version", "--version"):
        say(version_line())
        return 0
    # The panel reads the settings itself, so a problem shows on the button.
    if first == "panel":
        cmd_panel(argv[1:])
        return 0
    # A click, a keyboard shortcut or a tender has no terminal: say what went
    # wrong in a desktop notification instead.
    if not _stderr_is_tty() and first in ("stop", "toggle", "breakbutton", "flip", "report", "tend"):
        NOTICES = []

    try:
        try:
            ensure_worklog()
            read_config()
        except SystemExit:
            # A tender has no one to stop for: with a line it can't read it
            # keeps the defaults, so its timer still ends and chimes on time.
            if first != "tend":
                raise
        if first == "tend":
            cmd_tend(argv[1:])
            return 0
        sync_logs()
        commands = {
            "add": cmd_add, "break": cmd_break, "stop": cmd_stop, "toggle": cmd_toggle,
            "status": cmd_status, "mode": cmd_mode, "today": cmd_today, "sound": cmd_sound,
            "breakbutton": cmd_breakbutton, "refresh": cmd_refresh, "edit": cmd_edit,
            "report": cmd_report, "line": cmd_line, "flip": cmd_flip,
        }
        if first == "--":
            # `--` ends subcommand matching, so tags named like subcommands stay reachable.
            run_stopwatch(args_to_tag(argv[1:]))
        elif first in commands:
            commands[first](argv[1:])
        elif first == "pomo":
            run_pomodoro(args_to_tag(argv[1:]))
        elif _slot([first]) and len(argv) == 1:
            cmd_slot(_slot([first]))
        elif first.startswith("-"):
            die("unknown flag: %s; see sw help" % first)
        else:
            # Default: stopwatch, every argument a tag word.
            run_stopwatch(args_to_tag(argv))
    finally:
        if NOTICES:
            notify("\n".join(NOTICES))
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))

````