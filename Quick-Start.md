After [installation](https://github.com/leancloud/swift-sdk/wiki/Installation), you can experience LeanCloud Swift SDK now.

Firstly, you need create an LeanCloud application at [LeanCloud Console](https://leancloud.cn/applist.html).

Use the application ID and application key to initialize LeanCloud Swift SDK in AppDelegate.swift:

```swift
/* Use application ID and application key to initialize SDK. */
LeanCloud.initialize(applicationID: YOUR_APPLICATION_ID, applicationKey: YOUR_APPLICATION_KEY)
```

Then, you can enjoy service of LeanCloud. Let us save an object to LeanCloud application. Put following code in proper place:

```swift
/* Create an object. */
let object = LCObject()

/* Save the object to LeanCloud application. */
object.save { result in
    switch result {
    case .Success: print("Success")
    case .Failure: print("Failure")
    }
}
```

Build and run application. If everything is OK, the object is successfully saved to LeanCloud application.

For more interesting usage, see [LeanCloud documentation](https://leancloud.cn/docs/).