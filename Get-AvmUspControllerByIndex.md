# Get-AvmUspControllerByIndex
## Synopsis
Action: GetUSPControllerByIndex  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns all attributes of a USP controller by index.  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| Ushort    | NewIndex | `0-based index`        |

<br />

**Output:**  
| Data type | Variable                 | Example                                           |
|-----------|--------------------------|---------------------------------------------------|
| String    | u                        | urn:dslforum-org:service:X_AVM-DE_USPController:1 |
| Boolean   | NewEnable                | 0                                                 |
| String    | NewEndpointID            |                                                   |
| String    | NewMTP                   | websocket                                         |
| String    | NewHostname              |                                                   |
| String    | NewPath                  |                                                   |
| String    | NewPort                  |                                                   |
| String    | NewUseTLS                |                                                   |
| String    | NewMQTTControllerTopic   |                                                   |
| String    | NewMQTTResponseTopic     |                                                   |
| String    | NewMQTTClientID          |                                                   |
| Boolean   | NewAccessRightSmarthome  | 0                                                 |
| Boolean   | NewAccessRightMesh       | 0                                                 |
| Boolean   | NewAccessRightInternet   | 0                                                 |
| Boolean   | NewAccessRightSystem     | 0                                                 |
| Boolean   | NewAccessRightController | 0                                                 |
| Boolean   | NewAccessRightWiFi       | 0                                                 |
| Boolean   | NewAccessRightVoIP       | 0                                                 |
| String    | NewUsername              |                                                   |

## Syntax
```powershell
Get-AvmUspControllerByIndex
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIndex <Ushort>]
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
    NewIndex = 0
}

Get-AvmUspControllerByIndex @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIndex = 0
}

Get-AvmUspControllerByIndex @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIndex = 0
}

Get-AvmUspControllerByIndex @splatParameters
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
    NewIndex = 0
}

Get-AvmUspControllerByIndex @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIndex = 0
}

Get-AvmUspControllerByIndex @splatParameters
```
