The official extension methods do not provide any obvious way to provide custom NLog properties.

## Message Templates
NLog 4.5 supports properties captured from structured logging message templates:

```
_logger.LogDebug("Logon from {userid}", request.UserId);
```

These properties can then be extracted using the [${event-properties}](https://github.com/NLog/NLog/wiki/EventProperties-Layout-Renderer) renderer.

## BeginScope
NLog.Extensions.Logging ver. 1.0 supports async properties captured from the BeginScope input parameter:

```
using (_logger.BeginScope(new[] { new KeyValuePair<string, object>("userid", request.UserId) }))
{
   _logger.LogDebug("Logon from {0}", request.UserId);
}
```

These async properties can then be extract using [${mdlc}](https://github.com/NLog/NLog/wiki/MDLC-Layout-Renderer) renderer

## Log&lt;TState&gt;
Microsoft Extension Logging allows one to log any kind of TState-object, when not using the direct Log-method instead of the extension methods.

NLog.Extensions.Logging ver. 1.0 will attempt to cast the TState-object into `IEnumerable<KeyValuePair<string, object>>`, and if successful then include them as NLog LogEventInfo.Properties. 

This can be used to create a custom logevent object that contains both a message and properties.

```
class MyLogEvent : IEnumerable<KeyValuePair<string, object>>
{
    List<KeyValuePair<string, object>> _properties = new List<KeyValuePair<string, object>>();

    public string Message { get; }
                
    public MyLogEvent(string message)
    {
        Message = message;
    }

    public IEnumerator<KeyValuePair<string, object>> GetEnumerator()
    {
        return _properties.GetEnumerator();
    }

    IEnumerator IEnumerable.GetEnumerator() { return GetEnumerator(); }

    public MyLogEvent AddProp(string name, object value)
    {
        _properties.Add(new KeyValuePair<string, object>(name, value));
        return this;
    }

    public static Func<MyLogEvent, Exception, string> Formatter { get; } = (l, e) => l.Message;
}

_logger.Log( Microsoft.Extensions.Logging.LogLevel.Debug,
             default(EventId),
             new MyLogEvent($"Logon from {request.UserId}").AddProp("userid", request.UserId),
             (Exception)null,
             MyLogEvent.Formatter );
```

These properties can then be extracted using the [${event-properties}](https://github.com/NLog/NLog/wiki/EventProperties-Layout-Renderer) renderer.