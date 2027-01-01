# Hardware Inventory and Diagnostics



## Project Information

* Project: Hardware and PC Diagnostics
* Operating System: Windows 11
* Date: 12/20/2026
* Computer Name: djslaptop



### 1\. CPU Information

* Processor: AMD Ryzen 5 7520U with Radeon Graphics
* Number of cores: 4
* Logical processors: 8
* Windows-reported maximum clock value: 2,801 MHz (2.80 GHz)
* Manufacturer maximum boost clock: Up to 4.30 GHz



Findings



The computer uses an AMD Ryzen 5 7520U processor with four physical cores and eight logical processors.



The processor information was collected using Windows PowerShell and the Get-CimInstance command.



Assessment



The processor was successfully identified. PowerShell returned the expected processor information without errors.



### 2\. RAM Information

* Manufacturer: Unknown (not reported by Windows)
* Total installed RAM: 8 GB
* Memory devices: 2
* Capacity per device: 4GB
* Reported memory speed: 5500 MT/s
* Part number: MT64F1G32D4DR-031 WT



Findings



The computer contains two memory devices with 4 GB capacity each, providing 8 GB of total installed memory.



Windows successfully retrieved the memory capacity, speed, and part number. However, the manufacturer field was reported as Unknown.



Assessment



The installed memory was successfully detected. No hardware failure can be concluded from the missing manufacturer information.



Troubleshooting performed

* Used Get-CimInstance to retrieve physical memory information.
* Corrected the Manufacturer property spelling
* Repeated the command to verify the results.



### 3\. Storage Information

* Manufacturer: KIOXIA
* Drive name: KBG50ZNT256G LS
* Drive type: SSD
* Capacity: 256.06 GB
* Health status: Healthy
* Operational status: OK



Findings



The computer contains a KIOXIA solid-state drive with approximately 256 GB of reported storage capacity.



Windows PowerShell identified the drive as an SSD and reported its health status as Healthy and operational status as OK.



Assessment



The storage drive is currently reporting normal health and operational status through Windows.



No storage-related hardware failure was identified during this inspection.



Troubleshooting performed



* Used Get-PhysicalDisk to identify the storage device.
* Retrieved the drive model and capacity.
* Checked the reported health and operational status.



### 4\. GPU Information

* Graphics card: AMD Radeon(TM) 610M
* Graphics type: Integrated graphics
* Driver version: 32.0.21045.35002
* Display resolution: 1920 x 1080
* Color depth: 32-bit



Findings



The computer uses AMD Radeon 610M integrated graphics, which is part of the AMD Ryzen 5 7520U processor platform.



Windows successfully detected the graphics device and retrieved its driver version and display information.



Assessment



The graphics device was successfully identified. No graphics hardware failure can be concluded from this inspection.



Troubleshooting performed

* Used Get-CimInstance Win32\_VideoController.
* Retrieved the graphics card name.
* Identified the driver version.
* Retrieved the current display resolution.



### 5\. Performance Monitoring

CPU Performance

* CPU usage: 10%
* Current speed: 2.48 GHz
* Base speed: 2.80 GHz
* CPU cores: 4
* Logical processors: 8
* Processes: 265
* Virtualization: Enabled



Findings



Task Manager showed that CPU utilization was approximately 10% during the inspection.



The processor was operating at 2.48 GHz, with a reported base speed of 2.80 GHz.



The CPU has four cores and eight logical processors. Virtualization was also enabled.



Assessment



The processor showed relatively low utilization during this snapshot. No CPU performance problem was identified from this measurement.



Memory Performance

* Installed RAM: 8 GB LPDDR5
* Usable memory: 5.8 GB
* Memory in use: 4.3 GB
* Available memory: 1.6 GB
* Memory utilization: 74%
* Memory not visible to Windows: Approximately 2.17 GB
* Memory speed: 5500 MT/s
* Slots used 2 of 2
* Form factor: Row of chips
* Committed memory: 12.6 / 23.8 GB
* Cached memory: 1.5 GB



Findings



Task Manager reported 8 GB of installed LPDDR5 memory, with approximately 5.8 GB available for Windows.



Approximately 2.2 GB was reserved for hardware.



