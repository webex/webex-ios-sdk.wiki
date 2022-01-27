# Real Time Transcription
Real time transcription(RTT) can be received after enabling Webex Assistant(WXA) by the host of the meeting. The WXA can be enabled or disabled before or during a Webex meeting. By using RTT APIs, a host can also enable or disable the WXA.

# NOTE: This api is available from SDK version 3.3.0-BETA onwards

# Real time transcription API Examples
1. To check if Webex Assistant is enabled

    ```swift
    var isEnabled = call.wxa.isEnabled
    ```        

2. To check if user can control Webex Assistant 

    ```swift
    var canControl = call.wxa.canControlWXA 
    ```

    This API helps to check if user has the ability to enable or disable the Webex assistant. 

<ul>
<img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/wxa-can-control.gif">
</ul>


3. Enabling or disabling Webex Assistant

    ```swift
    call.wxa.enableWXA(isEnabled: isWXAEnabled, callback: { success in
                    print("setting WXA to: \(isWXAEnabled) operation returned: \(success)")
                })
    ```

<ul>
<img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/wxa-enable.gif">
</ul>

4. Registering a transcription arrived listener 

    ```swift
    call.wxa.onTranscriptionArrived = { transcription in
        // ....
    }
    ```
<ul>
<img src="https://github.com/webex/webex-ios-sdk-example/blob/Beta/3.3.0/images/wxa-rtt-reception.gif">
</ul>
