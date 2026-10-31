# Get-AvmVoipClientByClientId
## Synopsis
Action: X_AVM-DE_GetClientByClientId  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
> ℹ️ Renamed in avmtools 4.0.0. The old name `Get-AvmVoipClientByIp` is kept as an alias.

This function returns SIP Client account with incoming numbers and allow registration from outside flag. The input parameter ClientId has to be at least 1 character long and a substring of the actual ClientId (case sensitive). The response contains the information about the client, whose ClientId string contains the input parameter. Even when it is a substring. E.g. the string "le" returns "apple" from the following ClientId List: [0] : "melon" ; [1] "apple" ; [2] "lemon". Required right: App or Phone.  
<br />

**Input:**  
| Data type | Variable    | Example or Description |
|-----------|-------------|------------------------|
| String    | NewClientId | Example                |

<br />

**Output:**  
| Data type | Variable                            | Example                           |
|-----------|-------------------------------------|-----------------------------------|
| String    | u                                   | urn:dslforum-org:service:X_VoIP:1 |
| String    | NewX_AVM-DE_ClientId                |                                   |
| Ushort    | NewX_AVM-DE_ClientIndex             | 0                                 |
| String    | NewX_AVM-DE_ClientUsername          |                                   |
| String    | NewX_AVM-DE_ClientRegistrar         |                                   |
| Ushort    | NewX_AVM-DE_ClientRegistrarPort     | 0                                 |
| String    | NewX_AVM-DE_PhoneName               |                                   |
| String    | NewX_AVM-DE_OutGoingNumber          |                                   |
| String    | NewX_AVM-DE_InComingNumbers         |                                   |
| Boolean   | NewX_AVM-DE_ExternalRegistration    | 0                                 |
| String    | NewX_AVM-DE_InternalNumber          |                                   |
| Boolean   | NewX_AVM-DE_DelayedCallNotification | 0                                 |

## Syntax
```powershell
Get-AvmVoipClientByClientId
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewClientId <String>]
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
    NewClientId = "Example"
}

Get-AvmVoipClientByClientId @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewClientId = "Example"
}

Get-AvmVoipClientByClientId @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewClientId = "Example"
}

Get-AvmVoipClientByClientId @splatParameters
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
    NewClientId = "Example"
}

Get-AvmVoipClientByClientId @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewClientId = "Example"
}

Get-AvmVoipClientByClientId @splatParameters
```
