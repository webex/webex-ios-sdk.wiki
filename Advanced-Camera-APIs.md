# Why do we need Camera API?
These APIs let the user play around with the system camera of the device. Users can manipulate the exposure values, set zoom factor, use the camera flash, and much more.

# NOTE: This API is available from SDK version 3.3.0-BETA onwards

# Camera APIs
1. ## var cameraTorchMode: TorchMode
This API lets the user enable, disable or auto-enable the camera torch of the phone. This API only works with the rear camera of the device.

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/Torch.gif">
 </ul>

2. ## var cameraFlashMode: FlashMode
This API lets the user enable, disable or auto-enable the camera flash of the phone and will be triggered at the time of takePhoto() API.

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/Flash.gif">
 </ul>

3. ## var zoomFactor: Float
This lets the user zoom in or out depending upon the device's capability.

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/Zoom.gif">
 </ul>

4. ## var exposureDuration: CameraExposureDuration
This API will give the min, max range as well as the current value of the camera exposure duration. The default value until it is set is 0.

5. ## var exposureISO: CameraExposureISO
This API will give the min, max range as well as the current value of the camera exposure ISO. The default value until it is set is 0.

6. ## var exposureTargetBias: CameraExposureTargetBias
This API will give the min, max range as well as the current value of the camera target bias. The default value until it is set is 0.

7. ## func setCameraFocusAtPoint(pointX: Float, pointY: Float) -> Bool
This API lets the user to focus the camera at a particular point.

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/FocusPoint.gif">
 </ul>

1. ## func setCameraCustomExposure(duration: UInt64, iso: Float) -> Bool
This API takes in exposure duration and exposure ISO value to custom adjust the exposure. Exposure duration determines the amount of time your film is exposed to light when taking a photograph. ISO is your camera's sensitivity to light as it pertains to either film or a digital sensor. A lower ISO value means less sensitivity to light, while a higher ISO means more sensitivity.

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/DurationISO.gif">
 </ul>

9. ## func setCameraAutoExposure(targetBias: Float) -> Bool
This API takes in Target bias to auto-adjust the exposure. Target bias is set to make a scene brighter, move the camera, and exposure will keep adjusting to keep that level of enhanced brightness.

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/TargetBias.gif">
 </ul>

10. ## func takePhoto() -> Bool
This API lets you click a photo of the local view. The result is obtained as Data in Call.onPhotoCaptured: ((_ imageData: Data?) -> Void)?

<ul>
 <img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/TakePhoto.gif">
 </ul>

***

# Steps to use Camera API
1. First the user needs to be on a call, whether 1-1 or a meeting.
2. The user needs to enable the local camera view to use camera APIs.
3. Call the desired camera API.  

***
