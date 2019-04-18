# Video File Formats and Codec
## File Formats
* A file format is like a type of container. Inside the container is data that has been compressed by using a particular codec.
* A container that can obtain a different encoding format video and audio.
* Sometimes the player supports the video format but still cannot play the video, why? It’s because the video is with an incompatible video codec.
* Common formats includes MKV, AVCHD, MP4, and WebM.

## Codec 
* A codec is a device or software that is used to compress or decompress a digital media file, such as a video or song.
* The “codec” can be dividing into 2 parts: encode and decode.
* Some codecs include both of these components and some codecs only include one of them.
* Video content is captured and encoded using one of the video codecs
* Audio content is also captured and encoded using one of the audio codecs
* Both video and audio compressed content are multiplexed and stored on a disc based on a specific format.
* Video codecs used today include H.264, HEVC, VP9, and AV1.


# HTML5 Media Tag Support

## Desktop
![Desktop](https://lh3.googleusercontent.com/zASD6jeQsHIrrwVEjPdC7BzWBIA9LkOjquPLyhNo1RvELpInRSVzLKVVe4pH8wMVrqMLtF03NZjEz35RsSWxUbA3QClbgp2KGsjgQK4HODOS6UV1t5CPUcpLBP0oF0x0dyXpzPwzrIRIZb410DqjVz80h4lzmSw7PK8jNd2d-AdoU2L3W14ogdVkFOWyxg1BM5jYuhyNO-G9hzZvMCz5QzrgbahrREAobXfUfLZpLODx-hBTRv5jNNKg80O0gUtBFEEksUd63BQaEeHwh9akVoOAzZsDDcUF0JIQPKSTBJ0Kbs6qg3YqAhbvDhH1zre-Gg1mOJhZ-JaUprxAeChQ_eqGhS4S0wung0g_oi9Ko0aDILTcv2JL9YTWbxHlop66oCkPsAOYJOBuiMCobe8IhW54wj9fvkS38459jjez1j96AzDmaNBPp-EDwLXNTbXNrunw1Fto3VPfb3cpBoWXTI-6dB-ur90b3kOagwpojVJIAbFtwt_ipKvrPd8fA4ibePNn1oSkvx0pgzvhsbfo65j_ZU13ZbAEeEY-t3kSnY1PPf6CoDdEBAiZVYTIoF8cf_-_PLb5lOwvmDwILM0bN-9ne5Pk528YxGjOCBViz8XpVMGNw0itj4IkxquAZejD7w7d3ZPsdgkOhdJAO2ZBHdfGhGVUzQTUbd1qcj3oqKL8QxnT-KTL2BKJU46FpPYIs0F9Q09SMnXm9_EJrsQemFg=w1447-h667-no)

## Mobile
![Mobile](https://lh3.googleusercontent.com/rt6kNM19G-nMD73N8p1nDWjsgCTcZu86NxXxBCIu4E7lod8aOrjA0UZDYsAHeHjAjFUlCns9RJ8p__NjFOJqFK3n7mWh85z-bg9k-jI6yloykHdXY7MufaBTWIFgr2_WlZLqkasNoSBJJrAB4dTwVm_wd_4xPYwBkCuVuXPypMV2OsSLvpCSJf1NRwG_clKFPwKvgjxMGieX5LKerpk5doJ2je4htpISShRGGPgUwXwfe4Na_XDhxIX18Lm08qj_xoU4wetPtiEYEqJnAb4dkr7TQlcXOhIHbZpc0L5HE0IuyV3B2zVdy1cyVSXf1Df33c9PGw9qQriQDNbUBWmuxFAynR4D9cI7oOSbuKeQ_OSCR4DWT1Z51hzYs9xMWOzTLoGTsVrSIjLMpHI0qRTozZ3qPGETiY8aHM1PBjrcyYywhAgIN-qv48HAycKcjNm34D6PI4Urwp15qzN8OKZntYWvbvl7cqTJGaOAVO3mWh3mJK3m971yEjjgHUcfJ7jxYdCMAAS00JBXWiYLsgwIthoYoJM3Ibtg2lstz1nTUDzscZGN7rQ8h2cpnRFIAeKOaqrpxeOstEYscVqAbkdRbDSaRikIen2QBIEDwY-bhBc0dtDt3_77uIorn7_z_XG7RfBDmxG4s4fV9hlhJAvlnW4i5tNnBQ=w1435-h613-no)

## Conclusion
* MOV is not supported by HTML5 video tag
* Except Safari, WebM is supported by mostly browser.
* In IE, is only partial supported after version 9.
* ```<video>: H.264 and MP3 in MP4 and <video>: H.264 and AAC in MP4 are supported by all browser.```

# Reference
* [Media formats for HTML audio and video](https://developer.mozilla.org/en-US/docs/Web/HTML/Supported_media_formats)
* [mdn/browser-compat-data](https://github.com/mdn/browser-compat-data)