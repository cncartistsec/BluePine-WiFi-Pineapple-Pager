![BluePine Bluetooth Scanning Suite for the Hak5 WiFi Pineapple Pager](images/bluepine-blue-poster.jpg)

To install/run, copy the "bt-bluepine" folder with "include" subfolder to the folder of your choice on the pager in "/mmc/root/payloads/user/" and run "BluePine".

Ex. "/mmc/root/payloads/user/reconnaissance/bt-bluepine" would put "BluePine" under the "Reconnaissance" menu.

On first run it will run through an automated install for dependency "evtest" which monitors the pagers input buttons for pausing/stopping infinite scans, and "GNU grep" for more efficient pattern matching.  After dependencies are checked/installed, ringtones will be verified and copied if they do not exist.  When dependencies and ringtones are met, you will reach the BluePine menu and these items will be checked silently each start of the app without being prompted again.  It's tested on Pager Firmware 1.0.8+ and should work on all future versions. 

Each time the app starts it will check for external Bluetooth and if found, it will ask about a USB Bluetooth Adapter to select which Bluetooth interface to use for scanning.  Using a USB CSR8510 / CSR v4.0 Bluetooth Adapter instead of the internal Bluetooth provides better range and ability to change MAC address.

MAC details and device names are hidden in the images below due to "Privacy Mode" being enabled. Privacy Mode allows you to hide major details on the pager screen/display while keeping full functionality.  Privacy mode is disabled by default and can be enabled in Preferences -> Extra.


# Menus/Scanning
![BluePine Menus/Scanning](images/BT-bluepine.jpg)

# Custom OUI/Name Search
![Custom OUI/Name Search](images/BT-bluepine-custom.jpg)

# Prompts/Configuration
![Prompts/Configuration](images/BT-bluepine-prompts.jpg)

# MAC Filtering
![MAC Filtering](images/BT-bluepine-filters.jpg)

# Saved Target Loading + Save/Load File
![BluePine Saved Target Loading + Save/Load File](images/BT-bluepine-saveload.jpg)

# Changing List Picker Font Size
The default font size for the list picker is set at medium as seen below (on the right):

![Theme Config - Compare Size](images/theme-cfg-list-compare.jpg)

