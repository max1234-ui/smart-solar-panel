Here is my 3d printed Smart solar panel 
 
<img width="658" height="577" alt="Screenshot 2026-12-26 230618" src="https://github.com/user-attachments/assets/1bcfa688-36c3-4706-ada2-cfabafd21f8b" />
<img width="859" height="744" alt="image" src="https://github.com/user-attachments/assets/5140befe-fa40-48b2-b9ac-6e4d61819904" />
<img width="822" height="718" alt="image" src="https://github.com/user-attachments/assets/5b52c44f-9bca-4246-ab02-1629d422c207" />
 
 
It utilizes a 50cm x 50cm solarpanel and BPW34 light sensors to detect which direction the sun is heading,
and uses two 42-34 nema stepper motors to control both axes each one runn a balt to control said axis.
The belts used can either be printed although i highly recommend using the real ones (check  BOM)

 ***PCB***
 I made a custom pcb that sits inside of the body of the second axis the board is 37mm x 103mm and has 4 layers which sadly makes it quite
 expensive with 5 boards with all assembled components costing 134 eur but is more tolerable than spending 8+hours soldering everything by hand.
 the PCB has 44 footprints.
 The board uses a ESP 32 as main controller and two stepper drivers to control the axes also has a 6 pin input for all of the light sensors.

 i could not find the fuse part on jlcpcb so you have to solder it by hand.
 
 <img width="386" height="614" alt="image" src="https://github.com/user-attachments/assets/293e786c-a531-434e-9c8c-73f905b5e2e6" />

 Here is the pain i went through to make this board:
 
 <img width="364" height="860" alt="Screenshot 2026-12-27 173851" src="https://github.com/user-attachments/assets/6f1b97f5-742d-4ac0-ac6f-9e898fea5eaa" />
 <img width="1116" height="757" alt="image" src="https://github.com/user-attachments/assets/b9912f4c-4d3d-4d06-9533-6dd8a6ccac94" />



 Use the 3mf to print the required parts:
 
 print total
 
<img width="337" height="487" alt="image" src="https://github.com/user-attachments/assets/885e5b17-de37-46bd-b77f-3e8332ee4963" />
 
 
 
| Qty | Component | Verified Part / Spec | Verified Unit Price (TTC) | Verified Subtotal (TTC) | Verified Source |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **500×500 mm Solar Panel** | 40 W 12 V Polycrystalline (500 × 500 mm) | €69.00 – €84.18 | **€69.00 – €84.18** | [Mr.watt](https://www.mrwatt.eu/fr/magasin/composants-photovoltaiques/panneaux-photovoltaiques/panneau-photovoltaique-40-watts-poly-carre-50x50cm.html?srsltid=AY6E961cvHLDaZSpn_J4O-mTQlivzmjkY18VcPx_l_JqLMPCnXv-bUh1) |
| **2** | **NEMA 17 Stepper Motor** | DFRobot `FIT0278` (42 × 42 × 34 mm, 1.8°)<br>*Alt:* `17HS15-0404S` (40 Ncm, 0.4 A) | €9.04 *(€7.53 HT)*<br>*Alt:* €19.90 | **€18.08**<br>*Alt:* €39.80 | [DigiKey France](https://www.digikey.fr/fr/products/detail/dfrobot/FIT0278/6588458)<br>[GoTronic](https://www.gotronic.fr/art-moteur-17hs15-0404s-18354.htm) |
| **1** | **T5 Timing Belt** | Megadyne `T5-340-10K` (340 × 10 mm, 5 mm pitch)<br>*Alt:* Optibelt `10 T5 / 340` | €8.44 *(€7.03 HT)* | **€8.44** | [123Courroies](https://www.123courroies.com/112-courroie-dentee-t5-pas-5mm?p=4)<br>[RS France](https://fr.rs-online.com/web/p/courroies-synchrones/2170003) |
| **1** | **Endless Flat Belt** | Megadyne Megaflat `T150-720-15` (720 × 15 × 0.9 mm) | €15.80 *(€13.17 HT)* | **€15.80** | [123Courroies](https://www.123courroies.com/140-courroie-plate-megaflat) |
| **4** | **Silicon PIN Photodiode** | Vishay `BPW34` (430–1100 nm, THT)<br>*Alt:* ams OSRAM `BPW 34` | €1.51 *(€1.26 HT)*<br>*Alt:* €1.48 *(€1.23 HT)* | **€6.05**<br>*Alt:* €5.90 | [DigiKey France](https://www.digikey.fr/fr/products/detail/vishay-semiconductor-opto-division/BPW34/1681149)<br>[Mouser France](https://www.mouser.fr/fr/ProductDetail/ams-OSRAM/BPW-34?qs=K5ta8V%252BWhtZ%2FcFen%252BfhBKQ%3D%3D) |
| **1** | **3D Printed Main Body** | Bambu PLA Basic — 1,910 g (~2 spools) | €16.99 – €20.90 / kg | **€32.45 – €39.90** | [Bambu Lab EU Store](https://eu.store.bambulab.com/products/pla-basic-filament) |
| **5** | **Custom PCB** | 35 × 100 mm, 4-layer, lead-free HASL | ~€6.50 | **~€32.50** | JLCPCB quote ($34.80) |
| **5** | **PCB Assembly + Parts** | `ESP32-S3-WROOM-1-N8`, `AP63203WU`, USB-C, passives | ~€17.41 | **~€87.05** | JLCPCB quote ($93.20) |
| **2** | **Stepper Driver** | Adafruit `6121` (TMC2209 breakout)<br>*Alt:* `BIGTREETECH TMC2209 V1.3` | €9.86 *(€8.22 HT)*<br>*Alt:* €6.99 | **€19.73**<br>*Alt:* €13.98 | [DigiKey France](https://www.digikey.fr/fr/products/detail/adafruit-industries-llc/6121/25981358)<br>[comprise.de](https://www.comprise.de/en/stepper-motor-driver-tmc2209-v1-3_36312_9389) |
| **1** | **LiFePO4 Battery** | 12.8 V 6–7 Ah w/ BMS *(consumer retail range; industrial RS PRO `0183347` is €200.94 HT)* | €32.00 – €42.00 | **€32.00 – €42.00** | [RS France (Industrial ref)](https://fr.rs-online.com/web/p/blocs-batteries-rechargeables/0183347) |
| **1** | **Solar Charge Controller** | 12 V 10 A PWM/MPPT with LiFePO4 profile | €18.00 – €35.00 | **€18.00 – €35.00** | Standard EU retail range |
| **2** | **Home Switches** | Omron `SS-5GL` SPDT Hinge Lever Microswitch | €2.30 *(€1.92 HT)* | **€4.61** | [DigiKey France](https://www.digikey.fr/fr/products/detail/aratas-formerly-omron-components/SS-5GL/272367) |
| **2** | **Fuses & In-Line Holders** | 2× Littelfuse `0287005.PXCN` (5 A ATO blade) + 2× `FHAC0001ZXJG` in-line holders | €0.47 fuse + €6.20 holder *(TTC)* | **€13.34** | [DigiKey Fuse](https://www.digikey.fr/en/products/detail/littelfuse-inc/0287005-PXCN/2519811) / [DigiKey Holder](https://www.digikey.fr/en/products/detail/littelfuse-inc/0287005-PXCN/2519811) |
| | | | **Estimated Total (TTC):** | **~€357 – €411** | *(Excl. shipping & electricity)* |


 NO AI WAS USED FOR THE MODELING OF THE 3D model just some claude to help me decide parts for PCB but that's as far as it got used
