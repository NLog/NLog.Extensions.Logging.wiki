![NLog](https://nlog-project.org/images/NLog.png)

## Welcome

- **NLog.Extensions.Logging** - Provides `AddNLog()` to register NLog as LoggingProvider for Microsoft.Extension.Loggging. And supports [NLog config in appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json).
- **NLog.Extensions.Hosting** - Provides `UseNLog()` to register NLog as LoggingProvider for Microsoft.Extension.Hosting. If running ASP.NET Core, then it is recommended to instead use [NLog.Web.AspNetCore](https://www.nuget.org/packages/NLog.Web.AspNetCore/)-nuget-package.

## Microsoft Logging and NLog Logging

- [NLog GetCurrentClassLogger and Microsoft ILogger](NLog-GetCurrentClassLogger-and-Microsoft-ILogger)
- [NLog properties with Microsoft Extension Logging](NLog-properties-with-Microsoft-Extension-Logging)
- [How to use structured logging](https://github.com/NLog/NLog/wiki/How-to-use-structured-logging)
- [NLog configuration with appsettings.json](NLog-configuration-with-appsettings.json)
- [NLog Console vs AddConsole](NLog-Console-and-AddConsole)
- [Capture System.Diagnostics.Activity.Current with NLog](https://github.com/NLog/NLog.DiagnosticSource)

Note if just wanting to use NLog on .NET Core without Microsoft ILogger-abstraction, then just use the standard [NLog](https://www.nuget.org/packages/NLog)-nuget-package.

## Getting started
- [Getting started with ASP.NET Core 6](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-6)
- [Getting started with ASP.NET Core 5](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-5)
- [Getting started with ASP.NET Core 3](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-3)
- [Getting started with ASP.NET Core 2](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-2)
- [Getting started with .NET Core 2 Console application](https://github.com/NLog/NLog/wiki/Getting-started-with-.NET-Core-2---Console-application)
- [Getting started with ASP.NET Core 1 (csproj - vs2017)](https://github.com/NLog/NLog.Web/wiki/Getting-started-with-ASP.NET-Core-(csproj---vs2017))
- [Getting Started with ASP.NET Core 1 (project.json - vs2015)](https://github.com/NLog/NLog.Web/wiki/Getting-started-with-ASP.NET-Core-(project.json))
- [Multiple blogs to get started with ASP.NET Core and NLog](https://github.com/damienbod/AspNetCoreNlog)
- [Using NLog with appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-configuration-with-appsettings.json)

For configuration options: http://nlog-project.org/config/

For general usage of NLog:  [NLog wiki](https://github.com/NLog/NLog/wiki)