# Set-AvmOnTelPhonebookEntry
## Synopsis
Action: SetPhonebookEntry  
Available on: ✅ FRITZ!Box / 🚫 FRITZ!Repeater  
Remote access: ✅  
Required rights: ☎️

## Description
This function adds a new or change an existing entry in a telephone book. Add new entry: - set phonebook ID and an empty value for PhonebookEntryID and XML entry data structure (without the unique ID tag) Change existing entry: - set phonebook ID an entry ID and XML entry data (without the unique ID tag) - set phonebook ID and an empty value for PhonebookEntryID and XML entry data structure with the unique ID tag (e.g. <uniqueid>28</uniqueid>) Changes to online phonebooks are not allowed. Use the <imageURL> value provided by GetPhonebookEntry or GetPhonebookEntryUID. Changing the value of <imageURL> is not supported by this action.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable              | Example or Description |
|-----------|-----------------------|------------------------|
| Uint      | NewPhonebookID        | 0 *(optional)*         |
| Uint      | NewPhonebookEntryID   | 0 *(optional)*         |
| String    | NewPhonebookEntryData | Example *(optional)*   |

<br />

**Output:**  
| Data type | Variable | Example                                   |
|-----------|----------|-------------------------------------------|
| String    | u        | urn:dslforum-org:service:X_AVM-DE_OnTel:1 |

## Syntax
```powershell
Set-AvmOnTelPhonebookEntry
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewPhonebookID <Uint>]
    [-NewPhonebookEntryID <Uint>]
    [-NewPhonebookEntryData <String>]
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
    NewPhonebookEntryID = 0
    NewPhonebookEntryData = "Example"
}

Set-AvmOnTelPhonebookEntry @splatParameters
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
    NewPhonebookEntryID = 0
    NewPhonebookEntryData = "Example"
}

Set-AvmOnTelPhonebookEntry @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewPhonebookID = 0
    NewPhonebookEntryID = 0
    NewPhonebookEntryData = "Example"
}

Set-AvmOnTelPhonebookEntry @splatParameters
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
    NewPhonebookEntryID = 0
    NewPhonebookEntryData = "Example"
}

Set-AvmOnTelPhonebookEntry @splatParameters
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
    NewPhonebookEntryID = 0
    NewPhonebookEntryData = "Example"
}

Set-AvmOnTelPhonebookEntry @splatParameters
```

### Example 4
This example describes how to run the command with a second factor when the FRITZ!Box answers with UPnP error 866 (second factor required).
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewPhonebookID = 0
    NewPhonebookEntryID = 0
    NewPhonebookEntryData = "Example"
}

$Auth = Set-AvmAuthConfig -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -NewAction start
# confirm on the FRITZ!Box as described in $Auth.NewMethods, then poll until NewState is 'authenticated'
Get-AvmAuthState -Url $splatParameters.Url -Port $splatParameters.Port -Credential $Credential -Token $Auth.NewToken

Set-AvmOnTelPhonebookEntry @splatParameters -Token $Auth.NewToken
```
