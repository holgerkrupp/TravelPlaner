# TravelPlaner: Validation guide

## First checks

Check denied and approximate location, offline map/result behavior, and signed sync separately if changed.

- Discover schemes with `xcodebuild -list -project 'TravelPlaner.xcodeproj'` on macOS, then build/test the actual affected scheme and destination. Treat a generic compile as different from a device test.
- Checked-in schemes: [TravelPlaner](../TravelPlaner.xcodeproj/xcshareddata/xcschemes/TravelPlaner.xcscheme).

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
