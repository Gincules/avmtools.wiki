# Update-AvmHostFilterTickets
## Synopsis
Action: DiscardAllTickets  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: 🚫  
Required rights: 🔧 / ⚙️

## Description
This function resets the list of **unmarked** tickets.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Output:**  
| Data type | Variable      | Example                                        |
|-----------|---------------|------------------------------------------------|
| String    | u             | urn:dslforum-org:service:X_AVM-DE_HostFilter:1 |

## Syntax
```powershell
Update-AvmHostFilterTickets
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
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
}

Update-AvmHostFilterTickets @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Update-AvmHostFilterTickets @splatParameters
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
}

Update-AvmHostFilterTickets @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
}

Update-AvmHostFilterTickets @splatParameters
```