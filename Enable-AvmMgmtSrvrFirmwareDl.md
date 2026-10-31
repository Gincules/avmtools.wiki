# Enable-AvmMgmtSrvrFirmwareDl
## Synopsis
Action: X_AVM-DE_SetTR069FirmwareDownloadEnabled  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function enables or disables the management server firmware download.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable                        | Example or Description |
|-----------|---------------------------------|------------------------|
| Boolean   | NewTR069FirmwareDownloadEnabled | 1                      |

<br />

**Output:**  
| Data type | Variable      | Example                                     |
|-----------|---------------|---------------------------------------------|
| String    | u             | urn:dslforum-org:service:ManagementServer:1 |

## Syntax
```powershell
Enable-AvmMgmtSrvrFirmwareDl
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewTR069FirmwareDownloadEnabled <Boolean>]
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
    NewTR069FirmwareDownloadEnabled = 1
}

Enable-AvmMgmtSrvrFirmwareDl @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewTR069FirmwareDownloadEnabled = 1
}

Enable-AvmMgmtSrvrFirmwareDl @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewTR069FirmwareDownloadEnabled = 1
}

Enable-AvmMgmtSrvrFirmwareDl @splatParameters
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
    NewTR069FirmwareDownloadEnabled = 1
}

Enable-AvmMgmtSrvrFirmwareDl @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewTR069FirmwareDownloadEnabled = 1
}

Enable-AvmMgmtSrvrFirmwareDl @splatParameters
```