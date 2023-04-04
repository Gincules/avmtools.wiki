# Get-AvmUserInterfaceInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: −

## Description
This function returns UI generic information.  
<br />

**Output:**  
| Data type | Variable                  | Example                                  |
|-----------|---------------------------|------------------------------------------|
| String    | u                         | urn:dslforum-org:service:UserInterface:1 |
| Boolean   | NewUpgradeAvailable       | 0                                        |
| Boolean   | NewPasswordRequired       | 0                                        |
| Boolean   | NewPasswordUserSelectable | 1                                        |
| DateTime  | NewWarrantyDate           | `0001-01-01T00:00:00`                    |
| String    | NewX_AVM-DE_Version       |                                          |
| String    | NewX_AVM-DE_DownloadURL   |                                          |
| String    | NewX_AVM-DE_InfoURL       |                                          |
| String    | NewX_AVM-DE_UpdateState   | Stopped                                  |
| String    | NewX_AVM-DE_LaborVersion  |                                          |

## Syntax
```powershell
Get-AvmUserInterfaceInfo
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

Get-AvmUserInterfaceInfo @splatParameters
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

Get-AvmUserInterfaceInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmUserInterfaceInfo @splatParameters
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

Get-AvmUserInterfaceInfo @splatParameters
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

Get-AvmUserInterfaceInfo @splatParameters
```