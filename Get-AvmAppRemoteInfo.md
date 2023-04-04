# Get-AvmAppRemoteInfo
## Synopsis
Action: GetAppRemoteInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / ⚙️

## Description
This function returns information which is needed for apps to have access to the FRITZ!Box via WAN e.g. to create and handle a VPN connection.  
<br />

**Output:**  
| Data type | Variable                   | Example                                      |
|-----------|----------------------------|----------------------------------------------|
| String    | u                          | urn:dslforum-org:service:X_AVM-DE_AppSetup:1 |
| String    | NewSubnetMask              | 255.255.255.0                                |
| String    | NewIPAddress               | 192.168.178.1                                |
| String    | NewExternalIPAddress       | `123.123.123.123`                            |
| String    | NewExternalIPv6Address     | `1234:abcd:1234:abcd:1234:abcd:1234:abcd`    |
| Boolean   | NewRemoteAccessDDNSEnabled | 1                                            |
| String    | NewRemoteAccessDDNSDomain  | `https://myddnssubdomain.provider.net`       |
| Boolean   | NewMyFritzEnabled          | 1                                            |
| String    | NewMyFritzDynDNSName       | `https://myfritzaddress12.myfritz.net`       |

## Syntax
```powershell
Get-AvmAppRemoteInfo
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

Get-AvmAppRemoteInfo @splatParameters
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

Get-AvmAppRemoteInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmAppRemoteInfo @splatParameters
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

Get-AvmAppRemoteInfo @splatParameters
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

Get-AvmAppRemoteInfo @splatParameters
```