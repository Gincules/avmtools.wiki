# Set-AvmLanSubnetMask
## Synopsis
Action: SetSubnetMask  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets the subnet mask of the subnet managed by this DHCP server in the context of the LANDevice.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable      | Example or Description |
|-----------|---------------|------------------------|
| String    | NewSubnetMask | `255.255.255.0`        |

<br />

**Output:**  
| Data type | Variable      | Example                                            |
|-----------|---------------|----------------------------------------------------|
| String    | u             | urn:dslforum-org:service:LANHostConfigManagement:1 |

## Syntax
```powershell
Set-AvmLanSubnetMask
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewSubnetMask <String>]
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
    NewSubnetMask = "255.255.255.0"
}

Set-AvmLanSubnetMask @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewSubnetMask = "255.255.255.0"
}

Set-AvmLanSubnetMask @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewSubnetMask = "255.255.255.0"
}

Set-AvmLanSubnetMask @splatParameters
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
    NewSubnetMask = "255.255.255.0"
}

Set-AvmLanSubnetMask @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewSubnetMask = "255.255.255.0"
}

Set-AvmLanSubnetMask @splatParameters
```