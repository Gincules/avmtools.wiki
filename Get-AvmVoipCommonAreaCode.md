# Get-AvmVoipCommonAreaCode
## Synopsis
Action: GetVoIPCommonAreaCode  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns the common area code. AVM marks the action `GetVoIPCommonAreaCode` as deprecated in favour of `X_AVM-DE_GetVoIPCommonAreaCode`, which is not yet implemented in avmtools.  
<br />

**Input:**  
| Data type                                    | Variable   | Example or Description       |
|----------------------------------------------|------------|------------------------------|
| System.Management.Automation.SwitchParameter | Deprecated | *(optional, default $false)* |

<br />

**Output:**  
| Data type | Variable        | Example                           |
|-----------|-----------------|-----------------------------------|
| String    | u               | urn:dslforum-org:service:X_VoIP:1 |
| String    | NewVoIPAreaCode |                                   |

## Syntax
```powershell
Get-AvmVoipCommonAreaCode
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-Deprecated <System.Management.Automation.SwitchParameter>]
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
    Deprecated = ""
}

Get-AvmVoipCommonAreaCode @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    Deprecated = ""
}

Get-AvmVoipCommonAreaCode @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    Deprecated = ""
}

Get-AvmVoipCommonAreaCode @splatParameters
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
    Deprecated = ""
}

Get-AvmVoipCommonAreaCode @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    Deprecated = ""
}

Get-AvmVoipCommonAreaCode @splatParameters
```
