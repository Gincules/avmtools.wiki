# Get-AvmWlanExternalInfo
## Synopsis
Action: X_AVM-DE_GetWLANExtInfo  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / ⚙️

## Description
This function returns information about the WLAN guest access.  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Output:**  
| Data type | Variable                     | Example                                      |
|-----------|------------------------------|----------------------------------------------|
| String    | u                            | urn:dslforum-org:service:WLANConfiguration:1 |
| String    | NewX_AVM-DE_APEnabled        |                                              |
| String    | NewX_AVM-DE_APType           | normal                                       |
| String    | NewX_AVM-DE_TimeoutActive    |                                              |
| String    | NewX_AVM-DE_Timeout          |                                              |
| String    | NewX_AVM-DE_TimeRemain       |                                              |
| String    | NewX_AVM-DE_NoForcedOff      |                                              |
| String    | NewX_AVM-DE_UserIsolation    |                                              |
| String    | NewX_AVM-DE_EncryptionMode   |                                              |
| Uint      | NewX_AVM-DE_LastChangedStamp | 0                                            |

## Syntax
```powershell
Get-AvmWlanExternalInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-WlanInstance <Byte>]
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

Get-AvmWlanExternalInfo @splatParameters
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

Get-AvmWlanExternalInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmWlanExternalInfo @splatParameters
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

Get-AvmWlanExternalInfo @splatParameters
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

Get-AvmWlanExternalInfo @splatParameters
```