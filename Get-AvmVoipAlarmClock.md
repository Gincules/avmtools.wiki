# Get-AvmVoipAlarmClock
## Synopsis
Action: X_AVM-DE_GetAlarmClock  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function gets the information of the alarm clocks, which call the configured phone or all phones at the defined time (X_AVM-DE_AlarmClockTime) and weekdays. X_AVM-DE_AlarmClockPhoneName can be a specific name of the configured phone (e.g. "DECT: Mobilteil 1") or "all phones" (when all phones are supposed to ring). When the configured phone for the alarm clock is deleted, the alarm clock remains active/inactive and the retrieved X_AVM-DE_AlarmClockPhoneName will be empty. If X_AVM-DE_AlarmClockWeekdays is empty, the alarm rings only once.  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| String    | NewIndex | `0-based index`        |

<br />

**Output:**  
| Data type | Variable                        | Example                           |
|-----------|---------------------------------|-----------------------------------|
| String    | u                               | urn:dslforum-org:service:X_VoIP:1 |
| Boolean   | NewX_AVM-DE_AlarmClockEnable    | 0                                 |
| String    | NewX_AVM-DE_AlarmClockName      |                                   |
| String    | NewX_AVM-DE_AlarmClockTime      |                                   |
| String    | NewX_AVM-DE_AlarmClockWeekdays  |                                   |
| String    | NewX_AVM-DE_AlarmClockPhoneName |                                   |

## Syntax
```powershell
Get-AvmVoipAlarmClock
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIndex <String>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipAlarmClock @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipAlarmClock @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipAlarmClock @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipAlarmClock @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipAlarmClock @splatParameters
```