During the inspection, memory utilization was 74%, with 4.3 GB in use and 1.6 GB available.



Assessment



The computer successfully detected its installed memory. However, the amount of hardware-reserved memory reduces the memory available to Windows.



The memory utilization indicates moderate-to-high usage during this inspection.



Further investigation may help determine how much memory is reserved for integrated graphics and other hardware.



Disk Performance



* Drive: Disk 0 (C:)
* Model: KIOXIA KBG50ZNT256G LS
* Drive type: SSD (NVMe)
* Capacity: 239 GB
* Active time: 4%
* Average response time: 41.1 ms
* Read speed: 0 KB/s
* Write speed: 80.5 KB/s
* System disk: Yes
* Page file: Yes



Findings



Task Manager identified the primary storage device as a KIOXIA NVMe SSD.



During the inspection, disk active time was 4%, with a read speed of 0 KB/s and a write speed of 80.5 KB/s.



The drive was identified as the system disk and was configured to use a page file.



Assessment



The SSD showed low activity during this snapshot. The response-time measurement should be monitored over time before drawing conclusions about storage performance.



No storage hardware failure was established by this inspection.



GPU Performance

* Graphics card: AMD Radeon(TM) 610M
* GPU utilization: 2%
* GPU temperature: 35°C
* Dedicated GPU memory: 1.0 / 2.0 GB
* Shared GPU memory: 0.2 / 2.9 GB
* Total GPU memory usage: 1.2 / 4.9 GB
* Driver version: 32.0.21045.35002
* DirectX version: 12 (Feature Level 12.2)



Findings



Task Manager identified the AMD Radeon 610M integrated graphics processor.



During the inspection, GPU utilization was approximately 2%, and the reported GPU temperature was 35°C.



Windows reported 2 GB of dedicated GPU memory and 2.9 GB of shared GPU memory.



Assessment



The graphics processor showed low utilization and a relatively cool operating temperature during the inspection.



No graphics hardware failure was identified from this snapshot.



Troubleshooting performed



* Opened Task Manager Performance.
* Selected GPU 0.
* Inspected GPU utilization and temperature.
* Reviewed dedicated and shared GPU memory.
* Identified the graphics driver and DirectX version.



### 6\. Device Manager Findings



Devices detected:



* Processor: AMD Ryzen 5 7520U with Radeon Graphics
* Graphics: AMD Radeon 610M
* Storage: KIOXIA KBG50ZNT256G LS
* Wireless Network: MediaTek Wi-Fi 6 MT7921
* Virtual network: VirtualBox Host-Only Ethernet Adapter
* Bluetooth: Bluetooth Device (Personal Area Network)



Warning symbols:



* No obvious yellow warning triangles were visible in the inspected devices.



Driver issues:



* No obvious driver errors were identified in visible devices.
* The Other devices category requires additional inspection.



Findings



Windows Device Manager successfully displayed the computer's main hardware components, including its processor, graphics adapter, storage drive, and network adapter.



A VirtualBox Host-Only Ethernet was also detected.



Assessment



The inspected hardware devices were successfully detected by Windows. Further inspection of Other devices is needed before completing the hardware and driver assessment.



Additional Device Manager Findings



The Other devices category contained five entries:



1. Bluetooth Peripheral Device
2. JL\_SPP
3. RFCOMM COM
4. Spp1
5. WATCH



Findings



Windows displayed five devices under Other devices. These entries may be related to Bluetooth peripherals or devices without properly identified drivers.



Assessment



Potential device recognition or driver issues were identified.



Further investigation is required through Device Properties and Device Status to determine whether any drivers are missing or malfunctioning.



Troubleshooting performed



* Expanded Other devices in Device Manager.
* Identified five additional hardware entries.
* Prepared to inspect individual device properties.



Bluetooth Peripheral Device Investigation



* Device type: Other devices
* Manufacturer: Unknown
* Location: Microsoft Bluetooth Enumerator
* Device status: This device is working properly.



Findings



The Bluetooth Peripheral Device appeared under Other devices in Device Manager.



Although Windows displayed an unknown manufacturer, the Device Status section reported that the device was working properly.



Assessment



No device malfunction was reported by Windows during this inspection.



