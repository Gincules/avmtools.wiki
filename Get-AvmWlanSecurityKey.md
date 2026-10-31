# Get-AvmWlanSecurityKey
## Synopsis
Action: GetSecurityKeys  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns security key information. Since WEP is deprecated, the WEPKey variables are always empty. 
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Output:**  
| Data type | Variable         | Example                                                           |
|-----------|------------------|-------------------------------------------------------------------|
| String    | u                | urn:dslforum-org:service:WLANConfiguration:1                      |
| String    | NewWEPKey0       |                                                                   |
| String    | NewWEPKey1       |                                                                   |
| String    | NewWEPKey2       |                                                                   |
| String    | NewWEPKey3       |                                                                   |
| String    | NewPreSharedKey  | `ABCDEF123456789012345678901234567890123456789012345678901ABCDEF` |
| String    | NewKeyPassphrase | `MySecurePassword`                                                |

## Syntax
```powershell
Get-AvmWlanSecurityKey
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

Get-AvmWlanSecurityKey @splatParameters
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

Get-AvmWlanSecurityKey @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmWlanSecurityKey @splatParameters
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

Get-AvmWlanSecurityKey @splatParameters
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

Get-AvmWlanSecurityKey @splatParameters
```