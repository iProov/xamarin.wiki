# F.A.Q. for iProov Xamarin SDK Wrapper
## Getting a SIGABRT crash on Android?

Potentially could have Output Log Error: `[libc] Fatal signal 6 (SIGABRT), code -6 in tid 10407 (Camera1)`

Try adding this package: https://www.nuget.org/packages/Xamarin.AndroidX.ExifInterface/ 