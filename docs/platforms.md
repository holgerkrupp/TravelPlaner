# TravelPlaner: Platform support

**Repository type:** Native app.

The checked-in target/project is the source of truth. Verify the selected scheme and destination for the affected flow.

## Build settings observed in source

These are values found in checked-in configurations, not a release matrix. They can differ by target/configuration. Use the actual build settings for the app, extension, package or test under change.

- [project.pbxproj](../TravelPlaner.xcodeproj/project.pbxproj): `SDKROOT = auto`, `SUPPORTED_PLATFORMS = "iphoneos iphonesimulator"`, `TARGETED_DEVICE_FAMILY = "1,2"`, `SDKROOT = iphoneos`, `IPHONEOS_DEPLOYMENT_TARGET = 27.0`, `IPHONEOS_DEPLOYMENT_TARGET = 26.0`.

## Source of truth

- [project.pbxproj](../TravelPlaner.xcodeproj/project.pbxproj)
- [TravelPlaner.xcscheme](../TravelPlaner.xcodeproj/xcshareddata/xcschemes/TravelPlaner.xcscheme)
- [README.md](../README.md)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.
