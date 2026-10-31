# Set-AvmMgmtSrvrPeriodicInform
## Synopsis
Action: SetPeriodicInform  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets the management servers periodic inform parameters.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable                  | Example or Description |
|-----------|---------------------------|------------------------|
| Boolean   | NewPeriodicInformEnable   | 1                      |
| Uint      | NewPeriodicInformInterval | 1440                   |
| DateTime  | NewPeriodicInformTime     | `1970-01-01T00:00:00`  |

<br />

**Output:**  
| Data type | Variable      | Example                                     |
|-----------|---------------|---------------------------------------------|
| String    | u             | urn:dslforum-org:service:ManagementServer:1 |

## Syntax
```powershell
Set-AvmMgmtSrvrPeriodicInform
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewPeriodicInformEnable <Boolean>]
    [-NewPeriodicInformInterval <Uint>]
    [-NewPeriodicInformTime <DateTime>]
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
    NewPeriodicInformEnable = 1
    NewPeriodicInformInterval = 1440
    NewPeriodicInformTime = "1970-01-01T00:00:00"
}

Set-AvmMgmtSrvrPeriodicInform @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPeriodicInformEnable = 1
    NewPeriodicInformInterval = 1440
    NewPeriodicInformTime = "1970-01-01T00:00:00"
}

Set-AvmMgmtSrvrPeriodicInform @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewPeriodicInformEnable = 1
    NewPeriodicInformInterval = 1440
    NewPeriodicInformTime = "1970-01-01T00:00:00"
}

Set-AvmMgmtSrvrPeriodicInform @splatParameters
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
    NewPeriodicInformEnable = 1
    NewPeriodicInformInterval = 1440
    NewPeriodicInformTime = "1970-01-01T00:00:00"
}

Set-AvmMgmtSrvrPeriodicInform @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewPeriodicInformEnable = 1
    NewPeriodicInformInterval = 1440
    NewPeriodicInformTime = "1970-01-01T00:00:00"
}

Set-AvmMgmtSrvrPeriodicInform @splatParameters
```