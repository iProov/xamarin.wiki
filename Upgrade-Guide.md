## iProov.Android: Upgrading from v5.0.0 to v5.1.0

### API changes

The `Launch()` method in 5.0.0 which passed the listener as the final parameter has been deprecated in favor of a `Launch()` method without the listener. All other parameters remain the same, You must now register the listener with a call to `IProov.RegisterListener(listener)` in your Activity `OnCreate()` method, and call `IProov.UnregisterListener()` in `OnDestroy()`. Consult the README for further details.