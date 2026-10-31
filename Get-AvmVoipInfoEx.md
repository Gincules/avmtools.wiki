# Get-AvmVoipInfoEx
## Synopsis
Action: GetInfoEx  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function returns information (extended).  
<br />

**Output:**  
| Data type | Variable                               | Example                                                            |
|-----------|----------------------------------------|--------------------------------------------------------------------|
| String    | u                                      | urn:dslforum-org:service:X_VoIP:1                                  |
| Ushort    | NewVoIPNumberMinChars                  | 1                                                                  |
| Ushort    | NewVoIPNumberMaxChars                  | 128                                                                |
| String    | NewVoIPNumberAllowedChars              | 0123456789+                                                        |
| Ushort    | NewVoIPUsernameMinChars                | 4                                                                  |
| Ushort    | NewVoIPUsernameMaxChars                | 128                                                                |
| String    | NewVoIPUsernameAllowedChars            | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._  |
| Ushort    | NewVoIPPasswordMinChars                | 3                                                                  |
| Ushort    | NewVoIPPasswordMaxChars                | 64                                                                 |
| String    | NewVoIPPasswordAllowedChars            | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._  |
| Ushort    | NewVoIPRegistrarMinChars               | 1                                                                  |
| Ushort    | NewVoIPRegistrarMaxChars               | 64                                                                 |
| String    | NewVoIPRegistrarAllowedChars           | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._  |
| Ushort    | NewVoIPSTUNServerMinChars              | 0                                                                  |
| Ushort    | NewVoIPSTUNServerMaxChars              | 255                                                                |
| String    | NewVoIPSTUNServerAllowedChars          | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._: |
| Ushort    | NewX_AVM-DE_ClientUsernameMinChars     | 4                                                                  |
| Ushort    | NewX_AVM-DE_ClientUsernameMaxChars     | 64                                                                 |
| String    | NewX_AVM-DE_ClientUsernameAllowedChars | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._  |
| Ushort    | NewX_AVM-DE_ClientPasswordMinChars     | 8                                                                  |
| Ushort    | NewX_AVM-DE_ClientPasswordMaxChars     | 64                                                                 |
| String    | NewX_AVM-DE_ClientPasswordAllowedChars | 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-._  |

## Syntax
```powershell
Get-AvmVoipInfoEx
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

Get-AvmVoipInfoEx @splatParameters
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

Get-AvmVoipInfoEx @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmVoipInfoEx @splatParameters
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

Get-AvmVoipInfoEx @splatParameters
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

Get-AvmVoipInfoEx @splatParameters
```
