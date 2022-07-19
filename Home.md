Welcome to the tips.

1-) How to get the true "OU" in active directory using powershell -> Get-ADComputer -Identity 'hostname' 

2-) How to get the uptime? -> (get-date) - (gcim Win32_OperatingSystem).LastBootUpTime 

... you can get one report with more details running -> Get-EventLog System | Where-Object {$_.EventID -eq “1074” -or $_.EventID -eq “6008” -or $_.EventID -eq “1076” -or $_.EventID -eq “6005” -or $_.EventID -eq “6006” -or $_.EventID -eq “6009”} | ft Machinename, TimeWritten, UserName, EventID, Message -AutoSize -Wrap > c:\LogShutdown.txt 
