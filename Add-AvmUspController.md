# Add-AvmUspController
## Synopsis
Action: AddUSPController  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function adds a new USP controller and returns the Index of it.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable                 | Example or Description                           |
|--------------|--------------------------|--------------------------------------------------|
| Byte         | NewEnable                | `1 = enabled, 0 = disabled`                      |
| String       | NewEndpointID            | Example                                          |
| String       | NewMTP                   | `one of: websocket, mqtt`                        |
| String       | NewHostname              | example.com                                      |
| String       | NewPath                  | Example *(optional)*                             |
| Ushort       | NewPort                  | 21                                               |
| Byte         | NewUseTLS                | `1 = enabled, 0 = disabled`                      |
| String       | NewMQTTControllerTopic   | Example *(optional)*                             |
| String       | NewMQTTResponseTopic     | Example *(optional)*                             |
| String       | NewMQTTClientID          | Example *(optional)*                             |
| Byte         | NewAccessRightSmarthome  | `1 = enabled, 0 = disabled` *(optional)*         |
| Byte         | NewAccessRightMesh       | `1 = enabled, 0 = disabled` *(optional)*         |
| Byte         | NewAccessRightInternet   | `1 = enabled, 0 = disabled` *(optional)*         |
| Byte         | NewAccessRightSystem     | `1 = enabled, 0 = disabled` *(optional)*         |
| Byte         | NewAccessRightController | `1 = enabled, 0 = disabled` *(optional)*         |
| Byte         | NewAccessRightWiFi       | `1 = enabled, 0 = disabled` *(optional)*         |
| Byte         | NewAccessRightVoIP       | `1 = enabled, 0 = disabled` *(optional)*         |
| String       | NewUsername              | apiuser *(optional)*                             |
| SecureString | NewPassword              | `SecureString, see [[Credentials]]` *(optional)* |

<br />

**Output:**  
| Data type | Variable | Example                                           |
|-----------|----------|---------------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_USPController:1 |
| Uint      | NewIndex | 0                                                 |

## Syntax
```powershell
Add-AvmUspController
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewEnable <Byte>]
    [-NewEndpointID <String>]
    [-NewMTP <String>]
    [-NewHostname <String>]
    [-NewPath <String>]
    [-NewPort <Ushort>]
    [-NewUseTLS <Byte>]
    [-NewMQTTControllerTopic <String>]
    [-NewMQTTResponseTopic <String>]
    [-NewMQTTClientID <String>]
    [-NewAccessRightSmarthome <Byte>]
    [-NewAccessRightMesh <Byte>]
    [-NewAccessRightInternet <Byte>]
    [-NewAccessRightSystem <Byte>]
    [-NewAccessRightController <Byte>]
    [-NewAccessRightWiFi <Byte>]
    [-NewAccessRightVoIP <Byte>]
    [-NewUsername <String>]
    [-NewPassword <SecureString>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewEnable = 1
    NewEndpointID = "Example"
    NewMTP = "websocket"
    NewHostname = "example.com"
    NewPath = "Example"
    NewPort = 21
    NewUseTLS = 1
    NewMQTTControllerTopic = "Example"
    NewMQTTResponseTopic = "Example"
    NewMQTTClientID = "Example"
    NewAccessRightSmarthome = 1
    NewAccessRightMesh = 1
    NewAccessRightInternet = 1
    NewAccessRightSystem = 1
    NewAccessRightController = 1
    NewAccessRightWiFi = 1
    NewAccessRightVoIP = 1
    NewUsername = "apiuser"
    NewPassword = $NewPassword
}

Add-AvmUspController @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewEnable = 1
    NewEndpointID = "Example"
    NewMTP = "websocket"
    NewHostname = "example.com"
    NewPath = "Example"
    NewPort = 21
    NewUseTLS = 1
    NewMQTTControllerTopic = "Example"
    NewMQTTResponseTopic = "Example"
    NewMQTTClientID = "Example"
    NewAccessRightSmarthome = 1
    NewAccessRightMesh = 1
    NewAccessRightInternet = 1
    NewAccessRightSystem = 1
    NewAccessRightController = 1
    NewAccessRightWiFi = 1
    NewAccessRightVoIP = 1
    NewUsername = "apiuser"
    NewPassword = $NewPassword
}

Add-AvmUspController @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewEnable = 1
    NewEndpointID = "Example"
    NewMTP = "websocket"
    NewHostname = "example.com"
    NewPath = "Example"
    NewPort = 21
    NewUseTLS = 1
    NewMQTTControllerTopic = "Example"
    NewMQTTResponseTopic = "Example"
    NewMQTTClientID = "Example"
    NewAccessRightSmarthome = 1
    NewAccessRightMesh = 1
    NewAccessRightInternet = 1
    NewAccessRightSystem = 1
    NewAccessRightController = 1
    NewAccessRightWiFi = 1
    NewAccessRightVoIP = 1
    NewUsername = "apiuser"
    NewPassword = $NewPassword
}

Add-AvmUspController @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewEnable = 1
    NewEndpointID = "Example"
    NewMTP = "websocket"
    NewHostname = "example.com"
    NewPath = "Example"
    NewPort = 21
    NewUseTLS = 1
    NewMQTTControllerTopic = "Example"
    NewMQTTResponseTopic = "Example"
    NewMQTTClientID = "Example"
    NewAccessRightSmarthome = 1
    NewAccessRightMesh = 1
    NewAccessRightInternet = 1
    NewAccessRightSystem = 1
    NewAccessRightController = 1
    NewAccessRightWiFi = 1
    NewAccessRightVoIP = 1
    NewUsername = "apiuser"
    NewPassword = $NewPassword
}

Add-AvmUspController @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewEnable = 1
    NewEndpointID = "Example"
    NewMTP = "websocket"
    NewHostname = "example.com"
    NewPath = "Example"
    NewPort = 21
    NewUseTLS = 1
    NewMQTTControllerTopic = "Example"
    NewMQTTResponseTopic = "Example"
    NewMQTTClientID = "Example"
    NewAccessRightSmarthome = 1
    NewAccessRightMesh = 1
    NewAccessRightInternet = 1
    NewAccessRightSystem = 1
    NewAccessRightController = 1
    NewAccessRightWiFi = 1
    NewAccessRightVoIP = 1
    NewUsername = "apiuser"
    NewPassword = $NewPassword
}

Add-AvmUspController @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPassword = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewEnable = 1
    NewEndpointID = "Example"
    NewMTP = "websocket"
    NewHostname = "example.com"
    NewPath = "Example"
    NewPort = 21
    NewUseTLS = 1
    NewMQTTControllerTopic = "Example"
    NewMQTTResponseTopic = "Example"
    NewMQTTClientID = "Example"
    NewAccessRightSmarthome = 1
    NewAccessRightMesh = 1
    NewAccessRightInternet = 1
    NewAccessRightSystem = 1
    NewAccessRightController = 1
    NewAccessRightWiFi = 1
    NewAccessRightVoIP = 1
    NewUsername = "apiuser"
    NewPassword = $NewPassword
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Add-AvmUspController @splatParameters -Token $Auth.NewToken
```
