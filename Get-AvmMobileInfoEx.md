# Get-AvmMobileInfoEx
## Synopsis
Action: GetInfoEx  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns additional information about mobile status.  
<br />

**Output:**  
| Data type | Variable                   | Example                                                 |
|-----------|----------------------------|---------------------------------------------------------|
| String    | u                          | urn:dslforum-org:service:X_AVM-DE_WANMobileConnection:1 |
| String    | NewSerialNumber            |                                                         |
| Boolean   | NewEnableVoIPPDN           | 0                                                       |
| String    | NewPPPUsername             |                                                         |
| String    | NewPPPUsernameVoIP         |                                                         |
| String    | NewPPPAuthProtocol         | unknown                                                 |
| String    | NewPPPAuthProtocolVoIP     | unknown                                                 |
| String    | NewSoftwareVersion         |                                                         |
| Uint      | NewUptime                  | 0                                                       |
| Uint      | NewPDN1_MTU                | 0                                                       |
| Uint      | NewPDN2_MTU                | 0                                                       |
| String    | NewIMSI                    |                                                         |
| String    | NewAPN_VoIP                |                                                         |
| String    | NewAPN                     |                                                         |
| Boolean   | NewRoaming                 | 0                                                       |
| String    | NewCurrentAccessTechnology | unknown                                                 |
| Int       | NewSignalRSRP0             | 0                                                       |
| Int       | NewSignalRSRP1             | 0                                                       |
| String    | NewCellList                |                                                         |

## Syntax
```powershell
Get-AvmMobileInfoEx
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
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
}

Get-AvmMobileInfoEx @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
}

Get-AvmMobileInfoEx @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmMobileInfoEx @splatParameters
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
}

Get-AvmMobileInfoEx @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
}

Get-AvmMobileInfoEx @splatParameters
```
