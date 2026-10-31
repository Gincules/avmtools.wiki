**This project is not associated with AVM GmbH**

# Welcome to avmtools!
avmtools is a command-line based PowerShell module to query and configure your FRITZ!Box using TR-064 standard web requests.  
Since version 4.0.0 the module covers every TR-064 service documented by AVM (37 services, 368 functions).

Start with [Getting started](Getting-started), then have a look at [Using avmtools](Using-avmtools) for connection options, Wi-Fi instances (`-WlanInstance`) and second-factor authentication (`-Token`).

## ⚠️ Disclaimer
Large parts of this module and this documentation were generated and reviewed with AI assistance (GitHub Copilot). The functions were cross-checked against AVM's TR-064 specification, but **not every function has been exercised against a live FRITZ!Box**. Use the module at your own risk, especially in production environments.

The authors accept **no liability** for any damage, data loss, misconfiguration or malfunction of your devices caused by using this module. Always keep a backup of your FRITZ!Box configuration (see [[Get-AvmDeviceConfigFile]]) before applying changes. Please report anything that misbehaves on your device via a [GitHub issue](https://github.com/chikenborgir/avmtools/issues).

## Legend
| Emoji | Required right                                  |
|:-----:|-------------------------------------------------|
| 🔧    | (C) Configuration                               |
| ⚙️    | (A) restricted configuration for applications   |
| ☎️    | (P) Phone contents and phone configuration      |
| 🖴    | (N) NAS contents and NAS configuration          |
| 🏠    | (H) Home automation contents and configuration  |
| −     | No rights required (login required from remote) |

Functions whose TR-064 action AVM has marked as obsolete carry a 🚫 **Deprecated** note at the top of their description and print a warning when called.
