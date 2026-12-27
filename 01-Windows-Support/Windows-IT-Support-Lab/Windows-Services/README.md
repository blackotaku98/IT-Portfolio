# Windows Services Inventory



## Project Overview



This folder contains a Windows services inventory collected using PowerShell.



The inventory documents Windows and third-party services, including their current status, startup type, and whether they can be stopped.



The purpose of this documentation is to practice Windows service management, PowerShell data collection, and system administration.



## Files



### Services.csv



A cleaned service inventory containing the following fields:



* Name
* DisplayName
* Status
* StartType
* CanStop



Contains 293 service records sorted alphabetically by display name.



### Services-Full-Export.csv



The original, full PowerShell service export preserved as a backup. It contains additional service properties that are not included in the cleaned inventory.



## PowerShell Commands Used



### Collect Windows Services



```powershell

Get-Service

```



### Create a Clean Service Inventory



```powershell

Get-Service | Select-Object Name, DisplayName, Status, StartType, CanStop | Sort-Object DisplayName | Export-Csv -Path "Services.csv" -NoTypeInformation

```



### Count Service Records



```powershell

(Import-Csv ".\\Services.csv").Count

```



### Verify Exported Files



```powershell

Get-ChildItem -File | Select-Object Name, Length

```



## Skills Demonstrated



* PowerShell service enumeration
* Windows service identification
* CSV data export and organization
* PowerShell object filtering and sorting
* Windows service inventory documentation
* Basic Windows system administration

