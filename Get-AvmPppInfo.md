# Get-AvmPppInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns information.  
<br />

**Output:**  
| Data type | Variable                   | Example                                                           |
|-----------|----------------------------|-------------------------------------------------------------------|
| String    | u                          | urn:dslforum-org:service:WANPPPConnection:1                       |
| Boolean   | NewEnable                  | 0                                                                 |
| String    | NewConnectionStatus        | Unconfigured                                                      |
| String    | NewPossibleConnectionTypes | Unconfigured                                                      |
| String    | NewConnectionType          | Unconfigured                                                      |
| String    | NewName                    |                                                                   |
| Uint      | NewUptime                  | 0                                                                 |
| Uint      | NewUpstreamMaxBitRate      | 0                                                                 |
| Uint      | NewDownstreamMaxBitRate    | 0                                                                 |
| String    | NewLastConnectionError     | ERROR_NONE                                                        |
| Uint      | NewIdleDisconnectTime      | 0                                                                 |
| Boolean   | NewRSIPAvailable           | 0                                                                 |
| String    | NewUserName                |                                                                   |
| Boolean   | NewNATEnabled              | 1                                                                 |
| String    | NewExternalIPAddress       |                                                                   |
| String    | NewDNSServers              |                                                                   |
| String    | NewMACAddress              |                                                                   |
| String    | NewConnectionTrigger       |                                                                   |
| String    | NewLastAuthErrorInfo       |                                                                   |
| Ushort    | NewMaxCharsUsername        | 128                                                               |
| Ushort    | NewMinCharsUsername        | 3                                                                 |
| String    | NewAllowedCharsUsername    | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._ |
| Ushort    | NewMaxCharsPassword        | 64                                                                |
| Ushort    | NewMinCharsPassword        | 3                                                                 |
| String    | NewAllowedCharsPassword    | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._ |
| String    | NewTransportType           |                                                                   |
| String    | NewRouteProtocolRx         | Off                                                               |
| String    | NewPPPoEServiceName        |                                                                   |
| String    | NewRemoteIPAddress         |                                                                   |
| String    | NewPPPoEACName             |                                                                   |
| Boolean   | NewDNSEnabled              | 1                                                                 |
| Boolean   | NewDNSOverrideAllowed      | 0                                                                 |

## Syntax
```powershell
Get-AvmPppInfo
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

Get-AvmPppInfo @splatParameters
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

Get-AvmPppInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmPppInfo @splatParameters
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

Get-AvmPppInfo @splatParameters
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

Get-AvmPppInfo @splatParameters
```
