# Tested: Fermax 80447

**English** · [Español](fermax-80447.es.md) · [Back to the guide](../README.md)

- **Fermax** analog handset, 4+N system, **REF 80447**, board **924191-26501**.
- Terminal block **CN1**: terminals **1, 2, 3, 4, 6**. **CN2**: 4 colored wires to the earpiece.
- **SW1** (blue block) = hook switch. **It is not the door button.**
- **P1** = door-release button (key icon). Mechanical and exposed: a metal **tab** and a **rod** that touch when pressed.

| Closed | Open |
|---|---|
| ![Closed](../images/fermax-80447-closed.jpg) | ![Open](../images/fermax-80447-open.jpg) |

## Measurements (diode mode, intercom powered)

| CN1 terminal | P1 tab | P1 rod |
|---|---|---|
| 1 | open | **002 ✅** |
| 2 | 475 | open |
| 3 | **002 ✅** | open |
| 4 | 267 | open |
| 6 | 998 | open |

**Result: the door button joins CN1 terminals 1 and 3.**

## Wiring

- Sonoff **Input L → CN1 terminal 1**, **Output L → CN1 terminal 3** (no polarity).
- New wires go under the same screws as the existing ones.

![Wired](../images/fermax-80447-wired.jpg)
