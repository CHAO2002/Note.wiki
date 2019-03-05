* HTML5 <video>

[HTML5 Media Tag Support](https://developer.mozilla.org/en-US/docs/Web/HTML/Supported_media_formats)

* Front-End Recording Tool

[WebRTC](https://recordrtc.org/)

* Transcode Video Tool - FFmpeg

[Official document](https://ffmpeg.org/ffmpeg.html)

[Encode/H.264](https://trac.ffmpeg.org/wiki/Encode/H.264)

[CH-TW introduction](https://www.mobile01.com/topicdetail.php?f=510&t=4500233)

* IOS

[Official document](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/CreatingVideoforSafarioniPhone/CreatingVideoforSafarioniPhone.html#//apple_ref/doc/uid/TP40006514-SW6)

[Limited Format](https://confluence.atlassian.com/confkb/unable-to-play-embedded-mp4-videos-on-ipad-or-iphone-in-confluence-305037325.html)

[Byte-range Example](https://stackoverflow.com/questions/28427339/how-to-implement-http-byte-range-requests-in-spring-mvc)

[Video Header Request](https://www.stevesouders.com/blog/2013/04/21/html5-video-bytes-on-ios/)

* Summary

In IOS/Mac system, MP4/MOV(QuickTime) supported only.

In other browser, IE excluded, all supported Webm/MP4.

In HTML5, it not supported MOV.

It is best to play all platform with MP4 format video.

In other hands, it is very important to implement the [content-type][content-range][content-length] in the response.

**content-type**   refer to the video/audio format index

**content-range**  analyze the [range] in the request, and its format will be the [format]=[start]-[end].
in response, the return format will be [format] [start]-[end]/[all].
And in IOS, they will request only two fragment of video at first, and then request the rest piece by piece.

**content-length** the length will be refer to [content-range], its value is start-end

**Server must return the fragment of video based on the request and response**
