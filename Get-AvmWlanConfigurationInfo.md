# Get-AvmWlanConfigurationInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️

## Description
This function returns basic Wi-Fi information.  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
<br />

**Output:**  
| Data type | Variable                        | Example                                      |
|-----------|---------------------------------|----------------------------------------------|
| String    | u                               | urn:dslforum-org:service:WLANConfiguration:1 |
| Boolean   | NewEnable                       | 1                                            |
| String    | NewStatus                       | Up                                           |
| String    | NewMaxBitRate                   | Auto                                         |
| Byte      | NewChannel                      | 11                                           |
| String    | NewSSID                         | `My Funny Wi-Fi Name`                        |
| String    | NewBeaconType                   | 11iandWPA3                                   |
| String    | NewX_AVM-DE_PossibleBeaconTypes | None,11i,WPAand11i,11iandWPA3                |
| Boolean   | NewMACAddressControlEnabled     | 1                                            |
| String    | NewStandard                     | n                                            |
| String    | NewBSSID                        | `1A:2B:3C:4D:5E:6F`                          |
| String    | NewBasicEncryptionModes         | None                                         |
| String    | NewBasicAuthenticationMode      | None                                         |
| Byte      | NewMaxCharsSSID                 | 32                                           |
| Byte      | NewMinCharsSSID                 | 1                                            |
| String    | NewAllowedCharsSSID             | `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef` |
| Byte      | NewMinCharsPSK                  | 64                                           |
| Byte      | NewMaxCharsPSK                  | 64                                           |
| String    | NewAllowedCharsPSK              | 0123456789ABCDEFabcdef                       |

## Syntax
```powershell
Get-AvmWlanConfigurationInfo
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

Get-AvmWlanConfigurationInfo @splatParameters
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

Get-AvmWlanConfigurationInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmWlanConfigurationInfo @splatParameters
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

Get-AvmWlanConfigurationInfo @splatParameters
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

Get-AvmWlanConfigurationInfo @splatParameters
```