&#x20;**IT Support Incident Report**



&#x20; **Ticket Information**



* Ticket ID: IT-001
* Date: 12/15/2026
* Technician: Student Technician
* Status: Open



&#x20; **Reported Problem**



The employee reports that their computer has been running slowly. Applications occasionally freeze, and they sometimes experience problems accessing websites. The employee also reported receiving a Windows error message the previous day.



The issue has not yet been diagnosed.



&#x20;  **Computer Information**



* Computer Name: DJSLAPTOP
* Operating System: Microsoft Windows 11 Home
* Windows Version: 10.0.26300 (Build 26300)
* Manufacturer: Lenovo
* Model: 82XQ
* Installed RAM: 5,965 MB (approximately 5.83 GB)
* Processor: Pending Investigation



&#x20; **Investigation**



&#x20;  1. **Performance**

* CPU usage: Five measurements collected using PowerShell. CPU utilization ranged from 1.23% to 3.06%, averaging approximately 2.26%.
* Memory usage: 5.83 GB total, 4.47 GB used, and 1.35 GB free. Approximately 76.8% memory utilization.
* Storage availability: 236.25 GB, 121.96 GB used, and 114.29 GB free. Approximately 48.4% free space.

Performance Findings: CPU utilization was low during testing. Memory utilization was approximately 76.8%, indicating limited available memory headroom. Storage capacity does not appear to be an immediate concern based on available free space.

&#x20;

&#x20;  2. Network

* IP address: \[REDACTED].
* Default gateway: \[REDACTED].
* DNS server: cdns01.comcast.net \[REDACTED].
* DNS resolution: Successful. Google.com resolved to multiple IPv4 and IPv6 address.
* Internet connectivity: Successful. Ping to 1.1.1.1 received 4 of 4 responses with 0% packet loss.
* Ping latency: Minimum 23 ms, maximum 2,160 ms, average 601 ms.
* HTTPS connectivity: Successful. TCP connection to google.com on port 443 succeeded.

Network Findings: DNS resolution and HTTPS connectivity are functioning. The ping test showed no packet loss, but one response experienced unusually high latency. Additional testing would be needed to determine whether this is recurring.

&#x20;

&#x20;  3. Windows Errors

* System log: 10 error events were found.
* Firewall: Event ID 2042 — Firewall configuration read failures.
* BitLocker: Event ID 24641 — Unexpected BitLocker errors.
* Service Control Manager: Events 7000, 7009, 7030, and 7034 — Service startup failures, timeouts, and unexpected termination.
* Volume Shadow Copy: Event ID 36 — Shadow copies of volume C: were aborted.
* Application log: 10 error events were found.
* Application crashes: Event ID 1000 —— Errors involving AtiSetup.exe and Lenovo Vantage.
* .NET Runtime: Event ID 1026 —— Lenovo Vantage component error.
* User Profiles Service: Event ID 1512 —— Windows encountered problems unloading registry files.
* VSS: Events 13 and 8193 —— Volume Shadow Copy Service errors.

Windows Error Findings: Multiple System and Application errors were identified. Some involve Lenovo and AMD software, Windows services, and Volume Shadow Copy. Further investigation is required to determine whether these errors contributed to the reported performance problems.



Additional Application Crash Investigation



A detailed review of Application Error Event ID identified five application crashes:



* AMD Installer (AtiSetup.exe): Crashed on December 16, 2026. Exception code 0xc0000005
* Lenovo Vantage Telemetry: Crashed on December 11, 2026. Exception code 0xe043452.
* Lenovo UD Client Service: Crashed on December 9, 2026. Exception code 0xc0000005.
* Lenovo Machine Fix Add-in: Crashed on December 3, 2026. Exception code 0xe0434352.
* Mozilla Firefox: Crashed on December 1, 2026. Exception code 0x80000003.



Additional Findings: Multiple crashes involving Lenovo software were recorded. An AMD installer crash and a Firefox crash were also identified. These events may indicate software instability, but further testing is needed to determine whether they contributed to the reported computer performance issues.



Unexpected Shutdown Investigation



PowerShell identified five unexpected shutdown/restart incidents in the System event log.

* Event ID 41 —— Kernel-Power: Windows restarted without completing a proper shutdown.
* Event ID 6008 ——  EventLog: Windows recorded an unexpected shutdown.
* Recorded dates: October 11, November 21, November 28, December 4, and December 11, 2026.

Findings: The computer has a history of unexpected shutdowns or restarts. These incidents could indicate power interruptions, system crashes, or periods when Windows stopped responding. Further investigation is needed to identify the underlying cause.



Windows Startup Information

* Last boot date: December 17, 2026.
* Last boot time: 9:05:56 AM.
* Command used: (Get-CimInstance Win32\_OperatingSystem).LastBootUpTime



Findings: Windows was running from its most recent startup on December 17, 2026, at 9:05:56 AM. This conforms the latest startup time but does not identify the cause of previous unexpected shutdowns.



Windows Uptime Investigation

* Last startup: December 17, 2026, at 9:05:56 AM.
* Recorded uptime: 3 hours, 53 minutes, and 32 seconds.
* Total uptime: Approximately 3.89 hours.



Findings: The computer had been running for approximately 3 hours and 54 minutes when the uptime command was executed. This confirms the duration since the most recent Windows startup.

&#x20;

&#x20; Findings



The investigation identified several potential performance and stability concerns. Memory utilization was approximately 76.8%, while CPU utilization remained low during testing. Network connectivity and DNS resolution were successful, with occasional high ping latency. Multiple Application crashes, Windows service errors, and unexpected shutdown events were also identified. Additional investigation is recommended to determine whether these issues are related.





&#x20; Possible Causes



Possible causes include limited available memory, application instability, and Windows service failures. Event Viewer also identified multiple unexpected shutdowns, which may indicate system stability or power-related problems. Network latency also contribute to slow internet access. Further troubleshooting is required to confirm the underlying causes.



&#x20; Resolution



System diagnostics were performed to evaluate computer performance, network connectivity, application stability, and Windows errors. The investigation identified several potential issues, including high memory utilization, application crashes, and unexpected shutdown events. No permanent changes were made because the root cause has not yet been confirmed. Additional troubleshooting and software checks are recommended.



&#x20; Verification

Verification testing confirmed that basic network connectivity, DNS resolution, and HTTPS connections were functioning successfully during testing. CPU utilization was low, and sufficient storage space was available. However, memory utilization was relatively high, and unexpected shutdown events were identified. Since no repairs were performed, the overall resolution has not yet been verified.



&#x20; Final Status



Status: Pending Further Investigation



The incident remains open because the root cause has not been confirmed and no permanent repairs have been performed. Initial diagnostics identified potential memory, software stability, and system reliability concerns. Additional troubleshooting is required before the incident can be considered resolved.



&#x20; Technician Notes



PowerShell diagnostics and Windows Event Viewer logs were used to investigate the reported computer issues. Multiple application crashes, Windows service errors, and unexpected shutdown events were identified. It is recommended that the system's memory usage, application stability, and Windows services be monitored. Additional testing should be performed to identify the root cause before making permanent changes.

