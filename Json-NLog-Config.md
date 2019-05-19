## Loading from appsettings.json

> Introduced with NLog.Extensions.Logging ver. 1.5.0

```c#
var config = new ConfigurationBuilder()
   .SetBasePath(System.IO.Directory.GetCurrentDirectory())
   .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
   .Build();

LogManager.Configuration = new NLogLoggingConfiguration(config.GetSection("NLog"));
```

## Simple Json NLog Config Example
```json
{
    "NLog": {
        "throwConfigExceptions": true,
        "targets": {
            "logfile": {
                "type": "File",
                "fileName": "c:/temp/nlog-${shortdate}.log"
            },
            "logconsole": {
                "type": "Console",
            }
        },
        "rules": [
            {
                "logger": "*",
                "minLevel": "Info",
                "writeTo": "logconsole"
            },
            {
                "logger": "*",
                "minLevel": "Debug",
                "writeTo": "logfile"
            }
        ]
    }
}
```

## Extended Json NLog Config Example

```json
{
    "Logging": {
        "LogLevel": {
            "Default": "Debug"
        },
        "NLog": {
            "IncludeScopes": true,
        }
    },
    "NLog": {
        "autoReload": true,
        "throwConfigExceptions": true,
        "internalLogLevel": "info",
        "internalLogFile": "c:/temp/internal-nlog.txt",
        "extensions": {
            "NLog.Extensions.Logging": {
                "assembly": "NLog.Extensions.Logging"
            }
        },
        "variables": {
            "var_logdir": "c:/temp"
        },
        "default-wrapper": {
            "type": "AsyncWrapper",
            "overflowAction": "Block"
        },
        "targets": {
            "all-file": {
                "type": "File",
                "fileName": "${var_logdir}/nlog-all-${shortdate}.log",
                "layout": "${longdate}|${event-properties:item=EventId_Id:whenEmpty=0}|${uppercase:${level}}|${logger}|${message} ${exception:format=tostring}"
            },
            "own-console": {
                "type": "LimitingWrapper",
                "interval": "00:00:01",
                "messageLimit": 100,
                "target": {
                    "type": "Console",
                    "layout": "${longdate}|${event-properties:item=EventId_Id:whenEmpty=0}|${uppercase:${level}}|${logger}|${message} ${exception:format=tostring}|${callsite}"
                }
            }
        },
        "rules": [
            {
                "logger": "*",
                "minLevel": "Trace",
                "writeTo": "all-file"
            },
            {
                "logger": "Microsoft.*",
                "maxLevel": "Info",
                "final": true
            },
            {
                "logger": "*",
                "minLevel": "Debug",
                "writeTo": "own-console",
                "filters": {
                    "whenRepeated": {
                        "layout": "${message}",
                        "action": "Ignore"
                    }
                }
            }
        ]
    }
}
```

