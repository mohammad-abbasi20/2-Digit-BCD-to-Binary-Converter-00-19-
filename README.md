# 2-Digit-BCD-to-Binary-Converter-00-19-
A practical Digital Logic Design project implementing a 2-digit BCD-to-Binary converter (00–19) on a solderless breadboard using basic 74LS TTL logic gates (SN74LS08N, SN74LS86N, SN74LS32N) without a dedicated adder IC or microcontroller.


![Project Preview](images/project-preview.jpg)

---

## 📋 Academic Information

* **Course:** Digital Logic Design
* **Supervisor:** Dr. Ayman Abu Al-Rub
* **Prepared by:** `[mohammad al-abbasi]`
* **Student ID:** `[202412429]`
* **Circuit Type:** Combinational Logic Circuit

---

## 📖 Project Description

This project demonstrates the design and hardware implementation of a **2-digit BCD-to-Binary converter** covering the decimal range **`00` to `19`**. The decimal input is entered in **Binary-Coded Decimal (BCD)** format through 5 slide switches and converted instantaneously into its equivalent **5-bit binary value**, displayed on 5 LEDs with binary weights from $2^0 = 1$ to $2^4 = 16$.

The entire circuit is built using only basic **74LS series TTL logic gates** (`AND`, `XOR`, `OR`) without relying on a dedicated 4-bit parallel adder IC (`7483`) or a microcontroller, highlighting the practical application of half-adder/full-adder construction and Boolean logic minimization.

---

## ⚙️ Mathematical Principle & Boolean Equations

The decimal input is represented by 5 switches:
* **Tens bit ($T_0$):** `0` for `00–09`, and `1` for `10–19`.
* **Units BCD bits ($U_3, U_2, U_1, U_0$):** weighted `8, 4, 2, 1` (`0000` to `1001`).

Conversion works by adding binary ten (**`1010`**) to the units nibble whenever the tens switch is active ($T_0 = 1$):

$$\text{Binary Output} = 10 \cdot T_0 + U = (1010)_2 \cdot T_0 + (U_3 U_2 U_1 U_0)_2$$

Using combinational logic and half-adder stages, the simplified output equations ($S_4 S_3 S_2 S_1 S_0$) are:

* $S_0 = U_0$ *(Weight 1)*
* $S_1 = U_1 \oplus T_0$ *(Weight 2)*, with intermediate carry $C_2 = U_1 \cdot T_0$
* $S_2 = U_2 \oplus C_2$ *(Weight 4)*, with intermediate carry $C_3 = U_2 \cdot C_2$
* $S_3 = (U_3 \oplus T_0) \oplus C_3$ *(Weight 8)*
* $S_4 = (U_3 \cdot T_0) + C_3$ *(Weight 16)*

---

## 🧩 Bill of Materials (Components)

| Component | Part Number / Specs | Qty | Role in Circuit |
| :--- | :--- | :-: | :--- |
| Quad 2-Input **AND** Gate IC | `SN74LS08N` (14-Pin DIP) | 1 | Generates carry signals ($C_2, C_3, X$) — 3 gates used |
| Quad 2-Input **XOR** Gate IC | `SN74LS86N` (14-Pin DIP) | 1 | Computes sum bits ($S_1, S_2, S_3$) — all 4 gates used |
| Quad 2-Input **OR** Gate IC | `SN74LS32N` (14-Pin DIP) | 1 | Computes MSB output ($S_4$) — 1 gate used |
| Solderless Breadboard | 60+ columns | 1 | Component mounting and interconnection |
| DC Power Supply | `5V DC` | 1 | Powers TTL ICs and input logic rails |
| 3-Pin SPDT Slide Switches | Miniature Breadboard Type | 5 | Logic inputs for `T0` and `U3..U0` (`+5V` or `GND`) |
| Light-Emitting Diodes (LEDs) | `5mm Red LEDs` | 5 | Displays 5-bit binary output (`S4..S0`) |
| Current-Limiting Resistors | `220 Ω` – `330 Ω` | 5 | Protects output LEDs from overcurrent |
| Solid Jumper Wires | Assorted colors | Set | Pin-to-pin breadboard wiring |

---

## 🔌 Wiring Guide

> **⚠️ Safety & Setup Notes:**
> 1. Always disconnect the `5V` power supply while placing components and routing wires.
> 2. Mount all three 14-pin ICs across the center trench with the **semicircular notch facing LEFT** (Pin `1` is bottom-left, counting counter-clockwise to Pin `14` at top-left).
> 3. Insert each 3-pin slide switch **horizontally across 3 separate adjacent columns** (never vertically in one column) to prevent shorting `+5V` directly to `GND`.

