# Set-AvmHomeautoDeviceName
## Synopsis
Action: SetDeviceName  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function allows to set the name of a smart home device (physical device, group or template).  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable      | Example or Description |
|-----------|---------------|------------------------|
| String    | NewAIN        | 12345 1234567          |
| String    | NewDeviceName | Heater Livingroom      |

<br />

**Output:**  
| Data type | Variable      | Example                                      |
|-----------|---------------|----------------------------------------------|
| String    | u             | urn:dslforum-org:service:X_AVM-DE_Homeauto:1 |

## Syntax
```powershell
Set-AvmHomeautoDeviceName
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewAIN <String>]
    [-NewDeviceName <String>]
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
    NewDeviceName = "Heater Livingroom"
}

Set-AvmHomeautoDeviceName @splatParameters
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
    NewDeviceName = "Heater Livingroom"
}

Set-AvmHomeautoDeviceName @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewAIN = "12345 1234567"
    NewDeviceName = "Heater Livingroom"
}

Set-AvmHomeautoDeviceName @splatParameters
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
    NewDeviceName = "Heater Livingroom"
}

Set-AvmHomeautoDeviceName @splatParameters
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
    NewDeviceName = "Heater Livingroom"
}

Set-AvmHomeautoDeviceName @splatParameters
```