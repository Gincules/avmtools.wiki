# Enable-AvmOnTelDeprecated
## Synopsis
Action: SetEnable  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
> 🚫 **Deprecated.** AVM has marked the action `SetEnable` as obsolete or removed it from FRITZ!OS (the box may answer with HTTP 401). Use [[Enable-AvmOnTelByIndex]] instead. The old name `Enable-AvmOnTel` is kept as an alias and prints a warning when used.

This function enables or disables the online telephone book (OnTel).  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable  | Example or Description      |
|-----------|-----------|-----------------------------|
| Byte      | NewEnable | `1 = enabled, 0 = disabled` |

<br />

**Output:**  
| Data type | Variable | Example                                   |
|-----------|----------|-------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |

## Syntax
```powershell
Enable-AvmOnTelDeprecated
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewEnable <Byte>]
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
    NewEnable = 1
}

Enable-AvmOnTelDeprecated @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewEnable = 1
}

Enable-AvmOnTelDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewEnable = 1
}

Enable-AvmOnTelDeprecated @splatParameters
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
    NewEnable = 1
}

Enable-AvmOnTelDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewEnable = 1
}

Enable-AvmOnTelDeprecated @splatParameters
```
