## ESP32 TX and RX Modules
The same steps can be followed for both the ESP32 RX and TX modules.
### Hardware Requirements
- 2 x [SEEED Studio XIAO Esp32-C3 Module](https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/113991054/16652880)
- 2 x [Taoglas Omnidirectional Panel Antenna](https://www.digikey.com/en/products/detail/taoglas-limited/FXP70-07-0053A/2332701)
- 2 x 3D Printed components from the [RX/TX STEP File](https://github.com/kuederleR/CSIModule/blob/main/CSIModule-RX_TX.step)
  - Antenna Plate
  - Case
  - Lid
- 8 x M2x6 Machine Screws **OR** Glue (Hot, Super, etc.)


|Front View|Rear View|
|---|---|
|<img width="400" src="https://github.com/user-attachments/assets/acbc4d97-0a1e-4f78-920e-13893324908c" />|<img width="400" src="https://github.com/user-attachments/assets/027bf0f6-68de-4cc9-9478-ed57584c7f6f" />|

### **Step 1**: Attach the Antenna
Peel the 3M adhesive film from the back of the antenna, and attach it to the antenna plate as shown. 

<img width="400" alt="" src="https://github.com/user-attachments/assets/9f3caea1-2b3f-494f-858c-89b9e18c61cb" />

Then, attach the antenna plate to the case using either glue or M2x6 screws.

<img width="400" src="https://github.com/user-attachments/assets/d1d23e50-dcb5-4313-90c6-0e751f1e74f0" />

### **Step 2**: Install the ESP32 Module
Slide the USB-C port of the ESP32 module into the hole in the back of the case, then press down firmly on the metal casing of the WiFi chip to secure the device in place. This requires some force and it may be helpful to use the back of a screw driver or a similar blunt tool. 

Then, feed the antenna's cable through the bottom hole in the front of the case and press the connector onto the ESP32 module's connector. 

<img width="400" src="https://github.com/user-attachments/assets/e99a2dfe-e07d-471b-ac3a-b0cb6f72f552" />

#### Optional: Accommodating Different Modules
This enclosure can be compatible with many of SEEED's ESP32 modules. For boards with different external antenna connection points, it may be necessary to remove one of the PCB clips from the case using a pair of pliers. Note that modules other than the ESP32-C3 are not officially supported by this project and may require additional firmware configuration. 

<img width="300" src="https://github.com/user-attachments/assets/26d3f29b-c670-4fb3-b60d-5a5497f65ea1"/>


### **Step 3**: Close the Lid
Finally, take the lid and insert the smaller lip in the bottom of the case's opening, then press the top down to secure the lid in place.

<img width="400" src="https://github.com/user-attachments/assets/65a95a21-eeb6-4d49-83b0-57a32fbacacb" />

## Raspberry Pi Setup
Any raspberry pi configuration will work for this project. A case is recommended but not required. 

## Connecting Devices
Simply connect the ESP32 RX module to your Raspberry Pi via a USB A to C data-carrying cable. 