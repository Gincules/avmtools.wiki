# Get-AvmPppSpecificPortMappingEntry
## Synopsis
Action: GetSpecificPortMappingEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns specific port mapping entry.  
<br />

**Input:**  
| Data type | Variable        | Example or Description |
|-----------|-----------------|------------------------|
| String    | NewRemoteHost   | 192.168.178.2          |
| String    | NewExternalPort | Example                |
| String    | NewProtocol     | `UDP or TCP`           |

<br />

**Output:**  
| Data type | Variable                  | Example                                     |
|-----------|---------------------------|---------------------------------------------|
| String    | u                         | urn:dslforum-org:service:WANPPPConnection:1 |
| Ushort    | NewInternalPort           | 0                                           |
| String    | NewInternalClient         |                                             |
| Boolean   | NewEnabled                | 0                                           |
| String    | NewPortMappingDescription |                                             |
| Uint      | NewLeaseDuration          | 0                                           |

## Syntax
```powershell
Get-AvmPppSpecificPortMappingEntry
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewRemoteHost <String>]
    [-NewExternalPort <String>]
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
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
}

Get-AvmPppSpecificPortMappingEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
}

Get-AvmPppSpecificPortMappingEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
}

Get-AvmPppSpecificPortMappingEntry @splatParameters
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
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
}

Get-AvmPppSpecificPortMappingEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
}

Get-AvmPppSpecificPortMappingEntry @splatParameters
```