Additional investigation of the Driver tab is needed to determine the installed driver information.



Troubleshooting performed



* Open Bluetooth Peripheral Device Properties.
* Inspected the General tab.
* Reviewed the device status.
* Confirmed that Windows reported the device as working properly.



Bluetooth Peripheral Device - Driver Investigation



* Driver provider: Unknown
* Driver date: Not available
* Driver version: Not available
* Digital signer: Not digitally signed
* Device status: This device is working properly.



Findings



Windows reported that the Bluetooth Peripheral Device was working properly. However, the Driver tab displayed an unknown provider, unavailable driver date and version, and an unsigned driver status.



Assessment



The device has incomplete driver identification information. Further investigation using Hardware IDs is necessary before determining whether a driver issue exists.



No changes were made to the device or its driver.



Bluetooth Peripheral Device - Hardware ID Investigation



* Device category: Other devices
* Manufacturer: Unknown
* Hardware ID prefix: BTHENUM
* Bluetooth service: UUID: df21fe2c-2515-4fdb-8886-f12c4d67927c
* Identified service: Google Fast Pair Message Stream



Findings



The Bluetooth Peripheral Device contains a Bluetooth service identifier associated with Google's Fast Pair Message Stream.



This suggests that the device may be associated with a Fast Pair-Compatible Bluetooth accessory.



Assessment



The Bluetooth service was partially identified through its Hardware ID.



The exact accessory manufacturer and model have not yet been confirmed.



Windows previously reported that the device was working properly.



Further investigation is required to identify the accessory and determine whether any driver action is necessary.



Bluetooth Peripheral Device - Hardware ID Findings



Hardware IDs:



* BTHENUM{df21fe2c-2515-4fdb-8886-f12c4d67927c}\_VID\&000102b0\_PID\&0000
* BTHENUM{df21fe2c-2515-4fdb-8886-f12c4d67927c}\_LOCALMFG\&0046



Findings:



The device uses a Bluetooth-enumerated service identifier associated with Google's Fast Pair protocol.



The hardware identifier also matches records associated with Microsoft's Bluetooth Personal Area Network driver family.



Assessment:



The exact Bluetooth accessory has not been identified.



Windows previously reported that the device was working properly. Further driver compatibility investigation is required.



No driver changes were performed.



Bluetooth Peripheral Device - Compatible ID Investigation



Compatible IDs:



* BTHENUM{df21fe2c-2515-4fdb-8886-f12c4d67927c}
* BTHENUM{df21fe2c-2515-4fdb-8886-f12c4d67927c}\_GENERIC



Findings



Windows identified the device through its Bluetooth service identifiers.



The compatible IDs provide generic Bluetooth service matching information.



The UUID is associated with Google's Fast Pair Message Stream.



Final Assessment



The device is recognized as a Bluetooth-enumerated service. Its manufacturer and exact accessory identity remain unknown.



Windows previously reported that the device was working properly.



No confirmed hardware failure was identified, and no driver modifications were performed.



Troubleshooting performed



* Inspected General properties.
* Inspected Driver properties.
* Retrieved Hardware IDs.
* Retrieved Compatible IDs.
* Investigated the Bluetooth service identifier.



JL\_SPP Investigation



* Device type: Other devices
* Manufacturer: Unknown
* Location: Microsoft Bluetooth Enumerator
* Device status: This device is working properly.



Findings



The JL\_SPP device appeared under Other devices in Windows Device Manager.



The device is associated with a Bluetooth-enumerated entry. SPP commonly refers to Bluetooth Serial Port Profile.



Assessment



Windows reports that the device is working properly. Its exact manufacturer and accessory identity have not yet been confirmed.



No hardware failure has been established.



Troubleshooting performed



* Opened JL\_SPP Properties.
* Inspected the General tab.
* Checked the device status.
* Confirmed Windows reports that the device is working properly.



RFCOMM COM Investigation



* Device type: Other devices.
* Manufacturer: Unknown
* Location: Microsoft Bluetooth Enumerator
* Device status: This device is working properly.



Findings



RFCOMM COM appeared under Other devices in Windows Device Manager.



RFCOMM is a Bluetooth communication protocol that supports serial-port-style communication between devices.



