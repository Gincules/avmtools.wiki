# Add-AvmVoipAccount
## Synopsis
Action: X_AVM-DE_AddVoIPAccount  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function adds vo IP IP account.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable             | Example or Description              |
|--------------|----------------------|-------------------------------------|
| Ushort       | NewVoIPAccountIndex  | `0-based index`                     |
| String       | NewVoIPRegistrar     | Example                             |
| String       | NewVoIPNumber        | +4930123456                         |
| String       | NewVoIPUsername      | apiuser                             |
| SecureString | NewVoIPPassword      | `SecureString, see [[Credentials]]` |
| String       | NewVoIPOutboundProxy | Example                             |
| String       | NewVoIPSTUNServer    | Example                             |

<br />

**Output:**  
| Data type | Variable | Example                           |
|-----------|----------|-----------------------------------|
| String    | u        | urn:dslforum-org:service:X_VoIP:1 |

## Syntax
```powershell
Add-AvmVoipAccount
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewVoIPAccountIndex <Ushort>]
    [-NewVoIPRegistrar <String>]
    [-NewVoIPNumber <String>]
    [-NewVoIPUsername <String>]
    [-NewVoIPPassword <SecureString>]
    [-NewVoIPOutboundProxy <String>]
    [-NewVoIPSTUNServer <String>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewVoIPPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewVoIPAccountIndex = 0
    NewVoIPRegistrar = "Example"
    NewVoIPNumber = "+4930123456"
    NewVoIPUsername = "apiuser"
    NewVoIPPassword = $NewVoIPPassword
    NewVoIPOutboundProxy = "Example"
    NewVoIPSTUNServer = "Example"
}

Add-AvmVoipAccount @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewVoIPPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewVoIPAccountIndex = 0
    NewVoIPRegistrar = "Example"
    NewVoIPNumber = "+4930123456"
    NewVoIPUsername = "apiuser"
    NewVoIPPassword = $NewVoIPPassword
    NewVoIPOutboundProxy = "Example"
    NewVoIPSTUNServer = "Example"
}

Add-AvmVoipAccount @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewVoIPPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewVoIPAccountIndex = 0
    NewVoIPRegistrar = "Example"
    NewVoIPNumber = "+4930123456"
    NewVoIPUsername = "apiuser"
    NewVoIPPassword = $NewVoIPPassword
    NewVoIPOutboundProxy = "Example"
    NewVoIPSTUNServer = "Example"
}

Add-AvmVoipAccount @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewVoIPPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewVoIPAccountIndex = 0
    NewVoIPRegistrar = "Example"
    NewVoIPNumber = "+4930123456"
    NewVoIPUsername = "apiuser"
    NewVoIPPassword = $NewVoIPPassword
    NewVoIPOutboundProxy = "Example"
    NewVoIPSTUNServer = "Example"
}

Add-AvmVoipAccount @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewVoIPPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewVoIPAccountIndex = 0
    NewVoIPRegistrar = "Example"
    NewVoIPNumber = "+4930123456"
    NewVoIPUsername = "apiuser"
    NewVoIPPassword = $NewVoIPPassword
    NewVoIPOutboundProxy = "Example"
    NewVoIPSTUNServer = "Example"
}

Add-AvmVoipAccount @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewVoIPPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewVoIPAccountIndex = 0
    NewVoIPRegistrar = "Example"
    NewVoIPNumber = "+4930123456"
    NewVoIPUsername = "apiuser"
    NewVoIPPassword = $NewVoIPPassword
    NewVoIPOutboundProxy = "Example"
    NewVoIPSTUNServer = "Example"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Add-AvmVoipAccount @splatParameters -Token $Auth.NewToken
```
