# Get-AvmTimeInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️ / 🖴 / 🏠

## Description
This function returns devices time server information.  
<br />

**Output:**  
| Data type | Variable                | Example                                        |
|-----------|-------------------------|------------------------------------------------|
| String    | u                       | urn:dslforum-org:service:Time:1                |
| String    | NewNTPServer1           | `2.europe.pool.ntp.org`                        |
| String    | NewNTPServer2           |                                                |
| DateTime  | NewCurrentLocalTime     | `2023-02-12T14:27:31+01:00`                    |
| String    | NewLocalTimeZone        |                                                |
| String    | NewLocalTimeZoneName    | `CET-1CEST-2,M3.5.0/02:00:00,M10.5.0/03:00:00` |
| Boolean   | NewDaylightSavingsUsed  | 0                                              |
| DateTime  | NewDaylightSavingsStart | `0001-01-01T00:00:00`                          |
| DateTime  | NewDaylightSavingsEnd   | `0001-01-01T00:00:00`                          |

## Syntax
```powershell
Get-AvmTimeInfo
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

Get-AvmTimeInfo @splatParameters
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

Get-AvmTimeInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmTimeInfo @splatParameters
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

Get-AvmTimeInfo @splatParameters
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

Get-AvmTimeInfo @splatParameters
```