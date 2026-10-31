# Get-AvmWlanHybridMode
## Synopsis
Action: X_AVM-DE_GetWLANHybridMode  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns information about the WLAN hybrid mode.  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Output:**  
| Data type | Variable         | Example                                      |
|-----------|------------------|----------------------------------------------|
| String    | u                | urn:dslforum-org:service:WLANConfiguration:1 |
| Boolean   | NewEnable        | 0                                            |
| String    | NewBeaconType    | none                                         |
| String    | NewKeyPassphrase |                                              |
| String    | NewSSID          |                                              |
| String    | NewBSSID         | 00:00:00:00:00:00                            |
| String    | NewTrafficMode   | disabled                                     |
| Boolean   | NewManualSpeed   | 0                                            |
| Uint      | NewMaxSpeedDS    | 0                                            |
| Uint      | NewMaxSpeedUS    | 0                                            |

## Syntax
```powershell
Get-AvmWlanHybridMode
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

Get-AvmWlanHybridMode @splatParameters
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

Get-AvmWlanHybridMode @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmWlanHybridMode @splatParameters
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

Get-AvmWlanHybridMode @splatParameters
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

Get-AvmWlanHybridMode @splatParameters
```