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

## Total for all heat cost allocators

From version 1.6.6, an account with heat cost allocators also gets a
**Heat cost allocators** device with one sensor, **Total consumption**. It
adds up the consumption of all heat cost allocators on the account. Water,
electricity and heat meters are not included.

- It starts at **0** when it is created and only ever increases. Each meter's
  first reading is only its starting point; after that, every increase is
  added.
- The annual reset of a heat cost allocator does not make it fall. When a
  meter resets or is replaced, its new value is added as consumption.
- It only counts readings that the meter's own sensor accepted. A rejected
  reading (see [Sensor availability](Sensor-availability#a-sensor-stopped-updating-with-a-warning-in-the-log))
  is not counted.
- A heat cost allocator that reports in a different unit from the others is
  left out, with a warning in the log.
- The device cannot be deleted while the account has heat cost allocators.

Like the individual heat cost allocators, it cannot be added to the Energy
dashboard.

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
| Heat meter | ✅ Yes |

Heat cost allocators, and their *Total consumption* sensor, still work as
normal sensors — history graphs, statistics, automations — they just can't be
added as an Energy dashboard source.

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
