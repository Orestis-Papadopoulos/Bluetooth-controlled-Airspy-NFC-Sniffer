# Goal
Capture NFC traffic

# Hardware Tools
1. 13.56MHz NFC antenna
2. SMA male cable
3. airspy mini
4. laptop
5. NFC-enabled smartphone
6. Serial Bluetooth Terminal app

# Software Tools
1. 64-bit installer for the Microsoft Visual C++ Redistributable (2010 version and latest version)
2. airspy host tools
3. nfc-lab

# Instructions

1. Install Microsoft Visual C++ Redistributables
   - latest version [here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)
   - 2010 version [here](https://www.microsoft.com/en-us/download/details.aspx?id=26999)
3. Download "airspy_host_tools_win32_x86_x64_v1_0_10.zip" [here](https://github.com/airspy/airspyone_host/releases?utm_source=chatgpt.com#release-v1.0.10)
4. Extract the downloaded folder
5. Put the .py files together with the executables
6. Pair phone with laptop
7. Setup Serial Bluetooth Terminal with three buttons: Start, Stop, Shutdown; assign values: 'start', 'stop', 'shutdown' respectively
8. Run the first .py file to listen for a Bluetooth connection
9. Connect through the phone
10. Start/stop recording or shutdown using the respective buttons
11. Convert the .raw output files to .wav format to open them in nfc-lab
12. Download "nfc-lab-3.4.2-x86_64-installer.exe" [here](https://github.com/josevcm/nfc-laboratory/releases/tag/3.4.2)
13. Open the .wav on nfc-laboratory to view the captured NFC traffic
