# Get-AvmUspControllerInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️ / 🖴 / 🏠

## Description
This function returns information about variables for the USPController actions.  
<br />

**Output:**  
| Data type | Variable                       | Example                                           |
|-----------|--------------------------------|---------------------------------------------------|
| String    | u                              | urn:dslforum-org:service:X_AVM-DE_USPController:1 |
| Ushort    | NewMinCharsEndpointID          | 0                                                 |
| Ushort    | NewMaxCharsEndpointID          | 64                                                |
| String    | NewAllowedCharsEndpointID      | 0123456789ABCDEFGHIJKL                            |
| Ushort    | NewMinCharsHostname            | 0                                                 |
| Ushort    | NewMaxCharsHostname            | 256                                               |
| Ushort    | NewMinCharsPath                | 0                                                 |
| Ushort    | NewMaxCharsPath                | 1024                                              |
| Ushort    | NewMinCharsMQTTControllerTopic | 0                                                 |
| Ushort    | NewMaxCharsMQTTControllerTopic | 1024                                              |
| Ushort    | NewMinCharsMQTTResponseTopic   | 0                                                 |
| Ushort    | NewMaxCharsMQTTResponseTopic   | 1024                                              |
| Ushort    | NewMinCharsUsername            | 0                                                 |
| Ushort    | NewMaxCharsUsername            | 255                                               |
| Ushort    | NewMinCharsPassword            | 0                                                 |
| Ushort    | NewMaxCharsPassword            | 256                                               |
| Boolean   | NewUSPMyFRITZEnabled           | 0                                                 |

## Syntax
```powershell
Get-AvmUspControllerInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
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
}

Get-AvmUspControllerInfo @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
}

Get-AvmUspControllerInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmUspControllerInfo @splatParameters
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
}

Get-AvmUspControllerInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
}

Get-AvmUspControllerInfo @splatParameters
```
