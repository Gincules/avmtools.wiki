# Get-AvmWlanConnectionInfo
## Synopsis
Action: X_AVM-DE_GetWLANConnectionInfo  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: −

## Description
This function returns information about the Wi-Fi connection of the requesting Wi-Fi host device. If the device is not directly connected to any of the access points, the status code 714 (no such entry in array) will be returned.  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Output:**  
| Data type | Variable                      | Example                                        |
|-----------|-------------------------------|------------------------------------------------|
| String    | u                             | urn:dslforum-org:service:WLANConfiguration:1   |
| String    | NewAssociatedDeviceMACAddress |                                                |
| String    | NewSSID                       |                                                |
| String    | NewBSSID                      |                                                |
| String    | NewBeaconType                 | `None, 11i, WPAand11i, 11iandWPA3 or OWETrans` |
| Byte      | NewChannel                    | `0 means auto channel`                         |
| String    | NewStandard                   | `b, g, n, ac, ax or empty`                     |
| Byte      | NewX_AVM-DE_SignalStrength    | 0                                              |
| Ushort    | NewX_AVM-DE_Speed             | 0                                              |
| Uint      | NewX_AVM-DE_SpeedRX           | 0                                              |
| Uint      | NewX_AVM-DE_SpeedMax          | 0                                              |
| Uint      | NewX_AVM-DE_SpeedRXMax        | 0                                              |

## Syntax
```powershell
Get-AvmWlanConnectionInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-WlanInstance <Byte>]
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

Get-AvmWlanConnectionInfo @splatParameters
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

Get-AvmWlanConnectionInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmWlanConnectionInfo @splatParameters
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

Get-AvmWlanConnectionInfo @splatParameters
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

Get-AvmWlanConnectionInfo @splatParameters
```