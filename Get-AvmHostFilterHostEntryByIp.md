# Get-AvmHostFilterHostEntryByIp
## Synopsis
Action: GetHostEntryByIP  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns the information about filter profile and time use for the device with the IP.  
<br />

**Input:**  
| Data type | Variable       | Example or Description |
|-----------|----------------|------------------------|
| String    | NewIPv4Address | 192.168.178.2          |

<br />

**Output:**  
| Data type | Variable            | Example                                        |
|-----------|---------------------|------------------------------------------------|
| String    | u                   | urn:dslforum-org:service:X_AVM-DE_HostFilter:1 |
| String    | NewHostName         |                                                |
| String    | NewFilterProfileID  |                                                |
| Uint      | NewTimeUsed         | 0                                              |
| Uint      | NewTimeMax          | 0                                              |
| Uint      | NewTicketsInAdvance | 0                                              |
| Uint      | NewTicketValid      | 0                                              |
| Boolean   | NewIsTimeShared     | 1                                              |
| String    | NewWANAccess        | error                                          |

## Syntax
```powershell
Get-AvmHostFilterHostEntryByIp
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIPv4Address <String>]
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
    NewIPv4Address = "192.168.178.2"
}

Get-AvmHostFilterHostEntryByIp @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIPv4Address = "192.168.178.2"
}

Get-AvmHostFilterHostEntryByIp @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIPv4Address = "192.168.178.2"
}

Get-AvmHostFilterHostEntryByIp @splatParameters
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
    NewIPv4Address = "192.168.178.2"
}

Get-AvmHostFilterHostEntryByIp @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIPv4Address = "192.168.178.2"
}

Get-AvmHostFilterHostEntryByIp @splatParameters
```
