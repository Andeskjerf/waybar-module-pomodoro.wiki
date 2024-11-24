# Alarms

If you want an alarm to play whenever the timer completes a cycle, read on.

 - [Mako](#mako)
 - [Dunst](#mako)

#### Example script
```bash
#!/bin/bash

mplayer /usr/share/sounds/freedesktop/stereo/alarm-clock-elapsed.oga
```

## Mako
thanks, khushal-banks!

`~/.config/mako/config`
```
[summary=Pomodoro]
font=Fira Code 12
border-color=#f38ba8
text-color=#f38ba8
default-timeout=20000
group-by=summary
anchor=top-center
on-notify=exec mplayer /usr/share/sounds/freedesktop/stereo/alarm-clock-elapsed.oga
```

## Dunst
`~/.config/dunst/dunstrc`
```
[waybar-module-pomodoro]
    summary = "Pomodoro"
    script = "~/.dotfiles/script/alarm.sh"
```
