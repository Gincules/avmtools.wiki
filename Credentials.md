### Credential file
I also recommend to create a credential file to automate your commands  
  
![PowerShell Credentials](https://github.com/Gincules/avmtools/blob/main/.documenation/img/en_configuration_credentials.png?raw=true)  
``` powershell
$Credential = Get-Credential
$Credential | Export-Clixml -Path "${env:APPDATA}\PScred\avmtools-credential.xml"
```
[Read-More](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/add-credentials-to-powershell-functions)
  
  

### Password file
Some functions require a SecureString as parameter, here is how you create a password file:
``` powershell
$SecurePassword = Read-Host -AsSecureString
$Encrypted = ConvertFrom-SecureString -SecureString $SecurePassword 
$Encrypted | Out-File -FilePath "${env:APPDATA}\PScred\function-password.txt"
```
[Read-More](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/convertto-securestring)