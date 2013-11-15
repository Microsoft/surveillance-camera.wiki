## Qt Quick Components UI ##

The Surveillance Camera client application that receives alarm notifications from the Windows Phone application is implemented using [Qt Quick Components](http://doc.qt.nokia.com/qtquick-components-symbian-1.1/index.html) and the [Notifications Client API](http://projects.developer.nokia.com/notificationsapi/wiki/clientapi). The alarm history list and the application state are stored in device memory for later use.

## Notifications Client API ##

The Notifications Client API lets applications on the device register and receive notifications from the Notification Server.

Configure the Notifications API in the pro file:

```
CONFIG   += ovinotifications
```

The usage of the Notifications Client API is implemented in the `NotifHelper` class. The `NotifHelper` class is registered in the QML side so that it can be used from there:

```cpp
qmlRegisterType<NotifHelper>("custom", 1, 0, "NotifHelper");
```

```css
import custom 1.0

// NotifHelper class in QML
NotifHelper {
    id: notifHelper

    // Alarm log history model
    notificationModel: notificationModel;

    // Alarm notification received
    onAlarmReceived: {
    }

    // Application is busy handling
    onBusy: {
    }

    // Notifications API error
    onNotificationError: {
    }
}
```

Notifications API headers:

```cpp
#include <ovinotificationinterface.h>
#include <ovinotificationsession.h>
#include <ovinotificationinfo.h>
#include <ovinotificationmessage.h>
#include <ovinotificationstate.h>
#include <ovinotificationpayload.h>
```

Notifications can be received after registering `OviNotificationSession::registerApplication(id)` to listen for notifications of a certain application ID, for example `com.demo.notification.dn` in our case.

Receiving notification:

```cpp
void NotifHelper::notificationReceived(QObject *aNotification)
{
    // Read received notification
    OviNotificationMessage *notification =
            static_cast<OviNotificationMessage*>(aNotification);
    OviNotificationPayload *payload =
            static_cast<OviNotificationPayload*>(notification->payload());

    // Was it an alert?
    QString message = payload->dataString();

    if (message.contains("ALERT")) {
        // Make alert!
        emit alarmReceived();
        message = message.right(message.length() - 6);

        // Add to log
        addNewNotification(message);
    }

    delete payload;
    delete notification;
}
```

## Model serialisation ##

Alarm history list is serialised into the device memory using [QDataStream](http://developer.qt.nokia.com/doc/qdatastream.html).

Reading data from the stream:

```cpp
    if (m_file.open(QIODevice::ReadWrite)) {
        m_dataStream.setDevice(&m_file);

        QList<NotificationData> notifications;
        NotificationData data;

        while(!m_dataStream.atEnd()) {
            m_dataStream >> data;
            notifications.insert(0, data);
        }

        beginInsertRows(QModelIndex(), 0, notifications.count()-1);
        m_notifications = notifications;
        endInsertRows();
    }
```cpp

Appending data to the stream:

```cpp
    m_dataStream << m_notifications.first();
```

## User interface ##

![Main view](https://raw.github.com/nokia-developer/surveillance-camera/master/doc/screenshots/qtMain.png)

The alarm history is shown as a list on the main page. The list can be reset from the menu. The user can switch the Notification Client API on and off from the Alarm On and Alarm Off buttons; the default value is Off. If the alarm is enabled, the Notification Framework listens for notifications to `com.demo.notification.dn`, the application is started, and the alarm sound is played in case of an alarm.