Assessment



Windows reports that the device is working properly. No confirmed hardware failure was identified.



The exact accessory associated with this entry remains unknown.



Troubleshooting performed



* Opened RFCOMM COM Properties.
* Inspected the General tab.
* Checked the device status.
* Confirmed Windows reports normal operation.



Spp1 Investigation



* Device type: Other devices
* Manufacturer: Unknown
* Location: Microsoft Bluetooth Enumerator
* Device status: This device is working properly.



Findings



Spp1 appeared under Other devices in Windows Device Manager.



The name suggests a Bluetooth Serial Port Profile-related entry.



Assessment



Windows reports that the device is working properly. Its exact manufacturer and associated accessory have not been identified.



No confirmed hardware failure was detected.



Troubleshooting performed



* Open Spp1 Properties.
* Inspected the General tab.
* Reviewed the device status.
* Confirmed Windows reports normal operation.



WATCH



* Device type: Other devices
* Manufacturer: Unknown
* Location: Microsoft Bluetooth Enumerator
* Device status: This device is working properly.
* Assessment: Windows recognizes this Bluetooth-related entry and reports no device error. The exact device identity is unknown.



Task 6: Device Manager Inspection



Purpose: Inspect Windows Device Manager for hardware detection and driver problems.



Findings



* Main hardware categories were expanded and inspected.
* AMD Ryzen 5 7520U processor detected.
* AMD Radeon 610M graphics detected.
* KIOXIA NVMe SSD detected.
* MediaTek Wi-Fi 6 network adapter detected.
* Bluetooth devices detected.
* Integrated camera, monitor, keyboard, and audio devices detected.
* Five entries under Other devices were inspected.
* The inspected Other devices entries reported that they were working properly.
* No yellow warning triangles or red X symbols were observed in the recording.



Assessment:



Windows detects the computer's main hardware devices. No obvious hardware or driver warning symbols were observed during this inspection. The exact identities of the five entries under Other devices remain unknown.



Conclusion: No immediate hardware problem was identified through this Device Manager inspection.



### 7\. Event Viewer and BitLocker Investigation



Purpose: Investigate Windows system errors and determine whether they indicate hardware or software problems.



Findings 1: WindowsUpdateClient



* Event ID: 20
* Level: Error
* Description: Windows failed to install an application update.
* Assessment: Software update issue; not confirmed as a hardware problem.



Findings 2: BitLocker-Driver



* Event ID: 24641
* Level: Error
* Description: An unexpected error occurred while retrieving the BitLocker volume master key during restart.
* Assessment: Requires investigation, but the current BitLocker status shows protection is active.



BitLocker Status Check



* Drive: C:
* Size: 236.25 GB
* Percentage Encrypted: 100%
* Encryption Method: XTS-AES 128
* Protection Status: Protection On
* Lock status: Unlocked
* Key Protectors: TPM and Numerical Password



Conclusion: The BitLocker status check confirms that the Windows drive is fully encrypted and protection is enabled. The previously recorded BitLocker error did not correspond to protection being disabled at the time of this check.



Findings 3: WHEA-Logger

* Event source: WHEA-Logger
* Log: System
* Matching events: 0
* Assessment: No windows Hardware Error Architecture events were found in the System log during this inspection. No WHEA-reported hardware errors were identified.



Findings 4: Windows System Log Cleared



* Source: Eventlog
* Event ID: 104
* Level: Information
* Date: December 22, 2026
* Description: The System log file was cleared.
* Assessment: Previous System log entries are no longer available in the current log. This prevents further inspection of historical Kernel-Power events through this log.



Additional Note - System Log Clearing



During the investigation, the System event log was accidentally cleared while attempting to clear the active filter.



* Event ID: 104
* Source: Eventlog
* Date: December 22, 2026
* Impact: Historical System log entries were removed.
* Corrective action: No further changes were made. Windows will continue generating new Systems events



Lesson Learned: The Clear Filter and Clear Log options are different. Clear Filter removes search criteria, while Clear Log deletes recorded events.



Finding 5: Kernel-Power Investigation



