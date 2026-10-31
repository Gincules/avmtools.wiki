# Set-AvmDeviceProvisioningCode
## Synopsis
Action: SetProvisioningCode  
Available on: ✅ FRITZ!Box / ✅ FRITZ!Repeater  
Remote access: ✅  
Required rights: 🔧

## Description
This function sets device provisioning code.  
Supports second-factor authentication via `-Token` (alias `-t`), see [[Using-avmtools]].  
<br />

**Input:**  
| Data type | Variable            | Example or Description                                                 |
|-----------|---------------------|------------------------------------------------------------------------|
| String    | NewProvisioningCode | `empty or [0-9][0-9[0-9].[0-9][0-9[0-9].[0-9][0-9[0-9].[0-9][0-9[0-9]` |

<br />

**Output:**  
| Data type | Variable      | Example                               |
|-----------|---------------|---------------------------------------|
| String    | u             | urn:dslforum-org:service:DeviceInfo:1 |

## Syntax
```powershell
Set-AvmDeviceProvisioningCode
    [-Insecure]
    [-RemoteAccess]
    [-Token <String>]
    [-Url <String>]
    [-Port <Ushort>]
    [-Credential <PSCredential>]
    [-NewProvisioningCode <String>]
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
    NewProvisioningCode = "123.123.123.123"
}

Set-AvmDeviceProvisioningCode @splatParameters
```

### Example 2
This example describes how to run the command using local connection with a valid certificate.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
    NewProvisioningCode = "123.123.123.123"
}

Set-AvmDeviceProvisioningCode @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Url = "https://192.168.178.1"
    Port = 49443
    Credential = $Credential
    NewProvisioningCode = "123.123.123.123"
}

Set-AvmDeviceProvisioningCode @splatParameters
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
    NewProvisioningCode = "123.123.123.123"
}

Set-AvmDeviceProvisioningCode @splatParameters
```
IP address can be used instead of DNS name.
```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

$splatParameters = @{
    Insecure = $true
    Url = "http://192.168.178.1"
    Port = 49000
    Credential = $Credential
    NewProvisioningCode = "123.123.123.123"
}

Set-AvmDeviceProvisioningCode @splatParameters
```