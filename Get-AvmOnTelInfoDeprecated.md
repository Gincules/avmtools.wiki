# Get-AvmOnTelInfoDeprecated
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
> 🚫 **Deprecated.** AVM has marked the action `GetInfo` as obsolete or removed it from FRITZ!OS (the box may answer with HTTP 401). Use [[Get-AvmOnTelInfoByIndex]] instead. The old name `Get-AvmOnTelInfo` is kept as an alias and prints a warning when used.

This function is obsolete and shall not be used any more.  
<br />

**Output:**  
| Data type | Variable       | Example                                   |
|-----------|----------------|-------------------------------------------|
| String    | u              | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |
| Boolean   | NewEnable      |                                           |
| String    | NewStatus      |                                           |
| DateTime  | NewLastConnect |                                           |
| String    | NewUrl         |                                           |
| String    | NewServiceId   |                                           |
| String    | NewUsername    |                                           |
| String    | NewName        |                                           |

## Syntax
```powershell
Get-AvmOnTelInfoDeprecated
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

Get-AvmOnTelInfoDeprecated @splatParameters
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

Get-AvmOnTelInfoDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmOnTelInfoDeprecated @splatParameters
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

Get-AvmOnTelInfoDeprecated @splatParameters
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

Get-AvmOnTelInfoDeprecated @splatParameters
```