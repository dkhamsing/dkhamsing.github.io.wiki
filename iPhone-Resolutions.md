There are now four resolution for iPhone apps: 

1. `640 x 960` 3.5-inch (iPhone 4S, etc..)
- `640 x 1136` 4-inch (iPhone 5, 5S, 5C)
- `750 x 1334` 4.7-inch (iPhone 6)
- `1080 x 1920` 5.5-inch (iPhone 6 Plus)

This means an iPhone app has to support variable width and height, so the design and implementation have to reflect that. Apple recommends using [Auto Layout](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/AutolayoutPG/Introduction/Introduction.html) and [Size Classes](https://developer.apple.com/library/ios/releasenotes/General/WhatsNewIniOS/Articles/iOS8.html) (assets also have to be provided for @3x resolution, see [Icon and Image Design](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/IconMatrix.html)).

![](https://pbs.twimg.com/media/BxL7iIlCIAAIVnz.png:small)

Image Credit: [@scottjenson](https://twitter.com/scottjenson/status/509746272278806528/photo/1)