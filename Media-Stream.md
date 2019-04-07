> [NavigatorUserMedia.getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/getUserMedia)
> has been deprecated
>
> Only use it if there is the need to maintain the old version browser.
>

# [Media Stream](https://developer.mozilla.org/en-US/docs/Web/API/Media_Streams_API)

## [Constraints / Capabilities](https://developer.mozilla.org/en-US/docs/Web/API/Media_Streams_API/Constraints)
*  Checking Constraints: [navigator.mediaDevices.getSupportedConstraints()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getSupportedConstraints)

*  Checking Capabilities: [MediaStreamTrack.getCapabilities()](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/getCapabilities)

* Constraints: limit the audio / video's width, height, aspectRatio, frameRate, facingMode ...etc.

* [Constraints Details](https://blog.addpipe.com/audio-constraints-getusermedia/)

* [Capabilities Details](https://developer.mozilla.org/en-US/docs/Web/API/Media_Capabilities_API)

## [MediaDevices](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices)

* [Promise Form](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Promise)

* getUserMedia()
```
navigator.mediaDevices.getUserMedia(constraint)
.then(function(stream) {
    //set resource to video tag
}.catch(function(err) {
    //handle exception
});
```

* enumerateDevices():
```
navigator.mediaDevices.enumerateDevices()
.then(function(devices) {
    //choose resource
}.catch(function(err) {
    //handle exception
});
```

## [srcObject](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/srcObject)

> [URL.createObjectURL](https://www.fxsitecompat.com/en-CA/docs/2017/url-createobjecturl-stream-has-been-deprecated/)
> has been deprecated

* HTMLMediaElement: 

It is the JavaScript Class/Prototype that represents a HTML <audio> or <video> tag whether it's in the HTML or not.

For a more class like explanation <audio> on the page is an object of type HTMLAudioElement and that extends HTMLMediaElement and that in turn extends HTMLElement.

If you get the media element with querySelector() or getElementById() or create a media element in JavaScript with createElement("audio") or createElement("video") you'll get an instance of HTMLMediaElement.

* srcObject:
```
querySelector("element");
getElementById("elementId");

element.srcObject = stream;
```

## File Obejct

### [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
* Blob a file-like object of immutable, raw data.
```
Blob(blobParts[, options])
Returns a newly created Blob object whose content consists of the concatenation of the array of values given in parameter.
``` 

### [File](https://developer.mozilla.org/en-US/docs/Web/API/File)
* The File interface provides information about files and allows JavaScript in a web page to access their content.
* The File interface is based on Blob.
* File objects are generally retrieved from a FileList object returned as a result of a user selecting files using the <input> element.

### [FormData](https://developer.mozilla.org/zh-TW/docs/Web/API/FormData/Using_FormData_Objects)
* It is primarily intended for use in sending form data, but can be used independently from forms in order to transmit keyed data.
* The transmitted data is in the same format that the form's submit() method would use to send the data if the form's encoding type were set to multipart/form-data.

# Reference

* [Stackflow HTMLMediaElement](https://stackoverflow.com/a/51140400/10282439)
