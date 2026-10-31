# New-AvmFilelinkEntry
## Synopsis
Action: NewFilelinkEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / 🖴

## Description
This function creates a new filelink entry.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable            | Example or Description    |
|-----------|---------------------|---------------------------|
| String    | NewPath             | /Musik/FRITZ-Song (4).mp3 |
| Ushort    | NewAccessCountLimit | 14                        |
| Ushort    | NewExpire           | 99                        |

<br />

**Output:**  
| Data type | Variable | Example                                       |
|-----------|----------|-----------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_Filelinks:1 |
| String    | NewID    | 020223a3f8d13566                              |

## Syntax
```powershell
New-AvmFilelinkEntry
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewPath <String>]
    [-NewAccessCountLimit <Ushort>]
    [-NewExpire <Ushort>]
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
    NewPath = "/Musik/FRITZ-Song (4).mp3"
    NewAccessCountLimit = 14
    NewExpire = 99
}

New-AvmFilelinkEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPath = "/Musik/FRITZ-Song (4).mp3"
    NewAccessCountLimit = 14
    NewExpire = 99
}

New-AvmFilelinkEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewPath = "/Musik/FRITZ-Song (4).mp3"
    NewAccessCountLimit = 14
    NewExpire = 99
}

New-AvmFilelinkEntry @splatParameters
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
    NewPath = "/Musik/FRITZ-Song (4).mp3"
    NewAccessCountLimit = 14
    NewExpire = 99
}

New-AvmFilelinkEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewPath = "/Musik/FRITZ-Song (4).mp3"
    NewAccessCountLimit = 14
    NewExpire = 99
}

New-AvmFilelinkEntry @splatParameters
```