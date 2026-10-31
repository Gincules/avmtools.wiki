# Get-AvmFiberInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns information about the optical device.  
<br />

**Output:**  
| Data type | Variable                       | Example                                      |
|-----------|--------------------------------|----------------------------------------------|
| String    | u                              | urn:dslforum-org:service:X_AVM-DE_WANFiber:1 |
| Int       | NewOpticalSignalLevel          | 0                                            |
| Int       | NewLowerOpticalThreshold       | 0                                            |
| Int       | NewUpperOpticalThreshold       | 0                                            |
| Int       | NewTransmitOpticalLevel        | 0                                            |
| Int       | NewLowerTransmitPowerThreshold | 0                                            |
| Int       | NewUpperTransmitPowerThreshold | 0                                            |
| String    | NewSFPVendor                   |                                              |
| String    | NewSFPPartNumber               |                                              |
| String    | NewSFPSerialNumber             |                                              |
| Int       | NewSFPType                     | 0                                            |
| Uint      | NewTXWaveLength                | 0                                            |
| String    | NewFiberMode                   |                                              |

## Syntax
```powershell
Get-AvmFiberInfo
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

Get-AvmFiberInfo @splatParameters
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

Get-AvmFiberInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmFiberInfo @splatParameters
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

Get-AvmFiberInfo @splatParameters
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

Get-AvmFiberInfo @splatParameters
```
