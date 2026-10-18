# Using the sensors in Home Assistant

Each Brunata meter is a device with two sensors:

| Sensor | What it shows |
|---|---|
| **Consumption** | The **cumulative reading** — the same number as on the physical meter, not a per-period usage value. Home Assistant calculates hourly/daily/monthly consumption from that number automatically. |
| **Latest reading** | When Brunata's latest reading was taken, including the time. Listed under *Diagnostic* on the device page. See [Sensor availability](Sensor-availability#telling-stale-data-from-fresh-data). |

That is why the integration page shows two entities per meter.

The integration checks Brunata once an hour, but Brunata doesn't necessarily
have new data every hour — how often depends on your building's metering
setup. A flat value between updates is normal, not a fault.

---

## Graph shows 0 right after setup?

Not a bug. Consumption graphs (including the Energy dashboard) show the
*difference* between two readings. Right after setup there's only one reading,
so there's nothing to subtract yet. The sensor itself already shows the
correct value — the graph fills in once Brunata delivers a second reading.

---

## Which sensors work in the Energy dashboard

| Meter type | Works in Energy dashboard? |
|---|---|
| Water | ✅ Yes |
| Electricity | ✅ Yes |
| Heat cost allocator | ❌ No — Brunata reports these in unitless "allocation units", not kWh or m³ |
| Heat meter | ✅ Yes — add it under *Gas consumption* |

Heat cost allocators still work as normal sensors — history graphs,
statistics, automations — they just can't be added as an Energy dashboard
source.

**To add a water, electricity or heat meter:** **Settings** → **Dashboards** →
**Energy** → **Add** under *Water consumption*, *Electricity grid* or *Gas
consumption* → select the Brunata sensor → **Save**.

---

## Using any meter outside the Energy dashboard

Every Brunata sensor works like any other Home Assistant sensor: add it to a
**History** or **Statistics graph** card, an **Entities** or **Gauge** card,
or use it in automations and templates. All sensors are recorded as long-term
statistics regardless of Energy dashboard status.

---

Sensor not updating, or a warning in the log about a rejected reading? See
[Sensor availability](Sensor-availability).
