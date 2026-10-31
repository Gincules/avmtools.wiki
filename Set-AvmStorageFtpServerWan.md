# Set-AvmStorageFtpServerWan
## Synopsis
Action: SetFTPServerWAN  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function enables or disables WAN FTP server.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable         | Example or Description |
|-----------|------------------|------------------------|
| Boolean   | NewFTPWANEnable  |                        |
| Boolean   | NewFTPWANSSLOnly |                        |

<br />

**Output:**  
| Data type | Variable      | Example                                      |
|-----------|---------------|----------------------------------------------|
| String    | u             | urn:dslforum-org:service:X_AVM-DE_Storage:1 |

## Syntax
```powershell
Set-AvmStorageFtpServerWan
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewFTPWANEnable <Boolean>]
    [-NewFTPWANSSLOnly <Boolean>]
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
    NewFTPWANEnable = 0
    NewFTPWANSSLOnly = 0
}

Set-AvmStorageFtpServerWan @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewFTPWANEnable = 0
    NewFTPWANSSLOnly = 0
}

Set-AvmStorageFtpServerWan @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewFTPWANEnable = 0
    NewFTPWANSSLOnly = 0
}

Set-AvmStorageFtpServerWan @splatParameters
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
    NewFTPWANEnable = 0
    NewFTPWANSSLOnly = 0
}

Set-AvmStorageFtpServerWan @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewFTPWANEnable = 0
    NewFTPWANSSLOnly = 0
}

Set-AvmStorageFtpServerWan @splatParameters
```