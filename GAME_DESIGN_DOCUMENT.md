# KAIJU: COMIC RAMPAGE — Game Design Document (GDD)

## 1. High Concept & Vision
**Kaiju: Comic Rampage** is a fast-paced, cel-shaded comic-ink top-down 3/4 isometric action roguelite inspired by **Godzilla**, **War of the Monsters**, **Hades**, and **TMNT: Shredder's Revenge**.

Players take control of an atomic Kaiju rampaging across multi-wave neon Tokyo districts and the Hollow Earth Rift—shattering towering skyscrapers, dodging military artillery, dueling rival titans, and spending harvested resources at **Hollow Earth Shrines**, **Black-Market Tech Dealers**, and the persistent **Apex DNA Hub**.

---

## 2. Visual Direction & Scale Philosophy
- **Art Style:** Cel-shaded comic-ink with bold black outlines, vibrant cyan/magenta/gold energy effects, jagged comic impact starbursts, dynamic screen-edge speed lines, and an angled comic-book HUD.
- **War of the Monsters Proportions:**
  - **City Grid:** Seamless mirrored 640×360 isometric street blocks across a 1920×1200 arena so avenues and crosswalks feel realistically narrow relative to giant monsters.
  - **Skyscrapers:** Towering 360–450px tall destructible buildings (`1.7x–2.2x` the Kaiju's height) that crumble into smoking rubble piles when smashed.
  - **Military Units vs. Titans:** Tanks are human-scale (`66–78px`), Rival Kaiju and Mechs stand `122–175px`, the player Kaiju stands ~`210px`, and Sector Bosses tower at `250px`.
- **Shredder's Revenge-Inspired Articulated Movement:**
  - The Kaiju is rigged into **4 articulated illustrated sprite layers** (Tail, Back Leg, Front Leg, Upper Torso/Head) for alternating striding legs with knee lift, whipping tail motion, dynamic forward sprint-lean, squash-and-stretch impact physics, and comic-outlined footstep dust clouds.

---

## 3. Controls & Cross-Platform Support (PC & Android)

### PC (Keyboard + Mouse)
| Action | Input |
| :--- | :--- |
| Move (Smooth 360° Acceleration) | `W` `A` `S` `D` or Arrow Keys |
| 3-Hit Claw & Tail Combo | `Left Click` or `J` |
| Atomic Burst Beam (Mouse-Aimed) | Hold `Right Click` or `K` |
| Seismic Leap Stomp | `Space` |
| Dash-Cancel / Perfect Dodge | `Shift` |
| Enter Hollow Earth Shrine | `E` |
| Close Merchant Menu | `Esc` |

### Android / Mobile (Multi-Touch)
- **Auto-Detection & Manual Toggle:** Touch controls appear automatically on touch devices/narrow viewports and can be toggled anytime via the **`📱 TOUCH`** HUD button.
- **Left Virtual Analog Joystick:** Smooth 360° multi-touch steering with `touch-action: none` to prevent browser scrolling/zooming.
- **Right Ergonomic Action Pad:** Dedicated multi-touch **COMBO**, **BEAM** (hold), **STOMP**, and **DASH** buttons with live cooldown overlays and **smart Auto-Aim** targeting the nearest threat.

---

## 4. Core Combat & Game Feel
1. **3-Hit Melee Combo Chain:**
   - **Hit 1 — Claw Slash:** Fast cyan crescent arc with forward lunge.
   - **Hit 2 — Cross-Rip:** Reverse yellow-cyan swipe with wider arc.
   - **Hit 3 — Giga Tail Cyclone:** Massive 300° magenta/cyan/white comic ring with heavy knockback, building-shattering damage, and **impact hitstop (freeze-frames)**.
2. **Dash-Cancel & Perfect Dodge:** Cancels attack recovery with invulnerability frames (i-frames) and glowing cyan ghost afterimages. Dodging near an enemy projectile triggers **PERFECT DODGE!**, restoring Burst energy.
3. **Seismic Leap Stomp:** True vertical jump arc that clears ground bullets before slamming down with dual comic shockwaves.
4. **Mouth-Aligned Atomic Burst Beam:** Continuous piercing plasma beam draining Burst energy (which regenerates automatically when not firing).
5. **Combo & Destruction Multiplier:** Rapid hits build the **Combo (x1–x99)** starburst badge, multiplying Destruction score and triggering **CRITICAL!** status at high streaks.

---

## 5. Multi-Level Campaign & Bosses
Each level consists of **2 escalating military/titan waves**, followed by a **Rival Titan Boss** (with escorts). Defeating the boss spawns the **Hollow Earth Crystal Merchant Shrine** in the arena center to buy upgrades and warp to the next level.

| Level | District | Visual Theme | Boss | Boss Attack Patterns |
| :--- | :--- | :--- | :--- | :--- |
| **Level 1** | Shinjuku Neon District | Cyan/Magenta Neon Tokyo | **Mecha-Tyrant MK.IX** | 3-way plasma spread, radial nova ring, telegraphed orbital strike |
| **Level 2** | Shibuya Reactor Meltdown | Crimson/Amber Overdrive | **Solar Overlord MK.X** | Expanded nova ring, rapid siege telegraphs, high-speed volleys |
| **Level 3** | Hollow Earth Rift | Bioluminescent Cyan/Violet | **Omega Apex-Zero** | Dense bullet rings, heavy telegraphed strikes, elite escorts |
| **Level 4+** | Endless Apex Loop | Cycling Districts (+55% Boss HP/loop) | Escalating Apex Titans | Scaled speed, health, and damage for endless high-score runs |

---

## 6. Enemy Roster (7 Illustrated Normal Classes)
1. **Battle Tank** — Standard armored rail-cannon vehicle.
2. **Siege Artillery Tank** — Cyan-steel heavy tank that fires telegraphed mortar strike zones.
3. **Crimson Heavy Tank** — Elite fast tank firing twin plasma bursts.
4. **Magma Rival Kaiju** — Blazing volcanic-red rival kaiju that charges into melee range and fires magma blasts.
5. **Striker Mecha** — Gold/violet bipedal Anti-Kaiju Mecha firing 3-way plasma spreads.
6. **Cyber-Interceptor Mecha** — Agile cyan-steel flanking Mecha that strafes and circles the player.
7. **Plasma Defense Obelisk** — Stationary obsidian-magenta crystal battery firing high-velocity rail bolts.

---

## 7. Economy, Merchants & Persistent Progression
- **💠 Bio-Cores (Run Currency → Hollow Earth Shrine):**
  - *Giga Tail Cyclone* (+40% combo radius, +35% damage)
  - *Spiral Atomic Ray* (Crimson-cyan widened beam, +55% DPS)
  - *Tectonic Stomp* (+50% stomp radius, destroys enemy projectiles)
  - *Titan Regeneration* (+45% instant heal, +6 HP/sec passive regen)
- **⚡ Salvage Credits (Run Currency → Black-Market Tech Dealer):**
  - *Auto-Homing Pods* (3rd combo hit launches 4 homing plasma missiles)
  - *Reactive Exo-Plating* (+170 Max HP, -22% damage taken)
  - *Hyper-Nitro Dash* (+22% move speed, halved Dash cooldown + shockwave)
  - *Syndicate Nano-Repair* (Repeatable: +220 HP & 100% Burst refill)
- **🧬 Apex DNA (Persistent Currency → Apex DNA Hub, saved in `localStorage`):**
  - Earned from defeating bosses and high Destruction scores.
  - Permanent multi-rank upgrades: **Apex Vitality** (Max HP), **Atomic Fury** (Damage), **Predator Stride** (Speed), and **Titan Greed** (Loot drops).

---

## 8. Technical Architecture
- **Self-Contained Single-File Build (`index.html`):** Zero external runtime dependencies; all cel-shaded PNG/JPEG sprites are base64-embedded and rendered via high-DPI HTML5 `<canvas>` with Y-sorted painter's depth.
- **Procedural Web Audio Synthesizer:** Real-time Web Audio API synthesis for slashes, tail cyclones, stomps, dashes, dodges, atomic beam hum, explosions, and shop chimes (with one-click mute toggle).
- **Zero-Install Deployment:** Runs directly by opening `index.html` in any modern desktop or Android browser, or served over any static web host.
