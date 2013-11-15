The Surveillance Camera example application for Silverlight (Windows Phone) and Qt (Symbian) demonstrates how to use Nokias Notifications API. [The Notifications API](http://projects.developer.nokia.com/notificationsapi/) lets you send real-time push notifications to your client applications. The Windows Phone application uses the [Notifications Service API](http://projects.developer.nokia.com/notificationsapi/wiki/serviceapi) to send push notifications to the Symbian device and the Qt application uses the [Notifications Client API](http://projects.developer.nokia.com/notificationsapi/wiki/clientapi) to register as a notification listener. The Windows Phone side of the example UI has been implemented with Silverlight and the Symbian side has been created with Qt Quick Components.

See the vide: http://www.youtube.com/watch?v=Qqh9FYP5r60

## Notifications API Overview ##

![Notifications overview](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/bigpicture.png)

## Example applications ##

![WP app](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/camera.png)&nbsp;
![Qt app](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/qtMain.png)

### Windows Phone app ###

![WP screenshot 1](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/oviaccount.png)&nbsp;
![WP screenshot 2](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/camera.png)

[The Silverlight application](https://github.com/nokia-developer/surveillance-camera/wiki/Windows-Phone-app) makes a digest authentication to the Notifications Service using the Service API. After a successful authentication the application can send the notifications to the given Nokia Account and the defined application ID. This example uses `com.demo.notification.dn`, which is the Qt Quick application of this example.

**The Silverlight application** is the actual surveillance camera, which searches for movements in the camera viewfinder. The application authenticates to the Notifications Service to send alert notifications. For more information about the Silverlight application, read [this wiki page](https://github.com/nokia-developer/surveillance-camera/wiki/Windows-Phone-app).

### Qt app ###

[The Qt Quick application](https://github.com/nokia-developer/surveillance-camera/wiki/Qt-app) uses the Client API of the device's built-in Notifications Framework to listen for incoming notifications for the `com.demo.notification.dn` application ID. The Notifications Framework starts the Qt application when the requested notification arrives.

![Qt screenshot 1](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/qtMain.png)&nbsp;
![Qt screenshot 2](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/qtAlarm.png)

**The Qt application registers** to the Notifications Service and receives alert notifications from the Silverlight application. When the Notifications Framework reads the notification for the "com.demo.notification.dn" application, it starts the Qt application. The application reads incoming alert notifications and makes an alert. For more information about the Qt application, read [this wiki page](https://github.com/nokia-developer/surveillance-camera/wiki/Qt-app). 

## Nokia account ##

You need a valid Nokia account to receive notifications. The Silverlight application sends alert notifications to the '''selected Nokia account''' and application ID. This user must have his or her Nokia account ID enabled before he or she can receive notifications with the Qt application. If you need to create a Nokia account, visit http://store.ovi.com/register.
