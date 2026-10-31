# Get-AvmDeviceUserAgreement
## Synopsis
Action: X_AVM-DE_GetUserAgreement  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns the current version number of the usage agreement, the status of acceptance or rejection and the path for the usage agreement The usage agreement is delivered as a HTML document by using a GET or POST request. It is possible to get the usage agreement in all languages available on the FRITZ!Box. Therefore add the optional HTTP parameter "lang" to the request and use one of the languages provided in "X_AVM-DE_LanguageList" in the response from UserInterface1:X_AVM-DE_InternationalConfig.  
<br />

**Output:**  
| Data type | Variable                      | Example                                 |
|-----------|-------------------------------|-----------------------------------------|
| String    | u                             | urn:dslforum-org:service:DeviceConfig:1 |
| String    | NewX_AVM-DE_UserAgreed        |                                         |
| String    | NewX_AVM-DE_TermsOfUseVersion |                                         |
| String    | NewX_AVM-DE_TermsOfUsePath    |                                         |

## Syntax
```powershell
Get-AvmDeviceUserAgreement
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

Get-AvmDeviceUserAgreement @splatParameters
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

Get-AvmDeviceUserAgreement @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmDeviceUserAgreement @splatParameters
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

Get-AvmDeviceUserAgreement @splatParameters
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

Get-AvmDeviceUserAgreement @splatParameters
```
