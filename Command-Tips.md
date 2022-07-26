net user 'usuario' /domain

Where the SO was installed? --> systeminfo|find /i "original"

WMIC 
Serial number --> wmic bios get serialnumber 

manufacturer --> wmic baseboard get manufacturer 

product --> wmic baseboard get product 

version --> wmic baseboard get version 

Serial board --> wmic baseboard get serialnumber 

BIOS --> wmic bios get smbiosbiosversion 

Date BIOS --> wmic bios get releasedate 

Windows serial --> wmic path softwarelicensingservice get OA3xOriginalProductKey

Manager --> compmgmt.msc

Disk --> diskmgmt.msc

Clean old credentials --> RunDll32.exe keymgr.dll,KRShowKeyMgr