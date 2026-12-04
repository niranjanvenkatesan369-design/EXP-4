# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** | NIRANJAN V| **Reg. No.:** |26018155 |
|---|---|---|---|
| **Date:** | 16/9/2026| **Batch / Section:** | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="815" height="487" alt="726359416-3bdca7ea-5b99-4ed0-81e4-8eb41f53f1b3" src="https://github.com/user-attachments/assets/00a9a4c8-c160-46c0-9fef-0fbc3eb3bed9" />
<img width="585" height="1599" alt="WhatsApp Image 2026-12-02 at 9 56 16 PM" src="https://github.com/user-attachments/assets/94f2dc93-0c29-49f3-91a8-f73541e39888" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="792" height="502" alt="726374460-ed39d3c6-aad1-4540-9ed3-bde30097039b" src="https://github.com/user-attachments/assets/3694ff7a-4848-4ff2-8d68-40048e4b6773" />

<img width="408" height="1280" alt="WhatsApp Image 2026-12-02 at 10 02 26 PM" src="https://github.com/user-attachments/assets/c5ce1151-d25a-4167-86bf-c4ead2d4fc6f" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="612" height="1600" alt="WhatsApp Image 2026-12-02 at 10 00 32 PM" src="https://github.com/user-attachments/assets/96f73676-b030-41cd-9f5c-f687c72aaf28" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter
<img width="722" height="1410" alt="WhatsApp Image 2026-12-02 at 10 00 45 PM" src="https://github.com/user-attachments/assets/f3784bdb-eab0-4b65-91d2-6ff8f1ca1a09" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform
<img width="745" height="468" alt="726376406-756b5f55-24a8-4385-8691-bfcced94940d" src="https://github.com/user-attachments/assets/570b51f1-a6b8-4f71-aaf2-174a9714f2d9" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="800" height="512" alt="726377032-d41cd8d7-c86c-4955-ba72-0c05b47f16c4" src="https://github.com/user-attachments/assets/e8205b95-898d-4431-b05f-6fde1aead5ad" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="782" height="570" alt="726375250-64070c27-4d7b-4d6a-a99d-b979dc2d9288" src="https://github.com/user-attachments/assets/e49e981f-d2fe-4c9a-952e-b07c88d9719f" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="777" height="498" alt="726375874-3f624a3c-b401-4ac3-843d-aae01fb34edc" src="https://github.com/user-attachments/assets/9602b600-b5b7-4721-a6e8-74e3620f64ef" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
