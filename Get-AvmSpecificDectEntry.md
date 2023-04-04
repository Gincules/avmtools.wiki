# Get-AvmSpecificDectEntry
## Synopsis
Action: GetSpecificDectEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧 / ⚙️ / ☎️ / 🏠

## Description
This function returns values/states for dect devices by ID.  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| String    | NewID    | 16                     |

<br />

**Output:**  
| Data type  | Variable            | Example                                  |
|------------|---------------------|------------------------------------------|
| String     | u                   | urn:dslforum-org:service:X_AVM-DE_Dect:1 |
| Boolean    | NewActive           | 1                                        |
| String     | NewName             | Wall Socket Livingroom                   |
| String     | NewModel            | FRITZ!DECT 200                           |
| Boolean    | NewUpdateAvailable  | 0                                        |
| UpdateEnum | NewUpdateSuccessful | unknown                                  |
| String     | NewUpdateInfo       |                                          |

## Syntax
```powershell
Get-AvmSpecificDectEntry
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewID <String>]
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
    NewID = "16"
}

Get-AvmSpecificDectEntry @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewID = "16"
}

Get-AvmSpecificDectEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewID = "16"
}

Get-AvmSpecificDectEntry @splatParameters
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
    NewID = "16"
}

Get-AvmSpecificDectEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewID = "16"
}

Get-AvmSpecificDectEntry @splatParameters
```