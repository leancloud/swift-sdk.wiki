There are several ways to integrate LeanCloud Swift SDK to your project.

## CocoaPods

CocoaPods is a popular dependency manager for Cocoa. You can install it with the following command:

```sh
$ gem install cocoapods
```

**CocoaPods 0.39.0+** is required to integrate LeanCloud Swift SDK. Please check the version after installation.

Then, specify `LeanCloud` in your Podfile:

```rb
use_frameworks! # LeanCloud Swift SDK can only be integrated as framework.

pod 'LeanCloud', :git => 'git@github.com:leancloud/swift-sdk.git', :tag => '0.0.1.alpha.1'
```

Finally, run following command to integrate:

```sh
$ pod install
```