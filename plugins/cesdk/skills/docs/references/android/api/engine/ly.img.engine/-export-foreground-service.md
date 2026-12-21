# ExportForegroundService

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The notification of a video export that runs in a foreground service, set in ExportVideoOptions.foregroundService. The export starts the service of the SDK with the type dataSync. The service shows the progress, shows completionText when the export ends, and stops when the export ends, fails or is cancelled. The app declares these permissions in its manifest: android.permission.FOREGROUND_SERVICE, android.permission.FOREGROUND_SERVICE_DATA_SYNC (Android 14 and later) and android.permission.POST_NOTIFICATIONS (Android 13 and later, also granted at run time). Note that the export fails with EngineErrorCode.BINDING_EXPORT_FOREGROUND_SERVICE_PERMISSION_MISSING before it starts when a permission…

```kotlin
data class ExportForegroundService(val notificationChannelId: String, val title: String, val completionText: String)
```


## Members

### ExportForegroundService

```kotlin
constructor(notificationChannelId: String, title: String, completionText: String)
```

### completionText

```kotlin
val completionText: String
```

The text of the notification that the export shows when it ends.

### notificationChannelId

```kotlin
val notificationChannelId: String
```

The id of a notification channel that the app created.

### title

```kotlin
val title: String
```

The title of the progress and the completion notification.
