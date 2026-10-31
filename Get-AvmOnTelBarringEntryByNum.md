# Get-AvmOnTelBarringEntryByNum
## Synopsis
Action: GetCallBarringEntryByNum  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function returns a call barring entry by its number. If the number exists in the internal phonebook but not in the specific call barring phonebook, error code 714 is returned.  
<br />

**Input:**  
| Data type | Variable  | Example or Description   |
|-----------|-----------|--------------------------|
| String    | NewNumber | +4930123456 *(optional)* |

<br />

**Output:**  
| Data type | Variable              | Example                                   |
|-----------|-----------------------|-------------------------------------------|
| String    | u                     | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |
| String    | NewPhonebookEntryData |                                           |

## Syntax
```powershell
Get-AvmOnTelBarringEntryByNum
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewNumber <String>]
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
    NewNumber = "+4930123456"
}

Get-AvmOnTelBarringEntryByNum @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewNumber = "+4930123456"
}

Get-AvmOnTelBarringEntryByNum @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewNumber = "+4930123456"
}

Get-AvmOnTelBarringEntryByNum @splatParameters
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
    NewNumber = "+4930123456"
}

Get-AvmOnTelBarringEntryByNum @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewNumber = "+4930123456"
}

Get-AvmOnTelBarringEntryByNum @splatParameters
```
