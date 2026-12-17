# NFC Business card PCB
*A little piece of the universe.*

This is a custom-designed NFC business card i made using KiCad.
When someone taps the card with a phone, it is designed to direct them to my GitHub profile. The card also includes an LED indicator that lights up when the NFC field powers the circuit.

## Features
- NFC-enabled card that links to my GitHub profile.
- LED indicator powered by the NFC field.
- Custom PCB designed in KiCad.
- Space-inspired front and back artwork.
- QR code as an alternative way to access my GitHub profile.

## Design

The design is inspired by space exploration and astronomy.

## Tools and Components

**Software:**
- KiCad – Schematic and PCB design.

**Hardware:**
- NT3H2111W0FHKH NFC chip
- 2V LED, C2296 from JLCPCB
- A 47 Ohm resistor 
- 220nF capacitor:

## Project Gallery

### Schematic
<img width="628" height="473" alt="imagesschematic png" src="https://github.com/user-attachments/assets/aa04c18b-82e2-4f77-9585-384681056a40" />


### PCB Layout
<img width="1325" height="667" alt="imagespcb-layout png" src="https://github.com/user-attachments/assets/eb2614cf-54f8-486e-9703-273cf4e4fa48" />
<img width="1364" height="734" alt="Screenshot 2026-12-18 003248" src="https://github.com/user-attachments/assets/dfab3237-befc-401a-a70d-5d61cc7e84d9" />




### 3D Preview
<img width="1183" height="526" alt="images3d-preview png" src="https://github.com/user-attachments/assets/9a163c29-911c-4627-8dd1-d8ffcdc03eab" />
<img width="1102" height="599" alt="Screenshot 2026-12-18 003329" src="https://github.com/user-attachments/assets/25fd71ce-c669-42ba-8a29-31d4da127c85" />



## Bill of Materials (BOM)

Designator,Footprint,Quantity,Value,LCSC Part #
C1,0603,1,220n,
D1,0805,1,LED,
R1,0603,1,47,
U1,NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm,1,NT3H2111W0FHKH,C710403
