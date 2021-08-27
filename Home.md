# Introduction

The PSStreamLogger can receive data written into PowerShell Output Streams from PowerShell scripts and/or modules and can write it into log targets like for example a plain text log file.

Data can be written into streams like this:

```powershell
Write-Error "Error message"
Write-Warning "Warning message"
Write-Information "Information message"
Write-Debug "Debug message"
Write-Verbose "Verbose message"

# Writing to the default success stream
Write-Output "Success message"
"Success message" # Same as Write-Output
```

Now let's say you have the following script `hello-streams.ps1`:

```powershell
Write-Warning "hello"
Write-Error "hello"
Write-Output "hi"
```

If you execute this script in the console you will get output written to the console similar to this:

```
WARNING: hello
Write-Error: hello
hi
```

Now you could use PowerShell built-in functionality to redirect streams into a plain text file like this for example:

```powershell
.\hello-streams.ps1 *>&1 > "hello-streams.txt"
```  

Which will result in having the output written into the text file rarther then the console. This functionality can be used to write log files.

But wait 🤔 why should you need the PSStreamLogger then?

# Why use the PSStreamLogger?

The PSStreamLogger:

* Enriches the data records with timestamps which may be important for log files to know when something happened or how long it took.
* Enriches the output with additional information from the stream records that is not written into the output when using the built-in stream redirection functionality.
* Allows you to easily write data to multiple log targets like plain text log files, the Windows EventLog and the console.

# PowerShell Output Streams and Stream Redirection

If you want to learn about PowerShell Output Streams, what they are and how they are being used, have a look at [about_Output_Streams](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_output_streams).

And to learn about Stream Redirection have a look at [about_Redirection](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection)