# Sonoff + HAA: open your building's intercom door from Apple Home

**English** · [Español](README.es.md) · [PDF guide (Spanish)](Citofono_con_Sonoff_BasicR4_HAA.pdf)

Turn a **Sonoff Basic R4** running **[HAA](https://github.com/RavenSystem/esp-homekit-devices)** into a dry contact wired **in parallel with the door-release button** of an intercom handset. The door then shows up in Apple Home as a **lock**: unlock it from anywhere, it gives a 1-second pulse, and it locks itself again.

It works with any intercom whose door opens by **closing a contact** (a push button that joins two terminals). The tested example is a **Fermax 80447** analog handset ([details](examples/fermax-80447.md)).

<p align="center">
  <img src="images/demo-apple-home.gif" width="220" alt="Unlocking from Apple Home: the gate opens and the lock relocks after 3 s">
  <img src="images/installed.jpg" width="220" alt="Finished installation">
</p>

## Contents
1. [How it works](#how-it-works)
2. [Before you start](#before-you-start)
3. [Modify the Sonoff Basic R4](#1-modify-the-sonoff-basic-r4)
4. [Find the button terminals on your intercom](#2-find-the-button-terminals-on-your-intercom)
5. [HAA configuration](#3-haa-configuration)
6. [Install and test](#4-install-and-test)
7. [Troubleshooting](#troubleshooting)

## How it works

The gate is outside, but everything is installed **inside your home**, next to the intercom handset. The Sonoff presses the door button for you, so you can open the gate from anywhere, without a key.

![How it works: gate, intercom and Sonoff](images/diagram-en.png)

Wiring detail:

```
Intercom terminal A ──●──[ door button ]──●── Intercom terminal B
                      │                   │
              Input L ●──[ Sonoff relay ]─● Output L

Sonoff power: 5 V USB charger → pads 5V / GND (no mains)
```

The relay closes the same two points as the original button for 1 second. The original button keeps working, and removing two wires undoes everything.

## Before you start

> [!WARNING]
> - After this mod the Sonoff **must never be connected to mains (100–240 V) again**. Label the case: *"DO NOT CONNECT 220V – modified"*.
> - Works only for intercoms where the door opens with a **contact** (button). Ask your building management before touching shared installations.
> - You do this at your own risk.

**You need**
- Sonoff Basic R4 (ESP32-C3) already flashed with HAA.
- Soldering iron (to remove one part and solder two wires).
- An old USB cable and a 5 V / 1 A phone charger.
- A multimeter with **diode mode** (a cheap DT830B is fine).
- Two thin wires to the intercom.

## 1. Modify the Sonoff Basic R4

On the Basic R4 (`BASIC R4 V1.0 2023.07.03`) the relay contact sits between **Input L** (COM) and **Output L** (NO). Input L also feeds the mains power supply through the bridge rectifier **DB1 (ABS8)**. Remove DB1 and the relay becomes a **true dry contact**; then power the board with 5 V.

| | |
|---|---|
| ![Label](images/basicr4-label.jpg) | ![Board](images/basicr4-board-top.jpg) |

1. **Remove DB1** (the ABS8 bridge rectifier, red box). No traces need to be cut. The orange circles are the `5V` and `GND` pads for the next step.

   ![DB1, 5V and GND on the bottom of the board](images/basicr4-db1.jpg)

2. **Power with 5 V**: solder a USB cable, **red → `5V` pad**, **black → `GND`** on the programming header. The 5 V rail feeds the relay coil and the 3.3 V regulator (U4), so everything works as before.

   ![USB power wires](images/basicr4-usb-power.jpg)

3. **Check with the multimeter**:
   - Input L ↔ Output L: **open** at rest, **continuity** when the relay is on.
   - Input L and Output L to GND: **open** in every case (isolated).

| Relay off | Relay on |
|---|---|
| ![Off](images/relay-test-off.jpg) | ![On](images/relay-test-on.jpg) |

> Don't power the Sonoff from the intercom wiring. It has no 3 V or 5 V DC (typically ~12 V AC for the door strike plus audio lines), the ESP32-C3 draws peaks of ~300 mA that add noise to the audio and load the building's shared supply, and at 3.3 V the relay won't switch.

## 2. Find the button terminals on your intercom

This is the button the Sonoff will press for you: the **door button** (key icon) on the intercom handset.

| | |
|---|---|
| ![Door button on the Fermax 80447](images/fermax-80447-button.jpg) | ![Door button, handset off the hook](images/fermax-80447-button-handset-off.jpg) |

Inside, this button joins two of the terminals where the building's wires arrive. Find which two:

1. Open the handset and find the **door-release button** (the key icon). Don't confuse it with the **hook switch** of the handset.
2. Set the multimeter to **diode mode (▶|)**. Touch the probes together: it should read ~000. Apart: `1`.
3. Measure from **each pole of the button** to **each terminal** of the terminal block.
   - **000–020** → direct connection ✅
   - **~250–1000** → goes through a component, ignore
   - **`1`** → open
4. The two terminals that read ~000, one for each pole of the button, are the ones you want.

In the Fermax 80447 they were terminals **1** and **3** of the CN1 block, and the door button is the metal tab on the right (P1):

![Fermax 80447: terminal block CN1 and door button P1](images/fermax-80447-open.jpg)

> Diode mode works well even with the intercom powered, because you only care about copper-to-copper readings. On some cheap meters the Ω range misbehaves (e.g. `-1` with probes touching) — use diode mode instead.

## 3. HAA configuration

[`config/lock-basicr4.json`](config/lock-basicr4.json):

```json
{"c":{"io":[[[4,6],2],[[5],6,0,2,1,2000],[[9],6]],"c":1,"l":6,"b":[[9,5]]},"a":[{"t":4,"i":3,"s":1,"0":{"r":[[4,1,1]]},"1":{"r":[[4]]},"b":[[9]]}]}
```

| Key | Meaning |
|---|---|
| `"t":4` | [Lock Mechanism](https://github.com/RavenSystem/esp-homekit-devices/wiki/lock-mechanism). Away from home or with the phone locked, iOS asks for Face ID / passcode. |
| `"0":{"r":[[4,1,1]]}` | On **unlock**: relay GPIO 4 on with a **1 s pulse** (third value = inching time). |
| `"1":{"r":[[4]]}` | On **lock**: relay off. |
| `"i":3` | **Auto-lock after 3 s** (lock inching time). |
| `"s":1` | Start **locked** after a power cut, so the door never opens by itself. |
| `"b":[[9]]` | The Sonoff button also gives the pulse. GPIO 5 was left out of the actions to avoid openings from noise. |
| `"b":[[9,5]]` (in `c`) | **Hold the Sonoff button ~8 s** to enter setup mode. |

Basic R4 pins: relay GPIO 4, LED GPIO 6, button GPIO 9, extra input GPIO 5.

**Loading it**
1. If the device was paired as a switch, **remove it from Apple Home** first.
2. Enter setup mode (hold the button ~8 s), open the setup page, paste the JSON and **reset the HomeKit pairing**.
3. Add it again in Apple Home.

Changes that keep the same service type (e.g. tweaking `i`) don't need re-pairing.

## 4. Install and test

Connect **Input L → one button terminal** and **Output L → the other**. There's no polarity. Put the new wires under the same screws as the existing ones, without removing anything.

![Fermax 80447: Sonoff wires on terminals 1 and 3](images/fermax-80447-wired.jpg)

Test it on site before closing everything: the Sonoff hangs from its USB cable, already wired to the intercom, and you unlock from Apple Home. Then fit it in a wall box.

| On-site test | Fitted in the wall box |
|---|---|
| ![On-site test](images/on-site-test.jpg) | ![Sonoff in the wall box](images/sonoff-in-wall-box.jpg) |

**Acceptance tests**
1. The intercom's own button still opens the door.
2. Unlocking from Apple Home gives a ~1 s pulse, the door opens and the app returns to *Locked* after ~3 s.
3. From outside, on cellular data, it asks for Face ID / passcode and opens.
4. Unplugging and re-plugging the charger does **not** open the door.

## Tested intercoms

| Intercom | Button terminals | Notes |
|---|---|---|
| Fermax 80447 (analog 4+N, board 924191-26501) | CN1 **1** and **3** | [details](examples/fermax-80447.md) |

Tried it on another model? Open an issue or PR with the terminals and a photo.

## Troubleshooting

- **The relay pulses but the app stays on *Unlocked*.** Auto-lock is `"i"` for Lock Mechanism, not `"d"`.
- **Changed from switch to lock and nothing works.** Remove the accessory from Apple Home, load the JSON with a HomeKit pairing reset and add it again.
- **Can't reach the setup hotspot** (Mac, iPad, Android). With the device in setup mode, open **`http://SONOFF_IP:4567`** from the local network. Find the IP in your router or with an app like Fing.
- **Entering setup mode.** Toggling 8 times from Home isn't practical with a pulsed lock; hold the Sonoff button ~8 s.
- **Multimeter shows `-1` in Ω.** Use diode mode (see step 2).

## Credits

- [HAA by RavenSystem](https://github.com/RavenSystem/esp-homekit-devices).

## License

[MIT](LICENSE). Mains-powered devices and shared building installations can be dangerous: do this at your own risk.
