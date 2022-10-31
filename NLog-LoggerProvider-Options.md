The NLog LoggerProvider for Microsoft Extension Logging (MEL) has several options:

* [NLogProviderOptions.cs](https://github.com/NLog/NLog.Extensions.Logging/blob/master/src/NLog.Extensions.Logging/Logging/NLogProviderOptions.cs)

NLog Extension Logging ver. 1.4.0 adds support for binding the option-properties to appsettings.json:

```json
{
    "Logging": {
        "NLog": {
            "IncludeScopes": false,
            "ParseMessageTemplates": false,
            "CaptureMessageProperties": true
        }
    }
}
```

When using `UseNLog()` or `AddNLog()` then NLog Logging-Provider will automatically apply `IConfiguration` from Host-Builder.