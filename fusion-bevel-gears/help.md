<!-- GENERATED FROM .appstore/metadata.json; DO NOT EDIT BY HAND -->

# JT Bevel Gears Help — v1.33.0

**Developer**: Giovanni Tommasi · **Support**: [info@jtplugin.it](mailto:info@jtplugin.it)

---

## 📋 Overview

AI Ready. Try straight bevel gears in Autodesk® Fusion® with true tooth geometry. Free trial: up to 3 gears per session, 45° cone angle, 12, 18 or 24 teeth.

---

## 🚀 Quick Start

1. Open the Solid workspace in Autodesk® Fusion® and click **JT Bevel Gears** in the JT PLUGIN tab or in the Create panel.
2. Enter the tooth parameters (z, m, δ, α, b) in the palette: derived values and the SVG preview update as you type.
3. Choose the placement (Center of base or Apex) and select the point, and the plane for Apex, in the Fusion dialog.
4. Click **OK** to generate the bevel gear solid body.
5. Pro: use **Bevel Gear Mate** to generate the mating gear in mesh, or **Bevel Gear Link** to link two existing gears.

---

## 📐 Parameters

- **Number of Teeth (z)**: Number of gear teeth. Trial: 12, 18 or 24.
- **Module (m)**: Module at the outer end of the teeth: controls tooth size and gear diameter. Tooth height is 2.2·m (addendum m, dedendum 1.2·m), measured normal to the pitch cone.
- **Pitch Cone Angle (δ)**: Half-angle of the pitch cone. For a pair, the two cone angles add up to the shaft angle. Trial: 45° only.
- **Pressure Angle (α)**: Pressure angle of the involute tooth flank.
- **Face Width (b)**: Tooth width measured along the pitch cone, from the outer to the inner end of the teeth.
- **Center of base placement**: The gear sits on its back face, centered on the selected sketch point.
- **Apex placement** *(LT+)*: The cone apex goes on the selected point, with the axis normal to the selected plane.
- **Flat faces**: Trims the gear with two planes normal to the axis, with optional offsets. The dialog shows the face width lost and the shorter tooth at the heel: the gear is weaker under load.
- **Gear axis and apex point** *(LT+)*: A construction axis «Gear axis» and a point «Gear apex» are created with each gear.
- **Gear name** *(LT+)*: Custom name of the gear; without it the gear is named «Bevel Gear».
- **Timeline group** *(LT+)*: All the features of a gear are grouped in the timeline under its name.
- **Backlash** *(Pro only)*: Clearance of the pair, split between the two gears.
- **Phase** *(Pro only)*: Rotation of the teeth around the axis, to align a gear with its mate.
- **Tip chamfer and root fillet** *(Pro only)*: Chamfer on the tooth tip and fillet at the root, cut with the tooth space and measured at the outer end of the tooth. 0 = none. The dialog reports the maximum allowed values.
- **Hub and bore** *(Pro only)*: Hub diameter and length on the front face, and a through bore on the axis. 0 = none.
- **Bevel Gear Mate** *(Pro only)*: Generates the mating gear (R2) from an existing gear (R1), already in mesh at the shaft angle given by the two cone angles, with optional rotation joints.
- **Bevel Gear Link** *(Pro only)*: Links two existing gears so that they mesh, with optional container component, rotation joints and motion link.
- **Convert 1.0 Gears**: Converts gears made with version 1.0 to the current tooth geometry, keeping apex and axis. Offered when a document with such gears is opened, and available any time in the JT PLUGIN tab.

---

## 🆓 Trial vs Pro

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

<a id="for-ai-agents"></a>

## 🤖 For AI agents (AI Ready)

JT Bevel Gears is AI Ready: Autodesk Assistant (agentic mode) and AI agents connected to the Fusion MCP server can use it without opening the dialog, through the public Python module `jt_ai` that the add-in registers when Fusion starts. Your license applies exactly as in the dialog: Trial limits included. Functions: `create_gear` (all versions), `list_gears` (all versions), `mate_gear` and `link_gears` (Pro). Lengths in mm, angles in degrees. The agent never opens or closes Fusion commands. Agentic use of Autodesk Assistant consumes your Autodesk Flex tokens.

**Prompt for Autodesk Assistant** (copy it into the Assistant chat):

