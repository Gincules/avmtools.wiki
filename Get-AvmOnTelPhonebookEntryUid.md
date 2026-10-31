# Get-AvmOnTelPhonebookEntryUid
## Synopsis
Action: GetPhonebookEntryUID  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function gets a single telephone book entry from the specified book using the unique ID from the entry.  
<br />

**Input:**  
| Data type | Variable                  | Example or Description |
|-----------|---------------------------|------------------------|
| Uint      | NewPhonebookID            | 0 *(optional)*         |
| Uint      | NewPhonebookEntryUniqueID | 0 *(optional)*         |

<br />

**Output:**  
| Data type | Variable              | Example                                   |
|-----------|-----------------------|-------------------------------------------|
| String    | u                     | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |
| String    | NewPhonebookEntryData |                                           |

## Syntax
```powershell
Get-AvmOnTelPhonebookEntryUid
    [-Insecure]
    [-RemoteAccess]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewPhonebookID <Uint>]
    [-NewPhonebookEntryUniqueID <Uint>]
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
    NewPhonebookID = 0
    NewPhonebookEntryUniqueID = 0
}

Get-AvmOnTelPhonebookEntryUid @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPhonebookID = 0
    NewPhonebookEntryUniqueID = 0
}

Get-AvmOnTelPhonebookEntryUid @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewPhonebookID = 0
    NewPhonebookEntryUniqueID = 0
}

Get-AvmOnTelPhonebookEntryUid @splatParameters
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
    NewPhonebookID = 0
    NewPhonebookEntryUniqueID = 0
}

Get-AvmOnTelPhonebookEntryUid @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewPhonebookID = 0
    NewPhonebookEntryUniqueID = 0
}

Get-AvmOnTelPhonebookEntryUid @splatParameters
```
