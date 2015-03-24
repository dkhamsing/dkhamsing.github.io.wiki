There are now four resolution for iPhone apps: 

1. `640 x 960` 3.5-inch (iPhone 4S, etc..)
- `640 x 1136` 4-inch (iPhone 5, 5S, 5C)
- `750 x 1334` 4.7-inch (iPhone 6)
- `1080 x 1920` 5.5-inch (iPhone 6 Plus)

Existing apps are that do not have explicit support for the new resolutions are [scaled](http://www.zdnet.com/apple-to-developers-your-apps-will-scale-on-iphone-6-iphone-6-plus-screens-7000033490/).

![](https://40.media.tumblr.com/93492fc74f012a061344595eb7818694/tumblr_nlq4ieKBb11r863yoo1_1280.png)

![](https://33.media.tumblr.com/3acf802907ecc98bc48527d3ebbdd955/tumblr_nc5smwBFJb1tggunzo1_250.png) . ![](https://38.media.tumblr.com/36faaba95d497aeeb2a5983be2a16953/tumblr_nc5smwBFJb1tggunzo2_250.png)

Scaled vs. support

To take advantage of the extra space, iPhones app should to support variable width and height, so the design and implementation have to reflect that. Apple recommends using [Auto Layout](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/AutolayoutPG/Introduction/Introduction.html) and [Size Classes](https://developer.apple.com/library/ios/releasenotes/General/WhatsNewIniOS/Articles/iOS8.html) (assets also have to be provided for @3x resolution, see [Icon and Image Design](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/IconMatrix.html)).

![](https://pbs.twimg.com/media/BxL7iIlCIAAIVnz.png:small)

Image Credit: [@scottjenson](https://twitter.com/scottjenson/status/509746272278806528/photo/1)