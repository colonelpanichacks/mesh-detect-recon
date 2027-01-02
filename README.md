<div align="center">

<pre>
███╗   ███╗███████╗███████╗██╗  ██╗   ██████╗ ███████╗████████╗███████╗ ██████╗████████╗
████╗ ████║██╔════╝██╔════╝██║  ██║   ██╔══██╗██╔════╝╚══██╔══╝██╔════╝██╔════╝╚══██╔══╝
██╔████╔██║█████╗  ███████╗███████║   ██║  ██║█████╗     ██║   █████╗  ██║        ██║   
██║╚██╔╝██║██╔══╝  ╚════██║██╔══██║   ██║  ██║██╔══╝     ██║   ██╔══╝  ██║        ██║   
██║ ╚═╝ ██║███████╗███████║██║  ██║   ██████╔╝███████╗   ██║   ███████╗╚██████╗   ██║   
╚═╝     ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝   ╚═════╝ ╚══════╝   ╚═╝   ╚══════╝ ╚═════╝   ╚═╝   

────────────────────────────────────── R E C O N ───────────────────────────────────────
</pre>

<img src="board.jpg" alt="The Mesh Detect board: a Heltec V3 and a XIAO ESP32 on one PCB" width="420" />

### The OUI SPY firmware for the Mesh Detect board

Every OUI SPY mode and drone Remote ID, on the fleet's mesh and out over Meshtastic LoRa.

**[Web Flasher](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/)** &nbsp;&middot;&nbsp; **[OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app)** &nbsp;&middot;&nbsp; **[The board](https://github.com/colonelpanichacks/mesh-detect)** &nbsp;&middot;&nbsp; **[Get one](https://colonelpanic.tech)**

</div>

---

## Flash it

Plug the XIAO ESP32-S3 into a computer, open the page in Chrome or Edge, and click Connect. No PlatformIO needed.

**[colonelpanichacks.github.io/mesh-detect-recon/flasher/](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/)**

The same page also installs the three [drone-mesh-mapper](https://github.com/colonelpanichacks/drone-mesh-mapper) builds (Standard, Node Remote, Node Home). After the first USB install, Mesh Detect Recon updates over the air from the [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app).

**Newest build: Jan 1 2027 19:58.** On an earlier one? Install it from the flasher, and leave **Erase device** unticked to keep your settings.

- A Wi-Fi detector beside the Bluetooth one: your signature list on 2.4 GHz Wi-Fi, devices looking for a network included. Pick it in the app, as the mode of the board.
- Long signature lists sent over the mesh arrive whole: lost pieces are asked for again. Beeps always end on time, also while the board is busy.
- Its Bluetooth can be shown, hidden or off: from the app, or from a home OUI SPY Recon, over the mesh. A board set as a remote hides by itself, unless a phone is paired with it; for 3 minutes after it powers up its name shows.
- One board is one node in the app: its motion sensor no longer shows up as a second one. And the board says whether its wardriving is on, with a switch for it in the app.
- Deepwoods: it learns the devices around a quiet place, then says when a new one comes. Start it, watch it and clear what it learned from the app, over USB, Bluetooth or the fleet's mesh.
- Since Dec 24: steadier Bluetooth, and LoRa sending works on a quiet mesh.

---

## What it does

A Mesh Detect running this firmware does what an OUI SPY does, and sends it over the mesh.

- **Every OUI SPY mode**, switched from the OUI SPY Recon app.
- **Drone Remote ID.**
  - Bluetooth Remote ID is always on.
  - Wi-Fi Remote ID is off by default (`mdetect wifi on`), because it takes radio time from the mesh.
- **The fleet's ESP-NOW mesh.**
  - It relays every node's detections and adds its own.
  - No duplicates, and no relay storms.
- **Meshtastic over the Heltec V3.**
  - Detections, drones and sensor readings go out over LoRa.
  - Those from a far Recon, OUI SPY or Mesh Detect come back the same way.
  - Sending is off until you type `mdetect lora on`.
- **Three links, all carrying the same feed:**
  - **USB to the app**, on a computer or an Android phone over USB-C;
  - **USB to an OUI SPY Recon**: type `usblink on` on the Recon, then plug the Mesh Detect into the Recon's USB-C. The Recon shows its detections as if its own mesh had heard them;
  - **Bluetooth to the app**, with PIN `123456`.

---

## Set up the Heltec

The Heltec V3 carries everything over LoRa. In the Meshtastic app, set its **Serial** module:

| Setting | Value |
|---|---|
| `serial.enabled` | true |
| `serial.mode` | TEXTMSG |
| `serial.baud` | BAUD_115200 |
| `serial.rxd` | 19 |
| `serial.txd` | 20 |

Put its primary channel on a **private channel of your own** before you turn LoRa on. Never use a public channel. Every node that should hear it needs the same channel and region.

---

## Wiring

These are the Mesh Detect PCB's own pins, the same ones every Mesh Detect firmware uses:

| XIAO ESP32-S3 | Goes to |
|---|---|
| D4 (GPIO5) TX | Heltec pin 19 (RX) |
| D5 (GPIO6) RX | Heltec pin 20 (TX) |
| GPIO21 | User LED (low = on) |
| GPIO1 (D0) | NeoPixel, where fitted |

A board wired the other way round is found by itself.

---

## Console commands

Type these in the app's **Console**, or over USB.

| Command | What it does |
|---|---|
| `mdetect` | Shows the Meshtastic link. `"line":1` means the Heltec is there, `"uart":1` that it has said something. `"tx"` counts what was sent. |
| `mdetect lora on` / `off` | Turns sending over LoRa on or off. |
| `mdetect wifi on` / `off` | Turns Wi-Fi Remote ID on channel 6 on or off. |
| `mdetect gap <s>` | Sets the gap between two LoRa messages, 5 s or more (15 s by default). |
| `mdetect swap` | Swaps the Heltec's two pins. |
| `usblink` | Shows the USB link to a Recon. |

---

## Linking to a Recon over USB

1. On the Recon, type `usblink on`. It stays on until you turn it off.
2. Unplug the Recon from any computer.
3. Plug the Mesh Detect into the Recon's USB-C.

The Recon's port only charges, so the Mesh Detect needs its own power: a battery, or a powered USB-C OTG adapter between the two. While `usblink` is on, the Recon's USB-C is not a console. `usblink off` gives it back.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| No port in the list | Try another cable: charge-only cables show no port. Hold **BOOT** while you plug it in. |
| The install stopped partway | Hold **BOOT** while you plug it in, then install again with **Erase device** ticked. |
| Nothing over LoRa | Check the Heltec's serial settings above. `mdetect` should show `"line":1` (the Heltec is there). Sending also needs `mdetect lora on`. |
| The Recon doesn't link over USB | Unplug the Recon from any computer first, and power the Mesh Detect on its own. `usblink` on the Recon shows the link. |

---

## The board

Kits, PCBs and pre-flashed boards: [colonelpanic.tech](https://colonelpanic.tech). Build guide and enclosures: [mesh-detect](https://github.com/colonelpanichacks/mesh-detect).

For research purposes only. Use at your own risk, and follow your local laws.

## License

MIT, see [LICENSE](LICENSE).
