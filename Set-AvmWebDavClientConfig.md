# Set-AvmWebDavClientConfig
## Synopsis
Action: SetConfig  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets WebDAV client configuration.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable          | Example or Description                            |
|--------------|-------------------|---------------------------------------------------|
| Boolean      | NewEnable         | 0                                                 |
| String       | NewHostURL        | `https://sd2dav.1und1.de`                         |
| String       | NewUsername       | Username                                          |
| SecureString | NewPassword       | Password for WebDAV as PowerShell SecureString    |
| String       | NewMountpointName | Online_storage                                    |

<br />

**Output:**  
| Data type | Variable      | Example                                          |
|-----------|---------------|--------------------------------------------------|
| String    | u             | urn:dslforum-org:service:X_AVM-DE_WebDAVClient:1 |

## Syntax
```powershell
Set-AvmWebDavClientConfig
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewEnable <Boolean>]
    [-NewHostURL <String>]
    [-NewUsername <String>]
    [-NewPassword <SecureString>]
    [-NewMountpointName <String>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewEnable = $true
    NewHostURL = "https://sd2dav.1und1.de"
    NewUsername = "Username"
    NewPassword = $NewPassword
    NewMountpointName = "Online_storage"
}

Set-AvmWebDavClientConfig @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewEnable = $true
    NewHostURL = "https://sd2dav.1und1.de"
    NewUsername = "Username"
    NewPassword = $NewPassword
    NewMountpointName = "Online_storage"
}

Set-AvmWebDavClientConfig @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Set-AvmWebDavClientConfig @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewEnable = $true
    NewHostURL = "https://sd2dav.1und1.de"
    NewUsername = "Username"
    NewPassword = $NewPassword
    NewMountpointName = "Online_storage"
}

Set-AvmWebDavClientConfig @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewEnable = $true
    NewHostURL = "https://sd2dav.1und1.de"
    NewUsername = "Username"
    NewPassword = $NewPassword
    NewMountpointName = "Online_storage"
}

Set-AvmWebDavClientConfig @splatParameters
```