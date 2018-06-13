For the screen share feature, SDK consumes screen frame buffer coming from the iOS Broadcast Upload Extension. The only way to share data between your app and app extensions is using app group container.
To enable App Group in Xcode:
1. Select your project file in Xcode.
1. Open Capabilities tab in project target page.
1. Enable App Group capability and give it a name for the app and for any extensions.

![App Group Example](https://github.com/Noble-Six/SDKExample/blob/master/AppGroupExample.png)

This [Apple Programming Guide](https://developer.apple.com/library/content/documentation/General/Conceptual/ExtensibilityPG/ExtensionScenarios.html#//apple_ref/doc/uid/TP40014214-CH21-SW6) describes how it works and how to use app group to shares your data.
