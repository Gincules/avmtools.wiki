## Using avmtools
Here are some examples how you can use command **Get-AvmDeviceSecurityPort** in your PowerShell scripts  
  
Import your credential file

```powershell
[PSCredential]$Credential = Import-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"

# Import avmtools module
Try {
     Import-Module avmtools
} Catch {
     Write-Output "Unable to import module avmtools."
     exit 1
}
```
  

### Use MyFritz connection (recommended - not all commands supported)  
Make sure to use the configured MyFritz port instead of 49000 or 49443

```powershell
# Parameters splatted for readability
$splatParameters = @{
     RemoteAccess = $true
     Url = "https://myfritzaddress12.myfritz.net"
     Port = 12345
     Credential = $Credential
}
Get-AvmDeviceSecurityPort @splatParameters
```
  

### Use secure connection with valid certificate and https - default TR-064 port for https is 49443

```powershell
Get-AvmDeviceSecurityPort -Url "https://fritz.box" -Port 49443 -Credential $Credential
Get-AvmDeviceSecurityPort -Url "https://192.168.178.1" -Port 49443 -Credential $Credential
```
  

### Use insecure connection over http - default TR-064 port for http is 49000

```powershell
Get-AvmDeviceSecurityPort -Insecure -Url "http://fritz.box" -Port 49000 -Credential $Credential
Get-AvmDeviceSecurityPort -Insecure -Url "http://192.168.178.1" -Port 49000 -Credential $Credential
```
  

### Select the Wi-Fi network (`-WlanInstance`)
All `*-AvmWlan*` functions accept `-WlanInstance` (alias `-w`) to address one of the three WLAN configurations. The default is `1`.

| Value | Network         |
|:-----:|-----------------|
| 1     | 2.4 GHz         |
| 2     | 5 GHz           |
| 3     | Guest network   |

```powershell
Get-AvmWlanSsid -Url "https://fritz.box" -Port 49443 -Credential $Credential -WlanInstance 2
```
  

### Second-factor authentication (`-Token`)
When two-factor authentication is enabled on the FRITZ!Box, security relevant actions answer with UPnP error **866** (second factor required). Every state-changing function therefore accepts an optional `-Token` (alias `-t`). The token is sent as `<avm:token>` in the SOAP header and is ignored by actions that do not require it.

```powershell
$splatParameters = @{
    Url = "https://fritz.box"
    Port = 49443
    Credential = $Credential
}

# 1. start the second-factor flow, the response contains the token and the confirmation methods
$Auth = Set-AvmAuthConfig @splatParameters -NewAction start
$Auth.NewToken     # token to send with the next call
$Auth.NewMethods   # e.g. press a button on the box or dial a DTMF code

# 2. confirm on the FRITZ!Box, then poll until NewState is 'authenticated'
Get-AvmAuthState @splatParameters -Token $Auth.NewToken

# 3. repeat the original call with the token
Set-AvmWlanEnable @splatParameters -NewEnable 1 -Token $Auth.NewToken
```
See [[Set-AvmAuthConfig]] and [[Get-AvmAuthState]] for details.