# Get-AvmHostAutoWakeOnLanByMac
## Synopsis
Action: X_AVM-DE_GetAutoWakeOnLANByMACAddress  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️ / 🖴 / 🏠

## Description
This function returns if a device has auto wake on LAN enabled by MAC address.  
<br />

**Input:**  
| Data type | Variable      | Example or Description |
|-----------|---------------|------------------------|
| String    | NewMACAddress | AB:CD:EF:12:34:56      |

<br />

**Output:**  
| Data type | Variable          | Example                          |
|-----------|-------------------|----------------------------------|
| String    | u                 | urn:dslforum-org:service:Hosts:1 |
| Boolean   | NewAutoWOLEnabled | 0                                |

## Syntax
```powershell
Get-AvmHostAutoWakeOnLanByMac
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewMACAddress <String>]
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
    NewMACAddress = "AB:CD:EF:12:34:56"
}

Get-AvmHostAutoWakeOnLanByMac @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewMACAddress = "AB:CD:EF:12:34:56"
}

Get-AvmHostAutoWakeOnLanByMac @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewMACAddress = "AB:CD:EF:12:34:56"
}

Get-AvmHostAutoWakeOnLanByMac @splatParameters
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
    NewMACAddress = "AB:CD:EF:12:34:56"
}

Get-AvmHostAutoWakeOnLanByMac @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewMACAddress = "AB:CD:EF:12:34:56"
}

Get-AvmHostAutoWakeOnLanByMac @splatParameters
```