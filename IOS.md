# Support Video Format
## H.264
* Video should meet: up to 1080p, 30 frames per second, High Profile level 4.1 with AAC-LC audio up to 160 Kbps, 48kHz, stereo audio in .m4v, .mp4, and .mov file formats.
* Video in IPad should meet: up to 720p, 30 frames per second; main profile level 3.1 with AAC-LC audio up to 160 Kbps, 48kHz, stereo audio in .m4v, .mp4, and .mov file formats.

## MPEG-4
* Video should meet: up to 2.5 Mbps, 640 by 480 pixels, 30 frames per second, Simple Profile with AAC-LC audio up to 160 Kbps per channel, 48kHz, stereo audio in .m4v, .mp4, and .mov file formats;
* Video in IPad should meet: up to 2.5 Mbps, 640 by 480 pixels, 30 frames per second, Simple Profile with AAC-LC audio up to 160 Kbps, 48kHz, stereo audio in .m4v, .mp4, and .mov file formats.

# Header
## Single part ranges
* Request header
```
range: [format]=[start]-[end]
```
* Response header
```
Content-Type: [media format]
Content-Range: [format] [start]-[end]/[total]
Content-Length: [start-end+1]
```
* If the range is "0-", is means request all of the resource, is commonly used in chrome.
* In IOS, it will request only two fragment of video at first, and then request the rest part piece by piece.
* The start is from 0, the last one is total minus one.
* If the browser isn't get all resource of media, the response status should be 206 Partial Content.

## Multipart ranges
* Request header
```
range: bytes=[start1]-[end1],[start2]-[end2]...
```
* Response header
```
Status Code: 206 Partial Content
multipart/byteranges; boundary=[boundary]
Content-Range: [format] [start]-[end]/[total]
Content-Length: [start-end+1]
```
* Each part contains its own Content-Type
* The required boundary parameter specifies the boundary string used to separate each body-part.
* The request part can be noncontinuous.

# reference
* [Apple development doc](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/CreatingVideoforSafarioniPhone/CreatingVideoforSafarioniPhone.html#//apple_ref/doc/uid/TP40006514-SW6)
* [Confluence support](https://confluence.atlassian.com/confkb/unable-to-play-embedded-mp4-videos-on-ipad-or-iphone-in-confluence-305037325.html)
* [Zhihu answer](https://www.zhihu.com/question/41818719)
* [Stevesouders](https://www.stevesouders.com/blog/2013/04/21/html5-video-bytes-on-ios/)
* [Mozilla developer doc](https://developer.mozilla.org/en-US/docs/Web/HTTP/Range_requests)