OmaRGB paints a device when a row in [`share/devices.toml`](https://github.com/ekollof/OmaRGB/blob/master/share/devices.toml) matches it, when the OpenRGB server reports a controller that can take a colour, or when its USB id is in [`share/openlinkhub.toml`](https://github.com/ekollof/OmaRGB/blob/master/share/openlinkhub.toml). A Home Assistant lamp stays dark unless `hass.cfg` lists it.

OpenRGB and OpenLinkHub keep the hardware lists. OmaRGB paints a device they can already drive: [OpenRGB 1.1 supported devices](https://openrgb.org/devices_1.1.html) and [OpenLinkHub supported devices](https://openlinkhub.dev/devices.html).

## Supported

A gradient uses the theme's colour stops. A solid device uses one stop. OpenRGB sets that mode's full brightness when the mode has a brightness range.

| Device | Match | Engine | Colour |
| --- | --- | --- | --- |
| OpenRGB controllers | The server reports a device that can take a colour, and no row claimed it | `openrgb` | Gradient when it has more than one per-LED colour. A keyboard matrix runs across the keys, or down them when the panel says so. One LED, or a static mode, is one colour |
| OpenLinkHub USB devices | USB `1b1c:` product id in `share/openlinkhub.toml` | `openlinkhub`, then `openrgb` when that server can see it | One colour. A controller with more than one per-LED colour stays with OpenRGB |
| Sound BlasterX Vanguard K08 | USB `041e:3126` | `vanguard_k08` | Gradient across the key columns, or down each column when the panel says so |
| Razer Basilisk V3 | USB `1532:0099`, OpenRGB name contains `Basilisk V3` | `openrgb` | Gradient along the LED list |
| Corsair Vengeance RGB Pro | OpenRGB name `Corsair Vengeance RGB Pro*` | `openrgb` | Gradient along the LED list |
| Corsair Commander PRO | USB `1b1c:0c10` | `openlinkhub`, then `openrgb` | One colour. OpenRGB is the fallback when OpenLinkHub is down |
| MSI X470 GAMING PLUS MAX | DMI `*:X470 GAMING PLUS MAX*`, OpenRGB name contains `X470 GAMING PLUS MAX` | `openrgb` | One colour. The board exposes a single LED |
| Framework Laptop 16 keyboard | USB `32ac:0012`, or DMI `Framework:*Laptop 16*` | `framework16` | One colour, through `qmk_hid` |
| ASUS ROG keyboard | DMI `ASUSTeK COMPUTER INC.:*ROG*` | `asus_rog` | One colour, through `asusctl aura static` |
| Home Assistant lights | A lamp named in `~/.config/hass.cfg` whose entity id matches `light.*` | `homeassistant` | One colour, and only when the lamp is already on. The default stop is the warmest |

The bar can turn any of these off, or pin a gradient device to one colour. On the Vanguard and on a keyboard with a key matrix, the gradient can run across the keys or down them. That choice is `~/.config/omargb/behaviour.json`.

## Tested

Supported is what the database will match. Tested is what has been painted on one machine. Framework and ASUS are supported by the same checks Omarchy uses, and have not been run here.

| Device | What was seen |
| --- | --- |
| Sound BlasterX Vanguard K08 | USB `041e:3126`. The gradient runs side to side. Only the LED bytes in the lighting map are written. |
| Razer BlackWidow V3 | USB `1532:024e`. OpenRGB reports a keyboard, Direct mode, 132 LEDs, and a 22 by 6 matrix. The gradient runs left to right. |
| Logitech G513 | USB `046d:c33c`. OpenRGB reports a keyboard, Direct mode, 107 LEDs, and a 21 by 6 matrix. No database row. The gradient runs left to right. |
| Razer Basilisk V3 | USB `1532:0099`. Direct mode, a logo, a scroll wheel, and a linear strip. The gradient follows that LED list. |
| Corsair Vengeance RGB Pro DDR4 | Four sticks. Each has Direct mode and 10 LEDs. The gradient follows the LED list. |
| Corsair Commander PRO | USB `1b1c:0c10`. OpenLinkHub paints one colour. OpenRGB sees the hub with no LED list, so the fallback is Static mode. |
| MSI X470 GAMING PLUS MAX | One Direct LED. It stays a single theme colour. |
| Home Assistant | Lamps listed in `hass.cfg` take one theme colour when they are already on. Lamps that are off are left off. |
