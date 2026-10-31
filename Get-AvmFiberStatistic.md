# Get-AvmFiberStatistic
## Synopsis
Action: GetStatistics  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function returns the total fiber data statistics.  
<br />

**Output:**  
| Data type | Variable                | Example                                      |
|-----------|-------------------------|----------------------------------------------|
| String    | u                       | urn:dslforum-org:service:X_AVM-DE_WANFiber:1 |
| Uint      | NewBytesSent            | 0                                            |
| Uint      | NewBytesReceived        | 0                                            |
| Uint      | NewPacketsSent          | 0                                            |
| Uint      | NewPacketsReceived      | 0                                            |
| Uint      | NewPacketErrorsSent     | 0                                            |
| Uint      | NewPacketErrorsReceived | 0                                            |
| Uint      | NewPacketsMulticast     | 0                                            |
| Uint      | NewConnectionRateDown   | 0                                            |
| Uint      | NewConnectionRateUp     | 0                                            |
| Uint      | NewBestTrainState       | 0                                            |
| Uint      | NewResyncs              | 0                                            |
| Uint      | NewMinutesInShowtime    | 0                                            |

## Syntax
```powershell
Get-AvmFiberStatistic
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

Get-AvmFiberStatistic @splatParameters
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

Get-AvmFiberStatistic @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmFiberStatistic @splatParameters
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

Get-AvmFiberStatistic @splatParameters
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

Get-AvmFiberStatistic @splatParameters
```
