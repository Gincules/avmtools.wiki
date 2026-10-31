# Set-AvmMgmtSrvrConnReqAuth
## Synopsis
Action: SetConnectionRequestAuthentication  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets the management server connection request authentications username and password.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable                     | Example or Description     |
|--------------|------------------------------|----------------------------|
| String       | NewConnectionRequestUsername | `Username`                 |
| SecureString | NewConnectionRequestPassword | `Password as SecureString` |

<br />

**Output:**  
| Data type | Variable      | Example                                     |
|-----------|---------------|---------------------------------------------|
| String    | u             | urn:dslforum-org:service:ManagementServer:1 |

## Syntax
```powershell
Set-AvmMgmtSrvrConnReqAuth
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewConnectionRequestUsername <String>]
    [-NewConnectionRequestPassword <SecureString>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewConnectionRequestPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewConnectionRequestUsername = "myAuthUser"
    NewConnectionRequestPassword = $NewConnectionRequestPassword
}

Set-AvmMgmtSrvrConnReqAuth @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewConnectionRequestPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewConnectionRequestUsername = "myAuthUser"
    NewConnectionRequestPassword = $NewConnectionRequestPassword
}

Set-AvmMgmtSrvrConnReqAuth @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewConnectionRequestPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewConnectionRequestUsername = "myAuthUser"
    NewConnectionRequestPassword = $NewConnectionRequestPassword
}

Set-AvmMgmtSrvrConnReqAuth @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewConnectionRequestPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewConnectionRequestUsername = "myAuthUser"
    NewConnectionRequestPassword = $NewConnectionRequestPassword
}

Set-AvmMgmtSrvrConnReqAuth @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewConnectionRequestPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewConnectionRequestUsername = "myAuthUser"
    NewConnectionRequestPassword = $NewConnectionRequestPassword
}

Set-AvmMgmtSrvrConnReqAuth @splatParameters
```