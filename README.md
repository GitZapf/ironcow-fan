# ironcow-fan

Chassis fan control for the YXK Iron Cow Zero1 (RK3568) running Armbian. Sets fan speed from hard-drive temperature.

The board boots with the fan at a fixed 70% (PWM 178). The fan cools the drive bays, so this sets it from the hottest drive instead of the CPU.

## Behavior

| Hottest awake drive | PWM |
|---|---|
| ≤ 35 °C, or all drives asleep | 90 (35%) |
| 35–45 °C | linear 90 → 255 |
| ≥ 45 °C | 255 (100%) |
| No drive readable | 178 (70%) |
| A drive stops answering | at least 178 |
| CPU ≥ 75 °C | at least 178 |

- Reads SMART attribute 194 (Temperature_Celsius), else 190, with `smartctl -n standby`. Sleeping drives are skipped, not woken.
- A drive counts as not answering if it takes longer than 20 s, or gave a temperature earlier and now does not. Devices that never give one (USB sticks) are ignored.
- Reads the fan's current PWM on each check and corrects it if something else changed it.
- Checks every 60 s. Increases apply at once; decreases are limited to 15 per check.
- Logs each change to the journal.
- On stop, sets the fan back to 178.

## Requirements

- Iron Cow Zero1 with an Armbian build that exposes the fan as `pwm-fan` (`/sys/devices/platform/pwm-fan/hwmon/hwmon*/pwm1`, or a hwmon device named `pwmfan`)
- `smartmontools`
- bash, systemd

## Install

As root:

```
install -m 755 ironcow-fan /usr/local/sbin/ironcow-fan
install -m 644 ironcow-fan.service /etc/systemd/system/ironcow-fan.service
install -m 644 ironcow-fan.default /etc/default/ironcow-fan
ironcow-fan --once
systemctl daemon-reload
systemctl enable --now ironcow-fan
```

`ironcow-fan --once` prints the readings and the PWM it would set, and changes nothing.

## Settings

`/etc/default/ironcow-fan`. Restart after editing: `systemctl restart ironcow-fan`.

| Setting | Default | |
|---|---|---|
| `MIN_PWM` | 90 | Fan speed with cool or sleeping drives (0–255) |
| `MAX_PWM` | 255 | |
| `FALLBACK_PWM` | 178 | Used when no drive can be read; minimum when a drive stops answering |
| `T_LOW` | 35 | Drive °C at or below which the fan runs at `MIN_PWM` |
| `T_HIGH` | 45 | Drive °C at or above which the fan runs at `MAX_PWM` |
| `CPU_HOT` | 75 | CPU °C at or above which the fan runs at least `FALLBACK_PWM` |
| `INTERVAL` | 60 | Seconds between checks |
| `STEP_DOWN` | 15 | Max PWM decrease per check |
| `SMART_TIMEOUT` | 20 | Seconds to wait for one drive to answer |

If the fan stops at `MIN_PWM`, raise it. If drives never spin down, raise `INTERVAL`.

## Log

```
journalctl -u ironcow-fan -f
```

## License

MIT
