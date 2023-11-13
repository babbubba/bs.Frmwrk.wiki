To use the framework in your entry point class (usually the program.cs file or the startup.cs file) you must to bootstrap the framework using the WebApplicationBuilder extension function BootstrapFrmwrk(). The following example shows how to initialize the framework using the program.cs file of our new web api project:

```
using bs.Frmwrk.Application;
using bs.Frmwrk.Core.Exceptions;
using Serilog;

var builder = WebApplication.CreateBuilder(args);
try
{
    builder.BootstrapFrmwrk();  
    var app = builder.Build();    
    app.ConfigureFrmwrk();    
    app.Run();
}
catch (BsException ex)
{
    Log.Logger.Fatal($"Application startup failed ({ex.ErrorCode ?? 0}): {ex.GetBaseException().Message}", ex);
}
catch (Exception ex)
{
    Log.Logger.Fatal($"Application startup failed: {ex.GetBaseException().Message}", ex);
}
finally
{
    Log.Information("Shut down complete");
    Log.CloseAndFlush();
}
```

