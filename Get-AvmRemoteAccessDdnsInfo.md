# Get-AvmRemoteAccessDdnsInfo
## Synopsis
Action: GetDDNSInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️ / 🖴 / 🏠

## Description
This function returns DDNS information.  
<br />

**Output:**  
| Data type | Variable        | Example                                                      |
|-----------|-----------------|--------------------------------------------------------------|
| String    | u               | urn:dslforum-org:service:X_AVM-DE_RemoteAccess:1             |
| Boolean   | NewEnabled      | 1                                                            |
| String    | NewProviderName | User-defined                                                 |
| String    | NewUpdateURL    | `https://freedns.afraid.org/dynamic/update.php?1a2b3c4d5e6f` |
| String    | NewDomain       | `subdomain.provider.com`                                     |
| String    | NewStatusIPv4   | complete                                                     |
| String    | NewStatusIPv6   | undefined                                                    |
| String    | NewUsername     | `username@provider.com`                                      |
| String    | NewMode         | ddns_v4                                                      |
| String    | NewServerIPv4   |                                                              |
| String    | NewServerIPv6   |                                                              |

## Syntax
```powershell
Get-AvmRemoteAccessDdnsInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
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
}

Get-AvmRemoteAccessDdnsInfo @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
}

Get-AvmRemoteAccessDdnsInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmRemoteAccessDdnsInfo @splatParameters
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
}

Get-AvmRemoteAccessDdnsInfo @splatParameters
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

Get-AvmRemoteAccessDdnsInfo @splatParameters
```