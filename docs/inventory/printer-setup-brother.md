---
title: Brother Tape Printer Setup
description: Connect a Brother PT tape printer to AirShop over USB or the print dialog, and print a test strip for tape labels and location tape.
keywords: [brother pt-p700, tape labels, webusb, print dialog, label generator, test strip, location tape]
---

# Brother Tape Printer Setup

This page covers **tape labels** (continuous length) from the [Label Generator](https://airshop.work/inventory/label-generator){ target="_blank" rel="noopener noreferrer" } and the **tape** option on [Location Tags](location-tags.md). For other label types, see [Printer Setup](printer-setup.md).

Shop-wide defaults (presets, naming, default printer model) live under [**Settings → Inventory → Tape Label Settings**](https://airshop.work/settings/inventory-settings#tape-label-settings){ target="_blank" rel="noopener noreferrer" }.

---

## Which model is used

AirShop picks, in order: **this browser override**, the **shop default**, then **Brother PT-P700**.

| Model | Chip | Direct USB | Notes |
|-------|------|------------|-------|
| **Brother PT-P700** | SUPPORTED | Yes | Chrome or Edge on a computer. AirShop reads loaded tape width before printing. |
| **Brother PT-P710BT** | EXPERIMENTAL | USB only | Not confirmed on real hardware. Bluetooth is not used. |
| **Brother PT-P750W** | EXPERIMENTAL | USB only | Not confirmed on real hardware. Wi-Fi is not used. Cannot report tape width, so check tape yourself. |
| **Other printer (print dialog)** | SUPPORTED | No | Any printer with a driver, through the browser print dialog. |

Safari, Firefox, and phones use the print dialog only.

---

## Connect and print

1. Open the Label Generator and click the wrench icon (**Printer setup**), or click the printer token beside it.
2. Pick your **Printer model**, then **THIS BROWSER** or **WHOLE SHOP**, then **SAVE**.
3. Switch the printer on, plug in USB, load tape (12, 18 or 24 mm) that matches the label width.
4. Press **CONNECT PRINTER** and pick the printer in the browser prompt. Or press **PRINT**, which opens the same prompt.
5. Press **PRINT**. Labels go straight to the printer.

![Printer setup dialog for a Brother PT-P700 that is not connected, with Direct USB selected and the three setup steps](../assets/printer-setup-not-connected.png){ .screenshot }

*Printer setup with a PT-P700 that is not connected yet.*

Once connected, the dialog shrinks to one line.

![Printer setup dialog showing Connected over USB and the line Ready. Labels print straight to the printer.](../assets/printer-setup-connected.png){ .screenshot }

*The same dialog once the printer is connected.*

**WHOLE SHOP** needs permission to save inventory settings. **CLEAR BROWSER OVERRIDE** appears only when this browser has its own override.

---

## Status token

The token beside the wrench shows where labels go. Click it to open **Printer setup**.

| Token | Meaning |
|-------|---------|
| Green dot and model | Connected over USB. Labels print straight to the printer. |
| Red dot and model | Direct USB is selected but the printer is off, asleep, or unplugged. |
| Grey dot and **PRINT DIALOG** | Labels print through the browser print dialog. |

![The printer status token in three states beside the wrench and PRINT button: green PT-P700, red PT-P700, and grey PRINT DIALOG](../assets/printer-status-token-states.png){ .screenshot }

*Connected, not connected, and print dialog, top to bottom.*

AirShop checks on page load, so a printer you already allowed shows green without a click. If you cancel the browser prompt, AirShop shows **Printer not found. Turn it on, plug in USB, then try again.** and does not open the print dialog.

---

## Print dialog path

Use this for **Other printer**, or when direct USB is not available. Install the maker's driver first. The Printer setup dialog lists the steps under **Print dialog settings**.

1. Press **PRINT**. If **Before you print** appears, check the tape width and label length it shows, then press **PRINT** again.
2. Pick your printer in the browser print dialog.
3. Set paper size to the tape width, scale to **100 percent**, margins to **none**.
4. Choose a cut mode: cut each label, or cut at the end.

![Before you print dialog reading Load 24mm tape. Label length 72 mm., with a Do not show again checkbox and CANCEL and PRINT buttons](../assets/printer-before-you-print.png){ .screenshot }

*The confirmation before the browser print dialog opens.*

Tick **Do not show again** to skip this dialog in this browser.

---

## Test strip

In **Printer setup**, press **PRINT TEST STRIP**. It is enabled once the selected model is the one in effect, so save first.

The strip is 60 mm long with a ruler along the top and a 2 mm margin box. Check edges and length, and that a QR code on a real label still scans.

---

## Label Generator basics

- **Tabs:** **LOCATIONS**, **ITEMS**, **TOOLS**, **FREE TEXT**.
- **Customize** (slider icon): tape width, length, **QR**, **CODE**, **INVERTED**, **TEXT**, and **SAVE AS PRESET**.
- **ADD ANOTHER** queues a label. The download icon exports a **PNG** at 180 dpi.

![Example 24 mm tape label preview on yellow tape with a QR code, the code A1B in a black block, and the name CAB-DEMO](../assets/tape-label-example-24mm.png){ .screenshot }

*A 24 mm label preview at true size, with sample data.*

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Printer not found | Power, USB, or another app holding USB | Turn the printer on, check USB, close P-touch Editor or other print apps. |
| Permission prompt never shows | Wrong browser or not HTTPS | Use Chrome or Edge on a computer over `https`. |
| Too small, too large, or cut off | Scale or paper size is wrong | Scale 100 percent, margins none, paper size matches the tape. |
| Half-cut or chained labels | Driver cut mode | Cut after each label and turn off chain printing. |
| QR will not scan | Low contrast or scaling | Use black on white tape and keep scale at 100 percent. |
| PT-P700 PLite light on | Editor Lite mode | Hold the PLite button until the light goes out. |

Direct USB needs no driver. Colors in the preview are a guide only: output is always black on white.

---

## Related

- [Printer Setup](printer-setup.md): pick a printer for each label type
- [Location Tags](location-tags.md): magnet and tape tags
- [QR Code Scanning](qr-code-scanning.md): scanners and scan behavior
