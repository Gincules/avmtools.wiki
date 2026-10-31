# Switch-AvmHomeautoDevice
## Synopsis
Action: SetSwitch  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧 / 🏠

## Description
This function switches the state of a smart plug (not heaters!).  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type   | Variable       | Example or Description  |
|-------------|----------------|-------------------------|
| String      | NewAIN         |                         |
| SwStateEnum | NewSwitchState | OFF,ON,TOGGLE           |

<br />

**Output:**  
| Data type | Variable      | Example                                      |
|-----------|---------------|----------------------------------------------|
| String    | u             | urn:dslforum-org:service:X_AVM-DE_Homeauto:1 |

## Syntax
```powershell
Switch-AvmHomeautoDevice
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewAIN <String>]
    [-NewSwitchState <SwStateEnum>]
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
    NewAIN = "12345 1234567"
    NewSwitchState = "OFF"
}

Switch-AvmHomeautoDevice @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewAIN = "12345 1234567"
    NewSwitchState = "OFF"
}

Switch-AvmHomeautoDevice @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewAIN = "12345 1234567"
    NewSwitchState = "OFF"
}

Switch-AvmHomeautoDevice @splatParameters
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
    NewAIN = "12345 1234567"
    NewSwitchState = "OFF"
}

Switch-AvmHomeautoDevice @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewAIN = "12345 1234567"
    NewSwitchState = "OFF"
}

Switch-AvmHomeautoDevice @splatParameters
```