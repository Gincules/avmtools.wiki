# Set-AvmMobileEnabledBandCapability
## Synopsis
Action: SetEnabledBandCapabilities  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets any number of bands for LTE, 5G-NSA and 5G-SA enabled. BandCapabilities(LTE, 5GNSA or 5GSA) is "0" for automatic mode or a comma separated list for specific bands.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable                 | Example or Description       |
|-----------|--------------------------|------------------------------|
| String    | NewBandCapabilitiesLTE   | `allowed: 0(*)` *(optional)* |
| String    | NewBandCapabilities5GNSA | `allowed: 0(*)` *(optional)* |
| String    | NewBandCapabilities5GSA  | `allowed: 0(*)` *(optional)* |

<br />

**Output:**  
| Data type | Variable | Example                                                 |
|-----------|----------|---------------------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_WANMobileConnection:1 |

## Syntax
```powershell
Set-AvmMobileEnabledBandCapability
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewBandCapabilitiesLTE <String>]
    [-NewBandCapabilities5GNSA <String>]
    [-NewBandCapabilities5GSA <String>]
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
    NewBandCapabilitiesLTE = "0"
    NewBandCapabilities5GNSA = "0"
    NewBandCapabilities5GSA = "0"
}

Set-AvmMobileEnabledBandCapability @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewBandCapabilitiesLTE = "0"
    NewBandCapabilities5GNSA = "0"
    NewBandCapabilities5GSA = "0"
}

Set-AvmMobileEnabledBandCapability @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewBandCapabilitiesLTE = "0"
    NewBandCapabilities5GNSA = "0"
    NewBandCapabilities5GSA = "0"
}

Set-AvmMobileEnabledBandCapability @splatParameters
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
    NewBandCapabilitiesLTE = "0"
    NewBandCapabilities5GNSA = "0"
    NewBandCapabilities5GSA = "0"
}

Set-AvmMobileEnabledBandCapability @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewBandCapabilitiesLTE = "0"
    NewBandCapabilities5GNSA = "0"
    NewBandCapabilities5GSA = "0"
}

Set-AvmMobileEnabledBandCapability @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewBandCapabilitiesLTE = "0"
    NewBandCapabilities5GNSA = "0"
    NewBandCapabilities5GSA = "0"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Set-AvmMobileEnabledBandCapability @splatParameters -Token $Auth.NewToken
```
