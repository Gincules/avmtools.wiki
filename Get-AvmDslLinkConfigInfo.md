# Get-AvmDslLinkConfigInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns information.  
<br />

**Output:**  
| Data type | Variable                  | Example                                     |
|-----------|---------------------------|---------------------------------------------|
| String    | u                         | urn:dslforum-org:service:WANDSLLinkConfig:1 |
| Boolean   | NewEnable                 | 0                                           |
| String    | NewLinkStatus             | Up                                          |
| String    | NewLinkType               | EoA                                         |
| String    | NewDestinationAddress     |                                             |
| String    | NewATMEncapsulation       | LLC                                         |
| Boolean   | NewAutoConfig             | 0                                           |
| String    | NewATMQoS                 |                                             |
| Uint      | NewATMPeakCellRate        | 0                                           |
| Uint      | NewATMSustainableCellRate | 0                                           |

## Syntax
```powershell
Get-AvmDslLinkConfigInfo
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

Get-AvmDslLinkConfigInfo @splatParameters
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

Get-AvmDslLinkConfigInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmDslLinkConfigInfo @splatParameters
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

Get-AvmDslLinkConfigInfo @splatParameters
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

Get-AvmDslLinkConfigInfo @splatParameters
```
