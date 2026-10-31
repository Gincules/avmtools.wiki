# Get-AvmDslInterfaceConfigDslInfo
## Synopsis
Action: X_AVM-DE_GetDSLInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: −

## Description
This function returns more DSL information than the GetInfo action.  
<br />

**Output:**  
| Data type | Variable                 | Example                                          |
|-----------|--------------------------|--------------------------------------------------|
| String    | u                        | urn:dslforum-org:service:WANDSLInterfaceConfig:1 |
| Uint      | NewSNRGds                | 1                                                |
| Uint      | NewSNRGus                | 1                                                |
| String    | NewSNRpsds               |                                                  |
| String    | NewSNRpsus               |                                                  |
| Uint      | NewSNRMTds               | 0                                                |
| Uint      | NewSNRMTus               | 0                                                |
| String    | NewLATNds                |                                                  |
| String    | NewLATNus                |                                                  |
| Uint      | NewFECErrors             | 0                                                |
| Uint      | NewCRCErrors             | 0                                                |
| String    | NewLinkStatus            | Up                                               |
| String    | NewModulationType        | ADSL                                             |
| String    | NewCurrentProfile        |                                                  |
| Int       | NewUpstreamCurrRate      | 0                                                |
| Uint      | NewDownstreamCurrRate    | 0                                                |
| Uint      | NewUpstreamMaxRate       | 0                                                |
| Uint      | NewDownstreamMaxRate     | 0                                                |
| Uint      | NewUpstreamNoiseMargin   | 0                                                |
| Uint      | NewDownstreamNoiseMargin | 0                                                |
| Uint      | NewUpstreamAttenuation   | 0                                                |
| Uint      | NewDownstreamAttenuation | 0                                                |
| String    | NewATURVendor            |                                                  |
| String    | NewATURCountry           |                                                  |
| Ushort    | NewUpstreamPower         | 0                                                |
| Ushort    | NewDownstreamPower       | 0                                                |

## Syntax
```powershell
Get-AvmDslInterfaceConfigDslInfo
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

Get-AvmDslInterfaceConfigDslInfo @splatParameters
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

Get-AvmDslInterfaceConfigDslInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmDslInterfaceConfigDslInfo @splatParameters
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

Get-AvmDslInterfaceConfigDslInfo @splatParameters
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

Get-AvmDslInterfaceConfigDslInfo @splatParameters
```
