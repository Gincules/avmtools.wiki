# Get-AvmOnTelDectHandsetInfo
## Synopsis
Action: GetDECTHandsetInfo  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function returns DECT handset information.  
<br />

**Input:**  
| Data type | Variable  | Example or Description |
|-----------|-----------|------------------------|
| Ushort    | NewDectID | 0 *(optional)*         |

<br />

**Output:**  
| Data type | Variable       | Example                                   |
|-----------|----------------|-------------------------------------------|
| String    | u              | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |
| String    | NewHandsetName |                                           |
| Ushort    | NewPhonebookID | 0                                         |

## Syntax
```powershell
Get-AvmOnTelDectHandsetInfo
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewDectID <Ushort>]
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
    NewDectID = 0
}

Get-AvmOnTelDectHandsetInfo @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewDectID = 0
}

Get-AvmOnTelDectHandsetInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewDectID = 0
}

Get-AvmOnTelDectHandsetInfo @splatParameters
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
    NewDectID = 0
}

Get-AvmOnTelDectHandsetInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewDectID = 0
}

Get-AvmOnTelDectHandsetInfo @splatParameters
```
