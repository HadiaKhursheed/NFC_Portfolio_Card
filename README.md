# NFC Portfolio Card
<img width="700" height="400" alt="Screenshot 2026-12-30 113810" src="https://github.com/user-attachments/assets/6c830b55-6ac1-470e-9593-9413612d80e5" />
<img width="700" height="400" alt="Screenshot 2026-12-30 113831" src="https://github.com/user-attachments/assets/3d7c5f99-b2cd-498f-b0d8-4bac3f374a14" />


# What is a PCB?
PCB stands for Printed Circuit Board: basically a stack of copper layers and insulating material between each layer.
PCBs are everywhere: In your phone, laptop, car, even microwaves and airplanes use them.

# What is NFC?
NFC is a very cool technology that lets devices (like your phone) send out electromagnetic waves with a tiny amount of energy, we receive this on our PCB business card using a winding copper antenna and use it to power a small chip, which stays powered for as long as the phone is close by. While it's powered, the chip sends data back to the device through that same antenna. This data can be a link, phone number, or anything else you want and can be reprogrammed indefinitely (or until it breaks). 

<img width="600" height="400" alt="Screenshot 2026-12-30 113854" src="https://github.com/user-attachments/assets/26b43e0f-b26d-4281-885c-a0dcef0e8c91" />

# Components used
1. **NT3H2111W0FHKH NFC chip**: a cheap and reliable NFC chip, powered by the energy it harvests from your phone's NFC signals. We'll use it to light up an LED and send over any URL you choose to your phone.
2. **~2V LED**: we're using C2296 from JLCPCB 
3. **47 Ohm resistor** 
4. **220nF capacitor**: this stores an electrical charge harvested from NFC for a very short time, just long enough so our chip can run off it 
5. **NFC antenna**: search for NFC_Antenna_25x48mm (Note that the antenna is not an actual part but a specific shape of copper on your board, conveniently packaged as a component here)

# NFC Portfolio Card

A battery-free PCB business card that harvests energy from an NFC-enabled phone to power an **NT3H2111W0FHKH** NFC tag, light an onboard LED, and share a reprogrammable URL or contact link.

<p align="center">
  <img width="460" alt="PCB Front / 3D View" src="https://github.com/user-attachments/assets/6c830b55-6ac1-470e-9593-9413612d80e5" />
  <img width="460" alt="PCB Back / Layout View" src="https://github.com/user-attachments/assets/3d7c5f99-b2cd-498f-b0d8-4bac3f374a14" />
</p>

## Table of Contents
- [What is a PCB?](#what-is-a-pcb)
- [What is NFC?](#what-is-nfc)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
- [Antenna & Layout Notes](#antenna--layout-notes)
- [Programming & Testing](#programming--testing)
- [Repository Files](#repository-files)
- [License](#license)

---

## What is a PCB?

A **PCB (Printed Circuit Board)** is a stack of copper layers separated by insulating substrate material. PCBs are inside almost all modern electronics—from phones and laptops to microwaves and aircraft.

---

## What is NFC?

**NFC (Near-Field Communication)** lets a phone emit a short-range electromagnetic field carrying a small amount of energy. A copper coil antenna on this card picks up that field to power the NFC IC while the phone is nearby, exchanging data (such as a URL, vCard, or portfolio link) over the same antenna. Because the memory is rewritable, you can update the payload whenever your links change.

<p align="center">
  <img width="600" alt="NFC Card Reference / Diagram" src="https://github.com/user-attachments/assets/26b43e0f-b26d-4281-885c-a0dcef0e8c91" />
</p>

---

## Bill of Materials (BOM)

| Designator | Component | Value / Spec | Qty | Notes |
| :--- | :--- | :--- | :---: | :--- |
| `U1` | **NT3H2111W0FHKH** | NFC tag IC | `1` | Energy-harvesting NFC chip; serves URL/data |
| `D1` | **LED** | `~2V` (JLCPCB `C2296`) | `1` | Lights during RF field / energy harvesting |
| `R1` | **Resistor** | `47 Ω` | `1` | Current limiting / tuning path |
| `C1` | **Capacitor** | `220 nF` | `1` | Short-term charge buffer for harvested power |
| `ANT1` | **NFC Antenna** | `25 × 48 mm` copper coil | `1` | PCB copper geometry (`NFC_Antenna_25x48mm`), not a separate part |

---

## Antenna & Layout Notes

- **Keep-Out Zones:** Avoid placing large solid copper pours, ground planes, or metal parts directly over or tightly hugging the `25 × 48 mm` coil, as eddy currents detune 13.56 MHz NFC coupling.
- **SMD Polarity:** Confirm cathode/anode markings on `C2296` and pin-1 orientation on `NT3H2111W0FHKH` before reflow or hand soldering.
- **Card Thickness:** Standard `1.6 mm` (or thinner if preferred for wallet carry) FR-4 works well; verify tolerances with your fab house.

---

## Programming & Testing

1. Assemble the board and inspect solder joints under magnification.
2. Hold the card against the NFC antenna zone of a smartphone (remove thick metal cases if read range is weak).
3. Use an NFC writer app (such as NFC Tools) to write your portfolio URL or NDEF record, then re-tap to confirm both the LED response and link launch.

---

## Repository Files

- Schematic & PCB layout source files
- Fabrication outputs (Gerbers, BOM, CPL/pick-and-place if exported)

---

## License

Add your preferred open-source license here (for example, **MIT** for documentation/scripts or **CERN-OHL-S** / **CC BY-SA 4.0** for hardware).





