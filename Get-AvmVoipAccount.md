# Get-AvmVoipAccount
## Synopsis
Action: X_AVM-DE_GetVoIPAccount  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function returns vo IP IP account.  
<br />

**Input:**  
| Data type | Variable            | Example or Description |
|-----------|---------------------|------------------------|
| String    | NewVoIPAccountIndex | `0-based index`        |

<br />

**Output:**  
| Data type | Variable             | Example                           |
|-----------|----------------------|-----------------------------------|
| String    | u                    | urn:dslforum-org:service:X_VoIP:1 |
| String    | NewVoIPRegistrar     |                                   |
| String    | NewVoIPNumber        |                                   |
| String    | NewVoIPUsername      |                                   |
| String    | NewVoIPPassword      |                                   |
| String    | NewVoIPOutboundProxy |                                   |
| String    | NewVoIPSTUNServer    |                                   |

## Syntax
```powershell
Get-AvmVoipAccount
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewVoIPAccountIndex <String>]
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
    NewVoIPAccountIndex = "0"
}

Get-AvmVoipAccount @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewVoIPAccountIndex = "0"
}

Get-AvmVoipAccount @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewVoIPAccountIndex = "0"
}

Get-AvmVoipAccount @splatParameters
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
    NewVoIPAccountIndex = "0"
}

Get-AvmVoipAccount @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewVoIPAccountIndex = "0"
}

Get-AvmVoipAccount @splatParameters
```
