# Smart Bird Feeder Camera (Tapo C121 + Frigate + Home Assistant)

A hardwired, factory-looking local smart bird feeder camera build with **zero cloud dependencies** and **zero subscriptions**.

* **Camera:** TP-Link Tapo C121 (2K+ Black, IP66 weatherproof, native RTSP/ONVIF, 5V USB-C)
* **Housing:** Wasserstein Bird Feeder Camera Case (adapted for Tapo C121 via custom 3D-printed cradle)
* **Pole:** Gtongoko 63" 1-inch hollow steel pole (power wire concealed internally)
* **Power:** Always-on 12V DC supply → buried 18/2 cable → `LM2596` buck converter tuned to `5.10V` → 90° USB-C plug
* **NVR & AI Species ID:** Frigate NVR + `YetAnother-WhosAtMyFeeder` → Home Assistant

---

## 1. Bill of Materials (BOM)

| Item | Notes |
| :--- | :--- |
| **TP-Link Tapo C121** (`2K+ Black`) | IP66 outdoor-rated wired camera, 5V USB-C, local RTSP (`stream1` 2K + `stream2` sub-stream) |
| **Wasserstein Bird Feeder Camera Case** | Universal Blink/Wyze/Ring compartment; large enough to house the C121 with a printed spacer |
| **Gtongoko 63" 1" Bird Feeder Pole** | Hollow 1" black metal tube (`5`-prong base + top mounting plate) |
| **12V DC 1A–2A Power Supply** | Always-on indoor/covered adapter (not connected to a switched landscape lighting transformer) |
| **18/2 Direct-Burial Cable** | Buried low-voltage run from power supply to the base of the hollow pole |
| **`LM2596` DC-DC Buck Converter** | Steps `12V DC` down to `5.10V DC` near the top of the pole to avoid 5V cable voltage drop |
| **90° USB-C Power Pigtail** | Low-profile right-angle plug for tight clearance inside the Wasserstein rear bay |
| **5A Fast-Acting Inline Fuse** *(optional)* | Placed on the `12V` positive feed near the power supply |
| **Rubber Grommet + Silicone/Heat-Shrink** | Weather-seals the wire entry hole near the base of the pole and connections |

---

## 2. Power & Hidden Pole Wiring Diagram

> [!IMPORTANT]
> Do **not** tap a 12V AC landscape lighting line—landscape transformers output AC and are typically switched OFF during the day when birds visit. Run a dedicated always-on **12V DC** feed instead.

```text
[Always-On 12V DC PSU (1-2A)]
        │
        ├──(+)──[ Optional 5A Inline Fuse ]──┐
        └──(-)───────────────────────────────┼──▶ Buried 18/2 Cable (12V DC)
                                             │
                                             ▼
                       [ Base of Hollow 1" Steel Pole ]
                       (Drill small hole + rubber grommet
                        just above the 5-prong ground stake)
                                             │
                                  Routed inside pole
                                             │
                                             ▼
                       [ Top of Pole / Weatherproof Pod ]
                       LM2596 Buck Converter (Pre-tuned 5.10V)
                                             │
                                  90° USB-C Pigtail
                                             │
                                             ▼
                       [ Tapo C121 inside Wasserstein Case ]
```

---

## 3. Pre-Install Bench Checklist

### A. Pre-Tune the `LM2596` Buck Converter
1. Connect the `LM2596` inputs (`IN+` / `IN-`) to your `12V DC` power supply on the bench.
2. Measure `OUT+` / `OUT-` with a multimeter and adjust the multi-turn brass trimpot until it reads **`5.10V`** *(compensates slightly for USB-C cable/connector resistance under load)*.
3. Lock the trimpot screw with a tiny dab of hot glue or nail polish so outdoor vibration never shifts the voltage.
4. Solder the `90°` USB-C power pigtail onto `OUT+` / `OUT-`, insulate with heat-shrink, and test power-up on the Tapo C121 before installing outdoors.

### B. Configure Tapo C121 for Local RTSP (Frigate)
1. Power the C121 on the bench and adopt it in the Tapo app on your **2.4 GHz** Wi-Fi network.
2. Assign a static DHCP reservation on your router.
3. In the Tapo app: **Device Settings → Advanced Settings → Camera Account** → create a local username & password (this enables local RTSP & ONVIF).
4. Optional: Disable cloud recording/alerts once Frigate is ingesting the stream cleanly.

### C. Check Close-Focus Sharpness (Optional Lens Mod)
Security cameras are factory-focused at several feet away. Once the Wasserstein feeder arrives:
1. Stream the C121 live view and hold it at the exact perch distance inside the Wasserstein bay.
2. If birds at perch range (`~6–12 in`) appear soft/blurry, perform the Tapo C120/C121 close-focus adjustment:
   * **CRITICAL:** Remove any microSD card *before* prying open the casing (splitting the case with a card inserted can snap the reader slot).
   * Carefully release the 3 clips on the front black bezel, remove the 2 internal heatsink screws, and slightly rotate/loosen the lens while watching the live stream aimed at a dummy target at perch distance.
   * Reseal the housing cleanly before mounting outdoors.

---

## 4. 3D Printing & CAD (`cad/`)

* Custom mounts and enclosures (Tapo C121 Wasserstein bay cradle + `LM2596` weatherproof pole pod) live in [`cad/`](cad/README.md).
* **Material:** **PETG** or **ASA** is strongly recommended for outdoor summer heat resistance (`~80°C` vs PLA's `~60°C`). Standard PLA works fine for initial indoor test-fitting.

---

## 5. Software Integration Templates

* **Frigate NVR:** See [`frigate/bird_feeder.example.yml`](frigate/bird_feeder.example.yml) for `go2rtc` restreaming + `bird` object tracking.
* **AI Bird Species Identification:** See [`docker/docker-compose.example.yml`](docker/docker-compose.example.yml) and [`docker/.env.example`](docker/.env.example) for running [`YetAnother-WhosAtMyFeeder`](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) alongside Frigate and Home Assistant.
