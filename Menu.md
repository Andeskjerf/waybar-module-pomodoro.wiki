# Is there a menu I can use?

courtesy of khusal-banks

No, but you can add one using waybar.

## Create directory & files

Add the following xml to `~/.config/waybar/menus/waybar-module-pomodoro.xml`

```bash
mkdir -p ~/.config/waybar/menus
touch ~/.config/waybar/menus/waybar-module-pomodoro.xml
```

Open it in your favorite editor and add the following

```
<?xml version="1.0" encoding="UTF-8"?>
<interface>
    <object class="GtkMenu" id="menu">
        < -- the entries you want to add -- >
    </object>
</interface>
```

## Adding entries

One child adds a single entry, so if you want an entry to toggle the timer, you'd add

```
<child>
    <object class="GtkMenuItem" id="toggle">
        <property name="label"> Toggle</property>
    </object>
</child>
```

Or if you want one to set a different timer state,

```
<child>
    <object class="GtkMenuItem" id="timer01">
        <property name="label">timer01  30-10-20</property>
    </object>
</child>
```

## Making the entries do things

You need to update your waybar config to make use of the new menu you've added.

```
"custom/pomodoro": {
    "format": "{}",
    "return-type": "json",
    "exec": "waybar-module-pomodoro",
    "on-click": "waybar-module-pomodoro toggle",
    "menu": "on-click-right",
    "menu-file": "~/.config/waybar/menus/waybar-module-pomodoro.xml",
    "menu-actions": {
        "toggle": "waybar-module-pomodoro toggle",
        "timer01": "waybar-module-pomodoro set-work 30 set-short 10 set-long 20",
    },
},
```

If you added the two entries above, then this is how you'd call them from the module. As long as the menu-action name is the same as the id of the entry you added, then it should work.
