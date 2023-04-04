# Get-AvmHostFilterTicketIdStatus
## Synopsis
Action: GetTicketIDStatus  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: 🚫  
Required rights: 🔧 / ⚙️

## Description
This function returns the state of the TicketID.  
<br />

**Input:**  
| Data type | Variable    | Example or Description |
|-----------|-------------|------------------------|
| String    | NewTicketID | 123456                 |

<br />

**Output:**  
| Data type | Variable          | Example                                        |
|-----------|-------------------|------------------------------------------------|
| String    | u                 | urn:dslforum-org:service:X_AVM-DE_HostFilter:1 |
| String    | NewTicketIDStatus | unmarked, marked or invalid                    |

## Syntax
```powershell
Get-AvmHostFilterTicketIdStatus
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewTicketID <String>]
```
## Examples
### Example 1
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewTicketID = "123456"
}

Get-AvmHostFilterTicketIdStatus @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewTicketID = "123456"
}

Get-AvmHostFilterTicketIdStatus @splatParameters
```

### Example 2
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewTicketID = "123456"
}

Get-AvmHostFilterTicketIdStatus @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewTicketID = "123456"
}

Get-AvmHostFilterTicketIdStatus @splatParameters
```