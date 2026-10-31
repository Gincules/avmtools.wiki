# Get-AvmPppGenericPortMappingEntry
## Synopsis
Action: GetGenericPortMappingEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns generic port mapping entry.  
<br />

**Input:**  
| Data type | Variable            | Example or Description |
|-----------|---------------------|------------------------|
| String    | NewPortMappingIndex | `0-based index`        |

<br />

**Output:**  
| Data type | Variable                  | Example                                     |
|-----------|---------------------------|---------------------------------------------|
| String    | u                         | urn:dslforum-org:service:WANPPPConnection:1 |
| String    | NewRemoteHost             |                                             |
| Ushort    | NewExternalPort           | 0                                           |
| String    | NewProtocol               | TCP                                         |
| Ushort    | NewInternalPort           | 0                                           |
| String    | NewInternalClient         |                                             |
| Boolean   | NewEnabled                | 0                                           |
| String    | NewPortMappingDescription |                                             |
| Uint      | NewLeaseDuration          | 0                                           |

## Syntax
```powershell
Get-AvmPppGenericPortMappingEntry
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewPortMappingIndex <String>]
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
    NewPortMappingIndex = "0"
}

Get-AvmPppGenericPortMappingEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPortMappingIndex = "0"
}

Get-AvmPppGenericPortMappingEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewPortMappingIndex = "0"
}

Get-AvmPppGenericPortMappingEntry @splatParameters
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
    NewPortMappingIndex = "0"
}

Get-AvmPppGenericPortMappingEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewPortMappingIndex = "0"
}

Get-AvmPppGenericPortMappingEntry @splatParameters
```
