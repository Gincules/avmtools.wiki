# Set-AvmOnTelConfigDeprecated
## Synopsis
Action: SetConfig  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
> 🚫 **Deprecated.** AVM has marked the action `SetConfig` as obsolete or removed it from FRITZ!OS (the box may answer with HTTP 401). Use [[Enable-AvmOnTelConfigByIndex]] instead. The old name `Set-AvmOnTelConfig` is kept as an alias and prints a warning when used.

This function sets the online telephone book (OnTel) configuration.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type                                 | Variable      | Example or Description      |
|-------------------------------------------|---------------|-----------------------------|
| Byte                                      | NewEnable     | `1 = enabled, 0 = disabled` |
| String                                    | NewUrl        | https://example.com         |
| String                                    | NewServiceId  | Example                     |
| System.Management.Automation.PSCredential | NewCredential |                             |
| String                                    | NewName       | MyDevice *(optional)*       |

<br />

**Output:**  
| Data type | Variable | Example                                   |
|-----------|----------|-------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |

## Syntax
```powershell
Set-AvmOnTelConfigDeprecated
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewEnable <Byte>]
    [-NewUrl <String>]
    [-NewServiceId <String>]
    [-NewCredential <System.Management.Automation.PSCredential>]
    [-NewName <String>]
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
    NewUrl = "https://example.com"
    NewServiceId = "Example"
    NewCredential = ""
    NewName = "MyDevice"
}

Set-AvmOnTelConfigDeprecated @splatParameters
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
    NewUrl = "https://example.com"
    NewServiceId = "Example"
    NewCredential = ""
    NewName = "MyDevice"
}

Set-AvmOnTelConfigDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewEnable = 1
    NewUrl = "https://example.com"
    NewServiceId = "Example"
    NewCredential = ""
    NewName = "MyDevice"
}

Set-AvmOnTelConfigDeprecated @splatParameters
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
    NewUrl = "https://example.com"
    NewServiceId = "Example"
    NewCredential = ""
    NewName = "MyDevice"
}

Set-AvmOnTelConfigDeprecated @splatParameters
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
    NewUrl = "https://example.com"
    NewServiceId = "Example"
    NewCredential = ""
    NewName = "MyDevice"
}

Set-AvmOnTelConfigDeprecated @splatParameters
```
