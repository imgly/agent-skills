# BackgroundExportTask

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BackgroundExportTask`

A system task that lets a video export continue while the app is in the background. Pass it as [`backgroundTask`](videoexportoptions/backgroundtask.md) on iOS 26 and later. The export then submits a continued processing task that uses the GPU, the system shows its title, subtitle and progress, and the export keeps running in the background until it ends. Start the export while the app is in the foreground, because the system only accepts the task from the app in the foreground.

```swift
struct BackgroundExportTask
```

## Members

### identifier

```swift
let identifier: String
```

The identifier prefix that `BGTaskSchedulerPermittedIdentifiers` lists, without the trailing `.*`, such as `com.example.app.videoExport`. Each export appends a unique suffix to it.

### init(identifier:title:subtitle:)

```swift
init(identifier: String, title: String, subtitle: String)
```

Creates a background export task. `identifier`

### subtitle

```swift
let subtitle: String
```

The localized subtitle that the system shows while the export runs.

### title

```swift
let title: String
```

The localized title that the system shows while the export runs.
