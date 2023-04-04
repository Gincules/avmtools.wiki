# Get-AvmGenericFilelinkEntry
## Synopsis
Action: GetGenericFilelinkEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ⚠️  
Remote access: ✅  
Required rights: 🔧 / 🖴

## Description
This function reads values/states for a NAS filelink by index.  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| Ushort    | NewIndex | 0                      |

<br />

**Output:**  
| Data type | Variable            | Example                                       |
|-----------|---------------------|-----------------------------------------------|
| String    | u                   | urn:dslforum-org:service:X_AVM-DE_Filelinks:1 |
| String    | NewID               | 020223a3f8d13566                              |
| Boolean   | NewValid            | 1                                             |
| String    | NewPath             | /Musik/FRITZ-Song (4).mp3                     |
| Boolean   | NewIsDirectory      | 0                                             |
| String    | NewUrl              | /nas/filelink.lua?id=020223a3f8d13566         |
| String    | NewUsername         | myMax                                         |
| Ushort    | NewAccessCountLimit | 14                                            |
| Ushort    | NewAccessCount      | 0                                             |
| Ushort    | NewExpire           | 99                                            |
| DateTime  | NewExpireDate       | 2016-10-13T11:29:59Z                          |

## Syntax
```powershell
Get-AvmGenericFilelinkEntry
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIndex <Ushort>]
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

Get-AvmGenericFilelinkEntry @splatParameters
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

Get-AvmGenericFilelinkEntry @splatParameters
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

Get-AvmGenericFilelinkEntry @splatParameters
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

Get-AvmGenericFilelinkEntry @splatParameters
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

Get-AvmGenericFilelinkEntry @splatParameters
```