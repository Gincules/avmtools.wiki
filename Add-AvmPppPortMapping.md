# Add-AvmPppPortMapping
## Synopsis
Action: AddPortMapping  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
Port mapping entries are only allowed for hosts inside of LAN. Furthermore hosts can only add port mapping entries for themselves and not for other hosts in the LAN. It is not intended to allow port mapping entries for the guest network or hosts with IP addresses routed into WAN.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable                  | Example or Description |
|-----------|---------------------------|------------------------|
| String    | NewRemoteHost             | 192.168.178.2          |
| String    | NewExternalPort           | Example                |
| String    | NewProtocol               | `UDP or TCP`           |
| String    | NewInternalPort           | Example                |
| String    | NewInternalClient         | 192.168.178.2          |
| String    | NewEnabled                | Example                |
| String    | NewPortMappingDescription | My description         |
| String    | NewLeaseDuration          | Example                |

<br />

**Output:**  
| Data type | Variable | Example                                     |
|-----------|----------|---------------------------------------------|
| String    | u        | urn:dslforum-org:service:WANPPPConnection:1 |

## Syntax
```powershell
Add-AvmPppPortMapping
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewRemoteHost <String>]
    [-NewExternalPort <String>]
    [-NewProtocol <String>]
    [-NewInternalPort <String>]
    [-NewInternalClient <String>]
    [-NewEnabled <String>]
    [-NewPortMappingDescription <String>]
    [-NewLeaseDuration <String>]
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
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
    NewInternalPort = "Example"
    NewInternalClient = "192.168.178.2"
    NewEnabled = "Example"
    NewPortMappingDescription = "My description"
    NewLeaseDuration = "Example"
}

Add-AvmPppPortMapping @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
    NewInternalPort = "Example"
    NewInternalClient = "192.168.178.2"
    NewEnabled = "Example"
    NewPortMappingDescription = "My description"
    NewLeaseDuration = "Example"
}

Add-AvmPppPortMapping @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
    NewInternalPort = "Example"
    NewInternalClient = "192.168.178.2"
    NewEnabled = "Example"
    NewPortMappingDescription = "My description"
    NewLeaseDuration = "Example"
}

Add-AvmPppPortMapping @splatParameters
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
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
    NewInternalPort = "Example"
    NewInternalClient = "192.168.178.2"
    NewEnabled = "Example"
    NewPortMappingDescription = "My description"
    NewLeaseDuration = "Example"
}

Add-AvmPppPortMapping @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
    NewInternalPort = "Example"
    NewInternalClient = "192.168.178.2"
    NewEnabled = "Example"
    NewPortMappingDescription = "My description"
    NewLeaseDuration = "Example"
}

Add-AvmPppPortMapping @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewRemoteHost = "192.168.178.2"
    NewExternalPort = "Example"
    NewProtocol = "TCP"
    NewInternalPort = "Example"
    NewInternalClient = "192.168.178.2"
    NewEnabled = "Example"
    NewPortMappingDescription = "My description"
    NewLeaseDuration = "Example"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Add-AvmPppPortMapping @splatParameters -Token $Auth.NewToken
```