* Event ID: 41
* Source: Kernel-Power
* Current matching events: 0
* Historical findings from IT Project 1:

  - December 4, 2026: Kernel-Power Event ID 41.
  - December 11, 2026: Kernel-Power Event ID 41.



Assessment: Previous investigation identified unexpected shutdown events. The current System log contains no matching Event ID 41 entries because the log was accidentally cleared on December 22, 2026. The original events cannot currently be examined further.



### 8\. Hardware Assessment



1. CPU Assessment



* Processor: AMD Ryzen 5 7520U
* Cores: 4
* Logical processors: 8
* Assessment: The processor was detected successfully. No obvious CPU problem was identified during the performance monitoring snapshot.



2\. RAM Assessment



* Installed memory: 8 GB
* Usable memory: Approximately 5.8 GB
* Memory not visible to Windows: Approximately 2.17 GB
* Assessment: The computer has limited available memory for demanding multitasking. Memory pressure may contribute to slow performance.



3\. Storage Assessment



* Drive: KIOXIA NVMe SSD
* Capacity: Approximately 256 GB
* Health status: Healthy
* Operational status: OK
* Assessment: Windows reports that the SSD is healthy. No storage failure was identified during this inspection.



4\. GPU Assessment



* Graphics: AMD Radeon 610M
* Temperature during monitoring: 35°C
* Utilization during monitoring: 2%
* Assessment: The graphics adapter was detected successfully. No obvious problem was identified during the recorded snapshot.



5\. System and Hardware Error Assessment



* Device Manager: No warning symbols observed.
* WHEA-Logger: No matching events found.
* BitLocker: Protection enabled and drive fully encrypted.
* Kernel-Power: Historical unexpected shutdown events identified.
* Assessment: No confirmed hardware failure was identified. Historical shutdown events require further investigation if they continue.



#### 6\. Overall Hardware Assessment



The computer's main hardware components were detected successfully, and Windows reports the KIOXIA SSD as healthy. The primary performance limitation identified is the 8 GB RAM configuration, of which approximately 5.83 GB is visible to Windows. Historical unexpected shutdown events were also identified and should be monitored if they occur again.

Overall conclusion: The computer is operational based on the inspections performed. No confirmed hardware failure was identified. Memory limitations and historical unexpected shutdowns remain areas for further investigation.



Additional RAM Investigation



PowerShell command:

Get-CimInstance Win32\_OperatingSystem | Select-Object TotalVisibleMemorySize, FreePhysicalMemory



Results:



* Installed RAM: 8 GB
* Total visible memory: 6,108,668 KB (approximately 5.83 GB)
* Free physical memory: 1,726,752 KB (approximately 1.65 GB)
* Memory not visible to Windows: Approximately 2.17 GB



Assessment: Windows can access approximately 5.83 GB of the installed 8 GB RAM. The remaining approximately 2.17 GB is not visible to Windows. Its exact allocation has not been confirmed.



Additional Hardware Investigation: RAM Configuration



Computer: Lenovo IdeaPad Slim 3 15AMN8

Machine Type: 82XQ



Findings:



* Processor: AMD Ryzen 5 7520U.
* Graphics: AMD Radeon 610M integrated graphics.
* Installed RAM: 8 GB LPDDR5-5500.
* Memory configuration: Soldered dual-channel memory.
* Memory upgradeability: Not upgradeable according to Lenovo specifications.
* Windows-visible memory: Approximately 5.83 GB.
* Hardware-reserved memory: Approximately 2.17 GB.



Assessment: Lenovo specifications confirm that this model uses soldered, non-upgradeable memory. The integrated Radeon graphics use shared system memory, but the exact allocation responsible for all hardware-reserved memory has not been established.



Conclusion: The computer's 8 GB RAM configuration is a hardware limitation for demanding multitasking. A RAM upgrade is not supported.



Final RAM Capacity Investigation



PowerShell command:

Get-CimInstance Win32\_PhysicalMemoryArray | Select-Object MemoryDevices, MaxCapacity, MaxCapacityEx



Results:



* Memory devices reported by firmware: 2
* Maximum capacity reported: 8,388,608 KB (8 GB)
* Extended maximum capacity: 8,388,608 KB (8 GB)