BluePines menus look best if the list picker font size is small.  [Please use this tool](https://github.com/cncartistsec/WiFi-Pineapple-Pager-Payloads/tree/main/theme-cfg-list-font) which changes files relating to the list picker font size to be smaller, can return back to default.  Theme needs to be reloaded after changing to apply.


# Multi-Architecture Support
![BluePine Multi-Architecture Support](images/BT-bluepine-multi-arch.jpg)

AArch64/ARM64/Debian Support files are not included with the pager payload from the Hak5 repo.  BluePine is tested on ClockworkPi (Trixie) & Hackberry (Kali) and should work on other Raspberry Pi based systems.  The files can be found [here along with the latest version of BluePine](https://github.com/cncartistsec/BluePine-WiFi-Pineapple-Pager/).

Required files for AArch64/ARM64/Debian Support are in the "include/aarch64" folder, desktop shortcut/icon included.  There are different dependencies for AArch64/ARM64/Debian which are built into the scripts dependency check: "jq" & "ieee-data" (oui info) are required, while "evtest" is not.


# Node Support / Pine Needles
![BluePine Nodes uConsole](images/BT-bluepine-nodes-uconsole.jpg)

![BluePine Node Support](images/BT-bluepine-nodes.jpg)

Nodes provide extra support data for Bluetooth scans, widen Bluetooth coverage, reveal more devices per scan, and accurately detect AirTags and Meshtastic/MeshCore.  Nodes can be used with the pager or AArch64/ARM64/Debian and are currently tested running on XIAO_ESP32-C5's.  The latest Node Firmware can be found [here](https://github.com/cncartistsec/BluePine-WiFi-Pineapple-Pager/tree/main/node-firmware/).




# Title: BluePine
# Author: cncartist
# Description: Bluepine - Bluetooth Device Detection & Hunting Suite. Detection Scanner, Jammer Locator, Target Probing, Last Target and Saved Targets List Management, Save / Load Saved Target List from File, Configuration Saving, GPS, Node Support, Debugging, Privacy, Stealth, and more.  Full functionality tested on Pagers internal Bluetooth & USB CSR8510 / CSR v4.0 Bluetooth Adapter.  Without a USB CSR v4.0 Bluetooth Adapter there will be a slightly limited experience due to less signal/range, no jammer location capabilities, and inability to change the built in MAC.
# Category: reconnaissance
# Version: 2.1
# 
# ============================================
# Acknowledgements: 
# ============================================
# Find Hackers - Author: NULLFaceNoCase - (idea and concept for searching BT devices)
# Incident Response Forensic Collector - Author: curtthecoder - (logging example)
# Zombie UFO Theme - Author: Zombie Joe - (theme support & testing)
# toggle_ab_leds - https://github.com/jader242 - (stealth mode inspiration)
# https://www.rapidtables.com/code/text/ascii-table.html - (acsii verification for logo)
# https://github.com/judcrandall/lookout.py - (Axon OUI)
# Fuzz_Finder - Author: OSINTI4L - (Axon OUIs)
# https://github.com/aat440hz/CardSkimmerDetector-M5AtomS3LITE - (CC Skimmer Data)
# Flock-You - https://github.com/colonelpanichacks/flock-you - (Flock OUIs + Names)
# StamenScan - Author: FusedStamen - https://github.com/FusedStamen/StamenScan - (MAC filter idea)
# Smart Glasses Detector - Author: Noezsolution - https://github.com/Noezsolution/pineapple-pager-glasses-detector - (Smart Glasses Names)
# NyanBox - Author: jbohack - https://github.com/jbohack/nyanBOX/ (Meshtastic UUID)
# 
# ============================================
# Includes: 
# ============================================
#  -- Bluetooth Device Hunter (Classic + LE combined or separate):
#  -- -- -- Hunt via Scanning All, Single MAC, OUI prefix, and/or Name.
#  -- -- -- RSSI meter for each found signal, best signal showing at the bottom of the screen.
#  -- -- -- Custom configuration allowed and data builds over time in case name or manufacturer is missed on first scans.
#  -- -- -- Filters allowed, remove MAC addresses from scan that match Multicast/Random/Locally Administered.
#  -- -- -- Verbose logging / debugging available, GPS coordinate logging if GPS device enabled.
#  -- Bluetooth Device Detection: 
#  -- -- -- Apple AirTag / Axon / CC Skimmer / Flipper / Flock / Meshtastic/MeshCore / Nest Devices / Smart Glasses / Tiles / USB Kill / WiFi Pineapple BT Scanner.
#  -- -- -- Scan the airwaves, save targets, or scan your already saved target list from Device Hunter scans.
#  -- Bluetooth Jammer Detector & Locator: 
#  -- -- -- Detects & Locates Bluetooth Jammers/Interference Devices within close range.
#  -- -- -- USB Bluetooth Adapter Required to utilize the connection between internal and external Bluetooth.
#  -- -- -- The stronger the jammer/interference, the more easily it will be found.
#  -- -- -- Even a weak jammer can cause signal outages in devices, but it takes a very strong interference or being very close (at most 4-6 ft away from source) to interrupt the connection between the internal Bluetooth and external USB Bluetooth.
#  -- Target Probing:
#  -- -- -- Required to set a Target before accessing the Probe menu.
#  -- -- -- Set Target MAC, Hunt Target, Browse Services, Get Target Info, Get Target Vendor, Verify Target Connection.
#  -- -- -- All probe actions are passive with the exception of Verify Connection which will test connection but not send data/commands.
#  -- -- -- No activity/probing will happen on the target MAC until confirmed by the user flow.
#  -- -- -- When testing, it's normal for a secure device not accepting general connection/pairing requests to not respond to any of the Probing features.
#  -- -- -- In this suite, Get Target Vendor would be the only valid tool to lookup data related to a device MAC that's secured.
#  -- -- -- Custom OUI input needs to be a full MAC to pass the mac validator.
#  -- -- -- The last 3 octets will be removed keeping only the Custom OUI when entered.
#  -- Bluetooth Discoverable Setting Changer + Bluetooth Hardware Name Changer.
#  -- -- -- Can change both USB + Internal Settings.
#  -- Bluetooth MAC Address Changer for USB CSR8510 / CSR v4.0 Bluetooth Adapter.
#  -- -- -- Bluetooth MAC Address Changer will act on hci1 by default and has been tested to work on various CSR8510 Bluetooth Adapters (range from $5-10).  Can also permanently change Alias/Name for specific MAC as an option, or restore the old name before change.  Boot the pager first before plugging in USB BT Adapter to ensure it gets hci1 instead of hci0.
#  -- Last Target and Saved Targets list management.
#  -- -- -- Saved Targets list can be built over time, recommended to keep under a certain number and a warning will show when loading the payload with saved targets greater than the warn number.
#  -- -- -- You'll experience performance impacts loading the payload, viewing, or scanning Targets if the list is over the warn number.  It's been tested to over 6000 random MACs + Names without any crashes but takes minutes to load the list for display.
#  -- -- -- When adding Scan Targets to the Saved Target List, it will only report a new addition if the mac did not exist in the list prior.
#  -- -- -- All Scanned MACs/Names are stored in "Targets List", these are cleared automatically & lost when the payload is closed.
#  -- -- -- Saved MACs/Names that persist across app openings are stored in "Saved Targets List".
#  -- -- -- You can add Scanned Targets to the "Saved Targets List" directly after a scan, or in the "Manage Saved Targets" menu option.
#  -- Save / Load Saved Target List from file:
#  -- -- -- Saved Target List can be named for archiving, alphanumerical characters only.
#  -- Configuration saving / tracking number of scans and malicious items found over time:
#  -- -- -- Configuration backed up to "savedconfig.json" on exit.
#  -- -- -- Configuration persists across pager firwmare updates.
#  -- -- -- If pager is factory reset and payload config/history is wiped, backup will restore configuration if json file is intact.
#  -- Privacy / Streamer Mode:
#  -- -- -- (obscures MAC + Targets/Device Names) allows full functionality while obscuring ALL identifying information on screen, for both targets and self.
#  -- Friendly Mode:
#  -- -- -- Changes verbiage based on status, "target" -> "device", "hunt" -> "find"
#  -- Stealth Mode:
#  -- -- -- Sound Effects, LEDS, Payload LED Actions Disabled
#  -- Debug Mode:
#  -- -- -- A notification will show before each scan with debug enabled and extra log files saved for that process.
#  -- -- -- Saves full data stream for each Bluetooth scan at multiple points.  Please be aware these files can add up over time and it's best to clear them out or turn off debugging mode if not actively using them for debugging.
#  -- Dependencies / Ringtones:
#  -- -- -- evtest and GNU Grep are required dependencies, will install automatically if confirmed
#  -- -- -- Will check for ringtones at start and copy if confirmed
#  -- AArch64/ARM64/Debian Support:
#  -- -- -- Tested on ClockworkPi (Trixie) & Hackberry (Kali) and should work on other Raspberry Pi based systems.
#  -- -- -- Support files are not included with the pager payload from the official repo, they can be found at: 
#  -- -- -- https://github.com/cncartistsec/BluePine-WiFi-Pineapple-Pager/tree/main/bt-bluepine/include
#  -- -- -- Required files in "include/aarch64" folder, desktop shortcut/icon included.
#  -- -- -- Included to convert DuckyScript commands utilized for usage on generic Debian/Bash terminals.
#  -- -- -- Loot/Reports are stored relative to the script directory, in the 'loot' folder.
#  -- Node Support / Pine Needles:
#  -- -- -- Nodes provide extra support data for Bluetooth scans.
#  -- -- -- Nodes widen Bluetooth coverage, reveal more devices per scan, and accurately detect AirTags and Meshtastic/MeshCore.
#  -- -- -- Nodes currently tested running on XIAO_ESP32-C5's.
#  -- -- -- Firmware can be found at: https://github.com/cncartistsec/BluePine-WiFi-Pineapple-Pager/tree/main/node-firmware/
# 
# ============================================
# Notes:
# ============================================
#  -- Bluetooth Notice (Pager Only): 
#  -- -- -- This script was built prior to Bluetooth Recon being included on the Pager and is not built around the Pagers Recon tools.
#  -- -- -- It will work for scanning with the Pagers Bluetooth enabled, but scans will be slower and may clash.
#  -- -- -- For the best experience while running the suite, Bluetooth should be disabled on the Pager as the suite only accesses sytem level tools and devices and does not rely on the Pagers Recon tools.
#  -- -- -- Bluetooth should be re-enabled on the Pager after using the suite.
#  -- Device Hunter Scan: 
#  -- -- -- Long Press or Tap OK on Pager to pause/stop scanning (not tested with virtual pager buttons yet)
#  -- -- -- -- - Required when infinite scan is enabled (default)
#  -- -- -- -- - The pause/stop action is recorded but cannot be paused/stopped while BT scanning.
#  -- -- -- -- - It may take a couple seconds to process the pause/stop command.
#  -- -- -- -- - If you do not stop/finish the scan, targets are not saved and you are only viewing the scan details on the screen.
#  -- -- -- -- - It may pause instantly to as little as a few seconds, or the total time of "scanning/BLUE LED blinking" to pause/stop.
#  -- -- -- -- - This is to prevent stopping the actual bluetooth scans.
#  -- -- -- -- - Check for pause/stop is only done at certain points in the scanning process.
#  -- -- -- -- - You are able to pause, then continue scanning, or stop and add targets and/or return to main menu.
#  -- -- -- -- - Targets are not permanently saved until confirming to save them to Saved Targets.
#  -- -- -- -- - Best time to press pause/stop is after the final processing step/RED LED solid, before results are shown/MAGENTA LED solid.
#  -- -- -- Before each Scan, you can choose default/unchanged Scan settings, or Modify Scan settings.
#  -- -- -- -- - Pre-Scan Modify allows changing Scan duration and Scanning Classic + LE combined or separate.
#  -- -- -- -- - You would only choose one type if you knew which one has the BT device(s) you're searching for.
#  -- -- -- If locating a specific item, sometimes it's best to get multiple scans in close proximity to confirm the strength is accurate.
#  -- -- -- The best way to get used to the sensitivity is to scan for known devices and locate them within close range to see the sensitivity received.
#  -- -- -- There are many factors in Bluetooth sensitivity; walls & windows bounce or weaken signal, desks/objects can weaken signal, orientation of the pager can matter, and signals can look weak until you get closer to the actual source/Bluetooth chip on the target device. 
#  -- -- -- Using an external USB CSR8510 / CSR v4.0 Bluetooth Adapter, you can achieve better sensitivity and range.
#  -- -- -- Filters: 
#  -- -- -- -- - Filters act on the first Octet of a MAC (12:), the MAC OUI/first 6 digits (12:34:56), or removal of specific devices.
#  -- -- -- -- - Adding Filters allows faster processing, removes Targets from results, and helps if you know which MACs you are searching for.
#  -- -- -- -- - OUI: Empty OUI (00:00:00)
#  -- -- -- -- - Basic: Multicast (Group) 01 & Locally Administered (Unicast) 02
#  -- -- -- -- - Multi: ALL Multicast (01, 03, 05, 07, 09, 0B, 0D, 0F, 11-99 (odd), FF)
#  -- -- -- -- - Multi: ALL Locally Administered (x2, x6, xA, xE)
#  -- -- -- -- - Multi: ALL Random (x3, x7, xB, xF)
#  -- -- -- -- - AirTag: Removes ALL AirTags found with Nodes (the most common device found when scanning with Nodes)
#  -- -- -- -- - WARNING: Filters REMOVE real devices from report/display and only applies to non-targeted scans!
#  -- Bluetooth Device Detection: 
#  -- -- -- Pager Only: Bluetooth must be disabled on Pager Radios or many false positives will occur.
#  -- -- -- Please be aware of false detections!
#  -- -- -- Bluetooth MAC's + Names are customizable with certain consumer Bluetooth Adapters.
#  -- -- -- Flock detection is limited and best performed with BT + WiFi combined, but some battery devices and other units can broadcast BT.
#  -- Bluetooth Jammer Detector & Locator:
#  -- -- -- "Jam" counter resets every 25 "nojams" to clean out errors, and the "Found" counter will only count true confirmed jams in the area.
#  -- -- -- Confirmed jams are calculated at 5 jams per 25 scans.
#  -- -- -- A sequential jam is accounted for and more severe, meaning you are closer to the jammer/interference device.
#  -- -- -- This method may not work with certain Bluetooth dongles or setups and has only been confirmed to work with a USB CSR8510 / CSR v4.0 Bluetooth Adapter on the Pager.
#  -- Bluetooth: 
#  -- -- -- If you boot up the pager with USB bluetooth plugged in, it may reverse the hci addressing.
#  -- -- -- -- - Please boot the pager WITHOUT a USB device connected for hci0 to be addressed as the first default device.
#  -- -- -- How to verify your USB CSR8510 / CSR v4.0 Bluetooth Adapter is GENUINE
#  -- -- -- -- - Run: hciconfig hci1 -a
#  -- -- -- -- - Verify line output of -> HCI Version + LMP Version + Manufacturer
#  -- -- -- -- - Both GENUINE + FAKE/BAD Versions: # Manufacturer: Cambridge Silicon Radio (10)
#  -- -- -- -- - GENUINE: # HCI Version: 4.0 (0x6)  Revision: 0x22bb
#  -- -- -- -- - GENUINE: # LMP Version: 4.0 (0x6)  Subversion: 0x22bb
#  -- -- -- -- - FAKE/BAD: # HCI Version:  (0xe)  Revision: 0x201
#  -- -- -- -- - FAKE/BAD: # LMP Version:  (0xe)  Subversion: 0x201
#  -- -- -- -- - If you have no "Version: 4.0" in your details, the adapter will not work efficiently and is not a genuine CSR v4.0.
#  -- Debug / Logging:
#  -- -- -- Includes GPS coordinate logging if GPS device enabled.
#  -- -- -- -- - When GPS device enabled, Device Hunter Scan will show 'NoGPS' or '+GPS+' depending on GPS status.
#  -- -- -- With debug enabled, log files will add up quickly over time in filesize.
#  -- -- -- -- - Please take care to only debug when needed; it keeps full BT scan LOG files which take significant space.
#  -- Menu Display / Smaller Font Size for List Picker:
#  -- -- -- changed text_size to small and max_chars to 38/40
#  -- -- -- "text_size": "small"  &  "max_chars": 38  &  "max_chars": 40
#  -- -- -- updated theme in /mmc/root/themes/THEME/components/templates
#  -- -- -- -- - option_dialog_string.json  ( "max_chars": 38 )
#  -- -- -- -- - option_dialog_string_selected.json  ( "max_chars": 40 )
#  -- Data Migration for Persistent Configuration / Targets:
#  -- -- -- If moving between devices after collecting data, three files need to be copied/migrated.
#  -- -- -- "SavedTargets.txt" & "LastTarget.txt" can be copied between devices for persistent Targets.
#  -- -- -- "savedconfig.json" can be copied between devices for persistent Configuration.
#  -- Node Support / Pine Needles:
#  -- -- -- Nodes running on XIAO_ESP32-C5's
#  -- -- -- -- - Nodes connect to the Pager Mgmt AP for Pager, Hotspot for Debian/AArch64
#  -- -- -- Pager Mgmt AP + Hotspot for Debian can be enabled at: "Preferences > Manage Pine Needles"
#  -- -- -- -- - Hotspot Interface (wlan0, wlan1, etc) can be selected at: "Preferences > Manage Pine Needles > Select Hotspot Interface"
#  -- -- -- Node Network is setup at: "Preferences > Manage Pine Needles"
#  -- -- -- To configure each Node:
#  -- -- -- -- - 1. Power on and flash Node Firmware via esptool, flash download tool, or similar flashing utility.
#  -- -- -- -- -- -- - You may have to hold boot button while connecting USB-C power and release after to enable boot/flashing mode.
#  -- -- -- -- -- -- - Flash Params: SPI SPEED: 40MHz (or 80MHz), SPI MODE: DIO, DoNotChgBin: Checked, BAUD: 921600 (or 460800)
#  -- -- -- -- - 2. Connect to AP "PineNeedle-Cfg", PW "MyNeedleNetwork", and go to "http://192.168.4.1" to configure the Node.
#  -- -- -- -- -- -- - Make sure to configure one Node at a time.
#  -- -- -- -- -- -- - They all use the same default AP Name and after configuration the credentials will be saved to the Node.
#  -- -- -- -- - 3. Save and Node will reboot and try to connect to Node Network Configured.
#  -- -- -- -- -- -- - If credentials fail after 45 seconds, Node will reboot into AP/Configuration mode again.
#  -- -- -- -- -- -- - When powered on Nodes try to connect for 45 seconds and if connection fails, the Node enters AP/Configuration mode again.
# 
# ============================================
#       LOGGING STRUCTURE / DATA FILES
# ============================================
# Main Loot Folder: "/root/loot/csec/bt-bluepine"
# Detection Reports & Logs: "/root/loot/csec/bt-bluepine/detect"
# Probe Reports & Logs: "/root/loot/csec/bt-bluepine/probe"
# Scan Reports & Logs: "/root/loot/csec/bt-bluepine/scan"
# Targets Data: "/root/loot/csec/bt-bluepine/targets"
# Node Data: "/root/loot/csec/bt-bluepine/nodes"
# 
# Saved Targets File: "/root/loot/csec/bt-bluepine/targets/SavedTargets.txt"
# Last Target File (MAC only): "/root/loot/csec/bt-bluepine/targets/LastTarget.txt"
# 
# NOTE: AArch64/ARM64/Debian - Loot/Reports are stored relative to the script directory, in the 'loot' folder.
# ============================================
#             SCAN LED STATUS
# ============================================
#             ------ start ------
# GREEN:            Configuration
# MAGENTA:          IDLE
#             ------ scanning ------
# WHITE:            Resetting adapter
# BLUE SLOW blink:  Scanning Bluetooth Classic
# CYAN SLOW blink:  Scanning Bluetooth LE
# WHITE:            Finished scans
# BLUE:             Cleanup / pre-processing
# GREEN:            Build result file for processing
# YELLOW:           String manipulation of result file
# RED:              Final looping results for display
# MAGENTA:          Finished processing
#             ------ scanning ------
# ============================================
#             RINGTONEs used
# ============================================
# flutter       PAYLOAD LOADED
# glitchHack    SCAN READY
# Achievement   SCAN FOUND ITEMS
# sideBeam      SCAN FOUND NONE
# warning       DETECT FOUND ITEMS
# ScaleTrill    DETECT FOUND NONE
# ============================================
#            Version History
# ============================================
# v2.1 -- GPS & RAM Optimizations, Support Native Pager GPS
# v2.0 -- Pager FW 2.0 Compatibility & Fixes
# v1.6 -- GPS Management, Node Support, AirTag Detection, Fixes
# v1.5 -- Add Nest, Smart Glasses, & Tile Detection
# v1.4 -- AArch64/ARM64/Debian Support
# v1.3 -- Filtering Options + Scantime Tracking
# v1.2 -- GPS Updates + Bug Fixes
# v1.1 -- Configuration Saving + Added Functionality
# v1.0 -- Initial Release
# ============================================
#          Future improvements
# ============================================
# change actual sound setting for pager alerts?
# implement sql lite db instead of current method?
# check if node loses connection, warn if so for which one
# ============================================
# 
