# Get-AvmVoipClientDeprecated
## Synopsis
Action: X_AVM-DE_GetClient  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
> 🚫 **Deprecated.** AVM has marked the action `X_AVM-DE_GetClient` as obsolete or removed it from FRITZ!OS (the box may answer with HTTP 401). Use [[Get-AvmVoipClient2]] or [[Get-AvmVoipClient3]] instead. The old name `Get-AvmVoipClient` is kept as an alias and prints a warning when used.

This function returns a SIP client account.  
<br />

**Input:**  
| Data type | Variable       | Example or Description |
|-----------|----------------|------------------------|
| String    | NewClientIndex | `0-based index`        |

<br />

**Output:**  
| Data type | Variable                        | Example                           |
|-----------|---------------------------------|-----------------------------------|
| String    | u                               | urn:dslforum-org:service:X_VoIP:1 |
| String    | NewX_AVM-DE_ClientUsername      |                                   |
| String    | NewX_AVM-DE_ClientRegistrar     |                                   |
| Ushort    | NewX_AVM-DE_ClientRegistrarPort | 0                                 |
| String    | NewX_AVM-DE_PhoneName           |                                   |
| String    | NewX_AVM-DE_OutGoingNumber      |                                   |

## Syntax
```powershell
Get-AvmVoipClientDeprecated
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewClientIndex <String>]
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
    NewClientIndex = "0"
}

Get-AvmVoipClientDeprecated @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewClientIndex = "0"
}

Get-AvmVoipClientDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewClientIndex = "0"
}

Get-AvmVoipClientDeprecated @splatParameters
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
    NewClientIndex = "0"
}

Get-AvmVoipClientDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewClientIndex = "0"
}

Get-AvmVoipClientDeprecated @splatParameters
```