```text
Use the jt_ai Python module of the JT plugins. First run a script that prints jt_ai.emit(jt_ai.plugin('bevel_gears', api=1).describe()) and read the functions. Then create a bevel gear with 18 teeth, module 2.5 mm, pitch cone angle 45 degrees and face width 12 mm, centered on the origin of the XY plane.
```

**Script example** (what the agent runs through the Fusion MCP `execute` tool):

```python
import adsk.core, adsk.fusion
import jt_ai

def run(_context: str):
    design = adsk.fusion.Design.cast(adsk.core.Application.get().activeProduct)
    root = design.rootComponent
    sketch = root.sketches.add(root.xYConstructionPlane)
    point = sketch.sketchPoints.add(adsk.core.Point3D.create(0, 0, 0))
    bg = jt_ai.plugin('bevel_gears', api=1)
    jt_ai.emit(bg.create_gear(z=18, m=2.5, delta=45, b=12, point=point))
```

---

## 🛠️ Troubleshooting

**Generate is disabled or an error is shown in the summary**

The summary lists the parameter that is out of range for this gear (for example a chamfer or hub larger than the tooth allows). Change that value: the gear is not generated until the inputs are valid.

**Generation fails**

Nothing is left in the design: the add-in undoes the partial gear and shows the reason. Check the reported step and the selected point or plane.

**The component already contains a gear**

Each gear needs its own component. Select a point in another component, or in a hybrid design tick Create as new component.

**A gear made with version 1.0 is rejected by Mate or Link**

Gears made with version 1.0 have a different tooth geometry. Convert them with Convert 1.0 Gears in the JT PLUGIN tab, then check dimensions and meshing.

**Trial session limit reached (3 gears)**

The Trial generates up to 3 gears per Fusion session. Restart Fusion to start a new session, or upgrade to LT or Pro.

---

## ⚠️ Intended Use and Limitations

JT Bevel Gears is a design aid: it creates and modifies geometry inside your Autodesk® Fusion® document. It does not generate toolpaths, G-code or machine instructions, and it does not perform engineering analysis.

- **Check before you make anything.** Verify dimensions, clearances, tolerances and fit of the generated geometry before manufacturing, ordering or using a part. The design and its use remain your responsibility.
- **No engineering calculation.** The plugin does not calculate strength, load capacity, stress, wear or service life, and does not assess the suitability of any material or manufacturing process.
- **Not for safety-critical parts.** Do not rely on geometry generated by the plugin for parts whose failure could cause injury or damage (for example load-bearing, lifting, braking or protective components) without independent verification by a qualified person.
- **Gears.** The plugin generates tooth geometry only: it does not rate gears for torque, speed or service life. Check meshing, backlash and strength with appropriate engineering methods before using the gears in a working mechanism.
- **Keep your work saved.** Save and version your design; use Undo or the Fusion version history if a result is not what you expect.
- **Install updates.** Updates, security fixes included, are free for license holders and are not installed automatically.

The license is the Autodesk Design and Make Marketplace [Standard End User Agreement](https://appstore.autodesk.com/assets/public/legal/StandardEUA.pdf). Intended use and support: [Support and Intended Use](https://jtplugin.github.io/terms).

---

## 📞 Support

- 📧 Email: [info@jtplugin.it](mailto:info@jtplugin.it)
- 🌐 Help: [https://jtplugin.github.io/fusion-bevel-gears/help](https://jtplugin.github.io/fusion-bevel-gears/help)
- 🐛 Issues: [github.com/jtplugin/jtplugin.github.io/issues](https://github.com/jtplugin/jtplugin.github.io/issues)
- 🛡️ Security vulnerabilities: report them privately to [info@jtplugin.it](mailto:info@jtplugin.it), not in public issues. See our [Security Policy](https://jtplugin.github.io/security).
- 🔐 Security updates: provided for this product until 2031-06-23.

---

## 📜 Legal

Copyright 2026 Giovanni Tommasi — JT Plugin Development.
All rights reserved. Licensed via Autodesk App Store.

- [Privacy Policy](https://jtplugin.github.io/privacy-policy)
- [License: Autodesk Standard End User Agreement](https://appstore.autodesk.com/assets/public/legal/StandardEUA.pdf)
- [Support and Intended Use](https://jtplugin.github.io/terms)
