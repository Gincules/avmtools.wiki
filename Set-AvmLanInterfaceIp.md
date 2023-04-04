# Set-AvmLanInterfaceIp
## Synopsis
Action: SetIPInterface  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ⚠️  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets the state variable values of the IP interface.  
<br />

**Input:**  
| Data type | Variable            | Example or Description         |
|-----------|---------------------|--------------------------------|
| Boolean   | NewEnable           | 0 (only true supported)        |
| String    | NewIPAddress        | `10.254.254.254`               |
| String    | NewSubnetMask       | `255.0.0.0`                    |
| String    | NewIPAddressingType | Static (only Static supported) |

<br />

**Output:**  
| Data type | Variable      | Example                                            |
|-----------|---------------|----------------------------------------------------|
| String    | u             | urn:dslforum-org:service:LANHostConfigManagement:1 |

## Syntax
```powershell
Set-AvmLanInterfaceIp
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIPAddress <String>]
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
    NewIPAddress = "123.123.123.123"
    NewSubnetMask = "255.255.255.252"
}

Set-AvmLanInterfaceIp @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIPAddress = "123.123.123.123"
    NewSubnetMask = "255.255.255.252"
}

Set-AvmLanInterfaceIp @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIPAddress = "123.123.123.123"
    NewSubnetMask = "255.255.255.252"
}

Set-AvmLanInterfaceIp @splatParameters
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
    NewIPAddress = "123.123.123.123"
    NewSubnetMask = "255.255.255.252"
}

Set-AvmLanInterfaceIp @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIPAddress = "123.123.123.123"
    NewSubnetMask = "255.255.255.252"
}

Set-AvmLanInterfaceIp @splatParameters
```