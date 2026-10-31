# Get-AvmWlanSpecificDeviceInfoByIp
## Synopsis
Action: X_AVM-DE_GetSpecificAssociatedDeviceInfoByIp  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️

## Description
This function returns specific associated device information by IP address.  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Input:**  
| Data type | Variable                     | Example or Description |
|-----------|------------------------------|------------------------|
| String    | NewAssociatedDeviceIPAddress | `192.168.178.2`        |

<br />

**Output:**  
| Data type | Variable                      | Example                                      |
|-----------|-------------------------------|----------------------------------------------|
| String    | u                             | urn:dslforum-org:service:WLANConfiguration:1 |
| String    | NewAssociatedDeviceMACAddress | `1A:2B:3C:4D:5E:6F`                          |
| Boolean   | NewAssociatedDeviceAuthState  | 1                                            |
| Ushort    | NewX_AVM-DE_Speed             | 65                                           |
| Byte      | NewX_AVM-DE_SignalStrength    | 25                                           |

## Syntax
```powershell
Get-AvmWlanSpecificDeviceInfoByIp
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-WlanInstance <Byte>]
    [-NewAssociatedDeviceIPAddress <String>]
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
    NewAssociatedDeviceIPAddress = "192.168.178.2"
}

Get-AvmWlanSpecificDeviceInfoByIp @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewAssociatedDeviceIPAddress = "192.168.178.2"
}

Get-AvmWlanSpecificDeviceInfoByIp @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewAssociatedDeviceIPAddress = "192.168.178.2"
}

Get-AvmWlanSpecificDeviceInfoByIp @splatParameters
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
    NewAssociatedDeviceIPAddress = "192.168.178.2"
}

Get-AvmWlanSpecificDeviceInfoByIp @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewAssociatedDeviceIPAddress = "192.168.178.2"
}

Get-AvmWlanSpecificDeviceInfoByIp @splatParameters
```