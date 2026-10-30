---
title: DYMO LabelWriter Setup
description: Print AirShop tool tags, bin labels, and shelf labels on a DYMO LabelWriter 450 or 550, with label SKUs and alignment tips.
keywords: [dymo, labelwriter 450, labelwriter 550, tool tags, bin labels, shelf labels, 30336, dymo connect, 4xl, 5xl]
---

# DYMO LabelWriter Setup

Most AirShop labels are 2.125 x 1 inch. A DYMO LabelWriter prints that size on a roll. AirShop does not manage the printer. It sends the label through your browser print dialog and your computer's DYMO driver does the rest.

See [Printer Setup](printer-setup.md) for other label types.

---

## Which model

| Model | Connection | Labels | Notes |
|-------|------------|--------|-------|
| **LabelWriter 450** | USB | Authentic DYMO labels recommended. Third-party labels are not blocked. | Older model, often cheaper. Lower cost per roll with third-party labels. |
| **LabelWriter 550** | USB | **Authentic DYMO labels only** | Newer model. Reads a chip on each roll. |
| **LabelWriter 550 Turbo** | USB and LAN | **Authentic DYMO labels only** | Faster. LAN lets several computers share it. |
| **LabelWriter 4XL or 5XL** | USB | 5XL: authentic only | Prints 4 x 6 inch shipping labels. |

**The 550 catch:** the 550 series does not recognize rolls without DYMO's chip. Third-party labels will not work. Plan on buying DYMO branded rolls. If you want cheaper third-party rolls, choose the 450. Check [DYMO's LabelWriter page](https://www.dymo.com/labelwriter.html){ target="_blank" rel="noopener noreferrer" } for current model details.

---

## Labels to buy

| AirShop label | Size | DYMO roll |
|---------------|------|-----------|
| Tool tag standard, bin label standard, shelf label | 2.125 x 1 in | **30336** Small multi-purpose, 1 x 2-1/8 in |
| Tool tag TTS (1.5 x 1 in) | 1.5 x 1 in | No exact roll. Use 30336 and trim, or a third-party roll on a 450. |
| Bin label small | 1.5 x 0.75 in | No exact roll. |
| Bin label large | 3 x 1.5 in | No exact roll. Use a standard printer. |
| Square labels (optional) | 1 x 1 in | **30332** Square |
| Medium labels (optional) | 1-1/4 x 2-1/4 in | **30334** Medium |

Part numbers come from [DYMO's LabelWriter compatibility chart](https://newellbrands.imgix.net/a6568e21-953c-3b37-8405-123fd5c15799/a6568e21-953c-3b37-8405-123fd5c15799.pdf){ target="_blank" rel="noopener noreferrer" }. Durable versions exist under different numbers.

---

## Install the driver

1. Download **DYMO Connect for Desktop** from [DYMO's support page](https://www.dymo.com/support?cfid=user-guide){ target="_blank" rel="noopener noreferrer" }.
2. Install it **before** you plug in the printer.
3. Plug in the printer by USB, power it on, and load the roll.
4. Confirm the printer shows up in your computer's printer list.

Windows 8.1 or later and macOS are supported. The minimum macOS version depends on the software version, so check the download page for your Mac.

---

## Print from AirShop

1. Open [Tool Tags](https://airshop.work/inventory/tool-tags){ target="_blank" rel="noopener noreferrer" } or [Bin Labels](https://airshop.work/bin-labels){ target="_blank" rel="noopener noreferrer" } and queue your items.
2. Choose the label size in AirShop (for tool tags, **Standard** for 2.125 x 1 in), then press the print button.
3. In the print dialog, pick the **DYMO LabelWriter**.
4. Set paper size to your roll. For 30336, pick the DYMO size for 1 x 2-1/8 in (the name varies by driver). Set scale to **100 percent** and margins to **none**.
5. Print. One label comes out per page.

On macOS Chrome, if no matching paper size is listed, add a custom paper size of 2.125 x 1 in in the print dialog's paper size menu. This can vary by system, so confirm on a test print.

---

## Alignment

AirShop sets the page size to the label size with zero margin. If the printed label looks shifted, cut off, or has a stray blank label:

- Confirm paper size matches the roll and the loaded roll is the one you chose.
- Confirm scale is 100 percent, not fit to page.
- Try printing a single label first before a batch.
- AirShop has no print offset or calibration setting for tool tags, bin labels, or shelf labels. Fix alignment with the paper size in the print dialog or the DYMO driver.

---

## Shipping labels (4 x 6)

AirShop downloads shipping labels as a 4 x 6 inch PDF. Print the PDF from your PDF viewer to a 4 x 6 thermal printer, or to a DYMO 4XL or 5XL with 4 x 6 labels (**1744907** Extra Large Shipping). The 550 and 550 Turbo are not listed for that size.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| 550 does not recognize the roll | Third-party labels | Use authentic DYMO labels. |
| Label prints small or large | Scale is not 100 percent | Set scale to 100 percent. |
| Label cut off or shifted | Wrong paper size or margins | Pick the roll's paper size and set margins to none. |
| Blank label between prints | Wrong paper size | Match paper size to the roll. |
| Printer not listed | Driver installed after plugging in | Reinstall DYMO Connect, then reconnect the printer. |
| Text is faint | Old or heat-damaged roll | Replace the roll. Thermal labels fade with heat and sunlight. |
