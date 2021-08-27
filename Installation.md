# How to install the PSStreamLogger PowerShell Module?

## Download and Installation

1. Download the [latest release](https://github.com/romandres/PSStreamLogger-PSModule/releases) of the edition of the PSStreamLogger you want to install.
2. Unzip the contents into a new directory called `PSStreamLogger`.
3. If you want to be able to import the module by just using it's name `PSStreamLogger` move the directory to a PowerShell Module directory else you can skip this step and later import the module using it's full path.
3. On Windows it's possible the module's files get blocked so make sure to unblock the files before you try to load it.

## Import the Module

1. Open a new PowerShell session.
2. Test
   1. If you installed the module into a PowerShell Module Directory, type `Import-Module PSStreamLogger -PassThru` and confirm.
   1. If you did not install the module into a PowerShell Module Directory, type `Import-Module <PSStreamLoggerDirectory>\PSStreamLogger.psd1 -PassThru` and confirm.
3. The module should be imported and because uf the `-PassThru` parameter the console should print out some information about the imported module like the version.

🎉 You are now ready to use the PSStreamLogger!