# Remove-AvmIpPortMapping
## Synopsis
Action: DeletePortMapping  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function deletes a port mapping.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable        | Example or Description |
|-----------|-----------------|------------------------|
| String    | NewRemoteHost   | `0.0.0.0`              |
| Ushort    | NewExternalPort | 21                     |
| String    | NewProtocol     | TCP                    |

<br />

**Output:**  
| Data type | Variable | Example                                    |
|-----------|----------|--------------------------------------------|
| String    | u        | urn:dslforum-org:service:WANIPConnection:1 |

## Syntax
```powershell
Remove-AvmIpPortMapping
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewRemoteHost <String>]
    [-NewExternalPort <Ushort>]
    [-NewProtocol <String>]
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
    NewRemoteHost = "0.0.0.0"
    NewExternalPort = 21
    NewProtocol = "TCP"
}

Remove-AvmIpPortMapping @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "0.0.0.0"
    NewExternalPort = 21
    NewProtocol = "TCP"
}

Remove-AvmIpPortMapping @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "0.0.0.0"
    NewExternalPort = 21
    NewProtocol = "TCP"
}

Remove-AvmIpPortMapping @splatParameters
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
    NewRemoteHost = "0.0.0.0"
    NewExternalPort = 21
    NewProtocol = "TCP"
}

Remove-AvmIpPortMapping @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewRemoteHost = "0.0.0.0"
    NewExternalPort = 21
    NewProtocol = "TCP"
}

Remove-AvmIpPortMapping @splatParameters
```