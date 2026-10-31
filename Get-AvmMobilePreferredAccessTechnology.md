# Get-AvmMobilePreferredAccessTechnology
## Synopsis
Action: GetPreferredAccessTechnology  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns the current preferred RAT or "AUTO", if the automatic mode is enabled and all possible preferred RATs as a comma separated string.  
<br />

**Output:**  
| Data type | Variable                             | Example                                                 |
|-----------|--------------------------------------|---------------------------------------------------------|
| String    | u                                    | urn:dslforum-org:service:X_AVM-DE_WANMobileConnection:1 |
| String    | NewPreferredAccessTechnology         | AUTO                                                    |
| String    | NewPossiblePreferredAccessTechnology | AUTO                                                    |

## Syntax
```powershell
Get-AvmMobilePreferredAccessTechnology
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

Get-AvmMobilePreferredAccessTechnology @splatParameters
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

Get-AvmMobilePreferredAccessTechnology @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmMobilePreferredAccessTechnology @splatParameters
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

Get-AvmMobilePreferredAccessTechnology @splatParameters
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

Get-AvmMobilePreferredAccessTechnology @splatParameters
```
