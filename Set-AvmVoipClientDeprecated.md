# Set-AvmVoipClientDeprecated
## Synopsis
Action: X_AVM-DE_SetClient  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
> 🚫 **Deprecated.** AVM has marked the action `X_AVM-DE_SetClient` as obsolete or removed it from FRITZ!OS (the box may answer with HTTP 401). Use [[Set-AvmVoipClient2]], [[Set-AvmVoipClient3]] or [[Set-AvmVoipClient4]] instead. The old name `Set-AvmVoipClient` is kept as an alias and prints a warning when used.

This function configures a SIP client account.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable          | Example or Description              |
|--------------|-------------------|-------------------------------------|
| String       | NewClientIndex    | `0-based index`                     |
| SecureString | NewClientPassword | `SecureString, see [[Credentials]]` |
| String       | NewPhoneName      | MyDevice                            |
| String       | NewOutGoingNumber | +4930123456                         |

<br />

**Output:**  
| Data type | Variable | Example                           |
|-----------|----------|-----------------------------------|
| String    | u        | urn:dslforum-org:service:X_VoIP:1 |

## Syntax
```powershell
Set-AvmVoipClientDeprecated
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewClientIndex <String>]
    [-NewClientPassword <SecureString>]
    [-NewPhoneName <String>]
    [-NewOutGoingNumber <String>]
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
    NewPhoneName = "MyDevice"
    NewOutGoingNumber = "+4930123456"
}

Set-AvmVoipClientDeprecated @splatParameters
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
    NewPhoneName = "MyDevice"
    NewOutGoingNumber = "+4930123456"
}

Set-AvmVoipClientDeprecated @splatParameters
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
    NewPhoneName = "MyDevice"
    NewOutGoingNumber = "+4930123456"
}

Set-AvmVoipClientDeprecated @splatParameters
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
    NewPhoneName = "MyDevice"
    NewOutGoingNumber = "+4930123456"
}

Set-AvmVoipClientDeprecated @splatParameters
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
    NewPhoneName = "MyDevice"
    NewOutGoingNumber = "+4930123456"
}

Set-AvmVoipClientDeprecated @splatParameters
```
