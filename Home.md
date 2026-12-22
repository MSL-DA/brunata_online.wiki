# Brunata Online — Wiki

A custom Home Assistant integration for **Brunata Online** accounts — track water meters, heat cost allocators, electricity meters and heat meters directly in your dashboard, fully automatically.

[Using the sensors](https://github.com/MSL-DA/brunata_online/wiki/Using-the-sensors) · [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability) · [Changing your login](https://github.com/MSL-DA/brunata_online/wiki/Changing-your-login) · [Debugging](https://github.com/MSL-DA/brunata_online/wiki/Debugging)

---

## What this integration does

- Automatically discovers all supported meters on your Brunata Online account
- Supports **water**, **heat cost allocator**, **electricity** and **heat meters**
- Names devices after the placement you set in Brunata Online, so a meter appears as `Water - Bathroom (Cold)` rather than its bare meter ID
- Groups sensors under devices for a clean dashboard: each meter is one device with a consumption sensor and a *Latest reading* timestamp sensor
- Adds a *Total consumption* sensor for all heat cost allocators on the account, on its own *Heat cost allocators* device (from version 1.6.6)
- Uses standard Home Assistant device classes and state classes, with full `Long Term Statistics support`
- Polls Brunata once an hour at a fixed time between xx:59:15 and xx:59:44, chosen automatically per installation and unchanged afterwards

For installation instructions and general setup, see the [README](https://github.com/MSL-DA/brunata_online#readme). This wiki covers usage details that go beyond what fits in the README.

---

## Wiki pages

| Page | What it covers |
|---|---|
| [Using the sensors](https://github.com/MSL-DA/brunata_online/wiki/Using-the-sensors) | What the sensor values mean, the total for all heat cost allocators, which meters work in the Energy dashboard, and why graphs show 0 right after setup |
| [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability) | When a sensor is unavailable and when it isn't, why a reading is sometimes rejected, how to spot stale readings with the *Latest reading* sensor, and how to alert when readings stop arriving |
| [Changing your login](https://github.com/MSL-DA/brunata_online/wiki/Changing-your-login) | How to hand over a new password, how to move the integration to a new email address without losing history, and why it sometimes refuses |
| [Debugging](https://github.com/MSL-DA/brunata_online/wiki/Debugging) | Which of a diagnostics report and a debug log to attach to an issue, how to produce each, and what they contain |

---

## Elsewhere

- [Source code](https://github.com/MSL-DA/brunata_online)
- [Open issues](https://github.com/MSL-DA/brunata_online/issues)
- [Releases](https://github.com/MSL-DA/brunata_online/releases)
