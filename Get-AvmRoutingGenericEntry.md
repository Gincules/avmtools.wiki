# Get-AvmRoutingGenericEntry
## Synopsis
Action: GetGenericForwardingEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns a specific layer 3 forwarding entry by index.  
<br />

**Input:**  
| Data type | Variable           | Example or Description |
|-----------|--------------------|------------------------|
| Uint      | NewForwardingIndex | 0                      |

<br />

**Output:**  
| Data type | Variable            | Example                                     |
|-----------|---------------------|---------------------------------------------|
| String    | u                   | urn:dslforum-org:service:Layer3Forwarding:1 |
| String    | NewEnable           | 0                                           |
| String    | NewStatus           | Enabled                                     |
| String    | NewType             | Host                                        |
| String    | NewDestIPAddress    | `10.10.10.0`                                |
| String    | NewDestSubnetMask   | `255.255.255.0`                             |
| String    | NewSourceIPAddress  | `0.0.0.0`                                   |
| String    | NewSourceSubnetMask | `0.0.0.0`                                   |
| String    | NewGatewayIPAddress | `192.168.172.1`                             |
| String    | NewInterface        | LanHostConfigManagement1                    |
| String    | NewForwardingMetric | 0                                           |

## Syntax
```powershell
Get-AvmRoutingGenericEntry
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewForwardingIndex <Uint>]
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
    NewForwardingIndex = 0
}

Get-AvmRoutingGenericEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewForwardingIndex = 0
}

Get-AvmRoutingGenericEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewForwardingIndex = 0
}

Get-AvmRoutingGenericEntry @splatParameters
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
    NewForwardingIndex = 0
}

Get-AvmRoutingGenericEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewForwardingIndex = 0
}

Get-AvmRoutingGenericEntry @splatParameters
```