### 1. Power & I/O Connections
* **All 3 ICs (`74LS08`, `74LS86`, `74LS32`):** Pin **`14`** ➡️ **`+5V`** | Pin **`7`** ➡️ **`GND`**.
* **5 Slide Switches (`T0, U3, U2, U1, U0`):**
  * Left Pin (`1`) ➡️ **`+5V`** (Slider LEFT = Logic `1`).
  * Middle Pin (`2` - COM) ➡️ **Signal output** to the ICs / LED `S0`.
  * Right Pin (`3`) ➡️ **`GND`** (Slider RIGHT = Logic `0`).
* **5 Output LEDs (`S4, S3, S2, S1, S0`):**
  * Long leg (`+` Anode) ➡️ Signal output from IC (or `U0` switch).
  * Short leg (`-` Cathode) ➡️ Resistor (`220–330 Ω`) ➡️ **`GND`**.

### 2. Pin-to-Pin Signal Table

| # | IC & Gate | Input 1 | Input 2 | Output Pin | Destination | Expression |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- |
| 1 | Direct Wire | `U0` middle pin | — | — | **LED `S0`** (Weight 1) | $S_0 = U_0$ |
| 2 | `74LS86` (XOR 1) | Pin `1` ⬅️ `U1` | Pin `2` ⬅️ `T0` | Pin `3` | **LED `S1`** (Weight 2) | $S_1 = U_1 \oplus T_0$ |
| 3 | `74LS08` (AND 1) | Pin `1` ⬅️ `U1` | Pin `2` ⬅️ `T0` | Pin `3` (`C2`) | `74LS08` Pin `5` & `74LS86` Pin `5` | $C_2 = U_1 \cdot T_0$ |
| 4 | `74LS86` (XOR 2) | Pin `4` ⬅️ `U2` | Pin `5` ⬅️ `C2` | Pin `6` | **LED `S2`** (Weight 4) | $S_2 = U_2 \oplus C_2$ |
| 5 | `74LS08` (AND 2) | Pin `4` ⬅️ `U2` | Pin `5` ⬅️ `C2` | Pin `6` (`C3`) | `74LS86` Pin `13` & `74LS32` Pin `2` | $C_3 = U_2 \cdot C_2$ |
| 6 | `74LS86` (XOR 3) | Pin `9` ⬅️ `U3` | Pin `10` ⬅️ `T0` | Pin `8` (`Y`) | `74LS86` Pin `12` | $Y = U_3 \oplus T_0$ |
| 7 | `74LS86` (XOR 4) | Pin `12` ⬅️ `Y` | Pin `13` ⬅️ `C3` | Pin `11` | **LED `S3`** (Weight 8) | $S_3 = Y \oplus C_3$ |
| 8 | `74LS08` (AND 3) | Pin `9` ⬅️ `U3` | Pin `10` ⬅️ `T0` | Pin `8` (`X`) | `74LS32` Pin `1` | $X = U_3 \cdot T_0$ |
| 9 | `74LS32` (OR 1) | Pin `1` ⬅️ `X` | Pin `2` ⬅️ `C3` | Pin `3` | **LED `S4`** (Weight 16) | $S_4 = X + C_3$ |

---

## ✅ Verification & Truth Table

| Decimal | `T0` (10) | `U3` (8) | `U2` (4) | `U1` (2) | `U0` (1) | Binary Output (`S4 S3 S2 S1 S0`) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **00** | 0 | 0 | 0 | 0 | 0 | `0 0 0 0 0` |
| **01** | 0 | 0 | 0 | 0 | 1 | `0 0 0 0 1` |
| **05** | 0 | 0 | 1 | 0 | 1 | `0 0 1 0 1` |
| **09** | 0 | 1 | 0 | 0 | 1 | `0 1 0 0 1` |
| **10** | 1 | 0 | 0 | 0 | 0 | `0 1 0 1 0` |
| **12** | 1 | 0 | 0 | 1 | 0 | `0 1 1 0 0` |
| **15** | 1 | 0 | 1 | 0 | 1 | `0 1 1 1 1` |
| **16** | 1 | 0 | 1 | 1 | 0 | `1 0 0 0 0` |
| **17** | 1 | 0 | 1 | 1 | 1 | `1 0 0 0 1` |
| **18** | 1 | 1 | 0 | 0 | 0 | `1 0 0 1 0` |
| **19** | 1 | 1 | 0 | 0 | 1 | `1 0 0 1 1` |

*(Note: Units combinations `1010` through `1111` are unused/invalid in BCD).*

---



