# Set-AvmMobilePuk
## Synopsis
Action: SetPUK  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ⚙️

## Description
This function sets SIM card PUK and PIN. The status has to be "factory default", "unconfigured" or "enter PUK", which appears after using all PIN tries (PINFailureCount = 0). The entered PIN will overwrite the existing PIN. Success can be checked with GetInfo.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type    | Variable | Example or Description              |
|--------------|----------|-------------------------------------|
| SecureString | NewPUK   | `SecureString, see [[Credentials]]` |
| SecureString | NewIPIN  | `SecureString, see [[Credentials]]` |

<br />

**Output:**  
| Data type | Variable | Example                                                 |
|-----------|----------|---------------------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_WANMobileConnection:1 |

## Syntax
```powershell
Set-AvmMobilePuk
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewPUK <SecureString>]
    [-NewIPIN <SecureString>]
```
## Examples
### Example 1
This example describes how to run the command using a valid certificate and remote access.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPUK = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString
[SecureString]$NewIPIN = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
    NewPUK = $NewPUK
    NewIPIN = $NewIPIN
}

Set-AvmMobilePuk @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPUK = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString
[SecureString]$NewIPIN = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPUK = $NewPUK
    NewIPIN = $NewIPIN
}

Set-AvmMobilePuk @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPUK = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString
[SecureString]$NewIPIN = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewPUK = $NewPUK
    NewIPIN = $NewIPIN
}

Set-AvmMobilePuk @splatParameters
```

### Example 3
This example describes how to run the command using local connection without a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPUK = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString
[SecureString]$NewIPIN = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://fritz.box"
    Port = 49000
    Credential = $Credential
    NewPUK = $NewPUK
    NewIPIN = $NewIPIN
}

Set-AvmMobilePuk @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPUK = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString
[SecureString]$NewIPIN = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewPUK = $NewPUK
    NewIPIN = $NewIPIN
}

Set-AvmMobilePuk @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
[SecureString]$NewPUK = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString
[SecureString]$NewIPIN = Get-Content -Path "${env:APPDATA}\PScred\function-password.txt" | ConvertTo-SecureString

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPUK = $NewPUK
    NewIPIN = $NewIPIN
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Set-AvmMobilePuk @splatParameters -Token $Auth.NewToken
```
