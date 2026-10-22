# Debugging and diagnostics

Two things you can attach to an issue: a **diagnostics report** (a snapshot of
what the integration currently knows) and a **debug log** (a recording of
what it did over time). You need the log when the snapshot looks fine but
something still misbehaves, or when the integration fails before there's
anything to snapshot.

## Which one do I need?

| What you're seeing | What to attach |
| --- | --- |
| A meter is missing from Home Assistant entirely | Debug log — see [Why a meter might be missing](#why-a-meter-might-be-missing) |
| A meter has the wrong name, unit or number of decimals | Diagnostics |
| A sensor shows the wrong value, or stopped updating | Diagnostics |
| A warning about a meter "reporting a decrease" | Neither — see [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability#a-sensor-stopped-updating-with-a-warning-in-the-log) |
| Setup fails, or the integration keeps asking you to log in again | Debug log |
| The integration fails to start after a Home Assistant update | Debug log |
| Any other warning you don't understand | Debug log, plus the warning itself |
| Anything you can't categorise | Both |

## Downloading diagnostics

**Settings** → **Devices & services** → **Brunata** → three-dot menu →
**Download diagnostics**. The same button on an individual device produces
the identical report — there's one report for the whole account.

It contains your Home Assistant/OS/Python versions, other installed custom
integrations, whether the last update succeeded, Brunata's full lookup
tables, whether tokens are currently held (yes/no only), and one entry per
meter with every field the integration holds for it: ID, number, name, type
(both Brunata's numeric code and the name it resolves to), unit, latest
value, reading date, full reading timestamp, placement, mounting date,
decimals, transmitting status and allocation unit.

**Your email, password and meter numbers are redacted automatically.** Room
labels and readings are not — have a look at the file first if you'd rather
not publish them.

## Enabling debug logging

**Settings** → **Devices & services** → **Brunata** → three-dot menu →
**Enable debug logging** → reproduce the problem → same menu → **Disable
debug logging**. Home Assistant then offers a log file for download, covering
everything logged while it was on — including other integrations, not just
Brunata's.

> [!NOTE]
> **Nothing is logged between updates.** The integration only writes to the
> log when it polls Brunata, once an hour. Turning debug logging on right
> after a poll means the log stays silent for most of the next hour — that's
> expected, not a fault.

To force an update immediately instead of waiting: **Settings** → **Tools**
→ **Actions** → **Home Assistant Core Integration: Update entity** → pick any
Brunata sensor → **Perform action**. Within a second or two you should see:

```
DEBUG (MainThread) [custom_components.brunata.api.parse] Brunata returned 8 raw item(s)
DEBUG (MainThread) [custom_components.brunata.api.parse] Item 0: meterId=7822806 meterType=2 unit='8' decimals=3 transmitting=True value=151.037 latestReadingDate='2026-10-21T16:53:00+02:00'
DEBUG (MainThread) [custom_components.brunata.api.parse] Parsed 8 meters from Brunata
DEBUG (MainThread) [custom_components.brunata] Finished fetching brunata data in 0.243 seconds (success: True)
```

If you see those, debug logging is working — now reproduce whatever you were
investigating.

### Why a meter might be missing

Compare the two counts above: `Brunata returned 8 raw item(s)` vs. `Parsed 8
meters from Brunata`. When they match, every meter became a sensor. When the
second number is lower, each skipped meter is named on its own line:

```
INFO (MainThread) [custom_components.brunata.api.parse] Meter 9912345 has meterType 7,
which this integration does not support, so no entity is created for it.
Supported types are [1, 2, 5, 6]. If this meter measures consumption you expected
to see in Home Assistant, please report it at
https://github.com/MSL-DA/brunata_online/issues with this line and what the
meter physically measures — the log can give the code, but only you can say
what the box on the wall is.
```

The integration only creates entities for meter types it has confirmed on a
real account: `1` (heat cost allocator), `2` (water), `5` (electricity) and
`6` (heat meter). Anything else is skipped rather than guessed at.

This line is logged at INFO, once per meter per restart. Home Assistant's
default log level is `warning`, so it does **not** appear in your normal log —
you only see it with debug logging switched on.

If a meter you expect is missing, open an
[issue](https://github.com/MSL-DA/brunata_online/issues) with that line and
what the meter physically is. Note that a skipped meter won't appear in a
diagnostics report — it's dropped before that snapshot is built, so the debug
log is the only place it shows up.

### What the debug log contains

No password, token or email is ever logged. Meter IDs, meter types, raw unit
indexes and readings are — a meter number appears only in the line logged
when that meter is replaced. Download the full log from **Settings** →
**System** → **Logs** → **Download logs**.

## Reporting a problem

Open an issue at
[MSL-DA/brunata_online/issues](https://github.com/MSL-DA/brunata_online/issues)
with what you expected vs. what happened, your Home Assistant and integration
versions, the diagnostics report and/or debug log, and whether it used to
work. Issues are public — check attached files before uploading.
