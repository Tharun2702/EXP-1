<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 3 33 17 PM" src="https://github.com/user-attachments/assets/214454e9-e83e-4859-9f02-d1c1cc6fa7b4" />## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Tharun.R | **Reg. No.:** | 26016280 |
|---|---|---|---|
| **Date:** | 29/11/2026| **Batch / Section:** |2026/AIDS |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram



**Figure 1:** KVL verification circuit
<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 1 48 54 PM" src="https://github.com/user-attachments/assets/47eed350-0518-4e6b-b031-79157fa99cfa" />

### B. KCL circuit diagram
<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 1 50 32 PM" src="https://github.com/user-attachments/assets/f0cd3a98-528e-43dc-ba20-21668cd5e3cd" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation


<img width="1536" height="801" alt="WhatsApp Image 2026-11-26 at 8 38 20 AM" src="https://github.com/user-attachments/assets/4d95b544-247b-427d-a52f-e11176fb17bc" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="412" height="315" alt="WhatsApp Image 2026-11-26 at 8 38 03 AM" src="https://github.com/user-attachments/assets/1a9f139a-f135-42ab-8500-5fe78585436b" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |
 

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 3 41 59 PM" src="https://github.com/user-attachments/assets/4a8ae165-80a3-436b-ad55-3dd2187f4b8b" />
<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 3 42 49 PM" src="https://github.com/user-attachments/assets/0adc9253-1c75-426c-a00b-702e6ca4b7f4" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 3 44 43 PM" src="https://github.com/user-attachments/assets/5f47acfa-62f3-4490-b903-f59d37f665b6" />

<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 3 46 06 PM" src="https://github.com/user-attachments/assets/13a0a584-8b3d-4e45-84a4-71964b71fe9d" />




**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
