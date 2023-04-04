# Get-AvmHostGenericHostEntry
## Synopsis
Action: GetGenericHostEntry  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: ⚠️  
Remote access: ✅  
Required rights: −

## Description
This function returns a generic host entry by MAC address.  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| UShort    | NewIndex | 0                      |

<br />

**Output:**  
| Data type | Variable              | Example                          |
|-----------|-----------------------|----------------------------------|
| String    | u                     | urn:dslforum-org:service:Hosts:1 |
| String    | NewIPAddress          | 192.168.178.123                  |
| String    | NewAddressSource      | DHCP                             |
| Int       | NewLeaseTimeRemaining | 0                                |
| String    | NewMACAddress         | AB:CD:EF:12:34:56                |
| String    | NewInterfaceType      |                                  |
| Boolean   | NewActive             | 0                                |
| String    | NewHostName           | Chromecast                       |

## Syntax
```powershell
Get-AvmHostGenericHostEntry
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIndex <UShort>]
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
    NewIndex = 0
}

Get-AvmHostGenericHostEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIndex = 0
}

Get-AvmHostGenericHostEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIndex = 0
}

Get-AvmHostGenericHostEntry @splatParameters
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
    NewIndex = 0
}

Get-AvmHostGenericHostEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIndex = 0
}

Get-AvmHostGenericHostEntry @splatParameters
```