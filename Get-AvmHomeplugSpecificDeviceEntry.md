# Get-AvmHomeplugSpecificDeviceEntry
## Synopsis
Action: GetSpecificDeviceEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / ⚙️

## Description
> ℹ️ Renamed in avmtools 4.0.0. The old name `Get-AvmHomeplugSpecificDevicEntry` is kept as an alias.

This function returns specific homeplug device information by MAC address.  
<br />

**Input:**  
| Data type | Variable      | Example or Description |
|-----------|---------------|------------------------|
| String    | NewMACAddress | AB:CD:EF:01:02:03      |

<br />

**Output:**  
| Data type | Variable            | Example                                      |
|-----------|---------------------|----------------------------------------------|
| String    | u                   | urn:dslforum-org:service:X_AVM-DE_Homeplug:1 |
| Boolean   | NewActive           |                                              |
| String    | NewName             |                                              |
| String    | NewModel            |                                              |
| Boolean   | NewUpdateAvailable  |                                              |
| String    | NewUpdateSuccessful | unknown, failed or succeeded                 |

## Syntax
```powershell
Get-AvmHomeplugSpecificDeviceEntry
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
    NewMACAddress = "AB:CD:EF:01:02:03"
}

Get-AvmHomeplugSpecificDeviceEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewMACAddress = "AB:CD:EF:01:02:03"
}

Get-AvmHomeplugSpecificDeviceEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewMACAddress = "AB:CD:EF:01:02:03"
}

Get-AvmHomeplugSpecificDeviceEntry @splatParameters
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
    NewMACAddress = "AB:CD:EF:01:02:03"
}

Get-AvmHomeplugSpecificDeviceEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewMACAddress = "AB:CD:EF:01:02:03"
}

Get-AvmHomeplugSpecificDeviceEntry @splatParameters
```