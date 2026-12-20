<img src="icon.png" width="52" align="left" style="margin-right:14px; margin-bottom:4px">

# JT Bevel Gears

[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](https://jtplugin.github.io/privacy-policy)
[![Fusion](https://img.shields.io/badge/Fusion-2.0.18000%2B-blue.svg)](https://apps.autodesk.com)
[![Version](https://img.shields.io/badge/version-1.33.0-green.svg)](https://jtplugin.github.io/fusion-bevel-gears/)

<br clear="left">

---

AI Ready — JT Bevel Gears Pro generates straight bevel gears in Autodesk® Fusion® and assembles them into working pairs. Set the tooth parameters, pick where the gear goes and click OK: you get a native solid body, with its rotation axis and a clean timeline group.

**AI Ready**

Autodesk Assistant, and AI agents connected to the Fusion MCP server, can use JT Bevel Gears for you: create gears, generate the mating gear, link two gears, list the gears in the design, all without opening the dialog. They call the plugin's public Python API (module jt_ai); your license applies exactly as in the dialog. The Help, section «For AI agents», has a ready prompt for the Assistant. Agentic use of Autodesk Assistant consumes your Autodesk Flex tokens.

**Tooth geometry**

Teeth are built on the geometry of a real bevel gear: tooth height measured normal to the pitch cone, involute flanks taken from the Tredgold virtual gear, tooth ends on the back and front cones, with the face width measured along the pitch cone as in a technical drawing. Tooth profiles are approximated with an automatic chord-accuracy control (or a manual setting).

**What you can do**
- Parametric gear: number of teeth (z), module (m), pitch cone angle (δ), pressure angle (α), face width (b), with a live SVG preview
- Place the gear from the center of its base or from the cone apex on a reference plane
- Backlash and phase, so the pair meshes with the clearance you choose
- Tip chamfer and root fillet, cut with the tooth space
- Hub and through bore on the same body
- Flat faces: trims the gear between two planes normal to its axis, with the trade-off shown in numbers
- **Bevel Gear Mate**: creates the mating gear from an existing one and puts it in mesh, at any shaft angle, with optional rotation joints
- **Bevel Gear Link**: links two existing gears, with joints and a motion link
- **Convert 1.0 Gears**: updates gears made with version 1.0 to the current geometry

JT Bevel Gears produces tooth geometry only: it does not rate gears for load, speed or service life. Check dimensions, meshing and strength before manufacturing (see Intended Use and Limitations in the help).

**Compare editions**

| | Trial | LT | Pro |
|---|---|---|---|
| Bevel gear generation with live preview | ✓ | ✓ | ✓ |
| Flat faces option | ✓ | ✓ | ✓ |
| Convert 1.0 Gears | ✓ | ✓ | ✓ |
| Any tooth count and cone angle, unlimited gears | — | ✓ | ✓ |
| Apex placement, gear axis, naming, timeline group | — | ✓ | ✓ |
| Backlash and phase | — | — | ✓ |
| Tip chamfer and root fillet | — | — | ✓ |
| Hub and bore | — | — | ✓ |
| Bevel Gear Mate | — | — | ✓ |
| Bevel Gear Link with joints | — | — | ✓ |

---

📖 [Full Help & Documentation](https://jtplugin.github.io/fusion-bevel-gears/help)

---

## Versions

| Feature | Pro | LT | Trial |
|---------|---|---|---|
| Auto rotation axes | ✅ | ✅ | ❌ |
| Apex positioning mode | ✅ | ✅ | Base center only |
| Custom gear naming | ✅ | ✅ | Fixed default name |
| Timeline feature grouping | ✅ | ✅ | Not grouped |
| Profile backlash | ✅ | Not available | Not available |
| Tooth phase (clocking) | ✅ | Not available | Not available |
| Tooth finishing (tip chamfer + root fillet) | ✅ | Not available | Not available |
| Hub and bore | ✅ | Not available | Not available |
| Gear generations per session | Unlimited | Unlimited | 3 |
| Cone angle (δ) | Full range | Full range | 45° only |
| Tooth count (z) | Full range | Full range | z ∈ {12, 18, 24} |

---

[Privacy Policy](https://jtplugin.github.io/privacy-policy) · [License](https://appstore.autodesk.com/assets/public/legal/StandardEUA.pdf) · [Support and Intended Use](https://jtplugin.github.io/terms) · [Support](mailto:info@jtplugin.it)

---

*Plugin for Autodesk® Fusion® — developed by [JT Plugin Development](https://jtplugin.github.io)*
