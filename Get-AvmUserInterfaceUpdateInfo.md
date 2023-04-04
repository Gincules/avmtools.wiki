# Get-AvmUserInterfaceUpdateInfo
## Synopsis
Action: X_AVM-DE_GetInfo  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns UI update information.  
<br />

**Output:**  
| Data type | Variable                     | Example                                                                                |
|-----------|------------------------------|----------------------------------------------------------------------------------------|
| String    | u                            | urn:dslforum-org:service:UserInterface:1                                               |
| String    | NewX_AVM-DE_AutoUpdateMode   | all                                                                                    |
| DateTime  | NewX_AVM-DE_UpdateTime       | `2021-11-12T03:25:16+01:00`                                                            |
| String    | NewX_AVM-DE_LastFwVersion    | `148.07.28`                                                                            |
| String    | NewX_AVM-DE_LastInfoUrl      | `http://download.avm.de/fritzbox/fritzbox-6590-cable/deutschland/fritz.os/info_en.txt` |
| String    | NewX_AVM-DE_CurrentFwVersion | `148.07.29`                                                                            |
| String    | NewX_AVM-DE_UpdateSuccessful | succeeded                                                                              |

## Syntax
```powershell
Get-AvmUserInterfaceUpdateInfo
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

Get-AvmUserInterfaceUpdateInfo @splatParameters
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

Get-AvmUserInterfaceUpdateInfo @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmUserInterfaceUpdateInfo @splatParameters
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

Get-AvmUserInterfaceUpdateInfo @splatParameters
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

Get-AvmUserInterfaceUpdateInfo @splatParameters
```