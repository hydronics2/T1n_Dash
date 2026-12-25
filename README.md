# T1n_Dash

A community-driven live dashboard for the 2002–2007 Dodge / Freightliner / Mercedes Sprinter (T1N, OM612/OM647 diesel).

Website: **[t1nvan.com](https://t1nvan.com)**

The T1N has no CAN bus. Its engine, transmission, climate and instrument cluster modules talk KWP2000 over
single-wire K-lines at the diagnostic port. T1n_Dash reads them with a small interface board and shows the
results on a 5" touch display: engine and transmission data, climate, warning states, fault codes, and a
long-term log of transmission shifts. Thanks to calbiker on the sprinter forums for starting me on this project.

Currently tested on a 2003 OM612, OM647 coming soon.

<p><img src="display/images/in_use.jpg" alt="T1n_Dash on the dash of the van, in 5th gear" width="80%"></p>
<p><em>On the van: main page while driving in 5th.</em></p>

**Want one?** Nothing is for sale yet. If you'd consider buying a T1n OBD adapter, give issue #1 a 👍 so we can gauge interest, or fill in the short interest form to get an email when kits are ready:

[![I'd buy one](https://img.shields.io/badge/%F0%9F%91%8D%20I'd%20buy%20one-click%20here-2ea44f?style=for-the-badge)](https://github.com/hydronics2/T1n_Dash/issues/1)
[![Get notified](https://img.shields.io/badge/%E2%9C%89%EF%B8%8F%20Get%20notified-interest%20form-0969da?style=for-the-badge)](https://docs.google.com/forms/d/e/1FAIpQLScwWgQgKeOhoiDBZy4G-wkDz78Y_Prj9KthkpxYXLBgPM4PPQ/viewform)

<p><img src="display/images/dash_tour.gif" alt="Tour of the nine display pages" width="80%"></p>
<p><em>All nine pages (simulator, replaying data recorded on a real drive). Stills: <a href="display/">display/</a>.</em></p>

**Display options:** Android app (in testing), iPhone app (coming soon), or an Elecrow 5" touch display (I2C cable). [More](display/)

## Pipeline

```mermaid
flowchart LR
    subgraph Van["2003 Sprinter (OM612)"]
        ECM["ECM 0x12<br/>DLC pin 7"]
        TCM["TCM 0x20<br/>DLC pin 11"]
        ATC["Climate 0x50<br/>DLC pin 15"]
        IC["Cluster 0x69<br/>DLC pin 15"]
    end
    subgraph Mega["Interface board (Arduino Mega shield)"]
        K["3 isolated K-line<br/>channels"]
        FW["Firmware: poll, decode,<br/>faults, shift logging"]
    end
    subgraph Panel["Display (CrowPanel 5-inch, ESP32-S3)"]
        UI["Gauges, pages,<br/>fault list, shift history"]
    end
    ECM --> K
    TCM --> K
    ATC --> K
    IC --> K
    K --> FW
    FW -- "I2C, text protocol" --> UI
    UI -- "scan / clear / poll rates" --> FW
```

<p>
<img src="hardware/images/end_unit_v1_top.png" alt="OBD Adapter v1.0, top" width="45%">
<img src="hardware/images/end_unit_v1_back.png" alt="OBD Adapter v1.0, back" width="45%">
</p>
<p><em>T1n Dash OBD Adapter v1.0, the plug-in end unit.</em></p>

| Stage | Folder | Status |
|---|---|---|
| Reverse engineering the module data (K-line captures vs. a scan tool) | `docs/` | ongoing |
| Interface hardware (K-line shield) | `hardware/` | built, in use on the van |
| Mega firmware (read, decode, send) | `mega/` | first van runs |
| Display firmware (UI, logging) | `display/` | in development |

## Hardware

| Part | What | Link |
|---|---|---|
| Interface board | K-line shield for an Arduino Mega (prototype) | [hardware/](hardware/) |
| Display | Elecrow CrowPanel Advance 5.0" (ESP32-S3, 800 × 480 IPS touch) | [Elecrow shop](https://www.elecrow.com/crowpanel-advance-5-0-hmi-esp32-ai-display-800x480-ips-artificial-intelligent-touch-screen.html), [details](display/) |

## Repository layout

```
docs/       protocol notes, decoded data map, display link spec
hardware/   interface board (schematic, PCB, BOM)
mega/       firmware for the interface board
display/    firmware for the touch display
```

Content is added here as pieces are finished and checked on the van. See [docs/ROADMAP.md](docs/ROADMAP.md).

## Status

Early development. Nothing here is a finished product. Values marked unverified have not been confirmed
against a scan tool on this van.

## Safety

The firmware only reads data, plus clearing fault codes when the user asks. Connecting anything to a
vehicle's diagnostic port is at your own risk.

## Privacy

Android app privacy policy: [PRIVACY.md](PRIVACY.md)
