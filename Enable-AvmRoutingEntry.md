# Enable-AvmRoutingEntry
## Synopsis
Action: SetForwardingEntryEnable  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function enables or disables a routing entry.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable            | Example or Description |
|-----------|---------------------|------------------------|
| String    | NewDestIPAddress    | `10.10.10.0`           |
| String    | NewDestSubnetMask   | `255.255.255.0`        |
| String    | NewSourceIPAddress  | `0.0.0.0`              |
| String    | NewSourceSubnetMask | `0.0.0.0`              |
| Boolean   | NewEnable           | 0                      |

<br />

**Output:**  
| Data type | Variable      | Example                                     |
|-----------|---------------|---------------------------------------------|
| String    | u             | urn:dslforum-org:service:Layer3Forwarding:1 |

## Syntax
```powershell
Enable-AvmRoutingEntry
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewDestIPAddress <String>]
    [-NewDestSubnetMask <String>]
    [-NewSourceIPAddress <String>]
    [-NewSourceSubnetMask <String>]
    [-NewEnable <Boolean>]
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
    NewDestIPAddress = "10.10.10.0"
    NewDestSubnetMask = "255.255.255.0"
    NewSourceIPAddress = "0.0.0.0"
    NewSourceSubnetMask = "0.0.0.0"
    NewEnable = 0
}

Enable-AvmRoutingEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewDestIPAddress = "10.10.10.0"
    NewDestSubnetMask = "255.255.255.0"
    NewSourceIPAddress = "0.0.0.0"
    NewSourceSubnetMask = "0.0.0.0"
    NewEnable = 0
}

Enable-AvmRoutingEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewDestIPAddress = "10.10.10.0"
    NewDestSubnetMask = "255.255.255.0"
    NewSourceIPAddress = "0.0.0.0"
    NewSourceSubnetMask = "0.0.0.0"
    NewEnable = 0
}

Enable-AvmRoutingEntry @splatParameters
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
    NewDestIPAddress = "10.10.10.0"
    NewDestSubnetMask = "255.255.255.0"
    NewSourceIPAddress = "0.0.0.0"
    NewSourceSubnetMask = "0.0.0.0"
    NewEnable = 0
}

Enable-AvmRoutingEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewDestIPAddress = "10.10.10.0"
    NewDestSubnetMask = "255.255.255.0"
    NewSourceIPAddress = "0.0.0.0"
    NewSourceSubnetMask = "0.0.0.0"
    NewEnable = 0
}

Enable-AvmRoutingEntry @splatParameters
```