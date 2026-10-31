## Remote access
All functions accept the switch `-RemoteAccess` (alias `-r`). When set, the TR-064 control URL is prefixed with `/tr064`, which is the path the FRITZ!Box exposes through its MyFRITZ! / remote access port.

### Prerequisites
* **Access from the internet** must be enabled for the API user (see [Getting started](Getting-started))
* A MyFRITZ! account must be configured on the FRITZ!Box
* Use the port configured under **Internet** => **Permit Access** => **FRITZ!Box Services** instead of 49000 / 49443

```powershell
$splatParameters = @{
    RemoteAccess = $true
    Url = "https://myfritzaddress12.myfritz.net"
    Port = 443
    Credential = $Credential
}

Get-AvmDeviceInfo @splatParameters
```

### Limitations
* Remote access is HTTPS only. `-Insecure` merely allows sending credentials over plain http (`Invoke-RestMethod -AllowUnencryptedAuthentication`) and is not needed for remote access
* Each function page states under **Remote access** whether the action can be used remotely
* Actions that require a second factor (UPnP error 866) also need `-Token`, see [Using avmtools](Using-avmtools)