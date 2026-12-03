<div align="center">

# 4-Bit Shift Register with Parallel Load (Logisim)

**Synchronous 4-bit shift register built in Logisim `2.7.1` combining 4 D flip-flops, 3× 2:1 multiplexers, a shared clock line, and a single mode-select input switching cleanly between Parallel Load (`0`) and Serial Right Shift (`1`).**

[![Logisim](https://img.shields.io/badge/Simulator-Logisim%202.7.1-0071C5?style=for-the-badge)](Mohamed%20Emad%20Fawzy.circ)
[![Digital Logic](https://img.shields.io/badge/Logic-4x%20DFF%20%2B%203x%202%3A1%20MUX-10b981?style=for-the-badge)](Mohamed%20Emad%20Fawzy.circ)

[Open Circuit File (`Mohamed Emad Fawzy.circ`)](Mohamed%20Emad%20Fawzy.circ)

</div>

---

## Circuit Logic Architecture

```mermaid
flowchart LR
  D0["Pin (180,270)<br/>Parallel B0 / Serial In"] --> DFF0["DFF Stage 0"]
  Mode["Mode Select Pin (250,340)<br/>0 = Load · 1 = Shift"] -.-> MUX0 & MUX1 & MUX2
  P1["Parallel B1 (270,220)"] -->|"In 0"| MUX0["2:1 MUX 0"]
  DFF0 -->|"Q0 (In 1)"| MUX0 --> DFF1["DFF Stage 1"]
  P2["Parallel B2 (440,220)"] -->|"In 0"| MUX1["2:1 MUX 1"]
  DFF1 -->|"Q1 (In 1)"| MUX1 --> DFF2["DFF Stage 2"]
  P3["Parallel B3 (580,220)"] -->|"In 0"| MUX2["2:1 MUX 2"]
  DFF2 -->|"Q2 (In 1)"| MUX2 --> DFF3["DFF Stage 3 (Q3)"]
```

---

## Mode & Component Specification (`Mohamed Emad Fawzy.circ`)

| Mode Select (`250, 340`) | MUX Path Selected | Behavior on Rising Clock Edge |
|---|---|---|
| **`0` (Parallel Load)** | Input `0` on `MUX0–2` | Loads all 4 input pins (`(180,270)`, `(270,220)`, `(440,220)`, `(580,220)`) simultaneously into `DFF0–3` |
| **`1` (Serial Shift Right)** | Input `1` on `MUX0–2` | Shifts data right across `DFF0 → DFF1 → DFF2 → DFF3`, taking serial bit-in from `Pin(180,270)` |

### Verified Components (`main` Circuit)
- **4 × D Flip-Flops** (`lib="4"`, placed left-to-right at `(330,250)`, `(460,250)`, `(590,250)`, `(720,250)` — `Q` outputs displayed directly on each flip-flop block)
- **3 × 2:1 Multiplexers** (`lib="2"`, driving `DFF1–3` at `(380,240)`, `(510,240)`, `(640,240)`)
- **5 × Input Pins** (`tristate="false"`: 4 data pins + 1 shared mode select at `(250,340)`)
- **1 × Synchronous Clock** (`(180,180)` wired to every D flip-flop clock input)

---

## Repository Structure

```text
4-Bit-Shift-Register-Logisim/
├── Mohamed Emad Fawzy.circ    # Logisim 2.7.1 circuit XML (main circuit)
└── README.md
```

---

## How to Simulate

1. Download and open **Logisim 2.7.1** (or Logisim-evolution).
2. Open [`Mohamed Emad Fawzy.circ`](Mohamed%20Emad%20Fawzy.circ).
3. Select the **Poke Tool** (hand icon):
   - Set the bottom Mode Select pin (`(250,340)`) to **`0`** to load the 4 parallel data bits, then toggle the Clock (`(180,180)`).
   - Switch the Mode Select pin to **`1`**, set your serial bit on the left input (`(180,270)`), and pulse the Clock (or enable `Simulate -> Ticks Enabled`) to observe bit-by-bit shifting across `DFF0 → DFF3`.

---

## Author

**Mohamed Emad Fawzy**  
GitHub: [@Mo-3mad](https://github.com/Mo-3mad) · LinkedIn: [moo-emad](https://linkedin.com/in/moo-emad)
