You are not forced to use all the services, however, there're some common configurations you set so that the services know where to get data from.

## Main App class
In your main Application (App.xaml.cs) implement interface `LCTWorks.Common.WinUI.IAppExtended`. This will get the rest of the services access to common UI elements.
`TitleBarHelper`, for example, will use `IAppExtended.MainWindow` to extend the custom title bar in the current Window through the `Extend` method.

**NOTE:** This toolkit is not yet ready for multi-windows app. So, I don't recommend using it in such scenarios.

## Activation
Activation infrastructure for WinUI 3 apps. It centralizes startup, shell initialization, and routing of activation events (launch, protocol, files, etc.) through composable handlers.

ActivationService orchestrates the app’s activation pipeline:
- Initializes theme support.
- Ensures a Shell `UIElement` is set as `Window.Content`.
- Invokes the first `IActivationHandler` that can handle the activation arguments.
- Invokes the default `ActivationHandler<LaunchActivatedEventArgs>` when appropriate.
- Activates the main window and applies the requested theme.

Quick start:
1. Register in DI Add ActivationService, the default handler, and any custom handlers in your Host builder.
``` C#
services
    // Activation core
    .AddSingleton<ActivationService>()
    .AddTransient<ActivationHandler<LaunchActivatedEventArgs>, DefaultActivationHandler>()

    // Optionally add navigation and your Shell
    .AddSingleton<FrameNavigationService, AppFrameNavigationService>()
    .AddSingleton<ShellPage>()

    // Register any custom handlers
    .AddTransient<IActivationHandler, DeepLinkLaunchHandler>();
```

2.	Call ActivateAsync at launch From App.OnLaunched (or equivalent), pass the activation args and a Shell UI element.

```C#
protected override async void OnLaunched(LaunchActivatedEventArgs args)
{
    var activation = Host.Services.GetRequiredService<ActivationService>();
    var shell = Host.Services.GetRequiredService<ShellPage>(); // or new ShellPage()
    await activation.ActivateAsync(args, shell);
}
```

3.	Implement a custom activation handler (optional) Create a handler for special launch arguments, deep links, files, etc.
```C#
using LCTWorks.Common.WinUI.Activation;
using Windows.ApplicationModel.Activation;

public sealed class DeepLinkLaunchHandler : ActivationHandler<LaunchActivatedEventArgs>
{
    protected override bool CanHandleInternal(LaunchActivatedEventArgs args)
        => !string.IsNullOrWhiteSpace(args.Arguments) && args.Arguments.StartsWith("myapp:");

    protected override async Task HandleInternalAsync(LaunchActivatedEventArgs args)
    {
        // Parse args.Arguments and route/navigation logic
        await Task.CompletedTask;
    }
}
```

4.	Customize the default handler (optional) Navigate to your home page when no other handler has taken over.

Behavior and lifecycle
- Initialization: ThemeSelectorHelper.Initialize runs before any activation handling.
- Shell: If the main window has no Content, the Shell passed to ActivateAsync is installed; otherwise, the existing content is preserved.
- Handler selection: The first IActivationHandler whose CanHandle returns true is executed. After that, the default launch handler may run if its CanHandle returns true.
- Window activation: The main window is activated, then ThemeSelectorHelper.SetRequestedThemeAsync applies the chosen theme.
API summary
ActivationService
- Task ActivateAsync(object activationArgs, UIElement? shellPage)
- Initializes theme, sets Shell if needed, routes activation to handlers, activates the window, applies theme.
ActivationHandler<T>
- bool CanHandle(object args)
- Task HandleAsync(object args)
- protected virtual bool CanHandleInternal(T args)
- protected abstract Task HandleInternalAsync(T args)
DefaultActivationHandler : ActivationHandler<LaunchActivatedEventArgs>
- Default fallback for initial navigation when no content is loaded.
Tips
- Keep DefaultActivationHandler.CanHandleInternal conservative (e.g., frame is empty) to let specific handlers take precedence.
- If you pass null for shellPage, ActivationService uses a bare Frame.
- ITelemetryService is injected for future extensibility; no action is required unless you add telemetry inside handlers.

## Navigation

## ThemeSelector

## Extend TitleBar

## In app notification (InfoBar)



