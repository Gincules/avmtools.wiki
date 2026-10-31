# Get-AvmVoipPhonePort
## Synopsis
Action: X_AVM-DE_GetPhonePort  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function returns phone name by index (1 ... n) usable for X_AVM-DE_SetDialConfig. Usable phone ports are: � analog phone ports, � ISDN phones, � DECT phones. SIP IP phones are not usable for X_AVM-DE_SetDialConfig.  
<br />

**Input:**  
| Data type | Variable | Example or Description |
|-----------|----------|------------------------|
| String    | NewIndex | `0-based index`        |

<br />

**Output:**  
| Data type | Variable              | Example                           |
|-----------|-----------------------|-----------------------------------|
| String    | u                     | urn:dslforum-org:service:X_VoIP:1 |
| String    | NewX_AVM-DE_PhoneName |                                   |

## Syntax
```powershell
Get-AvmVoipPhonePort
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewIndex <String>]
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
    NewIndex = "0"
}

Get-AvmVoipPhonePort @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipPhonePort @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipPhonePort @splatParameters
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
    NewIndex = "0"
}

Get-AvmVoipPhonePort @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewIndex = "0"
}

Get-AvmVoipPhonePort @splatParameters
```
