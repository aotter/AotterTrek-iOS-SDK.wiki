 # Guide #

* Aotter Service contains tracking and native advertising (banner and video) service.
* SDK support minimun iOS6, but only iOS7 and above works.



# Install SDK 安裝指引 #

1. pull&drag `AotterService.framework` to your project
2. add the framework to embedded binaries
3. adding linked frameworks and librarires to your target
  * UIKit
  * Foundation
  * AVFoundation
  * AdSupport
  * AVKit
  * CoreTelephony


# Initial setting 初始化設定 #

```objective-c
// AppDelegate.m

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  //required
  [[AotterTrek sharedAPI] initServiceWithClientId:@"<client id>"
                                           secret:@"<client secret>"];
  
  //optional
  [[AotterTrek sharedAPI] enableLoggerWithLevel:ATLoggerLevelNormalWithXcodeColor];
  return YES;
}
```
- Test ID
  - CLIENT_ID : `21tgwWwuzFYiD4ko5Klr`
  - CLIENT_SECRET : `fD8P20gzWYrlbuwWklRkicYcNwlWZSZwV+iHj3TzGSzzyfgTWmVR5trs5F1Dp+x9tX2jxq44`

1. initService with your clientId and clientSecrete
2. enable logger if needed
3. ATLoggerLevels:
  1. `ATLoggerLevelNone`: none of any logs will shown.
  2. `ATLoggerLevelNormal`: show logs of API response, action success, errors, handled exceptions
  3. `ATLoggerLevelNormalWithXcodeColor`: only enabled when `XcodeColors by robbiehanson` Xcode plugin installed (https://github.com/robbiehanson/XcodeColors), show logs as normal level but with colors
  4. `ATLoggerLevelDetail`: show more details log. e.g. "engageEntity success", "readyToPlayVideo"
  5. `ATLoggerLevelDetailWithXcodeColor`: same as `ATLoggerLevelDetail` but with XcodeColor.

