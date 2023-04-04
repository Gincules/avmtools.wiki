# Get-AvmAppConfig
## Synopsis
Action: GetConfig  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️ / 🖴 / 🏠

## Description
This function returns the current access rights of the current TR-064 security context.  
This security context results from the authentication of a box user or an app instance.  
<br />

**Output:**  
| Data type | Variable              | Example                                      |
|-----------|-----------------------|----------------------------------------------|
| String    | u                     | urn:dslforum-org:service:X_AVM-DE_AppSetup:1 |
| RightEnum | NewConfigRight        | RW                                           |
| RightEnum | NewAppRight           | RW                                           |
| RightEnum | NewNasRight           | RW                                           |
| RightEnum | NewPhoneRight         | RW                                           |
| RightEnum | NewDialRight          | RW                                           |
| RightEnum | NewHomeautoRight      | RW                                           |
| Boolean   | NewInternetRights     | 1                                            |
| Boolean   | NewAccessFromInternet | 0                                            |

## Syntax
```powershell
Get-AvmAppConfig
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

Get-AvmAppConfig @splatParameters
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

Get-AvmAppConfig @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmAppConfig @splatParameters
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

Get-AvmAppConfig @splatParameters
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

Get-AvmAppConfig @splatParameters
```