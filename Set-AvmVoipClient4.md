# Set-AvmVoipClient4
## Synopsis
Action: X_AVM-DE_SetClient4  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function creates a SIP client account with incoming numbers and client username or overwrites it when the X_AVM-DE_ClientIndex is already in use. When the action is called with app instance credentials and the parameter NewX_AVM-DE_ClientId is set, an internal link between the created SIP client and app instance is created. Therefore when the app instance is deleted, the SIP client is deleted too.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable           | Example or Description              |
|--------------|--------------------|-------------------------------------|
| String       | NewClientIndex     | `0-based index`                     |
| SecureString | NewClientPassword  | `SecureString, see [[Credentials]]` |
| String       | NewClientUsername  | apiuser                             |
| String       | NewPhoneName       | MyDevice                            |
| String       | NewClientId        | Example                             |
| String       | NewOutGoingNumber  | +4930123456                         |
| String       | NewInComingNumbers | +4930123456                         |

<br />

**Output:**  
| Data type | Variable                   | Example                           |
|-----------|----------------------------|-----------------------------------|
| String    | u                          | urn:dslforum-org:service:X_VoIP:1 |
| String    | NewX_AVM-DE_InternalNumber |                                   |

## Syntax
```powershell
Set-AvmVoipClient4
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewClientIndex <String>]
    [-NewClientPassword <SecureString>]
    [-NewClientUsername <String>]
    [-NewPhoneName <String>]
    [-NewClientId <String>]
    [-NewOutGoingNumber <String>]
    [-NewInComingNumbers <String>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewClientPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewClientIndex = "0"
    NewClientPassword = $NewClientPassword
    NewClientUsername = "apiuser"
    NewPhoneName = "MyDevice"
    NewClientId = "Example"
    NewOutGoingNumber = "+4930123456"
    NewInComingNumbers = "+4930123456"
}

Set-AvmVoipClient4 @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewClientPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewClientIndex = "0"
    NewClientPassword = $NewClientPassword
    NewClientUsername = "apiuser"
    NewPhoneName = "MyDevice"
    NewClientId = "Example"
    NewOutGoingNumber = "+4930123456"
    NewInComingNumbers = "+4930123456"
}

Set-AvmVoipClient4 @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewClientPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewClientIndex = "0"
    NewClientPassword = $NewClientPassword
    NewClientUsername = "apiuser"
    NewPhoneName = "MyDevice"
    NewClientId = "Example"
    NewOutGoingNumber = "+4930123456"
    NewInComingNumbers = "+4930123456"
}

Set-AvmVoipClient4 @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewClientPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewClientIndex = "0"
    NewClientPassword = $NewClientPassword
    NewClientUsername = "apiuser"
    NewPhoneName = "MyDevice"
    NewClientId = "Example"
    NewOutGoingNumber = "+4930123456"
    NewInComingNumbers = "+4930123456"
}

Set-AvmVoipClient4 @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewClientPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewClientIndex = "0"
    NewClientPassword = $NewClientPassword
    NewClientUsername = "apiuser"
    NewPhoneName = "MyDevice"
    NewClientId = "Example"
    NewOutGoingNumber = "+4930123456"
    NewInComingNumbers = "+4930123456"
}

Set-AvmVoipClient4 @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewClientPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewClientIndex = "0"
    NewClientPassword = $NewClientPassword
    NewClientUsername = "apiuser"
    NewPhoneName = "MyDevice"
    NewClientId = "Example"
    NewOutGoingNumber = "+4930123456"
    NewInComingNumbers = "+4930123456"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Set-AvmVoipClient4 @splatParameters -Token $Auth.NewToken
```
