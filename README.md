# Purpose in Practice

**Learn it. Build it. Put it into practice.**

## 🚀 Start Here

| What do you want to do? | Start here |
| --- | --- |
| 🌐 Explore projects and step-by-step guides | **[PIP Builds website](https://pipbuilds.com/)** |
| 🧭 Start with Home Assistant | [All nine Smart Home Fundamentals lessons](https://pipbuilds.com/guides/smart-home-fundamentals/) · [Compare equipment](https://pipbuilds.com/guides/smart-home-fundamentals/#buying-guides) |
| 📚 Read tutorials and product comparisons | [Website guides](https://pipbuilds.com/guides/) · [Tech Guides GitHub](https://github.com/loperkin/tech-guides-and-comparisons) |
| 🛠️ Find a DIY build | [Project directory](https://pipbuilds.com/projects/) |
| 🎬 Watch demos and how-to videos | [Purpose in Practice on YouTube](https://www.youtube.com/@PurposeinPracticeCh) |

**Jump straight to the code:** [MultiSensor](https://github.com/loperkin/ESPHome-MultiSensor-presence-light-temp-hum) · [Decora Sensor (on hold)](https://github.com/loperkin/ESPHome-MultiSensor-Decora) · [Alarmo Keypad](https://github.com/loperkin/another-esphome-alarmo-keypad) · [Smart Vent](https://github.com/loperkin/yet-another-smart-vent-additions) · [3D Printing](https://github.com/loperkin/3D-Printing-Workshop) · [Tech Guides](https://github.com/loperkin/tech-guides-and-comparisons) · [Micro Wake Word (retired)](https://github.com/loperkin/micro-wake-word-model)

**On this page:** [About](#-about-purpose-in-practice) · [Repository directory](#-repository-directory) · [How I build](#-how-i-build-and-share) · [Open source](#-open-source--attribution)

---

## 👋 About Purpose in Practice

I'm **Lee Perkins** — an IT professional, college instructor, maker, DIYer, and lifelong tinkerer.

**Purpose in Practice** is about making practical skills easier to learn. I build things for real problems, explain what worked (and what didn't), and share enough detail to help others try it themselves. This GitHub is the technical workshop behind [PIP Builds](https://pipbuilds.com/): code, ESPHome configurations, electronics, custom PCBs, 3D-printable parts, and research.

Whether you're just getting started with Home Assistant or already building your own hardware, you're welcome here.

I don't always start out knowing exactly what I'm doing.

**That's part of the point.**

## 📚 Repository Directory

| Project | What you'll find |
| --- | --- |
| 🏠 **[ESPHome MultiSensor](https://github.com/loperkin/ESPHome-MultiSensor-presence-light-temp-hum)** | Room presence via mmWave, ambient light, temperature, and humidity sensing for Home Assistant |
| 🔌 **[ESPHome MultiSensor Decora](https://github.com/loperkin/ESPHome-MultiSensor-Decora)** | **On hold.** Initial tests showed temperature errors. Please wait to build or order until the revised design is verified. |
| 🔐 **[ESPHome Alarmo Keypad](https://github.com/loperkin/another-esphome-alarmo-keypad)** | Physical 4×4 keypad, OLED status, audible feedback, and Alarmo integration |
| 🌬️ **[Yet Another Smart Vent — Additions](https://github.com/loperkin/yet-another-smart-vent-additions)** | ESPHome updates, servo control, fail-safe ideas, and printable vent-frame additions |
| 🖨️ **[3D Printing Workshop](https://github.com/loperkin/3D-Printing-Workshop)** | Functional prints, enclosures, materials, settings, and practical troubleshooting |
| ⚖️ **[Tech Guides & Comparisons](https://github.com/loperkin/tech-guides-and-comparisons)** | Home Assistant hardware, security, ecosystems, smart lighting, and buying decisions |
| 🎙️ **[Micro Wake Word — completed/retired](https://github.com/loperkin/micro-wake-word-model)** | Successfully tested Hey Lucy ESPHome wake-word model, preserved as a reference |

Looking for developer tools? The [Geniuslink MCP server](https://github.com/loperkin/geniuslink-mcp-server) has its own setup guide, access requirements and license.

### A closer look at the builds

**MultiSensor → Decora Sensor:** I started with a practical ESPHome room sensor and explored a more permanent, wall-mounted version using a custom PCB and 3D-printed enclosure. The goal is useful room data without a pile of separate devices.

**Alarmo Keypad:** A physical alternative to depending entirely on a wall tablet. The project combines an ESP32-C3 Super Mini, 4×4 keypad, OLED, buzzer, and Home Assistant/Alarmo controls. It began as a project-box prototype and got considerably less janky.

**Smart Vent:** My additions build on [BrobstonCreations' original Yet Another Smart Vent](https://github.com/BrobstonCreations/yet-another-smart-vent). I share ESPHome changes, servo behavior, airflow-control ideas, fail-safe logic, and printable frame designs. Credit for the original design belongs to its creator.

**3D Printing Workshop:** I use a Bambu Lab A1 for practical parts—especially electronics enclosures, mounts, brackets, and household fixes. The repository covers equipment, PETG materials, BIQU CryoGrip build-plate experience, print files, and lessons learned.

**Tech Guides:** Not every problem needs another purchase or a soldering iron. I compare options like Home Assistant Green, Raspberry Pi, and mini PCs; security systems; and other smart-home technologies, focusing on trade-offs rather than hype.

**Micro Wake Word:** Hey Lucy was tested successfully, but the project is now **completed and retired**. Its model files and documentation remain public for anyone who finds them useful; it is not an active development project.

## 🔄 How I Build and Share

Most projects start with a simple question:

> **Could I make this work better?**

My process looks more like **Idea → Build → Test → Find Problem → Fix Problem → Improve → Share** than a perfect first attempt.

Some builds are polished; others are experiments. I'll explain the difference, document limitations when I know them, and point to the original creator when I'm adapting someone else's work.

I work across **ESPHome, Home Assistant, ESP32/ESP8266, electronics, sensors, custom PCBs, 3D printing, automation YAML, C#/.NET, PowerShell, and SQL**.

## 📂 Open Source & Attribution

I believe in sharing what I learn. For original work, I aim to provide practical files and instructions whenever possible. When a build depends on another person's design or open-source project, I'll identify that source and give credit. Check each repository's own documentation and license before reusing its files.

## 🎬 Keep Learning

The [PIP Builds website](https://pipbuilds.com/) connects project write-ups and guides with the code here. On [Purpose in Practice on YouTube](https://www.youtube.com/@PurposeinPracticeCh), you'll find demos, tutorials, real-world experiments, and the occasional failure along the way.

**Turn curiosity into capability.** Learn something. Build something. Share what you discovered.

### Learn it. Build it. Put it into practice.

*Purpose in Practice*

<p>Impact-Site-Verification: 9ef5a46b-c329-446b-8b85-5b979050675c</p>
