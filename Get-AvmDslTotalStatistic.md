# Get-AvmDslTotalStatistic
## Synopsis
Action: GetStatisticsTotal  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns statistics total.  
<br />

**Output:**  
| Data type | Variable               | Example                                          |
|-----------|------------------------|--------------------------------------------------|
| String    | u                      | urn:dslforum-org:service:WANDSLInterfaceConfig:1 |
| Uint      | NewReceiveBlocks       | 0                                                |
| Uint      | NewTransmitBlocks      | 0                                                |
| Uint      | NewCellDelin           | 0                                                |
| Uint      | NewLinkRetrain         | 0                                                |
| Uint      | NewInitErrors          | 0                                                |
| Uint      | NewInitTimeouts        | 0                                                |
| Uint      | NewLossOfFraming       | 0                                                |
| Uint      | NewErroredSecs         | 0                                                |
| Uint      | NewSeverelyErroredSecs | 0                                                |
| Uint      | NewFECErrors           | 0                                                |
| Uint      | NewATUCFECErrors       | 0                                                |
| Uint      | NewHECErrors           | 0                                                |
| Uint      | NewATUCHECErrors       | 0                                                |
| Uint      | NewCRCErrors           | 0                                                |
| Uint      | NewATUCCRCErrors       | 0                                                |

## Syntax
```powershell
Get-AvmDslTotalStatistic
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

Get-AvmDslTotalStatistic @splatParameters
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

Get-AvmDslTotalStatistic @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmDslTotalStatistic @splatParameters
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

Get-AvmDslTotalStatistic @splatParameters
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

Get-AvmDslTotalStatistic @splatParameters
```