Assessment: The firmware-reported maximum capacity agrees with the 8 GB currently installed. Lenovo's specifications identify the memory as soldered and non-upgradeable.



Conclusion: The computer has an 8 GB memory configuration with no supported RAM upgrade. The exact cause of the approximately 2.17 GB hardware reservation remains unconfirmed.



### 9\. Lessons Learned | Hardware Troubleshooting and Recommendations



1. RAM and Performance

Finding: The computer has 8 GB of installed RAM, with approximately 5.83 GB visible to Windows.

Recommendation: Close unnecessary applications, reduce the number of open browser tabs, and monitor memory usage through Task Manager.

Reason: Limited available memory can affect multitasking and application responsiveness.

2. Hardware-Reserved Memory

Finding: Approximately 2.17 GB is not visible to Windows.

Recommendation: Review Lenovo documentation and monitor memory allocation. Avoid changing BIOS settings without confirming the cause.

Reason: The exact cause of the hardware-reserved memory has not been established.

3. Unexpected Shutdowns

Finding: Historical Kernel-Power Event ID 41 entries were identified during an earlier investigation.

Recommendation: Monitor future system events. If unexpected shutdowns continue, investigate power delivery, overheating, drivers, and hardware stability.

Reason: Event ID 41 indicates that Windows restarted without a clean shutdown. It does not identify the underlying cause.
4. SSD Maintenance

Finding: The KIOXIA NVMe SSD reports Healthy and Operational Status OK.

Recommendation: Maintain regular backups and periodically check SSD health.

Reason: Regular backups help protect important data if a storage problem develops.
5. Device Manager

Finding: Five entries under Other devices remained unidentified during the inspection.

Recommendation: Investigate the hardware IDs and compatible IDs of unidentified devices before installing or changing drivers.

Reason: Identifying devices before making driver changes helps prevent unnecessary driver installations and troubleshooting errors.

Additional Memory Performance Test

PowerShell command: Get-Counter '\\Memory\\Pages/sec'



Result:

* Computer: djslaptop
* Pages/sec: 0
* Date: December 22, 2026

Assessment: Windows reported zero pages per second during this individual sample. No paging activity was detected at that moment. Additional samples are needed to evaluate memory activity over time.



Five-Sample Memory Performance Test



PowerShell command:

Get-Counter '\\Memory\\Pages/sec' -SampleInterval 2 -MaxSamples 5



Results:



* Sample 1: 0 Pages/sec
* Sample 2: 0 Pages/sec
* Sample 3: 0 Pages/sec
* Sample 4: 0 Pages/sec
* Sample 5: 33.34 Pages/sec



Assessment:



The computer reported zero pages per second during the first four samples. The final sample increased to approximately 33.34 pages per second. This indicates some page-reading activity at that moment, but the short test does not establish a memory problem. Additional monitoring alongside memory usage would be needed to determine whether memory pressure is occurring.



Paging File Usage Investigation

PowerShell command:

Get-CimInstance Win32\_PageFileUsage | Select-Object Name, AllocatedBaseSize, CurrentUsage, PeakUsage



Results:

* Paging file: C:\\pagefile.sys
* Allocated size: 18,432 MB (18 GB)
* Current usage: 314 MB
* Peak usage: 1,746 MB (approximately 1.75 GB)

Assessment:



Windows has an 18 GB paging file configured on the C: drive. At the time of inspection, approximately 314 MB was being used, with a recorded peak of approximately 1.75 GB. This indicates that Windows has used virtual memory, but these results alone do not establish a memory fault or explain application slowdowns.



Automatic Paging File Configuration



PowerShell command:

Get-CimInstance Win32\_ComputerSystem | Select-Object AutomaticManagedPagefile



Result:



AutomaticManagedPagefile: True



Assessment:



Windows is configured to automatically manage the paging file. This allows the operating system to adjust virtual-memory allocation as needed. No manual paging-file configuration is necessary based on this finding.



Physical Memory Usage Investigation



PowerShell command:

Get-CimInstance Win32\_OperatingSystem | Select-Object TotalVisibleMemorySize, FreePhysicalMemory



Results:



* Total visible memory: 6,108,668 KB (approximately 5.83 GB)
* Free physical memory: 1,264,236 KB (approximately 1.21 GB)
* Estimated memory in use: 4.62 GB
* Estimated memory utilization: 79.3%



Assessment:



During this inspection, approximately 79.3% of Windows-visible physical memory was in use. Only about 1.21 GB was available. This indicates limited memory headroom and could contribute to slower performance when multiple applications or browser tabs are open.



Top Memory-Using Processes



PowerShell command:

Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 ProcessName, @{Name="Memory\_MB";Expression={\[math]::Round($\_.WorkingSet64 / 1MB, 2)}}



Findings:



Memory Compression: 730.23 MB



* Firefox processes: 583.88 MB, 263.07 MB, 97.26 MB, and 69.71 MB
* Microsoft Defender (MsMpEng): 164.51 MB
* Windows Explorer: 158.55 MB
* TextInputHost: 96.94 MB
* Notepad: 76.81 MB
* CrossDeviceService: 62.82 MB



Assessment:



Memory Compression was the largest individual process entry. Four Firefox processes appeared in the top 10, using approximately 1,014 MB combined. Firefox is a significant memory consumer on this computer. This supports the recommendation to reduce unnecessary browser tabs and extensions when memory is limited.



Windows Memory Diagnostic Event Investigation



PowerShell command:



Get-WinEvent -FilterHashtable @{ LogName = 'System'; ProviderName = 'Microsoft-Windows-MemoryDiagnostics-Results' } -MaxEvents 5 | Select-Object TimeCreated, Id, Message



Result:



No events were found that matched the specified selection criteria.



Assessment:



No Windows Memory Diagnostic results were available in the System event log during this investigation. This finding does not establish whether the physical RAM passed or failed a diagnostic test. The results of the separate Windows Memory Diagnostic investigation are documented independently in this report.



BitLocker Verification After Memory Diagnostic Restart



PowerShell command:

manage-bde -status C:



Results:



* Conversion Status: Used Space Only Encrypted
* Percentage Encrypted: 100%
* Encryption Method: XTS-AES 128
* Protection Status: Protection On
* Lock Status: Unlocked
* Key Protectors: TPM and Numerical Password



Additional Observation:



During the restart associated with the Windows Memory Diagnostic process, Windows requested the BitLocker recovery key before allowing the computer to finish starting.



Assessment:



After the recovery key was entered, BitLocker protection remained enabled. The drive was fully encrypted and unlocked. The recovery prompt should be documented, but it does not independently establish a hardware or encryption failure.



Windows Memory Diagnostic Test



Diagnostic tool: Windows Memory Diagnostic (mdsched.exe)



Results:



* Diagnostic completed successfully.
* No memory errors were reported.



Assessment:



Windows Memory Diagnostic completed its test and did not report any memory errors. This is a positive result and provides no current evidence of a physical RAM fault. However, a successful diagnostic does not completely rule out intermittent memory problems.



BitLocker Recovery Observation



The BitLocker recovery prompt encountered during the diagnostic restart is documented in the earlier BitLocker Verification After Memory Diagnostic Restart section.



SSD Health Verification



PowerShell command:

Get-PhysicalDisk | Select-Object FriendlyName, HealthStatus, OperationalStatus



Results:



* Drive: KBG50ZNT256G LS KIOXIA
* Health Status: Healthy
* Operational Status: OK



Assessment:



Windows reports that the KIOXIA NVMe SSD is Healthy and operating normally. No current drive-health warning was detected during this inspection. Regular backups are still recommended because a healthy status does not guarantee that a storage device cannot fail.

IT Project 2 - Final Hardware Inventory Report

Project Overview

Project Name: Hardware Identification and PC Diagnostics

Computer Manufacturer: Lenovo

Computer Model: IdeaPad Slim 3 15AMN8

Machine Type: 82XQ

Operating System: Windows

Computer Name: djslaptop

Project Objective

The objective of this project was to identify the computer's hardware components, inspect system performance, investigate possible hardware issues, and document troubleshooting recommendations using Windows tools and PowerShell.

Final Project Assessment

The computer's CPU, RAM, SSD, and integrated graphics were successfully identified and inspected. Windows Memory Diagnostic reported no memory errors, and the KIOXIA NVMe SSD reported Healthy status with an Operational Status of OK.

