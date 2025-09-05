You are not forced to use all the services, however, there're some common configurations you set so that the services know where to get data from.

## Main App class
In your main Application (App.xaml.cs) implement interface `LCTWorks.Common.WinUI.IAppExtended`. This will get the rest of the services access to common UI elements.
`TitleBarHelper`, for example, will use `IAppExtended.AppTitleBar` and `IAppExtended.MainWindow` to extend the custom title bar in the current Window through the `Extend` method.

## Activation

## Navigation

## ThemeSelector

## Extend TitleBar



