# Get-AvmLanManagementInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns LAN host config managment information.  
<br />

**Output:**  
| Data type | Variable                  | Example                                            |
|-----------|---------------------------|----------------------------------------------------|
| String    | u                         | urn:dslforum-org:service:LANHostConfigManagement:1 |
| Boolean   | NewDHCPServerConfigurable | 1                                                  |
| Boolean   | NewDHCPRelay              | 1                                                  |
| String    | NewMinAddress             | `192.168.172.2`                                    |
| String    | NewMaxAddress             | `192.168.172.254`                                  |
| String    | NewReservedAddresses      |                                                    |
| Boolean   | NewDHCPServerEnable       | 0                                                  |
| String    | NewDNSServers             | `192.168.172.1`                                    |
| String    | NewDomainName             | (none)                                             |
| String    | NewIPRouters              | `192.168.172.1`                                    |
| String    | NewSubnetMask             | `255.255.255.0`                                    |

## Syntax
```powershell
Get-AvmLanManagementInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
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

Get-AvmLanManagementInfo @splatParameters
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

Get-AvmLanManagementInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmLanManagementInfo @splatParameters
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

Get-AvmLanManagementInfo @splatParameters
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

Get-AvmLanManagementInfo @splatParameters
```