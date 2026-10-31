# Set-AvmWlanDefaultWepKeyIndexDeprecated
## Synopsis
Action: SetDefaultWEPKeyIndex  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
> 🚫 **Deprecated.** AVM has marked the action `SetDefaultWEPKeyIndex` as obsolete or removed it from FRITZ!OS (the box may answer with HTTP 401). The old name `Set-AvmWlanDefaultWepKeyIndex` is kept as an alias and prints a warning when used.

This function always returns 401 (invalid action), since WEP is deprecated.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Input:**  
| Data type | Variable              | Example or Description |
|-----------|-----------------------|------------------------|
| Byte      | NewDefaultWEPKeyIndex | 0                      |

<br />

**Output:**  
| Data type | Variable | Example                                      |
|-----------|----------|----------------------------------------------|
| String    | u        | urn:dslforum-org:service:WLANConfiguration:1 |

## Syntax
```powershell
Set-AvmWlanDefaultWepKeyIndexDeprecated
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-WlanInstance <Byte>]
    [-NewDefaultWEPKeyIndex <Byte>]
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
    NewDefaultWEPKeyIndex = 0
}

Set-AvmWlanDefaultWepKeyIndexDeprecated @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewDefaultWEPKeyIndex = 0
}

Set-AvmWlanDefaultWepKeyIndexDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewDefaultWEPKeyIndex = 0
}

Set-AvmWlanDefaultWepKeyIndexDeprecated @splatParameters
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
    NewDefaultWEPKeyIndex = 0
}

Set-AvmWlanDefaultWepKeyIndexDeprecated @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewDefaultWEPKeyIndex = 0
}

Set-AvmWlanDefaultWepKeyIndexDeprecated @splatParameters
```