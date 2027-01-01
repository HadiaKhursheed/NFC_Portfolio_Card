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






