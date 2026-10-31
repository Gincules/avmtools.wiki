# Update-AvmUserInterfaceManually
## Synopsis
Action: X_AVM-DE_DoManualUpdate  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function triggers manual update.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable          | Example or Description      |
|-----------|-------------------|-----------------------------|
| String    | NewDownloadURL    | https://example.com         |
| Byte      | NewAllowDowngrade | `1 = enabled, 0 = disabled` |

<br />

**Output:**  
| Data type | Variable | Example                                  |
|-----------|----------|------------------------------------------|
| String    | u        | urn:dslforum-org:service:UserInterface:1 |

## Syntax
```powershell
Update-AvmUserInterfaceManually
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewDownloadURL <String>]
    [-NewAllowDowngrade <Byte>]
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
    NewDownloadURL = "https://example.com"
    NewAllowDowngrade = 1
}

Update-AvmUserInterfaceManually @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewDownloadURL = "https://example.com"
    NewAllowDowngrade = 1
}

Update-AvmUserInterfaceManually @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewDownloadURL = "https://example.com"
    NewAllowDowngrade = 1
}

Update-AvmUserInterfaceManually @splatParameters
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
    NewDownloadURL = "https://example.com"
    NewAllowDowngrade = 1
}

Update-AvmUserInterfaceManually @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewDownloadURL = "https://example.com"
    NewAllowDowngrade = 1
}

Update-AvmUserInterfaceManually @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewDownloadURL = "https://example.com"
    NewAllowDowngrade = 1
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Update-AvmUserInterfaceManually @splatParameters -Token $Auth.NewToken
```
