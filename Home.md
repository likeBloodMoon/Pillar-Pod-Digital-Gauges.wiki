<p align="center"><img src="https://raw.githubusercontent.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/main/docs/icon.png" alt="Pillar Pod Digital Gauges icon" width="160"></p>

# Pillar Pod Digital Gauges

Digital gauges for **BeamNG.drive**: round gauges on the A-pillar or roll cage, a pillar-mounted multi-function display, and a full digital instrument cluster that replaces the car's own gauges.

**[⬇ Download the latest version](https://github.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/releases/latest)** · [Source code](https://github.com/likeBloodMoon/Pillar-Pod-Digital-Gauges) · [Report a problem](https://github.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/issues)

<img src="https://raw.githubusercontent.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/main/docs/cluster-race-dash.jpg" alt="Digital cluster on the Covet's race dashboard" width="100%">

---

## Supported cars

| Car | Pillar gauges | Multi-function display | Digital cluster |
|---|:---:|:---:|:---:|
| Ibishu Covet | ✔ | ✔ | ✔ (standard and race dash) |
| Ibishu 200BX | ✔ | – | – |

Left- and right-hand drive are both supported.

## Install

1. Download `pillar_pod_gauges_<version>.zip` from the [latest release](https://github.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/releases/latest).
2. Put the zip in your BeamNG `mods` folder **without unpacking it**.
   You'll find the folder at `%LocalAppData%\BeamNG\BeamNG.drive\current\mods`
3. Updating? Delete the old version's zip first, so the game doesn't load two copies.

> The green **Code → Download ZIP** button on GitHub gives you the source code, not the mod. It won't load in the game.

## Quick start

### Pillar gauges
**Parts selector → Additional Modification → Digital Pillar Gauges**, then choose what goes in **Lower Gauge** and **Upper Gauge**:

- **Boost**: vacuum and boost on a 24-LED ring, scaled to the turbo's wastegate limit, with peak recall and a shift light
- **Oil temperature** and **Coolant temperature**: with a blue COLD mark until the engine is warm
- **Exhaust gas temperature**: from the game's engine heat simulation
- **Fuel level**: with a low-fuel warning

Pick **Automatic Mounting** (black, or silver with a white face) and the gauge finds its own place: A-pillar trim, bare pillar on stripped or race interiors, or the roll cage bar.

### Digital cluster (Covet)
<img src="https://raw.githubusercontent.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/main/docs/cluster-standard-dash.jpg" alt="Digital cluster on the Covet's standard dashboard" width="100%">

**Parts selector → Gauges → Pillar Pod Digital Cluster** (or **(Race Dash)** with the race dashboard).

- Bar tachometer along the top: amber near the limit, flashes at the shift point
- Speed and gear in the middle, warning lights only when they're on
- Fuel and coolant on the left
- Six pages on the right: **Boost, Tyres, Engine, Brakes, G-Force, Trip**

### Multi-function display (Covet)
**Lower Gauge → Multi-Function Display** puts a colour screen on the A-pillar (leave Upper Gauge empty). Pages: Boost, Tyres, Engine, Brakes, G-Force.

### Changing pages
Click the button under the display or the page panel on the cluster, or bind **Display: next page** in **Options → Controls**. The display and the cluster flip together.

## Settings

Units follow the game's settings (psi / bar / kPa, °C / °F, km/h / mph, litres / gallons). All screens dim at night and with the headlights on.

In the **Tuning** menu, category **Gauges**, you can set:
- Overboost warning, peak recall time, shift light on/off
- Oil, coolant and exhaust warning temperatures, cold-mark temperatures, low-fuel warning
- Night brightness and starting page for the display and the cluster

## Troubleshooting

| Problem | What to check |
|---|---|
| The mod doesn't show up in the game | The zip must sit directly in `mods` and not be unpacked. Don't use GitHub's "Download ZIP". |
| Parts appear twice or behave oddly | Two versions are installed. Delete the older zip. |
| "Digital Pillar Gauges" is missing from Additional Modification | Another mod is using the car's Additional Modification slot. Only one mod can use it at a time. The cluster uses the Gauges slot and still works. |
| The cluster or display is frozen | Update to 1.2.0 or newer. |
| The gauge shows °F x100 | That's the round EGT gauge in °F: 13.7 means 1370 °F, because the display has three digits. |
| On the 200BX the gauges look too big or close | Known issue, a fix is planned. |

Still stuck? [Open an issue](https://github.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/issues) with your car, configuration and a screenshot. Your `beamng.log` (in the `current` folder) helps too.

## Version history

**1.2.0**
- Digital instrument cluster for the Covet (standard and race dash)
- Multi-function display for the Covet
- Coolant temperature, fuel level and exhaust gas temperature gauges, any gauge in either position
- Ibishu 200BX support with automatic mounting

**1.1.0**
- Automatic mounting for every interior type
- Shift light and cold-oil mark
- Release downloads with an MIT licence

## Licence

MIT. See [LICENSE](https://github.com/likeBloodMoon/Pillar-Pod-Digital-Gauges/blob/main/LICENSE). The screens use the Barlow Semi Condensed typeface (SIL Open Font License 1.1). BeamNG.drive and its vehicles belong to BeamNG GmbH.
