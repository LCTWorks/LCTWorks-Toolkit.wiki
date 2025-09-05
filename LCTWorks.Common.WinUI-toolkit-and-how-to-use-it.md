You are not forced to use all the services, however, there're some common configurations you set so that the services know where to get data from.

## Main App class
In your main Application (App.xaml.cs) implement interface `LCTWorks.Common.WinUI.IAppExtended`. This will get the rest of the services access to common UI elements.
`TitleBarHelper`, for example, will use `IAppExtended.MainWindow` to extend the custom title bar in the current Window through the `Extend` method.

**NOTE:** This toolkit is not yet ready for multi-windows app. So, I don't recommend using it in such scenarios.

## Activation

## Navigation

## ThemeSelector

## Extend TitleBar

## In app notification (InfoBar)



