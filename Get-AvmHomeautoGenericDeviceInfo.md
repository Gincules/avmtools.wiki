# Get-AvmHomeautoGenericDeviceInfo
## Synopsis
Action: GetGenericDeviceInfos  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / 🏠

## Description
This function returns values/states for action parameters for devices by index.  
When a smart home group is requested, the DeviceName represents the name of the group. When a virtual device (groups or templates) are requested the ProductName is set to "Group" or "Template".  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| UShort    | NewIndex | 0                      |

<br />

**Output:**  
| Data type   | Variable                  | Example                                      |
|-------------|---------------------------|----------------------------------------------|
| String      | u                         | urn:dslforum-org:service:X_AVM-DE_Homeauto:1 |
| String      | NewAIN                    | 12345 1234567                                |
| Ushort      | NewDeviceId               | 20                                           |
| Ushort      | NewFunctionBitMask        | 320                                          |
| String      | NewFirmwareVersion        | 03.54                                        |
| String      | NewManufacturer           | AVM                                          |
| String      | NewProductName            | Comet DECT                                   |
| String      | NewDeviceName             | Heater Bathroom                              |
| PresentEnum | NewPresent                | CONNECTED                                    |
| EnabledEnum | NewMultimeterIsEnabled    | DISABLED                                     |
| ValidEnum   | NewMultimeterIsValid      | INVALID                                      |
| Uint        | NewMultimeterPower        | 0                                            |
| Uint        | NewMultimeterEnergy       | 0                                            |
| EnabledEnum | NewTemperatureIsEnabled   | ENABLED                                      |
| ValidEnum   | NewTemperatureIsValid     | VALID                                        |
| Int         | NewTemperatureCelsius     | 170                                          |
| Int         | NewTemperatureOffset      | 0                                            |
| EnabledEnum | NewSwitchIsEnabled        | DISABLED                                     |
| ValidEnum   | NewSwitchIsValid          | INVALID                                      |
| SwStateEnum | NewSwitchState            | OFF                                          |
| SwModeEnum  | NewSwitchMode             | AUTO                                         |
| Boolean     | NewSwitchLock             | 0                                            |
| EnabledEnum | NewHkrIsEnabled           | ENABLED                                      |
| ValidEnum   | NewHkrIsValid             | VALID                                        |
| Int         | NewHkrIsTemperature       | 170                                          |
| VentilEnum  | NewHkrSetVentilStatus     | CLOSED                                       |
| Int         | NewHkrSetTemperature      | 0                                            |
| VentilEnum  | NewHkrReduceVentilStatus  | CLOSED                                       |
| Int         | NewHkrReduceTemperature   | 0                                            |
| VentilEnum  | NewHkrComfortVentilStatus | TEMP                                         |
| Int         | NewHkrComfortTemperature  | 215                                          |

## Syntax
```powershell
Get-AvmHomeautoGenericDeviceInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIndex <Ushort>]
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
    NewIndex = 0
}

Get-AvmHomeautoGenericDeviceInfo @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIndex = 0
}

Get-AvmHomeautoGenericDeviceInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIndex = 0
}

Get-AvmHomeautoGenericDeviceInfo @splatParameters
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
    NewIndex = 0
}

Get-AvmHomeautoGenericDeviceInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIndex = 0
}

Get-AvmHomeautoGenericDeviceInfo @splatParameters
```