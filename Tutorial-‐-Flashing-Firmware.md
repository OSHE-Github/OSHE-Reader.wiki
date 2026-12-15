## Flashing the Firmware onto the ESP32-S3
OSHE Reader uses a custom fork of crosspoint reader for its firmware. To install this on the reader follow these steps. 
1. Unplug the reader from any power source
2. Use a jumper wire to jump the boot select pin on the board
3. You may now plug the power back in
4. Connect a computer to the reader using the usb c port
5. Open your device manager and find the reader under your com ports. If you are struggling to see which it is we recommend unplugging it and plugging it back in to see which port disappears from your device manager
6. Copy/Clone the Firmware folder from this repository somewhere on your computer
7. Open this folder and find the file called flash_oshe.bat
8. Right click and choose "edit in notepad"
9. Find where it lists COM6 and adjust it to the COM port you found in step 5.
10. Save and run this file. It can take ~10 minutes to compile and upload so be patient
11. Once the upload is completed unplug the power and remove the jump pin. You may then plug the power back in.
12. Congratulations your new E-Reader is ready to go! We hope you enjoy!