# Brunata Online — Wiki

A custom Home Assistant integration for **Brunata Online** accounts — track water, energy, and heat cost allocator meters directly in your dashboard, fully automatically.

📥 [Installation & setup](https://github.com/MSL-DA/brunata_online#-installation) · 📊 [Using the sensors](https://github.com/MSL-DA/brunata_online/wiki/Using-the-sensors) · 🔌 [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability) · 🐛 [Report an issue](https://github.com/MSL-DA/brunata_online/issues)

---

## ✨ What this integration does

- Automatically discovers all meters on your Brunata Online account
- Supports water (`m³`, `l`), energy (`kWh`, `MWh`), and heat cost allocator (`units`) meters
- Groups sensors under devices for a clean dashboard
- Uses standard Home Assistant device classes and state classes, with full Long Term Statistics support
- Polls hourly via `DataUpdateCoordinator`, scheduled every hour at xx:59:30

For installation instructions and general setup, see the [README](https://github.com/MSL-DA/brunata_online#readme). This wiki covers usage details that go beyond what fits in the README.

---

## 📚 Wiki pages

| Page | What it covers |
|---|---|
| [Using the sensors](https://github.com/MSL-DA/brunata_online/wiki/Using-the-sensors) | What the sensor values mean, which meters work in the Energy dashboard, and why graphs show 0 right after setup |
| [Sensor availability](https://github.com/MSL-DA/brunata_online/wiki/Sensor-availability) | Why sensors stay available when a poll fails, how to spot stale readings with `reading_date`, and how to alert when readings stop arriving |

More pages will be added here as they're written — check back for troubleshooting and FAQ content as the integration grows.

---

## 🔗 Elsewhere

- [Source code](https://github.com/MSL-DA/brunata_online)
- [Open issues](https://github.com/MSL-DA/brunata_online/issues)
- [Releases](https://github.com/MSL-DA/brunata_online/releases)
