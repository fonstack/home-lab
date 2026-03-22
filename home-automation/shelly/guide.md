# Shelly 1PM Mini Gen3 - Wiring Guide

> **Warning:** Working with mains electricity is dangerous. Always turn off the circuit breaker before doing any wiring. If you are not confident, hire a qualified electrician.

## Device Overview

The **Shelly 1PM Mini Gen3** is a Wi-Fi smart relay with power monitoring. It fits inside a standard switch box and has four terminals:

| Terminal | Function |
|----------|----------|
| **L**    | Live input (mains) |
| **N**    | Neutral input (mains) |
| **SW**   | Switch input (connects to your wall switch) |
| **O**    | Output (switched live to the load) |

## Wire Color Reference

| Color | Wire |
|-------|------|
| Orange | **L** - Live |
| Blue | **N** - Neutral |
| Yellow | **PE** - Protective Earth (ground) |

---

## Setup 1: Simple (Single Switch)

A single switch controlling one light — the most common household setup.

### Before (Original Wiring)

![Simple setup - before Shelly](assets/1pm_simple-pre.png)

In the original circuit, Live (L) enters the switch box and passes through the switch. When the switch is toggled, it sends Live to the light bulb. Neutral (N) is connected directly to the bulb, completing the circuit.

**Connections:**
- **L** (orange) → switch input
- Switch output → light bulb
- **N** (blue) → light bulb
- **PE** (yellow) → carried through but not switching anything

### After (With Shelly 1PM Mini Gen3)

![Simple setup - with Shelly](assets/1pm_simple-post.png)

The Shelly is installed inside **Switch Box 1**, wired between the switch and the light. The physical switch now acts as a signal input to the Shelly rather than directly breaking the live circuit.

**Connections:**
1. **L** (orange) → Shelly **L** terminal *(mains live powers the Shelly)*
2. **N** (blue) → Shelly **N** terminal *(mains neutral powers the Shelly)*
3. Wall switch output → Shelly **SW** terminal *(switch tells the Shelly to toggle)*
4. Shelly **O** terminal → light bulb *(Shelly sends switched live to the bulb)*
5. **N** (blue) → light bulb *(neutral still goes directly to the bulb)*

> The physical switch continues to work as before — flipping it triggers the Shelly's relay. You can also control the light remotely via Wi-Fi / app / Home Assistant.

---

## Setup 2: Two-Way (Two Switches)

Two switches controlling the same light — typical for hallways, staircases, or rooms with two entrances.

### Before (Original Wiring)

![Two-way setup - before Shelly](assets/1pm_2way-pre.png)

In a standard two-way circuit, both switches are **changeover (two-way) switches**. Live (L) enters switch 1's common terminal. Two traveler wires connect the toggle positions of switch 1 to switch 2. Switch 2's common terminal feeds the light. Either switch can toggle the light on or off regardless of the other switch's position.

**Connections:**
- **L** (orange) → switch 1 common
- Switch 1 travelers → switch 2 travelers
- Switch 2 common → light bulb
- **N** (blue) → light bulb
- **PE** (yellow) → carried through

### After (With Shelly 1PM Mini Gen3)

![Two-way setup - with Shelly](assets/1pm_2way-post.png)

The Shelly is installed inside **Switch Box 2**. The two-way switching between switch 1 and switch 2 is preserved — the Shelly sits between switch 2 and the light, intercepting the output.

**Connections:**
1. **L** (orange) → Shelly **L** terminal *(mains live powers the Shelly)*
2. **N** (blue) → Shelly **N** terminal *(mains neutral powers the Shelly)*
3. Switch 2 common output → Shelly **SW** terminal *(switch state signals the Shelly)*
4. Shelly **O** terminal → light bulb *(Shelly sends switched live to the bulb)*
5. **N** (blue) → light bulb *(neutral still goes directly to the bulb)*
6. Travelers between switch 1 and switch 2 remain wired as before

> Both physical switches continue to work — toggling either one sends a state change to the Shelly's SW input, triggering the relay. You also get remote control via Wi-Fi / app / Home Assistant.

---

## Tips

- **Switch mode in Shelly settings:** After installation, configure the switch type in the Shelly app or web UI. Use **"toggle"** for standard flip switches or **"momentary"** for push-button switches.
- **Two-way switch mode:** For the two-way setup, set the Shelly's button type to **"edge"** so it reacts to any state change on the SW input, regardless of direction.
- **Fitting:** The Shelly 1PM Mini Gen3 is compact enough to fit behind most wall switches inside the switch box. Ensure there is adequate ventilation and no wire strain.
- **Power monitoring:** The 1PM variant tracks energy consumption — useful for monitoring which lights or appliances use the most power.
