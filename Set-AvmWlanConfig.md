# Set-AvmWlanConfig
## Synopsis
Action: SetConfig  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets the WLAN configuration: maximum bit rate, channel, SSID, beacon type, MAC address control and the basic encryption/authentication mode.  
Use `-WlanInstance` (alias `-w`) to select the Wi-Fi network: `1` = 2.4 GHz, `2` = 5 GHz, `3` = guest network (default `1`).  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable                    | Example or Description                                                      |
|-----------|-----------------------------|-----------------------------------------------------------------------------|
| String    | NewMaxBitRate               | Example                                                                     |
| Byte      | NewChannel                  | 0                                                                           |
| String    | NewSSID                     | Example                                                                     |
| String    | NewBeaconType               | `one of: none, Basic, WPA, 11i, WPAand11i, WPA3, 11iandWPA3, OWE, OWETrans` |
| Byte      | NewMACAddressControlEnabled | `1 = enabled, 0 = disabled`                                                 |
| String    | NewBasicEncryptionModes     | Example                                                                     |
| String    | NewBasicAuthenticationMode  | Example                                                                     |

<br />

**Output:**  
| Data type | Variable | Example                                      |
|-----------|----------|----------------------------------------------|
| String    | u        | urn:dslforum-org:service:WLANConfiguration:1 |

## Syntax
```powershell
Set-AvmWlanConfig
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-WlanInstance <Byte>]
    [-NewMaxBitRate <String>]
    [-NewChannel <Byte>]
    [-NewSSID <String>]
    [-NewBeaconType <String>]
    [-NewMACAddressControlEnabled <Byte>]
    [-NewBasicEncryptionModes <String>]
    [-NewBasicAuthenticationMode <String>]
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
    NewMaxBitRate = "Example"
    NewChannel = 0
    NewSSID = "Example"
    NewBeaconType = "none"
    NewMACAddressControlEnabled = 1
    NewBasicEncryptionModes = "Example"
    NewBasicAuthenticationMode = "Example"
}

Set-AvmWlanConfig @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewMaxBitRate = "Example"
    NewChannel = 0
    NewSSID = "Example"
    NewBeaconType = "none"
    NewMACAddressControlEnabled = 1
    NewBasicEncryptionModes = "Example"
    NewBasicAuthenticationMode = "Example"
}

Set-AvmWlanConfig @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewMaxBitRate = "Example"
    NewChannel = 0
    NewSSID = "Example"
    NewBeaconType = "none"
    NewMACAddressControlEnabled = 1
    NewBasicEncryptionModes = "Example"
    NewBasicAuthenticationMode = "Example"
}

Set-AvmWlanConfig @splatParameters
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
    NewMaxBitRate = "Example"
    NewChannel = 0
    NewSSID = "Example"
    NewBeaconType = "none"
    NewMACAddressControlEnabled = 1
    NewBasicEncryptionModes = "Example"
    NewBasicAuthenticationMode = "Example"
}

Set-AvmWlanConfig @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewMaxBitRate = "Example"
    NewChannel = 0
    NewSSID = "Example"
    NewBeaconType = "none"
    NewMACAddressControlEnabled = 1
    NewBasicEncryptionModes = "Example"
    NewBasicAuthenticationMode = "Example"
}

Set-AvmWlanConfig @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewMaxBitRate = "Example"
    NewChannel = 0
    NewSSID = "Example"
    NewBeaconType = "none"
    NewMACAddressControlEnabled = 1
    NewBasicEncryptionModes = "Example"
    NewBasicAuthenticationMode = "Example"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Set-AvmWlanConfig @splatParameters -Token $Auth.NewToken
```
