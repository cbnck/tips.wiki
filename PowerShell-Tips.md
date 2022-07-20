Welcome to the tips for POWERSHELL. After the arow is the command that you need to use

1-)got the power --> Set-ExecutionPolicy Unrestricted

2-) How to get the true "OU" in active directory using powershell --> Get-ADComputer -Identity 'hostname' 

3-) How to get the uptime? -> (get-date) - (gcim Win32_OperatingSystem).LastBootUpTime 

... you can get one report with more details running --> Get-EventLog System | Where-Object {$_.EventID -eq “1074” -or $_.EventID -eq “6008” -or $_.EventID -eq “1076” -or $_.EventID -eq “6005” -or $_.EventID -eq “6006” -or $_.EventID -eq “6009”} | ft Machinename, TimeWritten, UserName, EventID, Message -AutoSize -Wrap > c:\LogShutdown.txt 

4-) Discovery the windows date instalation --> systeminfo | find "Install Date"

5-)update owershell install the version 7 or higher --> https://aka.ms/PowerShell-Release?tag=v7.2.2

6-)Install Azure modules --> Install-Module -Name Azure
   and then --> Install-Module -Name Azure -AllowClobber
