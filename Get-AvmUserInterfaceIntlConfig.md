# Get-AvmUserInterfaceIntlConfig
## Synopsis
Action: X_AVM-DE_GetInternationalConfig  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Status: ✅  
Remote access: ✅  
Required rights: 🔧

## Description
This function returns the UI language settings.  
<br />

**Output:**  
| Data type | Variable                 | Example                                         |
|-----------|--------------------------|-------------------------------------------------|
| String    | u                        | urn:dslforum-org:service:UserInterface:1        |
| String    | NewX_AVM-DE_Language     | en                                              |
| String    | NewX_AVM-DE_Country      | 049                                             |
| String    | NewX_AVM-DE_Annex        |                                                 |
| String    | NewX_AVM-DE_LanguageList | de,en,es,fr,it,pl                               |
| String    | NewX_AVM-DE_CountryList  | `Switzerland,Country-047,Germany,Other country` |
| String    | NewX_AVM-DE_AnnexList    |                                                 |

## Syntax
```powershell
Get-AvmUserInterfaceIntlConfig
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

Get-AvmUserInterfaceIntlConfig @splatParameters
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

Get-AvmUserInterfaceIntlConfig @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
}

Get-AvmUserInterfaceIntlConfig @splatParameters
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

Get-AvmUserInterfaceIntlConfig @splatParameters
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

Get-AvmUserInterfaceIntlConfig @splatParameters
```