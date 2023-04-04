# Get-AvmSpeedtestInfo
## Synopsis
Action: GetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: 🚫  
Required rights: 🔧

## Description
This function returns  
<br />

**Output:**  
| Data type | Variable             | Example                                       |
|-----------|----------------------|-----------------------------------------------|
| String    | u                    | urn:dslforum-org:service:X_AVM-DE_Speedtest:1 |
| Boolean   | NewEnableTcp         | 0                                             |
| Boolean   | NewEnableUdp         | 0                                             |
| Boolean   | NewEnableUdpBidirect | 0                                             |
| Boolean   | NewWANEnableTcp      | 0                                             |
| Boolean   | NewWANEnableUdp      | 0                                             |
| Uint      | NewPortTcp           | 4711                                          |
| Uint      | NewPortUdp           | 4711                                          |
| Uint      | NewPortUdpBidirect   | 4712                                          |

## Syntax
```powershell
Get-AvmSpeedtestInfo
    [-Insecure]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
```
## Examples
### Example 1
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
}

Get-AvmSpeedtestInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmSpeedtestInfo @splatParameters
```

### Example 2
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
}

Get-AvmSpeedtestInfo @splatParameters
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

Get-AvmSpeedtestInfo @splatParameters
```