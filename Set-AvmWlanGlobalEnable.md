# Set-AvmWlanGlobalEnable
## Synopsis
Action: X_AVM-DE_SetWLANGlobalEnable  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: ⚙️

## Description
This function enables or disables devices WiFi. WLAN as if pushing the WLAN-button on the CPE device.  
<br />

**Input:**  
| Data type | Variable            | Example or Description |
|-----------|---------------------|------------------------|
| Boolean   | NewWLANGlobalEnable | 1                      |

<br />

**Output:**  
| Data type | Variable      | Example                                      |
|-----------|---------------|----------------------------------------------|
| String    | u             | urn:dslforum-org:service:WLANConfiguration:1 |

## Syntax
```powershell
Set-AvmWlanGlobalEnable
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewWLANGlobalEnable <Boolean>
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
    NewWLANGlobalEnable = 1
}

Set-AvmWlanGlobalEnable @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewWLANGlobalEnable = 1
}

Set-AvmWlanGlobalEnable @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewWLANGlobalEnable = 1
}

Set-AvmWlanGlobalEnable @splatParameters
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
    NewWLANGlobalEnable = 1
}

Set-AvmWlanGlobalEnable @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewWLANGlobalEnable = 1
}

Set-AvmWlanGlobalEnable @splatParameters
```