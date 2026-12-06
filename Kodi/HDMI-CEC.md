# HDMI-CEC

HDMI-CEC, also marketed by vendors like Samsung under names like, e.g., "Anynet+", allows you to control Kodi from your TV remote control.

Unfortunately, with some versions of LibreELEC, this requires you to select "Kodi" from the TV menu "Anynet+" each time after a cold boot.

![image](https://user-images.githubusercontent.com/2480569/192144726-7bd02303-9230-4806-9c52-63d78c70d6a9.png)

Workaround: Execute the command `cec-ctl --to 0 --active-source phys-addr=1.0.0.0` __after__ Kodi has already been started.

```
cat >> ~/.config/autostart.sh <<\EOF

# In a few seconds, when Kodi is hopefully already running,
# make the Samsung TV control Kodi via HDMI-CEC
( sleep 15 &&  cec-ctl --to 0 --active-source phys-addr=1.0.0.0 ) &
# FIXME: Find a way to execute a script when Kodi is running
# instead of before Kodi is started
EOF
chmod +x ~/.config/autostart.sh
```

This has been tested successfully on `LibreELEC (community): nightly-20220918-bb49fdc (AMLGX.arm)` with kernel `Linux LibreELEC 5.19.0 #1 SMP PREEMPT Sun Sep 18 15:13:27 UTC 2022 aarch64 GNU/Linux` running on a X96.

Alternatively, the same effect also be achieved with systemd:

```
cat > /storage/.config/system.d/cecfix.service <<\EOF
[Unit]
Description=Make CEC work on LibreELEC
After=kodi.service
Requires=kodi.service

[Install]
WantedBy=kodi.service

[Service]
Type=oneshot
RemainAfterExit=true
ExecStartPre=/usr/bin/sleep 15
ExecStart=/usr/bin/cec-ctl --to 0 --active-source phys-addr=1.0.0.0
EOF

systemctl enable cecfix
systemctl start cecfix
# Created symlink /storage/.config/system.d/kodi.service.wants/cecfix.service → /storage/.config/system.d/cecfix.service.
```

__CoreELEC__ seems to be missing the needed `cec-ctl` command. It is unclear whether the same effect can be achieved using `cec-client` and if so, how. Please let us know.

## Android HDMI-CEC remote: short presses act as long presses

### Symptom

When the box is controlled with the TV remote over HDMI-CEC, short presses are often treated as long presses. Example: OK opens a context menu instead of selecting.

### Cause

Android decides between a short and a long press by how long the key is held, compared with the long-press delay (`long_press_timeout`). Two timings get in the way:

- **Late release:** the box's CEC driver sometimes delivers the "key released" message late, so a short press looks longer than it was. If the long-press delay is shorter than this delay, short presses become long presses.
- **Hold limit:** many TVs send only one "pressed" message while a key is held, with no repeats. After a fixed time without a repeat, Android releases the key on its own. If the long-press delay is longer than this, a long press is impossible.

The long-press delay must therefore lie between these two values. Both depend on the box and the TV, so you have to measure them on your own setup. There is no single correct number. The window can be narrow (on an X96mini: 506 to 552 ms).

### Requirements

- On the box, enable Developer options (Settings > About > press "Build" 7 times), then enable USB debugging or network debugging.
- Connect from a computer:

  ```
  adb connect <box-ip>:5555
  ```

  Confirm the prompt on the TV if one appears. No root is needed.

### Step 1: measuring tool

This command lists the last few key presses and how long Android saw each key held, in milliseconds:

```
adb shell dumpsys input | grep -A11 RecentQueue | grep KeyEvent | sed -E 's/.*action=([A-Z]+).*keyCode=([0-9]+).*age=([0-9.]+)ms.*/\1 \2 \3/' | awk '$1=="DOWN"{k=$2;a=$3} $1=="UP"&&$2==k{printf "key %s held %.0f ms\n",k,a-$3}'
```

Android only keeps the last 10 key events (5 presses), so run the command right after each round of presses.

### Step 2: measure the late release

Press Down on the TV remote 5 times, short and crisp, with a pause of about 2 s between presses. Then run the command. Example:

```
key 20 held 3 ms
key 20 held 502 ms
key 20 held 6 ms
key 20 held 506 ms
key 20 held 2 ms
```

Repeat this two or three times. Note the **largest** value. Here: 506 ms. This is the lower limit.

### Step 3: measure the hold limit

Hold OK on the TV remote for about 2 s, let go, and wait 3 s. Do this 3 times, then run the command. Example:

```
key 23 held 552 ms
key 23 held 552 ms
key 23 held 552 ms
```

- All values the same and well below 2 s: the TV sends no repeats and Android ends every hold at that time. Note the **smallest** value. Here: 552 ms. This is the upper limit.
- Values of about 2 s (roughly as long as you held the key): your TV sends repeats, so there is no upper limit. Any value comfortably above the lower limit works, for example lower limit + 200 ms.

### Step 4: set the value

Take the midpoint between the two limits. Example: (506 + 552) / 2 = 529, so 530 ms:

```
adb shell settings put secure long_press_timeout 530
```

Check it:

```
adb shell settings get secure long_press_timeout
```

The change takes effect immediately, without a reboot, and persists across reboots. A factory reset undoes it.

### Step 5: test

- Short presses: OK selects without opening a context menu.
- Holding OK: the long-press action happens after about half a second.

If short presses still sometimes become long presses, repeat step 2 and raise the value. If long presses do not work, repeat step 3 and lower the value. If the lower limit is above the upper limit, no value works for both on this hardware.

To revert to the original value (400 ms on the X96mini):

```
adb shell settings put secure long_press_timeout 400
```

### Notes

- The Settings menu (Accessibility > "Touch & hold delay") only offers 400, 1000 and 1500 ms. These rarely fit the window. Use adb.
- Measured on an X96mini (Allwinner H313, Android 10): late release up to 506 ms, hold limit 552 ms, working value 530 ms.
(400 ms, the value that caused the problem), Medium (1000 ms) and Long (1500 ms). Medium also fixes it, but a deliberate long press then needs a full second of holding. With adb you can pick 750 ms exactly.

The setting stays after a reboot.
