# Set-AvmWlanBasBeaconSecProperty
## Synopsis
Action: SetBasBeaconSecurityProperties  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: 🚫  
Remote access: ✅  
Required rights: 🔧

## Description
This function always returns 401 (invalid action), since WEP is deprecated.  
<br />

**Input:**  
| Data type | Variable                   | Example or Description |
|-----------|----------------------------|------------------------|
| String    | NewBasicEncryptionModes    | None                   |
| String    | NewBasicAuthenticationMode | None                   |

<br />

**Output:**  
| Data type | Variable | Example                                      |
|-----------|----------|----------------------------------------------|
| String    | u        | urn:dslforum-org:service:WLANConfiguration:1 |

## Syntax
```powershell
Set-AvmWlanBasBeaconSecProperty
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewBasicEncryptionModes <String>]
    [-NewBasicAuthenticationMode <String>]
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
    NewBasicEncryptionModes = "none"
    NewBasicAuthenticationMode = "none"
}

Set-AvmWlanBasBeaconSecProperty @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewBasicEncryptionModes = "none"
    NewBasicAuthenticationMode = "none"
}

Set-AvmWlanBasBeaconSecProperty @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewBasicEncryptionModes = "none"
    NewBasicAuthenticationMode = "none"
}

Set-AvmWlanBasBeaconSecProperty @splatParameters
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
    NewBasicEncryptionModes = "none"
    NewBasicAuthenticationMode = "none"
}

Set-AvmWlanBasBeaconSecProperty @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewBasicEncryptionModes = "none"
    NewBasicAuthenticationMode = "none"
}

Set-AvmWlanBasBeaconSecProperty @splatParameters
```