# Get-AvmOnTelDeflectionById
## Synopsis
Action: GetDeflection  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function gets the parameter for a deflection entry. DeflectionID is in the range of 0 .. NumberOfDeflections-1.  
<br />

**Input:**  
| Data type | Variable        | Example or Description |
|-----------|-----------------|------------------------|
| Ushort    | NewDeflectionId | 0                      |

<br />

**Output:**  
| Data type | Variable              | Example                                   |
|-----------|-----------------------|-------------------------------------------|
| String    | u                     | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |
| Boolean   | NewEnable             | 0                                         |
| String    | NewType               | unknown                                   |
| String    | NewNumber             |                                           |
| String    | NewDeflectionToNumber |                                           |
| String    | NewMode               | eUnknown                                  |
| String    | NewOutgoing           |                                           |
| Ushort    | NewPhonebookID        | 0                                         |

## Syntax
```powershell
Get-AvmOnTelDeflectionById
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewDeflectionId <Ushort>]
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
    NewDeflectionId = 0
}

Get-AvmOnTelDeflectionById @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewDeflectionId = 0
}

Get-AvmOnTelDeflectionById @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewDeflectionId = 0
}

Get-AvmOnTelDeflectionById @splatParameters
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
    NewDeflectionId = 0
}

Get-AvmOnTelDeflectionById @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewDeflectionId = 0
}

Get-AvmOnTelDeflectionById @splatParameters
```
