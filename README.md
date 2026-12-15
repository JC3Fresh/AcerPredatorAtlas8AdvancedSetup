# AcerPredatorAtlas8AdvancedSetup
Exposes the hidden Bios menu in the Atlas to expose memory configurations, power settings, etc.


There are many many options and menus to go through, even one to enable fast charging, apparently. I haven't tested anything other than the Maximum Memory frequency setting. All this tool does is expose the hidden bios menu forms. Proceed at your own risk! Changing settings you don't know about can brick your device!


1. Format usb to fat32 and place the efi file in X:\EFI\BOOT
2. Load into bios and enable "Load Microsoft 3rd Party CA"
3. Select "Select an UEFI file as trusted  for execution" and select the efi file, give the boot entry a name
4. Save and exit
5. Turn on the device and use Volume Up to open boot selection and select the new boot entry
6. Press 1 on a keyboard to enter the hidden advanced bios menu


Enable faster ram speed
1. Select Memory Configuration
2. Scroll down to find Maximum Memory Frequency and select it
3. Select 8533
4. Save and exit
5. perform a full shutdown and restart to enable memory training, presented by a white progress bar under the Predator logo during boot
