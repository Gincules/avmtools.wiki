# Reset-AvmEvent
## Synopsis
Action: ResetEvent  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: 🚫  
Required rights: 🔧

## Description
This function reset an event specified by a event ID. If more than one event with the same ID exist, only one event is reset.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable   | Example or Description |
|-----------|------------|------------------------|
| Uint      | NewEventId | 0, 300, 500, 501, 502  |

<br />

**Output:**  
| Data type | Variable | Example                                      |
|-----------|----------|----------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_AppSetup:1 |

## Syntax
```powershell
Reset-AvmEvent
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewEventId <Uint>]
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
    NewEventId = 501
}

Reset-AvmEvent @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewEventId = 501
}

Reset-AvmEvent @splatParameters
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
    NewEventId = 501
}

Reset-AvmEvent @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewEventId = 501
}

Reset-AvmEvent @splatParameters
```