The investigation identified limited available physical memory during multitasking as a potential performance concern. Firefox was also identified as a significant memory consumer.

No confirmed physical hardware failure was identified during this investigation.

Final Recommendation

Continue monitoring system performance, reduce unnecessary browser tabs and background applications, maintain regular backups, and monitor future Windows system errors or unexpected shutdowns.

Project Conclusion

This project provided practical experience with Windows hardware identification, PowerShell commands, Task Manager, Device Manager, Event Viewer, BitLocker verification, and Windows Memory Diagnostic.

The collected information provides a documented hardware baseline that can be used for future troubleshooting and maintenance.

### 10\. Screenshots | Final Hardware Inventory Report and Portfolio Review
* [Screenshot 01— CPU Information](<Screenshots/Screenshot 01— CPU Information.png>)
* [Screenshot 02— RAM Information](<Screenshots/Screenshot 02— RAM Information.png>)
* [Screenshot 03— Storage Information](<Screenshots/Screenshot 03— Storage Information.png>)
* [Screenshot 04— GPU Information](<Screenshots/Screenshot 04— GPU Information.png>)
* [Screenshot 05— Task Manager CPU  ](<Screenshots/Screenshot 05— Task Manager CPU  .png>)
* [Screenshot 06— Task Manager Memory](<Screenshots/Screenshot 06— Task Manager Memory.png>)
* [Screenshot 07— Task Manager Disk](<Screenshots/Screenshot 07— Task Manager Disk.png>)
* [Screenshot 08— Task Manager GPU](<Screenshots/Screenshot 08— Task Manager GPU.png>)
* [Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device — Driver](<Screenshots/Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device — Driver.png>)
* [Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device —Detail— Hardware IDs ](<Screenshots/Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device —Detail— Hardware IDs .png>)
* [Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device —Detail](<Screenshots/Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device —Detail.png>)
* [Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device—General ](<Screenshots/Screenshot 09— Device Manager— Other Device—Bluetooth Peripheral Device—General .png>)
* [Screenshot 09— Device Manager— Other Device—JL_SPP](<Screenshots/Screenshot 09— Device Manager— Other Device—JL_SPP.png>)
* [Screenshot 09— Device Manager— Other Device—RFCOMM COM](<Screenshots/Screenshot 09— Device Manager— Other Device—RFCOMM COM.png>)
* [Screenshot 09— Device Manager— Other Device—Spp1](<Screenshots/Screenshot 09— Device Manager— Other Device—Spp1.png>)
* [Screenshot 09— Device Manager— Other Device—WATCH](<Screenshots/Screenshot 09— Device Manager— Other Device—WATCH.png>)
* [Screenshot 09— Device Manager—Other Device ](<Screenshots/Screenshot 09— Device Manager—Other Device .png>)
* [Screenshot 09—Device Manager](<Screenshots/Screenshot 09—Device Manager.png>)
* [Screenshot 10— Event Viewer](<Screenshots/Screenshot 10— Event Viewer.png>)
* [Screenshot 11— Memory Activity](<Screenshots/Screenshot 11— Memory Activity.png>)
* [Screenshot 12— Paging File Usage](<Screenshots/Screenshot 12— Paging File Usage.png>)
* [Screenshot 13— Automatic Paging File Management](<Screenshots/Screenshot 13— Automatic Paging File Management.png>)
* [Screenshot 14— Physical Memory Usage](<Screenshots/Screenshot 14— Physical Memory Usage.png>)
* [Screenshot 15— Top Memory-Using Processes](<Screenshots/Screenshot 15— Top Memory-Using Processes.png>)
* [Screenshot 16— Memory Diagnostic Documented Result](<Screenshots/Screenshot 16— Memory Diagnostic Documented Result.png>)
* [Screenshot 17— BitLocker](<Screenshots/Screenshot 17— BitLocker.png>)
* [Screenshot 18— Final SSD Health Check](<Screenshots/Screenshot 18— Final SSD Health Check.png>)
* [Screenshot 19— Final Hardware Inventory Report](<Screenshots/Screenshot 19— Final Hardware Inventory Report.png>)
