# Flash firmware with PuTTY (Window)

**Step 1:** Download [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

**Step 2:** Right click on Window -> Device Manager. Scroll to Ports (COM & LPT)

<img width="312" height="155" alt="image" src="https://github.com/user-attachments/assets/f837680b-ef8d-4c5b-8535-432e71db2982" />

**Step 3:** Plug in PocketPD via USB cable. This can be C to C or A to C cable. New port should pop up. Example here shows **COM23**

<img width="318" height="129" alt="image" src="https://github.com/user-attachments/assets/68640112-13b6-45a3-8a87-3fef908d3488" />

**Step 4:** Open Putty -> Select Serial -> Put in your port number -> Speed is 1200. -> Select Open. Now PocketPD will appear as a drive on your Window Explorer.

<img width="454" height="442" alt="image" src="https://github.com/user-attachments/assets/7cef1a5e-3757-4170-8b8c-f762bdf2e20a" />

Then...

<img width="685" height="399" alt="image" src="https://github.com/user-attachments/assets/441ca4ee-be08-4fb4-b46b-d800e496757f" />

**Step 5:** Download the appropriate .uf2 file from [PocketPD Release](https://github.com/CentyLab/PocketPD/releases). And paste into the root of RPI-RP2 drive. Check [Firmware compability](https://github.com/CentyLab/PocketPD?tab=readme-ov-file#firmware-compability) if you are unsure which firmware type to choose for your hardware.

<img width="776" height="186" alt="image" src="https://github.com/user-attachments/assets/bbdd1553-fa68-4f54-90cd-49e4eae22d9b" />

Done!

# Flash firmware with BOOT button (Window/MacOS/Linux)

### Troubleshoot
If PocketPD doesn't show up as drive, you can try:

+ Use USB-C to USB-C cable
+ Connect it through a USB Hub. Both USB2 or USB3 hub will work. [Issue #23](https://github.com/CentyLab/PocketPD/issues/23)

**Step 1:** Locate your BOOT button on our PocketPD.
+ In PocketPD HW1.0, there is an opening at the back. Short this pin with a tweezer.
+ In PocketPD HW1.1+, there is a BOOT button on the side. Press this button with a pen tip.

<img src="https://github.com/user-attachments/assets/1804fdf9-509f-4742-815c-b431cfe4bd21" width="70%">

<img src="https://github.com/user-attachments/assets/73e8c223-d338-49a6-9ce4-199889717262" width="70%">

**Step 2:** Plug in PocketPD via USB cable. This can be C to C or A to C cable. New drive should pop up.

**Step 3:** Download the appropriate .uf2 file from [PocketPD Release](https://github.com/CentyLab/PocketPD/releases). And paste into the root of RPI-RP2 drive. Check [Firmware compability](https://github.com/CentyLab/PocketPD?tab=readme-ov-file#firmware-compability) if you are unsure which firmware type to choose for your hardware.

<img width="776" height="186" alt="image" src="https://github.com/user-attachments/assets/bbdd1553-fa68-4f54-90cd-49e4eae22d9b" />

Done!


