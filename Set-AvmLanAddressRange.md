# Set-AvmLanAddressRange
## Synopsis
Action: SetAddressRange  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets the DHCP address range of the LAN.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable      | Example or Description |
|-----------|---------------|------------------------|
| IPAddress | NewMinAddress | 192.168.178.20         |
| IPAddress | NewMaxAddress | 192.168.178.200        |

<br />

**Output:**  
| Data type | Variable | Example                                            |
|-----------|----------|----------------------------------------------------|
| String    | u        | urn:dslforum-org:service:LANHostConfigManagement:1 |

## Syntax
```powershell
Set-AvmLanAddressRange
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewMinAddress <IPAddress>]
    [-NewMaxAddress <IPAddress>]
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
    NewMinAddress = "192.168.178.20"
    NewMaxAddress = "192.168.178.200"
}

Set-AvmLanAddressRange @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewMinAddress = "192.168.178.20"
    NewMaxAddress = "192.168.178.200"
}

Set-AvmLanAddressRange @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewMinAddress = "192.168.178.20"
    NewMaxAddress = "192.168.178.200"
}

Set-AvmLanAddressRange @splatParameters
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
    NewMinAddress = "192.168.178.20"
    NewMaxAddress = "192.168.178.200"
}

Set-AvmLanAddressRange @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewMinAddress = "192.168.178.20"
    NewMaxAddress = "192.168.178.200"
}

Set-AvmLanAddressRange @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewMinAddress = "192.168.178.20"
    NewMaxAddress = "192.168.178.200"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Set-AvmLanAddressRange @splatParameters -Token $Auth.NewToken
```
