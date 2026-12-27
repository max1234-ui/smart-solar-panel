Here is my 3d printed Smart solar panel 
 
<img width="658" height="577" alt="Screenshot 2026-12-26 230618" src="https://github.com/user-attachments/assets/1bcfa688-36c3-4706-ada2-cfabafd21f8b" />
<img width="859" height="744" alt="image" src="https://github.com/user-attachments/assets/5140befe-fa40-48b2-b9ac-6e4d61819904" />
<img width="822" height="718" alt="image" src="https://github.com/user-attachments/assets/5b52c44f-9bca-4246-ab02-1629d422c207" />
 
 
It utilizes a 50cm x 50cm solarpanel and BPW34 light sensors to detect which direction the sun is heading,
and uses two 42-34 nema stepper motors to control both axes each one runn a balt to control said axis.
The belts used can either be printed although i highly recommend using the real ones (check  BOM)
 
 
 
 
print total
<img width="337" height="487" alt="image" src="https://github.com/user-attachments/assets/885e5b17-de37-46bd-b77f-3e8332ee4963" />
 
 
 
| Qty | Component | Specifications / Part No. | Role / Notes | Est. Unit Price | Est. Subtotal | Source |
| :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| **1** | **500x500mm solar panel** | 500x500 40w 12v | capture energy | ~€69.00 – €84.18 | **~€69.00 – €84.18** | [Mr.watt](https://www.mrwatt.eu/fr/magasin/composants-photovoltaiques/panneaux-photovoltaiques/panneau-photovoltaique-40-watts-poly-carre-50x50cm.html?srsltid=AY6E961cvHLDaZSpn_J4O-mTQlivzmjkY18VcPx_l_JqLMPCnXv-bUh1) |
| **2** | **NEMA 17 Stepper Motor** | 42-34 (42 × 42 × 34 mm) | Axis 1 & Axis 2 drive | ~€10.00 – €15.00 | **~€20.00 – €30.00** | [3D Prima](https://www.3dprima.com/creality-3d-cr-10-z-axis-stepper-motor_22654_3693) / [Polyfab3D](https://www.polyfab3d.fr/pieces-detachees-creality/2943-moteur-pas-a-pas-42-34-stepper-motor-creality-.html) |
| **1** | **T5 Polyurethane Timing Belt** | `T5-340-10` — 340 mm (L) × 10 mm (W), 5 mm pitch | Axis 1 drive belt | £4.63 (~€5.55) *(inc. UK VAT)* | **~€5.55** | [Bolton Engineering Products](https://bepltd.com/products/t5-340-10-t5-polyurethane-timing-belt-340mm-long-x-10mm-wide) |
| **1** | **Transflat Endless Flat Belt** | `H0720X15` (`HEVA720X15`) — 720 mm (L) × 15 mm (W) × 1 mm (T) | Axis 2 drive belt | £31.59 (~€37.75) *(ex. VAT)* | **~€37.75** | [Ashley Bearings](https://www.ashleybearings.co.uk/h0720x15-flat-belt-720mm-long-x-15mm-wide-x-1mm-thick) |
| **4** | **Silicon PIN Photodiode** | `BPW34` (Vishay) | Optical sensing / positioning | €1.40 *(inc. VAT)* | **€5.62** | [DigiKey France](https://www.digikey.fr/fr/products/detail/vishay-semiconductor-opto-division/BPW34/1681149) / [RS France](https://fr.rs-online.com/web/p/photodiodes/6997616) |
| **1** | **3D Printed Main Body** | PLA — 1,910 g filament (~2 × 1 kg spools, 2d 9h 43m print time) | Structural frame & housing | ~€16.99 – €20.90 / kg | **~€32.45 – €39.90 *(material)*** | [Bambu Lab EU Store](https://eu.store.bambulab.com/products/pla-basic-filament) |
| **1** | **ESP32 Module** | `ESP32-S3-WROOM-1-N8` | Control + WiFi | €5.59 *(inc. VAT)* | **€5.59** | [DigiKey](https://www.digikey.at/en/products/detail/espressif-systems/ESP32-S3-WROOM-1-N8/15202950) |
| **2** | **Stepper Driver** | `TMC2209 SILENTSTEPSTICK` | Drives the motors | €16.45 *(inc. 20% VAT)* | **€32.90** | [DigiKey](https://www.digikey.de/en/products/detail/trinamic-motion-control-gmbh/TMC2209-SILENTSTEPSTICK/1460-1395-ND/10232488) |
| **1** | **Custom PCB** | Small batch | Main board | ~€5 – €20 | **~€5 – €20** | Estimate, not checked |
| **1 set** | **Electronic Parts** | Passives, connectors, regulator, USB-C | PCB components | ~€10 – €15 | **~€10 – €15** | Estimate, not checked |
| **1** | **Buck Converter** | Pololu `D24V10F5` (#2831), 5 V 1 A | Board power | ~€14 *(from $13.95 + VAT)* | **~€14** | [DigiKey](https://www.digikey.com/en/products/detail/pololu-corporation/2831/10451162) |
| **1** | **LiFePO4 Battery** | 12.8 V, ~6 Ah, with protection | Energy storage | ~€30 – €45 | **~€30 – €45** | Estimate, not checked |
| **1** | **Solar Charge Controller** | LiFePO4 compatible | Charges the battery | ~€15 – €40 | **~€15 – €40** | Estimate, not checked |
| **2** | **Home Switches** | Microswitch or Hall sensor | Axis zero position | ~€0.50 – €1.50 | **~€1 – €3** | Estimate, not checked |
| **1 set** | **Fuses & Holders** | Battery and board input | Protection | ~€3 – €5 | **~€3 – €5** | Estimate, not checked |
| | | | | **Estimated Total:** | **~€287 – €383** | *(Excl. shipping, import VAT/duties, & electricity)* |
 
