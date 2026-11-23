## Notes

* Integrations created in the past will not work with 3.0+ because they are not entitled to the scopes required by 3.0+. You can either raise a support request to enable these scopes for your appId or you could create a new Integration that is meant to be used for 3.0+. This does not affect Guest Issuer JWT token based sign-in.
* Starting a screenshare is not yet supported for CUCM calls.
* Currently all resource ids that are exposed from the sdk are barebones GUIDs. You cannot directly use these ids to make calls to `webexapis.com`. You will need to call `Webex.base64Encode(:ResourceType:resource:completionHandler)` to get a base64 encoded resource. However, you are free to interchange between base64 encoded resource ids and barebones GUID while providing them as input to the sdk APIs.
* FedRAMP (Federal Risk and Authorization Management Program) support from 3.1.0 onwards.

## Install

The Webex iOS SDK can be integrated using either **CocoaPods** or **Swift Package Manager (SPM)**.

> **Swift Package Manager** is supported from WebexSDK **`3.17.0`** onward, and requires Xcode 15 or later and an iOS 15 or later deployment target. If you prefer SPM, follow [Integrating SDK with App using Swift Package Manager.md](https://github.com/webex/webex-ios-sdk/wiki/Integrating-SDK-with-App-using-Swift-Package-Manager) instead of the CocoaPods steps below. Both channels deliver the same binaries.

From WebexSDK **`3.17.1`** onward, the minimum iOS deployment target is **iOS 15.0** for both CocoaPods and SPM. Releases `3.17.0` and earlier support iOS 13.0.

Assuming you already have an Xcode project, e.g. _MyWebexApp_, for your iOS app, here are the steps to integrate the Webex iOS SDK into your Xcode project using [CocoaPods](http://cocoapods.org):

1. Install CocoaPods:

    ```bash
    gem install cocoapods
    ```

2. Setup CocoaPods:

    ```bash
    pod setup
    ```

3. Create a new file, `Podfile`, with following content in your _MyWebexApp_ project directory:

    ```ruby
    source 'https://github.com/CocoaPods/Specs.git'
    ```
    - Full SDK : WebexSDK

    ```
   target 'WebexDemoApp' do
      platform :ios, '15.0'
      pod 'WebexSDK'
   end
    ```
   - Meeting SDK : WebexSDK/Meeting

    ```
    target 'WebexMeetingDemoApp' do
       platform :ios, '15.0'
       pod 'WebexSDK/Meeting'
    end
    ```
   - Broadcast Extension : WebexBroadcastExtensionKit

    ```
    target 'MyWebexAppBroadcastExtension' do
        platform :ios, '15.0'
        pod 'WebexBroadcastExtensionKit'
    end
    ```

4. Install the Webex iOS SDK from your _MyWebexApp_ project directory:

    ```bash
    pod install
    ```

5. To your app’s `Info.plist`, please add an entry `GroupIdentifier` with the value as your app's GroupIdentifier. This is required so that we can get a path to store the local data warehouse.

6. If you'll be using [WebexBroadcastExtensionKit](https://cocoapods.org/pods/WebexBroadcastExtensionKit), You also need to add an entry `GroupIdentifier` with the value as your app's GroupIdentifier to your Broadcast Extension target. This is required so that we that we can communicate with the main app for screen sharing.

7. Modify the `Signing & Capabilities` section in your xcode project as follows:
   
   <img src="https://github.com/webex/webex-ios-sdk-example/blob/master/images/signing_and_capabilities.png" width="80%" height="80%">

8. A sample app that implements this SDK with source code can be found at [https://github.com/webex/webex-ios-sdk-example](https://github.com/webex/webex-ios-sdk-example) . This is to showcase how to consume the APIs and not meant to be a production grade app.
