# Sensor availability

Brunata sensors stay **available** even when a poll fails — they hold their
last known value instead of going unavailable. A sensor sitting on the same
value for hours or days is therefore normal, not broken.

---

## When a sensor *is* unavailable

| Situation | Why |
|---|---|
| The meter has never reported a reading | Nothing to show yet — resolves itself once Brunata sends one |
| The meter has been dismounted | Brunata drops it from the payload. Meters are replaced every 8–10 years, so this is rare — if a sensor goes unavailable and stays that way, check whether the meter was replaced |

A failed poll is never the cause of either — see the table further down for
what a real outage looks like.

---

## Why a failed poll doesn't make sensors unavailable

Brunata sensors feed Home Assistant's Long Term Statistics — the data behind
the Energy dashboard and long-range history. If a sensor goes `unavailable`,
no statistics are recorded for that gap, and **it can't be filled in
afterwards**. A Brunata outage of a few hours would otherwise leave a
permanent hole in a dataset meant to span years. Holding the last known value
costs nothing by comparison.

---

## A sensor stopped updating, with a warning in the log

Meter readings should only go up. A drop is only accepted if it's a real
meter replacement or a heat cost allocator's reset on 1 January (which can be
reported days or weeks late — that's normal). Any other drop is rejected to
protect your statistics, and logged once:

```
Meter 12345 reported a decrease (312.5 -> 0.4 on 2026-11-10) that is neither a
replacement nor an annual reset — keeping the previous value. If the meter
really was reset, check it in Brunata Online.
```

**What to do:** check the reading in Brunata Online. If it matches the low
value, it was a genuine reset the integration missed — please [open an
issue](https://github.com/MSL-DA/brunata_online/issues) with the log line. If
Brunata still shows the high value, the integration did the right thing.

---

## Telling stale data from fresh data

Every sensor carries these attributes:

| Attribute | What it is |
|---|---|
| `reading_date` | The date of the last reading Brunata returned |
| `placement` | The label you set on the meter in Brunata Online |
| `transmitting` | Whether Brunata considers the meter to be reporting |

If the sensor value looks normal but `reading_date` has stopped advancing,
the data is stale. Check it under **Settings → Tools → States**, or add it to
a card:

```yaml
type: entities
entities:
  - entity: sensor.YOUR_METER_consumption
    type: attribute
    attribute: reading_date
    name: Last reading
```

> [!NOTE]
> **Finding your entity ID**
>
> Home Assistant builds it from the device name, so it follows the placement
> label: a meter shown as `Water - Bathroom (Cold)` becomes
> `sensor.water_bathroom_cold_consumption`. Look yours up under **Settings →
> Tools → States** rather than guessing — the ID is fixed when the entity is
> first created and doesn't change if you rename the meter later.

### Alerting on stale data

Use a template sensor on `reading_date` rather than on availability:

```yaml
template:
  - binary_sensor:
      - name: "Brunata readings stale"
        state: >
          {% set last = state_attr('sensor.YOUR_METER_consumption',
                                   'reading_date') %}
          {{ last is not none and
             (now().date() - (last | as_datetime).date()).days > 7 }}
```

The `is not none` check matters: a meter that has never reported has no
`reading_date`, and the template would otherwise error. Adjust the threshold
to your meter — heat cost allocators and water meters can report only every
few days, so too short a threshold gives false alarms.

The `transmitting` attribute is Brunata's own view of whether the meter is
reporting, and usually goes stale before the date does.

---

## What a real outage looks like

A failed poll is logged, not surfaced as unavailability — see
[Debugging](Debugging) for how to enable debug logging and read it.

| Situation | Behaviour |
|---|---|
| Cannot reach Brunata | Last known values are kept, sensors stay available |
| Brunata returns an error | The update is marked failed; values are still held |
| A meter is dismounted | That sensor goes unavailable; the rest are unaffected |
| Credentials no longer accepted | Home Assistant prompts you to re-authenticate |

Only the last one requires action from you.

---

## Related

- [Why consumption graphs show 0 right after setup](Using-the-sensors)
- [Which meters work in the Energy dashboard](Using-the-sensors)
- [Debugging: diagnostics report vs. debug log](Debugging)
