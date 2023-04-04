# Get-AvmMgmtSrvrInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns management server informations.  
<br />

**Output:**  
| Data type | Variable                     | Example                                     |
|-----------|------------------------------|---------------------------------------------|
| String    | u                            | urn:dslforum-org:service:ManagementServer:1 |
| String    | NewURL                       |                                             |
| String    | NewUsername                  | `00040E-123A4B567C89`                       |
| Boolean   | NewPeriodicInformEnable      | 0                                           |
| Uint      | NewPeriodicInformInterval    | 0                                           |
| DateTime  | NewPeriodicInformTime        | 1970-01-01T00:00:00                         |
| String    | NewParameterKey              |                                             |
| String    | NewParameterHash             |                                             |
| String    | NewConnectionRequestURL      |                                             |
| String    | NewConnectionRequestUsername |                                             |
| Boolean   | NewUpgradesManaged           | 0                                           |

## Syntax
```powershell
Get-AvmMgmtSrvrInfo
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

Get-AvmMgmtSrvrInfo @splatParameters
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

Get-AvmMgmtSrvrInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmMgmtSrvrInfo @splatParameters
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

Get-AvmMgmtSrvrInfo @splatParameters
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

Get-AvmMgmtSrvrInfo @splatParameters
```