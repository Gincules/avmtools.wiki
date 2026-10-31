# Set-AvmTimeNtpServer
## Synopsis
Action: SetNTPServers  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets devices NTP servers. Both entries are required or FRITZ!Box returns exception. You can only remove entries manually or overwrite them with valid values.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable      | Example or Description  |
|-----------|---------------|-------------------------|
| String    | NewNTPServer1 | `2.europe.pool.ntp.org` |
| String    | NewNTPServer2 | `0.de.pool.ntp.org`     |

<br />

**Output:**  
| Data type | Variable | Example                        |
|-----------|----------|--------------------------------|
| String    | u        | urn:dslforum-org:service:Time:1|

## Syntax
```powershell
Set-AvmTimeNtpServer
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewNTPServer1 <String>]
    [-NewNTPServer2 <String>]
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
    NewNTPServer1 = "2.europe.pool.ntp.org"
    NewNTPServer2 = "0.de.pool.ntp.org"
}

Set-AvmTimeNtpServer @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewNTPServer1 = "2.europe.pool.ntp.org"
    NewNTPServer2 = "0.de.pool.ntp.org"
}

Set-AvmTimeNtpServer @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewNTPServer1 = "2.europe.pool.ntp.org"
    NewNTPServer2 = "0.de.pool.ntp.org"
}

Set-AvmTimeNtpServer @splatParameters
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
    NewNTPServer1 = "2.europe.pool.ntp.org"
    NewNTPServer2 = "0.de.pool.ntp.org"
}

Set-AvmTimeNtpServer @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewNTPServer1 = "2.europe.pool.ntp.org"
    NewNTPServer2 = "0.de.pool.ntp.org"
}

Set-AvmTimeNtpServer @splatParameters
```