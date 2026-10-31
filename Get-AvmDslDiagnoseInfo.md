# Get-AvmDslDiagnoseInfo
## Synopsis
Action: X_AVM-DE_GetDSLDiagnoseInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: −

## Description
This function returns the state of a DSLDiagnose which is automatically started in IGD, when the DSLSync parameter is set to 0 for at least 300 s at DSLSignalLossTime. When DSLDiagnoseState is "DONE_CABLE_NOK" the CableNokDistance parameter shows the cable breakage location in meters. The DSLActive parameter is set to 1 when the CPE device is willing to initiate a sync DSL state.  
<br />

**Output:**  
| Data type | Variable                        | Example                                          |
|-----------|---------------------------------|--------------------------------------------------|
| String    | u                               | urn:dslforum-org:service:WANDSLInterfaceConfig:1 |
| String    | NewX_AVM-DE_DSLDiagnoseState    |                                                  |
| Int       | NewX_AVM-DE_CableNokDistance    | 0                                                |
| Uint      | NewX_AVM-DE_DSLLastDiagnoseTime | 0                                                |
| Uint      | NewX_AVM-DE_DSLSignalLossTime   | 0                                                |
| Boolean   | NewX_AVM-DE_DSLActive           | 0                                                |
| Boolean   | NewX_AVM-DE_DSLSync             | 0                                                |

## Syntax
```powershell
Get-AvmDslDiagnoseInfo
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

Get-AvmDslDiagnoseInfo @splatParameters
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

Get-AvmDslDiagnoseInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmDslDiagnoseInfo @splatParameters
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

Get-AvmDslDiagnoseInfo @splatParameters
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

Get-AvmDslDiagnoseInfo @splatParameters
```
