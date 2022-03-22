# Which edition to use?

* Standard (**recommended edition**)  
The standard version of this module is based on .NET Standard 2.0 and will work on both PowerShell 7.x and Windows PowerShell 5.1. To use this version with Windows PowerShell 5.1 at least .NET Framework 4.7.2 must be installed.
* Full (Windows-only, based on the .NET Framework)  
This version of the module is based on .NET Framework 4.8 and will only work on Windows and Windows PowerShell 5.1. Only use this version if you need to log to the Windows EventLog using Windows PowerShell. Every other case, including logging to the Windows EventLog using PowerShell 7.x, works well with the standard version.

# Download and Installation

1. Download the [latest release](https://github.com/romandres/PSStreamLogger-PSModule/releases) of the edition of the PSStreamLogger you want to install.
2. Unzip the contents into a new directory called `PSStreamLogger`.
3. If you want to be able to import the module by just using it's name `PSStreamLogger` move the directory to a PowerShell Module directory else you can skip this step and later import the module using it's full path.
3. On Windows it's possible the module's files get blocked so make sure to unblock the files before you try to load it.

# Import the Module

1. Open a new PowerShell session.
2. Import the module.
   1. If you installed the module into a PowerShell Module Directory, type `Import-Module PSStreamLogger -PassThru` and confirm.
   1. If you did not install the module into a PowerShell Module Directory, type `Import-Module <PSStreamLoggerDirectory>\PSStreamLogger.psd1 -PassThru` and confirm.
3. The module should be imported and because uf the `-PassThru` parameter the console should print out some information about the imported module like the version.

🎉 You are now ready to use the PSStreamLogger!