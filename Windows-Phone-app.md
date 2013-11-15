## Silverlight UI ##

The actual camera application is implemented with Silverlight for Windows Phone and it communicates with the [Notifications Service API](http://projects.developer.nokia.com/notificationsapi/wiki/serviceapi). The client application that receives the notifications runs on Qt for Symbian. The project has three xaml pages: main page, info page, and alarm history page. The project has some UI `UserControls`:

* `CameraViewfinder` for showing the camera viewfinder and searching for differences in camera frames.
* `InformationNote` for showing animated notes to the user.
* `OviAccountId` popup for asking the user for the Nokia account ID.
* `ScreenSaver`, a custom screensaver shown after one minute of idle time. The camera still runs in the background.

## Notifications Service API ##

Communication with the [Notifications Service API](http://projects.developer.nokia.com/notificationsapi/wiki/serviceapi) is implemented in `NotifServerApi.cs`. The service requires that the client that registers to the Notifications REST API is an HTTPS-capable HTTP client supporting digest authentication. For more information about digest authentication, see [rfc2617](http://tools.ietf.org/html/rfc2617).

The service for this example is created as explained in the [Notifications API wiki pages](http://projects.forum.nokia.com/notificationsapi/wiki/registerservice). After creating the service you will get the following data:

```c#
// Your service ID
public static string ServiceId = "dn.notification.demo.com";

// Your application ID
public static string AppId = "com.demo.notification.dn";

// Your service secret to production environment
public static string ServiceSecret = "J3/XyJKjWPnhtqX7deYzLWErUHHRcTN9vADLHWfY93g=";
```

`ServiceId` is the username and `ServiceSecret` is the password for your service named `AppId`.

The authentication request to the service sends the WWW Authenticate header as the response. Read the needed data from the response (realm, nonce, qop) and build the authorisation header for the response to the service. The application is authenticated to the service after a succesful authorisation response.

```cpp
private string GetDigestHeader(string dir)
{
    // Nonce count
    _nc = _nc + 1;

    // HA1 in MD5 hash
    string HA1 = CalculateMd5Hash(string.Format("{0}:{1}:{2}", _user, _realm, _password));

    // HA2 in MD5 hash
    string HA2;
    if (_isPOST)
        HA2 = CalculateMd5Hash(string.Format("{0}:{1}", "POST", dir));
    else
        HA2 = CalculateMd5Hash(string.Format("{0}:{1}", "GET", dir));

    // MD5 hash form HA1 and HA1
    var response = CalculateMd5Hash(string.Format("{0}:{1}:{2:D8}:{3}:{4}:{5}", HA1, _nonce, _nc, _cnonce, _qop, HA2));

    // Finally response Authorization header    
    string ret =  string.Format("Digest username=\"{0}\", realm=\"{1}\", nonce=\"{2}\", uri=\"{3}\", " +
        "algorithm=MD5, response=\"{4}\", qop={5}, nc={6}, cnonce=\"{7}\"",
        _user, _realm, _nonce, dir, response, _qop, _nc.ToString("D8"), _cnonce);

    return ret;
}
```

With Silverlight, you can specify whether the browser or the client provides HTTP handling for your Silverlight applications. By default, HTTP handling is performed by the browser and you must opt-in to the client as defined:

```c#
// Allows, for example, defining an authorisation header for the response
WebRequest.RegisterPrefix("http://", WebRequestCreator.ClientHttp);
WebRequest.RegisterPrefix("https://", WebRequestCreator.ClientHttp);
```

For more information, see [WebRequestCreator.ClientHttp](http://msdn.microsoft.com/en-us/library/system.net.browser.webrequestcreator.clienthttp%28v=vs.95%29.aspx).

## Searching for movements in the camera ##

The camera reads RGB colour values from the current and previous frames in a separate thread.  If the frames differ enough, the application decides that there is movement. The frame sample rate frequency is 300 ms.

Start a background thread for reading and processing data from the camera:

```c#
private void CameraInitialized(object sender, CameraOperationCompletedEventArgs e)
{
    if (_camera != null)
    {
        // Start the background worker thread that 
        // processes the camera preview buffer frames
        _threadPleaseExit = false;
        _thread = new Thread(ReadFramesBackgroundWorker);
        _thread.Start();
    }
}
```

Reading frames from the camera:

```c#
private void ReadFramesBackgroundWorker()
{
    // Create buffer for data
    var bufferLayout = _camera.YCbCrPixelLayout;
    int[] currentFrame = new int[bufferLayout.RequiredBufferSize];

    // Loop for reading data from frames
    while (!_threadPleaseExit)
    {
        // Get the current preview buffer from the frame
        _camera.GetPreviewBufferArgb32(currentFrame);

        // Do the previous and current frame differ?
        if (FrameDiffer(currentFrame))
        {
            // Enough difference, make ALERT
            Dispatcher.BeginInvoke(() =>
            {
                if (AlertEvent != null)
                    AlertEvent();
            });
        }

        // Thread sleeps 300 ms
        Thread.Sleep(new TimeSpan(0, 0, 0, 0, 300));
    }
}
```

Code for reading RGBA colour values from the frame data:

```c#
int redFromCurrentFrame = 0;
int redFromPrevFrame = 0;

for (int i = 0; i < currentFrame.Length; i++)
    {
    // Red colour value from frame
    redFromCurrentFrame += ((currentFrame[i] >> 0) & 0x000000ff);
    redFromPrevFrame += ((previousFrame[i] >> 0) & 0x000000ff);

    // Green, blue, and alpha colour values from frame if needed
    //int green = ((currentFrame[i] >> 8) & 0x000000ff);
    //int blue = ((currentFrame[i] >> 16) & 0x000000ff);
    //int aalpha = ((currentFrame[i] >> 24) & 0x000000ff);
}

// Amount of difference between frames 
int framesDiff = Math.Abs(redFromCurrentFrame - redFromPrevFrame);
```

## Mockups ##

![Mockup](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/mockups/s_mock1.png)

The Silverlight application sends alert notifications to the selected Nokia account user. This user must have his or her Nokia account ID enabled before he or she can receive notifications with the Qt application. The user's ID is filled in automatically the next time if the check box has been ticked. The application shows camera viewfinder pictures and the amount of movements in an activity bar.

![Camera movements](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/mockups/camera_movements.png)

The surveillance camera starts searching for movements three seconds after the user has pressed the start button. If the amount of activity in the viewfinder is low, the bar is orange and the alarm notification is not sent. When the amount of activity reaches the threshold, the bar turns red and an alarm notification is sent.

![Main mockup](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/mockups/main.png)
