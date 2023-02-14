## iProov.iOS: Upgrading to v10.0

The changes in the native SDK apply to Xamarin. Consult the native upgrade [here](https://github.com/iProov/ios/wiki/Upgrade-Guide).

## iProov.Android: Upgrading to v8.0

The changes in the native SDK apply to Xamarin. Consult the native upgrade guide [here](https://github.com/iProov/android/wiki/Upgrade-Guide).

## iProov.iOS: Upgrading to v9.0

Consult the native upgrade [here](https://github.com/iProov/ios/wiki/Upgrade-Guide).

The changes which apply to Objective-C class names also apply to Xamarin (e.g. `Options` is now `IPOptions`, etc).

## iProov.Android: Upgrading to v7.0

Consult the native upgrade guide [here](https://github.com/iProov/android/wiki/Upgrade-Guide).

## iProov.Android: Upgrading from v5.0.0 to v5.1.0

### Launching the SDK

The `Launch()` method in 5.0.0 which passed the listener as the final parameter has been deprecated in favor of a `Launch()` method without the listener. All other parameters remain the same, You must now register the listener with a call to `IProov.RegisterListener(listener)` in your Activity `OnCreate()` method, and call `IProov.UnregisterListener()` in `OnDestroy()`. Consult the README for further details.

### Logo image API change

`Options.Ui.LogoImage` has been removed and replaced with two new options:
- `Options.Ui.LogoImageResource` - pass a drawable resource ID
- `Options.Ui.LogoImageDrawable` - pass a drawable directly