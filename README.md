# 🔢 Counter Tens Display Sim

**▶️ [Open the live simulator](https://abdul-vahithj.github.io/Counter-Tens-Display-sim/)**, no download needed.

An interactive, single-page simulator for a classic digital electronics lab experiment: a **4-bit binary counter driving a two-digit common-anode 7-segment display**. It follows the carry from the counter all the way to the tens digit and compares five different ways to drive that digit.

## 🎯 What it shows

The circuit counts 0 to 15 in binary and shows the result as a decimal number (00 to 15) on two displays.

- **74LS163** counts the clock pulses (outputs Q3 to Q0).
- **74LS85** comparator raises a flag when the count is greater than 9.
- **74LS83A** adder adds 0 or 6 to correct the count, and its carry **C4** becomes the tens digit.
- **74LS47** decodes the sum into the ones digit on a **common-anode 7-segment display**.

## 🔌 Five ways to drive the tens digit

| Method | How the tens digit is driven |
|---|---|
| **1A · Direct** | Straight from the adder carry C4 |
| **1B · Inverters** | Through four separate inverter gates (74LS04, 74HC14, CD40106B or 74HCT14) |
| **1C · Buffer** | Through a 74LS07 open-collector buffer |
| **2A · Inverter + BJT** | An inverter driving an NPN transistor |
| **2B · Two BJTs** | Two transistors in series |

## 🧮 Features

- **Step the counter** one clock at a time, drag the slider, or press Auto run at 0.5×, 1× or 2× speed.
- **LED and resistor circuit drawing** with the current path, lit and unlit LEDs, and estimated branch currents in mA.
- **Circuit settings** for the C4 LOW and HIGH voltages, LED resistor, LED forward voltage, inverter IC and NPN base resistor.
- **Signal path view** from counter to comparator, adder, decoder and display.
- **Current calculation and electrical checks** for each method, plus a wiring connections list.
- **Timing diagram** for a full 16-state cycle. Click any slot to jump there.
- **Count sequence table** with every counter state. Click a row to load it.
- **Quick comparison table** of the five methods.
- **Light and dark mode**, and a print-friendly layout.

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| ← → | Step the clock |
| Space | Run or pause |
| R | Reset |
| 1 – 5 | Choose a drive method |
| Z | Enlarge the circuit drawing |

## 🚀 How to use it

It is one self-contained HTML file with no install, no build step and no internet connection needed.

1. Download `index.html` (or clone this repo).
2. Open it in any modern browser.

You can also host it with **GitHub Pages**: in the repo's **Settings → Pages**, set the source to the `main` branch and the root folder.

## ⚠️ Note

Currents shown are model estimates. Always confirm them on the bench with a multimeter.
